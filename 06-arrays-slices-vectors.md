# 6. Arrays, Slices and Vectors

C3 has four related things where C has one. Keeping them straight is the single
most useful piece of C3 knowledge, so this chapter starts with the summary and then
explains each.

| Written | Name | Is | Owns data? | Knows length? |
|---|---|---|---|---|
| `int[4]` | fixed array | a value, 4 ints inline | yes | yes, in the type |
| `int[]` | slice | a pointer + a length | no | yes, at runtime |
| `int*` | pointer | an address | no | **no** |
| `int[<4>]` | vector | 4 ints in a SIMD register | yes | yes, in the type |

The mental model to carry:

```
int[4]    the data itself
int[]     a view onto data someone else owns
int*      an address with no length — the unsafe one
int[<4>]  the data, in a form the CPU can operate on in parallel
```

---

## 6.1 Fixed-size arrays

### Declaring

```c3
int[4] values = { 10, 20, 30, 40 };
int[4] zeroed;                        // all zeros — no uninitialised arrays
int[*] inferred = { 1, 2, 3 };        // compiler counts: int[3]
```

`[*]` infers the length from the initialiser, which keeps the length in one place.

Designated initialisers work, and are useful for sparse lookup tables:

```c3
const bool[256] DELIM_TABLE = {
    [' ']  = true,
    ['\t'] = true,
    ['\n'] = true,
    [',']  = true,
    ['.']  = true,
};
```

Everything not named is zero. This builds a 256-entry branch-free character
classifier at compile time, which is a genuinely nice pattern — see the
[word count example](examples/09-word-count.md).

### The size is part of the type

```c3
int[3] a;
int[4] b;
a = b;                   // error: int[4] is not assignable to int[3]
```

`int[3]` and `int[4]` are as unrelated as `int` and `float`. This is why you cannot
write one function that takes "an array of any size" — you take a slice instead.

### Arrays are values

```c3
int[3] a = { 1, 2, 3 };
int[3] b = a;            // copies three ints
b[0] = 99;
// a is still { 1, 2, 3 }
```

```c3
fn void modify(int[3] arr)
{
    arr[0] = 99;         // modifies the copy; caller sees nothing
}
```

> **Different from C**: no array-to-pointer decay. An array parameter is a by-value
> parameter, and assigning one array to another copies the elements. This means
> `sizeof`-style length loss cannot happen, but it also means passing a large array
> by value silently copies it. Pass a slice.

### Length

```c3
int[4] values = { 1, 2, 3, 4 };
usz n = values.len;      // 4, a compile-time constant
usz m = lengthof(values); // same thing, for use in generic code
```

`.len` on a fixed array is a compile-time constant, so `int[values.len]` is a valid
type. `lengthof` is the form to prefer inside macros, where the argument may be a
type that provides a `len` overload rather than a real array.

### Multi-dimensional arrays

```c3
int[3][2] grid;          // 2 arrays of 3 ints — read right to left
grid[0][1] = 5;
usz rows = grid.len;     // 2
usz cols = grid[0].len;  // 3
```

> **Different from C**: the dimension order reads the opposite way. C's
> `int grid[2][3]` is C3's `int[3][2]`. In C3, `int[3][2]` means "an array of 2
> elements, each of which is `int[3]`", which is consistent with reading the type
> right-to-left as "array of 2, of array of 3, of int". It is self-consistent and it
> will catch you out at least once.

---

## 6.2 Slices

A slice is a pointer and a length, in one value:

```c3
struct SliceOfInt      // conceptually; you do not write this
{
    int* ptr;
    usz  len;
}
```

It is the right default for passing arrays around, and the whole point is that the
length cannot get separated from the data.

### Fields

```c3
int[] s = values[..];
int* p = s.ptr;          // the data
usz  n = s.len;          // the count
```

### Creating a slice

```c3
int[5] values = { 10, 20, 30, 40, 50 };

int[] all   = values[..];        // the whole array
int[] part  = values[1..3];      // elements 1, 2, 3
int[] start = values[..2];       // elements 0, 1, 2
int[] end   = values[2..];       // elements 2, 3, 4
```

The slice does not copy. It points into `values`.

### Slicing syntax in full

Two forms, and the difference matters:

**`[start..end]` — inclusive on both ends.**

```c3
int[5] a = { 10, 20, 30, 40, 50 };
int[] s = a[1..3];       // { 20, 30, 40 } — three elements
```

**`[start : length]` — start plus count.**

```c3
int[] s = a[1 : 3];      // { 20, 30, 40 } — start at 1, take 3
```

> **Different from nearly everything else**: `..` includes the upper bound. Python's
> `a[1:3]`, Go's `a[1:3]`, and Rust's `a[1..3]` all give you *two* elements. C3's
> `a[1..3]` gives you three.
>
> In code that computes bounds, prefer the `:` form. `a[offset : count]` cannot be
> off by one; `a[offset .. offset + count - 1]` can.

Either bound may be omitted:

```c3
int[] s1 = a[0..4];      // all
int[] s2 = a[..4];       // all
int[] s3 = a[0..];       // all
int[] s4 = a[..];        // all — the idiomatic "whole thing"
int[] s5 = a[0 : 5];     // all
int[] s6 = a[:5];        // all
```

### Indexing from the end

`^` counts back from the end:

```c3
int[5] a = { 10, 20, 30, 40, 50 };

int last         = a[^1];        // 50
int second_last  = a[^2];        // 40
int[] last_two   = a[^2..];      // { 40, 50 }
int[] but_last   = a[..^2];      // { 10, 20, 30, 40 }
```

`^1` is the last element, not `^0`. Think of it as "1 from the end".

### Modifying through a slice

A slice is a view, so writing through it writes the original:

```c3
int[3] a = { 1, 2, 3 };
int[] s = a[..];
s[0] = 99;
// a is now { 99, 2, 3 }
```

### Assigning to a range

C3 can assign to a whole range at once:

```c3
int[5] a = { 1, 2, 3, 4, 5 };

a[1..3] = 0;             // fill: a = { 1, 0, 0, 0, 5 }
```

```c3
int[3] a = { 1, 20, 50 };
int[3] b = { 2, 4, 5 };

a[1..2] = b[0..1];       // copy: a = { 1, 2, 4 }
```

The ranges must have the same length. Overlapping ranges within the same object are
not guaranteed to behave like `memmove` — use `mem::move` when the source and
destination overlap.

This is also the idiomatic way to copy one slice into another:

```c3
int[] dest = mem::new_array(int, src.len);
defer free(dest);
dest[..] = src[..];      // a real element-by-element copy
```

### Bounds checking

In safe builds (`-O0`, `-O1`, or `--safe=yes`) every slice and array index is
bounds-checked against the length, and a violation panics with a message, the source
location and a backtrace. From `-O2` upward the checks are compiled out.

This is why the slice is the type to reach for: `int*` cannot be checked, because
nothing knows how long it is.

### Lifetime — the thing the compiler will not catch

A slice does not own its memory. C3 has no borrow checker, so this compiles:

```c3
fn int[] broken()
{
    int[3] values = { 1, 2, 3 };
    return values[..];       // DANGLING: values dies at the closing brace
}
```

The returned slice points into a dead stack frame. Nothing warns you. This is the
single most likely way to write a memory bug in C3, and it looks completely
reasonable.

The rules that avoid it:

1. Never return a slice over a local fixed array.
2. Never store a slice over temp-allocator memory beyond its `@pool`.
3. A slice returned from a function must point to either heap memory (and then the
   caller frees it) or to memory the caller already owned.

Make the ownership visible in the name when you return heap memory — `make_`,
`new_`, `_copy` for "caller frees"; `_view`, `_ref` for "borrowed":

```c3
fn int[] new_values(usz n)   // caller must free
{
    return mem::new_array(int, n);
}

fn int[] view_values(Buffer* b)    // borrowed, valid while b is
{
    return b.data[..];
}
```

---

## 6.3 Conversions

### Array to slice

```c3
int[4] a = { 1, 2, 3, 4 };
int[] s = a[..];         // explicit, no copy
```

Constant arrays convert implicitly; in general write `[..]` so that the no-copy is
visible at the call site.

### Slice to pointer

```c3
int[] s = a[..];
int* p = s;              // implicit — and loses the length
```

This is allowed implicitly because C interop needs it. It is a downgrade: the length
is gone and nothing can be checked afterwards. Only do it at a C boundary.

```c3
fn void dangerous(int* p)   // how much can I read?
fn void safer(int[] s)      // s.len tells me
```

### Pointer to slice

Requires you to supply the length, and is only as correct as that length:

```c3
int* p = get_buffer();
int[] s = p[0..9];       // 10 elements — you are asserting this
int[] s = p[:10];        // same, clearer
```

```c3
int x = 123;
int* p = &x;
int[] wrong = p[0..10];  // compiles; reads 11 ints from a 1-int object
```

This is the inverse of the safe direction and it is where safety is lost. Reconstruct
a slice only where you genuinely know the length — immediately after a C call that
returned both, typically.

### Summary table

| From | To | Copies? | Notes |
|---|---|---|---|
| `int[4]` | `int[4]` | yes | element copy |
| `int[4]` | `int[]` | no | `a[..]` |
| `int[]` | `int[]` | no | copies the pointer and length only |
| `int[]` | `int*` | no | **loses the length** |
| `int[4]*` | `int*` | no | pointer to first element |
| `int*` | `int[]` | no | needs an explicit length; unchecked |
| `int[]` | `int[4]` | yes | only if the length is compile-time known |
| `int[]` | `int[4]*` | no | cast; avoid |

---

## 6.4 Dynamic arrays

A slice can own heap memory. The slice itself is still just a pointer and a length;
what differs is who is responsible for freeing it.

```c3
int[] values = mem::new_array(int, 100);      // zero-initialised
defer free(values);

int[] raw = mem::alloc_array(int, 100);       // NOT initialised
defer free(raw);
```

The naming convention runs through the whole standard library:

| Prefix | Means |
|---|---|
| `new_` | allocate **and zero** |
| `alloc_` | allocate, contents indeterminate |
| `t`- (`talloc_`, `tnew_`) | allocate from the temp allocator — no free needed, see [Ch. 14](14-memory-and-allocators.md) |

With an explicit allocator:

```c3
int[] values = allocator::new_array(my_allocator, int, 100);
defer allocator::free(my_allocator, values);
```

### Returning a dynamic slice

```c3
fn int[] make_values(usz n)
{
    int[] values = mem::new_array(int, n);
    for (usz i = 0; i < n; i++)
    {
        values[i] = (int)i * 10;
    }
    return values;
}

fn void main()
{
    int[] values = make_values(5);
    defer free(values);
    // { 0, 10, 20, 30, 40 }
}
```

The slice is the handle; the caller frees. There is no language mechanism enforcing
this, which is why the convention has to be documented — a `@return` line in the
doc comment is the right place:

```c3
<*
 Build a sequence of multiples of ten.

 @param n : "number of elements"
 @return "a heap-allocated slice; the caller must free it"
*>
fn int[] make_values(usz n) { ... }
```

### Growing collections

If you are appending incrementally, a raw slice is the wrong tool — you want `List`:

```c3
import std::collections::list;

List{int} numbers;
numbers.init(mem);
defer numbers.free();

numbers.push(1);
numbers.push(2);

int[] view = numbers.array_view();   // borrowed; invalid after the next push
```

`array_view()` gives a slice over the list's internal buffer with no copy. It is
invalidated by any operation that reallocates, which includes `push`. To keep the
data, copy it out with `to_array(allocator)` or `to_tarray()`.

See [Ch. 22](22-standard-library-tour.md).

---

## 6.5 Vectors

A vector is a fixed-size array that the compiler maps onto SIMD registers and
operates on element-wise.

```c3
int[<4>] a = { 1, 2, 3, 4 };
int[<4>] b = { 10, 20, 30, 40 };

int[<4>] sum = a + b;            // { 11, 22, 33, 44 } — one instruction
int[<4>] scaled = a * 2;         // { 2, 4, 6, 8 } — scalar broadcasts
```

Arithmetic, comparison and bitwise operators all apply element-wise. This is what
`int[4]` does *not* do — ordinary arrays have no arithmetic operators.

### Swizzling

```c3
float[<4>] v = { 1.0, 2.0, 3.0, 4.0 };

float x = v.x;                   // 1.0
float[<2>] xy = v.xy;            // { 1.0, 2.0 }
float[<4>] wzyx = v.wzyx;        // reversed
float[<3>] rgb = v.rgb;          // r/g/b/a are aliases for x/y/z/w
```

Component names `xyzw` and `rgba` are interchangeable, which is what you want for
graphics code.

### Reductions and masks

```c3
int total = $$reduce_add(a);         // horizontal sum
bool[<4>] mask = a > b;              // element-wise compare
int[<4>] picked = $$select(mask, a, b);
```

`std::math::vector` provides the usual geometric operations (`dot`, `cross`,
`length`, `normalize`, `distance`) and the aliases `Vec2`, `Vec3`, `Vec4`,
`IntVec2` and so on:

```c3
import std::math::vector;

Vec3 position = { 1.0, 2.0, 3.0 };
Vec3 velocity = { 0.1, 0.0, 0.0 };
Vec3 next = position + velocity;
float speed = velocity.length();
```

This is the "vectors, matrices and fixed-point maths that reads exactly how it
should" part of C3's pitch, and it is the area where it is most clearly nicer than
C.

### Vectors versus arrays

| | `int[4]` | `int[<4>]` |
|---|---|---|
| Arithmetic operators | no | yes, element-wise |
| Swizzling | no | yes |
| Storage | plain memory | SIMD register where possible |
| Alignment | element alignment | vector alignment (wider) |
| Use for | data | maths |

Because the alignment differs, `int[4]` and `int[<4>]` are not layout-compatible for
ABI purposes. Do not assume you can cast a struct containing one to a struct
containing the other.

The maximum vector width is capped by `--max-vector-size` (default 4096 bits).

---

## 6.6 Iterating

```c3
foreach (value : values) { }             // by value — copies each element
foreach (&value : values) { }            // by reference — value is a pointer
foreach (index, value : values) { }      // with index
foreach_r (value : values) { }           // in reverse
```

`foreach` works over arrays, slices, vectors, and any type that provides the
required operator overloads. Iterating by reference avoids copying large elements
and lets you mutate in place:

```c3
foreach (&p : people)
{
    p.age++;                 // p is a Person*, so . works
}
```

> **Changed in 0.8.7**: a type that declares *any* of the `[]`, `&[]`, `[]=` or
> `len` overloads no longer falls back to its underlying type for the others.
> `foreach` over a typedef of a slice that declares only `[]` is now an error, and
> the message names the missing overload. Plain typedefs and constsets without any
> of these overloads still use their underlying type as before.

Two performance notes, both from 0.8.7:

- `foreach` over an array or vector no longer emits a per-element bounds check in
  safe mode, since the bound is known.
- `foreach` over a slice *variable* now evaluates the slice once, before the loop.
  Reassigning the variable inside the body no longer changes what gets visited:

  ```c3
  foreach (f : items)
  {
      items = items[1..];     // does NOT affect this loop any more
  }
  ```

  Under earlier versions this re-read the slice each iteration and could index out
  of bounds. If you have code relying on the old behaviour, it was already a bug.

---

Next: [Strings](07-strings.md)
