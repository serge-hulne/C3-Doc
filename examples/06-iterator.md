# Example 6 — A Hand-Written Iterator

A lazy range, written three ways: the explicit struct, the operator-overload version
that works with `foreach`, and the macro version that needs no struct at all.

## Version 1 — the explicit iterator

`range.c3`

```c3
module lazy;

import std::io;

struct Range
{
    int current;
    int stop;
    int step;
}

fn void Range.init(Range* r, int start, int stop, int step)
{
    r.current = start;
    r.stop = stop;
    r.step = step;
}

fn bool Range.next(Range* r, int* out)
{
    if (r.current >= r.stop) return false;
    *out = r.current;
    r.current += r.step;
    return true;
}

fn void main()
{
    Range r;
    r.init(0, 10, 2);

    int x;
    while (r.next(&x))
    {
        io::printfn("x = %d", x);
    }
}
```

```
x = 0
x = 2
x = 4
x = 6
x = 8
```

### What this shows

**Methods are free functions.** `fn void Range.init(Range* r, ...)` is declared
outside the struct, with the receiver as the first parameter. There is no method
block inside `struct Range`.

**`.` auto-dereferences.** `r.current` where `r` is a `Range*` — no `->` operator
exists in C3.

**The call site takes the address automatically.** `r.init(0, 10, 2)` passes `&r`,
because the method's receiver is a pointer.

The `&self` shorthand lets you omit the type:

```c3
fn void Range.init(&self, int start, int stop, int step)
{
    self.current = start;
    self.stop = stop;
    self.step = step;
}

fn bool Range.next(&self, int* out) { ... }
```

Use `&self` when you mutate or when the struct is large; plain `self` (by value) for
small read-only receivers.

→ [Ch. 10 — Functions](../10-functions.md)

### The out-parameter

```c3
fn bool Range.next(Range* r, int* out)
```

This is the C signature: return a flag, write the value through a pointer. It works,
but C3 has a better option — an optional:

```c3
fn int? Range.next(&self)
{
    if (self.current >= self.stop) return ITERATION_DONE~;
    int value = self.current;
    self.current += self.step;
    return value;
}
```

```c3
excuse ITERATION_DONE;

Range r;
r.init(0, 10, 2);

while (try x = r.next())
{
    io::printfn("x = %d", x);
}
```

No out-parameter, no separate flag, and `while (try ...)` reads cleanly. This is the
shape the standard library uses — `List.pop()` returns `Type?`,
`StringIterator.next()` returns `Char32?`, `Splitter.next()` returns `String?`.

→ [Ch. 12 — Optionals and Faults](../12-optionals-and-faults.md)

## Version 2 — making `foreach` work

To integrate with the language rather than sit beside it, implement the subscript
operator family:

```c3
module lazy;

import std::io;

struct Range
{
    int start;
    int stop;
    int step;
}

fn Range range(int start, int stop, int step = 1) => { start, stop, step };

fn sz Range.len(&self) @operator(len)
{
    if (self.step == 0 || self.start >= self.stop) return 0;
    return (sz)((self.stop - self.start + self.step - 1) / self.step);
}

fn int Range.get(&self, sz i) @operator([])
{
    return self.start + (int)i * self.step;
}

fn void main()
{
    Range r = range(0, 10, 2);

    foreach (v : r)
    {
        io::printfn("v = %d", v);
    }

    foreach (i, v : r)
    {
        io::printfn("[%d] = %d", i, v);
    }

    foreach_r (v : r)
    {
        io::printfn("reversed: %d", v);
    }

    io::printfn("len  = %d", r.len());
    io::printfn("r[2] = %d", r[2]);
}
```

`foreach` needs `len` plus `[]`. Add `&[]` for by-reference iteration and `[]=` for
assignment:

```c3
fn int* Range.get_ref(&self, sz i) @operator(&[]) { ... }
fn void Range.set(&self, sz i, int v) @operator([]=) { ... }
```

> **Important for 0.8.7**: a type that declares **any** of `[]`, `&[]`, `[]=` or
> `len` no longer falls back to its underlying type for the others. `foreach`,
> indexing, `lengthof` and `.len` each require the specific overload they need, and
> the error names the missing one.
>
> The rule: **implement the whole family, or none of it.**

### `@operator(len)` does not give you `.len`

```c3
io::printfn("len = %d", r.len());      // the method — correct
io::printfn("len = %d", lengthof(r));  // also correct
io::printfn("len = %d", r.len);        // ERROR
```

```
error: A function name must be followed by '(' or preceded by '&'.
```

`.len` as a bare property belongs to the built-in array, slice and string types.
`@operator(len)` gets your type `foreach`, `foreach_r` and `lengthof` — which is
what it is for — but you still call the method as `r.len()`.

→ [Ch. 18 — Operator Overloading](../18-operator-overloading.md)

### A caveat on this design

Making `Range` indexable turns it from an *iterator* (stateful, single-pass) into a
*sequence* (stateless, random-access). That is the better design here, because a
range is computable at any index, and it is why `foreach_r` works for free.

For something genuinely single-pass — reading a file, consuming a network stream —
indexing is a lie. Use the optional-returning `next()` from version 1, or:

## Version 3 — a `@body` macro

If what you want is "run this code for each item", a macro taking a block avoids the
struct entirely:

```c3
module lazy;

import std::io;

macro @each_in(int $start, int $stop, int $step = 1; @body(value))
{
    for (int i = $start; i < $stop; i += $step)
    {
        @body(i);
    }
}

fn void main()
{
    int total = 0;

    @each_in(0, 10, 2; int v)
    {
        io::printfn("v = %d", v);
        total += v;              // `total` is a local of main — visible here
    };

    io::printfn("total = %d", total);
}
```

The block is the caller's code running in the caller's scope. It sees `total`
without any plumbing, can `return` from `main`, and can `break` an enclosing loop.

This is the thing lambdas cannot do, because C3 lambdas do not capture — they are
plain function pointers with no environment. That is why callback-taking library
functions need an explicit `any context`:

```c3
alias ElementTest = fn bool(Type* type, any context);
fn sz List.remove_using_test(&self, ElementTest filter, any context);
```

The standard library provides both interfaces for its maps, and the macro one is
noticeably nicer to use:

```c3
// function pointer: needs a context parameter
counts.remove_using_test(&predicate, &my_state);

// macro body: just works
counts.@each(; String word, usz n)
{
    if (n > threshold) found++;        // threshold and found are locals
};
```

→ [Ch. 15 — Macros](../15-macros.md)

## Which to write

| You want | Use |
|---|---|
| Random access, known length | `len` + `[]` overloads (version 2) |
| Single-pass, stateful consumption | a struct with `fn T? next()` (version 1) |
| "Do this for each item" | a `@body` macro (version 3) |
| A callback stored and called later | a function pointer + `any context` |

Versions 1 and 2 are not exclusive: the standard library's `HashMap` has
`iter()`/`next()` *and* `@each`, so callers pick.

## The standard library already has ranges

Before writing your own:

```c3
import std::collections::range;

Range{int} r = { 0, 10 };
foreach (v : r) { }
```

And for a plain counted loop, `for` is still shorter and clearer than anything above:

```c3
for (int i = 0; i < 10; i += 2) { }
```

Write an iterator when the *source* is interesting — a tree, a file, a parser — not
to avoid writing a `for` loop.

---

Next: [Allocators and `@pool`](07-allocators.md)
