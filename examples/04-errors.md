# Example 4 — Error Handling

Every way of consuming an optional, in one program.

This is derived from a real `1_errors` project, modernised to 0.8.7 — the original
used `faultdef`, which still works but is no longer the spelling the standard library
uses.

## Source

`src/main.c3`

```c3
module main;

import std::io;

excuse DIVISION_BY_ZERO;

fn int numerator()   => 10;
fn int zero()        => 0;

<*
 Divide two integers.

 @return "the quotient"
 @return? DIVISION_BY_ZERO
*>
fn double? divide(int a, int b)
{
    if (b == 0) return DIVISION_BY_ZERO~;
    return (double)a / (double)b;
}

// Re-returning an optional: the `!` propagates the fault to OUR caller.
fn double? test_may_fail()
{
    return divide(numerator(), zero())!;
}

fn int main()
{
    // ---- 1. `!!` — unwrap or panic. We know 2 is not zero. ----
    double ratio_value = divide(numerator(), 2)!!;
    io::printfn("10/2 = %f", ratio_value);

    // ---- 2. `??` — substitute a default. ----
    double defaulted = divide(numerator(), zero()) ?? 0.0;
    io::printfn("10/0, defaulted = %f", defaulted);

    // ---- 3. `if (catch)` + switch — handle, distinguishing faults. ----
    double? ratio2 = test_may_fail();
    if (catch err = ratio2)
    {
        switch (err)
        {
            case DIVISION_BY_ZERO:
                io::eprintn("ERROR: division by zero");
                return 1;
            default:
                io::eprintfn("ERROR: unexpected: %s", err);
                return 1;
        }
    }
    io::printfn("ratio2 = %f", ratio2);     // unwrapped here

    // ---- 4. `if (try)` — the success branch. ----
    if (try good = divide(numerator(), 5))
    {
        io::printfn("10/5 = %f", good);
    }
    else
    {
        io::printn("10/5 failed, which would be surprising");
    }

    return 0;
}
```

```sh
c3c compile-run src/main.c3
```

```
10/2 = 5.000000
10/0, defaulted = 0.000000
ERROR: division by zero
```

The program exits at the `return 1` in case 3 — which is the point of the example:
the fault is not ignorable.

## The pieces

### Declaring a fault

```c3
excuse DIVISION_BY_ZERO;
excuse { OUT_OF_RANGE, MALFORMED, TIMEOUT }      // several at once
```

Faults are globally unique values of type `fault` — not integers, not an enum. A
fault from `std::io` and one from your module can land in the same `fault` variable
and be distinguished by `switch`, with no shared numbering scheme to collide over.

> The original used `faultdef DIVISION_BY_ZERO;`, which is still accepted. `excuse`
> is what the 0.8.7 standard library uses, and it supports the braced form.

### The optional return type

```c3
fn double? divide(int a, int b)
```

`double?` means "a `double`, or a fault". The failure is in the signature, so a
caller cannot overlook it.

### Returning a fault

```c3
return DIVISION_BY_ZERO~;
```

The `~` suffix turns a fault constant into a failing optional. Read it as "fail
with". Without it you would be returning a `fault` where a `double?` is expected,
which is an error.

> **Changed in 0.8**: this was `return DIVISION_BY_ZERO?;` before. If you see `?` as
> a suffix in an example, it is pre-0.8.

### `!` — propagate

```c3
fn double? test_may_fail()
{
    return divide(numerator(), zero())!;
}
```

On success, unwrap; on failure, return that fault from `test_may_fail`. It only works
inside a function that itself returns an optional, which is what keeps the
propagation honest — you cannot silently swallow a fault by forgetting.

Pending `defer`s still run when `!` returns, so this composes with resource
cleanup:

```c3
fn void? copy_file(String from, String to)
{
    char[] data = file::load(mem, from)!;
    defer free(data);                        // runs even if the next line fails
    file::save(to, data)!;
}
```

### `!!` — unwrap or panic

```c3
double ratio_value = divide(numerator(), 2)!!;
```

Panics with a message and a backtrace if it failed. Legitimate for prototypes,
tests, `main` (which cannot use `!`), and genuinely impossible failures. In library
code it is a crash report waiting to happen.

### `??` — default

```c3
double defaulted = divide(numerator(), zero()) ?? 0.0;
```

Discards the fault, yields the right-hand side. The right choice when every failure
has the same sensible fallback — configuration and parsing code is full of this.

It also translates one fault into another, which is how you convert a low-level
error into a domain one at a layer boundary:

```c3
char[] data = file::load_temp(filename) ?? FILE_OPEN_FAILED~!;
```

That reads: load it; if that fails for any reason, fail with *my* fault, and
propagate. The standard library's QOI decoder uses exactly this line.

> **Changed in 0.8**: `??` and `?:` bind tighter than `+` and `-` now, so
> `a ?? b + c` is `(a ?? b) + c`.

### `if (catch)` — handle here

```c3
if (catch err = ratio2)
{
    switch (err) { ... }
}
io::printfn("ratio2 = %f", ratio2);     // no unwrapping needed
```

The block runs if it *failed*, with `err` bound to the fault.

The last line is the subtle part. Because **every** branch of the `catch` block
leaves the current flow — each `case` has a `return` — the compiler knows that if
execution reaches the next statement, the optional must hold a value, and lets you
use `ratio2` directly.

If the `catch` block fell through instead, that narrowing would not apply and you
would still need to unwrap.

You can also catch without binding:

```c3
if (catch ratio2) { return 1; }
```

### `if (try)` — the success branch

```c3
if (try good = divide(numerator(), 5))
{
    io::printfn("10/5 = %f", good);
}
```

The mirror image: runs when there *is* a value, with the value bound and unwrapped
inside. This is the normal way to read from a map, since `HashMap`'s `[]` returns an
optional:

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

## `main` cannot return an optional

```c3
fn int? main() { }        // ERROR: the return type of 'main' cannot be an optional
```

So `main` has to handle its faults. The idiomatic shape is to put the real work one
level down, where `!` is available:

```c3
fn void? run(String[] args)
{
    File f = file::open(args[1], "r")!;
    defer (void)f.close();
    // ... everything can use ! from here
}

fn int main(String[] args)
{
    if (catch err = run(args))
    {
        io::eprintfn("error: %s", err);
        return 1;
    }
    return 0;
}
```

Adopt this from the start of a project. It costs four lines and frees every other
function to propagate.

## The helper macros

For what the operators do not cover cleanly:

```c3
fault e = @catch(may_fail());        // the fault, or {} — no flow narrowing
bool ok = @ok(may_fail());           // just: did it work?

int existing;
@try(existing, may_fail())!;         // assign on success, propagate on failure

// propagate everything except one expected fault
bool was_missing = @try_catch(value, lookup(key), NOT_FOUND)!;
```

`@try_catch` is worth remembering: "one expected failure, everything else is a real
error" is a common shape that otherwise needs a full `switch`.

## Documenting the faults

```c3
<*
 @return "the quotient"
 @return? DIVISION_BY_ZERO
*>
fn double? divide(int a, int b)
```

`@return?` lists the faults a function may produce. It is documentation rather than
an enforced contract — nothing stops a function returning an undocumented fault —
but it tells callers what is worth switching on, and `c3c docgen` extracts it.

→ [Ch. 17 — Contracts](../17-contracts.md)

## Choosing

| Situation | Use |
|---|---|
| Inside a fallible function; failure should propagate | `!` |
| Any failure has the same fallback | `?? default` |
| You need to distinguish faults | `if (catch err = x)` + `switch` |
| You need the success case as a branch | `if (try v = x)` |
| Failure is genuinely impossible | `!!` — or a contract instead |
| In `main`, or at a thread boundary | `if (catch)` |
| One expected fault, others are errors | `@try_catch` |
| Translating a fault at a layer boundary | `?? MY_FAULT~!` |
| Storing "maybe a value" in a data structure | `Maybe{T}`, not `T?` |

The default: `!` everywhere inside fallible functions, one `if (catch)` at the top.
That gives you the ergonomics of exceptions without the invisibility.

→ [Ch. 12 — Optionals and Faults](../12-optionals-and-faults.md)

---

Next: [A Swap Macro](05-swap-macro.md)
