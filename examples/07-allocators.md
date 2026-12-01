# Example 7 — Allocators and `@pool`

The difference between `mem` and `tmem`, and the one bug you will write if you get
them confused.

This example is built from a real `2a_alloc` project. The original contains a
commented-out line that is the entire lesson — it is the version that would be
broken, left in place as a note to self. We will look at both.

## Source

`app.c3`

```c3
module allocdemo;

import std::io;

fn void main()
{
    String a = "Hello, World!";
    io::printfn("a before = %s", a);

    a = get();
    defer free(a);                 // we own `a` now, so we free it

    io::printfn("a after  = %s", a);
}

fn String get()
{
    String c;

    @pool()
    {
        String b = "Welcome to C3 programming.";
        c = b.copy(mem);           // copy to the HEAP, so it survives the pool
        io::printfn("a inside = %s", c);
    };                             // temp allocations released here

    return c;
}
```

```sh
c3c compile-run app.c3
```

```
a before = Hello, World!
a inside = Welcome to C3 programming.
a after  = Welcome to C3 programming.
```

## The two allocators

```c3
mem      // the thread's heap allocator — you free what you take
tmem     // the thread's current temp allocator — the @pool frees it
```

Both are `@builtin`, so neither needs an import. They are declared in
`std::core::mem::allocators` as:

```c3
alias mem @builtin = thread_allocator;
alias tmem @builtin = current_temp;
```

So they are *variables* holding `Allocator` values — which is why you can pass them
around, store them, and swap them.

> **Changed in 0.7**: `tmem` became a variable rather than a function. Older code
> writes `tmem()`.

## The line that matters

```c3
c = b.copy(mem);           // correct
// c = b.copy(tmem);       // the original's commented-out alternative — BROKEN
```

`b.copy(mem)` allocates on the heap. The copy outlives the `@pool`, so returning it
is fine, and `main`'s `defer free(a)` releases it.

`b.copy(tmem)` would allocate from the temp allocator — inside the `@pool`. On the
closing `};` that memory is released, and `get()` returns a `String` pointing at
freed memory. `main` would then print garbage and `free()` a pointer it does not own.

Nothing warns you. It would probably even *work* when you tested it, because the
freed arena bytes are still there until something else reuses them. That is what
makes this the characteristic C3 memory bug: correct immediately, wrong later.

> **The rule: nothing allocated from `tmem` may outlive its `@pool`.**
>
> Treat a `@pool` block like a function boundary — anything crossing it outward has
> to be copied.

## Why bother with `tmem` at all

Because inside the pool, you never free anything. Consider the same work done on the
heap:

```c3
fn void? process_heap(String path)
{
    char[] data = file::load(mem, path)!;
    defer free(data);

    String[] lines = ((String)data).split(mem, "\n");
    defer free(lines);

    foreach (line : lines)
    {
        String trimmed = line.trim();
        String formatted = string::format(mem, "> %s", trimmed);
        defer free(formatted);               // WRONG — defer is function-scoped
        io::printn(formatted);
    }
}
```

That `defer` inside the loop body runs at the end of the *function*, not the
iteration — so the frees pile up and all happen at once. Doing it properly means
freeing explicitly inside the loop and getting every early-exit path right.

With a pool:

```c3
fn void? process_pool(String path)
{
    @pool()
    {
        char[] data = file::load_temp(path)!;
        String[] lines = ((String)data).tsplit("\n");

        foreach (line : lines)
        {
            io::printn(string::tformat("> %s", line.trim()));
        }
    };
}
```

No frees, no leaks, no fragmentation, and the release is one pointer assignment
rather than N calls to `free`. The whole batch goes at the closing brace.

## The `t` convention

The prefix tells you which allocator:

```c3
string::tformat("%d", n)         // vs string::format(mem, ...)
s.tcopy()                        // vs s.copy(mem)
s.tsplit(",")                    // vs s.split(mem, ",")
s.treplace("a", "b")
s.zstr_tcopy()                   // ZString for a C call
mem::talloc_array(int, n)
mem::tnew(Person)
file::load_temp(path)
map.tkeys()
map.tvalues()
list.to_tarray()
list.tinit()                     // a temp-backed container
path::tnew(...)
```

Every one of these is valid until the enclosing `@pool` ends. The naming is
consistent enough that you can usually guess the function you want.

Most containers have both forms:

```c3
List{int} heap_list;
heap_list.init(mem);
defer heap_list.free();

List{int} temp_list;
temp_list.tinit();          // no free needed
```

## The syntax trap

```c3
@pool()
{
    // ...
};                 // <- the semicolon is REQUIRED
```

`@pool()` is a **macro call** whose last argument is a block — not a control
structure like `if`. So the statement ends with `;` like any other call.

Its definition makes this obvious:

```c3
macro void @pool(sz reserve = 0; @body) @builtin
{
    PoolState state = allocators::push_pool(reserve) @inline;
    defer { allocators::pop_pool(state) @inline; }
    @body();
}
```

The same applies to `mem::@scoped`, `mem::@stack_mem` and any other macro taking a
`@body`.

→ [Ch. 15 — Macros](../15-macros.md)

## Pools nest

```c3
@pool()
{
    String outer = string::tformat("outer");

    @pool()
    {
        String inner = string::tformat("inner");
        io::printn(inner);
    };                    // `inner` is gone; `outer` is untouched

    io::printn(outer);
};                        // `outer` is gone
```

Each pool pushes a derived allocator and pops it on exit. This is what makes the
per-unit-of-work pattern composable:

```c3
fn void serve_forever(TcpServerSocket* server)
{
    while (true)
    {
        @pool()
        {
            TcpSocket client = tcp::accept(server)!!;
            defer (void)client.close();
            handle(&client);           // free to use tmem throughout
        };      // all per-request scratch memory released here
    }
}
```

A pool per request, per frame, per iteration — that single pattern is most of what
you need to know about memory in a C3 server or game loop.

## Without a pool

If you use `tmem` outside any `@pool`, the thread's top-level temp allocator is
created on demand and never reset — so it grows for the life of the program. Fine
for a short tool, a leak for a daemon.

Only the main thread gets implicit temp-pool setup. On other threads, establish one:

```c3
fn void worker()
{
    @pool_init(mem, 1024 * 1024)
    {
        // this thread now has a 1 MB temp allocator
        while (running)
        {
            @pool() { do_work(); };
        }
    };
}
```

## Returning heap memory

When a function *does* return an allocation, the convention has to be documented,
because the language cannot express it:

```c3
<*
 Build a greeting.

 @param [&in] name : "the name to greet"
 @return "a heap-allocated string; the caller must free it"
*>
fn String make_greeting(String name)
{
    return string::format(mem, "Hello, %s!", name);
}
```

```c3
String g = make_greeting("Serge");
defer free(g);
```

Name it so the ownership is visible: `make_`, `new_`, `_copy` for "caller frees";
`_view`, `_ref` for "borrowed". The standard library is consistent about this —
`str_view()` borrows, `copy_str()` transfers.

A better alternative where it fits: take the allocator as a parameter and let the
caller decide.

```c3
fn String make_greeting(Allocator allocator, String name)
{
    return string::format(allocator, "Hello, %s!", name);
}
```

```c3
String g = make_greeting(mem, "Serge");     // heap; I free it
defer free(g);

@pool()
{
    io::printn(make_greeting(tmem, "Serge"));   // temp; nothing to free
};
```

**Allocator first** is the standard library's parameter order (normalised in 0.8).
This is the single best habit for a library API: one function serves both callers,
and neither has to guess.

## Decision guide

| The data | Where it goes |
|---|---|
| Local, small, fixed size | the stack |
| Scratch, dies at the end of this unit of work | `tmem` inside `@pool` |
| Returned to the caller | the heap, with the convention documented |
| Lives for the whole program | the heap, allocated once |
| A batch with one shared lifetime | an arena, `clear()` at the end |
| In a hot loop, bounded size | `mem::@stack_mem` |

And the rules that prevent almost everything:

1. `defer free(x)` on the line after the allocation. Always.
2. Never let a pointer to a local escape its function.
3. Never let a `tmem` pointer escape its `@pool`.
4. Store the allocator alongside anything it allocated.
5. Free with the allocator that allocated.
6. Say in the doc comment who owns a returned pointer.

→ [Ch. 14 — Memory and Allocators](../14-memory-and-allocators.md)

Next, how to catch it when you get this wrong:
[Finding Leaks](08-tracking-allocator.md)
