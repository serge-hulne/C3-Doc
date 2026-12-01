# Example 3 — Modules

Two modules in one file, then the same thing split across files, then visibility.

## Source

`modules.c3`

```c3
module main;

import std::io;
import mymodule;

fn void main()
{
    io::printn("Hello from main");
    mymodule::myfunction();
}

// ----------------------------------------------------------------

module mymodule;

import std::io;

fn void myfunction()
{
    io::printn("Hello from mymodule");
}
```

```sh
c3c compile-run modules.c3
```

```
Hello from main
Hello from mymodule
```

## What is going on

A second `module` declaration ends the previous module's scope. One file can
therefore contain any number of modules, which is convenient for small programs and
for keeping a private helper module next to its only user.

Three details:

**Each module needs its own imports.** `mymodule` repeats `import std::io;` — the
import in `main` does not carry across the boundary. That is deliberate: a module's
imports are part of its own definition, so moving it to another file changes nothing.

**Order does not matter.** `main` calls `mymodule::myfunction()` before `mymodule`
is declared. There are no forward declarations in C3, within a module or between
them.

**Module names are lowercase.** `module MyModule;` is an error: *"The module name
must consist of only lower case letters, 0-9 and '_'."* This is enforced, not a
convention.

→ [Ch. 13 — Modules](../13-modules.md)

## One module, several files

The arrangement real projects use. All three files declare the *same* module:

```
src/
├── wordcount.c3      module wordcount;   (main)
├── tokenizer.c3      module wordcount;   (the Tokenizer struct)
└── quick_sort.c3     module wordcount;   (sorting)
```

```c3
// tokenizer.c3
module wordcount;

struct Tokenizer
{
    String str;
    usz pos;
    bool valid;
}

fn String Tokenizer.next(Tokenizer* t) { ... }
```

```c3
// wordcount.c3
module wordcount;

import std::io;

fn void main()
{
    Tokenizer tok;          // no import, no header, no qualification
    tok.init(text);
}
```

Because both files are the same module, `Tokenizer` is visible unqualified. There is
no header to keep in sync and no `#include` ordering to get right — which is the
whole point of the design.

This is [example 9](09-word-count.md)'s actual layout.

## Several modules, several files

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
    io::printfn("%f", geometry::distance(a, b));     // 5.000000
}
```

```sh
c3c compile-run geometry.c3 main.c3
```

The compiler takes the files in any order.

## Nested paths

```c3
module myapp::net::http;

fn void serve(int port) { }
```

```c3
import myapp::net::http;

fn void main()
{
    http::serve(8080);                    // last segment is the shorthand
    myapp::net::http::serve(8080);        // fully qualified also works
}
```

`import` makes the **last path segment** the usable prefix. Note the consequence:
`myapp::net::http` and `other::lib::http` both become `http::`, so they collide. That
is an argument for a flat module tree — deep paths buy you nothing at the use site.

If they do collide, or a path is just long, alias it:

```c3
import myapp::net::http;
import other::lib::http;

alias mhttp = myapp::net::http;
alias ohttp = other::lib::http;

mhttp::serve(8080);
```

## Visibility

```c3
module mylib;

import std::io;

// Default: visible to anyone who imports mylib
fn void public_api()
{
    internal_helper();
    file_helper();
}

// Visible within this module only (all its files)
fn void internal_helper() @private
{
    io::printn("internal");
}

// Visible within this file only
fn void file_helper() @local
{
    io::printn("file-local");
}

struct PublicType { int x; }
struct InternalType @private { int y; }

const PUBLIC_MAX = 100;
const SECRET @private = 42;
```

| Attribute | Visible to | C equivalent |
|---|---|---|
| (none) | the module and its importers | declared in the header |
| `@private` | the declaring module | in the .c file, not the header |
| `@local` | the declaring file | `static` |

A whole module *section* can be made private, which beats annotating every
declaration:

```c3
module mylib;
// ... public API ...

module mylib @private;
// ... everything from here on is private ...
```

The standard library uses this to split a file into a public half and a private
half. See `lib/std/collections/list.c3`, which does exactly that at line 472.

**Guidance**: mark everything `@private` that is not deliberately part of your
module's API. Widening visibility later is easy; narrowing it breaks callers.

## Re-exporting

By default your imports are yours alone — a module that imports you does not inherit
them. `@public` changes that:

```c3
module std::core::mem;
import std::core::mem::allocators @public;
```

Now anyone importing `std::core::mem` also gets `allocators`. Use it when your
public signatures *mention* types from another module, so callers do not have to
import both; avoid it otherwise.

`@norecurse` does the opposite — imports a module without its public imports, which
is how the standard library breaks import cycles:

```c3
import std::io @norecurse;
```

## Conditional modules

The idiom for platform-specific implementations is to put the condition on the
module section:

```c3
module platform @feat(WIN32);

fn void beep() { /* Windows */ }
```

```c3
module platform @feat(!WIN32);

fn void beep() { /* everything else */ }
```

Only one is compiled, so the untaken side need not type-check against the current
platform's APIs. Conditions combine with `&`, `|` and `!`:

```c3
module std::core::mem::allocators @feat(!POSIX & !WIN32, !VMEM_TEMP);
```

For conditional code *inside* a function, use `$if` instead — see
[example 8](08-tracking-allocator.md).

→ [Ch. 13 — Modules](../13-modules.md), [Ch. 16 — Compile-Time](../16-compile-time.md)

## Name resolution order

When you write a bare `foo`, the compiler looks in:

1. local scope
2. the current module
3. explicitly imported modules, if unambiguous
4. `std::core` declarations marked `@builtin`

Step 4 is why `mem`, `tmem`, `free`, `assert` and `@pool` need no import. That
marker is reserved for the standard library; `--warn-builtin` warns if you use `$$`
builtins outside it.

---

Next: [Error Handling](04-errors.md)
