# 2. Getting Started

## 2.1 Installing the compiler

C3 ships as a single binary, `c3c`, which bundles the standard library and drives
LLVM. There is no separate runtime to install.

**Pre-built releases** — [github.com/c3lang/c3c/releases](https://github.com/c3lang/c3c/releases)
has binaries for Windows, macOS and Linux. On Windows there is also an installer.
Unpack, put the directory on your `PATH`, done.

**Package managers** — availability varies and lags releases; check before relying
on it. Homebrew, the Arch AUR and Nix all carry it at the time of writing.

**From source** — needs CMake and LLVM development libraries (the version required
is stated in the repository's `README.md`; it moves with LLVM releases):

```sh
git clone https://github.com/c3lang/c3c.git
cd c3c
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

C3 uses the system C compiler as its linker by default, so you also need a working
`cc`/`clang`/MSVC installation — the same one you would use for C.

Verify:

```sh
c3c --version
```

### On Windows: MSVC or MinGW

C3 supports two distinct Windows targets, and which one you want depends on which
toolchain you already have:

| Target | Triple | ABI | Needs |
|---|---|---|---|
| `windows-x64` | `x86_64-pc-windows-msvc` | MSVC | the Windows SDK, MSVC or clang-cl |
| `mingw-x64` | `x86_64-w64-windows-gnu` | MinGW / GNU | an MSYS2 or MinGW-w64 GCC |

Both produce `.exe` executables and `.lib` static libraries. Select explicitly with:

```sh
c3c compile --target mingw-x64 hello.c3
```

or per target in `project.json`:

```json
"targets": {
  "myproject": {
    "type": "executable",
    "target": "mingw-x64"
  }
}
```

**Working in MSYS2** — run `c3c` from a UCRT64 or MINGW64 shell so that the GCC it
uses as a linker is on the `PATH`, and make sure you are not mixing a
`windows-x64` build with a MinGW `cc`: the two ABIs differ in struct passing and
name decoration, and the failure mode is link errors or silent corruption rather
than a clear diagnostic. If `c3c` picks the wrong linker, point it at the right
one:

```sh
c3c compile --target mingw-x64 --cc /ucrt64/bin/gcc.exe hello.c3
```

The `--wincrt=` option (`none`, `static`, `static-debug`, `dynamic`,
`dynamic-debug`) controls C runtime linkage and applies to the MSVC target; under
MinGW the GNU toolchain's own runtime is used instead.

Note also that MSYS2 paths and Windows paths are not interchangeable. `c3c` is a
native Windows binary, so it wants `C:/path/to/thing` (or a relative path), not
`/c/path/to/thing`. Relative paths inside a project avoid the problem entirely,
which is one more reason to use `project.json` rather than long command lines.

## 2.2 Hello, World

The smallest complete program:

```c3
import std::io;

fn void main()
{
    io::printn("Hello, World!");
}
```

Save as `hello.c3` and run it in one step:

```sh
c3c compile-run hello.c3
```

```
Program linked to executable 'hello'.
Launching hello...
Hello, World!
```

Three things to note before we go further.

**`fn` introduces a function.** Return type comes after the keyword, then the name:
`fn void main()`. This is not cosmetic — it is what lets the parser work without a
symbol table, and it is why C3 has no "is this a declaration or an expression?"
ambiguity.

**`io::printn` is a path, not an object member.** `::` separates module path
components; `.` is only ever member access. `io::printn` resolves to
`std::io::printn` because `import std::io;` makes the module's own last path
segment usable as a shorthand.

**There is no `module` declaration here.** A file without one belongs to an
implicit module named after the file. That is fine for a single-file script and a
bad idea for anything larger — see [Ch. 13](13-modules.md).

A fuller version, which is what `c3c init` generates:

```c3
module hello;

import std::io;

fn int main(String[] args)
{
    io::printn("Hello, World!");
    return 0;
}
```

### Allowed signatures for `main`

The compiler accepts exactly these shapes (plus `@winmain` variants on Windows):

```c3
fn void main()                          // simplest
fn int  main()                          // with exit code
fn void main(String[] args)             // with arguments
fn int  main(String[] args)             // both
fn int  main(CInt argc, char** argv)    // C-style; the int return is required
```

`args[0]` is the program name, as in C. `args.len` is the count — there is no
separate `argc` to keep consistent.

> The return type of `main` may not be an optional. `fn int? main()` is an error.
> If `main` needs to call fallible code, handle the fault there, or wrap the body
> in a `fn void? run()` and call it from `main`.

## 2.3 The compiler's two modes

`c3c` works either on loose files or on a project.

### Loose files

```sh
c3c compile a.c3 b.c3 -o myprogram     # build
c3c compile-run a.c3                   # build and run
c3c compile-run a.c3 -- arg1 arg2      # build and run, passing arguments
c3c compile-only a.c3                  # compile, don't link
```

Good for experiments, single-file tools and reproducing bugs. Note the `--`
separator: arguments after it go to your program, not to `c3c`.

### Projects

```sh
c3c init myproject
cd myproject
c3c build
c3c run
```

`c3c init` creates:

```
myproject/
├── project.json          the build description
├── src/                  your code
│   └── myproject.c3
├── test/                 unit tests (c3c test)
├── lib/                  bundled .c3l dependencies
├── resources/            data files
├── scripts/              build scripts (exec)
├── linked-libs/          native libraries to link
├── docs/
└── build/                output; safe to delete
```

Everything under the paths listed in `sources` is compiled — there is no file list
to maintain. A generated `project.json` looks like this:

```json
{
  "langrev": "1",
  "warnings": ["no-unused"],
  "dependency-search-paths": ["lib"],
  "dependencies": [],
  "authors": ["Your Name <you@example.com>"],
  "version": "0.1.0",
  "sources": ["src"],
  "output": "build",
  "targets": {
    "myproject": {
      "type": "executable"
    }
  }
}
```

The full key list is in [Ch. 24](24-build-system.md) and
[Appendix C](appendix-c-cli.md).

## 2.4 The commands you will actually use

| Command | Does |
|---|---|
| `c3c compile-run <files>` | Build and run loose files. The REPL substitute. |
| `c3c build [target]` | Build a project target. |
| `c3c run [target]` | Build if needed, then run. |
| `c3c test` | Build and run `@test` functions. |
| `c3c clean` | Delete build output. |
| `c3c docgen` | Generate documentation from doc comments. |
| `c3c init <name>` | New executable project. |
| `c3c init-lib <name>` | New library project. |

Full reference: [Appendix C](appendix-c-cli.md).

## 2.5 Optimisation levels, and why `-O0` is not just "slow"

In C3 the `-O` level selects *safety* as well as speed, which is not how C works:

| Level | Optimisation | Safety checks | Debug info |
|---|---|---|---|
| `-O0` | none | **yes** | yes |
| `-O1` | high | **yes** | yes |
| `-O2` | high | no | yes |
| `-O3` | high, single module | no | yes |
| `-O4` | highest, relaxed maths | no | yes, no panic messages |
| `-O5` | highest, fast maths | no | no panic messages, no backtrace |
| `-Os` | small code | no | no |
| `-Oz` | tiny code | no | no |

"Safety checks" means array bounds checking, null pointer checks, and runtime
evaluation of `@require`/`@ensure` contracts. At `-O0` and `-O1` these are on; from
`-O2` up they are compiled out.

The practical consequence: **develop and test at `-O1`, not `-O2`.** You get
optimised code *and* the checks. Moving to `-O2` to "make the tests faster" silently
discards the bounds checking that makes the tests worth running.

You can also decouple the two explicitly:

```sh
c3c compile --safe=yes --optlevel=max prog.c3
```

## 2.6 Feature flags

`-D NAME` defines a feature flag, testable at compile time with `$feat(NAME)`:

```c3
fn void setup()
{
    $if $feat(VERBOSE_LOGGING):
        io::printn("verbose mode");
    $endif
}
```

```sh
c3c compile-run -D VERBOSE_LOGGING prog.c3
```

Feature names are all-uppercase. This is a compile-time branch, not a runtime one:
the untaken side is not compiled at all, so it does not need to type-check against
your current build configuration — handy for platform-specific code. See
[Ch. 16](16-compile-time.md).

## 2.7 Editor support

- **VS Code** — "C3" extension (syntax highlighting, LSP client)
- **JetBrains IDEs** — "C3 Language" plugin
- **Vim/Neovim** — `c3.vim`, plus `tree-sitter-c3`
- **Emacs** — `c3-ts-mode`

The compiler emits machine-readable diagnostics with `--lsp` (or `--lsp2`, which
adds the span length), which is what the LSP integrations consume. `c3c --lsp -C`
type-checks without generating code and is the right thing to wire to a
save-hook.

Formatting is handled outside the compiler — `c3c` 0.8.7 has no `format`
subcommand and does not read a config file for it. The editor extensions ship a
formatter that reads a `.c3fmt` file from the project root, with keys such as:

```yaml
use_tabs: true
tab_size: 4
indent_width: 4
max_blank_line_between_statements: 1
max_line_length: 120
brace_style: ALLMAN
else_on_newline: true
```

The standard library and compiler sources use tabs and Allman braces (opening
brace on its own line), which is the de facto house style.

---

Next: [From C to C3](03-c-to-c3-orientation.md)
