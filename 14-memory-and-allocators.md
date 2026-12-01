# 14. Memory and Allocators

C3 has no garbage collector and no ownership tracking. Memory management is manual,
as in C. What C3 adds is a first-class notion of an *allocator*, a thread-local
default so that simple code does not have to pass one around, and a temp allocator
that makes short-lived allocation free of bookkeeping.

The mental model to hold:

```
stack            — local, automatic, no cost        → the default
heap + free      — durable data                     → mem, and you free it
temp + @pool     — short-lived scratch data         → tmem, freed in bulk
arena            — a batch with a known lifetime    → reset, not freed individually
```

Most memory bugs in C3 come from getting the *second* and *third* rows confused:
keeping a pointer to temp memory after its pool has closed.

## 14.1 The stack

```c3
fn void compute()
{
    int x = 42;
    int[256] buffer;          // zeroed
    Person p = { "Ash", 15 };
}
```

Locals are zero-initialised and die at the closing brace. Nothing to free.

Two limits:

- The compiler rejects stack objects above `--max-stack-object-size` (default
  128 KB), which stops you accidentally blowing the stack with a large array.
- You must not let a pointer or slice into a local escape:

```c3
fn int[] broken()
{
    int[3] values = { 1, 2, 3 };
    return values[..];        // DANGLING
}
```

No warning. This is the bug to watch for; see [Ch. 6](06-arrays-slices-vectors.md).

## 14.2 The heap

`mem` is the current thread's heap allocator. It is `@builtin`, so no import is
needed.

```c3
// single values
Person* p = mem::new(Person);                      // zeroed
Person* q = mem::new(Person, { "Ash", 15 });       // initialised
Person* r = mem::alloc(Person);                    // NOT initialised
defer free(p);

// arrays
int[] values = mem::new_array(int, 100);           // zeroed
int[] raw    = mem::alloc_array(int, 100);         // NOT initialised
defer free(values);

// raw bytes, C-style
void* block = mem::malloc(1024);
void* zeroed = mem::calloc(1024);
block = mem::realloc(block, 2048);
defer free(block);
```

The naming convention is consistent across the whole standard library:

| Prefix | Meaning |
|---|---|
| `new_` | allocate **and zero-initialise** |
| `alloc_` | allocate, contents indeterminate |
| `t` (`talloc`, `tnew`, `tformat`, `tcopy`) | allocate from the **temp** allocator |
| `_try` | return an optional instead of panicking on OOM |
| `_aligned` | honour an over-aligned type; pair with `free_aligned` |

```c3
int[]? maybe = mem::new_array_try(int, huge);     // void*? — handle OOM
```

Plain `mem::new_array` panics on allocation failure, which is the right default for
an application. Use the `_try` forms in a library or anywhere OOM is recoverable.

> `free` is `@builtin` and frees from `mem`. If you allocated with a *different*
> allocator, you must free with that allocator — see below. Mixing them is
> undefined behaviour, and the `TrackingAllocator` is how you catch it.

### Over-aligned types

If a type's alignment exceeds the default, the aligned variants are required:

```c3
int[<8>] v = ...;                                     // vector, over-aligned
int[<8>]* p = mem::new_aligned(int[<8>]);
defer free_aligned(p);
```

`mem::type_alloc_must_be_aligned($Type)` tells you at compile time whether this
applies, which is what generic container code uses.

## 14.3 `defer` is the discipline

There is no RAII, so every heap allocation needs a matching free, and the only
reliable way to get that right is to write the `defer` on the next line:

```c3
char[] buf = mem::new_array(char, 4096);
defer free(buf);
```

Adjacency is the whole technique. If you can see the acquisition and the release
together, the function is obviously correct; if the free is thirty lines away or in
one branch of an `if`, it is not.

`defer` runs on every exit path including fault propagation via `!`, so this is
leak-free:

```c3
fn void? process(String path)
{
    char[] buf = mem::new_array(char, 4096);
    defer free(buf);

    File f = file::open(path, "r")!;     // if this fails, buf is still freed
    defer (void)f.close();

    f.read(buf[..])!;                     // and here too
}
```

## 14.4 The temp allocator and `@pool`

This is the feature that most changes how you write C3 compared with C.

```c3
@pool()
{
    String msg = string::tformat("user %d: %s", id, name);
    io::printn(msg);
};      // every temp allocation made in this block is released, in one operation
```

Inside a `@pool`, anything allocated from `tmem` — directly, or via a `t`-prefixed
helper — needs no `free`. On scope exit the pool's mark is restored and the whole
batch goes away at once. No per-allocation bookkeeping, no fragmentation, no leaks.

```c3
@pool()
{
    char[] data = file::load_temp("input.txt")!;
    String[] lines = ((String)data).tsplit("\n");

    foreach (line : lines)
    {
        String trimmed = line.trim();
        if (trimmed.len == 0) continue;
        io::printn(string::tformat("> %s", trimmed));
    }
};      // data, lines, and every tformat result are all gone
```

Written with the heap, that loop needs a `free` per iteration and a `defer` per
allocation. With a pool it needs none.

Note the trailing semicolon on `};` — `@pool()` is a macro call, not a control
structure. See [Ch. 4](04-lexical-structure.md).

### What `tmem` is

```c3
alias tmem @builtin = current_temp;
```

A thread-local arena. `@pool` pushes a derived allocator and pops it on exit:

```c3
macro void @pool(sz reserve = 0; @body) @builtin
{
    PoolState state = allocators::push_pool(reserve) @inline;
    defer { allocators::pop_pool(state) @inline; }
    @body();
}
```

Pools nest. An inner pool's allocations are released at the inner closing brace;
the outer pool is untouched.

The `reserve` argument hints how much space to keep on the *outer* allocator for
out-of-order allocations. It is an optimisation; leave it at 0 unless profiling says
otherwise.

### Temp-allocating helpers

The `t` prefix runs right through the library:

```c3
string::tformat("%d", n)         // formatted string
s.tcopy()                        // string copy
s.tsplit(",")                    // String[]
s.treplace("a", "b")
s.zstr_tcopy()                   // ZString for a C call
mem::talloc_array(int, n)
mem::tnew(Person)
file::load_temp(path)
map.tkeys()                      // String[] of a map's keys
map.tvalues()
list.to_tarray()
path::tnew(...)
```

Every one of these is valid until the enclosing `@pool` ends.

### The one rule

**Nothing allocated from `tmem` may outlive its `@pool`.**

```c3
String global_name;

fn void broken()
{
    @pool()
    {
        String tmp = string::tformat("Name: %s", "Ash");
        global_name = tmp;           // DANGLING after the pool closes
    };
    io::printn(global_name);          // reads freed memory
}
```

```c3
fn String correct()
{
    @pool()
    {
        String tmp = string::tformat("Name: %s", "Ash");
        return tmp.copy(mem);         // copy out to the heap; caller frees
    };
}
```

This is the mistake to look for in a code review. The symptom is data that is
correct immediately and garbage later, which is the hardest kind of bug to chase.

A useful habit: treat a `@pool` block like a function boundary. Anything that
crosses it outward must be copied.

### When there is no pool

If you use `tmem` outside any `@pool`, the thread's top-level temp allocator is
created on demand and never reset — so it grows. That is fine for a short program
and a leak for a long-running one. Put a `@pool` around each unit of work:

```c3
fn void serve_forever(Socket s)
{
    while (true)
    {
        @pool()
        {
            Request r = parse_request(s)!!;
            respond(s, handle(r));
        };      // all per-request scratch memory released here
    }
}
```

That one pattern — a pool per request, per frame, per iteration — is most of what
you need to know about memory in a C3 server or game loop.

### `@pool_init` — sizing the top-level pool

```c3
@pool_init(mem, 1024 * 1024)
{
    // this scope gets a 1 MB temp allocator backed by the heap
};
```

Use this at the top of `main` when you know the workload, or on a thread that
should not share the default sizing. The backing allocator may not itself be a
`TempAllocator`.

## 14.5 Allocators as values

`Allocator` is an interface with three methods:

```c3
interface Allocator
{
    fn void*? acquire(sz size, AllocInitType init_type, sz alignment = 0);
    fn void*? resize(void* ptr, sz new_size, sz alignment = 0);
    fn void release(void* ptr, bool aligned);
}
```

So an allocator is an ordinary value you can store, pass and swap.

### Taking an allocator parameter

The standard library convention is **allocator first**:

```c3
fn Buffer* buffer_new(Allocator allocator, sz capacity)
{
    Buffer* b = allocator::new(allocator, Buffer);
    b.data = allocator::new_array(allocator, char, capacity);
    b.allocator = allocator;        // remember it, so free works
    return b;
}

fn void Buffer.free(&self)
{
    allocator::free(self.allocator, self.data.ptr);
    allocator::free(self.allocator, self);
}
```

> **Changed in 0.8**: the argument order of `object::new_*` and similar was
> normalised to put the allocator first. Older code may have it last.

The `allocator::` module mirrors `mem::` but takes the allocator explicitly:

```c3
allocator::new(a, Type)
allocator::new_array(a, Type, n)
allocator::alloc_array(a, Type, n)
allocator::realloc_array(a, Type, ptr, n)
allocator::free(a, ptr)
allocator::clone(a, value)
```

Any type that stores an allocation should store the allocator that produced it. That
is how `List`, `HashMap` and `DString` all work:

```c3
List{int} list;
list.init(mem);          // remembers mem
defer list.free();       // uses the remembered allocator

List{int} temp_list;
temp_list.tinit();       // temp-allocated; no free needed inside a @pool
```

Almost every container has both an `init(allocator)` and a `tinit()` form. Use
`tinit()` for anything that does not outlive the current pool.

### Swapping the current allocator

```c3
mem::@scoped(&my_allocator)
{
    // mem:: calls in here go through my_allocator,
    // including inside functions called from here
};
```

`@scoped` reassigns the thread allocator for the duration of the body and restores
it afterwards. It is the lever that lets you redirect code that does *not* take an
allocator parameter — including third-party code — which is useful for testing and
for arena-ing a subsystem.

### Stack-backed allocators

```c3
mem::@stack_mem(4096)
{
    // `mem` here is an allocator over a 4 KB stack buffer,
    // falling back to the heap if it is exhausted
    int[] scratch = allocator::new_array(mem, int, 100);
};
```

```c3
mem::@stack_pool(4096)
{
    // same, but installed as the current temp allocator
};
```

Zero allocation calls in the common case, graceful degradation when the buffer is
too small. Good for small, bounded scratch work in a hot path.

## 14.6 The allocators in the box

From the standard library's own summary table:

| Allocator | Arena | Uses a buffer | OOM fallback | Mark | Reset | Notes |
|---|---|---|---|---|---|---|
| `ArenaAllocator` | yes | yes | no | yes | yes | |
| `BackedArenaAllocator` | yes | no | yes | yes | yes | |
| `DynamicArenaAllocator` | yes | no | yes | no | yes | |
| `HeapAllocator` | no | no | no | no | no | not for normal use |
| `LibcAllocator` | no | no | no | no | no | wraps `malloc` |
| `OnStackAllocator` | yes | yes | yes | no | no | used by `@stack_mem` |
| `TempAllocator` | yes | no | yes | via `@pool` | via `@pool` | what `tmem` is |
| `TrackingAllocator` | no | no | n/a | no | no | wraps another allocator |
| `Vmem` | yes | no | no | yes | yes | can be set to huge sizes |

"Mark/Reset" means you can record a position and roll back to it, which is what
makes arenas cheap.

### `ArenaAllocator`

```c3
char[1 << 20] backing;
ArenaAllocator arena;
arena.init(backing[..]);            // init takes a char[] slice

Thing* a = allocator::new(&arena, Thing);
Thing* b = allocator::new(&arena, Thing);

arena.clear();                       // both gone, O(1), no individual frees
```

Or roll back to a recorded point rather than clearing everything:

```c3
sz mark = arena.mark();
// ... a batch of allocations ...
arena.reset(mark);                   // only that batch is released
```

`allocators::wrap(bytes)` is a shorthand that creates and initialises an arena over
a buffer in one expression.

This is the right tool when a batch of allocations shares a lifetime and you want to
own the memory yourself. `mark`/`reset` is the same mechanism `@pool` uses on the
temp allocator, exposed for your own arenas.

### `Vmem`

Reserves a large virtual address range and commits pages as needed, so you can set a
multi-gigabyte capacity without touching physical memory until you use it. Good for
a workload whose peak size you cannot predict.

### `TrackingAllocator`

Wraps another allocator and records every allocation, so you can find leaks and
double frees:

```c3
fn int main()
{
    TrackingAllocator tracker;
    tracker.init(mem);
    defer tracker.free();

    mem::@scoped(&tracker)
    {
        uint* b = mem::alloc(uint);
        int[] a = mem::alloc_array(int, 100);
        *b = 10;
        free(a);
        // b deliberately leaked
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

`print_report()` lists each outstanding allocation with its size and allocation
site. This is C3's Valgrind-for-free, and the right way to use it is to gate it on a
feature flag so it is absent from release builds:

```c3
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
```

Then build with `-D TRACK_ALLOC` when you want it. See the
[tracking allocator example](examples/08-tracking-allocator.md).

Related helpers:

```c3
mem::@report_heap_allocs_in_scope() { ... };    // print a report for one scope
mem::@assert_leak() { ... };                     // fail the test if the scope leaks
```

`c3c test` enables leak tracking by default (`--test-noleak` turns it off), so tests
catch leaks without you doing anything.

## 14.7 Sanitizers

For problems a tracking allocator cannot see:

```sh
c3c build --sanitize=address      # use-after-free, overflows
c3c build --sanitize=memory       # reads of uninitialised memory
c3c build --sanitize=thread       # data races
```

These require the corresponding runtime from your C toolchain. Use them in CI, not
in normal builds — the slowdown is substantial.

## 14.8 Decision guide

| The data | Where it goes |
|---|---|
| Local, small, fixed size | the stack |
| Local, large, fixed size | `mem::@stack_mem` or the heap |
| Scratch, dies at the end of this unit of work | `tmem` inside `@pool` |
| Returned to the caller | the heap, with the convention documented |
| Lives for the whole program | the heap, allocated once |
| A batch with one shared lifetime | an arena, `reset` at the end |
| Grows unpredictably | `List`/`DString`, or `Vmem` |
| In a hot loop, bounded size | `@stack_mem` or a reused buffer |

And the rules that prevent most problems:

1. Write `defer free(x)` on the line after the allocation. Always.
2. Never let a pointer to a local escape its function.
3. Never let a `tmem` pointer escape its `@pool`.
4. Store the allocator alongside anything it allocated.
5. Free with the same allocator that allocated.
6. Say in the doc comment who owns a returned pointer.
7. Develop at `-O0`/`-O1` so the checks are on; run the tests under
   `TrackingAllocator` and occasionally under `--sanitize=address`.

---

Next: [Macros](15-macros.md)
