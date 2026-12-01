# 11. Statements and Control Flow

Most of this chapter is C's, so it concentrates on the four places C3 differs:
`switch` fallthrough, `foreach`, `defer`, and labelled loops.

## 11.1 `if`

```c3
if (x > 0)
{
    io::printn("positive");
}
else if (x < 0)
{
    io::printn("negative");
}
else
{
    io::printn("zero");
}
```

Braces may be omitted for a single statement, as in C:

```c3
if (x > 0) io::printn("positive");
```

### Declarations in the condition

```c3
if (int n = compute(); n > 10)
{
    io::printfn("%d is big", n);
}
```

```c3
while (bool more = next_chunk())
{
    // more is in scope and re-evaluated each iteration
}
```

> **Fixed in 0.8.7**: `while (bool b = true)` and the equivalent in a `for`
> condition previously dropped the declaration, crashing the compiler or generating
> wrong code. It works correctly now, but if you are on an earlier 0.8.x, avoid it.

### `if (catch ...)` and `if (try ...)`

These are optional-handling forms with no C equivalent. They are covered in
[Ch. 12](12-optionals-and-faults.md), but in brief:

```c3
if (catch err = may_fail())      // runs if it FAILED; err is the fault
{
    return;
}

if (try value = may_fail())      // runs if it SUCCEEDED; value is unwrapped
{
    io::printfn("%d", value);
}
```

### Ternary and its short forms

```c3
int max = a > b ? a : b;
```

C3 adds an "elvis" form that reuses the condition as the value:

```c3
String name = user_name ?: "anonymous";       // if user_name is truthy, use it
```

`?:` is equivalent to `cond ? cond : alternative` but evaluates `cond` once. Note
that this is distinct from `??`, which operates on *optionals*:

```c3
int a = maybe_zero ?: 10;         // 10 if maybe_zero is 0/false/null
int b = may_fail() ?? 10;         // 10 if may_fail() returned a fault
```

> **Changed in 0.8**: `??` and `?:` bind tighter than `+` and `-` now. `a ?? b + c`
> parses as `(a ?? b) + c`, which is probably what you meant but is not what older
> C3 did. Parenthesise if you care.

## 11.2 Loops

### `while` and `do`

```c3
while (condition)
{
    // ...
}

do
{
    // ...
} while (condition);
```

Both as in C.

### `for`

```c3
for (int i = 0; i < 10; i++)
{
    // ...
}

for (int i = 0, j = 10; i < j; i++, j--) { }

for (;;) { }              // infinite
```

As in C, including the comma operator in the init and increment clauses.

> `--infinite-loop-detect=yes` makes an *empty* infinite loop (`for (;;) {}`) panic
> in safe mode rather than hang. It is off by default.

### `foreach`

The form you should reach for by default:

```c3
foreach (value : collection) { }           // by value
foreach (&value : collection) { }          // by reference (value is a pointer)
foreach (index, value : collection) { }    // with index
foreach (index, &value : collection) { }   // both
foreach_r (value : collection) { }         // reversed
```

```c3
int[5] numbers = { 1, 2, 3, 4, 5 };

foreach (n : numbers)
{
    io::printfn("%d", n);
}

foreach (i, n : numbers)
{
    io::printfn("[%d] = %d", i, n);
}

foreach (&n : numbers)
{
    *n *= 2;                 // mutates the array
}
```

For structs, by-reference iteration avoids the copy and `.` works through the
pointer:

```c3
foreach (&p : people)
{
    p.age++;
}
```

Over a map, the two-variable form yields key and value:

```c3
foreach (key, value : my_map)
{
    io::printfn("%s = %d", key, value);
}
```

`foreach` works on arrays, slices, vectors, and any type that supplies the needed
operator overloads (`len` plus `[]`, or `&[]` for by-reference). See
[Ch. 18](18-operator-overloading.md).

Two 0.8.7 behaviour notes repeated from [Ch. 6](06-arrays-slices-vectors.md), because
they matter:

- A slice variable is evaluated **once**, before the loop. Reassigning it in the
  body no longer changes what is visited.
- A type declaring *some* of the subscript overloads no longer falls back to its
  underlying type for the rest; the error message names the missing one.
- A bare `defer` is not a valid loop body — `foreach (x : y) defer f();` is rejected,
  consistent with `while` and `for`.

### Labelled `break` and `continue`

A loop can be named, and `break`/`continue` can target it. This replaces the `goto`
you would write in C to escape nested loops:

```c3
fn bool find(int[][] grid, int target)
{
    foreach OUTER: (row : grid)
    {
        foreach (cell : row)
        {
            if (cell == target) break OUTER;
            if (cell < 0) continue OUTER;
        }
    }
    return false;
}
```

The label goes after the keyword and before the parentheses. The same works on
`while`, `for` and `switch`:

```c3
while OUTER: (condition)
{
    switch (x)
    {
        case 1:
            if (done) break OUTER;      // breaks the while, not the switch
    }
}
```

That last example is the real motivation: in C, `break` inside a `switch` inside a
loop breaks the `switch`, and there is no way to break the loop without a flag or a
`goto`. C3 lets you say which.

Labels work on plain blocks too, which gives you a structured forward `goto`:

```c3
REUSE:
{
    if (!can_reuse) break REUSE;
    // ...
}
// execution continues here
```

The standard library's arena allocator uses exactly this pattern.

## 11.3 `switch`

```c3
switch (value)
{
    case 1:
        io::printn("one");
    case 2:
        io::printn("two");
    default:
        io::printn("other");
}
```

> **Different from C — and this is the important one**: there is **no implicit
> fallthrough**, and therefore no `break` at the end of every case. Each `case` body
> ends when the next `case` begins.

This inverts C's default. C's accidental fallthrough — the `-Wimplicit-fallthrough`
bug class — simply cannot happen.

### `nextcase` — explicit fallthrough

When you *do* want fallthrough, say so:

```c3
switch (c)
{
    case ' ':
    case '\t':
        // sharing a body needs nothing special — stacked cases work as in C
        handle_whitespace();
    case 'a':
        prepare();
        nextcase;              // fall through to the NEXT case
    case 'b':
        finish();
}
```

`nextcase` can also jump to a *specific* case, which is where it becomes more than
C's fallthrough:

```c3
switch (n)
{
    case 8:
        dst[4] = ...;
        nextcase 7;            // jump to case 7
    case 7:
        dst[3] = ...;
        nextcase 5;            // jump to case 5, skipping 6
    case 5:
        dst[2] = ...;
}
```

This is from the standard library's base32 decoder, and it is a genuinely good use:
a descending chain of partial work where each entry point does strictly less. In C
this requires either duplicated code or a `goto` per label.

`nextcase default;` jumps to the default case.

> **Fixed in 0.8.7**: `nextcase x` in an `@jump` switch previously read `x` *after*
> the case's defers had run. Also, a `nextcase` with an inner `defer` inside a
> `defer` crashed the compiler.

### Ranges and multiple values

```c3
switch (c)
{
    case 0x00..0x7F:
        // ASCII — ranges are inclusive, like slicing
        handle_ascii();
    case 0xC2..0xDF:
        handle_two_byte();
    default:
        handle_error();
}
```

### Switching on types other than integers

C3 allows `switch` on strings, floats, pointers, enums, faults and `typeid`:

```c3
switch (command)
{
    case "add":    do_add();
    case "remove": do_remove();
    default:       usage();
}
```

```c3
switch (err)
{
    case FILE_NOT_FOUND: io::printn("missing");
    case PERMISSION:     io::printn("denied");
    default:             io::printn("unknown");
}
```

A string switch compiles to a comparison chain rather than a jump table, so it is
convenient rather than fast. For a hot path with many cases, hash first.

> **0.8.7 tightenings**: duplicate `case` values are now detected for `bool`,
> strings, floats, faults and pointers (previously only integers); a constant `NaN`
> case, which can never match, is an error; a `case` after `default` in an
> if-chain-evaluated switch is an error, since it is unreachable; and a range `case`
> in a `typeid` switch is an error.

### Conditionless switch

With no subject expression, `switch` is an if-chain where each case is a condition.
This often reads better than `else if` ladders:

```c3
switch
{
    case x < 0:    io::printn("negative");
    case x == 0:   io::printn("zero");
    case x < 10:   io::printn("small");
    default:       io::printn("large");
}
```

### `@jump`

`@jump` forces a jump-table implementation rather than an if-chain:

```c3
switch (opcode) @jump
{
    case OP_ADD: ...
    case OP_SUB: ...
    // ...
}
```

Useful in interpreter dispatch loops, where it also enables threaded dispatch via
`nextcase`. It requires a dense integer case set.

### Exhaustiveness

An enum `switch` covering every value needs no `default`, and adding a value breaks
the build — see [Ch. 8](08-aggregate-types.md).

## 11.4 `defer`

```c3
fn void process()
{
    char[] buf = mem::new_array(char, 1024);
    defer free(buf);

    // use buf
}
```

`defer` schedules a statement to execute on scope exit. The rules:

1. **Reverse order.** Last registered, first run.
2. **Every exit path.** Fall-through, `return`, `break`, `continue`, and fault
   propagation via `!` all trigger the pending defers.
3. **Scope, not function.** A `defer` inside a block runs at the end of that block.

```c3
fn void demo()
{
    defer io::printn("third");
    defer io::printn("second");
    {
        defer io::printn("first");
    }   // "first" prints here
    io::printn("body");
}
// prints: first, body, second, third
```

### The idiomatic acquire/release pair

Put the `defer` immediately after the acquisition, always:

```c3
File f = file::open("data.txt", "r")!;
defer (void)f.close();

HashMap{String, int} counts;
counts.init(mem);
defer counts.free();

TrackingAllocator tracker;
tracker.init(mem);
defer tracker.free();
```

Adjacency is the whole discipline. If the `defer` is on the next line, you can see
at a glance that the resource is handled; if it is thirty lines later or in another
branch, you cannot.

The `(void)` cast on `f.close()` discards an optional return value that you have
decided not to handle — `defer` cannot propagate a fault, so you must say
explicitly that you are ignoring it.

### `defer` with a block

```c3
defer
{
    tracker.print_report();
    tracker.free();
}
```

### `defer try` and `defer catch`

Two conditional forms, which run only on one kind of exit:

```c3
fn void? transaction()
{
    begin();
    defer catch rollback();      // only if we leave via a fault
    defer try commit();          // only on success

    do_work()!;
}
```

This is close to what RAII plus exception handling gives you, written explicitly.

### What `defer` is not

`defer` is **not** RAII and **not** a destructor:

- It is attached to a *statement*, not a type. A struct going out of scope does not
  clean itself up; nothing happens unless you wrote a `defer`.
- It does not run if the process dies — `libc::exit`, a panic with no handler, or a
  signal all skip pending defers.
- Returning a value *from* a scope whose `defer` mutates that value is a hazard. 0.8.7
  fixed `@ensure` checking the post-defer value rather than the returned one; the
  general advice is not to mutate the return value in a `defer`.

## 11.5 `assert`

```c3
assert(index < len);
assert(index < len, "index %d out of range for length %d", index, len);
```

Checked in safe builds, compiled out from `-O2` upward — the same switch that
controls bounds checking. A failure panics with the message, source location and a
backtrace.

For preconditions on a *function*, prefer a contract, which documents and checks in
one place:

```c3
<*
 @require index < values.len : "index out of range"
*>
fn int get(int[] values, usz index) => values[index];
```

See [Ch. 17](17-contracts.md).

The compile-time counterpart, `$assert`, fails the build rather than the run:

```c3
$assert($Type::size <= 8, "type too large for inline storage");
```

## 11.6 `unreachable`

```c3
fn String name(Colour c)
{
    switch (c)
    {
        case RED:   return "red";
        case GREEN: return "green";
        case BLUE:  return "blue";
        default:    unreachable("bad colour %d", c.ordinal);
    }
}
```

Panics in safe builds with the message; is an optimisation hint in unsafe builds. Use
it for states you believe cannot occur — but remember that in a release build this
is undefined behaviour if you are wrong, so prefer exhaustive enum switches, which
need no `default` at all.

## 11.7 `asm`

Inline assembly, for the cases that need it:

```c3
fn void memory_barrier()
{
    asm
    {
        mfence;
    }
}
```

`@naked` on the enclosing function suppresses the prologue and epilogue.
`--list-asm` prints the instructions available for the current target. This is a
niche corner; most things that need `asm` in C have a builtin in C3 (see
[Appendix B](appendix-b-builtins.md)), including atomics, fences, prefetch and the
bit-manipulation instructions.

## 11.8 Statement summary

| Statement | Notes versus C |
|---|---|
| `if` / `else` | plus declarations in the condition, `catch`, `try` |
| `while`, `do` | identical |
| `for` | identical |
| `foreach`, `foreach_r` | new; the default choice |
| `switch` | **no implicit fallthrough**; ranges; any type; conditionless form |
| `nextcase [target]` | explicit fallthrough, optionally to a named case |
| `break [label]` | can target an enclosing loop or block |
| `continue [label]` | can target an enclosing loop |
| `return` | identical |
| `defer`, `defer try`, `defer catch` | new; replaces `goto cleanup` |
| `assert` | plus a format message; compiled out in unsafe builds |
| `unreachable` | new |
| `asm` | new syntax |
| `goto` | **does not exist** — use labelled `break` |

The absence of `goto` is worth noting explicitly: labelled `break` out of blocks and
loops covers the forward-jump cases, and `nextcase` covers the state-machine case.
Backward `goto` has no replacement by design.

---

Next: [Optionals and Faults](12-optionals-and-faults.md)
