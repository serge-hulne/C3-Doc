# 12. Optionals and Faults

This is C3's error handling, and it is the feature with the least resemblance to
anything in C. It is worth reading carefully, because the whole standard library is
built on it.

## 12.1 The idea

A function that can fail says so in its return type:

```c3
fn int? parse_number(String s)
```

`int?` is an **optional**: at runtime it holds either an `int` or a **fault**. The
caller cannot get at the `int` without acknowledging the fault case — not because of
a lint rule, but because the type will not let them.

Compare the three C idioms this replaces:

```c
int parse_number(const char *s);               // returns -1 on error. Or is -1 valid?
int parse_number(const char *s, int *out);     // returns 0/-1, value out-of-band
int parse_number(const char *s);               // sets errno, which you must remember to clear
```

Each one has the same defect: nothing stops you ignoring the failure, and the
failure path is invisible in the signature. C3's version has neither problem, and
costs no allocation and no unwinding machinery.

> This is **not** exceptions. There is no stack unwinding, no runtime type
> matching, no hidden control flow. An optional is a value; `!` is an early return
> the compiler writes for you.

## 12.2 Declaring faults

A fault is a named constant of type `fault`, declared with `excuse`:

```c3
excuse DIVISION_BY_ZERO;
excuse { FILE_INVALID, PERMISSION_DENIED, TIMEOUT }
```

Faults are globally unique values, not integers and not an enum. A fault from
`std::io` and one from your own module can both be stored in the same `fault`
variable and distinguished by `switch`. There is no shared numbering scheme to
collide over.

```c3
fault f = DIVISION_BY_ZERO;
io::printfn("%s", f.description);      // the name, as a String
```

> `faultdef` is the older spelling and still works. The standard library uses
> `excuse` throughout at 0.8.7, including the braced form, so that is what this
> manual uses. `faultdef DIVISION_BY_ZERO;` and `excuse DIVISION_BY_ZERO;` are
> equivalent.

> **Changed in 0.8**: `.nameof` on a fault became `.description`.

## 12.3 Returning a fault

The `~` suffix turns a fault constant into a failing optional:

```c3
excuse DIVISION_BY_ZERO;

fn double? divide(int a, int b)
{
    if (b == 0) return DIVISION_BY_ZERO~;
    return (double)a / (double)b;
}
```

Read `DIVISION_BY_ZERO~` as "fail with DIVISION_BY_ZERO". Without the `~` you would
be trying to return a `fault` where a `double?` is expected, which is an error.

> **Changed in 0.8**: `?` as a suffix operator for this — `io::EOF?` — was removed
> in favour of `~`. If you see `return SOMETHING?;` in an example, it is pre-0.8.

A `void?` function returns nothing on success:

```c3
fn void? save(String path)
{
    if (path.len == 0) return PATH_EMPTY~;
    // ...
    return;              // success
}
```

`void?` is the signature for "this can fail and has nothing to give you", which is
Go's `error` return. It is valid as a *return type*; do not use it as a variable
type.

## 12.4 Consuming an optional

Five ways, in rough order of how often you want them.

### `!` — propagate

```c3
fn int? compute()
{
    int value = may_fail()!;        // on failure, return that fault from compute()
    return value * 2;
}
```

`!` unwraps on success and returns the fault from the *enclosing* function on
failure. It therefore only works inside a function that itself returns an optional.

This is what makes the style practical: a chain of fallible calls reads like a chain
of ordinary calls.

```c3
fn void? copy_file(String from, String to)
{
    char[] data = file::load(mem, from)!;
    defer free(data);
    file::save(to, data)!;
}
```

Expanded, the first `!` is:

```c3
char[]? tmp = file::load(mem, from);
if (catch err = tmp) return err~;
char[] data = tmp;
```

Pending `defer`s still run when `!` returns, which is why the pattern composes with
resource cleanup.

### `if (catch ...)` — handle it here

```c3
fn void main()
{
    double? result = divide(10, 0);

    if (catch err = result)
    {
        io::printfn("error: %s", err);
        return;
    }

    io::printfn("result: %f", result);      // result is unwrapped here
}
```

Note the last line. After an `if (catch)` block that leaves the current flow —
`return`, `break`, `continue`, or `!` — the compiler knows the optional must hold a
value, and lets you use it directly without re-unwrapping. This is a flow-sensitive
narrowing, and it is why the pattern does not need a nested success block.

If the `catch` block falls through instead of exiting, the narrowing does not apply.

To dispatch on which fault occurred, `switch`:

```c3
if (catch err = result)
{
    switch (err)
    {
        case DIVISION_BY_ZERO:
            io::printn("cannot divide by zero");
            return;
        case OVERFLOW:
            io::printn("too large");
            return;
        default:
            io::printfn("unexpected: %s", err);
            return;
    }
}
```

You can also catch without binding, when you do not care which fault it was:

```c3
if (catch result) { return; }
```

### `if (try ...)` — the success branch

```c3
if (try value = map[key])
{
    io::printfn("found: %d", value);
}
else
{
    io::printn("not present");
}
```

`try` is the mirror of `catch`: the block runs when there *is* a value, and the
value is bound and unwrapped inside it.

This is the normal way to read from a map, because `HashMap.get` — which is what
`map[key]` calls — returns `Value?`:

```c3
if (try count = counts[word])
{
    counts[word] = count + 1;
}
else
{
    counts[word] = 1;
}
```

### `??` — substitute a default

```c3
int port = config.get_int("port") ?? 8080;
int value = text.to_int() ?? 0;
String name = lookup(id) ?? "unknown";
```

`??` discards the fault and yields the right-hand side. Use it when any failure has
the same sensible fallback. It is the most common operator in configuration and
parsing code.

It can also convert one fault into another, which is how you translate a low-level
error into a domain one at a layer boundary:

```c3
fn Config? load_config(String path)
{
    char[] data = file::load(mem, path) ?? CONFIG_UNREADABLE~!;
    // ...
}
```

> **Fixed in 0.8.7**: `f()~ ?? x` dropped the call to `f` entirely, so its side
> effects never happened.

### `!!` — panic on failure

```c3
int value = must_succeed()!!;
```

If the optional holds a fault, the program panics with a message and a backtrace.
This is `assert` for optionals.

Legitimate uses:

- prototypes and scripts, where crashing is the correct response;
- tests;
- genuinely impossible failures — `mem::new_array` of a constant small size;
- `main`, which cannot use `!`.

In library code and anything long-running, `!!` is a bug waiting to be reported as a
crash. Prefer `!` or `??`.

The standard library uses `!!` where failure means the process cannot continue, for
example `create_temp_allocator` — if you cannot allocate the temp allocator, there
is nothing sensible to do.

## 12.5 Helper macros

For cases the operators do not cover cleanly:

```c3
fault err = @catch(optional_value);    // the fault, or {} if there was a value
bool ok = @ok(optional_value);         // did it succeed?
```

`@catch` gets you the fault *without* the flow-sensitive unwrapping of
`if (catch)`, which is useful when you want to inspect and continue:

```c3
fault e = @catch(try_connect());
if (e == TIMEOUT) { retry(); }
```

`@try` assigns on success and propagates on failure, for when the target is not a
fresh declaration:

```c3
int existing;
@try(existing, may_fail())!;           // existing = value, or propagate
```

`@try_catch` propagates every fault except one you nominate, returning whether that
specific fault occurred:

```c3
// returns true if the key was simply absent; propagates any other error
bool missing = @try_catch(value, lookup(key), NOT_FOUND)!;
```

This is the "one expected failure, everything else is an error" pattern, which
otherwise needs a full `switch`.

## 12.6 Optional variables

An optional can be stored:

```c3
int? maybe = compute();

if (try v = maybe) { }
int definite = maybe ?? 0;
int forced = maybe!!;
```

But optionals do not nest and do not compose into containers in a useful way:

```c3
int?? doubly = ...;        // not a thing
List{int?} list;           // avoid — the element type is awkward to work with
```

The intended lifetime of an optional is short: produce it, consume it in the same
function. If you want to *store* "maybe a value" in a data structure, use
`std::collections::maybe`:

```c3
import std::collections::maybe;

Maybe{int} stored = maybe::value{int}(42);
Maybe{int} empty;                       // zero value is "no value"

if (stored.has_value) { int v = stored.value; }

stored.set(7);
stored.reset();
int? as_optional = stored.get();        // bridge back to an optional
```

`Maybe` is `{ Type value; bool has_value; }` plus methods, and `.get()` converts it
to a `Type?` so you can re-enter the optional world when you need `!` or `??`.

`Maybe` is a plain struct with a flag; `int?` is a language-level control-flow
construct. They solve different problems despite looking similar.

## 12.7 Documenting faults

List the faults a function can return in its doc comment, with `@return?`:

```c3
<*
 Acquire memory from the allocator.

 @param size : "The number of bytes to allocate"
 @return? mem::INVALID_ALLOC_SIZE, mem::OUT_OF_MEMORY
*>
fn void*? acquire(sz size);
```

This is read by `c3c docgen` and tells callers which faults are worth switching on.
It is not enforced — a function may return a fault it did not document — so treat it
as documentation rather than a contract.

## 12.8 Worked example

A complete fallible pipeline, from the [errors example](examples/04-errors.md):

```c3
module main;

import std::io;

excuse DIVISION_BY_ZERO;

fn double? divide(int a, int b)
{
    if (b == 0) return DIVISION_BY_ZERO~;
    return (double)a / (double)b;
}

// Propagating: this function fails if divide fails.
fn double? ratio_of(int a, int b)
{
    return divide(a, b)!;
}

fn int main()
{
    // 1. Panic on failure — we know 2 is not zero.
    double safe = divide(10, 2)!!;
    io::printfn("10/2 = %f", safe);

    // 2. Substitute a default.
    double defaulted = divide(10, 0) ?? 0.0;
    io::printfn("10/0 or 0 = %f", defaulted);

    // 3. Handle it, dispatching on the fault.
    double? result = ratio_of(10, 0);
    if (catch err = result)
    {
        switch (err)
        {
            case DIVISION_BY_ZERO:
                io::eprintn("error: division by zero");
                return 1;
            default:
                io::eprintfn("error: %s", err);
                return 1;
        }
    }

    // result is unwrapped here, because every catch branch returned.
    io::printfn("ratio = %f", result);
    return 0;
}
```

## 12.9 File I/O, the canonical case

File operations are where you meet optionals most, so the patterns are worth having
to hand.

```c3
import std::io;
import std::io::file;
```

### Open, use, close

```c3
fn void? read_header(String path)
{
    File f = file::open(path, "r")!;
    defer (void)f.close();

    char[64] buf;
    sz n = f.read(buf[..])!;        // read takes a char[] slice
    io::printn((String)buf[:n]);
}
```

Modes are C's strings: `"r"`, `"w"`, `"a"`, `"rb"`, `"wb"`.

The `(void)` on `close()` is required because `close` returns `void?` and a `defer`
cannot propagate — the cast states that you are deliberately discarding it.

### Whole file at once

```c3
char[] data = file::load(mem, path)!;      // you free it
defer free(data);

char[] data = file::load_temp(path)!;      // the @pool frees it
```

```c3
file::save(path, data)!;                   // write a whole file
```

`load_temp` inside a `@pool` is the right tool for a one-shot read:

```c3
@pool()
{
    char[] text = file::load_temp("config.ini")!;
    parse(( String)text);
};
```

### Handling rather than propagating

```c3
fn int main()
{
    char[]? data = file::load(mem, "notes.txt");

    if (catch err = data)
    {
        io::eprintfn("cannot read notes.txt: %s", err);
        return 1;
    }
    defer free(data);

    io::printn((String)data);
    return 0;
}
```

Note the `defer free(data)` is placed *after* the `catch` block — before it, `data`
might be a fault and there would be nothing to free.

## 12.10 Choosing

| Situation | Use |
|---|---|
| Inside a fallible function, failure should propagate | `!` |
| Any failure has the same fallback | `?? default` |
| You need to distinguish faults | `if (catch err = x)` + `switch` |
| You need the success case as a branch | `if (try v = x)` |
| Failure is genuinely impossible | `!!` — and consider a contract instead |
| In `main`, or at a thread boundary | `if (catch)`, since `!` is unavailable |
| One expected fault, others are errors | `@try_catch` |
| Storing "maybe a value" in a structure | `Maybe{T}`, not `T?` |
| Translating a fault at a layer boundary | `?? MY_FAULT~!` |

The default to reach for is `!` inside fallible functions and one `if (catch)` at the
top of the call stack. That gives you the convenience of exceptions with none of the
invisibility.

---

Next: [Modules](13-modules.md)
