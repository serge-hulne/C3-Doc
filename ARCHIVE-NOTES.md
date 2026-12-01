# Notes on the superseded drafts

Two earlier documents exist in this project. This file records what happened to
them, so the history is not mysterious later.

## `C3_Documentation.md` — retired, do not use

The original skeleton. **Its code examples do not describe C3.** They appear to have
been generated without reference to the language, and use constructs from other
languages:

```c3
// From C3_Documentation.md — NONE of this is C3
print("Hello, C3 World!");           // no top-level statements; it is io::printn
let arr = [1, 2, 3, 4, 5];           // no `let`; arrays are int[5] a = { ... }
let slice = arr[1..3];               // `let` again
match user { case "admin": ... }     // no `match`; C3 uses switch
template T { fn copy(a: T) -> T }    // no `template`, no `-> ` return syntax
fn int add(a, b) { }                 // parameters need types
```

It also stated that C3 offers "memory safety" and "type inference" as headline
features. C3 has neither in the sense implied: there is no garbage collector, no
borrow checker and no ownership tracking (safe builds do add bounds, null and
contract checking at runtime, which is a different and more modest claim), and type
inference is limited to `var` in macros, `[*]` array sizing and compound-literal
targets.

The prose sections — the feature list and the links — were accurate and have been
carried into [Ch. 1](01-introduction.md) and the index.

**It is kept only as a record.** Nothing in it should be copied.

## `C3-by-example/README.md` — accurate but out of date

A genuine 22-section manual, clearly written by someone who had used the language.
Its structure and much of its content informed the chapters here, particularly
[Ch. 6](06-arrays-slices-vectors.md), [Ch. 12](12-optionals-and-faults.md) and
[Ch. 14](14-memory-and-allocators.md).

It describes **C3 0.7.x**, so it needs the following corrections to be used against
0.8.7:

| In that document | In 0.8.7 |
|---|---|
| `List {int}` declaration/instantiation discussion | braces are for instantiation; `<Type>` declares |
| `faultdef` | `excuse` is the current spelling (both work) |
| `mem::free(values)` | `free(values)` is the builtin; `mem::free` does not exist |
| Slice-to-fixed-array cast advice | still correct, still inadvisable |
| "`void?` should not be used as a variable type" | correct |

It is otherwise sound, and its two per-topic files are not:

- `1-hello-world.md` — correct.
- `2-Values.md` — **does not compile**. It uses `%ld`, `%lf` and `%u` format
  specifiers, which do not exist in C3 and are rejected at compile time, and the
  literal suffixes `0xff_u32` and `9999i64`, which were removed in 0.8. Its stated
  expected output is also wrong for the multi-character literals. The corrected,
  compile-verified version is
  [example 2](examples/02-values-and-types.md).

## What replaced them

`docs/` — this manual. It targets 0.8.7, and every syntactic form, attribute,
builtin and standard-library signature in it was checked against the `c3c` sources
in `../c3c` rather than reproduced from memory. Where a claim is a judgement rather
than a fact, it is marked as one.

The one thing it has **not** had is a compile check: no `c3c` binary was available
in the environment where it was written. See `../TODO.md`.
