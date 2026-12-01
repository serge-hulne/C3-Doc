# Example 9 — Word Frequency Counter

A complete, real program: read a file, tokenise it, count word frequencies, sort by
count, print the top ten. About 150 lines across three files.

This is the example to read if you want to know what C3 actually feels like. It
exercises file I/O, optionals, slices, a hash map, sorting with a comparator, a
compile-time lookup table, and multi-file module organisation.

The code is a real `10_wordcount_1` project. It works, and it has three memory
issues that I have left in and analysed at the end, because finding them is more
instructive than being handed a clean version.

## Project layout

```
wordcount/
├── project.json
├── pg100.txt            the complete works of Shakespeare, as a test input
└── src/
    ├── main.c3          module wordcount;
    ├── tokenizer.c3     module wordcount;
    └── quick_sort.c3    module wordcount;
```

All three sources declare **the same module**, so they share one namespace with no
headers, no imports between them, and no declaration-order constraints.

## `src/tokenizer.c3`

```c3
module wordcount;

struct Tokenizer
{
    String str;
    usz pos;
    bool valid;
}

fn Tokenizer Tokenizer.init(Tokenizer* t, String str)
{
    t.str = str;
    t.pos = 0;
    t.valid = str.len > 0;
    return *t;
}

const bool[256] DELIM_TABLE = {
    [' ']  = true,
    ['\t'] = true,
    ['\n'] = true,
    ['\r'] = true,
    [',']  = true,
    [';']  = true,
    [':']  = true,
    ['.']  = true,
    ['!']  = true,
    ['?']  = true,
    ['"']  = true,
    ['\''] = true,
    ['(']  = true,
    [')']  = true,
    ['[']  = true,
    [']']  = true,
    ['{']  = true,
    ['}']  = true,
    ['=']  = true,
    ['-']  = true,
    ['/']  = true,
    ['#']  = true,
    ['@']  = true,
    ['&']  = true,
    ['*']  = true,
    ['+']  = true,
    ['<']  = true,
    ['>']  = true,
};

fn bool is_delim(char c)
{
    return DELIM_TABLE[c];
}

fn String Tokenizer.next(Tokenizer* t)
{
    // Skip delimiters
    while (t.pos < t.str.len && is_delim(t.str[t.pos]))
    {
        t.pos++;
    }

    // No more tokens
    if (t.pos >= t.str.len)
    {
        t.valid = false;
        return "";
    }

    // Scan the token
    usz start = t.pos;
    while (t.pos < t.str.len && !is_delim(t.str[t.pos]))
    {
        t.pos++;
    }

    return t.str[start..t.pos - 1];
}
```

### The lookup table is the nicest thing here

```c3
const bool[256] DELIM_TABLE = {
    [' ']  = true,
    ['\t'] = true,
    // ...
};

fn bool is_delim(char c) => DELIM_TABLE[c];
```

This is a designated initialiser over a 256-entry array, built **at compile time**.
Everything unlisted is `false`, because C3 zero-initialises. The table lands in
read-only data, and `is_delim` is a single load with no branches — which matters,
because it runs once per character of a 5 MB file.

In C you would write a 256-line array literal, a runtime `init_table()`, or a chain
of comparisons. Here the declaration *is* the table.

Note `['\'']` — a single-quote character literal containing an escaped single quote.

→ [Ch. 6 — Arrays and Slices](../06-arrays-slices-vectors.md), [Ch. 16 — Compile-Time](../16-compile-time.md)

### Returning a slice, not a copy

```c3
return t.str[start..t.pos - 1];
```

Each token is a `String` **pointing into the original buffer**. No allocation, no
copy — tokenising a 5 MB file allocates nothing at all.

The `..` bounds are **inclusive on both ends**, which is why the end is
`t.pos - 1`. The equivalent with the start-plus-length form avoids the arithmetic:

```c3
return t.str[start : t.pos - start];
```

Both are correct; the second cannot be off by one. In code that computes bounds,
prefer `:`.

The cost of returning a view is a lifetime constraint: every token is only valid as
long as the buffer is. That turns out to matter — see the analysis below.

### A redundant return

```c3
fn Tokenizer Tokenizer.init(Tokenizer* t, String str)
{
    // ...
    return *t;
}
```

It returns a *copy* of the struct it just initialised, and the caller ignores it.
Harmless but pointless; `fn void Tokenizer.init(&self, String str)` says what is
meant. The `&self` shorthand also saves repeating the type.

## `src/quick_sort.c3`

```c3
module wordcount;

import std::sort;

fn int cmp_wc_desc(Wc* a, Wc* b)
{
    if (a.c > b.c) return -1;
    if (a.c < b.c) return 1;
    return 0;
}

fn void sort_desc(Wc[] arr)
{
    sort::quicksort(arr, &cmp_wc_desc);
}
```

A comparator takes **pointers** and returns negative, zero or positive. Returning
`-1` for "greater" is how you get a descending sort.

Note that `Wc` is declared in `main.c3` and used here with no import — same module.

`sort::quicksort` is a macro that adapts to what you pass: a slice, a pointer to an
array, with or without a comparator and context. The comparator is a plain function
pointer, which is fine here because it needs no captured state. If it did, you would
need the `context` parameter — C3 lambdas do not capture.

> **New in 0.8.7**: `sort::select_nth` replaces the deprecated `quickselect`. For
> "top 10 of 20,000" it would be a better fit than a full sort — see below.

→ [Ch. 22 — Standard Library Tour](../22-standard-library-tour.md)

## `src/main.c3`

```c3
module wordcount;

import std::io;
import std::io::file;
import std::core::mem;
import std::collections::map;

struct Wc
{
    String w;
    usz c;
}

fn void main(String[] args)
{
    String filename = "pg100.txt";
    if (args.len > 1)
    {
        filename = args[1];
    }

    char[]? buf = file::load(mem, filename);
    if (catch err = buf)
    {
        io::printfn("Error reading file: %s", err);
        return;
    }
    defer free(buf);

    String s = (String)buf;

    // Tokenize and count word frequencies
    Tokenizer tok;
    tok.init(s);

    HashMap{String, usz} map;
    map.init(mem);
    defer map.clear();

    while (tok.valid)
    {
        String word = tok.next();
        if (word.len == 0)
        {
            continue;
        }
        word.convert_to_lower();
        if (try value = map[word])
        {
            map[word] = value + 1;
        }
        else
        {
            map[word] = 1;
        }
    }

    // Convert map to array and sort by frequency
    String[] keys = map.tkeys();
    Wc[] wc_vect  = mem::new_array(Wc, keys.len);

    usz k = 0;
    foreach (key : keys)
    {
        if (try value = map[key])
        {
            wc_vect[k] = { key, value };
            k++;
        }
    }

    sort_desc(wc_vect);

    foreach (item : wc_vect[0:10])
    {
        io::printfn("'%s'\t\t : \t %d", item.w, item.c);
    }
}
```

## Build and run

`project.json`:

```json
{
  "langrev": "1",
  "warnings": ["no-unused"],
  "sources": ["src"],
  "dependency-search-paths": ["lib"],
  "version": "0.1.0",
  "build-dir": "build",
  "output": "build",
  "targets": {
    "wordcount": { "type": "executable" }
  },
  "cpu": "generic",
  "opt": "O1"
}
```

```sh
c3c run -- pg100.txt
```

```
'the'            :      27843
'and'            :      26847
'i'              :      22538
'to'             :      19882
'of'             :      18307
...
```

Note `"opt": "O1"` — optimised *and* bounds-checked. That is the right setting for
development, and it is what makes the out-of-range read discussed below actually
abort rather than silently misbehave.

## Walkthrough

### Reading the file

```c3
char[]? buf = file::load(mem, filename);
if (catch err = buf)
{
    io::printfn("Error reading file: %s", err);
    return;
}
defer free(buf);
```

`file::load` returns `char[]?` — the whole file, or a fault. The `if (catch)`
handles the failure and returns.

After that block, the compiler knows `buf` holds a value — because every path
through the `catch` block exits — so `free(buf)` and `(String)buf` work without
further unwrapping. That is the flow-sensitive narrowing from
[Ch. 12](../12-optionals-and-faults.md).

The `defer` is correctly placed **after** the `catch`: before it, `buf` might be a
fault and there would be nothing to free.

```c3
String s = (String)buf;
```

A free reinterpretation, not a conversion. `String` is `typedef String = inline
char[]`, so the cast is the same pointer and length viewed as text.

### Counting

```c3
HashMap{String, usz} map;
map.init(mem);
defer map.clear();
```

`HashMap{String, usz}` instantiates the generic module `std::collections::map` —
note that the module is `map` but the type is `HashMap`.

```c3
if (try value = map[word])
{
    map[word] = value + 1;
}
else
{
    map[word] = 1;
}
```

`map[word]` calls `@operator([])`, which is `HashMap.get` and returns `usz?` —
**an optional**, because the key may be absent. So reading from a map needs
`if (try ...)` rather than a bare subscript. `map[word] = x` calls
`@operator([]=)`.

The standard library has a macro that collapses this:

```c3
usz count = map.@get_or_set(word, 0) + 1;
map[word] = count;
```

or, more directly, using the reference-returning overload:

```c3
usz* slot = &map[word];      // @operator(&[]) — get_or_create_ref
(*slot)++;
```

That is one hash lookup instead of two or three, which on 900,000 words is worth
having.

→ [Ch. 18 — Operator Overloading](../18-operator-overloading.md)

### Lowercasing in place

```c3
word.convert_to_lower();
```

`convert_to_lower()` mutates the bytes **through** the slice, so it is modifying the
file buffer directly. That is intentional and efficient here — we own `buf`, we do
not need the original case, and the alternative (`to_lower_copy`) would allocate
once per word.

It is only safe because the buffer is writable. The same call on a string literal
would be writing to read-only memory, and the compiler does not stop you:

```c3
String literal = "Hello";
literal.convert_to_lower();        // UNDEFINED — read-only memory
```

→ [Ch. 7 — Strings](../07-strings.md)

### Map to sorted array

```c3
String[] keys = map.tkeys();
Wc[] wc_vect  = mem::new_array(Wc, keys.len);

usz k = 0;
foreach (key : keys)
{
    if (try value = map[key])
    {
        wc_vect[k] = { key, value };
        k++;
    }
}

sort_desc(wc_vect);
```

A map has no order, so to rank by count we extract the keys, pair each with its
value, and sort the pairs. `tkeys()` is the temp-allocated form — `keys(mem)` would
need a `free`.

`wc_vect[k] = { key, value };` is a compound literal with the type inferred from the
assignment target.

### Printing the top ten

```c3
foreach (item : wc_vect[0:10])
{
    io::printfn("'%s'\t\t : \t %d", item.w, item.c);
}
```

`wc_vect[0:10]` is start-plus-length slicing: ten elements from index 0.

Note `%d` for a `usz`. There is no `%zu` in C3 — `%d` prints any integer of any
width. → [Ch. 7](../07-strings.md)

## What is wrong with it

Four issues. None of them stops the program working on its intended input, which is
exactly why they are worth walking through.

### 1. `map.clear()` leaks the bucket table

```c3
defer map.clear();      // frees the entries, keeps the table
```

From the standard library:

```c3
fn void HashMap.clear(&map)      // frees every Entry, zeroes the buckets
fn void HashMap.free(&map)       // clear(), then frees the bucket array too
```

`clear()` is for reusing a map. At the end of its life you want `free()`:

```c3
defer map.free();
```

### 2. `wc_vect` is never freed

```c3
Wc[] wc_vect = mem::new_array(Wc, keys.len);
```

No `defer free(wc_vect);`. For a program that exits immediately afterwards this is
harmless — the OS reclaims it — but it is still a leak, it will fail
`c3c test`'s leak check, and the habit is the problem.

```c3
Wc[] wc_vect = mem::new_array(Wc, keys.len);
defer free(wc_vect);
```

**Write the `defer` on the line after the allocation.** Every time.

### 3. `tkeys()` outside a `@pool`

```c3
String[] keys = map.tkeys();
```

`tkeys()` allocates from the temp allocator, which is correct — but there is no
`@pool` in `main`. Used outside a pool, temp allocations go to the thread's
top-level temp allocator, which is never reset, so this is effectively a leak too.

The fix is to scope it:

```c3
@pool()
{
    String[] keys = map.tkeys();
    Wc[] wc_vect = mem::talloc_array(Wc, keys.len);     // temp as well

    usz k = 0;
    foreach (key : keys)
    {
        if (try value = map[key])
        {
            wc_vect[k++] = { key, value };
        }
    }

    sort_desc(wc_vect[:k]);

    usz n = k < 10 ? k : 10;
    foreach (item : wc_vect[:n])
    {
        io::printfn("'%s'\t\t : \t %d", item.w, item.c);
    }
};      // keys and wc_vect both released here
```

That also removes issue 2 — inside a pool, neither allocation needs a `free`.

→ [Ch. 14 — Memory and Allocators](../14-memory-and-allocators.md)

### 4. `wc_vect[0:10]` assumes ten words

```c3
foreach (item : wc_vect[0:10])
```

On a file with fewer than ten distinct words this reads out of bounds. In a safe
build (`-O0`, `-O1`) it panics with a bounds-check message, which is the good
outcome. At `-O2` or above, with checks compiled out, it reads whatever follows the
allocation.

```c3
usz n = k < 10 ? k : 10;
foreach (item : wc_vect[:n])
```

Note also that `k` may be less than `keys.len`, since the `if (try value = ...)`
could in principle skip an entry — so slicing and sorting should use `k`, not
`wc_vect.len`. The corrected version above does.

This is the one genuine bug rather than a tidiness issue, and it is a good
advertisement for developing at `-O1`: the bounds check turns a silent
out-of-bounds read into an immediate, located abort.

## Performance notes

On the ~5.5 MB `pg100.txt` (about 900,000 words, 24,000 distinct), built at `-O3`:

**What is already good.** Tokenising allocates nothing — every token is a slice.
The delimiter table is branch-free. Lowercasing is in place.

**What would help, in order of value:**

1. **One hash lookup per word instead of two.** The current code does a `get` and
   then a `set` for every word. The reference overload (`@operator(&[])`, which is
   `get_or_create_ref`) does it in one:

   ```c3
   usz* slot = &map[word];     // inserts a zero entry if absent
   (*slot)++;
   ```

2. **`select_nth` instead of a full sort.** Sorting 24,000 entries to print 10 is
   wasteful:

   ```c3
   sort::select_nth(wc_vect, 10, &cmp_wc_desc);
   sort::quicksort(wc_vect[:10], &cmp_wc_desc);
   ```

3. **Pre-size the map.** `map.init(mem, capacity: 32768)` avoids rehashing as it
   grows.

4. **`file::load` reads the whole file into memory.** Fine at 5 MB; for a large file
   use `std::io::file::mmap`.

Worth doing in that order, and worth measuring with `c3c benchmark` rather than
guessing.

## What this example demonstrates

| Feature | Where |
|---|---|
| One module across several files | all three files |
| Compile-time lookup table | `DELIM_TABLE` |
| Slices as zero-copy views | `Tokenizer.next` |
| Inclusive `..` vs start-plus-length `:` | `next`, and `wc_vect[0:10]` |
| Optionals from I/O | `file::load` |
| `if (catch)` with flow narrowing | reading the file |
| `if (try)` on a map subscript | the counting loop |
| Generic module instantiation | `HashMap{String, usz}` |
| Operator overloads on a container | `map[word]` |
| `String` as a reinterpretation of `char[]` | `(String)buf` |
| Sorting with a comparator | `quick_sort.c3` |
| `t`-prefixed temp allocation | `map.tkeys()` |
| `defer` for cleanup | throughout |
| Bounds checking earning its keep | issue 4 |

---

Next: [A Math Library](10-math-library.md)
