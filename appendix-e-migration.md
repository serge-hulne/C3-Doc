# Appendix E — Migrating from 0.6/0.7 to 0.8

C3 is pre-1.0 and makes source-breaking changes between minor versions. This
appendix lists what changed, so you can read old code and update it.

**Read this before trusting any C3 example written more than a few months ago.**
Blog posts, Stack Overflow answers and LLM-generated code are overwhelmingly pre-0.8
and will not compile.

The authoritative source is `releasenotes.md` in the compiler repository; this is a
condensation of the parts that break source.

---

## E.1 Keyword renames — the big four

These are the ones you will hit immediately.

| Before 0.7 | 0.8.7 | Notes |
|---|---|---|
| `def Foo = int;` | `alias Foo = int;` | a second name for a thing |
| `distinct Foo = int;` | `typedef Foo = int;` | a new distinct type |
| `int!` | `int?` | optional type |
| `anyfault` | `fault` | the fault type |

> **The trap**: C3's `typedef` is **not** C's `typedef`. C's `typedef` is C3's
> `alias`. When porting C, `typedef uint32_t Handle;` becomes
> `alias Handle = uint;`. Using `typedef` there produces a cascade of cast errors.
> See [Ch. 9](09-typedef-and-alias.md).

## E.2 Faults and optionals

| Before | 0.8.7 |
|---|---|
| `int!` | `int?` |
| `return SOMETHING?;` | `return SOMETHING~;` |
| `anyfault e` | `fault e` |
| `fault MyFaults { A, B }` | `excuse { A, B }` or `faultdef A, B;` |
| `@return!` | `@return?` |
| `err.nameof` | `err.description` |
| `if (catch foo) { case ... }` | `if (catch err = foo) { switch (err) { ... } }` |
| `void!` as `main`'s return | not allowed |

```c3
// before
fn int! divide(int a, int b)
{
    if (b == 0) return DIVISION_BY_ZERO?;
    return a / b;
}

// 0.8.7
excuse DIVISION_BY_ZERO;

fn int? divide(int a, int b)
{
    if (b == 0) return DIVISION_BY_ZERO~;
    return a / b;
}
```

`faultdef` still works; the standard library uses `excuse` at 0.8.7, including its
braced form:

```c3
excuse OUT_OF_MEMORY;
excuse { OUT_OF_MEMORY, INVALID_ALLOC_SIZE }
```

## E.3 Generics

| Before | 0.8.7 |
|---|---|
| `Foo(<int>)` | `Foo{int}` |
| `module foo {Type}` | `module foo <Type>` |
| `List{List{int}}` disallowed inline | allowed |

**The rule to remember**: **angle brackets to declare, braces to use.**

```c3
module my::stack <Type>;        // declare
Stack{int} s;                    // use
```

Nested generics are allowed again, and work inside generic functions and methods.

## E.4 Type properties — the mechanical sweep

Properties moved from `.` with an `of` suffix to `::`:

| Before | 0.8.7 |
|---|---|
| `int.sizeof` | `int::size` |
| `T.alignof` | `T::alignment` |
| `T.nameof` | `T::name` |
| `T.qnameof` | `T::qname` |
| `T.extnameof` | `T::cname` |
| `T.kindof` | `T::kind` |
| `T.membersof` | `T::members` |
| `T.inner` | `T::inner` |
| `T.len` | `T::len` |
| `Enum.associated` | `Enum::members` |
| `Enum.elements` | `Enum::len` |
| `Enum.lookup(x)` | removed |
| `T.is_eq` | `T::has_equals` |
| `T.tagof` | `T::get_tag` |
| `fn.params` | `$reflect(fn).params` |

And the standalone compile-time functions were removed in favour of properties:

| Removed | Use instead |
|---|---|
| `$sizeof(x)` | `@sizeof(x)` or `T::size` |
| `$alignof(x)` | `@alignof(x)` or `T::alignment` |
| `$kindof(x)` | `@kindof(x)` or `T::kind` |
| `$nameof(x)` | `T::name` |
| `$qnameof(x)` | `T::qname` |
| `$extnameof(x)` | `T::cname` |
| `$offsetof(x)` | `$reflect(x).offset` |
| `$typeof(x)` | `$Typeof(x)` |
| `$typefrom(x)` | `$Typefrom(x)` |
| `$evaltype` | removed |
| `$is_const` | removed |
| `$assignable` | removed |
| `$or`, `$and`, `$concat` | `\|\|\|`, `&&&`, `+++` |

## E.5 Compile-time statement syntax

0.7 removed the parentheses and added a trailing colon:

```c3
// before
$foreach ($x, $y : $foo) { ... }
$for (var $x = 0; $x < FOO; $x++) { ... }
$switch ($Type) { ... }

// 0.8.7
$foreach $x, $y : $foo:
    ...
$endforeach

$for var $x = 0; $x < FOO; $x++:
    ...
$endfor

$switch $Type:
    $case ...
$endswitch

$switch:                  // the empty form needs the colon too
    $case cond:
$endswitch
```

## E.6 Varargs in macros

| Before | 0.8.7 |
|---|---|
| `$vacount` | `$vaarg.len` |
| `$vasplat` | `...$vaarg` |
| `$vaexpr(0)` | `$vaarg[0]` |
| `$vaconst`, `$vaexpr`, `$vatype` | removed; `$vaarg` behaves as `$vaexpr` did |

## E.7 Types and literals

| Before | 0.8.7 |
|---|---|
| `isz` | `sz` |
| `0xff_u32`, `9999i64` | suffixes `i8`–`i64`, `u8`–`u64` **removed**; use `u`, `l`, `ul`, or a cast |
| implicit signed/unsigned conversion | removed; cast explicitly |
| signedness promotion to `int` | value promotion — small unsigned types promote to `int`, not `uint` |
| `[?]` array syntax | `[*]` |
| `Foo { 1, 2 }` initializer | `(Foo){ 1, 2 }` or `{ 1, 2 }` |

```c3
// before
uint c = 0xff_u32;
long d = 9999i64;

// 0.8.7
uint c = 0xFF;          // inferred from the target
uint c = 0xFFu;
long d = 9999;
long d = 9999L;
```

`$sizeof`, `$alignof` and related now return `sz` rather than `usz`.

## E.8 Enums

| Change |
|---|
| Enums no longer cast to/from their integer ordinal implicitly |
| `+` and `-` on enums removed — use `.ordinal` |
| `++` and `--` now step through values with wrap-around |
| Enums convert implicitly to their ordinal **when used as an array index** |
| Enums can no longer declare themselves `inline` |
| `void` as an associated-value type is now a clear error, not a crash |
| The formatter no longer implicitly converts enums to ordinals |

```c3
// before
int i = my_colour;
Colour next = my_colour + 1;

// 0.8.7
int i = my_colour.ordinal;
Colour next = my_colour;
next++;                        // wraps at the end
counts[my_colour] = 5;         // index conversion still implicit
```

## E.9 Attributes

| Change |
|---|
| `@structlike` **removed** — distinct types are struct-like by default |
| `@extern` **removed** — use `@cname` |
| `@operator(!=)` **removed** — `!=` is always the negation of `==` |
| `@operator(<)` **added** — derives `<`, `<=`, `>`, `>=` |
| `@operator(construct)` removed |
| `@adhoc` removed |
| `@mustinit` added |
| `@tag` added, with `tags`/`get_tag`/`has_tag` |
| `attrdef` → `attrmacro` (both accepted; the library uses `attrmacro`) |
| `constdef` → `constset` (both accepted; the library uses `constset`) |
| Attribute declaration order changed for `alias` |

## E.10 Contracts

| Change |
|---|
| **`:` before a description is now mandatory** |
| `@return!` → `@return?`, and faults need a `:` |

```c3
// before
<* @param x "the value" *>

// 0.8.7
<* @param x : "the value" *>
```

This one breaks every pre-0.8 contract silently-looking but loudly — the file will
not parse.

## E.11 Memory and allocators

| Change |
|---|
| `tmem` is now a variable, not a function |
| Only the main thread gets implicit temp pool setup; use `@pool_init()` on other threads |
| The temp allocator supports more than two in-flight stacks |
| `object::new_*` and similar take the **allocator first** |
| `mem::@scoped` and `@stack_mem` allow inferred body parameters: `@stack_mem(1024; alloc) { ... };` |

## E.12 Removed syntax

| Removed | Replacement |
|---|---|
| `{\| \|}` expression blocks | a macro with `@body`, or a plain block |
| macro `&ref` parameters | `#expr` parameters |
| `$varef` parameters | `#expr` |
| "any-switch" | `switch (x.type)` over `typeid` |
| `.allocator = allocator` call syntax | an ordinary parameter |
| `module foo {Type}` | `module foo <Type>` |
| `?` as a fault suffix (`io::EOF?`) | `~` (`io::EOF~`) |
| the `old-enums`, `old-slice-copy`, `old-compact-eq` feature flags | — |
| `cenum`, `faultset`, `distinct` as alternative names (0.8.5) | `enum`, `excuse`, `typedef` |

## E.13 Standard library renames

A selection; the full list is in each release's "Stdlib changes" section.

| Before | 0.8.7 |
|---|---|
| `strip` / `strip_end` | `strip_prefix` / `strip_suffix` |
| `json::parse` (stream) | `json::load` |
| `json::parse_string` | `json::parse` |
| `set_cursor` | `seek` (and the old `seek` removed) |
| `HALF_PI` | `PI_2` |
| `PI_4` | `QUARTER_PI` |
| `DIV_PI` | `INV_PI` |
| `cosec` / `cotan` | `csc` / `cot` |
| `muladd` | `mad` |
| `diff_hour` | `diff_hours` |
| `DateTime.set_date` | `DateTime.set` |
| `datetime::from_date_*` | `datetime::at_*` |
| `updatec` / `update_char` | `update_byte` |
| `path::temp` | `path::tnew` |
| `Path.str_view()` | `Path` converts to `String` implicitly |
| `std::math::easing` | `std::math::ease` (0.8.7) |
| `quickselect` | `sort::select_nth` (0.8.7) |
| `Mutex.destroy` returning an optional | returns `void` |
| `BufferedChannel` / `UnbufferedChannel` as values | now pointers, via `create_buffered` / `create_unbuffered` |
| `Path` as one type | split into `PathPosix` and `PathWin` |

---

## E.14 A worked migration

Here is a pre-0.8 file and its 0.8.7 equivalent, covering most of the above.

**Before:**

```c3
module mathlib::types;

distinct Double = double;
distinct Float = float;

def DoubleList = List(<Double>);

fn Double Double.pow(Double base, double exp) @operator(^)
{
    return (Double)power::pow((double)base, exp);
}

fn int! parse(String s)
{
    if (s.len == 0) return PARSE_EMPTY?;
    return s.to_int();
}

fn void dump($Type)
{
    $foreach ($member : $Type.membersof)
    {
        io::printfn("%s (%d bytes)", $member.nameof, $Type.sizeof);
    }
}
```

**After:**

```c3
module mathlib::types;

typedef Double = inline double;
typedef Float = inline float;

alias DoubleList = List{Double};

excuse PARSE_EMPTY;

// Note: ^ is bitwise XOR and binds looser than *.
// Prefer a method; see Ch. 18.
fn Double Double.pow(Double base, double exp) => (Double)power::pow((double)base, exp);

fn int? parse(String s)
{
    if (s.len == 0) return PARSE_EMPTY~;
    return s.to_int();
}

fn void dump($Type)
{
    $foreach $member : $Type::members:
        io::printfn("%s (%d bytes)", $member.name, $member.type.size);
    $endforeach
}
```

## E.15 A migration checklist

Work through these in order; most are mechanical find-and-replace.

1. `def ` → `alias `
2. `distinct ` → `typedef `
3. `T!` → `T?` in return types and variable declarations
4. `anyfault` → `fault`
5. `FAULT?` → `FAULT~` in `return` statements
6. Fault declarations → `excuse`
7. `Foo(<T>)` → `Foo{T}`; `module foo {T}` → `module foo <T>`
8. `.sizeof` → `::size`, `.alignof` → `::alignment`, `.nameof` → `::name`, and the
   rest of the [E.4](#e4-type-properties--the-mechanical-sweep) table
9. `$typeof` → `$Typeof`, `$typefrom` → `$Typefrom`
10. Add `:` before every contract description
11. `$foreach (...)` / `$for (...)` / `$switch (...)` → trailing-colon form
12. `$vacount` → `$vaarg.len`, `$vasplat` → `...$vaarg`
13. `isz` → `sz`
14. Strip `i8`–`i64` / `u8`–`u64` literal suffixes
15. Add explicit casts where signed/unsigned conversions were implicit
16. Replace enum arithmetic with `.ordinal`
17. Flip `object::new_*` argument order so the allocator is first
18. Then compile, and work through what is left — the error messages are good

Steps 1–15 can largely be done with `sed`; the compiler will find anything you miss.
Step 15 is the one that generates the most diagnostics, and each one is a place where
C3 is now telling you about a conversion C would have done silently.

---

[Back to the index](README.md)
