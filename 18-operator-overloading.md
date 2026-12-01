# 18. Operator Overloading

C3 lets you give operators meaning for your own types, deliberately within narrow
limits. You cannot invent operators, change precedence, or overload everything. What
you can do is make a numeric type behave arithmetically, and make a container type
work with `[]`, `.len` and `foreach`.

## 18.1 Mechanism

An overload is an ordinary method with an `@operator(...)` attribute:

```c3
typedef Money = long;      // cents

fn Money Money.add(Money a, Money b) @operator(+)
{
    return (Money)((long)a + (long)b);
}

Money total = price.add(tax);     // the method, called directly
Money total = price + tax;        // the same thing
```

Both call forms work; the operator is sugar for the method.

Overloads can be macro methods as well as functions:

```c3
macro Type List.@item_at(&self, sz index) @operator([]) => self.entries[index];
```

## 18.2 The complete set

These are all the overloadable operators at 0.8.7, from the compiler's own table.

### Subscript and length

| Attribute | Operator | Signature shape |
|---|---|---|
| `@operator([])` | `x[i]` read | `fn Value Type.get(self, Index i)` |
| `@operator(&[])` | `&x[i]` | `fn Value* Type.get_ref(&self, Index i)` |
| `@operator([]=)` | `x[i] = v` | `fn void Type.set(&self, Index i, Value v)` |
| `@operator(len)` | `lengthof(x)`, `foreach` | `fn sz Type.len(self)` |

> **`@operator(len)` does not give you `x.len`.** It enables `lengthof(x)`,
> `foreach`/`foreach_r`, and calling the method as `x.len()` — but a bare `x.len`
> on a user-defined type is an error:
>
> ```
> error: A function name must be followed by '(' or preceded by '&'.
> ```
>
> `.len` as a property is for the built-in array, slice and string types only. In
> your own code, write `x.len()` or `lengthof(x)`.

### Unary

| Attribute | Operator |
|---|---|
| `@operator(-)` on a one-parameter method | unary minus |
| `@operator(~)` | bitwise not |

### Binary arithmetic and bitwise

| Attribute | Operator |
|---|---|
| `@operator(+)` | `+` |
| `@operator(-)` | `-` |
| `@operator(*)` | `*` |
| `@operator(/)` | `/` |
| `@operator(%)` | `%` |
| `@operator(&)` | `&` |
| `@operator(\|)` | `\|` |
| `@operator(^)` | `^` — **bitwise XOR** |
| `@operator(<<)` | `<<` |
| `@operator(>>)` | `>>` |

### Compound assignment

`@operator(+=)`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`.

These are independent of the binary forms — defining `+` does not give you `+=`. If
you want both, define both; the compound form can be more efficient because it can
mutate in place.

### Comparison

| Attribute | Gives you |
|---|---|
| `@operator(==)` | `==` **and** `!=` |
| `@operator(<)` | `<`, `<=`, `>`, `>=` |

Two deliberate design choices here:

- **`!=` cannot be overloaded separately.** It is always the negation of `==`. The
  `@operator(!=)` overload was removed in 0.8, which closes the C++ loophole where
  `a == b` and `!(a != b)` can disagree.
- **One comparison gives you four.** `@operator(<)` was added in 0.8 and the
  compiler derives the whole ordering from it.

```c3
fn bool Version.equals(self, Version other) @operator(==)
{
    return self.major == other.major && self.minor == other.minor;
}

fn bool Version.less(self, Version other) @operator(<)
{
    if (self.major != other.major) return self.major < other.major;
    return self.minor < other.minor;
}

// all six comparisons now work
if (v1 == v2) { }
if (v1 != v2) { }
if (v1 < v2) { }
if (v1 >= v2) { }
```

`Type::has_equals` and `Type::is_ordered` report whether these exist, which is how
generic containers decide whether to offer `index_of` and `contains`:

```c3
const ELEMENT_IS_EQUATABLE = types::is_equatable_type(Type);

fn sz? List.index_of(&self, Type t) @if (ELEMENT_IS_EQUATABLE) { ... }
```

## 18.3 Mixed-type operands

By default an overload applies when the left operand is your type. Two further
attributes handle the other cases:

| Attribute | Means |
|---|---|
| `@operator(op)` | left operand is this type |
| `@operator_r(op)` | **reversed** — this type is on the *right* |
| `@operator_s(op)` | **symmetric** — works either way |

From the standard library's complex numbers:

```c3
// Complex + real, and real + Complex — symmetric, because addition commutes
macro ComplexNumber ComplexNumber.add_real(self, Real r) @operator_s(+)
    => { .v = self.v + (Real[<2>]) { r, 0 } };

// real - Complex — reversed, because subtraction does not commute
macro ComplexNumber ComplexNumber.sub_real_inverse(self, Real r) @operator_r(-)
    => { .v = (Real[<2>]) { r, 0 } - self.v };

macro ComplexNumber ComplexNumber.scale(self, Real r) @operator_s(*)
    => { .v = self.v * r };

macro ComplexNumber ComplexNumber.div_real_inverse(ComplexNumber c, Real r) @operator_r(/)
    => ((ComplexNumber) { .r = r }).div(c);
```

The rule: use `@operator_s` when the operation commutes, `@operator_r` when it does
not and you need the reversed form separately. Only `+ - * / % & | ^ << >> == <`
may be reversed.

## 18.4 Containers: `[]`, `len` and `foreach`

Implementing the subscript family is what makes a custom container feel built in:

```c3
struct Grid
{
    int[] cells;
    usz width;
}

fn sz Grid.len(&self) @operator(len) => self.cells.len;
fn int Grid.get(&self, usz i) @operator([]) => self.cells[i];
fn int* Grid.get_ref(&self, usz i) @operator(&[]) => &self.cells[i];
fn void Grid.set(&self, usz i, int v) @operator([]=) { self.cells[i] = v; }
```

Now all of this works:

```c3
Grid g = ...;
usz n = g.len();                 // the method — NOT g.len
usz n = lengthof(g);             // or this
int x = g[5];
g[5] = 42;
g[5] += 1;
int* p = &g[5];

foreach (cell : g) { }           // needs len + []
foreach (&cell : g) { }          // needs len + &[]
foreach_r (cell : g) { }
```

This is how `List`, `HashMap`, `Deque`, `RingBuffer` and the rest integrate with the
language rather than sitting beside it.

> **Changed in 0.8.7 — read this if you are implementing a container.** A type that
> declares *any* of `[]`, `&[]`, `[]=` or `len` no longer falls back to its
> underlying type for the ones it lacks. Previously a typedef over a slice that
> declared only `[]` would silently use the slice's `len`; now `foreach`, indexing,
> `lengthof` and `.len` each require the specific overload they need, and the error
> message names the missing one.
>
> The practical rule: **implement the whole family, or none of it.** A plain typedef
> or constset that declares none of them still uses its underlying type as before.

Also fixed in 0.8.7: `b[^1] += 1` and `b[^1]++` on a type with `[]`/`[]=` overloads
were previously rejected, and `++`/`--`/compound assignment through those overloads
on an *optional* crashed the compiler.

### Indexing by something other than an integer

The index type is whatever your method takes, which is how maps work:

```c3
fn Value? HashMap.get(&map, Key key) @operator([])
fn bool HashMap.set(&map, Key key, Value value) @operator([]=)
fn Value* HashMap.get_or_create_ref(&map, Key key) @operator(&[])
```

```c3
HashMap{String, usz} counts;
counts["hello"] = 1;                      // []=
if (try n = counts["hello"]) { }          // [] — returns Value?, hence the try
```

Note that `HashMap`'s `[]` returns an **optional**, because the key may be absent.
That is why reading from a map needs `if (try ...)` or `??` rather than being a
plain subscript — and it is a good illustration of overloads composing with the rest
of the language rather than bypassing it.

## 18.5 The `^` trap

C3 has **no exponentiation operator**. `^` is bitwise XOR, as in C.

It is tempting to overload `^` to mean "to the power of", since it looks like the
BASIC/Fortran notation. The [math library example](examples/10-math-library.md) does
exactly this:

```c3
typedef Double = inline double;

fn Double Double.pow(Double base, double exp) @operator(^)
{
    return (Double)power::pow((double)base, exp);
}

Double x = (Double)2.0;
Double y = x ^ 3.0;        // 8.0 — works
```

It compiles and gives the right answer for that expression. **The problem is
precedence**, which an overload cannot change. C3's binary precedence, tightest
first, is:

| Level | Operators |
|---|---|
| multiplicative | `* / %` |
| shift | `<< >>` |
| bit | `^ \| &` |
| orelse | `?? ?:` |
| additive | `+ -` |
| relational | `< > <= >= == !=` |

So:

```c3
Double a = (Double)2.0;

Double r = a ^ 2.0 * 3.0;      // a ^ (2.0 * 3.0) = a^6, NOT (a^2)*3
Double s = a ^ 2.0 + 1.0;      // (a ^ 2.0) + 1.0   — this one is fine
```

In every language with a real power operator, `**` or `^` binds *tighter* than `*`,
and it is right-associative. C3's `^` binds *looser* than `*` and is
left-associative. A reader who knows maths notation will read `a ^ 2 * 3` as
`(a²)·3`; the compiler computes `a⁶`. There is no diagnostic.

**Recommendation**: use a method or a macro.

```c3
fn Double Double.pow(self, double exp) => (Double)power::pow((double)self, exp);

Double r = a.pow(2.0) * 3.0;        // unambiguous, and reads fine
```

If you keep the operator because the notation is worth it in your domain — and that
is a legitimate call for a maths-heavy codebase — then document the precedence
hazard loudly next to the overload, and parenthesise every use.

This generalises: an overload can give an operator new *meaning*, never new
*precedence* or *associativity*. Only overload an operator whose existing
precedence suits the operation.

### And note that C3's precedence is not C's

The table above contains deliberate departures from C that affect *all* code, not
just overloads. Three facts, all verified against the compiler:

**1. C3 refuses to guess where C is most error-prone.** Mixing different bitwise
operators, or a bitwise operator with a comparison, is a **compile error**:

```c3
int r = 1 | 2 ^ 3;              // error
int r = 1 & 2 | 3;              // error
bool b = flags & MASK == MASK;  // error
```

```
error: You need to add explicit parentheses to clarify precedence.
```

C's famous `a & b == c` wart therefore cannot bite you in C3.

**2. Bitwise and shift bind tighter than `+`/`-`, and this *is* silent.** `& ^ |`
share one level above additive; shifts are above that. C has both below additive.

| Expression | C3 | C |
|---|---|---|
| `1 + 2 ^ 3` | 2 — `1 + (2^3)` | 0 — `(1+2)^3` |
| `1 << 2 + 3` | 7 — `(1<<2) + 3` | 32 — `1 << (2+3)` |
| `8 >> 1 + 1` | 5 — `(8>>1) + 1` | 2 — `8 >> (1+1)` |

These compile without complaint and give different answers from C. When porting,
check expressions that mix shifting or masking with addition.

**3. `??` and `?:` bind tighter than `+`/`-`** (changed in 0.8), so `a ?? b + c` is
`(a ?? b) + c`.

Full table in [Appendix D](appendix-d-operators.md).

## 18.6 What you cannot overload

| Not overloadable | Why |
|---|---|
| `&&`, `\|\|` | short-circuit evaluation is control flow |
| `!` | derive it from a `bool` conversion |
| `!=` | always the negation of `==` (removed in 0.8) |
| `>`, `>=`, `<=` | derived from `@operator(<)` |
| `?:`, `??` | optional and null handling are language-level |
| `.` | member access |
| `=` | plain assignment |
| `()` | no call operator; no functors |
| `->`, `[]` slicing with ranges | not user-definable |
| new operators | the token set is fixed |
| precedence, associativity | fixed by the grammar |

The absence of a call operator is worth noting: there are no functors or
function objects in C3. Use a function pointer plus a context, or a `@body` macro —
see [Ch. 15](15-macros.md).

## 18.7 Printable, not an operator

For "how does this print", implement the `Printable` interface rather than looking
for a stream operator — C3 has no `<<` convention:

```c3
import std::io;

struct Vec3 (Printable)
{
    float x;
    float y;
    float z;
}

fn sz? Vec3.to_format(&self, Formatter* f) @dynamic
{
    return f.printf("(%f, %f, %f)", self.x, self.y, self.z);
}
```

```c3
Vec3 v = { 1.0, 2.0, 3.0 };
io::printfn("%s", v);          // (1.000000, 2.000000, 3.000000)
```

Without `Printable`, `%s` on a struct prints its type and address
(`<struct type:..., addr:...>`), **not** its fields — because `printf`'s arguments
arrive as `any` and a runtime `typeid` cannot be introspected. `io::printn(v)` does
give a field dump, because it is a macro and knows the type statically.

Implementing `Printable` makes both paths print the same thing, which is the main
reason to bother. See [Ch. 7](07-strings.md) and
[Ch. 20](20-interfaces-and-any.md).

## 18.8 Guidance

Operator overloading is at its best when the operator already means what you want:

**Good uses:**

- Vectors, matrices, quaternions, complex numbers — `+ - * /` mean exactly what
  everyone expects.
- Fixed-point and unit types — `Money + Money`, `Meters * 2`.
- Containers — `[]`, `len`, `&[]`, `[]=`, so `foreach` works.
- Value equality and ordering — `==` and `<`, so sorting and `contains` work.
- Big integers.

**Bad uses:**

- Any operator whose conventional precedence is wrong for the operation — `^` for
  exponentiation being the canonical example.
- Operators that allocate, fail, or do I/O. `a + b` should not be able to return a
  fault or take a lock; a reader will not expect it.
- Operators chosen for terseness rather than meaning — `|` for "pipe into",
  `>>` for "send to".
- `==` that is not reflexive, symmetric and transitive, or `<` that is not a total
  order. Sorting and hashing will misbehave in ways that look like compiler bugs.

The test to apply: *would a reader who has never seen this type guess correctly what
the operator does, and in what order?* If not, write a named method. A method name
is three more keystrokes and removes all doubt.

---

Next: [Generics](19-generics.md)
