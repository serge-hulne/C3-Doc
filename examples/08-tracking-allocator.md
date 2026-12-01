# Example 8 — Finding Leaks with `TrackingAllocator`

C3 has no garbage collector, so leaks are possible. It also has an allocator
interface, which makes finding them straightforward.

Both programs here come from real `3_tracking_allocator` and `2_tracking` projects.

## Version 1 — a leak check around a scope

`src/main.c3`

```c3
module main;

import std::core::mem;
import std::core::mem::allocator;
import std::io;

fn int main(String[] args)
{
    TrackingAllocator tracker;
    tracker.init(mem);
    defer tracker.free();            // release the tracker's own bookkeeping

    mem::@scoped(&tracker)
    {
        // Every mem:: call in here goes through the tracker.
        uint* b = mem::alloc(uint);
        int[] a = mem::alloc_array(int, 100);
        *b = 10;
        free(a);
        // b is deliberately NOT freed
    };

    if (tracker.has_leaks())
    {
        io::printn("Leaks detected:");
        tracker.print_report();
    }
    else
    {
        io::printn("No leaks!");
    }

    return 0;
}
```

```sh
c3c compile-run src/main.c3
```

```
Leaks detected:
============================= Memory Report =============================
Size in bytes   Address          Function
            4   0x18885b29660   main:14
=========================================================================
- Total currently allocated memory:            4
- Total current allocations:                   1
- Total allocations (freed and retained):      2
- Total allocated memory (freed and retained): 404
- Maximum memory usage:                        404

Full leak report:
Allocation 1 (4 bytes):
   main (in .../main.c3:14)
   _$main (in .../main.c3:6)
   __scrt_common_main_seh (in ...exe_common.inl:288)
   BaseThreadInitThunk (source unavailable)
   RtlUserThreadStart (source unavailable)
```

You get the size, the address, the source line of the allocation, **and a full stack
trace to it**. Free `b` as well and it prints `No leaks!`.

Note the summary counters are useful independently of leaks:
`Maximum memory usage` tells you how to size an arena, and
`Total allocations` tells you whether you are churning.

### The pieces

**`tracker.init(mem)`** — the tracker *wraps* another allocator. It does not
allocate anything itself; it forwards to `mem` and records what passed through.

**`defer tracker.free()`** — releases the tracker's internal records, not your
allocations. You still have to free those.

**`mem::@scoped(&tracker) { ... };`** — this is the interesting part. It reassigns
the thread's allocator for the duration of the block and restores it afterwards:

```c3
macro void @scoped(Allocator allocator; @body())
{
    Allocator old_allocator = allocators::thread_allocator;
    allocators::thread_allocator = allocator;
    defer allocators::thread_allocator = old_allocator;
    @body();
}
```

Because `mem` *is* `thread_allocator`, every `mem::alloc`, `mem::new_array` and
plain `free` inside the block — **including inside functions called from the
block, which you may not have written** — goes through the tracker.

That is the payoff of allocators being values. You can instrument third-party code
without modifying it.

**`has_leaks()` / `print_report()`** — the report lists each outstanding allocation
with its size and allocation site.

> One change from the original: it declared `int* a = mem::alloc_array(int, 100);`.
> That compiles, because a slice converts implicitly to a pointer to its first
> element, but it throws away the length. `alloc_array` returns a **slice**
> (`int[]`), so declaring it as one keeps `a.len` and the bounds checking.
>
> Note also that `mem::alloc`, `mem::alloc_array` and the rest are `@nodiscard` —
> ignoring the returned pointer is a compile error, not a silent leak.

The tracker also exposes:

```c3
tracker.allocated()                  // currently outstanding bytes
tracker.total_allocated()            // cumulative
tracker.total_allocation_count()
tracker.allocation_count()           // outstanding count
tracker.max_allocated()              // high-water mark
tracker.allocations_tlist()          // Allocation[] of what is outstanding
tracker.fprint_report(stream)!       // report to any OutStream
tracker.clear()
```

`max_allocated()` is useful on its own, independent of leaks — it tells you how to
size an arena.

## Version 2 — compiled out of release builds

Tracking has a cost, so gate it on a feature flag.

`src/main.c3`

```c3
module app;

import std::io;
import std::collections::list;

struct Person
{
    String name;
    int age;
}

fn int main(String[] args)
{
    $if $feat(TRACK_ALLOC):
        TrackingAllocator tracker;
        tracker.init(mem);
        Allocator a = &tracker;
        defer
        {
            tracker.print_report();
            tracker.free();
        }
    $else
        Allocator a = mem;
    $endif

    List{Person} people;
    people.init(a);
    defer people.free();

    Person* p = allocator::new(a, Person, { .name = "Alice",   .age = 30 });
    Person* q = allocator::new(a, Person, { .name = "Bob",     .age = 25 });
    Person* r = allocator::new(a, Person, { .name = "Charlie", .age = 35 });

    defer allocator::free(a, p);
    defer allocator::free(a, q);
    defer allocator::free(a, r);

    people.push(*p);
    people.push(*q);
    people.push(*r);

    foreach (person : people)
    {
        io::printn(person);
    }

    return 0;
}
```

```sh
c3c compile-run src/main.c3                   # no tracking
c3c compile-run -D TRACK_ALLOC src/main.c3    # with a leak report
```

Or in `project.json`:

```json
"targets": {
  "app":       { "type": "executable" },
  "app-debug": { "type": "executable", "features": ["TRACK_ALLOC"], "opt": "O0" }
}
```

### Why `$if` and not `if`

```c3
$if $feat(TRACK_ALLOC):
    TrackingAllocator tracker;
    tracker.init(mem);
    Allocator a = &tracker;
    ...
$else
    Allocator a = mem;
$endif
```

Three things make `$if` the right tool here:

**The untaken branch is not compiled.** It does not even have to type-check against
the current configuration. In release builds there is no `TrackingAllocator` in the
binary at all — not a dead branch, nothing.

**`$if` does not introduce a scope.** Both branches declare `a`, and the code *after*
the `$endif` uses it. A runtime `if` would scope `a` to the branch and this would not
compile. This is the main practical reason to reach for `$if` even when a runtime
condition would be correct.

**Both branches give `a` the same type.** `Allocator` is an interface, so
`&tracker` and `mem` are both `Allocator` values. The rest of the function is
written once and does not know which it got.

→ [Ch. 16 — Compile-Time](../16-compile-time.md)

### Passing the allocator explicitly

```c3
people.init(a);
Person* p = allocator::new(a, Person, { ... });
defer allocator::free(a, p);
```

Note `allocator::` rather than `mem::`. The two modules mirror each other:

| Implicit (`mem`) | Explicit |
|---|---|
| `mem::new(Type)` | `allocator::new(a, Type)` |
| `mem::new_array(Type, n)` | `allocator::new_array(a, Type, n)` |
| `mem::alloc_array(Type, n)` | `allocator::alloc_array(a, Type, n)` |
| `free(ptr)` | `allocator::free(a, ptr)` |

**Allocator first** throughout (normalised in 0.8 — older code has it last).

A container that takes an allocator *stores* it, so `free()` needs no argument:

```c3
people.init(a);
defer people.free();         // uses the allocator it was given
```

Anything holding an allocation should keep the allocator that produced it. That is
how `List`, `HashMap` and `DString` all work, and it is why freeing with the wrong
allocator — which is undefined behaviour — mostly cannot happen by accident.

### One rough edge in this example

```c3
Person* p = allocator::new(a, Person, { .name = "Alice", .age = 30 });
people.push(*p);
```

The `Person` is heap-allocated, then **copied** into the list by value, and then the
original is freed. The heap allocation is pointless — the list owns its own storage:

```c3
List{Person} people;
people.init(a);
defer people.free();

people.push({ .name = "Alice",   .age = 30 });
people.push({ .name = "Bob",     .age = 25 });
people.push({ .name = "Charlie", .age = 35 });
```

Three allocations and three frees removed. The original form makes sense if you want
stable addresses — `List{Person*}` with the pointers owned elsewhere — but then you
would not dereference on push.

Worth including because it is the kind of thing a tracking allocator helps you
notice: `total_allocation_count()` being higher than you expected is a hint to look
for exactly this.

## In tests, it is automatic

`c3c test` runs every test under a tracking allocator and fails any test that
leaks:

```sh
c3c test                 # leak detection ON by default
c3c test --test-noleak   # turn it off
```

So every test is also a memory test with no effort. Do not reach for
`--test-noleak` to make a failing test pass.

For a specific scope rather than a whole test:

```c3
fn void no_leaks_here() @test
{
    mem::@assert_leak()
    {
        char[] buf = mem::new_array(char, 100);
        free(buf);
    };
}
```

```c3
mem::@report_heap_allocs_in_scope()
{
    do_work();
};
```

→ [Ch. 23 — Testing](../23-testing.md)

## What a tracking allocator cannot see

It tracks allocation and release, so it finds leaks, double frees and
wrong-allocator frees. It does **not** see:

- use-after-free
- buffer overruns
- reads of uninitialised memory
- data races
- dangling pointers into the stack or a closed `@pool`

For those, use the sanitizers:

```sh
c3c build --sanitize=address      # use-after-free, overflows
c3c build --sanitize=memory       # uninitialised reads
c3c build --sanitize=thread       # races
```

Too slow for every build; right for CI. Note that the dangling-`@pool`-pointer bug
from [example 7](07-allocators.md) is invisible to the tracking allocator, because
the temp arena's memory was legitimately released — ASan is what catches it.

## A workable setup

| Build | Flags |
|---|---|
| Development | `-O0` or `-O1`, `-D TRACK_ALLOC` |
| Test | `c3c test -O1` (leak detection is automatic) |
| CI, extra | `c3c test --sanitize=address` |
| Release | `--optlevel=max --safe=yes`, no tracking |

That last row is worth noting: `--optlevel=max --safe=yes` gives a fully optimised
binary that still bounds-checks, which is not what any single `-O` flag produces.

→ [Ch. 14 — Memory and Allocators](../14-memory-and-allocators.md)

---

Next: [Word Frequency Counter](09-word-count.md)
