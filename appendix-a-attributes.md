# Appendix A — Attribute Reference

Every attribute recognised by `c3c` 0.8.7, taken from the compiler's own attribute
table together with the domains it permits each one in.

`c3c --list-attributes` prints the authoritative list for your compiler.

The **Applies to** column uses these abbreviations:

| Abbrev. | Means |
|---|---|
| fn | function |
| macro | macro |
| call | a call expression (per-call attribute) |
| global | global variable |
| local | local variable |
| static | function-local `static` variable |
| const | constant |
| param | parameter |
| member | struct/union member |
| type | user-defined types (struct, union, enum, bitstruct, typedef) |
| alias | an `alias` declaration |
| iface | interface |
| iface-method | an interface method declaration |
| fntype | a function-pointer type |

---

## Visibility

| Attribute | Applies to | Effect |
|---|---|---|
| `@public` | fn, macro, global, const, type, alias, iface | visible to importers (the default) |
| `@private` | fn, macro, global, const, type, alias, iface | visible within the declaring module |
| `@local` | fn, macro, global, const, type, alias, iface | visible within the declaring file |

## Linkage and symbols

| Attribute | Applies to | Effect |
|---|---|---|
| `@export` | fn, global, const, type, alias | include in a library's public ABI |
| `@cname("n")` | fn, global, const, type | set the C symbol name |
| `@asmname("n")` | fn, global, const | set the raw assembly symbol name |
| `@link("lib")`, `@link(cond, "lib")` | fn, macro, const, global | link against a library, optionally conditionally; accepts several arguments |
| `@section("s")` | fn, const, global, static | place in a named section |
| `@weak` | fn, const, global, alias, typedef, enum | weak symbol |
| `@weaklink` | fn, const, global | weak linkage |
| `@used` | everything except call | do not eliminate even if unused |
| `@unused` | everything except call | suppress unused warnings |
| `@nostrip` | fn, global, const, enum/union/struct/fault, static | exclude from `--strip-unused` |
| `@winmain` | fn | the Windows GUI entry point |
| `@wasm(...)` | fn | WebAssembly specifics; accepts several arguments |

## Function behaviour

| Attribute | Applies to | Effect |
|---|---|---|
| `@inline` | fn, call | inline hint; on a call, inline that call |
| `@noinline` | fn, call | never inline |
| `@noreturn` | fn, macro, iface-method, fntype | does not return; only on `void` |
| `@nodiscard` | fn, macro, iface-method, fntype | the caller must use the return value |
| `@maydiscard` | fn, macro, iface-method, fntype | the caller may ignore it |
| `@dynamic` | fn | include in an interface's dispatch table |
| `@naked` | fn | no prologue or epilogue; for `asm` |
| `@noredzone` | fn | no red zone |
| `@nosanitize(...)` | fn | exclude from a sanitizer |
| `@norecurse` | fn, import | no recursion / non-recursive import |
| `@callconv("c")` | fn | calling convention: `"cdecl"`, `"stdcall"`, `"veccall"` |
| `@format(n)` | fn, macro, fntype | argument *n* is a format string |
| `@builtin` | fn, macro, etc. | usable without an import (standard library only) |
| `@init(priority)` | fn | run before `main`; priority 1–65535, lower is earlier, default last |
| `@finalizer` | fn | run at exit |
| `@test` | fn | a unit test |
| `@benchmark` | fn | a benchmark |
| `@stackprobe` / `@nostackprobe` | fn | stack argument probing |
| `@stackprotector` / `@nostackprotector` | fn | stack protection |

## Macro-specific

| Attribute | Applies to | Effect |
|---|---|---|
| `@const` | macro | must fold to a compile-time constant |
| `@safemacro` | macro | usable where safety is enforced |

## Layout

| Attribute | Applies to | Effect |
|---|---|---|
| `@align(n)` | type, member, fn, global, const, static | set alignment |
| `@packed` | struct, union | remove all padding |
| `@nopadding` | struct, union, member | **assert** no padding is needed; error if it is |
| `@compact` | struct, union | size optimisation; also rejects added padding |
| `@overlap` | bitstruct | permit overlapping bit ranges |
| `@bigendian` | bitstruct | fix the backing integer to big-endian |
| `@littleendian` | bitstruct | fix it to little-endian |
| `@simd` | typedef | SIMD type |

## Initialisation

| Attribute | Applies to | Effect |
|---|---|---|
| `@noinit` | global, local, static | do not zero-initialise |
| `@mustinit` | struct, union, bitstruct, typedef | require zero-initialisation; rejects `@noinit` |
| `@constinit` | typedef, enum | constant-initialised |
| `@safeinfer` | global, local, static | safe type inference |
| `@noalias` | param | the pointer does not alias (C's `restrict`) |

## Operators

| Attribute | Applies to | Effect |
|---|---|---|
| `@operator(op)` | fn, macro | overload with this type on the left |
| `@operator_r(op)` | fn, macro | overload with this type on the right |
| `@operator_s(op)` | fn, macro | symmetric overload |

Overloadable `op` values: `[]`, `&[]`, `[]=`, `len`, `~`, `-` (unary), `+`, `-`,
`*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>`, `==`, `<`, and the compound forms `+=`,
`-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`. See
[Ch. 18](18-operator-overloading.md).

## Conditional compilation

| Attribute | Applies to | Effect |
|---|---|---|
| `@if(cond)` | everything except call and param | compile only if the constant condition holds |
| `@feat(FLAG)` | everything except call and param | compile only if the feature flag is set; accepts several arguments, ANDed; supports `!`, `&`, `\|` |

## Metadata and documentation

| Attribute | Applies to | Effect |
|---|---|---|
| `@tag("key", value)` | member, type, fn, macro, local, global, param | attach compile-time metadata, readable by reflection; accepts several |
| `@reflect` | fn, global, const, type | retain reflection information |
| `@deprecated("msg")` | everything except call and param | warn on use |
| `@allow_deprecated` | — | suppress deprecation warnings |
| `@optional` | iface-method | implementers may omit this method |
| `@obfuscate` | enum, fault | do not emit the value names |

## Other

| Attribute | Applies to | Effect |
|---|---|---|
| `@pure` | call | assert this call is side-effect free |
| `@jump` | switch only | force a jump table |

> `@pure` has **two** forms. As a *call* attribute it asserts that one call is pure.
> As a *contract directive* inside a `<* ... *>` doc comment it declares that the
> function being documented is side-effect free:
>
> ```c3
> <* @pure *>
> fn int square(int x) => x * x;
> ```
>
> The contract form is the one you normally want. See
> [Ch. 17](17-contracts.md).

---

## Defining your own: `attrmacro`

`attrmacro` names a reusable bundle of attributes:

```c3
attrmacro @MathLibc(name) = @cname(name), @link(env::POSIX, "m");

extern fn double sqrt(double x) @MathLibc("sqrt");
extern fn double pow(double x, double y) @MathLibc("pow");
```

```c3
attrmacro @Json(key) = @tag("json", key);
attrmacro @JsonOmitEmpty = @tag("json_omit_empty", true);

struct Config
{
    String host @Json("hostname");
    int port @Json("port") @JsonOmitEmpty;
}
```

`attrdef` is the older spelling; the standard library uses `attrmacro` at 0.8.7.

As of 0.8.7, `c3c docgen` shows attributes as written — including `@if` conditions
and `attrmacro`s — on declarations, members, enum values, interface methods and
parameters, and links each `attrmacro` to its definition.

## Argument counts

Most attributes accept at most one argument. The exceptions, which accept several,
are:

- `@link`
- `@tag`
- `@wasm`
- `@feat`

Anything else with two arguments is an error: *"Too many arguments for the
attribute."*

---

## Notes on 0.8 changes

| Change | Detail |
|---|---|
| removed | `@structlike` — distinct types are struct-like by default now |
| removed | `@extern` — use `@cname` |
| removed | `@operator(!=)` — `!=` is always the negation of `==` |
| added | `@operator(<)`, deriving `<`, `<=`, `>`, `>=` |
| added | `@mustinit` |
| added | `@tag`, with the `tags`, `get_tag` and `has_tag` properties |
| fixed | `@allow_deprecated`, `@constinit`, `@noalias`, `@nostrip` and `@optional` erroneously accepted arguments |
| 0.8.7 | `@const` macros may no longer return `void?` |
| 0.8.7 | a `&` parameter on an interface method, `fn void foo(int& a);`, is now an error |
| 0.8.7 | a default value on a method's self parameter, `fn void Foo.bar(&self = null)`, is now an error |
| 0.8.7 | `@simd` is only allowed on `typedef` types |

---

[Back to the index](README.md) · Next: [Appendix B — Builtins and Type Properties](appendix-b-builtins.md)
