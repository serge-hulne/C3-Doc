# 8. Structs, Unions, Enums and Bitstructs

## 8.1 Structs

```c3
struct Person
{
    String name;
    int age;
}
```

No `typedef`, no trailing semicolon, and `Person` is a usable type immediately.
Declaration order within a module does not matter, so a struct may refer to a type
declared further down the file or in another file of the same module.

### Initialisation

```c3
Person a;                                        // all fields zeroed
Person b = { "Ash", 15 };                        // positional
Person c = { .name = "Padma", .age = 40 };       // designated — preferred
Person d = { .name = "Daniel" };                 // age is 0
```

Designated initialisers are the form to use: they survive field reordering and they
document themselves. Any field you omit is zero, never indeterminate.

Compound literals need the type when the target type is not already known:

```c3
people.push({ .name = "Ash", .age = 15 });       // inferred from push's parameter
Person p = (Person){ .name = "Ash", .age = 15 }; // explicit
```

### Nested and anonymous members

```c3
struct Rect
{
    struct Point
    {
        int x;
        int y;
    } origin;

    struct              // anonymous — fields are accessed directly
    {
        int w;
        int h;
    }
}

Rect r;
r.origin.x = 1;
r.w = 100;              // anonymous member, no name needed
```

### `inline` members — composition without inheritance

Marking a member `inline` makes the enclosing struct usable wherever the member's
type is expected, and makes the member's fields and methods reachable directly:

```c3
struct Animal
{
    String name;
    int age;
}

struct Dog
{
    inline Animal animal;
    String breed;
}

Dog d = { .animal = { "Rex", 3 }, .breed = "Collie" };

io::printn(d.name);            // reaches through to d.animal.name
d.speak();                     // an Animal method works on a Dog

fn void feed(Animal a) { }
feed(d);                       // implicit conversion to the inline member
```

This gives you single, static composition — the useful 90% of inheritance without a
vtable or a type hierarchy. The standard library uses it heavily: `DString`
implements `OutStream` this way, and `List` iterators embed their parent.

Three limits worth knowing:

- **The `inline` member must be the first member**, and there can be only one. The
  compiler says so plainly: *"Only the first element may be 'inline', did you order
  your fields wrong?"*
- Only `struct`s may have `inline` members — not unions, and (since 0.8) not enums.
- There is no dynamic dispatch. `feed(d)` passes a copy of the `Animal` part; it
  does not virtually call a `Dog` override. For dispatch, use an `interface` — see
  [Ch. 20](20-interfaces-and-any.md).

Because the `inline` member is first, it is at offset 0, which is why the implicit
conversion is free — the `Dog*` and the `Animal*` are the same address.

`Type::is_substruct` tells you at compile time whether a type has an `inline`
member.

### Layout control

```c3
struct Packed @packed            // no padding at all
{
    char tag;
    int value;                   // offset 1, not 4
}

struct Aligned @align(64)        // whole struct on a 64-byte boundary
{
    int counter;
}

struct Fields
{
    char a;
    int b @align(8);             // per-member alignment
}

struct Tight @nopadding          // error if padding WOULD be needed
{
    int a;
    int b;
}
```

`@packed` removes padding, `@nopadding` *asserts* there is none and fails the build
if there is — which is what you want for a struct that mirrors a wire format, since
it catches the problem at compile time rather than producing silently wrong bytes.

`@overlap` permits members to overlap; `@compact` is a size optimisation hint.

Query the result:

```c3
Person::size
Person::alignment
Person::members           // compile-time member descriptors
```

### Methods

Methods are free functions whose first parameter is the receiver. They are not
declared inside the struct:

```c3
struct Point
{
    int x;
    int y;
}

fn int Point.manhattan(Point* self)
{
    return self.x + self.y;
}

fn void Point.translate(Point* self, int dx, int dy)
{
    self.x += dx;
    self.y += dy;
}

Point p = { 3, 4 };
int d = p.manhattan();         // self is &p — taken automatically
p.translate(1, 1);
```

The receiver may be by value or by pointer, and `&self` is shorthand for a pointer
receiver:

```c3
fn int Point.sum(self) => self.x + self.y;           // by value — a copy
fn void Point.reset(&self) { self.x = 0; self.y = 0; }  // by pointer — mutates
```

Use `&self` when you mutate or when the struct is large; `self` by value for small
read-only receivers.

Because methods are free functions, you can add them to *any* type, including
built-in ones and types from other modules:

```c3
fn bool int.is_even(self) => self % 2 == 0;

if (42.is_even()) { }
```

This is extension methods, and it is how `String` gets its large method surface
without `String` being a class. A method declared in your module is visible wherever
your module is imported.

Full detail in [Ch. 10](10-functions.md).

## 8.2 Unions

```c3
union Value
{
    int i;
    float f;
    char[4] bytes;
}

Value v;
v.i = 0x3F800000;
io::printfn("%f", v.f);        // 1.0 — type punning, as in C
```

Same semantics as C: all members share storage, size is the largest member, and
reading a member you did not write reinterprets the bytes.

Unions are untagged. For a tagged union, pair one with an enum:

```c3
enum ValueKind { INT, FLOAT, STRING }

struct TaggedValue
{
    ValueKind kind;
    union
    {
        int i;
        double f;
        String s;
    }
}

fn void print_value(TaggedValue* v)
{
    switch (v.kind)
    {
        case INT:    io::printfn("%d", v.i);
        case FLOAT:  io::printfn("%f", v.f);
        case STRING: io::printn(v.s);
    }
}
```

The anonymous union means no extra level of field access. The compiler does not
check that `kind` matches the member you read — that is the part you have to get
right, and a good reason to confine access behind accessor functions.

## 8.3 Enums

```c3
enum Colour
{
    RED,
    GREEN,
    BLUE
}

Colour c = RED;               // unqualified, inside the declaring module
Colour c = Colour.RED;        // always valid
```

Enums are distinct types, not integer aliases.

### Ordinals and conversion

```c3
Colour c = GREEN;

int i = c.ordinal;            // 1 — explicit
int i = c;                    // error: no implicit conversion in arithmetic

int[3] counts;
counts[c] = 5;                // OK — enums DO convert implicitly as an index
```

> **Changed in 0.8**: enums no longer support `+` and `-` directly; use `.ordinal`.
> They gained implicit conversion to their ordinal when used as an array index, and
> `++`/`--` now step through the values with wrap-around. Enums can no longer
> declare themselves `inline`.

```c3
Colour c = RED;
c++;                          // GREEN
c++;                          // BLUE
c++;                          // RED again — wraps
```

### Explicit backing type and values

```c3
enum Status : int
{
    OK = 200,
    NOT_FOUND = 404,
    ERROR = 500
}

enum Small : char { A, B, C }      // one byte
```

### Associated values

This is the feature with no C equivalent, and it replaces the parallel
array-of-strings that every C codebase has:

```c3
enum Status : (String label, int code, bool retryable)
{
    OK          { "fine",      200, false },
    NOT_FOUND   { "missing",   404, false },
    RATE_LIMIT  { "slow down", 429, true  },
    SERVER_ERROR{ "broken",    500, true  }
}

fn void report(Status s)
{
    io::printfn("%d %s", s.code, s.label);
    if (s.retryable) retry();
}
```

The values are stored in a compiler-generated table, looked up by ordinal. One
declaration keeps the name, the code and the message together, so they cannot drift
apart.

```c3
// C equivalent — three things to keep in sync
typedef enum { OK, NOT_FOUND, RATE_LIMIT } Status;
static const char *labels[] = { "fine", "missing", "slow down" };
static const int codes[] = { 200, 404, 429 };
```

Associated values are read-only. Assigning to one (`s.code = 3`) is an error.

### Enum properties

```c3
Status::len                   // 4 — number of values
Status::values                // all the values
Status::names                 // their names as String[]
Status::from_ordinal(2)       // RATE_LIMIT
Status::members               // compile-time descriptors
s.ordinal                     // this value's index
```

> **Changed in 0.8**: `Enum.associated` became `Enum::members`, `Enum.elements`
> became `Enum::len`, and `Enum.lookup` was removed.

### Iterating

```c3
foreach (s : Status::values)
{
    io::printfn("%s = %d", s.label, s.code);
}
```

### Enum-keyed containers

```c3
import std::collections::enummap;
import std::collections::enumset;

EnumMap{Colour, int} counts;      // one slot per enum value, no hashing
counts[RED] = 10;

EnumSet{Colour} selected;         // a bitset
selected.add(RED);
if (selected.has(RED)) { }
```

`EnumMap` is an array indexed by ordinal, so lookup is a single load — strictly
better than a hash map when the key is an enum.

### Exhaustiveness

A `switch` over an enum that covers every value needs no `default`:

```c3
fn String describe(Colour c)
{
    switch (c)
    {
        case RED:   return "warm";
        case GREEN: return "natural";
        case BLUE:  return "cool";
    }
}
```

Add a fourth colour and this stops compiling, which is the point. The compiler's
exhaustiveness check was tightened in 0.8.7: an enum switch with a non-constant
`case` is no longer counted toward exhaustiveness.

## 8.4 Bitstructs

A bitstruct maps named fields onto explicit bit ranges of a backing integer. It is
the replacement for C bitfields, and unlike C bitfields the layout is specified
rather than implementation-defined.

```c3
bitstruct Flags : char
{
    bool visible    : 0;
    bool enabled    : 1;
    char priority   : 2..4;      // 3 bits, values 0-7
    char reserved   : 5..7;
}

Flags f;
f.visible = true;
f.priority = 5;

char raw = (char)f;              // the underlying byte
Flags g = (Flags)raw;            // and back
```

Bit ranges use `..` and are inclusive, consistent with slicing. A single bit is one
number.

This is exactly what you want for hardware registers and binary formats:

```c3
bitstruct OpLuma : ushort @align(1)
{
    char tag                   : 6..7;
    char diff_green            : 0..5;
    char diff_red_minus_green  : 12..15;
    char diff_blue_minus_green : 8..11;
}
```

### Endianness

```c3
bitstruct Header : uint @bigendian
{
    uint version : 0..7;
    uint length  : 8..31;
}
```

`@bigendian` and `@littleendian` fix the byte order of the backing integer
regardless of the host, which makes a bitstruct a complete description of a wire
format — parse by casting the bytes, with no manual byte swapping.

### Backing types

The backing type may be any integer, or a `char[]` for structures wider than 128
bits:

```c3
bitstruct Wide : char[16]
{
    uint a : 0..31;
    uint b : 32..63;
}
```

### Conversions and properties

```c3
Flags::size              // 1
Flags::members           // field descriptors
```

Bitstructs do not implicitly convert to anything. Casting to the underlying integer
or `char[]` is explicit, which is the right default since the operation is a
reinterpretation.

## 8.5 `constset`

A `constset` declares a named group of constants that share a type, giving them a
namespace without the exhaustiveness and ordinal machinery of an enum.

```c3
constset CompileFlags
{
    <* Enable POSIX Extended Regular Expression syntax. *>
    EXTENDED    = 1 << 0,

    <* Perform case-insensitive matching. *>
    IGNORE_CASE = 1 << 1,

    <* Newline-sensitive matching. *>
    NEWLINE     = 1 << 2,
}
```

With an explicit type, and `inline` so the values are usable as the underlying type
directly:

```c3
constset Ansi : inline String
{
    RESET     = "\e[0m",
    BOLD      = "\e[1m",
    RED       = "\e[31m",
    GREEN     = "\e[32m",
}

io::printfn("%sdanger%s", Ansi.RED, Ansi.RESET);
```

Use a `constset` rather than an `enum` when:

- the values are flags to be OR-ed together (an enum's values are a closed set of
  alternatives, flags are not),
- the values are strings or other non-ordinal data,
- you do not want exhaustiveness checking or ordinals.

Use an `enum` when the values are genuinely a closed set of alternatives and you
want the `switch` exhaustiveness check.

> `constdef` is an accepted older spelling of `constset`. The standard library uses
> `constset` throughout at 0.8.7.

## 8.6 Choosing between them

| You have | Use |
|---|---|
| A record of named fields | `struct` |
| Fields sharing storage, type-punned | `union` |
| A tagged variant | `struct` with an `enum` tag and an anonymous `union` |
| A closed set of alternatives | `enum` |
| A closed set with extra data per value | `enum` with associated values |
| Bit flags to combine | `constset` of powers of two |
| Named string or non-ordinal constants | `constset` |
| Named bit ranges of an integer | `bitstruct` |
| Composition / "is-a" without dispatch | `struct` with an `inline` member |
| Composition / "is-a" with dispatch | `interface` |

---

Next: [`typedef` and `alias`](09-typedef-and-alias.md)
