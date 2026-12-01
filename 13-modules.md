# 13. Modules

Modules replace headers, include guards, forward declarations, `static`, and the
`library_prefix_` naming convention. This is the part of C3 that most reduces
day-to-day friction compared with C.

## 13.1 Declaring and importing

```c3
// geometry.c3
module geometry;

struct Point
{
    double x;
    double y;
}

fn double distance(Point a, Point b)
{
    double dx = a.x - b.x;
    double dy = a.y - b.y;
    return math::sqrt(dx * dx + dy * dy);
}
```

```c3
// main.c3
module app;

import std::io;
import geometry;

fn void main()
{
    geometry::Point a = { 0, 0 };
    geometry::Point b = { 3, 4 };
    io::printfn("%f", geometry::distance(a, b));
}
```

That is the whole mechanism. There is no header to write, no prototype to duplicate,
and no `#include` ordering to get right.

### Declaration order does not matter

```c3
module demo;

fn void main()
{
    helper();              // defined below — fine
    Thing t;               // declared below — also fine
}

fn void helper() { }

struct Thing { int x; }
```

Within a module — and across the files of a module — everything is visible to
everything else, regardless of order. Mutually recursive types and functions need no
forward declarations.

### Paths

```c3
module my_app::net::http;
import my_app::net::http;

http::serve();             // the last segment is the shorthand
my_app::net::http::serve();  // fully qualified also works
```

`import` makes the module's **last path segment** usable as a prefix. Importing
`std::io` gives you `io::`, importing `my_app::net::http` gives you `http::`.

Module path segments must be lowercase (letters, digits, `_`). `::` is only ever a
path separator and `.` is only ever member access, so a qualified name is always
visually distinct from a field access.

### Shortening with `alias`

```c3
import std::collections::list;
alias cl = std::collections::list;
```

Useful when two imports would collide, or a path is just long.

## 13.2 Several modules, one file; one module, several files

Both directions are allowed, and both are useful.

**Several modules in one file** — handy for a small program, or for grouping a
private helper module next to its user:

```c3
module main;
import std::io;
import mymodule;

fn void main()
{
    io::printn("Hello from main");
    mymodule::myfunction();
}

// ----------------------------------------

module mymodule;
import std::io;

fn void myfunction()
{
    io::printn("Hello from mymodule");
}
```

A second `module` declaration simply ends the previous module's scope. Note that
each module needs its own `import` statements — imports do not carry across the
boundary, which is exactly what you want.

**One module in several files** — how real projects are organised:

```
src/
├── wordcount.c3      module wordcount;   (main)
├── tokenizer.c3      module wordcount;   (Tokenizer)
└── quick_sort.c3     module wordcount;   (sorting)
```

All three files say `module wordcount;`, and together they form one namespace. The
`Tokenizer` struct declared in `tokenizer.c3` is usable unqualified in
`wordcount.c3` with no import and no header. See the
[word count example](examples/09-word-count.md).

This is the right default for a cohesive component: split by file for readability,
keep one module for the namespace.

## 13.3 Visibility

Three levels, as attributes:

```c3
module mylib;

fn void public_api() { }              // default — anyone importing mylib
fn void internal() @private { }       // this module only
fn void file_helper() @local { }      // this file only

struct PublicType { }
struct Internal @private { }

const PUBLIC_MAX = 100;
const SECRET @private = 42;
```

| Attribute | Visible to |
|---|---|
| (none) | the module, and any module importing it |
| `@private` | the declaring module (all its files) |
| `@local` | the declaring file |

Mapping from C: `@local` is `static`; `@private` is "in the .c file, not in the
header"; the default is "in the header".

An entire module section can be marked private, which saves annotating every
declaration:

```c3
module std::collections::list;
// ... public API ...

module std::collections::list @private;
// ... everything from here on is private ...
```

The standard library uses this to split a file into a public half and a private
half, which is a readable alternative to scattering `@private` everywhere.

### Re-exporting with `import ... @public`

By default, your imports are yours alone — a module that imports you does not get
your imports. `@public` changes that:

```c3
module std::core::mem;
import std::core::mem::allocators @public;
```

Now anyone importing `std::core::mem` also gets `allocators`. Use it when your
module's public API mentions types from another module, so callers do not have to
import both. Use it sparingly otherwise; it is how namespaces turn into soup.

### `@norecurse`

```c3
import std::io @norecurse;
```

Imports a module without recursively pulling in *its* public imports. The standard
library uses it to break import cycles — `hashmap` needs `io` for `Printable`, but
pulling in everything `io` re-exports would be circular.

## 13.4 Conditional compilation

### `@if` on declarations

```c3
fn void setup() @if(env::WIN32)
{
    // Windows version
}

fn void setup() @if(!env::WIN32)
{
    // everything else
}
```

Two functions with the same name and mutually exclusive `@if` conditions is the
idiom for platform-specific implementations. Only one is compiled, so only one
exists.

### `@if` and `@feat` on modules

The cleanest form puts the condition on the whole module section:

```c3
module std::core::mem::allocators @feat(LIBC);
// ... libc-based implementation ...

module std::core::mem::allocators @feat(WIN32);
// ... Win32 implementation ...

module std::core::mem::allocators @feat(LIBC) @feat(!WIN32) @feat(!POSIX);
// ... fallback ...
```

Conditions can be combined with `&`, `|` and `!` inside one `@feat`:

```c3
module std::core::mem::allocators @feat(!POSIX & !WIN32, !VMEM_TEMP);
```

Multiple `@feat` attributes are ANDed; a comma-separated list inside one `@feat` is
also ANDed.

```c3
module std::compression::qoi @feat(!QOI_NO_STDIO);
```

Feature flags come from `-D NAME` on the command line or `features` in
`project.json`, plus the built-in platform flags. The environment constants live in
`std::core::env`:

```c3
// platform
env::WIN32  env::POSIX  env::LINUX  env::DARWIN  env::BSD_FAMILY
env::FREEBSD  env::OPENBSD  env::NETBSD  env::WASM  env::WASI  env::EMSCRIPTEN
env::OS_TYPE  env::ARCH_TYPE  env::X86_64  env::X86  env::AARCH64
env::ARCH_32_BIT  env::ARCH_64_BIT  env::BIG_ENDIAN  env::REGISTER_SIZE

// libc and runtime
env::LIBC  env::NO_LIBC  env::CUSTOM_LIBC  env::MEMORY_ENV
env::BACKTRACE  env::NATIVE_STACKTRACE  env::TRACK_MEMORY

// build configuration
env::COMPILER_SAFE_MODE  env::COMPILER_OPT_LEVEL  env::DEBUG_SYMBOLS
env::PANIC_MSG  env::TESTING  env::BENCHMARKING

// type support
env::I128_NATIVE_SUPPORT  env::F16_SUPPORT  env::F128_SUPPORT  env::MAX_VECTOR_SIZE
```

`env::COMPILER_SAFE_MODE` is the one to branch on when you want extra validation
that disappears in release builds, since it tracks the same switch as bounds
checking and contracts.

### `$if` inside a function

For conditional code *within* a function body, use the compile-time statement:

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

    // use a
}
```

The untaken branch is not compiled, so it need not type-check against the current
configuration — which is the whole point when the two branches use different APIs.
See [Ch. 16](16-compile-time.md) and the
[tracking allocator example](examples/08-tracking-allocator.md).

Note the distinction:

| Form | Applies to |
|---|---|
| `@if(cond)` | a declaration — function, type, variable, module |
| `$if cond:` | statements inside a function body |

## 13.5 Generic modules

A module can take compile-time parameters in angle brackets. This is how the
standard library's containers are written:

```c3
module std::collections::list <Type>;

struct List
{
    sz size;
    sz capacity;
    Allocator allocator;
    Type* entries;
}

fn void List.push(&self, Type element) { ... }
```

Instantiated with braces:

```c3
import std::collections::list;

List{int} numbers;
List{String} names;

alias PersonList = List{Person};        // usually worth naming
```

Multiple parameters, and non-type parameters:

```c3
module std::collections::map <Key, Value>;
module std::collections::fixedlist <Type, MAX_SIZE>;
module std::collections::bitset <SIZE>;
```

```c3
HashMap{String, usz} counts;
FixedList{int, 64} small;
BitSet{256} flags;
```

Each distinct instantiation generates its own specialised code — monomorphisation,
as in C++ templates or Rust generics, with no boxing and no runtime dispatch.

> **Changed in 0.8**: the `module foo {Type}` generic *declaration* syntax was
> removed. Declaration uses angle brackets `<Type>`; *instantiation* uses braces
> `{int}`. Both forms appear in older documentation, which is confusing — the rule
> is: **angle brackets to declare, braces to use**.

> **New in 0.8.7**: `--max-generic-instances` caps how many instances one generic
> may implicitly spawn, default 4096. If you hit it you probably have an accidentally
> recursive instantiation.

Full treatment in [Ch. 19](19-generics.md).

## 13.6 Name resolution

When you write `foo`, the compiler looks in order:

1. local scope (variables, parameters)
2. the current module
3. explicitly imported modules, if the name is unambiguous
4. `std::core` modules marked `@builtin`

`@builtin` is why `mem`, `tmem`, `free`, `assert` and `@pool` work without any
import — `std::core` marks them so. You cannot mark your own declarations
`@builtin` and have them picked up globally; it is reserved for the standard
library, and the compiler warns when builtins are used outside it
(`--warn-builtin`).

When a name is ambiguous between two imports, qualify it:

```c3
import first;
import second;

// both define `process`
first::process();
second::process();
```

The compiler reports the ambiguity rather than picking one.

## 13.7 Structuring a project

A workable default for anything non-trivial:

```
src/
├── main.c3              module myapp;
├── config.c3            module myapp::config;
├── net/
│   ├── http.c3          module myapp::net::http;
│   └── socket.c3        module myapp::net::socket;
└── util/
    └── strings.c3       module myapp::util::strings;
```

Directory layout and module paths are conventionally parallel, but **the compiler
does not require it**. `sources` in `project.json` lists directories to compile, and
module names come entirely from the `module` declarations. Keeping them parallel is
for humans.

Guidelines that hold up:

- One module per *concept*, spread over as many files as readability wants.
- Mark everything `@private` that is not deliberately part of the module's API. It
  is much easier to widen visibility later than to narrow it.
- Prefer a flat module tree. Deep paths mean long qualified names, and the
  last-segment shorthand means `a::b::c::thing` and `x::y::thing` collide at
  `thing::` anyway.
- Use `import ... @public` only when your public signatures mention the other
  module's types.

---

Next: [Memory and Allocators](14-memory-and-allocators.md)
