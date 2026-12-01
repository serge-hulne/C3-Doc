# 19. Generics

C3 generics are monomorphic: each distinct instantiation generates its own
specialised code at compile time. There is no boxing, no `void*`, no runtime type
information and no dynamic dispatch. The cost model is C++ templates or Rust
generics, not Java's.

Three mechanisms, in rough order of how often you need them:

| Mechanism | Use for |
|---|---|
| Generic **modules** | containers and whole parameterised libraries |
| Generic **functions** | a single algorithm over several types |
| **Macros** with `$Type` | small type-parameterised helpers |

---

## 19.1 Generic modules

A module can take compile-time parameters in angle brackets. Everything in the
module sees them as if they were real types or constants.

```c3
module my::stack <Type>;

struct Stack
{
    Type[] items;
    usz count;
    Allocator allocator;
}

fn void Stack.init(&self, Allocator allocator, usz capacity = 16)
{
    self.allocator = allocator;
    self.items = allocator::new_array(allocator, Type, capacity);
    self.count = 0;
}

fn void Stack.push(&self, Type item)
{
    if (self.count == self.items.len) self.grow();
    self.items[self.count++] = item;
}

fn Type? Stack.pop(&self)
{
    if (self.count == 0) return STACK_EMPTY~;
    return self.items[--self.count];
}

fn void Stack.free(&self)
{
    allocator::free(self.allocator, self.items.ptr);
}
```

Instantiated with **braces**:

```c3
import my::stack;

Stack{int} numbers;
numbers.init(mem);
defer numbers.free();

numbers.push(1);
numbers.push(2);
int top = numbers.pop()!;
```

> **The syntax rule to remember**: **angle brackets to declare, braces to use.**
>
> ```c3
> module my::stack <Type>;     // declaration
> Stack{int} s;                 // instantiation
> ```
>
> **Changed in 0.8**: the old `module foo {Type}` declaration syntax was removed.
> Both forms appear in older material, which is the main source of confusion here.

Naming an instantiation with `alias` is usually worth it:

```c3
alias IntStack = Stack{int};
alias Scores = HashMap{String, int};
alias PersonList = List{Person};

IntStack numbers;
Scores scores;
```

### Multiple and non-type parameters

Parameters need not be types. Constants work too:

```c3
module std::collections::map <Key, Value>;
module std::collections::fixedlist <Type, MAX_SIZE>;
module std::collections::bitset <SIZE>;
module std::collections::enummap <Enum, ValueType>;
```

```c3
HashMap{String, usz} counts;
FixedList{int, 64} small;        // 64 elements, inline, no allocation
BitSet{256} flags;
EnumMap{Colour, int} by_colour;
```

`FixedList{int, 64}` has its capacity in the *type*, so the storage is inline and
there is no allocator at all. This is the pattern for bounded collections in
embedded or hot-path code.

The parameter naming follows the identifier rules from
[Ch. 4](04-lexical-structure.md): `Type`-shaped names are types, `SIZE`-shaped names
are constants. That is how the compiler knows which is which.

### Using the parameters at compile time

Inside the module, the parameters are available to all the compile-time machinery:

```c3
module std::collections::list <Type>;

const ELEMENT_IS_EQUATABLE = types::is_equatable_type(Type);
const ELEMENT_IS_POINTER = Type::kind == POINTER;
const ELEMENT_SIZE = Type::size;

macro bool type_is_overaligned() => Type::alignment > mem::DEFAULT_MEM_ALIGNMENT;
```

And those constants gate which methods exist:

```c3
fn sz? List.index_of(&self, Type t) @if (ELEMENT_IS_EQUATABLE) { ... }
fn bool List.contains(&self, Type value) @if (ELEMENT_IS_EQUATABLE) { ... }
fn sz List.compact(&self) @if (ELEMENT_IS_POINTER) { ... }
```

`List{int}` gets `contains`, because `int` is equatable. `List{SomeStructWithNoEq}`
does not — and calling it is a "no such method" error rather than a confusing
failure inside the implementation. `List{Thing*}` additionally gets `compact`.

This is C3's answer to concepts and trait bounds, and it is a nice one: the
constraint is an ordinary compile-time `bool`, and `@if` on the method does the
rest.

### Constraining a parameter

For a precondition on the parameter itself, put a contract on the module:

```c3
<*
 @require $defined((Key){}.hash()) : `No .hash function found on the key`
*>
module std::collections::map <Key, Value>;
```

`HashMap{MyType, int}` where `MyType` has no `hash()` method now reports exactly
that, at the instantiation site. Without the contract, the user gets an error from
somewhere inside the bucket-index calculation.

**Write this contract on every generic module you expect other people to use.** It
is the difference between a usable generic library and an unusable one. See
[Ch. 17](17-contracts.md).

### Nested instantiation

```c3
alias Matrix = List{List{double}};
alias Index = HashMap{String, List{usz}};
```

Nested generics are allowed, including inside generic functions and methods (new in
0.8).

> **New in 0.8.7**: `--max-generic-instances` caps how many instances a single
> instantiation may spawn, default 4096. A generic whose instances request
> ever-deeper instances used to hang the compiler; it now fails with a clear limit.

## 19.2 Generic functions

A single function can take type parameters, declared in angle brackets *after* the
signature:

```c3
fn Type? unmarshal(Allocator allocator, Object* obj) <Type>
{
    // Type is usable throughout
}

fn IntType? to_integer(String self, int base = 10) <IntType>
{
    // ...
}

fn DataType[] section_data(void* header, char* sectname) <DataType>
```

Called with the type supplied explicitly when it cannot be inferred:

```c3
int v = to_integer{int}("42")!;
```

Use a generic function rather than a generic module when a *single* algorithm needs
parameterising and there is no state or type to go with it. Use a module when a
group of declarations share the parameters.

> Generic inference can now look through a pointer (0.8), so the type parameter can
> often be deduced from the arguments and left out.

## 19.3 Macros with `$Type`

For small helpers, a macro with a compile-time type parameter is lighter than
either of the above:

```c3
macro new_array($Type, sz elements)
{
    return (($Type*)mem::malloc($Type::size * elements))[:elements];
}

int[] values = mem::new_array(int, 100);
```

```c3
macro bool is_small($Type) @const => $Type::size <= 8;

$if is_small(Person):
    // pass by value
$else
    // pass by pointer
$endif
```

The whole `mem::` allocation API is built this way. The type is a parameter, so
there is no size argument to get wrong and no `void*` to cast back.

See [Ch. 15](15-macros.md).

## 19.4 How instantiation works

```c3
List{int} a;
List{int} b;        // same instantiation — one copy of the code
List{double} c;     // a second, separate instantiation
```

Each distinct argument list produces one specialisation, generated on first use and
shared thereafter. `Stack{int}.push` and `Stack{double}.push` are different
functions with different machine code.

Consequences worth knowing:

- **No runtime cost.** `List{int}` indexing is the same instructions as indexing an
  `int[]`.
- **Code size scales with instantiations.** Ten element types means ten copies of
  the container's code. This is usually fine and occasionally matters on
  size-constrained targets, where `-Os`/`-Oz` plus `--merge-functions` helps.
- **Errors appear at instantiation, not declaration.** A generic module that is
  never instantiated is barely checked. Instantiate your generics in tests, or they
  are not tested.
- **Compile time scales with instantiations**, which is why the instance cap exists.

### Debugging an instantiation

The generated names appear in diagnostics and object files in a readable form:

```
std_collections_list.String
std_collections_map.String.int
std_collections_list.p.std.collections.object.Object
```

`List{String}` becomes `std_collections_list.String`; a pointer element type gets a
`p.` prefix. Two type properties help when you need to introspect:

```c3
Type::is_generic
Type::generic_args
Type::generic_qname
```

## 19.5 The standard library's generic containers

All of these are generic modules, instantiated the same way:

```c3
import std::collections::list;
import std::collections::map;

List{Type}                      // growable array
LinkedList{Type}
Deque{Type}                     // double-ended
FixedList{Type, N}              // inline, no allocation
RingBuffer{Type, N}
PriorityQueue{Type}             // min-heap
PriorityQueueMax{Type}

HashMap{Key, Value}             // from std::collections::map
OrderedMap{Key, Value}          // insertion-ordered
SortedMap{Key, Value}           // skip list
EnumMap{Enum, Value}            // array indexed by ordinal

HashSet{Type}
OrderedSet{Type}
TreeSet{Type}
EnumSet{Enum}                   // bitset
BitSet{N}

Maybe{Type}                     // optional-as-a-value
Tuple{A, B}
Range{Type}
Ref{Type}, NonNull{Type}, Nullable{Type}
```

Note that the module name and the type name often differ — `import
std::collections::map` gives you `HashMap`, not `Map`. The import path is the file's
module; the type is what is declared inside it.

A detail worth internalising: almost all of them have both `init(allocator)` and
`tinit()`:

```c3
List{int} heap_list;
heap_list.init(mem);
defer heap_list.free();

List{int} temp_list;
temp_list.tinit();          // temp-allocated; the @pool frees it
```

Use `tinit()` for anything that does not outlive the enclosing `@pool`. See
[Ch. 14](14-memory-and-allocators.md).

## 19.6 Choosing an approach

```
Several declarations sharing type parameters  → generic module
One algorithm over several types              → generic function
A small helper needing a type as an argument  → macro with $Type
Behaviour varying at runtime                  → interface or any
```

The last line is the real decision. Generics are compile-time polymorphism: the type
must be known where the code is written. If you need a heterogeneous collection, a
plugin boundary, or dispatch chosen at runtime, you want an `interface` or `any`
instead — see [Ch. 20](20-interfaces-and-any.md).

Worked comparison, same problem both ways:

```c3
// Generic: monomorphic, zero overhead, type fixed at compile time
fn Type max_of(Type[] items) <Type>
{
    Type best = items[0];
    foreach (item : items[1..]) if (item > best) best = item;
    return best;
}

// Interface: one copy of the code, dynamic dispatch, heterogeneous input
interface Comparable
{
    fn int compare_to(Comparable other);
}

fn Comparable max_of_any(Comparable[] items)
{
    Comparable best = items[0];
    foreach (item : items[1..]) if (item.compare_to(best) > 0) best = item;
    return best;
}
```

The generic version is faster and type-safe; the interface version works on a mixed
list and compiles once. Pick on that basis, not on which looks more sophisticated.

---

Next: [Interfaces and `any`](20-interfaces-and-any.md)
