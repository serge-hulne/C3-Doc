# Example 2 — Values and Types

The basic types, how literals are written, and how to print them.

> **This example corrects a common mistake.** Most C3 tutorials covering this topic
> were written for 0.6 or 0.7 and use `%ld`, `%lf`, `%u` format specifiers and
> `_u32`-style literal suffixes. Neither works in 0.8.7. The details are at the
> bottom.

## Source

`values.c3`

```c3
module values;

import std::io;

fn void main()
{
    // ---- Integers ----
    ichar  i8v  = -128;           // signed 8-bit
    char   u8v  = 255;            // UNSIGNED 8-bit
    short  i16v = -32768;
    ushort u16v = 65535;
    int    a    = 5;
    uint   c    = 0xFF;
    long   b    = 10_000_000_000;
    ulong  big  = 18_446_744_073_709_551_615;

    // ---- Literal bases ----
    int dec = 1234;
    int hex = 0xFF;
    int oct = 0o777;              // NOT 0777 — see below
    int bin = 0b1010_1010;
    int sep = 1_000_000;          // _ is ignored

    // ---- Floats ----
    float  f = 3.14;
    double d = 2.718281828459;
    double e = 1.5e10;
    double h = 0x1.8p3;           // hex float, as C99

    // ---- Bool ----
    bool ready = true;
    bool done  = false;

    // ---- Characters, including multi-byte ----
    char   ch  = 'C';
    ushort ch2 = 'C3';            // 2 bytes packed into a ushort
    uint   ch4 = 'TEST';          // 4 bytes packed into a uint

    // ---- Printing: %d for every integer, whatever its width ----
    io::printfn("i8v   = %d", i8v);
    io::printfn("u8v   = %d", u8v);
    io::printfn("a     = %d", a);
    io::printfn("c     = %d", c);
    io::printfn("b     = %d", b);
    io::printfn("big   = %d", big);

    io::printfn("f     = %f", f);
    io::printfn("d     = %f", d);
    io::printfn("e     = %e", e);
    io::printfn("h     = %f", h);

    io::printfn("ready = %s", ready);
    io::printfn("ch    = '%c'", ch);
    io::printfn("ch2   = %d", ch2);
    io::printfn("ch4   = %d", ch4);

    io::printfn("hex   = 0x%X", hex);
    io::printfn("oct   = 0o%o", oct);
    io::printfn("bin   = 0b%b", bin);

    // ---- Type properties ----
    io::printfn("int::size      = %d", int::size);
    io::printfn("int::max       = %d", int::max);
    io::printfn("int::min       = %d", int::min);
    io::printfn("double::size   = %d", double::size);
    io::printfn("char::max      = %d", char::max);
}
```

```sh
c3c compile-run values.c3
```

```
i8v   = -128
u8v   = 255
a     = 5
c     = 255
b     = 10000000000
big   = 18446744073709551615
f     = 3.140000
d     = 2.718282
e     = 1.500000e+10
h     = 12.000000
ready = true
ch    = 'C'
ch2   = 17203
ch4   = 1413829460
hex   = 0xFF
oct   = 0o777
bin   = 0b10101010
int::size      = 4
int::max       = 2147483647
int::min       = -2147483648
double::size   = 8
char::max      = 255
```

## The integer types

| Type | Bits | Signed | C equivalent |
|---|---|---|---|
| `ichar` | 8 | yes | `int8_t` |
| `char` | 8 | **no** | `uint8_t` |
| `short` | 16 | yes | `int16_t` |
| `ushort` | 16 | no | `uint16_t` |
| `int` | 32 | yes | `int32_t` |
| `uint` | 32 | no | `uint32_t` |
| `long` | 64 | yes | `int64_t` |
| `ulong` | 64 | no | `uint64_t` |
| `int128` / `uint128` | 128 | | `__int128` |
| `usz` / `sz` | pointer | no / yes | `size_t` / `ptrdiff_t` |
| `iptr` / `uptr` | pointer | yes / no | `intptr_t` / `uintptr_t` |

> **`char` is unsigned in C3.** Always, on every platform. The signed 8-bit type is
> `ichar`. C leaves this implementation-defined; C3 picked a side, and it is the
> opposite of what most C programmers have internalised on x86 Linux. Code like
> `if (c < 0)` on a byte read from a file is never true in C3.

Widths are fixed by the language: `long` is 64 bits everywhere, including 32-bit
Windows where C's `long` is 32. For C interop, use `CInt`, `CLong` and friends from
`std::core::cinterop` — see [Ch. 21](../21-c-interop.md).

→ [Ch. 5 — Types](../05-types.md)

## Multi-character literals

```c3
char   c1 = 'A';                      // 1 byte
ushort c2 = 'AB';                     // 2 bytes
uint   c4 = 'ABCD';                   // 4 bytes
ulong  c8 = 'ABCDEFGH';               // 8 bytes
uint128 c16 = 'ABCDEFGHIJKLMNOP';     // 16 bytes
```

The bytes are packed big-endian in source order, so `'C3'` is
`0x43 << 8 | 0x33` = `0x4333` = 17203, and `'TEST'` is `0x54455354` = 1413829460.

The real use is magic numbers in binary formats:

```c3
const uint RIFF_MAGIC = 'RIFF';
const uint QOI_MAGIC  = 'qoif';

if (header.magic != QOI_MAGIC) return BAD_FORMAT~;
```

In C this needs a macro and is implementation-defined. Unicode is not permitted in a
multi-character literal — the compiler says so explicitly.

## Conversion rules

C3 is stricter than C, and the strictness catches real bugs:

```c3
int   i = 100;
long  l = i;          // OK — widening, same signedness
short s = i;          // ERROR — narrowing needs a cast
short s = (short)i;   // OK
uint  u = i;          // ERROR — signedness change needs a cast
uint  u = (uint)i;    // OK

char c = 200;
int  x = c + 1;       // 201 — c promotes to int, not uint
```

> **Changed in 0.8**: implicit signed/unsigned conversion was **removed**. This is
> the single biggest source of new errors when porting 0.7 code, and each one is a
> place C would have converted silently. The classic bug it prevents:
>
> ```c
> // C: vacuously true when len is unsigned and 0
> if (len - 1 >= 0) { ... }
> ```

`bool` is asymmetric: it does not implicitly convert *to* anything, but other types
convert *to* `bool` in a conditional:

```c3
int n = flag;            // ERROR
int n = (int)flag;       // OK
if (count) { }           // OK — conditionals convert implicitly
if (ptr) { }             // OK
bool b = count;          // ERROR — not a conditional position
```

So C's `if (n)` and `if (p)` work unchanged; what does not work is leaking a `bool`
into arithmetic.

## Format specifiers — the part tutorials get wrong

C3's formatter receives **typed** arguments, so the type is not encoded in the format
string. There are no length modifiers.

| Use | Not |
|---|---|
| `%d` for every integer, any width, signed or unsigned | `%u`, `%ld`, `%lld`, `%zu` |
| `%f` for both `float` and `double` | `%lf` |

```c3
long  big = 10_000_000_000;
ulong u   = 42;
double d  = 2.718;

io::printfn("%d %d %f", big, u, d);         // correct
io::printfn("%ld %u %lf", big, u, d);       // compile error
```

The compiler checks literal format strings, because the `printf` family carries the
`@format` attribute. The diagnostics are good:

```
error: Unexpected escape sequence '%l' in format declaration.
error: Format strings do not support '%u'. if you want to print an unsigned
       number, just use '%d'.
```

The check cannot apply to a format string built at runtime:

```c3
String fmt = "runtime=[%ld]";
io::printfn(fmt, big);              // compiles; prints runtime=[<BAD FORMAT>d]
```

So keep format strings literal where you can, and you get the checking for free.
You can add `@format(n)` to your own functions to extend it to them.

The full set:

| Specifier | Prints |
|---|---|
| `%d` | any integer |
| `%x` `%X` | hexadecimal |
| `%o` `%O` | octal |
| `%b` `%B` | binary |
| `%f` `%F` | fixed-point float |
| `%e` `%E` | scientific |
| `%g` `%G` | shorter of the two |
| `%a` `%A` | hexadecimal float |
| `%c` | character |
| `%s` | string, or anything `Printable`. A plain struct prints its type and address, not its fields |
| `%p` | pointer |
| `%h` `%H` | byte buffer as hex |

Flags (`0 - + # space`), width and precision work as in C, and either may be `*` to
take the value from the argument list.

Note `%s` on a `bool` prints `true`/`false`, so the C idiom
`flag ? "true" : "false"` is unnecessary.

→ [Ch. 7 — Strings](../07-strings.md)

## Literal suffixes — also changed

> **Changed in 0.8**: the explicit-width suffixes `i8`–`i64` and `u8`–`u64` were
> **removed**. Code from 0.6/0.7-era tutorials does not compile:
>
> ```c3
> uint c = 0xff_u32;        // ERROR in 0.8.7
> long b = 9999i64;         // ERROR in 0.8.7
> ```
>
> Use the assignment target, a cast, or one of the surviving suffixes:
>
> ```c3
> uint c = 0xFF;            // inferred from the target
> uint c = (uint)0xFF;
> uint c = 0xFFu;
> long b = 9999;
> long b = 9999L;
> ```

The suffixes that remain, case-insensitive:

| Suffix | Effect |
|---|---|
| `u` | unsigned |
| `l`, `ll` | long |
| `ul`, `ull` | unsigned long |
| `f` | float (floating-point literals only) |
| `d` | double (floating-point literals only) |

A literal may not end in `_`, and an integer suffix on a float literal is an error.

## Octal

```c3
int oct = 0o777;         // 511
int not_oct = 0777;      // 777 — decimal!
```

> **Different from C**: a leading zero is not octal. C3 requires the explicit `0o`
> prefix, which removes one of C's genuinely bad decisions. When porting C, check
> every literal with a leading zero — file permission constants especially.

There is no octal escape in strings either; use `\x41` rather than `\101`.

## Zero initialisation

```c3
int a;              // 0, guaranteed
int[256] buf;       // all zeros
Person p;           // all fields zeroed
int b @noinit;      // indeterminate — C behaviour, opt in
```

Locals are zero-initialised. The optimiser removes the dead stores in most cases, so
this is usually free; use `@noinit` for a large buffer you are about to overwrite,
and measure before assuming you need it.

→ [Ch. 5 — Types](../05-types.md), [Ch. 4 — Lexical Structure](../04-lexical-structure.md)

---

Next: [Modules](03-modules.md)
