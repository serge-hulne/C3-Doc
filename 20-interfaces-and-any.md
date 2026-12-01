# 20. Interfaces and `any`

Where [Ch. 19](19-generics.md) covers compile-time polymorphism, this chapter covers
the runtime kind: deciding which code to run based on a type you did not know when
you wrote the call.

Two facilities:

| | `any` | `interface` |
|---|---|---|
| Is | a pointer + a `typeid` | a set of method signatures |
| Dispatch | you write the `switch` | automatic, via a method table |
| Use for | heterogeneous data, variadics | behaviour contracts, plugins |

---

## 20.1 `any`

```c3
int x = 42;
any a = &x;

void* p = a.ptr;         // the value
typeid t = a.type;       // its type
```

Two words, no allocation. An `any` is constructed from a *pointer*, so the value it
refers to must outlive it — `any` is a borrowed reference, like a slice.

### Getting the value back out

Three forms, differing in how they handle a wrong guess:

```c3
// 1. Checked, returns an optional
int? v = a.to(int);

// 2. Unchecked, with a contract — panics in safe builds if wrong
int v = a.as(int);

// 3. Checked, returns a pointer
int*? p = anycast(a, int);
```

```c3
fn void handle(any value)
{
    if (try n = value.to(int))
    {
        io::printfn("an int: %d", n);
        return;
    }
    if (try s = value.to(String))
    {
        io::printfn("a string: %s", s);
        return;
    }
    io::printn("something else");
}
```

`.as()` is the one to use when you have already established the type — it carries a
`@require self.type == $Type` contract, so it is checked in safe builds and free in
release builds.

### Dispatching on type

```c3
fn void describe(any value)
{
    switch (value.type)
    {
        case int::typeid:
            io::printfn("int: %d", value.as(int));
        case double::typeid:
            io::printfn("double: %f", value.as(double));
        case String::typeid:
            io::printfn("string: %s", value.as(String));
        default:
            io::printfn("unknown type, %d bytes", value.type.size);
    }
}
```

Remember from [Ch. 5](05-types.md) that a *runtime* `typeid` only supports `.size`,
`.len`, `.inner`, `.kind`, `.parent` and `.names`. If you need `.name` or
`.members`, the type has to be statically known, which means doing the work in a
macro.

### `any` variadics

This is `any`'s main appearance in everyday code:

```c3
fn void log_all(String prefix, args...)
{
    foreach (arg : args)             // args is any[]
    {
        io::printfn("%s: %s", prefix, arg);
    }
}

log_all("debug", 42, "text", 3.14, some_struct);
```

`io::printf` is built on exactly this, which is why its format specifiers carry no
width information — each argument knows its own type. See
[Ch. 10](10-functions.md).

### Heterogeneous collections

```c3
import std::collections::anylist;

AnyList items;
items.init(mem);
defer items.free();

items.push(&an_int);
items.push(&a_string);

foreach (item : items)
{
    describe(item);
}
```

`AnyList` stores `any` values, so the elements must outlive the list. For a
container that *owns* mixed data, `std::collections::object` provides `Object`, a
tagged dynamic value (the JSON representation) that copies what it holds.

### Costs

- An indirection per access.
- No inlining across the dispatch.
- The referent's lifetime is your problem.

Use `any` where the type genuinely varies at runtime. Where it does not, generics
are both faster and safer.

## 20.2 Interfaces

An `interface` is a named set of method signatures. Any type that provides them can
be used through it.

```c3
interface Greeter
{
    fn String greet();
    fn void reset();
}
```

### Implementing one

Declare conformance in parentheses after the type name, and mark the implementing
methods `@dynamic`:

```c3
struct English (Greeter)
{
    int count;
}

fn String English.greet(&self) @dynamic
{
    self.count++;
    return "Hello";
}

fn void English.reset(&self) @dynamic
{
    self.count = 0;
}
```

```c3
struct French (Greeter) { int count; }

fn String French.greet(&self) @dynamic { self.count++; return "Bonjour"; }
fn void French.reset(&self) @dynamic { self.count = 0; }
```

Using them polymorphically:

```c3
fn void use(Greeter g)
{
    io::printn(g.greet());
}

English e;
French f;

use(&e);          // a pointer converts to the interface implicitly
use(&f);
```

An interface value is, like `any`, a pointer plus type information — so it borrows,
and the referent must outlive it.

`@dynamic` is what puts the method in the dispatch table. A method implementing an
interface requirement without it will not be found.

A type can implement several interfaces:

```c3
struct File (InStream, OutStream) { ... }
```

### Interfaces can extend interfaces

```c3
interface Distribution
{
    fn double mean();
}

interface ContinuousDistribution : Distribution
{
    fn double pdf(double x);
    fn double cdf(double x);
}
```

A `ContinuousDistribution` is also a `Distribution`.

### Optional methods

`@optional` marks a method that an implementer may omit:

```c3
interface Printable
{
    fn String to_constant_string() @optional;
    fn sz? to_format(Formatter* formatter) @optional;
}
```

Callers must check before using one:

```c3
$if $defined(value.to_format):
    return value.to_format(f);
$else
    return struct_to_format(value, f, false);
$endif
```

This is how `Printable` works: implement whichever of the two is convenient, or
neither and get the default field dump. It is a good pattern for an interface where
different implementers naturally support different subsets.

### Interface method restrictions

An interface method may not take a `&` parameter — `fn void foo(int& a);` is an
error (tightened in 0.8.7; it was previously accepted and silently passed by value).
Recursive interface declarations are also now detected rather than hanging the
compiler.

## 20.3 The standard library's interfaces

Worth knowing, because implementing them integrates your type with the language.

### `Printable`

```c3
interface Printable
{
    fn String to_constant_string() @optional;
    fn sz? to_format(Formatter* formatter) @optional;
}
```

```c3
struct Vec3 (Printable)
{
    float x;
    float y;
    float z;
}

fn sz? Vec3.to_format(&self, Formatter* f) @dynamic
{
    return f.printf("(%.2f, %.2f, %.2f)", self.x, self.y, self.z);
}
```

```c3
io::printfn("%s", v);          // (1.00, 2.00, 3.00)
```

Without it, the two printing paths disagree:

```c3
io::printn(v);                // { x: 1.000000, y: 2.000000 }  — macro, type known
io::printfn("%s", v);         // <struct type:..., addr:...>   — any, not introspectable
```

Implementing `Printable` makes both print `(1.00, 2.00, 3.00)`. That consistency is
the main reason to implement it, beyond controlling the format.

Note the standard library's own comment on the formatter: *it must not allocate*, or
it ceases to be usable in constrained environments. Write into the `Formatter`; do
not build a string and return it.

Note also the exact signature — `to_format` returns **`sz?`**, not `usz?`. The
compiler checks it against the interface and the error is explicit if you get it
wrong.

### `Allocator`

```c3
interface Allocator
{
    fn void*? acquire(sz size, AllocInitType init_type, sz alignment = 0);
    fn void*? resize(void* ptr, sz new_size, sz alignment = 0);
    fn void release(void* ptr, bool aligned);
}
```

Three methods and you have a custom allocator usable by every container and every
`allocator::`/`mem::` call:

```c3
typedef MyAllocator (Allocator) = ...;

fn void*? MyAllocator.acquire(&self, sz size, AllocInitType init, sz align) @dynamic { ... }
fn void*? MyAllocator.resize(&self, void* ptr, sz size, sz align) @dynamic { ... }
fn void MyAllocator.release(&self, void* ptr, bool aligned) @dynamic { ... }
```

```c3
MyAllocator a;
List{int} list;
list.init(&a);                 // works, with no knowledge of your allocator

mem::@scoped(&a)
{
    // every mem:: call in here, including in code you did not write
};
```

This is the most valuable interface in the library, and it is why C3 can redirect
allocation in third-party code. See [Ch. 14](14-memory-and-allocators.md).

### `InStream` and `OutStream`

```c3
interface InStream
{
    fn sz? read(char[] buffer);        // required
    fn char? read_byte();              // required
    fn void? close() @optional;
    fn long? cursor() @optional;
    fn void? seek(long offset, SeekOrigin whence = FROM_START) @optional;
    fn long len() @optional;
    fn long? size() @optional;
    fn long? available() @optional;
    fn long? write_to(OutStream out) @optional;
    fn void? pushback_byte() @optional;
}

interface OutStream
{
    fn sz? write(char[] bytes);        // required
    fn void? write_byte(char c);       // required
    fn void? close() @optional;
    fn void? flush() @optional;
    fn void? destroy() @optional;
    fn long? read_to(InStream in) @optional;
}
```

Only two methods of each are required; everything else is `@optional`. That is what
makes the interfaces practical to implement — a `ByteWriter` need not pretend to
support `seek`.

Implemented by `File`, `DString`, `ByteReader`, `ByteWriter`, the limit and buffered
wrappers, and sockets. Any function taking an `OutStream` works with all of them:

```c3
fn void? render(OutStream out, Node* node)
{
    io::fprintf(out, "<%s>", node.tag)!;
    foreach (child : node.children) render(out, child)!;
    io::fprintf(out, "</%s>", node.tag)!;
}
```

```c3
render(io::stdout(), tree)!;        // to the terminal

DString buf;
buf.tinit(4096);
render(&buf, tree)!;                 // to a string
```

One function, both destinations, no changes. There are also `InStream`/`OutStream`
helper structs embedding the interface via an `inline` member:

```c3
struct SomeReader { inline InStream stream; ... }
```

### `Logger`, `Random`, `Distribution`

`std::core::logging`, `std::math::random` and `std::math::distributions` each define
an interface so you can substitute implementations — a test logger, a seeded PRNG, a
different distribution — without the calling code knowing.

## 20.4 `interface` versus `inline` member

Both give you a form of "is-a". They differ in whether dispatch is dynamic:

```c3
// inline member: static composition, zero cost, no dispatch
struct Dog { inline Animal animal; String breed; }

fn void feed(Animal a) { }
feed(dog);                      // passes a COPY of the Animal part
```

```c3
// interface: dynamic dispatch, one copy of the calling code
struct Dog (Feedable) { String breed; }
fn void Dog.feed(&self) @dynamic { }

fn void feed_all(Feedable[] animals)
{
    foreach (a : animals) a.feed();     // calls the right one per element
}
```

| | `inline` member | `interface` |
|---|---|---|
| Dispatch | static | dynamic |
| Cost | zero | one indirect call |
| Conversion | to the member's type, by value | to a fat pointer |
| Multiple | one per struct, must be first | as many as you like |
| Heterogeneous collections | no | yes |
| Overriding | no | yes |

Rule of thumb: `inline` for "shares an implementation", `interface` for "shares a
contract".

## 20.5 Choosing

```
Type known at compile time, behaviour fixed       → plain function
Type varies, known at each call site              → generics  (Ch. 19)
Behaviour varies, contract is known               → interface
Type varies and you need the raw value            → any
Mixed-type arguments to one function              → args...  (any varargs)
Caller needs to supply code, not a type           → @body macro  (Ch. 15)
```

The order matters: prefer the earliest row that solves your problem. Generics cost
nothing at runtime; interfaces cost an indirection; `any` costs an indirection and
loses type safety; macros cost readability. Reach for the later rows when the earlier
ones genuinely cannot express what you need.

## 20.6 A complete example

Taking a plugin-shaped problem all the way through:

```c3
module app::plugins;

import std::io;
import std::collections::list;

interface Transform
{
    fn String name();
    fn String? apply(Allocator allocator, String input);
}

// ---- one implementation ----

struct Upper (Transform) { }

fn String Upper.name(&self) @dynamic => "upper";

fn String? Upper.apply(&self, Allocator allocator, String input) @dynamic
{
    return input.to_upper_copy(allocator);
}

// ---- another ----

struct Reverse (Transform) { }

fn String Reverse.name(&self) @dynamic => "reverse";

fn String? Reverse.apply(&self, Allocator allocator, String input) @dynamic
{
    char[] out = allocator::new_array(allocator, char, input.len);
    foreach (i, c : input) out[input.len - 1 - i] = c;
    return (String)out;
}

// ---- the pipeline neither knows nor cares ----

fn String? run_pipeline(Allocator allocator, Transform[] stages, String input)
{
    String current = input;
    foreach (stage : stages)
    {
        io::printfn("applying %s", stage.name());
        current = stage.apply(allocator, current)!;
    }
    return current;
}

fn void? main_demo()
{
    Upper up;
    Reverse rev;

    Transform[2] stages = { &up, &rev };

    @pool()
    {
        String result = run_pipeline(tmem, stages[..], "hello")!;
        io::printn(result);           // OLLEH
    };
}
```

Note the shape: each stage takes an `Allocator`, so the pipeline decides where the
intermediate strings live — here `tmem`, so the whole run is cleaned up by the
`@pool` with no frees at all. That combination of an interface for behaviour and an
allocator parameter for memory is the idiomatic C3 way to build a composable
subsystem.

---

Next: [C Interoperability](21-c-interop.md)
