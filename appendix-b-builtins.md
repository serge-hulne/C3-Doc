# Appendix B — Builtins and Type Properties

Three lookup tables: compiler builtins (`$$`), type properties (`::`), and the
compile-time statement set (`$`).

`c3c --list-builtins` and `c3c --list-type-properties` print the authoritative lists
for your compiler.

---

## B.1 Builtin constants

```c3
io::printfn("%s:%d in %s", $$FILE, $$LINE, $$FUNC);
```

| Constant | Is |
|---|---|
| `$$FILE` | source file name |
| `$$FILEPATH` | full source path |
| `$$LINE` | line number |
| `$$LINE_RAW` | line number, ignoring macro expansion |
| `$$FUNC` | enclosing function name |
| `$$FUNCTION` | same as `$$FUNC` |
| `$$MODULE` | enclosing module name |
| `$$DATE` | compilation date |
| `$$TIME` | compilation time |
| `$$PANIC_FN` | the configured panic function |
| `$$TEST_NAMES` | `String[]` of every `@test` function's name |
| `$$TEST_FNS` | the corresponding function pointers |
| `$$BENCHMARK_NAMES` | `String[]` of every `@benchmark` function's name |
| `$$BENCHMARK_FNS` | the corresponding function pointers |

The test and benchmark lists are how `std::core::runtime` implements the runners in
C3 rather than in the compiler — see [Ch. 23](23-testing.md).

## B.2 Builtin functions

128 intrinsics. `--warn-builtin` warns when you use one directly outside the
standard library: prefer the wrappers in `std::math`, `std::bits` and `std::atomic`,
which are typed and documented.

### Maths

```
$$abs  $$ceil  $$floor  $$round  $$roundeven  $$rint  $$nearbyint  $$trunc
$$sqrt  $$pow  $$pow_int  $$exp  $$exp2  $$exp10  $$log  $$log2  $$log10
$$sin  $$cos  $$tan  $$sinh  $$cosh  $$tanh  $$asin  $$acos  $$atan
$$copysign  $$fma  $$fmuladd  $$max  $$min
$$get_rounding_mode  $$set_rounding_mode
```

### Checked and saturating arithmetic

```
$$overflow_add  $$overflow_sub  $$overflow_mul
$$sat_add  $$sat_sub  $$sat_mul  $$sat_shl
$$add  $$sub  $$mul  $$div  $$mod  $$neg
```

The `$$overflow_*` builtins write the result through a pointer and return whether
the operation overflowed.

### Bit manipulation

```
$$popcount  $$clz  $$ctz  $$bitreverse  $$bswap  $$fshl  $$fshr  $$reverse
```

### Atomics

```
$$atomic_load  $$atomic_store  $$compare_exchange  $$fence
$$atomic_fetch_add  $$atomic_fetch_sub  $$atomic_fetch_and  $$atomic_fetch_nand
$$atomic_fetch_or   $$atomic_fetch_xor  $$atomic_fetch_max  $$atomic_fetch_min
$$atomic_fetch_exchange
$$atomic_fetch_inc_wrap  $$atomic_fetch_dec_wrap
```

> **0.8.7**: `atomic::fetch_add` and the other `fetch_*` wrappers now require the
> alignment to be at most `mem::MAX_MEMORY_ALIGNMENT`, and `fetch_max`/`fetch_min`
> check it at all.

### Vectors and SIMD

```
$$reduce_add  $$reduce_mul  $$reduce_and  $$reduce_or  $$reduce_xor
$$reduce_max  $$reduce_min  $$reduce_fadd  $$reduce_fmul
$$swizzle  $$swizzle2  $$select
$$gather  $$scatter  $$masked_load  $$masked_store
$$int_to_mask  $$mask_to_int
$$matrix_mul  $$matrix_transpose
$$veccomplt  $$veccomple  $$veccompgt  $$veccompge  $$veccompeq  $$veccompne
```

### Memory

```
$$memcpy  $$memcpy_inline  $$memmove  $$memset  $$memset_inline
$$volatile_load  $$volatile_store
$$unaligned_load  $$unaligned_store
$$prefetch
```

> The alignment arguments of `$$memcpy`, `$$memmove` and `$$memset` are checked to
> be powers of two (fixed in 0.8.7). A builtin alignment above 0x1000_0000
> previously crashed the compiler.

### Control flow and diagnostics

```
$$expect  $$expect_with_probability  $$trap  $$unreachable  $$breakpoint
$$frameaddress  $$returnaddress
```

```c3
if ($$expect(error_occurred, false)) { handle(); }    // branch hint
```

### Strings, compile-time

```
$$str_hash  $$str_upper  $$str_lower  $$str_find  $$str_replace
$$str_pascalcase  $$str_snakecase
$$sprintf  $$wstr16  $$wstr32
```

> **0.8.7**: `@str_replace` did not work with an empty pattern.

### Platform

```
$$syscall  $$sysclock  $$rnd  $$any_make
$$wasm_memory_grow  $$wasm_memory_size
```

### C ABI sizes

Used by `std::core::cinterop` to derive `CInt`, `CLong` and friends:

```
$$C_CHAR_IS_SIGNED  $$C_SHORT_SIZE  $$C_INT_SIZE
$$C_LONG_SIZE  $$C_LONG_LONG_SIZE
```

---

## B.3 Type properties

Accessed with `::` on a statically known type.

```c3
int::size             // 4
int::max              // 2147483647
Person::members       // compile-time member descriptors
Colour::len           // number of enum values
```

| Property | Available on | Yields |
|---|---|---|
| `::size` | all | size in bytes |
| `::alignment` | all | alignment in bytes |
| `::kind` | all | a `TypeKind` constant |
| `::name` | all | unqualified name, as `String` |
| `::qname` | all | fully qualified name |
| `::cname` | all | the C name, if any |
| `::typeid` | all | the runtime `typeid` |
| `::inner` | pointer, array, slice, vector, typedef, enum | the element or base type |
| `::len` | array, vector, enum | element or value count |
| `::max`, `::min` | integer, float | extreme values |
| `::inf`, `::nan` | float | infinity, NaN |
| `::members` | struct, union, bitstruct, enum | member descriptors |
| `::methods` | all | method descriptors |
| `::values` | enum, constset | the values |
| `::names` | enum, constset | the value names |
| `::from_ordinal` | enum | value from an ordinal |
| `::params` | function type | parameter types |
| `::returns` | function type | return type |
| `::param_struct` | function type | parameters as a struct |
| `::parent` | nested types | the enclosing type |
| `::has_equals` | all | whether `==` is defined |
| `::is_ordered` | all | whether `<` is defined |
| `::is_substruct` | struct | whether it has an `inline` member |
| `::is_anonymous` | all | anonymous type |
| `::is_nested` | all | nested type |
| `::is_generic` | all | a generic instantiation |
| `::generic_args` | generic instantiation | the arguments |
| `::generic_qname` | generic instantiation | qualified name with arguments |
| `::lookup_field` | struct, union | look up a member by name |
| `::tags` | all | all `@tag` metadata |
| `::get_tag("k")` | all | one tag's value |
| `::has_tag("k")` | all | whether a tag is present |

### Member descriptors

In a `$foreach` over `::members`, each `$member` has:

| Field | Is |
|---|---|
| `.name` | the member name, as `String` |
| `.type` | its `typeid` (a compile-time constant, so the full property set resolves on it) |
| `.has_tag("k")` | whether that tag is present |
| `.get_tag("k")` | the tag's value |

```c3
$foreach $member : Person::members:
    io::printfn("%s : %s", $member.name, $member.type.name);
$endforeach
```

### Runtime `typeid` properties

A `typeid` whose *value* is only known at runtime supports a deliberately small
subset, accessed with `.`:

| Property | Yields |
|---|---|
| `.size` | `sz` |
| `.len` | `sz` |
| `.inner` | `typeid` |
| `.kind` | `TypeKind` |
| `.parent` | `typeid` |
| `.names` | `String[]` |

Everything else requires a compile-time-known type. This is why reflective code
belongs in macros and `$foreach` loops. See [Ch. 5](05-types.md).

### Property macros

```c3
@sizeof(expr)        // size of an expression's type
@alignof(expr)
@kindof(expr)
@bitsizeof(expr)
@typeid(expr)
```

These take an *expression*, where `::size` and friends take a *type*.

> **Changed in 0.8**: type properties moved from `.` with an `of` suffix to `::`:
> `int.sizeof` → `int::size`, `T.alignof` → `T::alignment`. The standalone
> `$nameof`, `$extnameof`, `$qnameof`, `$offsetof`, `$alignof`, `$kindof` and
> `$sizeof` functions were **removed** in favour of properties, the `@kindof` /
> `@alignof` / `@sizeof` macros, and `$reflect`. `.nameof` on a fault or enum became
> `.description`. `is_eq` became `has_equals`, and `tagof` became `get_tag`.

---

## B.4 `$reflect`

```c3
$reflect(SomeType).name
$reflect(SomeType).cname
$reflect(SomeType).qname
$reflect(SomeType).size
$reflect(SomeType).alignment
$reflect(SomeType).offset

$reflect(my_function).params
$reflect(my_function).returns
```

Added in 0.8. `foo_function.params` became `$reflect(foo_function).params`.

---

## B.5 Compile-time statements and functions

| Form | Purpose |
|---|---|
| `$if cond: ... $else ... $endif` | conditional compilation of statements |
| `$for var $i = 0; $i < N; $i++: ... $endfor` | counted unrolled loop |
| `$foreach $x : list: ... $endforeach` | iterate a compile-time list |
| `$foreach $i, $x : list: ...` | with an index |
| `$switch subj: $case v: ... $default: ... $endswitch` | compile-time switch |
| `$switch: $case cond: ...` | compile-time if-chain |
| `$assert cond;` / `$assert cond : "msg", args;` | fail the build if false |
| `$error "message"` | fail the build unconditionally |
| `$echo "message"` | print during compilation |
| `$Typeof(expr)` | the type of an expression |
| `$Typefrom(typeid)` | the type from a `typeid` |
| `$defined(expr, ...)` | would all of these compile? |
| `$eval("name")` | string → identifier |
| `$expand("code")` | string → code |
| `$stringify(expr)` | expression → its source text |
| `$feat(FLAG)` | is this feature flag set? |
| `$embed("path")`, `$embed("path", max)` | a file's bytes as a constant |
| `$include("path")` | textual source inclusion (needs `--trust=include`) |
| `$exec("cmd")` | run a command, use its output as source (needs `--trust=full`) |
| `$vaarg` | the macro's compile-time argument list |
| `$vaarg.len` | how many arguments |
| `...$vaarg` | splat them |
| `+++` | compile-time concatenation of strings and constant arrays |

```c3
$assert int::size == 4, "unexpected int width";
$error "Unsupported type: " +++ $Type::name;
char[*] icon = $embed("assets/icon.png");
```

> **Changed in 0.8**: `$typeof` → `$Typeof`, `$typefrom` → `$Typefrom`; `$evaltype`,
> `$is_const` and `$assignable` removed; `$expand` added; `$vacount` → `$vaarg.len`
> and `$vasplat` → `...$vaarg`, with `$vaconst`, `$vaexpr` and `$vatype` removed.

Limits: `--max-macro-iterations` (default 1048575) caps compile-time loops, and
`--max-generic-instances` (default 4096, new in 0.8.7) caps generic instantiation
depth.

See [Ch. 16](16-compile-time.md).

---

[Back to the index](README.md) · Next: [Appendix C — Compiler Command-Line Reference](appendix-c-cli.md)
