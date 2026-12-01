# 10. Functions and Methods

## 10.1 Declaring a function

```c3
fn int add(int a, int b)
{
    return a + b;
}
```

`fn`, then the return type, then the name, then the parameters. The keyword first is
what makes C3's grammar unambiguous — the parser knows a declaration is coming
before it has to interpret anything else.

```c3
fn void greet() { }            // no parameters — empty, not (void)
```

> **Different from C**: write `()` for no parameters, never `(void)`. `void` is not
> a parameter type in C3.

### Expression bodies

A function whose body is a single expression can use `=>`:

```c3
fn int double_it(int x) => x * 2;
fn bool is_empty(String s) => s.len == 0;
fn String name(Person* p) => p.name;
```

This is not a different kind of function — just shorter syntax for
`{ return expr; }`. The standard library uses it constantly for accessors and
one-liners, and so should you; it keeps the signal-to-brace ratio high.

### Visibility

Visibility is an attribute, not a storage class:

```c3
fn void public_fn() { }           // default: visible to anyone importing the module
fn void module_fn() @private { }  // visible within this module only
fn void file_fn() @local { }      // visible within this file only
```

| Attribute | Scope |
|---|---|
| (none) | the module, and anyone who imports it |
| `@private` | the declaring module |
| `@local` | the declaring file |

C's `static` maps to `@local`, and C's "declared in a .c file with no header entry"
maps to `@private`.

## 10.2 Parameters

### Default values

```c3
fn void connect(String host, int port = 8080, bool secure = false)
{
    // ...
}

connect("example.com");
connect("example.com", 443);
connect("example.com", 443, true);
```

Defaults must come after all non-default parameters.

### Named arguments

```c3
connect("example.com", secure: true);               // skip port, keep its default
connect(host: "example.com", port: 443);
connect(port: 443, host: "example.com");            // order does not matter
```

Named arguments make calls with several booleans or numbers readable without
inventing an options struct. They combine with defaults, which is the main reason
both exist:

```c3
// instead of connect("host", 8080, false, false, true, 30)
connect("host", secure: true, timeout: 30);
```

### `@noinit` and `@mustinit`

```c3
fn void fill(char[] buf) { }

char[4096] buffer @noinit;      // skip zeroing this
fill(buffer[..]);
```

`@mustinit` on a *type* does the opposite — it forces the type to be
zero-initialised and rejects `@noinit` declarations of it. The standard library uses
it on contexts that are unsafe when uninitialised, like the SHA-3 hash state.

### In/out annotations

A parameter can be annotated in the doc comment to say how it is used:

```c3
<*
 @param [&in] src : "read from, not modified"
 @param [&out] dst : "written to, previous contents ignored"
 @param [&inout] accumulator : "read and written"
*>
fn void transform(char[] src, char[] dst, Stats* accumulator) { }
```

These are checked. Writing through an `[&in]` parameter, or reading an `[&out]` one,
is an error — including indirectly through a `foreach (&p : s)` loop variable or a
dereferenced pointer-to-array, both of which 0.8.7 tightened. `[&drop]` marks a
parameter whose referent is consumed (freed) by the call.

See [Ch. 17](17-contracts.md).

## 10.3 Variadic functions

C3 has three distinct kinds, and they are not interchangeable.

### Typed varargs — `Type...`

All arguments must be the same type, and arrive as a slice:

```c3
fn int sum(int... values)
{
    int total;
    foreach (v : values) total += v;      // values is an int[]
    return total;
}

sum(1, 2, 3, 4);
sum();                                     // empty slice
```

This is type-safe and has no runtime type information. It is the right default.

A slice can be splatted into a typed vararg call with `...`:

```c3
int[] data = { 1, 2, 3 };
int total = sum(...data);
```

Parameters may follow the varargs, as long as callers supply them by name:

```c3
fn Path? Path.append(self, Allocator allocator, String... parts, String extension = "")

p.append(mem, "src", "main", extension: "c3");
```

### `any` varargs — `args...`

Untyped name, no element type: each argument becomes an `any`, carrying its own
`typeid`:

```c3
fn void log_all(String prefix, args...)
{
    foreach (arg : args)                   // args is any[]
    {
        io::printfn("%s: type size %d", prefix, arg.type.size);
    }
}

log_all("debug", 42, "text", 3.14);
```

This is how `io::printf` works, and why its format specifiers need no width
information — each argument knows its own type. The cost is an indirection per
argument.

### Raw C varargs — `...`

Only valid on `extern` functions, and maps to the platform C ABI:

```c3
extern fn CInt printf(ZString format, ...);
```

You cannot write a C3 function with raw varargs and read them; this form exists
purely so you can *declare* C functions like `printf` and `ioctl`. See
[Ch. 21](21-c-interop.md).

### Compile-time varargs — `$vaarg`

Inside a macro, arguments can be inspected and manipulated at compile time:

```c3
macro void print_each(...)
{
    $for var $i = 0; $i < $vaarg.len; $i++:
        io::printn($vaarg[$i]);
    $endfor
}
```

> **Changed in 0.8**: `$vacount` was replaced by `$vaarg.len`, `$vasplat` by
> `...$vaarg`, and `$vaconst`, `$vaexpr` and `$vatype` were removed. `$vaarg` now
> behaves as the old `$vaexpr` did.

See [Ch. 15](15-macros.md).

## 10.4 Methods

A method is a function whose first parameter is the receiver, declared with the type
name before the method name:

```c3
struct Counter
{
    int count;
}

fn void Counter.increment(Counter* self)
{
    self.count++;
}

fn int Counter.get(Counter* self) => self.count;

Counter c;
c.increment();                 // &c is passed automatically
int n = c.get();
```

### `self` shorthand

```c3
fn int Point.sum(self) => self.x + self.y;          // by value — Point
fn void Point.reset(&self) { self.x = 0; }          // by pointer — Point*
```

`self` and `&self` let you omit the type. Use `&self` when you mutate the receiver
or when it is large enough that copying matters; `self` by value for small read-only
receivers. The standard library uses `&self` for anything that owns a buffer and
`self` for value types like `Path`.

A default value on the self parameter is not allowed — `fn void Foo.bar(&self = null)`
is an error (tightened in 0.8.7).

### Methods on any type

Methods are not members, so you can add them to anything, including primitives and
types from other modules:

```c3
fn bool int.is_even(self) => self % 2 == 0;
fn String bool.to_yes_no(self) => self ? "yes" : "no";

if (count.is_even()) { }
io::printn(flag.to_yes_no());
```

This is how `String` has fifty-odd methods without being a class, and how you extend
a library type without wrapping it. The method is visible wherever your module is
imported.

> Method names must start lowercase, like any function. `fn int Foo.Bar()` is an
> error: *"A function name must start with lower case, as names starting with upper
> case are reserved for types."*

### Methods and `inline` members

A method on an `inline` member's type is reachable on the outer type:

```c3
struct Base { int x; }
fn int Base.get(&self) => self.x;

struct Derived { inline Base base; int y; }

Derived d;
int n = d.get();               // resolves through the inline member
```

## 10.5 Function pointers and lambdas

### Function pointer types

```c3
alias Comparator = fn int(int, int);
alias Callback = fn void(String);

fn int ascending(int a, int b) => a - b;

Comparator cmp = &ascending;
int r = cmp(3, 5);
```

The type is written `fn ReturnType(ParamTypes)` — the same `fn`-first shape as a
declaration, with the name removed. This reads considerably better than C's
`int (*cmp)(int, int)`.

Calling an *optional* function pointer works too:

```c3
Comparator? maybe = &ascending;
int r = maybe(3, 5)!;          // fixed in 0.8.7; previously rejected
```

### Lambdas

An anonymous function expression:

```c3
Comparator cmp = fn int(int a, int b) => b - a;      // descending

sort::quicksort(values, fn int(int* a, int* b) => *a - *b);
```

Lambdas with a block body:

```c3
Callback c = fn void(String s)
{
    io::printn(s);
    log::info(s);
};
```

> **Important**: C3 lambdas do **not** capture. They are plain function pointers,
> not closures — there is no environment, no allocation, and no hidden lifetime.
> Anything a lambda needs must come in as a parameter.

This is why callback-taking standard library functions have a `context` parameter:

```c3
alias ElementTest = fn bool(Type* type, any context);

fn sz List.remove_using_test(&self, ElementTest filter, any context);
```

The `any context` is the manual closure. Pass a pointer to whatever state the
callback needs:

```c3
struct Threshold { int min; }

fn bool below(int* value, any context)
{
    Threshold* t = (Threshold*)context.ptr;
    return *value < t.min;
}

Threshold t = { .min = 10 };
list.remove_using_test(&below, &t);
```

If you want real capture, use a macro with a `@body` parameter instead — that gets
you the caller's scope for free. See [Ch. 15](15-macros.md).

## 10.6 Useful function attributes

| Attribute | Effect |
|---|---|
| `@inline` | hint to inline at call sites |
| `@noinline` | never inline |
| `@noreturn` | does not return; only valid on `void` functions |
| `@pure` | no side effects — enables more optimisation |
| `@nodiscard` | caller must use the return value |
| `@maydiscard` | caller may ignore it (suppresses a warning) |
| `@local`, `@private` | visibility |
| `@export` | include in a library's public ABI |
| `@extern` / `@cname("x")` | C linkage name |
| `@deprecated("use y")` | warn on use |
| `@inline` on a *call* | inline this one call |
| `@if(cond)` | conditionally compile the declaration |
| `@test`, `@benchmark` | test / benchmark function |
| `@init(n)`, `@finalizer` | run before `main` / at exit, priority `n` |
| `@naked` | no prologue/epilogue; for `asm` |
| `@format(n)` | argument `n` is a format string — enables checking |
| `@tag("k", v)` | attach user metadata, readable by reflection |

```c3
fn void fatal(String msg) @noreturn
{
    io::eprintn(msg);
    libc::exit(1);
}

fn void* allocate(usz n) @nodiscard { ... }

fn void setup() @init(100) { }     // runs before main
```

`@nodiscard` is worth using on anything returning an allocation or an optional — it
turns "I forgot to check" into a compile error.

`@init`'s priority must be between 1 and 65535, and lower runs earlier; omitting it
is the same as the maximum, i.e. last. The standard library uses `@init(1)` for
things that must exist before anything else (the implicit temp allocator) and
`@init(101)` for the signal handlers that install the backtrace printer.

An attribute can also be applied per-call:

```c3
result = compute(x) @inline;       // inline this specific call
```

### Defining your own attributes

`attrmacro` names a reusable bundle of attributes:

```c3
attrmacro @MathLibc(name) = @cname(name), @link(env::POSIX, "m");

extern fn double sqrt(double x) @MathLibc("sqrt");
```

```c3
attrmacro @Json(key) = @tag("json", key);
attrmacro @JsonOmitEmpty = @tag("json_omit_empty", true);

struct Config
{
    String host @Json("hostname");
    int port @Json("port") @JsonOmitEmpty;
}
```

The second example is how the standard library's JSON marshaller gets field names:
the attribute attaches a tag, and the marshaller reads tags via reflection. That is
a complete, allocation-free annotation system in three lines.

> `attrdef` is the older spelling of `attrmacro`.

## 10.7 Entry points

```c3
fn void main() { }
fn int  main() { }
fn void main(String[] args) { }
fn int  main(String[] args) { }
fn int  main(CInt argc, char** argv) { }     // int return required here
```

On Windows, `@winmain` selects the GUI entry point:

```c3
fn int main(...) @winmain { }
```

`main` may not return an optional. If you want `!` propagation at the top level,
put it one level down:

```c3
fn void? run()
{
    File f = file::open("config", "r")!;
    defer (void)f.close();
    // ...
}

fn int main()
{
    if (catch err = run())
    {
        io::eprintfn("error: %s", err);
        return 1;
    }
    return 0;
}
```

This is the idiomatic top-level shape, and it is worth adopting from the start — it
keeps every other function free to use `!`.

`--no-entry` builds without a `main` at all, for libraries and freestanding targets.

---

Next: [Statements and Control Flow](11-statements.md)
