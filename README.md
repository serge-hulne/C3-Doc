# The C3 Programming Language — A Manual for C Programmers

**Target language version: C3 0.8.7**

This manual documents C3 as implemented by the `c3c` compiler at version **0.8.7**.
Every syntactic form, attribute, builtin and standard-library signature in it was
checked against the compiler and standard-library sources in that release rather
than reproduced from memory.

C3 moves fast and has had source-breaking changes between minor versions. If you are
reading code written for 0.6 or 0.7, see
[Appendix E — Migrating from 0.7 to 0.8](appendix-e-migration.md) before you trust it.

---

## Who this is for

You know C. You can read a struct declaration, you know what a pointer is, and you
have written `malloc`/`free` pairs and `goto cleanup` labels. This manual spends its
time on what C3 does *differently*, and does not re-teach you C.

If you know Go, Zig or Rust instead, the orientation chapter still works — it just
spends more words than you need on pointers and less than you want on ownership.

## How to read it

Three entry points, depending on what you want:

| You want | Start at |
|---|---|
| The 20-minute "what's different from C" tour | [Ch. 3 — From C to C3](03-c-to-c3-orientation.md) |
| To get something compiling right now | [Ch. 2 — Getting Started](02-getting-started.md) |
| To learn from complete, working programs | [Worked Examples](examples/README.md) |

Chapters 4–11 are the core language and are meant to be read in order on a first
pass. Chapters 12–20 cover the parts of C3 that have no C equivalent — optionals,
macros, compile-time execution, contracts, generics, interfaces — and are each
self-contained. Chapters 21–24 are about living with the toolchain.

The appendices are lookup tables, not prose.

---

## Table of contents

### Orientation

1. [Introduction](01-introduction.md) — what C3 is, what it is not, where it fits
2. [Getting Started](02-getting-started.md) — installing, `c3c`, first program, project layout
3. [From C to C3](03-c-to-c3-orientation.md) — the condensed list of differences

### The core language

4. [Lexical Structure](04-lexical-structure.md) — comments, identifier classes, literals, keywords
5. [Types](05-types.md) — integers, floats, pointers, `void`, conversions
6. [Arrays, Slices and Vectors](06-arrays-slices-vectors.md)
7. [Strings](07-strings.md) — `String`, `ZString`, `DString`
8. [Structs, Unions, Enums and Bitstructs](08-aggregate-types.md)
9. [`typedef` and `alias`](09-typedef-and-alias.md)
10. [Functions and Methods](10-functions.md)
11. [Statements and Control Flow](11-statements.md)

### Beyond C

12. [Optionals and Faults](12-optionals-and-faults.md) — C3's error handling
13. [Modules](13-modules.md) — namespacing, visibility, conditional compilation
14. [Memory and Allocators](14-memory-and-allocators.md) — the heap, the temp allocator, `@pool`
15. [Macros](15-macros.md) — the semantic macro system
16. [Compile-Time Execution and Reflection](16-compile-time.md)
17. [Contracts](17-contracts.md) — `@require`, `@ensure`, and doc comments
18. [Operator Overloading](18-operator-overloading.md)
19. [Generics](19-generics.md)
20. [Interfaces and `any`](20-interfaces-and-any.md)

### Toolchain and practice

21. [C Interoperability](21-c-interop.md)
22. [Standard Library Tour](22-standard-library-tour.md)
23. [Testing and Benchmarking](23-testing.md)
24. [The Build System](24-build-system.md) — `project.json`, targets, libraries

### Appendices

- [A — Attribute Reference](appendix-a-attributes.md)
- [B — Builtins and Type Properties](appendix-b-builtins.md)
- [C — Compiler Command-Line Reference](appendix-c-cli.md)
- [D — Operators and Precedence](appendix-d-operators.md)
- [E — Migrating from 0.7 to 0.8](appendix-e-migration.md)

### [Worked Examples](examples/README.md)

Complete programs, each one annotated line by line.

---

## A note on accuracy

Where this manual states a rule, that rule was read out of the compiler sources.
Where it offers a judgement ("prefer this", "this is usually clearer"), the
judgement is marked as such.

Beyond that, the claims most likely to be wrong are checked by compiling and running
them. [`VERIFICATION.md`](VERIFICATION.md) explains the suite, records what it found
(it corrected fifteen errors in the first draft), and lists what to re-check on a
different platform or a newer compiler.

```sh
./verify/run.sh
```

At the time of writing: 22 cases, all passing, against **c3c 0.8.4** on
Windows/MSYS2. Note the gap — the manual is written against the 0.8.7 *sources*, so
the handful of 0.8.5–0.8.7 features it describes are read rather than executed.
They are listed in `VERIFICATION.md`.

Two conventions are used throughout:

> **Different from C** — a place where C3 syntax looks like C but means something
> else. These are the ones that will bite you.

> **Changed in 0.8** — a place where C3 itself changed recently, so older code and
> older tutorials disagree with this manual.

## Sources

- The `c3c` compiler and standard library at 0.8.7 (primary source for everything here)
- [c3-lang.org](https://c3-lang.org/) — the official documentation
- [github.com/c3lang/c3c](https://github.com/c3lang/c3c) — the compiler repository
