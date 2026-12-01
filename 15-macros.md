# 15. Macros

C3 macros are not the preprocessor. A macro body is parsed, scoped and type-checked
C3 code. There is no textual substitution, which means none of C's macro hazards
exist: no parenthesisation bugs, no double evaluation unless you ask for it, no
namespace pollution, no debugging of expanded text.

What they give you over a function is the ability to work with *unevaluated
expressions*, *types*, and *blocks of caller code*.

## 15.1 The simplest case

```c3
macro int square(int x)
{
    return x * x;
}

int y = square(5);          // 25
```

This is a function that is always inlined. If that is all you need, write a
function with `@inline` instead — the optimiser does not need help here. Macros earn
their keep when a function cannot express what you want.

### Why not `#define`

```c
#define MAX(a, b) ((a) > (b) ? (a) : (b))
int m = MAX(i++, j);         // i is incremented twice
```

```c3
macro max(a, b)
{
    var $Type = $Typeof(a);
    $Type x = a;             // evaluated once
    $Type y = b;             // evaluated once
    return x > y ? x : y;
}

int m = max(i++, j);         // i is incremented once
```

The macro binds its arguments to real local variables with real types, in its own
scope. The `var $Type = $Typeof(a)` line infers the type at compile time, so this
one macro works for every numeric type without becoming untyped.

## 15.2 Parameter kinds

This is the core of the system. A macro parameter's *sigil* determines when and how
its argument is evaluated.

| Form | Name | Argument is | Evaluated |
|---|---|---|---|
| `x` | value | a value | once, at the call, before the body |
| `#x` | expression | an unevaluated expression | every time `#x` appears in the body |
| `$x` | compile-time value | a constant | at compile time |
| `$Type` | compile-time type | a type | at compile time |
| `@body` | trailing block | a block of caller code | wherever `@body()` is called |

### Value parameters

```c3
macro int double_it(int x) => x * 2;
```

Behaves exactly like a function parameter. Use it unless you need something else.

### `#` — expression parameters

`#x` receives the *expression*, not its value, and re-evaluates it at each use. This
is what lets a macro assign to its argument:

```c3
macro void @swap(#x, #y)
{
    var t = #x;
    #x = #y;
    #y = t;
}

String a = "Hello";
String b = "World";
@swap(a, b);               // a == "World", b == "Hello"
```

A function cannot do this without pointers; a C macro can do it but will break on
`SWAP(arr[i++], arr[j])`.

Because `#x` is substituted as an expression, it works on anything assignable:

```c3
@swap(arr[i], arr[j]);
@swap(p.x, p.y);
@swap(map["a"], map["b"]);
```

But note that re-evaluation is real. `@swap(arr[i++], arr[j])` *would* increment
twice, because `#x` appears three times in the body. The difference from C is that
you can see this in the macro's definition, and you can guard against it:

```c3
macro void @swap(#a, #b) @builtin
{
    $if $defined(&#a, &#b):
        var aptr = &#a;        // take the address ONCE
        var bptr = &#b;
        var temp = *aptr;
        *aptr = *bptr;
        *bptr = temp;
    $else
        // fall back for things whose address cannot be taken
    $endif
}
```

That is the standard library's actual `@swap`, and it is the pattern to copy: use
`#` to get the lvalue, then immediately bind its address so the expression is
evaluated once.

`$defined(...)` asks whether an expression would compile — see
[Ch. 16](16-compile-time.md).

### `$` — compile-time parameters

A `$`-prefixed parameter must be a compile-time constant, and is available to
compile-time control flow inside the body:

```c3
macro void repeat($N, #stmt)
{
    $for var $i = 0; $i < $N; $i++:
        #stmt;
    $endfor
}

repeat(3, io::printn("hi"));     // emits three calls, no loop
```

```c3
macro @expect(#value, expected, $probability = 1.0) @builtin
```

Compile-time parameters can have defaults, like any parameter.

### `$Type` — type parameters

```c3
macro usz size_of($Type) => $Type::size;

macro $Type* alloc_one($Type)
{
    return mem::new($Type);
}

Person* p = alloc_one(Person);
```

This is how `mem::new_array($Type, sz elements)` works: the type is a parameter, so
one macro serves every type with no `void*` and no size argument to get wrong.

### `@body` — taking a block

The most distinctive feature. A macro can take a trailing block of the caller's code
and decide when, whether and how often to run it.

The declaration puts `@body` after a semicolon in the parameter list:

```c3
macro void @scope(#variable; @body)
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
};                    // depth is restored to 0 here
```

That is the standard library's `@scope`: save a variable, run the block, restore it.
The block is the caller's code, running in the caller's scope — it can `return` from
the enclosing function, `break` an enclosing loop, and see the caller's locals.

This is how `@pool` works:

```c3
macro void @pool(sz reserve = 0; @body) @builtin
{
    PoolState state = allocators::push_pool(reserve) @inline;
    defer { allocators::pop_pool(state) @inline; }
    @body();
}
```

and `@scoped`, and `@stack_mem`, and the iteration macros.

### `@body` with parameters

A body can take arguments, which the macro supplies. This is how you write a custom
iterator:

```c3
macro HashMap.@each_entry(map; @body(entry))
{
    if (!map.count) return;
    foreach (Entry* entry : map.table)
    {
        while (entry)
        {
            @body(entry);
            entry = entry.next;
        }
    }
}

macro HashMap.@each(map; @body(key, value))
{
    map.@each_entry(; Entry* entry)
    {
        @body(entry.key, entry.value);
    };
}
```

Used as:

```c3
counts.@each(; String word, usz n)
{
    io::printfn("%s: %d", word, n);
};
```

The caller declares the block's parameters after the `;`. Note the nested call in
`@each`: when you pass a body to another macro you write `other.@macro(; params)`
followed by the block.

This is the mechanism that gives you *capturing* callbacks, which lambdas cannot do
because they have no environment:

```c3
// Lambda: no capture. Needs an explicit context parameter.
list.remove_using_test(&predicate, &my_state);

// Macro body: the block IS caller code, so it sees everything.
my_collection.@each(; Item item)
{
    if (item.id == target_id) found = true;     // `found` and `target_id` are locals
};
```

If you are writing an API where callbacks need access to local state, a `@body`
macro is almost always the better interface than a function pointer plus `any`.

## 15.3 Naming: when to use `@`

A macro whose name begins with `@` **must** be called with the `@`; one without
cannot be. This is enforced, and it is a deliberate signalling mechanism.

The convention, which the standard library follows consistently:

| Use `@` when the macro | Example |
|---|---|
| takes a trailing block | `@pool`, `@scope`, `@stack_mem` |
| mutates its arguments | `@swap` |
| does not evaluate its arguments normally | `@catch`, `@ok`, `@expect` |
| declares things in the caller's scope | |
| is otherwise not function-like | `@sizeof`, `@typeid` |

Use a plain name when the macro behaves exactly like a function and is only a macro
for typing reasons:

```c3
macro new_array($Type, sz elements)        // no @ — function-like
macro void @pool(sz reserve = 0; @body)    // @ — takes a block
```

The point is that `@` at a call site tells the reader "something non-obvious happens
here", which is precisely the information C macros fail to convey.

## 15.4 Macro return values

A macro's return type may be declared or inferred:

```c3
macro int explicit(int x) => x * 2;
macro inferred(x) => x * 2;              // return type from the body
macro void does_nothing() { }
```

An inferred macro adapts to its argument types, which is usually what you want for a
numeric helper. Declare the type when you want to pin it down.

`return` inside a macro returns from the *macro*, not the enclosing function — with
one exception: code inside a `@body()` block belongs to the caller, so a `return`
there returns from the caller's function.

```c3
macro find_first(items; @body(item))
{
    foreach (item : items)
    {
        @body(item);          // if the caller's block returns, the FUNCTION returns
    }
    return false;             // returns from the macro
}

fn bool has_negative(int[] values)
{
    find_first(values; int v)
    {
        if (v < 0) return true;      // returns from has_negative
    };
    return false;
}
```

This is powerful and occasionally surprising. It is also exactly what makes
`@pool { ... return x; }` behave the way you expect.

## 15.5 Macro methods

A macro can be a method, with the same `Type.name` syntax as a function:

```c3
macro Type List.@item_at(&self, sz index) @operator([])
{
    return self.entries[index];
}

macro bool int.is_even(self) => self % 2 == 0;
```

Macro methods can even implement operator overloads, as the first example shows.

## 15.6 Contracts on macros

Macros take contracts, and this is where they become genuinely safe:

```c3
<*
 Swap two variables.

 @require $defined(#a = #b, #b = #a) : `The values must be mutually assignable`
*>
macro void @swap(#a, #b) @builtin { ... }
```

The `@require` runs at compile time, so passing incompatible arguments produces
*your* error message rather than a confusing one from inside the expansion. This is
the single most valuable habit when writing macros for other people:

```c3
<*
 @require $defined(#variable = #variable) : `Expected an actual variable`
*>
macro void @scope(#variable; @body) @builtin { ... }
```

Without that line, `@scope(compute())` would fail somewhere inside the body with a
message about assignment. With it, you get "Expected an actual variable" pointing at
the call.

See [Ch. 17](17-contracts.md).

## 15.7 Attributes on macros

| Attribute | Effect |
|---|---|
| `@const` | the macro must fold to a compile-time constant |
| `@builtin` | available without an import (standard library only) |
| `@safemacro` | may be used where safety is enforced |
| `@local`, `@private` | visibility, as for functions |
| `@maydiscard`, `@nodiscard` | return-value handling |

```c3
macro sz @bitsizeof(#expr) @builtin @const => @sizeof(#expr) * 8;
```

`@const` is worth using on anything that should be usable in a constant expression —
it turns "this happened to fold" into a guarantee, and the compiler will tell you if
the body stops being foldable.

> **Changed in 0.8.7**: a `@const` macro may no longer return `void?`.

## 15.8 Variadic macros

```c3
macro void log_all(...)
{
    $for var $i = 0; $i < $vaarg.len; $i++:
        io::printn($vaarg[$i]);
    $endfor
}
```

`$vaarg` is the compile-time argument list:

```c3
$vaarg.len            // how many
$vaarg[$i]            // the i-th argument, as an expression
...$vaarg             // splat all of them into another call
...$vaarg[1..]        // splat a sub-range
$Typeof($vaarg[0])    // the i-th argument's type
```

> **Changed in 0.8**: `$vacount` → `$vaarg.len`, `$vasplat` → `...$vaarg`, and
> `$vaconst`, `$vaexpr`, `$vatype` were all removed. `$vaarg` now behaves as the old
> `$vaexpr` did. If you are reading pre-0.8 macro code, this is the biggest
> difference.

## 15.9 Limits

Worth knowing before you over-invest:

- **Iteration cap.** `--max-macro-iterations`, default 1048575. A runaway `$for`
  stops the build rather than hanging it.
- **Generic instance cap.** `--max-generic-instances`, default 4096 per
  instantiation (new in 0.8.7).
- **No partial application, no macro-returning-macro.** Macros are not values.
- **Hygiene is by scope, not renaming.** A macro body has its own scope, so its
  locals do not collide with the caller's. But `#x` substitution means the *caller's*
  names are visible where you use them, which is the intended behaviour and
  occasionally a surprise.
- **Error messages come from the expansion site.** Contracts are how you make them
  readable.

## 15.10 Macro or function?

Write a **function** when:

- the arguments are values and the types are known or generic over a module
  parameter;
- you want it to be callable through a function pointer;
- you want a single copy of the code.

Write a **macro** when:

- you need to assign to an argument (`#x`);
- you need a type as a parameter (`$Type`);
- you need to take a block of caller code (`@body`);
- you need the expression, not its value (lazy evaluation, `$defined` probing);
- you need compile-time branching on argument types.

```c3
// Function: fine.
fn int clamp(int v, int lo, int hi) => v < lo ? lo : v > hi ? hi : v;

// Macro: needed, because $Type is a parameter.
macro new_array($Type, sz n);

// Macro: needed, because it assigns to its arguments.
macro void @swap(#a, #b);

// Macro: needed, because it takes caller code.
macro void @pool(sz reserve = 0; @body);
```

The failure mode to avoid is writing macros where functions would do, because a
macro is harder to read, harder to debug, and produces worse error messages for your
callers. The standard library's own ratio is a reasonable guide: overwhelmingly
functions, with macros at the points where types or blocks must be parameters.

---

Next: [Compile-Time Execution and Reflection](16-compile-time.md)
