# 3. From C to C3

This chapter is the whole language diffed against C. It is deliberately dense and
makes no attempt to be complete — each item links to the chapter that is.

If you read only one chapter of this manual, read this one.

---

## 3.1 The things that will bite you

Six differences look like C, compile like C, and mean something else. Learn these
first.

### Bitwise and shift bind tighter than arithmetic

C3 reorganised C's precedence: `& ^ |` sit on a **single** level above `+ -`, and
shifts sit above that. C puts shifts and bitwise operators *below* arithmetic, and
gives `&`, `^`, `|` three separate levels.

The good news is that C3 **refuses to guess** in the cases C gets most notoriously
wrong. These are compile errors, not silent reinterpretations:

```c3
int r = 1 | 2 ^ 3;        // error: You need to add explicit parentheses
int r = 1 & 2 | 3;        // error
int r = flags & MASK == MASK;   // error
```

```
error: You need to add explicit parentheses to clarify precedence.
```

So C's `a & b == c` wart cannot bite you — you are made to say which you meant.

**What does change silently** is mixing bitwise or shift with `+`/`-`, which C3
allows and evaluates differently from C:

| Expression | C3 | C |
|---|---|---|
| `1 + 2 ^ 3` | **2** — `1 + (2^3)` | 0 — `(1+2)^3` |
| `1 << 2 + 3` | **7** — `(1<<2) + 3` | 32 — `1 << (2+3)` |
| `8 >> 1 + 1` | **5** — `(8>>1) + 1` | 2 — `8 >> (1+1)` |

Those are measured, not inferred. So when porting C, the expressions to check are
ones that mix shifting or masking with addition — bit-packing code especially.
Redundant parentheses stay correct, and adding them is the right move.

Full table in [Appendix D](appendix-d-operators.md).

### `..` ranges are inclusive on both ends

```c3
int[5] a = { 10, 20, 30, 40, 50 };
int[] s = a[1..3];       // { 20, 30, 40 }  — THREE elements
```

Python, Go, Rust and JavaScript all treat the upper bound as exclusive. C3 does not.
`a[1..3]` is elements 1, 2 *and* 3.

If you want start-plus-length, there is a separate syntax using `:`

```c3
int[] s = a[1 : 3];      // start at 1, take 3 → { 20, 30, 40 }
```

which is usually the clearer of the two in buffer-manipulating code, because you
never have to compute `start + n - 1`.

### `^` is bitwise XOR, and `.len` is not a function call

```c3
int x = 2 ^ 3;           // 1, not 8. C3 has no power operator.
usz n = values.len;      // property, no parentheses
```

`.len` reads as a field on arrays, slices and strings — the built-in types.

Note that this does **not** extend to your own types. A type with an
`@operator(len)` method gets `foreach`, `lengthof(x)` and `x.len()`, but `x.len` as
a bare property is a compile error. See [Ch. 18](18-operator-overloading.md).

You will see `@operator(^)` used to fake a power operator in
numeric libraries; resist the temptation, because it keeps XOR's precedence, which
is *lower* than `*` and `/`. See [Ch. 18](18-operator-overloading.md).

### Arrays do not decay to pointers

```c3
int[3] a = { 1, 2, 3 };
int[3] b = a;            // copies all three elements
b[0] = 99;               // a is still { 1, 2, 3 }
```

`int[3]` is a value type. Passing one to a function copies it. The size is part of
the type, so `int[3]` and `int[4]` are unrelated types and neither is assignable to
the other.

To get C's behaviour — pass a reference to the data — use a slice:

```c3
fn void process(int[] data) { /* data.ptr and data.len */ }

process(a[..]);          // explicit: make a slice over the whole array
```

### Local variables are zero-initialised

```c3
int a;                   // 0, guaranteed
int b @noinit;           // indeterminate, C behaviour
```

This removes an entire bug class at a usually-free cost, since the optimiser deletes
dead stores. Use `@noinit` for large hot buffers you are about to overwrite anyway,
and measure before assuming you need it.

### `printf` has no length modifiers

C3's formatter receives typed arguments, so the type does not need to be encoded in
the format string:

```c3
long  big = 10_000_000_000;
double d  = 2.718281828;

io::printfn("%d %f", big, d);      // correct
io::printfn("%ld %lf", big, d);    // compile error
```

There is no `%u`, `%ld`, `%lf`, `%zu` or `%llu`. `%d` prints any integer, signed or
unsigned, of any width. The full set is `d x X o O b B a A f F e E g G c s p h H` —
see [Ch. 22](22-standard-library-tour.md).

The good news is that the format string is **checked at compile time** when it is a
literal, because `printf` and friends carry the `@format` attribute. You get a real
diagnostic, not silent garbage:

```
error: Unexpected escape sequence '%l' in format declaration.
error: Format strings do not support '%u'. if you want to print an unsigned
       number, just use '%d'.
```

The check only applies to literals. A format string computed at runtime cannot be
checked, and a bad specifier then prints the text `<BAD FORMAT>` into the output
instead.

This is a common source of broken examples online, because it is exactly the kind of
thing a C programmer writes without thinking — but the compiler will catch it for
you.

---

## 3.2 Syntax, side by side

### Functions

```c
// C
int add(int a, int b) { return a + b; }
static void helper(void) { }
```

```c3
// C3
fn int add(int a, int b) { return a + b; }
fn void helper() @local { }

fn int add(int a, int b) => a + b;    // short form for single expressions
```

`fn` always comes first. `void` in a parameter list is not a thing — empty is empty.
Visibility is an attribute rather than a storage class: `@local` is file-private,
`@private` is module-private, and the default is module-public.

### Types

| C | C3 |
|---|---|
| `int8_t`, signed `char` | `ichar` |
| `uint8_t`, `unsigned char` | `char` |
| `int16_t`, `short` | `short` |
| `uint16_t` | `ushort` |
| `int32_t`, `int` | `int` |
| `uint32_t` | `uint` |
| `int64_t`, `long long` | `long` |
| `uint64_t` | `ulong` |
| `__int128` | `int128`, `uint128` |
| `size_t` | `usz` |
| `ptrdiff_t`, `ssize_t` | `sz` |
| `intptr_t`, `uintptr_t` | `iptr`, `uptr` |
| `float`, `double` | `float`, `double` |
| `_Float16` | `float16`, `bfloat` |
| `__float128` | `float128` |
| `_Bool` | `bool` |

> **Different from C**: `char` is **unsigned** 8-bit in C3, always, on every
> platform. The signed 8-bit type is `ichar`. If you are translating C that relies
> on `char` being signed, this will change behaviour silently.

Integer widths are fixed by the language, not by the platform: `long` is 64 bits
everywhere. For C interop there are separate `CInt`, `CLong`, `CChar` and friends in
`std::core::cinterop` that track the platform's C ABI — use those in `extern`
declarations. See [Ch. 21](21-c-interop.md).

> **Changed in 0.8**: the signed size type was renamed `isz` → `sz`.

### Structs

```c
// C
typedef struct { char *name; int age; } Person;
Person p = { .name = "Ash", .age = 15 };
```

```c3
// C3
struct Person
{
    String name;
    int age;
}

Person p = { .name = "Ash", .age = 15 };
```

No `typedef`, no trailing semicolon after the closing brace, and the name is usable
as a type immediately. Designated initialisers work as in C99, and any field you
omit is zeroed.

### Enums

```c3
enum Colour
{
    RED,
    GREEN,
    BLUE
}

Colour c = RED;             // unqualified inside the declaring module
Colour c = Colour.RED;      // explicit
```

Enums are proper types, not integer aliases. They do not implicitly convert to
integers in arithmetic — use `.ordinal`. They *do* implicitly convert when used as
an array index, which is the case that actually comes up.

C3 enums can also carry associated values, which C cannot:

```c3
enum Status : (String label, int code)
{
    OK        { "fine",    200 },
    NOT_FOUND { "missing", 404 },
    ERROR     { "broken",  500 }
}

io::printn(NOT_FOUND.label);    // "missing"
```

See [Ch. 8](08-aggregate-types.md).

### Pointers and member access

```c3
Person* p = &person;
p.name                      // not p->name — C3 has no -> operator
(*p).name                   // also works, rarely needed
```

`.` auto-dereferences through as many pointer levels as needed. `->` does not exist.

For a pointer to an *array*, there is a dedicated indexing form:

```c3
int[3]* pa = &arr;
int x = (*pa)[1];
int x = pa.[1];             // shorthand
```

### Casting

```c3
double d = (double)i;       // C-style casts, as in C
```

Casts are explicit and required more often than in C: there are no implicit
conversions between signed and unsigned integers, and no implicit narrowing.

> **Changed in 0.8**: implicit signed/unsigned conversion was removed. Code that
> compiled under 0.7 may now need explicit casts.

---

## 3.3 Replacements for C idioms

### Headers to modules

```c
// C: thing.h
#ifndef THING_H
#define THING_H
int thing_compute(int x);
#endif

// C: thing.c
#include "thing.h"
int thing_compute(int x) { return x * 2; }
```

```c3
// C3: thing.c3 — that's all of it
module thing;

fn int compute(int x) => x * 2;
```

```c3
// C3: user.c3
module app;
import thing;

fn void use() { int y = thing::compute(21); }
```

No header, no include guard, no forward declarations, no declaration-order
dependency. The module name supplies the `thing_` prefix you would have written by
hand. Multiple files can share one `module` name.

→ [Ch. 13](13-modules.md)

### Pointer-and-length pairs to slices

```c
// C
void sum(const int *data, size_t len);
sum(arr, sizeof arr / sizeof arr[0]);
```

```c3
// C3
fn int sum(int[] data)
{
    int total;
    foreach (v : data) total += v;
    return total;
}

sum(arr[..]);
```

The length travels with the pointer and cannot get out of step with it. In safe
builds, indexing is bounds-checked against it.

→ [Ch. 6](06-arrays-slices-vectors.md)

### `goto cleanup` to `defer`

```c
// C
int process(void) {
    FILE *f = fopen("in", "r");
    if (!f) return -1;
    char *buf = malloc(1024);
    if (!buf) goto close_f;
    /* ... */
    free(buf);
close_f:
    fclose(f);
    return 0;
}
```

```c3
// C3
fn void? process()
{
    File f = file::open("in", "r")!;
    defer (void)f.close();

    char[] buf = mem::new_array(char, 1024);
    defer free(buf);

    // ...
}
```

`defer` statements run on *every* exit from the scope, in reverse order of
declaration — normal fall-through, `return`, `break`, and fault propagation via `!`.

→ [Ch. 11](11-statements.md)

### `errno` and sentinel returns to optionals

```c
// C
int divide(int a, int b, int *out) {
    if (b == 0) { errno = EDOM; return -1; }
    *out = a / b;
    return 0;
}
```

```c3
// C3
excuse DIVISION_BY_ZERO;

fn int? divide(int a, int b)
{
    if (b == 0) return DIVISION_BY_ZERO~;
    return a / b;
}
```

Callers choose how to deal with it:

```c3
int x = divide(10, 2)!;        // propagate the fault to my caller
int y = divide(10, 0) ?? 0;    // substitute a default
int z = divide(10, 2)!!;       // panic if it failed (assert-like)

if (catch err = divide(10, 0))      // handle it here
{
    io::printfn("failed: %s", err);
}
```

The failure is in the type signature, so it cannot be ignored by accident, and there
is no out-parameter.

→ [Ch. 12](12-optionals-and-faults.md)

### The preprocessor to macros and `$` statements

```c
// C
#define MAX(a, b) ((a) > (b) ? (a) : (b))     // evaluates twice
#ifdef DEBUG
  #define LOG(x) printf("%s\n", x)
#else
  #define LOG(x)
#endif
```

```c3
// C3
macro max(a, b)
{
    var $Type = $Typeof(a);
    $Type x = a;      // each argument evaluated exactly once
    $Type y = b;
    return x > y ? x : y;
}

macro log(x)
{
    $if $feat(DEBUG):
        io::printn(x);
    $endif
}
```

Macro bodies are parsed and type-checked C3 code with their own scope. There is no
textual substitution, so there are no parenthesisation hazards and no accidental
double evaluation unless you write it.

`$if`, `$for`, `$foreach` and `$switch` are compile-time control flow over real
code, replacing `#if` without a separate, untyped preprocessor language.

→ [Ch. 15](15-macros.md), [Ch. 16](16-compile-time.md)

### `void*` containers to generic modules

```c
// C
typedef struct { void **items; size_t len, cap; } Vec;
```

```c3
// C3
import std::collections::list;

alias IntList = List{int};

IntList numbers;
numbers.init(mem);
defer numbers.free();

numbers.push(42);
int first = numbers[0];        // typed, no cast
```

Generic modules are monomorphised at compile time: one specialised copy per
instantiation, no boxing, no `void*`, no runtime type checks.

→ [Ch. 19](19-generics.md)

### Hand-rolled arenas to the temp allocator

```c3
@pool()
{
    String msg = string::tformat("user %d: %s", id, name);
    io::printn(msg);
};   // every t-allocation made in this block is released here
```

Functions prefixed `t` (`tformat`, `tcopy`, `tsplit`, `talloc_array`, ...) allocate
from the thread's current temp allocator. `@pool()` marks a scope; on exit the whole
batch is reclaimed in one operation.

The rule: **nothing allocated inside a `@pool` may outlive it.** No `free` calls, no
leaks, no fragmentation — but you must not stash a pointer to temp memory in
anything longer-lived.

→ [Ch. 14](14-memory-and-allocators.md)

### `assert` plus hopeful comments to contracts

```c3
<*
 Look up a user by index.

 @param [&in] users : "the user table, must not be empty"
 @param index : "position in the table"
 @require index < users.len : "index out of range"
 @ensure return.id != 0
*>
fn User lookup(User[] users, usz index)
{
    return users[index];
}
```

The contract is checked at runtime in safe builds, is visible to the compiler for
diagnostics, and is extracted by `c3c docgen` as documentation. One statement of
intent, three uses.

→ [Ch. 17](17-contracts.md)

---

## 3.4 Identifier case is part of the grammar

This is the single structural idea that makes C3's parser simpler than C's, and it
is worth understanding early because the error messages assume you know it.

The *shape* of an identifier determines its token class:

| Shape | Example | Class | Used for |
|---|---|---|---|
| starts lowercase | `my_value` | identifier | functions, variables, fields, module names |
| starts uppercase, has at least one lowercase | `MyType` | type identifier | types |
| starts uppercase, no lowercase | `MY_CONST` | const identifier | constants, enum values, faults |

These are *enforced*, not conventions:

```c3
struct person { }          // error: type names must start with an uppercase letter
fn void DoThing() { }      // error: function names must start with lower case
module MyModule;           // error: module names must be all lower case
```

A type name must also contain at least one lowercase letter, so `FOO` can never be
read as a type.

Because of this, the parser always knows whether a name is a type, a value or a
constant without consulting a symbol table — which is exactly the information C's
grammar lacks, and the reason `(x)*y` is ambiguous in C and not in C3.

Three further sigils extend the scheme:

| Prefix | Example | Meaning |
|---|---|---|
| `$` | `$foo`, `$Type`, `$FOO` | compile-time value, type or constant |
| `#` | `#expr` | macro parameter taken unevaluated, as an expression |
| `@` | `@swap`, `@Json` | macro or attribute-macro |

→ [Ch. 4](04-lexical-structure.md)

---

## 3.5 Quick reference table

| Concept | C | C3 |
|---|---|---|
| Function | `int f(int a)` | `fn int f(int a)` |
| Expression function | — | `fn int f(int a) => a + 1;` |
| Pointer member | `p->x` | `p.x` |
| Array-pointer index | `(*p)[1]` | `p.[1]` |
| Struct declaration | `typedef struct {...} S;` | `struct S {...}` |
| Trailing `;` after type | required | not used |
| Namespacing | name prefixes | `module` / `import`, `::` |
| Visibility | `static` | `@local`, `@private` |
| Array parameter | `int *a, size_t n` | `int[] a` |
| Array length | `sizeof a / sizeof a[0]` | `a.len` |
| Size of type | `sizeof(int)` | `int::size` |
| Alignment | `_Alignof(T)` | `T::alignment` |
| Type alias | `typedef int Id;` | `alias Id = int;` |
| New distinct type | — | `typedef Id = int;` |
| Signed 8-bit | `signed char` | `ichar` |
| Unsigned 8-bit | `unsigned char` | `char` |
| `size_t` | `size_t` | `usz` |
| Loop over array | `for (i = 0; i < n; i++)` | `foreach (v : arr)` |
| With index | — | `foreach (i, v : arr)` |
| Reverse | — | `foreach_r (v : arr)` |
| Switch fallthrough | implicit (omit `break`) | explicit `nextcase` |
| Cleanup | `goto cleanup` | `defer` |
| Error signalling | `errno`, sentinels | optionals (`T?`) |
| Conditional compilation | `#ifdef` | `$if`, `@if` |
| Macros | `#define` | `macro` |
| Uninitialised local | default | `@noinit` |
| Zeroed local | `= {0}` | default |
| String literal type | `char *` | `String` (a slice) |
| C string | `char *` | `ZString` |
| Printing | `printf("%zu", n)` | `io::printfn("%d", n)` |

> **Changed in 0.8**: type properties moved from `.` with an `of` suffix to `::`.
> `int.sizeof` is now `int::size`, `T.alignof` is `T::alignment`. Older tutorials
> use the old form.

---

Next: [Lexical Structure](04-lexical-structure.md)
