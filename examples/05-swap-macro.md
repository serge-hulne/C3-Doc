# Example 5 — A Swap Macro

A small macro that cannot be a function, and what it teaches about C3's macro
system.

## Source

`swap.c3`

```c3
module swapdemo;

import std::io;

macro void @swap(#x, #y)
{
    var t = #x;
    #x = #y;
    #y = t;
}

fn void main()
{
    String a = "Hello";
    String b = "World";

    io::printfn("%s %s", a, b);
    @swap(a, b);
    io::printfn("%s %s", a, b);
}
```

```sh
c3c compile-run swap.c3
```

```
Hello World
World Hello
```

## Why this cannot be a function

A function receives *values*. Assigning to a parameter changes the local copy:

```c3
fn void broken_swap(String x, String y)
{
    String t = x;
    x = y;
    y = t;              // callers see nothing
}
```

The C solution is pointers, which pushes the `&` onto every call site and does not
generalise over types:

```c3
fn void swap_strings(String* x, String* y) { ... }
swap_strings(&a, &b);
```

The macro takes the *expression* instead, so `#x = #y` is an assignment at the call
site, to whatever was passed.

## The `#` parameter

```c3
macro void @swap(#x, #y)
```

`#x` is an **expression parameter**: the macro receives the unevaluated expression
and substitutes it wherever `#x` appears. That is what makes it assignable, and it
works on anything assignable:

```c3
@swap(a, b);                 // variables
@swap(arr[i], arr[j]);       // array elements
@swap(p.x, p.y);             // struct fields
@swap(*ptr1, *ptr2);         // through pointers
```

Compare with the other parameter kinds:

| Form | Receives | Evaluated |
|---|---|---|
| `x` | a value | once, before the body |
| `#x` | an expression | **at each use in the body** |
| `$x` | a compile-time constant | at compile time |
| `$Type` | a type | at compile time |
| `@body` | a block of caller code | where `@body()` is called |

→ [Ch. 15 — Macros](../15-macros.md)

## `var` — inferred local type

```c3
var t = #x;
```

`var` infers the type from the initialiser, so the macro works for any type without
being generic. For an explicit type you would need `$Typeof`:

```c3
macro void @swap(#x, #y)
{
    var $Type = $Typeof(#x);
    $Type t = #x;
    #x = #y;
    #y = t;
}
```

`var` is the shorter form of the same thing, and is the right default in a macro.

## The `@` in the name

```c3
macro void @swap(#x, #y)       // declared with @
@swap(a, b);                    // must be called with @
```

This is enforced: a macro declared `@swap` can only be called as `@swap(...)`, and
one declared `swap` can only be called as `swap(...)`.

The convention, which the standard library follows, is to use `@` when the macro
does something a function could not:

| Use `@` when it | Example |
|---|---|
| mutates its arguments | `@swap` |
| takes a trailing block | `@pool`, `@scope` |
| does not evaluate arguments normally | `@catch`, `@expect` |
| declares things in the caller's scope | |

So `@` at a call site is a warning to the reader: *something non-obvious happens
here*. That is exactly the information C's `#define` fails to convey — `SWAP(a, b)`
and `max(a, b)` look identical in C and behave completely differently.

## Re-evaluation — the real hazard

`#x` is substituted as an expression, so it is evaluated **every time it appears**.
The body uses `#x` three times:

```c3
var t = #x;        // 1
#x = #y;           // 2
#y = t;
```

So:

```c3
@swap(arr[i++], arr[j]);      // i is incremented more than once
```

This is C's double-evaluation problem — but with a difference: in C3 it is visible
in the macro's definition, and you can fix it. Here is the standard library's actual
`@swap`:

```c3
<*
 Swap two variables
 @require $defined(#a = #b, #b = #a) : `The values must be mutually assignable`
*>
macro void @swap(#a, #b) @builtin
{
    $if $defined(&#a, &#b):
        var aptr = &#a;        // take each address exactly ONCE
        var bptr = &#b;
        var temp = *aptr;
        *aptr = *bptr;
        *bptr = temp;
    $else
        // fallback for things whose address cannot be taken,
        // such as a bitstruct field or a vector component
        var temp = #a;
        #a = #b;
        #b = temp;
    $endif
}
```

Three techniques worth copying:

**1. Bind the address once.** `var aptr = &#a;` evaluates the subexpression a single
time; everything afterwards goes through the pointer. This is the general fix for
re-evaluation.

**2. `$defined` to probe.** `$defined(&#a, &#b)` asks at compile time "can I take
the address of both of these?" — some lvalues, like a bitstruct field or a vector
swizzle, are assignable but have no address. The macro adapts rather than failing.

**3. A contract for the error message.** `@require $defined(#a = #b, #b = #a)` is
the important line. Without it, `@swap(compute(), x)` fails somewhere inside the
expansion with a confusing message about assigning to an rvalue. With it:

```
The values must be mutually assignable
```

pointing at your call site.

> **This is the single most valuable habit when writing macros.** A `@require` with
> `$defined` is the difference between a macro other people can use and one they
> cannot debug. → [Ch. 17 — Contracts](../17-contracts.md)

## Related standard library macros

Since `@swap` is `@builtin`, you do not need to write it:

```c3
@swap(a, b);                  // already available, no import
```

A near relative, `@scope`, shows the `@body` parameter instead:

```c3
<*
 @require $defined(#variable = #variable) : `Expected an actual variable`
*>
macro void @scope(#variable; @body) @builtin
{
    var temp = #variable;
    defer #variable = temp;
    @body();
}
```

```c3
int depth = 0;

@scope(depth)
{
    depth = 10;
    recurse();
};                    // depth is back to 0
```

Save a variable, run the caller's block, restore it. The block is caller code
running in the caller's scope — it can see the caller's locals, `return` from the
enclosing function, and `break` an enclosing loop. That is what `@pool`,
`mem::@scoped` and `@stack_mem` are all built on.

Note the trailing `;` on `};` — `@scope(depth) { ... }` is a macro *call*, not a
control structure, so the statement ends with a semicolon like any other call. This
catches people out constantly.

→ [Ch. 4 — Lexical Structure](../04-lexical-structure.md)

## Macro or function?

Write a **function** unless you need one of:

- to assign to an argument → `#x`
- a type as a parameter → `$Type`
- a block of caller code → `@body`
- the expression rather than its value (lazy evaluation, `$defined` probing)
- compile-time branching on argument types

```c3
// Function: fine. Nothing here needs a macro.
fn int clamp(int v, int lo, int hi) => v < lo ? lo : v > hi ? hi : v;

// Macro: needed — assigns to its arguments.
macro void @swap(#a, #b);

// Macro: needed — a type is a parameter.
macro new_array($Type, sz n);

// Macro: needed — takes caller code.
macro void @pool(sz reserve = 0; @body);
```

The failure mode is writing macros where functions would do: harder to read, harder
to step through in a debugger, and worse error messages for your callers. The
standard library's own ratio is a good guide — overwhelmingly functions, with macros
only where types or blocks must be parameters.

→ [Ch. 15 — Macros](../15-macros.md)

---

Next: [A Hand-Written Iterator](06-iterator.md)
