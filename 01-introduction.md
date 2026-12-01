# 1. Introduction

## 1.1 What C3 is

C3 is a systems programming language that treats C as a starting point to be
improved rather than a mistake to be corrected. The syntax is recognisably C's.
The memory model is C's: manual, no garbage collector, no borrow checker. The ABI
is C's, exactly — a C3 struct passed to a C function is passed the way the C
compiler would pass it, with no marshalling layer and no `extern "C"` ceremony.

What C3 adds is a set of tools that C programmers have been building by hand for
fifty years, made part of the language:

| C3 feature | What it replaces in C |
|---|---|
| Modules | Header files, include guards, `static`, name prefixes |
| Slices (`int[]`) | The `(pointer, length)` parameter pair |
| Optionals (`int?`) | `errno`, sentinel returns, out-parameters for errors |
| `defer` | `goto cleanup` |
| Semantic macros | The preprocessor |
| Contracts | `assert` plus comments nobody checks |
| Compile-time execution | Code generators and build-step scripts |
| Generic modules | `void*` plus casts, or macro-expanded type templates |
| The temp allocator | Hand-rolled arena allocators |
| Zero-initialised locals | Discipline |

Nothing on that right-hand column is new. Every C codebase of any size has
reinvented most of it. C3's claim is that these are language-level concerns.

## 1.2 What C3 is not

It is worth being blunt about this, because the feature list above can read like a
safety pitch, and C3 is not a memory-safe language.

- **There is no borrow checker.** You can return a slice into a stack frame that is
  about to disappear, and the compiler will let you. Lifetimes are your problem.
- **There is no garbage collector.** Every heap allocation needs a matching free, or
  needs to belong to an arena that gets reset.
- **There is no ownership tracking.** `int[]` tells you a pointer and a length. It
  does not tell you who frees it. The convention has to live in your head, your
  function names and your documentation.
- **It is not source-stable yet.** 0.7 → 0.8 renamed keywords. Code from a year-old
  blog post may not compile.

C3 does turn on bounds checking, null checks and contract checks by default in
safe builds (`-O0`, `-O1`), which catches a large class of bug at runtime. That is
materially better than C. It is not the same as Rust's guarantees, and the
distinction matters when you are choosing a language for a project.

## 1.3 Where C3 sits

Roughly:

- **Versus C** — strictly more convenient at the same level of control. The costs
  are a less mature ecosystem, a much smaller pool of people who know the language,
  and a compiler still making breaking changes.
- **Versus C++** — far simpler. No templates, no classes, no inheritance, no
  exceptions, no RAII, no overload resolution to reason about. If your C++ is
  really "C with namespaces and `std::vector`", C3 covers that ground at a fraction
  of the conceptual cost. If you depend on RAII or heavy template metaprogramming,
  you will miss them.
- **Versus Zig** — closest neighbour. Both are C-replacement languages with
  compile-time execution and explicit allocators. Zig is stricter: allocators are
  passed explicitly almost everywhere, and there is no preprocessor-like macro
  facility. C3 keeps C's syntax more faithfully, has a thread-local default
  allocator so simple code does not have to thread an allocator parameter through,
  and has a real macro system.
- **Versus Rust** — a different proposition entirely. Rust trades a demanding
  compile-time discipline for memory-safety guarantees. C3 makes no such trade. If
  you want the guarantees, C3 is the wrong tool; if the discipline is the thing
  stopping you, C3 is a reasonable middle.
- **Versus Go** — Go is higher level, has a runtime and a GC, and is aimed at
  servers. C3 is for the layer underneath: native libraries, bindings, tools,
  engines, embedded work.

## 1.4 The features in one page

Everything below is covered properly later; this is the index.

**Modules instead of headers.** `module my::thing;` declares a namespace;
`import my::thing;` makes it available. Declaration order does not matter, within
a module or between them. There is no separate interface file to keep in sync.
→ [Ch. 13](13-modules.md)

**Slices.** `int[]` is a fat pointer: data plus length. It is the normal way to pass
an array, and `.len` is always available. → [Ch. 6](06-arrays-slices-vectors.md)

**Arrays are values.** `int[4]` is a value type that copies on assignment and does
not decay to a pointer. The size is part of the type.
→ [Ch. 6](06-arrays-slices-vectors.md)

**Optionals and faults.** `int?` is "an `int`, or a fault". `!` propagates a fault to
the caller, `??` substitutes a default, `!!` panics, `if (catch e = x)` handles it
locally. The return type tells you a function can fail.
→ [Ch. 12](12-optionals-and-faults.md)

**`defer`.** Schedules a statement to run on scope exit, in reverse order.
→ [Ch. 11](11-statements.md)

**Semantic macros.** `macro` bodies are parsed and type-checked C3, not token
substitution. They can take expressions by reference (`#x`), take a trailing block
(`@body`), and declare compile-time-only parameters (`$Type`).
→ [Ch. 15](15-macros.md)

**Compile-time execution.** `$if`, `$for`, `$foreach`, `$switch` run at compile time
and emit code. `$Type::members`, `$reflect(...)` and friends let you walk types.
`$embed` inlines a file's bytes. → [Ch. 16](16-compile-time.md)

**Contracts.** `@require` and `@ensure` in a declaration's doc comment are checked
at runtime in safe builds, and are also used by the compiler for diagnostics and by
`docgen` for documentation. → [Ch. 17](17-contracts.md)

**Generic modules.** `module list <Type>;` is instantiated as `List{int}`. Monomorphic,
no runtime dispatch. → [Ch. 19](19-generics.md)

**Interfaces and `any`.** `any` is a pointer plus a `typeid`. An `interface` is a set
of method signatures a type can satisfy, giving dynamic dispatch where you want it.
→ [Ch. 20](20-interfaces-and-any.md)

**Operator overloading.** `@operator(+)`, `@operator([])`, `@operator(len)` and
others, on methods. Deliberately limited. → [Ch. 18](18-operator-overloading.md)

**Allocators as values.** `Allocator` is an interface. `mem` is the thread's heap
allocator, `tmem` is the thread's current temp allocator, and `@pool() { ... };`
scopes a batch of temporary allocations that are all released at once.
→ [Ch. 14](14-memory-and-allocators.md)

**Modern literals.** `0b1010`, `0o777`, `0xFF`, `1_000_000`, `x"DEADBEEF"`,
`b64"QzM="`, and multi-character literals like `'TEST'`.
→ [Ch. 4](04-lexical-structure.md)

**Identifier case is syntax.** `foo` is a value, `Foo` is a type, `FOO` is a
constant — and the lexer classifies them that way, so the parser never has to guess.
This is why C3 needs no `typedef` disambiguation hacks.
→ [Ch. 4](04-lexical-structure.md)

---

Next: [Getting Started](02-getting-started.md)
