# 7. Strings

C3 has three string types, and the distinction between them is about *ownership and
termination*, not about encoding. All three hold UTF-8 bytes.

| Type | Defined as | Is | Mutable? | NUL-terminated? |
|---|---|---|---|---|
| `String` | `typedef String = inline char[]` | a slice of bytes | contents, not length | no |
| `ZString` | `typedef ZString = inline char*` | a C string | contents | yes |
| `DString` | an opaque handle | a growable buffer | yes, including length | internally |

Pick by answering one question: *who owns this and does it need to grow?*

```
String   — a view. Someone else owns the bytes. The default.
ZString  — a view, for handing to C.
DString  — you own it, it grows, you free it.
```

---

## 7.1 `String`

```c3
String greeting = "Hello, World!";
usz n = greeting.len;              // 13
char first = greeting[0];          // 'H'
String part = greeting[7..11];     // "World"
```

`String` is a `char[]` slice with its own type, so everything from
[Ch. 6](06-arrays-slices-vectors.md) applies: `.len`, `.ptr`, slicing with `..` and
`:`, `^` indexing from the end, bounds checking in safe builds.

Because it is `inline char[]`, a `String` can be passed anywhere a `char[]` is
expected and vice versa with a cast:

```c3
char[] bytes = file::load(mem, "data.txt")!;
defer free(bytes);
String text = (String)bytes;       // no copy — same pointer and length
```

That cast is free. It is reinterpretation, not conversion, and it is the normal way
to go from "bytes I read" to "text I parse".

> **Different from C**: a string literal is **not** a pointer and is **not**
> NUL-terminated as far as the type is concerned. `"hello".len` is 5. The compiler
> does place a NUL after literals so that `(ZString)` casts work, but you must not
> rely on that for a `String` built at runtime by slicing.

### Length versus character count

```c3
String s = "héllo";
usz bytes = s.len;                 // 6 — é is two bytes in UTF-8
usz chars = s.utf8_codepoints();   // 5
```

`.len` is bytes, always. If you need codepoints, ask for them. If you need to
iterate codepoints:

```c3
StringIterator it = s.iterator();
while (try c = it.next())
{
    io::printfn("%d", c);          // Char32
}
```

### Common operations

Everything below is a method on `String`. The ones that allocate come in three
flavours, and the prefix tells you which:

| Form | Allocates from | You must free? |
|---|---|---|
| `copy(allocator)` | the allocator you pass | yes |
| `tcopy()` | the temp allocator | no — the enclosing `@pool` handles it |
| `convert_to_lower()` | nothing — mutates in place | n/a |

```c3
// Inspection — no allocation
s.len
s.starts_with("He")
s.ends_with("!")
s.contains("World")
s.contains_char('W')
s.count('l')                       // occurrences
s.index_of("World")                // usz? — optional, may not be found
s.rindex_of_char('l')
s.compare_to(other)                // <0, 0, >0
s.compare_to_ignore_case(other)

// Trimming and stripping — return views, no allocation
s.trim()                           // whitespace both ends
s.trim_left()
s.trim_right()
s.trim_charset("xyz")
s.strip_prefix("Hello, ")
s.strip_suffix("!")

// Case — in place, or copying
s.convert_to_lower()               // mutates s
s.convert_to_upper()
s.to_lower_copy(mem)
s.to_lower_tcopy()
s.capitalize_copy(mem)
s.snake_to_pascal_copy(mem)
s.pascal_to_snake_copy(mem)

// Splitting
String[] parts = s.split(mem, ",");
String[] parts = s.tsplit(",");     // temp-allocated
Splitter it = s.tokenize(",");      // lazy, allocation-free

// Building
String joined = s.concat(mem, other);
String joined = s.tconcat(other);
String fixed  = s.replace(mem, "old", "new");
String fixed  = s.treplace("old", "new");

// Parsing — all return optionals
int?    i = s.to_int();
long?   l = s.to_long();
double? d = s.to_double();
uint?   u = s.to_uint();
```

Note that `index_of` and the `to_*` parsers return optionals, not sentinels:

```c3
if (try pos = text.index_of("needle"))
{
    io::printfn("found at %d", pos);
}

int value = text.to_int() ?? 0;    // default on parse failure
```

That is the whole reason optionals exist — there is no `-1` to forget to check.

### Mutating in place

`String` points at bytes you may or may not own. `convert_to_lower()` writes through
the pointer, so it is only valid if the bytes are writable:

```c3
String literal = "Hello";
literal.convert_to_lower();        // UNDEFINED — string literals are read-only

char[] buf = text.copy(mem);
defer free(buf);
String writable = (String)buf;
writable.convert_to_lower();       // fine
```

The compiler does not stop you writing to a literal. Treat anything derived from a
literal as read-only.

### Tokenising without allocating

For parsing, `tokenize` is the tool. It returns an iterator and allocates nothing:

```c3
Splitter it = text.tokenize(" \t\n");
while (try word = it.next())
{
    io::printn(word);              // each word is a view into text
}
```

`tokenize` skips empty tokens; `tokenize_all` returns them. Each yielded `String` is
a slice of the original, so it stays valid exactly as long as `text` does.

> **Changed in 0.8.7**: `tokenize` and `tokenize_all` with an empty separator now
> return each character individually, rather than looping forever. If you relied on
> the old behaviour, you relied on a bug.

## 7.2 Formatting

```c3
String s = string::format(mem, "user %d: %s", id, name);
defer free(s);

String t = string::tformat("user %d: %s", id, name);   // temp-allocated
```

`tformat` is the one you want most of the time, inside a `@pool`:

```c3
@pool()
{
    io::printn(string::tformat("%d items in %s", count, name));
};
```

For writing into a caller-supplied buffer with no allocation at all:

```c3
char[64] buf;
String s = string::bformat(&buf, "%d", value)!;
```

### Format specifiers

C3's formatter takes typed arguments, so there are no length modifiers. The full set:

| Specifier | Prints |
|---|---|
| `%d` | any integer, signed or unsigned, any width |
| `%x`, `%X` | hexadecimal, lower/upper case |
| `%o`, `%O` | octal |
| `%b`, `%B` | binary |
| `%f`, `%F` | fixed-point float |
| `%e`, `%E` | scientific notation |
| `%g`, `%G` | shorter of `%e` and `%f` |
| `%a`, `%A` | hexadecimal float |
| `%c` | a character |
| `%s` | a string, or anything `Printable` |
| `%p` | a pointer |
| `%h`, `%H` | a byte buffer as hex |

Flags (`0 - + space #`), width and precision work as in C, and width/precision may
be `*` to take the value from the argument list.

> **Different from C**: there is no `%u`, `%ld`, `%lf`, `%zu` or `%llu`. Use `%d`
> for every integer type, whatever its width or signedness.
>
> Format strings that are **literals** are validated at compile time — the `printf`
> family carries the `@format` attribute — so a mistake is a clear error:
>
> ```
> error: Unexpected escape sequence '%l' in format declaration.
> error: Format strings do not support '%u'. if you want to print an unsigned
>        number, just use '%d'.
> ```
>
> A format string built at runtime cannot be checked, and a bad specifier there
> prints the literal text `<BAD FORMAT>` into the output. That is the one case to
> watch, and an argument for keeping format strings literal.

### Printing structs — `printn` and `%s` are not the same

This catches people out, and the reason is worth understanding.

```c3
struct Person { String name; int age; }

Person p = { "Ash", 15 };

io::printn(p);                // { name: Ash, age: 15 }
io::printfn("%s", p);         // <struct type:7ff6..., addr:4558...>
```

`io::print`/`printn` are **macros**, so the argument's type is known statically and
the formatter can walk its members at compile time. `printf`'s variadic arguments
arrive as `any`, and a runtime `typeid` has no `.members` property
([Ch. 5](05-types.md)) — so there is nothing to introspect, and you get the type and
address instead.

Three ways to get a useful `%s`:

```c3
// 1. Implement Printable (the right answer for a type you own)
struct Person (Printable) { String name; int age; }

fn sz? Person.to_format(&self, Formatter* f) @dynamic
    => f.printf("%s (%d)", self.name, self.age);

io::printfn("%s", p);         // Ash (15)

// 2. Print the fields yourself
io::printfn("%s (%d)", p.name, p.age);

// 3. Use printn when a bare dump is all you want
io::printn(p);
```

A type implementing `Printable` prints the same through **both** paths, which is the
main practical reason to implement it. See
[Ch. 20](20-interfaces-and-any.md).

## 7.3 `ZString`

A NUL-terminated C string. `typedef ZString = inline char*`, so it *is* a pointer.

```c3
extern fn CInt puts(ZString s);

fn void main()
{
    puts("Hello from libc");       // literals convert implicitly
}
```

String literals convert to `ZString` implicitly, because the compiler NUL-terminates
them. A runtime-built `String` does not, and this is where bugs come from:

```c3
String name = user_input[0..5];    // a slice — no NUL anywhere
puts((ZString)name.ptr);           // WRONG: reads past the end
```

Convert properly, which means copying so a NUL can be added:

```c3
ZString z = name.zstr_copy(mem);
defer free(z);
puts(z);
```

```c3
@pool()
{
    puts(name.zstr_tcopy());       // temp-allocated, freed with the pool
};
```

Going the other way:

```c3
ZString z = get_c_string();
String s = z.str_view();           // no copy — scans for NUL to find the length
String owned = z.copy(mem);        // copies
usz n = z.len();                   // strlen
```

`str_view()` costs a `strlen` and no allocation. It is the right call when the C
side owns the buffer and will keep it alive.

`WString` is the same idea for UTF-16 (`Char16*`), which is what you need for the
Windows wide-character APIs:

```c3
WString w = path.to_temp_wstring()!;
```

## 7.4 `DString`

A growable, owned string buffer — C3's `StringBuilder`.

```c3
import std::core::dstring;

fn void build()
{
    DString sb;
    sb.init(mem);
    defer sb.free();

    sb.append("Hello");
    sb.append(", ");
    sb.append("World");
    sb.appendf("! You are %d.", 42);

    io::printn(sb.str_view());     // borrowed view, no copy
}
```

Or temp-allocated, with no `free` needed:

```c3
@pool()
{
    DString sb;
    sb.tinit(1024);                // initial capacity

    foreach (item : items)
    {
        sb.appendf("%s\n", item);
    }

    io::printn(sb.str_view());
};
```

### API

```c3
sb.init(allocator, capacity)
sb.tinit(capacity)

sb.append(x)                 // polymorphic: String, char, DString, Char32...
sb.append_char('x')
sb.append_string("text")
sb.append_bytes(data)
sb.append_char_repeat('-', 40)
sb.append_string_repeat("ab", 3)
sb.appendf("%d", n)          // formatted

sb.len()
sb.capacity()
sb.char_at(i)
sb.clear()
sb.chop(n)                   // truncate to n bytes
sb.delete(i)                 // remove one byte
sb.delete_range(start, end)
sb.replace("old", "new")
sb.replace_char('a', 'b')
sb.insert_at(i, x)

sb.str_view()                // String — BORROWED, dies with sb
sb.zstr_view()               // ZString — borrowed
sb.copy_str(allocator)       // String — owned by you
sb.tcopy_str()               // String — temp
sb.copy(allocator)           // another DString
sb.free()
```

The critical distinction is `str_view()` versus `copy_str()`:

```c3
fn String broken()
{
    DString sb;
    sb.init(mem);
    defer sb.free();
    sb.append("hello");
    return sb.str_view();        // DANGLING — freed by the defer
}

fn String correct()
{
    DString sb;
    sb.init(mem);
    defer sb.free();
    sb.append("hello");
    return sb.copy_str(mem);     // caller frees this
}
```

`DString` also implements `OutStream`, so anything that writes to a stream can write
into it — which is how the HTML generation in
[example 11](examples/11-html-components.md) renders a document tree into a buffer.

## 7.5 Choosing

| Situation | Use |
|---|---|
| Function parameter | `String` |
| Returning a view into existing data | `String` |
| Returning newly built text | `String` from `copy_str`/`copy`, and document that the caller frees |
| Short-lived text inside a `@pool` | `String` from `tformat`/`tcopy` |
| Building up text piece by piece | `DString` |
| Passing to a C function | `ZString`, via `zstr_copy` or `zstr_tcopy` unless it is a literal |
| Windows wide APIs | `WString` via `to_temp_wstring()` |
| Raw bytes that are not text | `char[]` |

The default is `String` everywhere, with `DString` only where you are genuinely
appending, and `ZString` only at the C boundary.

---

Next: [Structs, Unions, Enums and Bitstructs](08-aggregate-types.md)
