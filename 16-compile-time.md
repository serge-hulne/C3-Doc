# 16. Compile-Time Execution and Reflection

C3 can run code at compile time, inspect types, generate declarations, read files,
and fail the build with your own error messages. This replaces three separate things
in a C project: the preprocessor, code-generation scripts in the build system, and
the `X-macro` tricks that stand in for reflection.

The convention is uniform: **anything beginning with `$` happens at compile time.**

| Sigil | What it is |
|---|---|
| `$if`, `$for`, `$foreach`, `$switch` | compile-time control flow |
| `$assert`, `$error`, `$echo` | compile-time diagnostics |
| `$Typeof`, `$Typefrom`, `$defined`, `$reflect`, `$eval` | compile-time queries |
| `$embed`, `$include`, `$exec` | pulling in external data |
| `$x`, `$Type`, `$FOO` | compile-time variables, types, constants |
| `$$name` | compiler builtins |
| `Type::property` | type properties |

---

## 16.1 Compile-time control flow

### `$if`

```c3
macro void log(x)
{
    $if $feat(DEBUG):
        io::printn(x);
    $endif
}
```

```c3
macro store(value, ptr)
{
    $if $Typeof(value)::size > 8:
        mem::copy(ptr, &value, $Typeof(value)::size);
    $else
        *ptr = value;
    $endif
}
```

Note the syntax: a colon after the condition, and an explicit `$endif`. There are no
braces, because `$if` is not a scope — the selected branch's statements are emitted
into the surrounding scope.

The branch not taken is **not compiled**. It does not have to type-check against the
current configuration, which is what makes `$if` usable for platform code where the
two sides call different APIs entirely:

```c3
fn void configure()
{
    $if $feat(TRACK_ALLOC):
        TrackingAllocator tracker;
        tracker.init(mem);
        Allocator a = &tracker;
        defer
        {
            tracker.print_report();
            tracker.free();
        }
    $else
        Allocator a = mem;
    $endif

    // `a` exists in both branches, with the same type
}
```

Both branches declare `a`, and the surrounding code uses it — that works precisely
because `$if` does not introduce a scope.

`$if ... $else $if ... $endif` chains; there is no `$elif`.

### `$for`

A compile-time counted loop. The body is emitted once per iteration:

```c3
macro void print_n($N, x)
{
    $for var $i = 0; $i < $N; $i++:
        io::printn(x);
    $endfor
}

print_n(3, "hi");       // emits three separate calls
```

```c3
macro void init_pairs(map, ...)
{
    $for var $i = 0; $i < $vaarg.len; $i += 2:
        map.set($vaarg[$i], $vaarg[$i + 1]);
    $endfor
}
```

`var $i` declares a compile-time variable. The loop is unrolled entirely; there is
no loop at runtime.

Guarded by `--max-macro-iterations` (default 1048575), so a non-terminating `$for`
fails the build rather than hanging it.

### `$foreach`

Iterates a compile-time list — type members, enum values, a constant array, varargs:

```c3
$foreach $member : Person::members:
    io::printfn("%s", $member.name);
$endforeach
```

With an index:

```c3
$foreach $i, $member : $Type::members:
    $if $i > 0:
        total += f.print(", ")!;
    $endif
    total += f.printf("%s: %s", $member.name, ...)!;
$endforeach
```

That is from the standard library's struct printer, and it is the canonical use:
walk a struct's members at compile time and emit code for each. The result is a
specialised, allocation-free formatter per type, generated from the type itself.

> **Fixed in 0.8.7**: `$foreach` over a constant slice with designated elements,
> like `{ [2] = 7 }`, was previously rejected.

### `$switch`

With a subject:

```c3
$switch $Type::kind:
    $case SIGNED_INT:
        return handle_signed(value);
    $case UNSIGNED_INT:
        return handle_unsigned(value);
    $case FLOAT:
        return handle_float(value);
    $default:
        $error "Unsupported type: " +++ $Type::name;
$endswitch
```

Without one, as a compile-time if-chain:

```c3
macro typeid type_for_enum_elements(sz $elements)
{
    $switch:
        $case ($elements > 128): return char[($elements + 7) / 8];
        $case ($elements > 64):  return uint128;
        $case ($elements > 32):  return ulong;
        $case ($elements > 16):  return uint;
        $case ($elements > 8):   return ushort;
        $default:                return char;
    $endswitch
}
```

This is `EnumSet`'s real implementation: pick the narrowest integer that can hold
the bitset, at compile time, and return it *as a type*. There is no runtime code at
all.

Note `+++` in the `$error` above: it is the compile-time concatenation operator, for
strings and constant arrays.

## 16.2 Compile-time diagnostics

### `$assert`

Fails the build if the condition is false:

```c3
$assert C_INT_SIZE < 128;
$assert int::size == 4, "unexpected int width";
```

Inside a macro, with a formatted message:

```c3
$assert $defined($needle == $vaarg[$x])
    : "Index %s: types '%s' and '%s' are not equatable",
      $x, $Typeof($needle), $Typeof($vaarg[$x]);
```

`$assert` at module level is how the standard library validates platform
assumptions — `cinterop.c3` asserts the C type sizes are sane before anything that
depends on them is compiled.

### `$error`

Unconditionally fails the build. Use it in the `$default` of a `$switch` over types:

```c3
$default:
    $error "Unsupported object type '" +++ $Type::name +++ "'";
```

This is how you give callers a readable message instead of a cascade of errors from
inside a macro expansion.

### `$echo`

Prints during compilation:

```c3
$echo "compiling for " +++ env::OS_TYPE.description;
```

Useful for debugging a macro that is not expanding the way you expect. The prefix is
configurable with `--echo-prefix`.

## 16.3 Type queries

### `$Typeof` and `$Typefrom`

```c3
macro max(a, b)
{
    var $Type = $Typeof(a);          // the type OF an expression
    $Type x = a;
    $Type y = b;
    return x > y ? x : y;
}
```

```c3
var $T = $Typefrom(some_typeid);     // the type FROM a typeid value
```

> **Changed in 0.8**: `$typeof` → `$Typeof` and `$typefrom` → `$Typefrom`, matching
> the rule that type identifiers are capitalised. `$evaltype` was removed.

### `$defined`

Asks "would this compile?", returning a `bool` at compile time. This is C3's
substitute for SFINAE and for `#ifdef __has_feature`:

```c3
$if $defined(value.to_format):
    // the type has a to_format method; use it
    return value.to_format(f);
$else
    // fall back to a generic dump
    return struct_to_format(value, f, false);
$endif
```

```c3
<*
 @require $defined(#a = #b, #b = #a) : `The values must be mutually assignable`
*>
macro void @swap(#a, #b) { ... }
```

```c3
const ELEMENT_IS_EQUATABLE = types::is_equatable_type(Type);

fn sz? List.index_of(&self, Type t) @if (ELEMENT_IS_EQUATABLE) { ... }
```

`$defined` takes several expressions and is true only if all of them compile. It is
the primary tool for writing generic code that adapts to what a type supports.

0.8.7 did a lot of work making `$defined` return `false` rather than hard-erroring
in edge cases: ill-typed unary operators, `++`/`--` on a struct, compound assignment
mismatches, division by a constant zero, an out-of-range `$vaarg` index, and
`$defined(&f.missing)` all now correctly yield `false`.

### `$eval` and `$expand`

```c3
$eval("my_function")();              // call a function named by a string
foo($eval("arg"): 2);                // named argument from a string
```

`$eval` turns a compile-time string into an identifier. `$expand` turns a string
into code. Both are escape hatches for metaprogramming over generated names; use
them sparingly, because they defeat every tool that reads your source.

> **Changed in 0.8**: `$eval` gained support for named parameters. 0.8.7 fixed it
> printing an "Unlocalized error" for strings containing `::`, like `"Col::GREEN"`.

### `$feat`

Tests a feature flag:

```c3
$if $feat(DEBUG):          // -D DEBUG, or "features": ["DEBUG"]
$if $feat(!EMSCRIPTEN):
$if $feat(LIBC & !WIN32):
```

Feature names are all-uppercase, have no path, and support `!`, `&` and `|`. For
arbitrary conditions use `$if` with a constant expression instead; `$feat` is
specifically for flags.

## 16.4 Reflection

### Type properties

Accessed with `::`, as covered in [Ch. 5](05-types.md):

```c3
$Type::size
$Type::alignment
$Type::kind
$Type::name
$Type::qname
$Type::inner
$Type::len
$Type::members
$Type::methods
$Type::values
$Type::names
$Type::has_equals
$Type::is_substruct
```

### Walking a struct

The canonical pattern:

```c3
macro String describe($Type)
{
    DString sb;
    sb.tinit();
    sb.appendf("%s {", $Type::name);

    $foreach $i, $member : $Type::members:
        $if $i > 0:
            sb.append(", ");
        $endif
        sb.appendf("%s: %s", $member.name, $member.type.name);
    $endforeach

    sb.append(" }");
    return sb.tcopy_str();
}
```

A `$member` descriptor carries:

| Field | Is |
|---|---|
| `.name` | the member's name, as a `String` |
| `.type` | its `typeid` |
| `.has_tag("k")` | whether a `@tag("k", ...)` is present |
| `.get_tag("k")` | that tag's value |

Because `$member.type` is a *compile-time constant* `typeid`, the full set of type
properties resolves on it — `$member.type.name`, `.size`, `.kind` all work, unlike
on a runtime `typeid` (see [Ch. 5](05-types.md)).

### `$reflect`

For a richer descriptor, including on functions:

```c3
$reflect(my_function).params        // parameter types
$reflect(my_function).returns       // return type
$reflect(SomeType).name
$reflect(SomeType).qname
$reflect(SomeType).size
$reflect(SomeType).offset
$reflect(SomeType).alignment
```

> **Changed in 0.8**: `$reflect` was added and the individual `$nameof`,
> `$extnameof`, `$qnameof`, `$offsetof`, `$alignof`, `$kindof` and `$sizeof`
> functions were **removed**. The replacements are type properties (`T::name`,
> `T::size`), the `@kindof`/`@alignof`/`@sizeof` macros, and `$reflect`.
> `foo_function.params` became `$reflect(foo_function).params`.

### Tags — user metadata

`@tag` attaches arbitrary compile-time data to a declaration, readable by
reflection. With `attrmacro` this gives you a complete annotation system:

```c3
attrmacro @Json(key) = @tag("json", key);
attrmacro @JsonOmitEmpty = @tag("json_omit_empty", true);

struct Config
{
    String host @Json("hostname");
    int port @Json("port") @JsonOmitEmpty;
}
```

Reading them:

```c3
$foreach $member : Config::members:
    $if $member.has_tag("json"):
        var $key = $member.get_tag("json");
        // emit code using $key
    $endif
$endforeach
```

This is exactly how the standard library's JSON marshaller derives field names — no
runtime registry, no code generation step, no reflection at runtime.

> **Changed in 0.8**: `Type.tagof` was renamed `Type::get_tag`, and `is_eq` became
> `has_equals`.

## 16.5 Pulling in external data

### `$embed`

Includes a file's bytes as a compile-time constant:

```c3
char[*] icon = $embed("assets/icon.png");
char[] shader = $embed("shaders/main.frag");
char* raw = $embed("data.bin");
```

With a fallback if the file is missing:

```c3
char* data = $embed("optional.dat") ?? null;
```

This is how you ship assets inside the binary with no build step and no
`xxd -i`-generated source file. The path is relative to the source file.

A size limit can be given to avoid accidentally embedding something enormous:

```c3
char[] small = $embed("config.json", 4096);
```

### `$include`

Textually includes another file's *source* at this point. Requires elevated trust:

```sh
c3c build --trust=include
```

This exists for generated code; prefer `$embed` for data and a module for code.

### `$exec`

Runs an external command at compile time and uses its output as source:

```c3
$exec("generate_tables.py");
```

Requires `--trust=full`, and the directory is set by `--exec-dir`. This is a
deliberate trust boundary — a hostile dependency with `$exec` can run anything
during your build — which is why it is off by default.

Prefer `exec` entries in `project.json` for build-time generation; they are visible
in the project file rather than buried in a source file.

## 16.6 Compiler builtins — `$$`

128 intrinsic functions, plus a set of compile-time constants. The constants are the
ones you will use day to day:

```c3
fn void trace()
{
    io::printfn("%s:%d in %s", $$FILE, $$LINE, $$FUNC);
}
```

| Constant | Is |
|---|---|
| `$$FILE` | source file name |
| `$$FILEPATH` | full path |
| `$$LINE` | line number |
| `$$LINE_RAW` | line number, ignoring macro expansion |
| `$$FUNC`, `$$FUNCTION` | enclosing function name |
| `$$MODULE` | enclosing module name |
| `$$DATE`, `$$TIME` | build date and time |
| `$$PANIC_FN` | the configured panic function |
| `$$TEST_NAMES`, `$$TEST_FNS` | all `@test` functions |
| `$$BENCHMARK_NAMES`, `$$BENCHMARK_FNS` | all `@benchmark` functions |

The test and benchmark lists are how the test runner is written in C3 rather than
being built into the compiler.

The intrinsic *functions* cover maths (`$$sqrt`, `$$pow`, `$$fma`), bit manipulation
(`$$popcount`, `$$clz`, `$$ctz`, `$$bswap`, `$$bitreverse`), atomics
(`$$atomic_load`, `$$compare_exchange`), vectors (`$$reduce_add`, `$$swizzle`,
`$$select`, `$$gather`), checked and saturating arithmetic (`$$overflow_add`,
`$$sat_add`), and memory (`$$memcpy`, `$$volatile_load`, `$$unaligned_store`). Full
list in [Appendix B](appendix-b-builtins.md).

Most have friendly wrappers in `std::math`, `std::bits` and `std::atomic`, and
`--warn-builtin` warns when you use a `$$` builtin directly outside the standard
library. Reach for the wrapper first.

## 16.7 A worked example: a compile-time lookup table

Putting several of these together. The problem: classify bytes as delimiters, with
no runtime initialisation and no branching.

```c3
const bool[256] DELIM_TABLE = {
    [' '] = true, ['\t'] = true, ['\n'] = true, ['\r'] = true,
    [','] = true, [';'] = true,  [':'] = true,  ['.'] = true,
    ['!'] = true, ['?'] = true,  ['"'] = true,  ['\''] = true,
    ['('] = true, [')'] = true,  ['['] = true,  [']'] = true,
    ['{'] = true, ['}'] = true,  ['='] = true,  ['-'] = true,
};

fn bool is_delim(char c) => DELIM_TABLE[c];
```

The table is built at compile time by the designated initialiser, lands in rodata,
and `is_delim` is one load. In C this is either a 256-line array literal, a runtime
`init_table()` function, or a chain of comparisons.

This is from the [word count example](examples/09-word-count.md), where it is the
hot path.

## 16.8 When to use compile-time features

They are genuinely valuable for:

- **Type-driven code generation** — serialisers, formatters, hash functions derived
  from a struct's members.
- **Platform and configuration branching** — `$if` over `$feat`, where the branches
  cannot both type-check.
- **Lookup tables** — computed once, at build time.
- **Static validation** — `$assert` on sizes, alignments and platform assumptions.
- **Embedded assets** — `$embed`.
- **Adaptive generic code** — `$defined` to use a type's method if it has one.

They are usually the wrong answer for:

- Anything a plain function would do.
- Hiding control flow that a reader needs to see.
- Replacing a configuration file with `$exec`.

The cost of compile-time code is that it is harder to read, harder to step through,
and its errors land at expansion sites. Contracts (`@require` with `$defined`)
mitigate the last of those and are worth writing for anything other people will
call. See [Ch. 17](17-contracts.md).

---

Next: [Contracts](17-contracts.md)
