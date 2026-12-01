# 22. Standard Library Tour

The C3 standard library is substantially larger than C's. This chapter is a map, not
a reference — it tells you what exists and which module to import. For signatures,
read the source: it is in `lib/std/` next to the compiler, it is readable, and it is
the only documentation guaranteed to match your version.

Two conventions run through everything, and knowing them removes most of the need to
look things up:

| Convention | Meaning |
|---|---|
| `t` prefix (`tformat`, `tcopy`, `tkeys`) | allocates from the temp allocator; no `free`, valid until the enclosing `@pool` ends |
| allocator **first** parameter | `format(mem, ...)`, `new_array(a, Type, n)` |
| `new_` vs `alloc_` | zeroed vs indeterminate |
| `_try` suffix | returns an optional instead of panicking on OOM |
| `init(allocator)` vs `tinit()` | heap-backed vs temp-backed construction |

---

## 22.1 `std::core` — available without an import

Marked `@builtin`, so these need no `import`:

```c3
mem            // the thread's heap allocator
tmem           // the thread's current temp allocator
free(ptr)
assert(cond, "message", args...)
unreachable("message")
@pool() { ... };
@swap(a, b)
@catch(x), @ok(x), @try(v, x), @try_catch(v, x, FAULT)
@expect(value, expected)
@addr(expr)
@sizeof, @alignof, @kindof, @bitsizeof, @typeid
```

### Submodules

| Module | Contains |
|---|---|
| `std::core::mem` | allocation, `@pool`, `mem::copy`/`move`/`set`/`equals`, volatile and unaligned access, atomics |
| `std::core::mem::allocators` | `ArenaAllocator`, `TempAllocator`, `TrackingAllocator`, `Vmem`, `OnStackAllocator`, ... |
| `std::core::string` | `String` methods, `string::format`/`tformat`/`join` |
| `std::core::dstring` | `DString` |
| `std::core::types` | `types::is_equatable_type`, type predicates for generic code |
| `std::core::env` | platform and build constants ([Ch. 13](13-modules.md)) |
| `std::core::cinterop` | `CInt`, `CLong`, ... ([Ch. 21](21-c-interop.md)) |
| `std::core::ascii` | character classification |
| `std::core::array` | slice algorithms — `concat`, `index_of`, `unlace` |
| `std::core::values` | value utilities |
| `std::core::bitorder` | explicit-endian integer types |
| `std::core::cpudetect` | runtime CPU feature detection |
| `std::core::test` | `@test` support ([Ch. 23](23-testing.md)) |
| `std::core::runtime` | the test and benchmark runners |
| `std::core::sanitizer` | ASan/TSan integration |

## 22.2 `std::io` — input and output

```c3
import std::io;
```

### Printing

```c3
io::print(x)                  // no newline
io::printn(x)                 // with newline
io::printf("fmt", args...)
io::printfn("fmt", args...)   // the one you want most often

io::eprint(x)                 // stderr
io::eprintn(x)
io::eprintf("fmt", args...)
io::eprintfn("fmt", args...)

io::fprintf(stream, "fmt", args...)
io::fprintfn(stream, "fmt", args...)

io::bprintf(buffer, "fmt", args...)    // into a char[] — no allocation
```

Format specifiers — note there are **no length modifiers**:

| Specifier | Prints |
|---|---|
| `%d` | any integer, signed or unsigned, any width |
| `%x` `%X` | hexadecimal |
| `%o` `%O` | octal |
| `%b` `%B` | binary |
| `%f` `%F` | fixed-point float |
| `%e` `%E` | scientific |
| `%g` `%G` | shorter of the two |
| `%a` `%A` | hexadecimal float |
| `%c` | character |
| `%s` | string, or any `Printable`. A plain struct prints its type and address, NOT its fields — see below |
| `%p` | pointer |
| `%h` `%H` | a byte buffer as hex |

Flags `0 - + # space`, plus width and precision, work as in C, and either may be
`*` to take the value from the arguments.

`%u`, `%ld`, `%lf`, `%zu` and `%llu` do not exist — use `%d` for every integer. A
**literal** format string is validated at compile time (these functions carry
`@format`), so a mistake is a clear compile error. A format string computed at
runtime is not checked, and a bad specifier prints `<BAD FORMAT>` instead.

You can put `@format(n)` on your own functions to get the same checking, where `n`
is the zero-based index of the format-string parameter.

### Reading

```c3
String? line = io::readline(mem);          // you free it
String? line = io::treadline();            // temp-allocated
io::readline_to_stream(out, in)!;
```

### Streams

`InStream` and `OutStream` ([Ch. 20](20-interfaces-and-any.md)) are implemented by:

```c3
io::stdout()  io::stderr()  io::stdin()
File
DString
ByteReader, ByteWriter
LimitReader, BufferedInStream, BufferedOutStream, CachedInStream
TcpSocket, UdpSocket
```

### Files

```c3
import std::io::file;

File f = file::open(path, "r")!;         // "r" "w" "a" "rb" "wb"
defer (void)f.close();

sz n = f.read(buffer[..])!;
f.write(data)!;
f.seek(0, FROM_START)!;
long pos = f.cursor()!;
long size = f.size()!;

// whole-file helpers
char[] data = file::load(mem, path)!;    // you free it
char[] data = file::load_temp(path)!;    // the @pool frees it
file::save(path, data)!;

bool there = file::is_file(path);
file::delete(path)!;
```

`std::io::file::mmap` provides memory-mapped files.

### Paths

```c3
import std::io::path;

Path p = path::new(mem, "/usr/local/bin")!;
Path t = path::tnew("relative/dir")!;

Path joined = p.tappend("subdir", "file", extension: "txt")!;
String base = p.basename();
String dir = p.dirname();
String ext = p.extension()!;
bool abs = p.is_absolute();
```

> **Changed in 0.8**: `Path` was split into `PathPosix` and `PathWin`, `Path` now
> converts implicitly to `String` and lost `str_view()`, and `path::temp` became
> `path::tnew`.

## 22.3 `std::collections`

All generic modules — note that the import path and the type name often differ.

| Import | Types |
|---|---|
| `std::collections::list` | `List{T}` |
| `std::collections::linkedlist` | `LinkedList{T}` |
| `std::collections::deque` | `Deque{T}` |
| `std::collections::fixedlist` | `FixedList{T, N}` — inline, no allocation |
| `std::collections::ringbuffer` | `RingBuffer{T, N}` |
| `std::collections::priorityqueue` | `PriorityQueue{T}`, `PriorityQueueMax{T}` |
| `std::collections::map` | `HashMap{K, V}` |
| `std::collections::sortedmap` | `SortedMap{K, V}` — skip list |
| `std::collections::enummap` | `EnumMap{E, V}` — array by ordinal |
| `std::collections::set` | `HashSet{T}` |
| `std::collections::enumset` | `EnumSet{E}` — bitset |
| `std::collections::bitset` | `BitSet{N}`, `GrowableBitSet{T}` |
| `std::collections::anylist` | `AnyList` — heterogeneous |
| `std::collections::object` | `Object` — dynamic tagged value, the JSON model |
| `std::collections::maybe` | `Maybe{T}` |
| `std::collections::pair` | `Pair{A, B}`, and `Triple{A, B, C}` |
| `std::collections::range` | `Range{T}` |
| `std::collections::ref` | `Ref{T}`, `NonNull{T}`, `Nullable{T}` |
| `std::collections::blockingqueue` | thread-safe queue |

### `List{T}`

```c3
List{int} list;
list.init(mem);           // or list.tinit();
defer list.free();

list.push(1);
list.push_front(0);
list.push_all(slice);
int? last = list.pop();
int? first = list.pop_first();

list[0]                        // @operator([])
list[0] = 5;                   // @operator([]=)
list.len()                     // or lengthof(list)
list.get(0)
list.get_ref(0)
list.insert_at(i, v)
list.remove_at(i)
list.remove_unordered_at(i)    // O(1), does not preserve order
list.set_at(i, v)
list.swap(i, j)
list.reverse()
list.clear()
list.is_empty()

list.index_of(v)               // only if T is equatable
list.contains(v)
list.remove_item(v)
list.remove_if(&predicate)
list.retain_if(&predicate)
list.remove_using_test(&test, context)

int[] view = list.array_view();        // BORROWED — invalid after a reallocation
int[] owned = list.to_array(mem);      // a copy; you free it
int[] temp = list.to_tarray();         // a copy, temp-allocated

foreach (v : list) { }
foreach (&v : list) { }
```

The `array_view()` / `to_array()` distinction matters: the view aliases the list's
buffer and any `push` may reallocate and invalidate it.

### `HashMap{K, V}`

```c3
import std::collections::map;

HashMap{String, usz} counts;
counts.init(mem);            // or .tinit();
defer counts.free();

counts["word"] = 1;                    // @operator([]=)
if (try n = counts["word"]) { }        // @operator([]) returns V?
counts.set("word", 2);
usz? n = counts.get("word");
usz* ref = counts.get_ref("word")!;
usz* ref = &counts["word"];            // get_or_create_ref
bool there = counts.has_key("word");
counts.remove("word")!;
usz len = counts.len();

String[] keys = counts.tkeys();        // temp-allocated
String[] keys = counts.keys(mem);
usz[] values = counts.tvalues();

foreach (key, value : counts) { }

counts.@each(; String k, usz v)
{
    io::printfn("%s = %d", k, v);
};
```

Note `map[key]` returns `V?` because the key may be absent — see
[Ch. 18](18-operator-overloading.md). The key type must have a `hash()` method; the
module's contract says so.

## 22.4 `std::math`

```c3
import std::math;
```

Mostly macros, so they work generically across float widths:

```c3
math::sqrt(x)  math::pow(x, y)  math::exp(x)  math::log(x)  math::log2(x)
math::log10(x) math::cbrt(x)    math::hypot(x, y)
math::sin(x)   math::cos(x)     math::tan(x)
math::asin(x)  math::acos(x)    math::atan(x)  math::atan2(y, x)
math::sinh(x)  math::cosh(x)    math::tanh(x)
math::csc(x)   math::sec(x)     math::cot(x)
math::sincos(x)
math::abs(x)   math::sign(x)    math::copysign(x, y)
math::floor(x) math::ceil(x)    math::round(x)  math::trunc(x)
math::min(a, b) math::max(a, b) math::clamp(v, lo, hi)
math::lerp(a, b, t)             math::inverse_lerp(a, b, v)
math::mad(a, b, c)              // multiply-add
math::is_approx(a, b, eps)      math::is_approx_rel(a, b, eps)   // eps is required
math::deg_to_rad(d)             math::rad_to_deg(r)
math::PI  math::PI_2  math::QUARTER_PI  math::INV_PI  math::E
```

> **Changed in 0.8**: `HALF_PI` → `PI_2`, `PI_4` → `QUARTER_PI`, `DIV_PI` →
> `INV_PI`, `cosec` → `csc`, `cotan` → `cot`, `muladd` → `mad`.

| Module | Contains |
|---|---|
| `std::math::vector` | `Vec2`/`Vec3`/`Vec4`, `dot`, `cross`, `length`, `normalize` |
| `std::math::matrix` | `Matrix4f`, `Matrix4`, and friends |
| `std::math::quaternion` | quaternions |
| `std::math::complex` | `ComplexNumber`, with operator overloads |
| `std::math::bigint` | arbitrary-precision integers |
| `std::math::random` | the `Random` interface, `Sfc64Random`, xoshiro, xoroshiro |
| `std::math::distributions` | normal, uniform, Poisson, ... |
| `std::math::ease` | easing functions (new in 0.8.7; replaces `easing`) |
| `std::math::geometry` | rectangles, bounding boxes |
| `std::math::uuid` | UUID generation and parsing |

> **New in 0.8.7**: `std::math::ease` replaces the deprecated `std::math::easing`,
> adding `quart`, `quint`, `smoothstep`, `smootherstep`, CSS-style `steps` and
> `cubic_bezier`, plus `@clamped` for out-of-range inputs.

## 22.5 `std::sort`

```c3
import std::sort;

sort::quicksort(slice);                      // natural order, needs @operator(<)
sort::quicksort(slice, &compare_fn);         // custom comparator
sort::insertionsort(slice, &cmp);
sort::mergesort(slice, &cmp);                // stable
sort::countingsort(slice);                   // small integer keys
sort::quicksort_indexed(slice, &cmp);        // sorts an index array
sort::binarysearch(slice, value);
sort::select_nth(slice, n, &cmp);            // nth smallest, in place
```

A comparator takes pointers and returns `<0`, `0` or `>0`:

```c3
fn int cmp_by_count_desc(Wc* a, Wc* b)
{
    if (a.c > b.c) return -1;
    if (a.c < b.c) return 1;
    return 0;
}

sort::quicksort(items, &cmp_by_count_desc);
```

> **Changed in 0.8.7**: `quickselect` is deprecated in favour of
> `sort::select_nth`, which does not return an optional.

## 22.6 `std::encoding`

| Module | Format |
|---|---|
| `std::encoding::json` | JSON and JSONC |
| `std::encoding::xml` | XML (added in 0.8) |
| `std::encoding::csv` | CSV |
| `std::encoding::ini` | INI (added in 0.8) |
| `std::encoding::base` | base32, base64 |
| `std::encoding::hex` | hex |
| `std::encoding::pem` | PEM |
| `std::encoding::codepage` | legacy code pages (CP1250–CP1258, ...) |
| `std::encoding::experimental::regex` | POSIX regular expressions |

```c3
import std::encoding::json;

Object* obj = json::load(mem, stream)!;      // from a stream
Object* obj = json::parse(mem, text)!;       // from a string
defer obj.free();

String? name = obj.get_string("name");
```

> **Changed in 0.8**: `json::parse` → `json::load` (stream) and
> `json::parse_string` → `json::parse` (string). The names moved one position,
> which is an easy mistake to make when porting.

JSON marshalling uses attribute tags, as described in [Ch. 16](16-compile-time.md):

```c3
struct Config
{
    String host @Json("hostname");
    int port @Json("port") @JsonOmitEmpty;
}
```

## 22.7 `std::hash` and `std::crypto`

Each algorithm is its own module, so the import path is
`std::hash::<name>` or `std::crypto::<name>`.

Non-cryptographic hashes, for hash tables and checksums:

```c3
import std::hash::crc32;
```

```
a5hash  adler32  crc32  crc64  fnv32a  fnv64a  komi  metro64  metro128
murmur3  siphash24  siphash24_128  siphash48  siphash48_128  wyhash2
```

Cryptographic hashes and MACs:

```
md5  sha1  sha256  sha512  keccak  blake2  blake3  ripemd  streebog  whirlpool
hmac  kmac  cshake  shake  turbo_shake  tuple_hash  parallel_hash  poly1305
```

`hmac` is generic over the hash: `module std::hash::hmac <HashAlg, HASH_BYTES,
BLOCK_BYTES>`, instantiated as e.g. `Hmac{Sha256, 32, 64}`.

Ciphers and key agreement, in `std::crypto`:

```
aes  aes128  aes192  aes256  chacha  rc4  ed25519  dh  argon2  entropy
```

Use `std::hash` for hash tables and integrity checks, `std::crypto` for anything
security-relevant. `md5` and `sha1` live in `std::hash` because that is what they
are good for now.

## 22.8 `std::thread`

```c3
import std::thread;

Thread t;
t.create(&worker, &arg)!;
t.join()!;
t.detach()!;

Mutex m;
m.init()!;
defer m.destroy();
m.lock()!;
defer m.unlock();
m.@in_lock() { /* critical section */ };

ConditionVariable cv;
Event e;
OnceFlag once;
```

> **Changed in 0.8**: `Mutex.destroy` and friends no longer return optionals.

| Module | Contains |
|---|---|
| `std::thread` | `Thread`, `Mutex`, `ConditionVariable`, `Event`, `OnceFlag` |
| `std::thread::channel` | `BufferedChannel`, `UnbufferedChannel`, `OneShotChannel` |
| `std::thread::pool`, `::threadpool` | thread pools |
| `std::thread::cpu` | CPU count and affinity |
| `std::atomic` | `Atomic{T}` and the atomic operations |

> **Changed in 0.8**: `BufferedChannel` and `UnbufferedChannel` are now pointers,
> created with `create_buffered` / `create_unbuffered`. `OneShotChannel` is new.
> Thread stack size and priority can now be set.

## 22.9 `std::net`

```c3
import std::net::tcp;

TcpSocket sock = tcp::connect("example.com", 80)!;
defer (void)sock.close();

io::fprintf(&sock, "GET / HTTP/1.0\r\n\r\n")!;

char[4096] buf;
sz n = sock.read(buf[..])!;
```

```c3
TcpServerSocket server = tcp::listen("0.0.0.0", 8080, 10)!;
TcpSocket client = tcp::accept(&server)!;
```

| Module | Contains |
|---|---|
| `std::net` | addresses, `InetAddress` |
| `std::net::tcp` | TCP client and server |
| `std::net::udp` | UDP |
| `std::net::url` | URL parsing |

Sockets implement `InStream`/`OutStream`, so everything stream-shaped works on them.

## 22.10 `std::os` and `std::time`

```c3
import std::os::process;

SubProcess p = process::spawn({ "ls", "-la" }, {})!;
defer p.destroy();
String out = p.read_stdout(mem)!;
int code = p.join()!;
```

```c3
import std::os::env;

String? home = env::get_var(mem, "HOME");
env::set_var("KEY", "value")!;
```

```c3
import std::time;

Clock c = clock::now();
DateTime dt = datetime::now();
Duration d = time::from_seconds(5);
NanoDuration elapsed = c.mark();
```

> **Changed in 0.8**: `diff_hour` → `diff_hours`, `DateTime.set_date` →
> `DateTime.set`, `datetime::from_date_*` → `datetime::at_*`.
> **Fixed in 0.8.7**: Windows `process::spawn` mangled empty arguments, arguments
> containing quotes, and trailing backslashes.

`std::os::backtrace` gives you stack traces; `std::os::posix`, `::win`, `::linux`,
`::darwin` and the BSD modules carry the platform bindings.

## 22.11 Other corners

| Module | Contains |
|---|---|
| `std::compression` | `deflate`, `gzip`, `zip`, `qoi` (image) |
| `std::bits` | `popcount`, `clz`, `ctz`, `bswap`, `rotl`, `rotr`, `reverse` |
| `std::gfx` | `gl`, `egl`, and window-system bindings — X11, Wayland, Win32, macOS, WASM |
| `std::libc` | libc bindings |
| `std::nolibc`, `std::math::nolibc` | freestanding replacements |
| `std::core::log` | logging, via the `Logger` interface |

## 22.12 Finding things

Three habits that work better than searching the web, given how fast the library
moves:

1. **Read the source.** `lib/std/` beside your compiler is readable, has doc
   comments with contracts, and is definitively the version you are compiling
   against.
2. **Grep for the convention, not the name.** Looking for the temp-allocating form
   of something? `grep -rn "fn.*\.t[a-z]*(" lib/std/`. Looking for what implements
   `OutStream`? `grep -rn "(OutStream)" lib/std/`.
3. **Check `releasenotes.md`** before believing anything written more than a few
   months ago. The "Stdlib changes" section of each release lists the renames, and
   there have been many.

`c3c docgen` will also generate browsable documentation from the library's own doc
comments if you point it at `lib/std`.

---

Next: [Testing and Benchmarking](23-testing.md)
