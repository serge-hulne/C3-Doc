# 9. `typedef` and `alias`

C3 splits what C's `typedef` does into two keywords, because C's `typedef` conflates
two genuinely different operations:

| Keyword | Creates | Type-checks as |
|---|---|---|
| `alias` | a second **name** for an existing thing | identical to the original |
| `typedef` | a **new, distinct type** over an existing one | incompatible with the original |

> **Changed in 0.8** — and this is the rename most likely to break old code you find
> online:
>
> | Before 0.7 | 0.8.7 |
> |---|---|
> | `def Foo = int;` | `alias Foo = int;` |
> | `distinct Foo = int;` | `typedef Foo = int;` |
>
> Neither `def` nor `distinct` is accepted any more. Note the trap: C3's `typedef`
> does **not** mean what C's `typedef` means. C's `typedef` is C3's `alias`.

---

## 9.1 `alias` — a second name

```c3
alias Index = usz;
alias Callback = fn void(int);
alias IntList = List{int};

Index i = 5;
usz   j = i;              // fine: Index IS usz
```

An alias is transparent. There is no new type, no conversion, and no way to
distinguish an `Index` from a `usz` — which is sometimes exactly what you want and
sometimes the bug you were trying to prevent.

`alias` works on more than types. It can name any declaration:

```c3
// a type
alias Scores = HashMap{String, int};

// a function type
alias ElementPredicate = fn bool(Type* type);

// a module path, to shorten it
alias fs = std::io::file;

// a global variable
alias mem = thread_allocator;          // this is how std::core defines `mem`
alias tmem = current_temp;

// a constant, including a generic instantiation
alias I = complex::IMAGINARY{double};
```

The most useful everyday case is naming a generic instantiation so you do not repeat
the braces:

```c3
alias StringList = List{String};
alias WordCounts = HashMap{String, usz};

StringList words;
WordCounts counts;
```

### Aliasing a module path

```c3
import std::collections::list;
alias ll = std::collections::list;
```

Useful when two imported modules would otherwise collide, or when a path is long
enough to hurt readability.

## 9.2 `typedef` — a new distinct type

```c3
typedef UserId = int;
typedef OrderId = int;

UserId u = (UserId)5;      // explicit cast required
OrderId o = u;             // error: UserId is not OrderId
int raw = (int)u;          // explicit cast back
```

The point is the error on the third line. Both are integers at runtime — same size,
same representation, zero overhead — but the compiler will not let you mix them.
This is the type-safety tool for the "I passed the wrong `int`" class of bug:

```c3
// C: nothing stops this
void transfer(int from_account, int to_account, int amount);
transfer(amount, from, to);     // compiles, ruins someone's day

// C3: it does not compile
typedef AccountId = int;
typedef Cents = long;
fn void transfer(AccountId from, AccountId to, Cents amount);
```

### `inline` — opting back into implicit conversion

```c3
typedef Meters = inline double;

Meters m = (Meters)5.0;
double d = m;              // OK — inline allows the implicit conversion downward
Meters back = d;           // still an error — the other direction stays explicit
```

`inline` makes the conversion *to* the underlying type implicit while keeping the
conversion *from* it explicit. That is usually the right balance for a unit type:
you can pass a `Meters` to `math::sqrt`, but a bare `double` cannot silently become
a `Meters`.

The standard library's `String` is defined exactly this way:

```c3
typedef String @constinit @weak = inline char[];
```

so a `String` can be used wherever a `char[]` is wanted, while a `char[]` needs an
explicit `(String)` cast.

### Methods on a typedef

A distinct type gets its own method namespace, which is the main reason to create
one:

```c3
typedef Celsius = inline double;
typedef Fahrenheit = inline double;

fn Fahrenheit Celsius.to_fahrenheit(self)
{
    return (Fahrenheit)((double)self * 9.0 / 5.0 + 32.0);
}

Celsius c = (Celsius)100.0;
Fahrenheit f = c.to_fahrenheit();     // 212.0
```

You cannot add a method to `double` that only applies to temperatures. You can add
one to `Celsius`.

### Struct-like behaviour

> **Changed in 0.8**: distinct types now default to being "struct-like", and the
> `@structlike` attribute was removed. A `typedef` over a struct inherits the
> original's members by default.

```c3
struct Vec { float x; float y; }
typedef Position = Vec;

Position p;
p.x = 1.0;                 // members are available
```

### Operator overloading

A `typedef` is the normal way to attach operators to a built-in type, since you
cannot overload operators on `double` itself:

```c3
typedef Money = long;      // cents

fn Money Money.add(Money a, Money b) @operator(+) => (Money)((long)a + (long)b);
fn Money Money.sub(Money a, Money b) @operator(-) => (Money)((long)a - (long)b);
```

See [Ch. 18](18-operator-overloading.md), which also explains why using
`@operator(^)` to fake exponentiation — as the [math library
example](examples/10-math-library.md) does — has a precedence problem.

### Conversion rules

From the compiler's cast rules, for a distinct type:

1. A *constant* implicitly converts if it would convert to the underlying type.
2. An `inline` distinct type implicitly converts to its underlying type.
3. Everything else is explicit.

Rule 1 is why literals are convenient:

```c3
typedef Count = int;
Count c = 5;               // OK — constant
int i = 5;
Count d = i;               // error — runtime value needs a cast
```

### Generic typedefs

A `typedef` can take type parameters, which is how the standard library builds
specialised wrappers:

```c3
typedef NonNull <Type> = inline Type*;
typedef Nullable <Type> = Type*;

typedef PriorityQueue <Type> = inline PrivatePriorityQueue{Type, false};
typedef PriorityQueueMax <Type> = inline PrivatePriorityQueue{Type, true};
```

The last pair is a nice pattern: one implementation parameterised by a compile-time
`bool`, exposed as two named types with no runtime branch.

### Implementing an interface

A `typedef` can declare interface conformance in parentheses:

```c3
typedef LibcAllocator (Allocator) = uptr;
typedef DString (OutStream) = DStringOpaque*;
typedef EnumSet (Printable) = EnumSetType;
```

This is how the standard library gives an opaque handle a behaviour contract. See
[Ch. 20](20-interfaces-and-any.md).

## 9.3 Which to use

```
alias   — "I want a shorter name for this"
typedef — "I want the compiler to stop me mixing these up"
```

| Situation | Use |
|---|---|
| Shortening `HashMap{String, List{int}}` | `alias` |
| Naming a function pointer type | `alias` |
| Shortening a module path | `alias` |
| Distinguishing `UserId` from `OrderId` | `typedef` |
| Units — metres, seconds, cents | `typedef ... = inline T` |
| Attaching methods to a primitive | `typedef` |
| Attaching operators to a primitive | `typedef` |
| Giving an opaque handle an interface | `typedef ... (Interface)` |
| Translating a C `typedef` | `alias` |

The last row is worth repeating because it is the one people get wrong: when porting
C, `typedef uint32_t Handle;` becomes `alias Handle = uint;`, not
`typedef Handle = uint;`. Using `typedef` there will produce a cascade of cast
errors that look like compiler bugs and are not.

---

Next: [Functions and Methods](10-functions.md)
