# 24. The Build System

C3's build system is part of the compiler. There is no Makefile, no CMakeLists, and
no separate build language — a project is a `project.json` describing targets, and
`c3c` does the rest.

For the full command-line reference see [Appendix C](appendix-c-cli.md).

---

## 24.1 Projects

```sh
c3c init myproject
cd myproject
c3c build
c3c run
```

`c3c init` produces:

```
myproject/
├── project.json
├── src/              your code      (the "sources" path)
├── test/             unit tests     ("test-sources")
├── lib/              bundled .c3l dependencies
├── resources/        data files
├── scripts/          build scripts  ("exec")
├── linked-libs/      native libraries
├── docs/
└── build/            output — safe to delete
```

`--template` selects a different starting point:

```sh
c3c init mylib --template static-lib
c3c init mylib --template dynamic-lib
c3c init-lib mylib                      # a .c3l source library
```

## 24.2 `project.json`

```json
{
  "langrev": "1",
  "authors": ["Your Name <you@example.com>"],
  "version": "0.1.0",

  "sources": ["src"],
  "test-sources": ["test"],
  "output": "build",
  "build-dir": "build",

  "dependency-search-paths": ["lib"],
  "dependencies": [],

  "warnings": ["no-unused"],
  "opt": "O1",
  "cpu": "generic",

  "targets": {
    "myproject": {
      "type": "executable"
    },
    "mylib": {
      "type": "static-lib",
      "sources": ["src/lib"]
    }
  }
}
```

Keys at the top level are defaults; keys inside a target override them for that
target. Note the paths listed in `sources` are *directories to compile* — every
`.c3` file beneath them is included, so there is no file list to maintain.

### Target types

| `"type"` | Produces |
|---|---|
| `executable` | a program |
| `static-lib` | a static library, plus generated C headers |
| `dynamic-lib` | a shared library, plus generated C headers |
| `source-lib` | a `.c3l` source library for other C3 projects |
| `object-files` | object files only |
| `test` | a test binary |
| `benchmark` | a benchmark binary |
| `prepare` | runs only its `exec` scripts — for code generation steps |

### The keys you will actually set

**Sources and output**

```json
"sources": ["src"]
"test-sources": ["test"]
"output": "build"
"build-dir": "build"
"obj-out": "build/obj"
"name": "different-from-the-target-name"
"extension": ".bin"
```

Every `sources`-style key has a `-override` twin (`sources-override`,
`cflags-override`, `dependencies-override`, ...). The plain form *adds* to the
global setting; the `-override` form *replaces* it. This is the single most
confusing thing about `project.json`, and worth getting right before you debug a
mysterious include.

**Optimisation and safety**

```json
"opt": "O1"                  // O0..O5, Os, Oz
"optlevel": "more"           // none, less, more, max
"optsize": "none"            // none, small, tiny
"safe": true                 // bounds checks, contracts, null checks
"panic-msg": true
"debug-info": "full"         // none, line-tables, full
"single-module": false
"split-modules": true
"strip-unused": true
"trap-on-wrap": false
"static-analysis": true
"infinite-loop-detect": false
"fp-math": "strict"          // strict, relaxed, fast
"sanitize": "none"           // none, address, memory, thread
```

Remember that `opt` controls safety as well as speed — see
[Ch. 2](02-getting-started.md). If you want optimised *and* checked, say so:

```json
"optlevel": "max",
"safe": true
```

**Target platform**

```json
"target": "mingw-x64"        // or windows-x64, linux-x64, macos-aarch64, ...
"cpu": "generic"
"x86cpu": "baseline"         // baseline, ssse3, sse4, avx1, avx2-v1, avx2-v2, avx512, native
"x86vec": "default"
"reloc": "PIC"
"memory-env": "normal"       // normal, small, tiny, none
"wincrt": "dynamic"
"win-subsystem": "console"
"linux-libc": "host"         // host, gnu, musl
```

`c3c --list-targets` prints every supported target.

**Linking**

```json
"linked-libraries": ["m", "pthread"]
"linker-search-paths": ["/usr/local/lib"]
"link-args": ["-Wl,--as-needed"]
"linker": "cc"               // builtin, cc, or a path
"cc": "gcc"
"link-libc": true
"use-stdlib": true
"no-entry": false
```

**Mixing in C**

```json
"c-sources": ["csrc/**.c"]
"c-include-dirs": ["csrc/include"]
"cflags": "-O2 -Wall"
"cc": "gcc"
```

**Features and warnings**

```json
"features": ["TRACK_ALLOC", "VERBOSE"]
"warnings": ["no-unused", "no-unused-parameter", "no-unused-import"]
```

`features` is the `project.json` equivalent of `-D NAME`, testable with `$feat(NAME)`
([Ch. 16](16-compile-time.md)).

**Overriding runtime hooks**

```json
"panicfn": "my_panic"
"testfn": "my_test_runner"
"benchfn": "my_bench_runner"
"compiler-rt-module": "compiler_rt"
```

`c3c --list-project-properties` prints the complete key list with descriptions, and
is more reliable than any document — including this one — because it comes from your
compiler.

### Target dependencies and build scripts

```json
"targets": {
  "codegen": {
    "type": "prepare",
    "exec": ["scripts/generate_tables.py"]
  },
  "app": {
    "type": "executable",
    "depends-on": ["codegen"]
  }
}
```

`depends-on` targets are built first, in the order listed. `exec` scripts run from
`exec-dir` with `env` applied, and are found under `script-dir`. `--no-deps` skips
the dependency builds.

A `prepare` target plus `depends-on` is the clean way to do code generation — better
than `$exec` in a source file, because it is visible in the project file and does not
need `--trust=full`.

## 24.3 Multiple targets

```json
{
  "sources": ["src/common"],
  "targets": {
    "mylib": {
      "type": "static-lib",
      "sources": ["src/lib"]
    },
    "mytool": {
      "type": "executable",
      "sources": ["src/tool"],
      "depends-on": ["mylib"]
    },
    "mytool-debug": {
      "type": "executable",
      "sources": ["src/tool"],
      "opt": "O0",
      "features": ["DEBUG", "TRACK_ALLOC"]
    }
  }
}
```

Each target gets the global `sources` *plus* its own. A debug variant that differs
only in `opt` and `features` is a common and useful pattern — it saves passing flags
on the command line and getting them wrong.

```sh
c3c build mytool
c3c run mytool-debug
c3c build                 # the default target
```

## 24.4 Libraries

### Using one

```sh
c3c fetch-list                  # what is available
c3c fetch-info raylib
c3c fetch raylib                # fetch into the library path
c3c vendor-fetch raylib         # from the vendor collection
```

```json
{
  "dependency-search-paths": ["lib"],
  "dependencies": ["raylib"]
}
```

Or ad hoc:

```sh
c3c build --libdir ./vendor --lib raylib
```

Fetched libraries are unpacked into directories by default; `--decompress=no` keeps
them as `.c3l` files.

### Making one

```sh
c3c init-lib mylib
```

A `.c3l` library is a directory (or a compressed archive of one) with a
`manifest.json` and per-platform subdirectories.

```json
{
  "provides": "mylib",
  "version": "1.0.0",
  "langrev": "1",
  "authors": ["You <you@example.com>"],
  "sources": ["src"],
  "dependencies": [],
  "targets": {
    "linux-x64": {
      "linked-libraries": ["mylib"],
      "link-args": []
    },
    "windows-x64": {
      "linked-libraries": ["mylib"]
    },
    "mingw-x64": {
      "linked-libraries": ["mylib"]
    }
  }
}
```

The `manifest.json` keys, from the compiler's own table:

| Top-level key | Meaning |
|---|---|
| `provides` | the library name — how dependents refer to it |
| `version`, `langrev`, `authors` | metadata |
| `sources` | paths to sources, such as interface files |
| `c-sources`, `c-include-dirs`, `cc`, `cflags` | C compilation |
| `dependencies` | other C3 libraries to include |
| `exec` | scripts run on all platforms |
| `linklib-dir` | where to find the linked native libraries |
| `templates` | predefined target configurations for users of the library |
| `targets` | per-platform settings; omit to support every platform |
| `wincrt` | Windows CRT linkage |
| `vendor` | your own extensions; `c3c` ignores it |

Per-target keys are a subset — `sources`, `c-sources`, `c-include-dirs`, `cc`,
`cflags`, `dependencies`, `exec`, `linked-libraries`, `link-args`, `wincrt`, each
with its `-override` twin where applicable.

`templates` is worth knowing about: a library can ship a target configuration that
consumers select with `"template": "mylib/default"`, so they inherit the right
linker arguments without copying them.

Build and distribute:

```sh
c3c build mylib                 # the configured target type
c3c source-lib src/*.c3 -o mylib    # pack sources as a .c3l
c3c dist mylib                  # clean + build for distribution
```

`--no-compress` outputs an uncompressed directory instead of a `.c3l` archive, which
is easier to inspect and to commit to a monorepo.

`c3c --list-manifest-properties` prints the authoritative key list.

## 24.5 Everyday commands

```sh
c3c build [target]              # build
c3c run [target] -- args...     # build if needed, then run
c3c clean                       # delete build output
c3c clean-run [target]          # clean, then run
c3c dist [target]               # clean, build for distribution
c3c test [target]               # run @test functions
c3c benchmark [target]          # run @benchmark functions
c3c docgen                      # generate documentation
```

Without a project:

```sh
c3c compile a.c3 b.c3 -o prog
c3c compile-run a.c3 -- arg1
c3c compile-only a.c3
c3c static-lib a.c3 -o mylib
c3c dynamic-lib a.c3 -o mylib
```

Useful for diagnosis:

```sh
c3c compile -C prog.c3          # type-check only, no codegen
c3c compile --emit-llvm prog.c3 # LLVM IR per module
c3c compile --emit-asm prog.c3  # assembly per module
c3c compile -P prog.c3          # the AST, as JSON
c3c --build-env compile prog.c3 # what the compiler thinks the environment is
c3c compile --stats=full prog.c3  # timings and memory
c3c compile --print-linking prog.c3  # the exact linker invocation
```

`--print-linking` is the first thing to reach for when a link fails — it shows
exactly what was passed to `cc`, which usually makes the problem obvious.

## 24.6 Trust levels

`$exec` and `exec` can run arbitrary commands during a build, so they are gated:

| Level | Permits |
|---|---|
| `none` (default) | neither |
| `include` | `$include` |
| `full` | `$include`, `$exec` and `exec` |

```sh
c3c build --trust=full
```

This is a real security boundary, not a formality: a dependency with `$exec` can run
anything on your machine at build time. Default to `none`, and read what you are
enabling before raising it.

## 24.7 Validation strictness

```sh
c3c build --validation=lenient     # default
c3c build --validation=strict
c3c build --validation=obnoxious
```

Worth running `--validation=strict` occasionally even if you do not build with it;
it surfaces things that are legal but probably not what you meant.

Warnings can be promoted to errors individually:

```sh
c3c build --warn-deadcode=error --warn-unusedlocal=error
```

The full set is in [Appendix C](appendix-c-cli.md).

## 24.8 A worked `project.json`

Putting the pieces together for a realistic project — a library, a CLI that uses it,
a debug build, and a generation step:

```json
{
  "langrev": "1",
  "authors": ["Serge <serge@example.com>"],
  "version": "0.3.0",

  "sources": ["src/common"],
  "test-sources": ["test"],
  "output": "build",
  "build-dir": "build",

  "dependency-search-paths": ["lib"],
  "dependencies": [],

  "warnings": ["no-unused-parameter"],
  "opt": "O1",

  "targets": {
    "tables": {
      "type": "prepare",
      "exec": ["scripts/gen_tables.py"]
    },

    "wordcount": {
      "type": "static-lib",
      "sources": ["src/wordcount"],
      "depends-on": ["tables"]
    },

    "wc": {
      "type": "executable",
      "sources": ["src/cli"],
      "depends-on": ["wordcount"],
      "optlevel": "max",
      "safe": true
    },

    "wc-debug": {
      "type": "executable",
      "sources": ["src/cli"],
      "depends-on": ["wordcount"],
      "opt": "O0",
      "features": ["TRACK_ALLOC", "VERBOSE"]
    }
  }
}
```

```sh
c3c run wc -- input.txt         # fast, still checked
c3c run wc-debug -- input.txt   # leak report, verbose logging
c3c test -O1
```

Note the `wc` target: `"optlevel": "max"` with `"safe": true` gives a fully
optimised binary that still bounds-checks. That combination is usually the right
default for a shipped tool, and it is not what any single `-O` flag gives you.

---

Next: [Appendix A — Attribute Reference](appendix-a-attributes.md)
