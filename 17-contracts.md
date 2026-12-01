# 17. Contracts

A contract is a machine-checked statement about what a function requires and
guarantees, written in its doc comment. One declaration serves three purposes:

1. **Runtime checking** in safe builds, with a message naming the violated clause.
2. **Compile-time checking** where the condition can be folded — which turns a
   macro's confusing internal errors into your own clear message.
3. **Documentation**, extracted by `c3c docgen`.

This is the feature that replaces `assert` plus a comment nobody verifies.

## 17.1 Shape

Contracts live inside a `<* ... *>` doc comment, immediately before the declaration:

```c3
<*
 Look up a user by index.

 @param [&in] users : "the user table"
 @param index : "position in the table"
 @require index < users.len : "index out of range"
 @ensure return.id != 0
 @return "the user at that position"
*>
fn User lookup(User[] users, usz index)
{
    return users[index];
}
```

Free text comes first and becomes the description. Directives follow, one per line.

> **Remember**: only `<* ... *>` is a doc comment. `/** ... */` is an ordinary block
> comment and its contents are ignored entirely — no contracts, no `docgen`. See
> [Ch. 4](04-lexical-structure.md).

## 17.2 The directives

| Directive | Meaning |
|---|---|
| `@param name : "description"` | describe a parameter |
| `@param [modifier] name : "..."` | describe it and declare how it is used |
| `@require cond : "message"` | precondition |
| `@ensure cond : "message"` | postcondition |
| `@return "description"` | describe the return value |
| `@return? FAULT, FAULT` | the faults this function may return |
| `@pure` | this function has no side effects |
| `@deprecated "message"` | warn on use |

> **Changed in 0.8**: the `:` before a description is now **mandatory**. Pre-0.8
> contracts written `@param x "description"` no longer parse.

Descriptions may be delimited with `"..."` or with backticks, which is useful when
the text itself contains quotes:

```c3
@require $defined(#a = #b) : `The values must be mutually assignable`
```

## 17.3 `@require` — preconditions

```c3
<*
 @require b != 0 : "cannot divide by zero"
*>
fn int divide(int a, int b) => a / b;
```

In a safe build, calling `divide(1, 0)` panics with "cannot divide by zero" and the
*caller's* source location — which is the useful one, since the bug is at the call
site.

Several conditions, each its own clause:

```c3
<*
 @require size > 0 : "size must be positive"
 @require size <= MAX_SIZE : "size exceeds maximum"
 @require mem::is_valid_alignment(alignment) : "alignment must be a power of 2"
*>
fn void* allocate(sz size, sz alignment) { ... }
```

The message is optional, though it is nearly always worth writing:

```c3
@require index < len
```

### Naming the parameter a clause is about

A bracketed parameter name before the condition associates the clause with that
parameter, which improves the diagnostic and the generated documentation:

```c3
<*
 @require [reserve] reserve >= 0 : "Reserve may not be negative"
 @require [alignment] !alignment || mem::is_valid_alignment(alignment) : "Alignment must be a valid power of 2"
 @require [size] size > 0 : "The size must be 1 or more"
*>
fn void*? acquire(sz size, AllocInitType init_type, sz alignment = 0);
```

This is the standard library's style throughout, and it is worth adopting — it tells
the reader which argument to look at.

### Compile-time `@require`

When the condition is compile-time evaluable, the check happens at compile time.
Combined with `$defined`, this is how you give macros good error messages:

```c3
<*
 Swap two variables.

 @require $defined(#a = #b, #b = #a) : `The values must be mutually assignable`
*>
macro void @swap(#a, #b) { ... }
```

Without the contract, `@swap(compute(), x)` fails somewhere inside the expansion
with a message about assignment to an rvalue. With it, the error is "The values must
be mutually assignable", pointing at your call.

```c3
<*
 @require $defined((Key){}.hash()) : `No .hash function found on the key`
*>
module std::collections::map <Key, Value>;
```

Note that a contract can be attached to a **module**, where it validates the generic
parameters at instantiation. `HashMap{MyType, int}` where `MyType` has no `hash()`
method produces that message rather than an error inside the hash map's internals.

This is the single best argument for writing contracts: they are how generic and
macro code in C3 stays debuggable for its callers.

## 17.4 `@ensure` — postconditions

```c3
<*
 @ensure return >= 0 : "length is never negative"
*>
fn int length(String s) => (int)s.len;
```

`return` names the return value inside an `@ensure`.

```c3
<*
 @param [&out] result : "receives the parsed value"
 @ensure *result >= 0
*>
fn void? parse_positive(String s, int* result) { ... }
```

> **Fixed in 0.8.7**: `@ensure` previously checked a returned *variable* after the
> function's `defer`s had run, rather than the value actually returned. If a `defer`
> mutated the variable, the contract checked the wrong thing. It now checks the
> returned value. This is worth knowing if you have `@ensure` on a function whose
> `defer`s touch the result — and the general advice remains not to mutate a return
> value in a `defer`.

## 17.5 Parameter modifiers

The bracketed modifier on `@param` declares how a parameter is used, and the
compiler **enforces** it:

| Modifier | Meaning |
|---|---|
| `[in]` | read only |
| `[out]` | written only; previous contents are not read |
| `[inout]` | read and written |
| `[init]` | the callee initialises it |
| `[drop]` | the callee consumes/frees the referent |
| `[own]` | ownership transfers to the callee |

Prefix any of them with `&` to mean "through the pointer" rather than the pointer
value itself — `[&in]`, `[&out]`, `[&inout]`, and so on. That is the form you
usually want for a pointer or slice parameter.

```c3
<*
 @param [&in] src : "read from, not modified"
 @param [&out] dst : "written to; prior contents ignored"
 @param [&inout] stats : "read and updated"
*>
fn void transform(char[] src, char[] dst, Stats* stats) { ... }
```

Writing through an `[&in]` parameter is a compile error. So is reading an `[&out]`
one. 0.8.7 extended the detection to several indirect routes that previously slipped
through:

- writing via a `foreach (&p : s)` loop variable over an `[in]` slice, or reading
  via one over an `[out]` slice;
- assigning through a dereferenced `[in]` pointer-to-array, like `(*s)[0] = 1`;
- `foreach (&v : *p)` on an `[out]` pointer no longer falsely reports `p` as read.

`[drop]` documents and checks the free-the-argument case:

```c3
<*
 @param [&drop] ptr : "The pointer to release"
 @param aligned : "Whether the pointer was acquired with an alignment requirement"
*>
fn void release(void* ptr, bool aligned);
```

This is as close as C3 gets to expressing ownership in a signature. It is not a
borrow checker — it will not stop you using `ptr` after the call — but it does
document the transfer in a form `docgen` surfaces and the compiler partially checks.

## 17.6 `@return` and `@return?`

```c3
<*
 Read a whole file.

 @param path : "the file to read"
 @return "the file contents; the caller must free them"
 @return? io::FILE_NOT_FOUND, io::NO_PERMISSION
*>
fn char[]? load(Allocator allocator, String path) { ... }
```

`@return` describes the value; `@return?` lists the faults. The fault list is
documentation rather than an enforced contract — a function may return a fault it
did not list — but it tells callers which faults are worth switching on, and it is
how the standard library documents its error cases:

```c3
<*
 @return? mem::INVALID_ALLOC_SIZE, mem::OUT_OF_MEMORY
*>
fn void*? acquire(sz size, AllocInitType init_type, sz alignment = 0);
```

`@return` is also the right place to state the ownership convention for a returned
pointer, since the language has no way to express it.

## 17.7 `@pure`

```c3
<*
 @pure
*>
fn int square(int x) => x * x;
```

Declares that the function has no observable side effects, which lets the optimiser
eliminate and reorder calls more aggressively. Lying about it is undefined
behaviour.

## 17.8 Contracts on things other than functions

### Types

```c3
<*
 A fixed-capacity ring buffer.

 @require SIZE > 0 : "capacity must be positive"
*>
struct RingBuffer { ... }
```

### Modules — validating generic parameters

```c3
<*
 @require $defined((Key){}.hash()) : `No .hash function found on the key`
*>
module std::collections::map <Key, Value>;
```

### Members, enum values and faults

Doc comments (and therefore descriptions) attach to individual members:

```c3
constset CompileFlags
{
    <* Enable POSIX Extended Regular Expression syntax. *>
    EXTENDED = 1 << 0,

    <* Perform case-insensitive matching. *>
    IGNORE_CASE = 1 << 1,
}
```

```c3
struct AesKey
{
    <* Size of key in bits *>
    sz key_size;
}
```

## 17.9 When are contracts checked?

Contracts follow the same switch as bounds checking and `assert`:

| Build | Contracts |
|---|---|
| `-O0`, `-O1` | checked at runtime |
| `-O2` and above | compiled out |
| `--safe=yes` | checked, whatever the `-O` level |
| `--safe=no` | not checked |

Compile-time-evaluable contracts — the `$defined` ones in macros and generic
modules — are checked **always**, regardless of build mode, because they are part of
type checking rather than runtime behaviour.

This is why the advice in [Ch. 2](02-getting-started.md) is to develop and test at
`-O1`: you get optimised code with the contracts live. Moving to `-O2` for speed
discards exactly the checks that make the tests meaningful.

### Recursive contracts

A contract that calls a function which has its own contracts can recurse. The
compiler detects this and `--warn-recursivecontracts` controls the warning
(recursive inclusion of contracts was previously undetected and fixed in 0.8). Keep
contract conditions simple and side-effect-free; they are predicates, not logic.

## 17.10 `docgen`

```sh
c3c docgen
c3c docgen src/mylib.c3
```

Generates documentation from doc comments and contracts. In 0.8.7 it also shows
attributes as written — including `@if` conditions and `attrmacro`s — on
declarations, members, enum values, interface methods and parameters, and links each
`attrmacro` to its definition.

The practical consequence is that a well-contracted codebase gets usable reference
documentation for free, and the documentation cannot drift out of step with the
preconditions, because they are the same text.

## 17.11 Guidance

**Worth contracting:**

- Any public function with a precondition that is not obvious from the types —
  ranges, non-empty, power-of-two, "must be initialised first".
- Every macro and generic module, with `@require $defined(...)`. This is the
  highest-value use by a wide margin, because it is the only way your callers get a
  comprehensible error.
- Pointer and slice parameters, with `[&in]`/`[&out]`/`[&inout]` — these are checked
  and they document intent that the type cannot carry.
- Returned allocations, with `@return` stating who frees.
- Fallible functions, with `@return?` listing the faults.

**Not worth contracting:**

- Conditions the type system already enforces. `@require s.len >= 0` on a `usz` is
  noise.
- Private helpers whose only caller is three lines away.
- Anything expensive. A contract runs on every call in a safe build; an O(n) check
  on an O(1) function changes the complexity of your program in development.
- Restating the parameter name. `@param path : "the path"` adds nothing; either say
  something useful about it or leave it out.

**Style**, following the standard library:

```c3
<*
 One-line summary of what the function does.

 Longer explanation if the summary is not enough, including anything
 the caller needs to know about lifetimes or ownership.

 @param [&inout] allocator : "The allocator to use"
 @param size : "The number of bytes to allocate"
 @return "A pointer to the allocated memory"
 @return? mem::OUT_OF_MEMORY
 @require [size] size > 0 : "The size must be 1 or more"
*>
```

Summary first, then detail, then `@param`, `@return`, `@return?`, then `@require`
and `@ensure`.

---

Next: [Operator Overloading](18-operator-overloading.md)
