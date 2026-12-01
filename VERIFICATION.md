# Verification

The manual's claims are checked two ways: by reading the compiler and standard
library sources, and by compiling and running code.

## Running the suite

```sh
./verify/run.sh           # compile and run everything, compare against expected output
./verify/run.sh -v        # also print each program's output
C3C=/path/to/c3c ./verify/run.sh
```

Exit code 0 means every documented behaviour was confirmed. A non-zero exit is the
number of mismatches, and each one prints the expected and actual output.

`verify/src/` holds the cases:

- `*.c3` with a matching `*.expected` — must compile, run, and produce exactly that
  output.
- `err_*.c3` — must **fail** to compile, with the message named in the
  `// EXPECT-ERROR:` header on line 1.

Add a case whenever you add a claim worth defending. The fixtures are deliberately
small and each one names the chapter it is defending.

## Status as written

| | |
|---|---|
| Verified against | **c3c 0.8.4**, LLVM 22.1.8 |
| Platform | Windows 11 / MSYS2, target `x86_64-w64-windows-gnu` |
| Suite result | 22 passed, 0 failed |
| Documented against | **0.8.7** sources (the `c3c/` clone in this repository) |

Note the gap: the manual is written against the 0.8.7 **sources**, but the available
**binary** was 0.8.4. Everything the suite covers is confirmed on 0.8.4; the 0.8.5
to 0.8.7 items listed below are read from the sources and release notes but have not
been executed.

## Errors this found in the first draft

Worth recording, because they are the kinds of claim that are easy to get wrong from
reading alone, and because each is now a regression test.

| Claim as first written | Actually |
|---|---|
| Bad format specifiers silently print `<BAD FORMAT>` | **Compile errors** for literal format strings, via `@format`. `<BAD FORMAT>` only happens for a format string built at runtime. |
| `@operator(len)` gives you `x.len` | It gives `lengthof(x)`, `foreach` and `x.len()`. Bare `x.len` is an error on a user type — that property is for built-in arrays, slices and strings. |
| `%s` on a plain struct prints its fields | It prints `<struct type:..., addr:...>`. `io::printn(v)` prints the fields; `printf` cannot, because its arguments are `any` and a runtime `typeid` has no `.members`. |
| `'TEST'` is 1414743380 | 1413829460 (`0x54455354`). |
| C's `a & b == c` wart becomes a silent difference | Mixing *different* bitwise operators is a **compile error**; bitwise-vs-comparison and bitwise-vs-arithmetic are the silent ones. |
| `int x = 1, y = 2;` is fine | Multi-declarator statements may not have initialisers. |
| `mem::alloc_array` returns a pointer | It returns a **slice**, and is `@nodiscard`. |
| `int.typeid`, `T.sizeof` | `int::typeid`, `T::size` — `::` for a static type, `.` only on a runtime `typeid` value. |
| `is_approx(a, b)` | The epsilon is required: `is_approx(a, b, eps)`. |
| `@callconv(stdcall)` | Takes a **string**: `@callconv("stdcall")`, and only `cdecl`/`stdcall`/`veccall` exist. |
| `ArenaAllocator.init(&buffer)` / `reset()` | `init(char[] slice)`; `clear()` resets fully, `reset(mark)` rolls back to a mark. |
| `to_format` returns `usz?` | `sz?`. The compiler checks it against the interface. |
| `@init` priority direction unstated | 1–65535, lower runs earlier, omitted means last. |
| The `inline` struct member may be anywhere | It must be the **first** member, and only structs may have one. |

## What to re-check on a different platform

Most of the manual is platform-independent, but these are worth re-running when you
move to macOS:

| Area | Why it might differ |
|---|---|
| **The whole suite** | `./verify/run.sh` is the quick answer. |
| `char` signedness via `CChar` | `CChar` is `$$C_CHAR_IS_SIGNED ??? ichar : char`, so it flips on platforms where C's `char` is signed. C3's own `char` stays unsigned everywhere. |
| `CLong` width | 64-bit on macOS/Linux, 32-bit on Windows. [Ch. 21](21-c-interop.md) says so; confirm. |
| Default target and linker | `x86_64-w64-windows-gnu` here; `aarch64-apple-darwin` or similar there. The `mingw-x64` / `windows-x64` discussion in [Ch. 2](02-getting-started.md) and [Ch. 21](21-c-interop.md) is Windows-only. |
| Backtraces in the leak report | The sample output in [example 8](examples/08-tracking-allocator.md) shows Windows CRT frames (`__scrt_common_main_seh`, `BaseThreadInitThunk`). macOS frames will differ; the C3 frames should not. |
| `@link(env::POSIX, "m")` | The libm linkage in [example 10](examples/10-math-library.md) is POSIX-conditional, so it takes effect on macOS and not here. |
| Path handling | `std::io::path` splits into `PathPosix` / `PathWin`; the `Path::typeid == PathPosix` branches run differently. |
| `float128` support | Software-emulated on most targets; `env::F128_SUPPORT` reports it. |
| Struct address/typeid values in output | The `printing` fixture avoids printing them for exactly this reason. |

## What to re-check on a newer compiler

The manual documents 0.8.7, so a Homebrew `c3c` at 0.8.7 or later should match it
*better* than 0.8.4 did. The items below were written from the sources and release
notes without being executed — they are the first things to confirm:

| Item | Chapter | Introduced |
|---|---|---|
| `sort::select_nth` (replacing `quickselect`) | [22](22-standard-library-tour.md), [ex 9](examples/09-word-count.md) | 0.8.7 |
| `std::math::ease` (replacing `easing`) | [22](22-standard-library-tour.md) | 0.8.7 |
| `--max-generic-instances` | [19](19-generics.md), [C](appendix-c-cli.md) | 0.8.7 |
| `--lsp2`, `--static-analysis` | [2](02-getting-started.md), [C](appendix-c-cli.md) | 0.8.7 |
| Subscript-overload fallback removal | [6](06-arrays-slices-vectors.md), [18](18-operator-overloading.md) | 0.8.7 |
| `foreach` over a slice variable evaluated once | [6](06-arrays-slices-vectors.md) | 0.8.7 |
| `@ensure` checking the returned value, not the post-`defer` variable | [17](17-contracts.md) | 0.8.7 |
| `@const` macros rejecting `void?` | [15](15-macros.md) | 0.8.7 |
| `&` parameter on an interface method now an error | [20](20-interfaces-and-any.md) | 0.8.7 |
| Default value on a method's self parameter now an error | [10](10-functions.md) | 0.8.7 |
| `&&` taking a genuine temporary address | [D](appendix-d-operators.md) | 0.8.7 |
| `String.tokenize` with an empty separator | [7](07-strings.md) | 0.8.7 |
| Duplicate `case` detection for strings, floats, bools, faults, pointers | [11](11-statements.md) | 0.8.7 |
| Docgen showing attributes and linking `attrmacro`s | [17](17-contracts.md), [A](appendix-a-attributes.md) | 0.8.7 |
| C backend supporting MSVC and tcc | [2](02-getting-started.md) | 0.8.7 |

Also worth a look if the compiler is newer than 0.8.7: anything in the manual marked
**Changed in 0.8** or **New in 0.8.7** is, by definition, the material most likely
to have moved again. `c3c/releasenotes.md` is the authority, and the following
options print the truth for whatever binary you have:

```sh
c3c --list-keywords
c3c --list-attributes
c3c --list-builtins
c3c --list-type-properties
c3c --list-operators
c3c --list-precedence
c3c --list-project-properties
c3c --list-manifest-properties
c3c --list-targets
```

## What the suite does not cover

Honest limits:

- **The larger examples.** [Example 9](examples/09-word-count.md) (word count),
  [10](examples/10-math-library.md) (maths library) and
  [11](examples/11-html-components.md) (HTML generation) were compiled and run
  during writing, but are not in the suite because they need input files and
  multi-file projects. Their *corrected* forms ran correctly; so did the originals.
- **Threading, networking, and the GUI bindings.** Mentioned in
  [Ch. 22](22-standard-library-tour.md), not exercised.
- **Most standard library signatures.** They were read from `lib/std`, which is
  reliable, but only the ones in the fixtures have been executed.
- **Build-system keys.** The `project.json` and `manifest.json` tables come from
  the compiler's own key lists, so they are accurate for 0.8.7, but no project was
  built with every key set.
- **Cross-compilation.** Only the host target was used.
