# 5. Types

## 5.1 Integers

C3 fixes integer widths in the language. There is no `<stdint.h>`, because there is
nothing to abstract over.

| Type | Width | Signed | C equivalent |
|---|---|---|---|
| `ichar` | 8 | yes | `int8_t` |
| `char` | 8 | **no** | `uint8_t` |
| `short` | 16 | yes | `int16_t` |
| `ushort` | 16 | no | `uint16_t` |
| `int` | 32 | yes | `int32_t` |
| `uint` | 32 | no | `uint32_t` |
| `long` | 64 | yes | `int64_t` |
| `ulong` | 64 | no | `uint64_t` |
| `int128` | 128 | yes | `__int128` |
| `uint128` | 128 | no | `unsigned __int128` |

And four pointer-sized types:

| Type | Meaning | C equivalent |
|---|---|---|
| `usz` | unsigned size | `size_t` |
| `sz` | signed size | `ptrdiff_t` / `ssize_t` |
| `uptr` | unsigned pointer-width integer | `uintptr_t` |
| `iptr` | signed pointer-width integer | `intptr_t` |

> **Different from C**: `char` is unsigned. Always, on every platform. The signed
> 8-bit type is `ichar`. C leaves `char`'s signedness implementation-defined, which
> is a portability trap C3 closes by picking a side — but picking the opposite side
> from the one most C programmers have internalised on x86 Linux.
>
> This matters for code like `if (c < 0)` on a byte read from a file, which is never
> true in C3. Use `ichar` if you want sign extension.

> **Different from C**: `long` is 64 bits on every target, including 32-bit Windows
> where C's `long` is 32 bits. For C interop use the `cinterop` types below.

> **Changed in 0.8**: `isz` was renamed `sz`. `$sizeof` and related functions now
> return `sz` rather than `usz`.

### C interop integer types

When declaring an `extern` function you need the platform's C widths, not C3's
fixed ones. `std::core::cinterop` provides aliases that track the target ABI:

```c3
CChar  CShort  CInt  CLong  CLongLong
CUChar CUShort CUInt CULong CULongLong
CFloat CDouble CLongDouble
```

```c3
extern fn CInt printf(ZString format, ...);
extern fn CLong sysconf(CInt name);
```

Use these in `extern` declarations and C3's own types everywhere else. See
[Ch. 21](21-c-interop.md).

### Conversion rules

C3 is stricter than C, deliberately. The rules:

1. **No implicit narrowing.** `int` to `short` requires a cast.
2. **No implicit signed/unsigned conversion.** `int` to `uint` requires a cast.
3. **Widening within the same signedness is implicit.** `int` to `long` is fine.
4. **Value promotion in arithmetic.** Small types promote to `int` before
   arithmetic, preserving value, so `char` promotes to `int`, not `uint`.

```c3
int   i = 100;
long  l = i;          // ok: widening
short s = i;          // error: narrowing needs a cast
short s = (short)i;   // ok
uint  u = i;          // error: signedness change needs a cast
uint  u = (uint)i;    // ok

char  c = 200;
int   x = c + 1;      // 201 — c promotes to int, not uint
```

> **Changed in 0.8**: rule 2 is new. Under 0.7 and earlier, implicit signed/unsigned
> conversion was allowed. Ported code will need casts added, and the compiler will
> tell you exactly where.

Rule 1 and 2 together catch a large share of real C bugs — the `if (len - 1 >= 0)`
family, where `len` is unsigned and the comparison is vacuously true — at compile
time rather than never.

### Overflow

Signed overflow is defined to wrap by default, rather than being undefined
behaviour as in C. You can make it trap instead:

```sh
c3c build --trap-on-wrap      # or "trap-on-wrap": true in project.json
```

For explicit control there are builtins:

```c3
// checked: returns true on overflow, writes the result through the pointer
bool overflowed = @expect($$overflow_add(a, b, &result), false);

// saturating
int s = $$sat_add(a, b);
```

See [Appendix B](appendix-b-builtins.md).

### Properties

Every integer type carries compile-time properties, accessed with `::`:

```c3
int::size          // 4   (bytes)
int::alignment     // 4
int::max           // 2147483647
int::min           // -2147483648
int::kind          // SIGNED_INT
int::name          // "int"
```

> **Changed in 0.8**: these moved from `.` with an `of` suffix to `::`.
> `int.sizeof` → `int::size`, `int.alignof` → `int::alignment`.

## 5.2 Floating point

| Type | Width | Notes |
|---|---|---|
| `float16` | 16 | IEEE half |
| `bfloat` | 16 | brain float — 8-bit exponent, for ML workloads |
| `float` | 32 | IEEE single |
| `double` | 64 | IEEE double |
| `float128` | 128 | IEEE quad, software-emulated on most targets |

```c3
float::max         // largest finite value
float::min         // most negative finite value
float::inf         // +infinity
float::nan         // NaN
```

Float-to-integer and integer-to-float conversions are always explicit:

```c3
double d = 3.9;
int i = (int)d;          // 3 — truncation, as in C
double back = (double)i; // explicit even though it is lossless for small ints
```

Floating-point behaviour is controlled by `--fp-math=strict|relaxed|fast` (the
default is strict). `-O4` implies relaxed and `-O5` implies fast, which is worth
knowing before you ship at `-O5` and start seeing different numerical results.

## 5.3 `bool`

```c3
bool ready = true;
bool done  = false;
```

Stored as one byte.

The conversion rules are asymmetric, and the asymmetry is the useful part:

**`bool` does not implicitly convert to anything.** There is no implicit
bool-to-integer conversion, so the C idiom of summing flags needs a cast or a
ternary:

```c3
int n = flag;            // error
int n = (int)flag;       // ok — false is 0, true is 1
int n = flag ? 1 : 0;    // ok
```

**Other types *do* implicitly convert to `bool`, but only in a conditional.** Any
type with an explicit bool conversion — integers, floats, pointers — converts
implicitly when used as a condition:

```c3
if (count) { }           // ok — non-zero
if (ptr) { }             // ok — non-null
while (remaining) { }    // ok
bool b = count;          // error — not a conditional position
bool b = (bool)count;    // ok
bool b = count != 0;     // clearer
```

So C's `if (n)` and `if (p)` both work unchanged. What does not work is leaking a
`bool` into arithmetic, which is the direction that actually causes confusion.

## 5.4 Pointers

```c3
int  x = 42;
int* p = &x;             // address-of
int  y = *p;             // dereference
```

Syntax is C's, with `*` binding to the type rather than the declarator, so:

```c3
int* a, b;               // BOTH are int* — unlike C, where b would be int
```

> **Different from C**: in `int* a, b;` C3 declares two pointers. C declares one
> pointer and one `int`. C3's reading is the one everybody already assumed.

A multi-declarator statement may **not** have initialisers, in either language's
style:

```c3
int x = 1, y = 2;        // error: Multiple variable declarations cannot use initialization.
int x; int y;            // fine
int x = 1; int y = 2;    // fine
```

Since locals are zero-initialised anyway, `int x, y;` already gives you two zeroed
ints — so the restriction costs very little.

### Member access through pointers

`.` auto-dereferences, through any number of levels:

```c3
Person*  p  = &person;
Person** pp = &p;

p.name                   // no -> operator exists
pp.name                  // works too
```

### Pointer to array versus pointer to element

C3 distinguishes these, where C mostly cannot:

```c3
int*    p  = &arr[0];    // pointer to one int
int[4]* pa = &arr;       // pointer to a whole array of four ints
```

A pointer-to-array knows its length, so there is a dedicated index form:

```c3
int x = (*pa)[1];
int x = pa.[1];          // shorthand, preferred
usz n = pa.len;          // 4
```

### `void*` and `null`

```c3
void* opaque = p;        // any pointer converts to void* implicitly
int*  back = (int*)opaque;   // back out requires a cast
int*  nothing = null;
```

In safe builds, dereferencing `null` is checked and panics with a message and a
backtrace rather than segfaulting. The compiler also runs null-pointer tracking as
part of its static analysis (`--static-analysis=yes`, the default) and will reject
some null dereferences at compile time.

### Pointer arithmetic

Works as in C, scaled by the pointee size:

```c3
int* p = &arr[0];
p++;                     // advances 4 bytes
int diff = p2 - p1;       // element count
```

Prefer slices. Pointer arithmetic is available because interop needs it, not
because it is the recommended way to walk your own data.

## 5.5 `void`

`void` is the absence of a value, as in C, and appears as a return type and as
`void*`. It is not a usable value type: you cannot declare `void x;`.

`void?` *is* meaningful as a return type — "returns nothing, or fails" — and is the
closest thing C3 has to Go's `error` return:

```c3
fn void? save(String path, char[] data)
{
    File f = file::open(path, "w")!;
    defer (void)f.close();
    f.write(data)!;
}
```

See [Ch. 12](12-optionals-and-faults.md).

## 5.6 `typeid`

Every type has a runtime identity of type `typeid`, obtained with the `::typeid`
property:

```c3
typeid t = int::typeid;
typeid u = $Typeof(some_value)::typeid;

if (t == int::typeid) { }
```

`typeid` values can be switched on, which is how dynamic dispatch over `any` is
written:

```c3
switch (value.type)
{
    case int::typeid:    io::printn("an int");
    case String::typeid: io::printn("a string");
    default:             io::printn("something else");
}
```

`case` ranges are not allowed in a `typeid` switch — the compiler rejects them.

### `::` on a type versus `.` on a `typeid` value

These look similar and are not interchangeable:

```c3
int::size                // :: — property of a type named statically
some_typeid.size         // .  — property of a typeid VALUE at runtime
```

Most properties need the type to be known at compile time. A `typeid` whose value
is only known at runtime supports a deliberately small set:

| Runtime `typeid` property | Yields |
|---|---|
| `.size` | `sz` — size in bytes |
| `.len` | `sz` — element count, for arrays, vectors and enums |
| `.inner` | `typeid` — element or base type |
| `.kind` | `TypeKind` |
| `.parent` | `typeid` |
| `.names` | `String[]` — enum value names |

Everything else — `.members`, `.methods`, `.name`, `.qname`, `.max`, `.min`,
`.alignment`, the tag properties — requires a compile-time-known type and is an
error on a runtime `typeid`. The practical consequence is that reflective code
should live in macros and `$foreach` loops, where the type *is* static, rather than
operating on `typeid` values at runtime. See [Ch. 16](16-compile-time.md).

## 5.7 `any`

`any` is a type-erased reference: a pointer to a value plus the `typeid` of what it
points to. Two words, no allocation.

```c3
fn void describe(any value)
{
    if (value.type == int::typeid)
    {
        int* p = (int*)value.ptr;
        io::printfn("an int: %d", *p);
        return;
    }
    io::printfn("something of size %d", value.type.size);
}

int x = 42;
describe(&x);            // any is constructed from a pointer
```

Fields:

| Field | Type | Meaning |
|---|---|---|
| `.ptr` | `void*` | the referenced value |
| `.type` | `typeid` | its type |

`any` is how `io::printf`'s variadic arguments are typed, which is why format
specifiers do not need width information. It is the right tool for heterogeneous
collections and plugin boundaries; it is the wrong tool for anything where you know
the type at compile time, because generics cost nothing at runtime and `any` costs
an indirection.

See [Ch. 20](20-interfaces-and-any.md).

## 5.8 `fault`

`fault` is the type of an error value. Fault constants are declared with `excuse`:

```c3
excuse FILE_NOT_FOUND;
excuse { OUT_OF_MEMORY, INVALID_ALLOC_SIZE }

fault f = FILE_NOT_FOUND;
io::printfn("%s", f.description);
```

Faults are not integers and are not an enum: they are globally unique values that
can be compared and switched on across module boundaries. A fault from
`std::io` and one from your module can both land in the same `fault` variable, and
`switch` on it distinguishes them.

Faults are covered properly in [Ch. 12](12-optionals-and-faults.md), because they
only make sense together with optionals.

> **Changed in 0.8**: `.nameof` on a fault became `.description`.

## 5.9 `untypedlist`

A compile-time-only type representing a brace-enclosed list whose element type is
not yet fixed:

```c3
untypedlist values = { 1, "two", 3.0 };
```

You will mostly encounter this in macros that accept an initialiser list and decide
what to do with it at compile time. It cannot cross a runtime boundary. It became a
usable type in 0.8.

## 5.10 Type properties reference

Accessed with `::` on a type. Availability depends on the type's kind.

| Property | Available on | Yields |
|---|---|---|
| `::size` | all | size in bytes |
| `::alignment` | all | alignment in bytes |
| `::kind` | all | a `TypeKind` constant |
| `::name` | all | unqualified name, as a `String` |
| `::qname` | all | fully qualified name |
| `::cname` | all | the C name, if any |
| `::inner` | pointers, arrays, slices, vectors, typedefs, enums | the element or base type |
| `::len` | arrays, vectors, enums | element or value count |
| `::max`, `::min` | integers, floats | extremes |
| `::inf`, `::nan` | floats | infinity, NaN |
| `::members` | structs, unions, bitstructs | member descriptors |
| `::methods` | all | method descriptors |
| `::values`, `::names` | enums, constsets | the values, their names |
| `::from_ordinal` | enums | value from an ordinal |
| `::params`, `::returns` | function types | parameter and return types |
| `::has_equals` | all | whether `==` is defined |
| `::is_ordered` | all | whether `<` is defined |
| `::is_substruct` | structs | whether it has an `inline` member |
| `::tags`, `::get_tag`, `::has_tag` | all | user metadata via `@tag` |

```c3
$foreach $member : Person::members:
    io::printfn("%s : %s", $member.name, $member.typeid.nameof);
$endforeach
```

Full list and details in [Appendix B](appendix-b-builtins.md), and reflection in
[Ch. 16](16-compile-time.md).

---

Next: [Arrays, Slices and Vectors](06-arrays-slices-vectors.md)
