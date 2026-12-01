# Appendix C — Compiler Command-Line Reference

Complete option list for `c3c` 0.8.7, from the compiler's own help text.

```sh
c3c -h          # common options
c3c -hh         # everything
```

---

## C.1 Commands

### Project commands

| Command | Does |
|---|---|
| `build [<target>]` | Build the target in the current project. |
| `run [<target>] [-- <args>]` | Run (and build if needed) the target. |
| `clean` | Clean all build files. |
| `clean-run [<target>] [-- <args>]` | Clean, then run the target. |
| `dist [<target>]` | Clean and build a target for distribution. |
| `test [<target>]` | Run the unit tests for the target. |
| `benchmark [<target>]` | Run the benchmarks for the target. |

### File commands

| Command | Does |
|---|---|
| `compile <files>` | Compile files without a project into an executable. |
| `compile-run <files> [-- <args>]` | Compile then immediately run. |
| `compile-only <files>` | Compile but do not link. |
| `compile-test <files>` | Compile into a test executable and run the tests. |
| `compile-benchmark <files>` | Compile into a benchmark executable and run it. |
| `static-lib <files>` | Compile into a static library. |
| `dynamic-lib <files>` | Compile into a dynamic library. |
| `source-lib <files>` | Pack into a source library (`.c3l`); `-o` sets the name. |

### Project and library management

| Command | Does |
|---|---|
| `init <name>` | Initialise a new project structure. |
| `init-lib <name>` | Initialise a new library structure. |
| `project <subcommand>` | Manipulate or view project files. |
| `fetch <library>...` | Fetch one or more libraries. |
| `vendor-fetch <library>...` | Fetch from the vendor collection. |
| `fetch-list` | Print all available libraries. |
| `fetch-info <library>` | Print information about a library. |
| `fetch-sdk <windows\|macos\|android>` | Fetch an SDK for cross-compiling. |
| `docgen [<paths>]` | Generate documentation. |

---

## C.2 General options

| Option | Effect |
|---|---|
| `-h`, `-hh`, `--help` | Help; `-hh` for the full list. |
| `-V`, `--version` | Print version information. |
| `-q`, `--quiet` | Silence unnecessary output. |
| `-v`, `-vv`, `-vvv` | Verbose output, increasing. |
| `--about` | A short description of C3. |
| `--build-env` | Print build environment information. |
| `--stats=<none\|summary\|full\|json>` | Compiler timings and memory. `-vv` implies `summary`. |
| `--stats-file <path>` | Write JSON statistics here; implies `--stats=json`. |
| `-E` | Lex only. |
| `-P` | Parse only, output the AST as JSON. |
| `-C` | Lex, parse and check only — no codegen. |
| `-` | Read code from standard input. |
| `-o <file>` | Write output to this file. |
| `-D <name>` | Add a feature flag. |
| `-U <name>` | Remove a feature flag. |

`-C` is the right option for an editor save-hook: it type-checks without generating
code.

---

## C.3 Optimisation and safety

| Option | Optimisation | Safety checks | Debug info |
|---|---|---|---|
| `-O0` | none | **yes** | yes |
| `-O1` | high | **yes** | yes |
| `-O2` | high | no | yes |
| `-O3` | high, single module | no | yes |
| `-O4` | highest, relaxed maths | no | yes, no panic messages |
| `-O5` | highest, fast maths | no | no panic messages, no backtrace |
| `-Os` | high, small code, single module | no | no |
| `-Oz` | high, tiny code, single module | no | no backtrace |

The `-O` level controls safety as well as speed. To decouple them:

| Option | Effect |
|---|---|
| `--safe=<yes\|no>` | contracts, bounds checks, null checks |
| `--panic-msg=<yes\|no>` | panic message output |
| `--optlevel=<none\|less\|more\|max>` | optimisation level alone |
| `--optsize=<none\|small\|tiny>` | size optimisation alone |

```sh
c3c compile --optlevel=max --safe=yes prog.c3    # fast AND checked
```

### Individual optimisations

| Option | Effect |
|---|---|
| `--unroll-loops=<yes\|no>` | loop unrolling |
| `--loop-vectorize=<yes\|no>` | loop auto-vectorisation |
| `--slp-vectorize=<yes\|no>` | SLP auto-vectorisation |
| `--merge-functions=<yes\|no>` | function merging |
| `--function-sections=<yes\|no>` | each function in its own section |
| `--data-sections=<yes\|no>` | each global in its own section |
| `--single-module=<yes\|no>` | compile all modules together; more inlining |
| `--split-modules=<yes\|no>` | split large modules for parallel compilation (default at `-O0`) |
| `--strip-unused=<yes\|no>` | strip unused code and globals (default yes) |
| `--fp-math=<strict\|relaxed\|fast>` | floating-point behaviour |
| `--implicit-float=<yes\|no>` | allow implicit floating-point code generation |
| `--trap-on-wrap` | panic on integer overflow instead of wrapping |
| `--infinite-loop-detect=<yes\|no>` | panic on empty infinite loops in safe mode |
| `--static-analysis=<yes\|no>` | null-pointer tracking and similar (default yes) |
| `--sanitize=<none\|address\|memory\|thread>` | enable a sanitizer |

---

## C.4 Debug information

| Option | Effect |
|---|---|
| `-g` | Emit debug info. |
| `-g0` | Emit no debug info. |
| `-gline-tables-only` | Line tables only. |
| `--show-backtrace=<yes\|no>` | Detailed backtrace on segfaults. |
| `--win-debug=<codeview\|dwarf>` | Windows debug format (default `codeview`). |

---

## C.5 Paths and output

| Option | Effect |
|---|---|
| `--path <dir>` | Base directory for the current command. |
| `--stdlib <dir>` | Use this directory as the standard library. |
| `--libdir <dir>` | Add a `.c3l` library search path. |
| `--lib <name>` | Add a `.c3l` library to the compilation. |
| `--sources <files>` | Add additional sources. |
| `--output-dir <dir>` | Override the general output directory. |
| `--build-dir <dir>` | Override the build output directory. |
| `--obj-out <dir>` | Override object file output. |
| `--llvm-out <dir>` | Output directory for `--emit-llvm`. |
| `--asm-out <dir>` | Output directory for `--emit-asm`. |
| `--header-output <dir>` | Generated C header output. |
| `--script-dir <dir>` | Where scripts are searched. |
| `--exec-dir <dir>` | Where `$exec` and `exec` run. |
| `--run-dir <dir>` | Working directory for `run` and `compile-run`. |
| `--template <t>` | Template for `init`: `exe`, `static-lib`, `dynamic-lib`, or a path. |

### Emitting intermediates

| Option | Effect |
|---|---|
| `--emit-llvm` | LLVM IR as a `.ll` file per module. |
| `--emit-asm` | Assembly as a `.s` file per module. |
| `--obj` / `--no-obj` | Emit object files (`compile-only` only). |
| `--keep-obj` | Do not delete object files after linking. |
| `--emit-stdlib=<yes\|no>` | Output files for the standard library. |
| `--emit-only <file>` | Output only the file matching this. |
| `--no-headers` | Do not generate C headers when building a library. |
| `--no-compress` | Output a source library as a directory, not a `.c3l`. |
| `--print-output` | Print the object files created. |
| `--print-input` | Print the input C3 files. |

---

## C.6 Target and CPU

| Option | Effect |
|---|---|
| `--target <target>` | Architecture + OS target. `--list-targets` lists them. |
| `--cpu-flags <s>` | Add or remove CPU flags, e.g. `'+avx,-sse'`. |
| `--x86cpu=<option>` | `baseline`, `ssse3`, `sse4`, `avx1`, `avx2-v1`, `avx2-v2`, `avx512`, `native`. |
| `--x86vec=<option>` | Max vector type: `none`, `mmx`, `sse`, `avx`, `avx512`, `default`. |
| `--riscv-abi=<option>` | `int-only`, `float`, `double`. |
| `--riscv-cpu=<option>` | `rvi`, `rvimac`, `rvimafc`, `rvgc`, `rvgcv`. |
| `--reloc=<option>` | `none`, `pic`, `PIC`, `pie`, `PIE`. |
| `--memory-env=<option>` | `normal`, `small`, `tiny`, `none`. |
| `--win64-simd=<option>` | Win64 SIMD ABI: `array`, `full`. |
| `--max-vector-size <n>` | Max vector bit size (default 4096). |
| `--max-stack-object-size <n>` | Max stack object in KB (default 128). |
| `--stack-probe=<none\|call\|inline>` | Stack argument probing (default `call`). |
| `--stack-probe-size <n>` | Probing threshold in bytes (default 4096). |
| `--stack-protector=<none\|basic\|strong\|all>` | Stack protection (default `basic`). |
| `--soft-float` | Output soft-float functions. |

### Windows

| Option | Effect |
|---|---|
| `--wincrt=<none\|static-debug\|static\|dynamic-debug\|dynamic>` | CRT linkage. |
| `--win-sdk <dir>` | Windows system library files for cross-compilation. |
| `--win-subsystem=<option>` | `console` (default), `windows`, `native`, `posix`, `boot`, `efi-app`, `efi-boot`, `efi-rom`, `efi-runtime`. |

The two Windows targets are `windows-x64` (MSVC ABI) and `mingw-x64`
(MinGW/GNU ABI). They are not link-compatible — see
[Ch. 21](21-c-interop.md).

---

## C.7 Linking

| Option | Effect |
|---|---|
| `-l <library>` | Link with this library. |
| `-L <dir>` | Append to the linker search paths. |
| `-z <arg>` | Pass an argument to the linker. |
| `--cc <path>` | Set the C compiler (also used as the system linker). |
| `--linker=<builtin\|cc\|custom> [<path>]` | Linker selection; default `cc`. |
| `--cflags <flags>` | Flags for the C backend's compiler. |
| `--use-stdlib=<yes\|no>` | Include the standard library (default yes). |
| `--link-libc=<yes\|no>` | Link libc and other defaults (default yes). |
| `--custom-libc=<yes\|no>` | A custom libc implementation is provided. |
| `--no-entry` | Do not generate or require a `main`. |
| `--print-linking` | Print the linker arguments. |
| `--linux-crt <dir>` | Where to find `crt1.o` and friends. |
| `--linux-crtbegin <dir>` | Where to find `crtbegin.o` and friends. |

`--print-linking` is the first thing to try when a link fails.

### Runtime hook overrides

| Option | Effect |
|---|---|
| `--panicfn <name>` | Override the panic function. |
| `--testfn <name>` | Override the test runner. |
| `--benchfn <name>` | Override the benchmark runner. |
| `--compiler-rt-module <name>` | Override the compiler runtime module (default `compiler_rt`). |

---

## C.8 Warnings and validation

| Option | Effect |
|---|---|
| `--validation=<lenient\|strict\|obnoxious>` | Code validation strictness (default `lenient`). |
| `--warn-deadcode=<yes\|no\|error>` | Dead code. |
| `--warn-recursivecontracts=<yes\|no\|error>` | Recursive contracts. |
| `--warn-methodvisibility=<yes\|no\|error>` | Methods with ignored visibility attributes. |
| `--warn-methodsnotresolved=<yes\|no\|error>` | Methods not resolved when accessed. |
| `--warn-deprecation=<yes\|no\|error>` | Deprecated code and constructs. |
| `--warn-builtin=<yes\|no\|error>` | `$$` builtins used outside the standard library. |
| `--warn-unusedparam=<yes\|no\|error>` | Unused parameters, after compile-time folding. |
| `--warn-unusedlocal=<yes\|no\|error>` | Unused locals, after compile-time folding. |

Any of these can be promoted to an error, which is what you want in CI.

---

## C.9 Testing and benchmarking

| Option | Effect |
|---|---|
| `--testing` | Generate test functions. |
| `--benchmarking` | Generate benchmark functions. |
| `--test-filter <arg>` | Run only matching tests. |
| `--test-breakpoint` | Trigger a breakpoint on failure. |
| `--test-nosort` | Do not sort the tests. |
| `--test-noleak` | Disable leak detection. |
| `--test-show-output` | Do not capture stdout. |
| `--test-nocapture` | Same as `--test-show-output`. |
| `--test-quiet` | No full names; output only on failure. |
| `--test-log-level=<verbose\|debug\|info\|warn\|error\|critical>` | Log priority during tests. |
| `--benchmark-csv-report` | Print a CSV report after benchmarks. |
| `--suppress-run` | Build but do not run. |
| `--run-once` | Delete the output file after running it. |

---

## C.10 Trust and build hooks

| Option | Effect |
|---|---|
| `--trust=<none\|include\|full>` | `none` (default): neither; `include`: `$include`; `full`: `$include`, `$exec` and `exec`. |
| `--no-deps` | Do not build `depends-on` targets first. |
| `--fetch-url <url>` | URL for fetching libraries. |
| `--decompress=<yes\|no>` | Unpack fetched libraries into directories (default yes). |

`--trust` is a real security boundary: `--trust=full` lets a dependency run
arbitrary commands during your build.

---

## C.11 Resource limits

| Option | Effect |
|---|---|
| `--threads <n>` | Compilation threads. |
| `--symtab <n>` | Preferred symbol-table size. |
| `--max-mem <n>` | Maximum memory in MB. |
| `--max-macro-iterations <n>` | Max compile-time loop iterations (default 1048575). |
| `--max-generic-instances <n>` | Max generic instances per instantiation (default 4096). |

---

## C.12 Listing options

Useful when you need the authoritative answer from *your* compiler rather than from
documentation:

| Option | Lists |
|---|---|
| `--list-attributes` | all attributes |
| `--list-builtins` | all `$$` builtins |
| `--list-keywords` | all keywords |
| `--list-operators` | all operators |
| `--list-precedence` | operator precedence order |
| `--list-type-properties` | all type properties |
| `--list-targets` | all supported architecture/OS targets |
| `--list-asm` | all assembly instructions for the current target |
| `--list-project-properties` | all `project.json` keys |
| `--list-manifest-properties` | all `manifest.json` keys |

---

## C.13 LSP and tooling

| Option | Effect |
|---|---|
| `--lsp` | Emit errors in a form suitable for an LSP. |
| `--lsp2` | Like `--lsp`, with each error's span length after its column. |
| `--ansi=<yes\|no>` | Colour output; default is to detect. |
| `--echo-prefix <arg>` | Prefix for `$echo` output (default `c3c:`). |

---

[Back to the index](README.md) · Next: [Appendix D — Operators and Precedence](appendix-d-operators.md)
