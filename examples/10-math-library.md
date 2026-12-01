# Example 10 — A Math Library

How to structure a multi-module library, bind libc, overload operators on a
primitive type — and one design decision worth arguing with.

This comes from a real `c3_math_lib` project of about 3,000 lines across twelve
files. It was written for C3 0.6/0.7, so the syntax here has been brought up to
0.8.7; the changes are listed at the end.

## Layout

```
c3_math_lib/
├── project.json
├── types.c3        module mathlib::types;        distinct scalar types
├── math_core.c3    module mathlib::core;         constants, abs/min/max/clamp/lerp
├── power.c3        module mathlib::power;        pow, sqrt, exp, log — libc bindings
├── trig.c3         module mathlib::trig;         sin, cos, tan, and inverses
├── vector.c3       module mathlib::vector;       Vec2, Vec3, Vec4
├── matrix.c3       module mathlib::matrix;       4x4 matrices
├── matnm.c3        module mathlib::matnm;        general NxM matrices
├── quaternion.c3   module mathlib::quaternion;
├── complex.c3      module mathlib::complex;
├── statistics.c3   module mathlib::stats;
├── test.c3
└── example.c3      module example;               a demo program
```

One module per file, all under a `mathlib::` prefix. Note that the module name need
not match the file name — `math_core.c3` declares `mathlib::core`, and
`statistics.c3` declares `mathlib::stats`. The compiler does not care; readers do,
so matching them is kinder.

## Binding libc

`power.c3`

```c3
module mathlib::power;

extern fn double pow(double base, double exponent);
extern fn double sqrt(double x);
extern fn double cbrt(double x);
extern fn double exp(double x);
extern fn double log(double x);
extern fn double log10(double x);
extern fn double log2(double x);
extern fn double expm1(double x);
extern fn double log1p(double x);
extern fn double hypot(double x, double y);
```

`extern fn` declares a C function. No header, no `#include`, no binding generator —
the declaration is the binding, and C3 uses the platform C ABI natively.

### Two things to improve here

**It needs `@link`.** On POSIX, the maths functions live in `libm`, so this only
links because something else pulled it in. Be explicit:

```c3
extern fn double pow(double base, double exponent) @link(env::POSIX, "m");
```

Repeating that gets tedious, so bundle it — which is exactly what the standard
library does:

```c3
attrmacro @MathLibc(name) = @cname(name), @link(env::POSIX, "m");

extern fn double pow(double base, double exponent) @MathLibc("pow");
extern fn double sqrt(double x) @MathLibc("sqrt");
```

**The declarations should be `@private`.** They are implementation detail; exposing
them means callers can reach past your API to raw libc.

```c3
extern fn double pow(double base, double exponent) @MathLibc("pow") @private;
```

→ [Ch. 21 — C Interoperability](../21-c-interop.md)

### Or just use the standard library

`std::math` already wraps all of this, generically over float widths:

```c3
import std::math;

math::sqrt(x)   math::pow(x, y)   math::exp(x)   math::log(x)
math::sin(x)    math::cos(x)      math::atan2(y, x)
math::abs(x)    math::clamp(v, lo, hi)   math::lerp(a, b, t)
math::PI        math::E
```

Writing your own is a reasonable exercise and a reasonable choice if you need a
freestanding build (`std::math::nolibc` also exists for that). For ordinary use,
prefer the library — it is generic over `float`/`double`/`float128`, where these
bindings are `double`-only.

## Operator overloading on vectors

`vector.c3`

```c3
module mathlib::vector;

struct Vec2
{
    double x;
    double y;
}

fn Vec2 vec2(double x = 0, double y = 0) => { x, y };

fn Vec2 Vec2.add(Vec2 a, Vec2 b) @operator(+) => { a.x + b.x, a.y + b.y };
fn Vec2 Vec2.sub(Vec2 a, Vec2 b) @operator(-) => { a.x - b.x, a.y - b.y };
fn Vec2 Vec2.mul(Vec2 v, double s) @operator(*) => { v.x * s, v.y * s };
fn Vec2 Vec2.div(Vec2 v, double s) @operator(/) => { v.x / s, v.y / s };
```

```c3
Vec2 a = vec2(1, 2);
Vec2 b = vec2(3, 4);
Vec2 c = (a + b) * 2.0;
```

**This is operator overloading used well.** `+`, `-`, `*` and `/` on a vector mean
exactly what any reader expects, and the existing precedence is correct for them —
`a + b * 2.0` multiplies first, which is what you want.

Default parameter values on `vec2(double x = 0, double y = 0)` give you `vec2()`,
`vec2(1)` and `vec2(1, 2)` from one declaration.

### Scalar on the left

```c3
Vec2 c = v * 2.0;       // works — @operator(*) has Vec2 on the left
Vec2 d = 2.0 * v;       // does NOT work
```

Scalar multiplication commutes, so declare it symmetric:

```c3
fn Vec2 Vec2.scale(Vec2 v, double s) @operator_s(*) => { v.x * s, v.y * s };
```

| Attribute | Means |
|---|---|
| `@operator(op)` | this type on the left |
| `@operator_r(op)` | this type on the **right** (reversed) |
| `@operator_s(op)` | symmetric — either side |

Use `@operator_s` when the operation commutes and `@operator_r` when it does not —
`2.0 / v` is not `v / 2.0`, so that one needs the reversed form written separately.

### Comparison

```c3
fn bool Vec2.equals(Vec2 a, Vec2 b) @operator(==) => a.x == b.x && a.y == b.y;
```

`@operator(==)` also provides `!=`. There is no separate `@operator(!=)` — it was
removed in 0.8, which closes the C++ loophole where `a == b` and `!(a != b)` can
disagree.

For floating-point vectors, exact equality is usually the wrong operation anyway:

```c3
fn bool Vec2.approx(Vec2 a, Vec2 b, double eps = 1e-9)
    => math::is_approx(a.x, b.x, eps) && math::is_approx(a.y, b.y, eps);
```

Leave `==` off a float vector unless you genuinely mean bitwise-equal, and give
callers `approx` instead.

### Consider the built-in vectors

C3 has SIMD vector types, which do all of this with no code at all:

```c3
import std::math::vector;

Vec3 a = { 1.0, 2.0, 3.0 };       // alias for float[<3>]
Vec3 b = { 4.0, 5.0, 6.0 };

Vec3 c = a + b;                    // element-wise, one instruction
Vec3 d = a * 2.0;                  // scalar broadcasts
float dot = a.dot(b);
float len = a.length();
Vec3 n = a.normalize();
Vec3 flipped = a.zyx;              // swizzle
```

`float[<3>]` maps onto SIMD registers and has arithmetic, swizzling and the
geometric operations built in. A hand-written `struct Vec3` of three `double`s gets
none of that.

Write your own when you need `double` precision or a layout matching an external
format; otherwise `float[<3>]` is both less code and faster.

→ [Ch. 6 — Arrays, Slices and Vectors](../06-arrays-slices-vectors.md)

## The `^` operator — the part to argue with

`types.c3` creates distinct scalar types purely to attach a power operator:

```c3
module mathlib::types;

import mathlib::power;

typedef Double = double;
typedef Float = float;

fn Double Double.pow(Double base, double exp) @operator(^)
{
    return (Double)power::pow((double)base, exp);
}

fn Float Float.pow(Float base, float exp) @operator(^)
{
    return (Float)(float)power::pow((double)base, (double)exp);
}
```

Used as:

```c3
Double x = (Double)2.0;
Double y = x ^ 3.0;        // 8.0
```

The intent is Fortran's and Python's `**`, and the motivation is good: `x ^ 3.0`
reads better than `power::pow(x, 3.0)` in dense numerical code.

**It works for that expression and is a trap in general.**

### Why

An overload changes an operator's *meaning*. It cannot change its *precedence* or
*associativity*. In C3, `^` is bitwise XOR, and the precedence levels, tightest
first, are:

| Level | Operators |
|---|---|
| multiplicative | `* / %` |
| shift | `<< >>` |
| **bit** | **`^` `\|` `&`** |
| orelse | `?? ?:` |
| additive | `+ -` |
| relational | `< > <= >= == !=` |

So `^` binds **looser** than `*` and `/`:

```c3
Double a = (Double)2.0;

Double r = a ^ 2.0 * 3.0;      // a ^ (2.0 * 3.0) = a⁶ = 64
                                // a reader expects (a²)·3 = 12
Double s = a ^ 2.0 + 1.0;      // (a ^ 2.0) + 1.0 = 5 — this one is fine
```

In every language with a real power operator, it binds *tighter* than `*` and is
*right*-associative. C3's `^` is looser and left-associative. So:

```c3
a ^ b ^ c        // C3: (a ^ b) ^ c       maths: a ^ (b ^ c)
```

Both of those disagree with what a mathematically-literate reader will assume, and
there is no diagnostic for either.

### What to do instead

```c3
typedef Double = inline double;

fn Double Double.pow(self, double exp) => (Double)power::pow((double)self, exp);

Double r = a.pow(2.0) * 3.0;        // unambiguous
Double t = a.pow(b.pow(c));         // explicit nesting
```

A method is three more characters and removes all doubt. Note `inline` on the
`typedef`, which lets a `Double` be passed where a `double` is wanted — see below.

If you keep the operator because the notation genuinely earns its place in your
domain — a defensible call for a numerics-heavy codebase — then:

1. Document the precedence hazard in a comment next to the overload.
2. Parenthesise **every** use.
3. Say so in the library's README, because users will not read the overload.

The general rule: **only overload an operator whose existing precedence suits the
operation.** `+`, `-`, `*`, `/` on vectors pass that test. `^` for exponentiation
does not.

→ [Ch. 18 — Operator Overloading](../18-operator-overloading.md),
[Appendix D](../appendix-d-operators.md)

## `typedef` and `inline`

```c3
typedef Double = double;           // as written
typedef Double = inline double;    // probably what you want
```

Without `inline`, `Double` and `double` are incompatible in both directions, so
every interaction needs a cast — which is why the original is full of
`(double)base` and `(Double)...`:

```c3
typedef Double = double;

Double x = (Double)2.0;
double raw = (double)x;            // cast required
double r = math::sqrt(x);          // ERROR — needs (double)x
```

With `inline`, the conversion *to* the underlying type is implicit while the
conversion *from* it stays explicit:

```c3
typedef Double = inline double;

Double x = (Double)2.0;
double raw = x;                    // fine
double r = math::sqrt(x);          // fine
Double back = raw;                 // still an error — good
```

That asymmetry is usually the right balance for a wrapper type: usable with existing
numeric functions, but a bare `double` cannot silently become a `Double`.

This is how the standard library defines `String`:

```c3
typedef String @constinit @weak = inline char[];
```

> **Changed in 0.7**: `distinct` was renamed `typedef`. The original code used
> `distinct Double = double;`.
>
> **And note the trap**: C3's `typedef` is *not* C's. C's `typedef` is C3's `alias`.
> → [Ch. 9](../09-typedef-and-alias.md)

## Doc comments that do nothing

Every file in the original opens like this:

```c3
/**
 * @file types.c3
 * @brief Distinct scalar types with power operator (^) support
 * @module mathlib::types
 */
```

**C3 ignores this entirely.** `/** ... */` is an ordinary block comment; the doc
comment delimiter is `<* ... *>`. So none of these are visible to `c3c docgen`, and
any `@param`/`@require` written inside one is dead text.

The same content as a real doc comment:

```c3
<*
 Distinct scalar types with a power operator.

 `Double` and `Float` wrap the built-in `double` and `float` so that `^` can be
 overloaded for exponentiation. Note that `^` keeps bitwise-XOR precedence, which
 is looser than `*` — parenthesise every use.
*>
module mathlib::types;
```

And on a function, where contracts become checkable:

```c3
<*
 Raise a base to a power.

 @param base : "the base"
 @param exp : "the exponent"
 @return "base raised to exp"
 @require base >= 0 || exp == (double)(long)exp : "negative base needs an integer exponent"
*>
fn double pow_checked(double base, double exp) { ... }
```

That `@require` is checked at runtime in safe builds, shows up in `docgen`, and is
visible to the compiler. The Javadoc version achieves none of it.

→ [Ch. 17 — Contracts](../17-contracts.md), [Ch. 4](../04-lexical-structure.md)

## Project organisation

What this library gets right:

**One module per concern.** `core`, `power`, `trig`, `vector`, `matrix`. A caller
imports only what it needs, and the names stay short at the use site
(`trig::sin`, `vector::vec2`).

**A common prefix.** Everything is `mathlib::*`, so nothing collides with the
standard library or with another dependency.

**A demo in the project.** `example.c3` is a `module example;` with a `main` that
exercises each area. That is a good pattern — it is documentation that cannot rot,
because it has to compile.

What would improve it:

**Mark the internals `@private`.** The `extern fn` declarations particularly.

**Add tests, not just a demo.** `example.c3` prints results for a human to eyeball.
`@test` functions assert them:

```c3
module mathlib::tests;

import std::core::test;
import mathlib::power;

fn void sqrt_is_correct() @test
{
    test::eq_approx(2.0, power::sqrt(4.0), places: 9);
    test::eq_approx(3.0, power::sqrt(9.0), places: 9);
}

fn void pow_handles_zero_exponent() @test
{
    test::eq_approx(1.0, power::pow(5.0, 0.0), places: 9);
}
```

```sh
c3c test
```

`eq_approx` with `places:` is the right comparison for floats; `test::eq` on a
`double` is asking for trouble.

**Build it as a library target** so consumers can depend on it:

```json
{
  "targets": {
    "mathlib": { "type": "static-lib", "sources": ["src"] },
    "example": { "type": "executable", "sources": ["example"], "depends-on": ["mathlib"] }
  }
}
```

→ [Ch. 24 — The Build System](../24-build-system.md), [Ch. 23 — Testing](../23-testing.md)

## 0.7 → 0.8 changes applied here

| Original | 0.8.7 |
|---|---|
| `distinct Double = double;` | `typedef Double = double;` |
| `def X = ...` | `alias X = ...` |
| `/** ... */` doc comments | `<* ... *>` |
| `int!` returns | `int?` |
| `T.sizeof` | `T::size` |

Full list in [Appendix E](../appendix-e-migration.md).

## Summary

| Decision | Verdict |
|---|---|
| One module per file, common prefix | good |
| `extern fn` for libc | good, but add `@link` and `@private` |
| `@operator(+ - * /)` on vectors | good — precedence suits the operation |
| `@operator_s` for scalar multiply | should be added |
| `@operator(^)` for power | **avoid** — precedence is wrong and silent |
| `typedef` without `inline` | add `inline` to cut the casts |
| `/** */` comments | not doc comments; use `<* *>` |
| Hand-written `Vec3` of doubles | consider `float[<3>]` instead |
| A demo instead of tests | add `@test` functions |

---

Next: [Type-Safe HTML Generation](11-html-components.md)
