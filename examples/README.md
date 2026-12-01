# Worked Examples

Complete, annotated programs. Each one is built around a real piece of code rather
than a snippet, and each points back at the chapters that explain what it uses.

All examples target **C3 0.8.7**. Where an example derives from code written for an
earlier version, the syntax has been brought up to date and the changes are noted —
see [Appendix E](../appendix-e-migration.md).

| # | Example | Demonstrates |
|---|---|---|
| 1 | [Hello, World](01-hello-world.md) | modules, `import`, `io::printn`, `main` |
| 2 | [Values and Types](02-values-and-types.md) | integer and float types, literals, format specifiers |
| 3 | [Modules](03-modules.md) | several modules in one file, visibility, paths |
| 4 | [Error Handling](04-errors.md) | `excuse`, `int?`, `!`, `!!`, `??`, `if (catch)`, `switch` on faults |
| 5 | [A Swap Macro](05-swap-macro.md) | `#` expression parameters, `var`, macro contracts |
| 6 | [A Hand-Written Iterator](06-iterator.md) | structs, methods, and then the same thing via operator overloads |
| 7 | [Allocators and `@pool`](07-allocators.md) | `mem` vs `tmem`, the escaping-pointer bug, `defer` |
| 8 | [Finding Leaks](08-tracking-allocator.md) | `TrackingAllocator`, `mem::@scoped`, `$if $feat(...)` |
| 9 | [Word Frequency Counter](09-word-count.md) | a complete multi-file program: file I/O, `HashMap`, sorting, a compile-time table |
| 10 | [A Math Library](10-math-library.md) | library structure, `typedef`, operator overloading, and a precedence trap |
| 11 | [Type-Safe HTML Generation](11-html-components.md) | variadic constructors, tree rendering, temp-allocator discipline |

## Reading order

If you are working through the manual, examples 1–6 pair with chapters 4–11, and
7–11 with chapters 12–22.

If you are here to see whether C3 suits you, read
[9](09-word-count.md) first — it is a real program, about 150 lines, and it exercises
most of what makes C3 different from C.

## Building them

Each example notes how to build it. The single-file ones run directly:

```sh
c3c compile-run hello.c3
```

The multi-file ones use a project:

```sh
c3c init wordcount
# put the sources in src/
c3c run -- input.txt
```

Build at `-O0` or `-O1` while you are experimenting, so bounds checks, null checks
and contracts are live. See [Ch. 2](../02-getting-started.md).

## A note on provenance

Examples 4–11 are derived from working code written by the author of this manual,
which is why they look like real code rather than tutorial code: they have error
handling in awkward places, a few rough edges, and at least one design decision
worth arguing with. Where that is the case the text says so instead of smoothing it
over — example 10's `@operator(^)` is the clearest instance.

---

[Back to the index](../README.md)
