# 21. C Interoperability

C3 uses the platform C ABI natively. There is no marshalling layer, no "C
compatible" subset of types, and no `extern "C"` block. A C3 struct is laid out and
passed exactly as the C compiler would lay out and pass it, which means calling C is
a declaration away, and being called *from* C is an attribute away.

This is the strongest practical argument for C3 over a language with its own ABI:
you can adopt it one file at a time.

---

## 21.1 Calling a C function

Declare it with `extern fn` and call it:

```c3
extern fn CInt puts(ZString text);

fn void main()
{
    puts("Hello from libc");
}
```

That is the whole mechanism. No header, no `#include`, no build-system binding step.

```c3
extern fn void* malloc(usz size);
extern fn void free(void* ptr);
extern fn CInt printf(ZString format, ...);
extern fn double sqrt(double x);
extern fn CInt open(ZString path, CInt flags, ...);
```

### Use the `cinterop` types

C3's own integer types have fixed widths; C's do not. For `extern` declarations use
the aliases from `std::core::cinterop`, which are derived from the target's actual C
ABI:

| Alias | Is |
|---|---|
| `CChar` | C's `char` — `ichar` or `char` depending on the platform's signedness |
| `CSChar`, `CUChar` | `signed char`, `unsigned char` |
| `CShort`, `CUShort` | `short`, `unsigned short` |
| `CInt`, `CUInt` | `int`, `unsigned int` |
| `CLong`, `CULong` | `long`, `unsigned long` |
| `CLongLong`, `CULongLong` | `long long`, `unsigned long long` |
| `CFloat`, `CDouble`, `CLongDouble` | the float types |
| `ZString` | `char*`, NUL-terminated |
| `usz`, `sz` | `size_t`, `ssize_t` |
| `void*` | `void*` |

The important one is `CLong`. C3's `long` is **always 64 bits**; C's `long` is 32
bits on Windows and on 32-bit Linux. Writing `extern fn long sysconf(int)` will be
wrong on Windows in a way that produces garbage rather than a diagnostic.

```c3
extern fn CLong sysconf(CInt name);        // correct
extern fn long sysconf(int name);          // WRONG on Windows
```

`CChar` is defined as `$$C_CHAR_IS_SIGNED ??? ichar : char`, so it tracks the
platform. Remember that C3's plain `char` is **unsigned** — see
[Ch. 5](05-types.md).

### Strings at the boundary

C wants NUL-terminated `char*`; C3's `String` is a slice with no terminator.
Literals convert implicitly, because the compiler NUL-terminates them. Runtime
strings do not.

```c3
puts("literal");                    // fine

String name = user_input[0..5];
puts((ZString)name.ptr);            // WRONG — no NUL, reads past the end
```

```c3
ZString z = name.zstr_copy(mem);    // correct: copy so a NUL can be added
defer free(z);
puts(z);
```

```c3
@pool()
{
    puts(name.zstr_tcopy());        // correct, temp-allocated
};
```

Coming back the other way:

```c3
ZString result = getenv("HOME");
if (result)
{
    String s = result.str_view();   // no copy; scans for the NUL
    String owned = result.copy(mem);
}
```

`str_view()` borrows — valid as long as C owns the buffer. `copy()` is yours to
free. Getting this wrong is the single most common interop bug; the rule is *if C
allocated it, do not free it with C3's `free`, and do not assume it stays alive.*

On Windows wide APIs, `WString` is `Char16*`:

```c3
WString w = path.to_temp_wstring()!;
```

### Linking

```c3
extern fn double sqrt(double x) @link(env::POSIX, "m");
```

`@link` names the library, optionally conditionally. Or do it at build time:

```sh
c3c compile -lm -L/usr/local/lib prog.c3
```

```json
{
  "targets": {
    "myapp": {
      "type": "executable",
      "linked-libraries": ["m", "pthread"],
      "linker-search-paths": ["/usr/local/lib"]
    }
  }
}
```

`attrmacro` is the tidy way to avoid repeating a `@link` across many declarations —
this is exactly what `std::math` does:

```c3
attrmacro @MathLibc(name) = @cname(name), @link(env::POSIX, "m");

extern fn double sqrt(double x) @MathLibc("sqrt");
extern fn double pow(double x, double y) @MathLibc("pow");
```

### Renaming

```c3
extern fn CInt c_open(ZString path, CInt flags) @cname("open");
```

`@cname` sets the symbol name, so your C3 name need not match C's — useful when C's
name collides with a C3 keyword or breaks the lowercase rule. `@asmname` sets the
raw assembly symbol when even that is not enough.

### Conditional declarations

The standard library's libc bindings show the idiom for APIs that differ by
platform:

```c3
extern fn Fd fileno(CFile stream) @feat(!WIN32);
extern fn CInt fseek(CFile stream, SeekIndex offset, CInt whence) @feat(!WIN32);
extern fn Tm* gmtime_r(Time_t* timer, Tm* buf) @feat(!WIN32) @feat(!NETBSD);
```

See [Ch. 13](13-modules.md).

## 21.2 Sharing structs

A C3 struct with the same members in the same order has the same layout:

```c
// C
struct Point { int x; int y; };
void translate(struct Point *p, int dx, int dy);
```

```c3
// C3
struct Point
{
    CInt x;
    CInt y;
}

extern fn void translate(Point* p, CInt dx, CInt dy);

Point p = { 10, 20 };
translate(&p, 1, 1);
```

Use `@packed` or `@align(n)` to match a C struct declared with
`#pragma pack` or `__attribute__((aligned))`. `@nopadding` is worth knowing here: it
*asserts* that no padding is required and fails the build otherwise, which catches a
mismatch at compile time rather than producing silently wrong bytes.

```c3
struct WireHeader @nopadding
{
    CUInt magic;
    CUInt length;
}
```

Verify layout assumptions with a compile-time assertion:

```c3
$assert Point::size == 8;
$assert Point::alignment == 4;
```

That line costs nothing and turns a class of ABI bug into a build failure. Put one
next to every struct you share with C.

### Opaque handles

When C's struct is opaque, do not describe it:

```c3
typedef SqliteDb = void;

extern fn CInt sqlite3_open(ZString filename, SqliteDb** db);
extern fn CInt sqlite3_close(SqliteDb* db);
```

### Callbacks

A C3 function pointer is a C function pointer:

```c3
alias CompareFn = fn CInt(void*, void*);

extern fn void qsort(void* base, usz n, usz size, CompareFn compar);

fn CInt compare_ints(void* a, void* b)
{
    CInt x = *(CInt*)a;
    CInt y = *(CInt*)b;
    return x - y;
}

CInt[5] values = { 5, 2, 8, 1, 9 };
qsort(&values, 5, CInt::size, &compare_ints);
```

Because C3 lambdas do not capture ([Ch. 10](10-functions.md)), there is no
thunk-generation problem — a C3 function pointer is always directly callable from C.

## 21.3 Being called from C

Mark what you want to export:

```c3
module mylib;

fn CInt add(CInt a, CInt b) @export @cname("mylib_add")
{
    return a + b;
}

fn void process(char* data, usz len) @export @cname("mylib_process")
{
    char[] slice = data[:len];
    // ...
}
```

`@export` includes the symbol in the library's public ABI; `@cname` gives it the
name C expects. Without `@cname` the symbol carries C3's module-qualified mangling,
which C cannot name.

Build it:

```sh
c3c static-lib mylib.c3 -o mylib
c3c dynamic-lib mylib.c3 -o mylib
```

C3 generates matching C headers automatically when building a library — controlled
with `--no-headers` and `--header-output <dir>`. That is the part that makes C3
usable as an implementation language for a C-facing library: the header cannot drift
from the implementation, because it is derived from it.

### Initialisation

If your library needs setup before any entry point runs:

```c3
fn void mylib_init() @init(100) @private
{
    // runs before main, or at library load
}

fn void mylib_shutdown() @finalizer @private
{
    // runs at exit
}
```

### No `main`

```sh
c3c dynamic-lib --no-entry mylib.c3
```

Or `"no-entry": true` in the target.

## 21.4 Compiling C alongside C3

A project can include C sources directly:

```json
{
  "targets": {
    "myapp": {
      "type": "executable",
      "sources": ["src"],
      "c-sources": ["csrc/**.c"],
      "c-include-dirs": ["csrc/include"],
      "cflags": "-O2 -Wall",
      "cc": "gcc"
    }
  }
}
```

The C files are compiled with `cc` and linked in. You still write `extern fn`
declarations for the functions you call — C3 does not parse C headers.

This is the practical migration path: keep the C building, declare what you call,
replace files one at a time.

## 21.5 Platform notes

### Windows: two ABIs

C3 supports both Windows targets, and they are not interchangeable:

| Target | Triple | For |
|---|---|---|
| `windows-x64` | `x86_64-pc-windows-msvc` | MSVC, clang-cl, the Windows SDK |
| `mingw-x64` | `x86_64-w64-windows-gnu` | MSYS2 / MinGW-w64 GCC |

```sh
c3c compile --target mingw-x64 prog.c3
c3c compile --target windows-x64 prog.c3
```

They differ in struct passing, name decoration and which C runtime is linked, so
**every object you link must agree**. Mixing a `windows-x64` C3 object with a
MinGW-compiled C object produces link errors at best and silent corruption at worst.

If you are working in MSYS2 — a UCRT64 or MINGW64 shell — use `mingw-x64` and let
the shell's GCC be the linker:

```sh
c3c compile --target mingw-x64 --cc /ucrt64/bin/gcc.exe prog.c3
```

Related options:

- `--wincrt=<none|static|static-debug|dynamic|dynamic-debug>` — C runtime linkage
  for the MSVC target.
- `--win-sdk <dir>` — SDK location for cross-compilation.
- `--win-subsystem=<console|windows|...>` — defaults to `console`, or `windows` if
  `@winmain` is present.
- `--win-debug=<codeview|dwarf>` — debug format, default `codeview`.
- `"windef"` in `project.json` — a `.def` file as an alternative to `dllexport`.

Note also that `c3c` is a native Windows binary: it wants `C:/path/...`, not MSYS's
`/c/path/...`. Relative paths inside a project avoid the issue, which is one more
argument for `project.json` over long command lines.

### Calling conventions

```c3
extern fn void stdcall_fn(CInt x) @callconv("stdcall");
```

The argument is a **string**, and exactly three values are recognised: `"cdecl"`,
`"stdcall"` and `"veccall"`. A convention that does not exist on the current target
is ignored rather than being an error, so the same declaration compiles everywhere.
The default matches the target's C compiler.

### POSIX

```c3
import libc;

fn void? demo()
{
    CFile f = libc::fopen("data.txt", "r");
    if (!f) return FILE_OPEN_FAILED~;
    defer libc::fclose(f);
    // ...
}
```

`std::libc` already binds a large part of libc, and `std::os` wraps the
platform-specific parts (`std::os::posix`, `std::os::win32`, `std::os::linux`,
`std::os::darwin`, and the BSDs). Check there before writing your own `extern`
declarations.

### Objective-C and macOS frameworks

`std::os::macos::objc` provides enough of the Objective-C runtime to send messages
and work with `NSObject`, and `std::os::darwin::cocoa` builds on it. This is what
makes a native macOS GUI shim feasible.

## 21.6 Writing a binding

A workable shape, taking zlib as the example:

```c3
module zlib;

// 1. Opaque handles rather than mirrored structs where possible.
typedef ZStream = void;

// 2. Constants as a constset, not loose consts.
constset ZResult : inline CInt
{
    OK            = 0,
    STREAM_END    = 1,
    NEED_DICT     = 2,
    ERRNO         = -1,
    STREAM_ERROR  = -2,
    DATA_ERROR    = -3,
    MEM_ERROR     = -4,
}

// 3. Raw declarations, private.
extern fn CInt compress2(char* dest, CULong* dest_len,
                         char* source, CULong source_len,
                         CInt level) @private @link("z");

extern fn CULong compressBound(CULong source_len) @private @link("z");

// 4. Faults for the C error codes.
excuse { COMPRESS_FAILED, OUT_OF_MEMORY, BAD_DATA }

// 5. A C3-shaped wrapper: slices in, optionals out, allocator explicit.
<*
 Compress a buffer.

 @param [&inout] allocator : "allocator for the result"
 @param [&in] data : "the bytes to compress"
 @param level : "0-9, higher is smaller and slower"
 @return "a newly allocated compressed buffer; the caller frees it"
 @return? COMPRESS_FAILED, OUT_OF_MEMORY
 @require level >= 0 && level <= 9 : "level must be 0-9"
*>
fn char[]? compress(Allocator allocator, char[] data, CInt level = 6)
{
    CULong bound = compressBound((CULong)data.len);
    char[] out = allocator::new_array(allocator, char, (usz)bound);

    CULong out_len = bound;
    CInt result = compress2(out.ptr, &out_len, data.ptr, (CULong)data.len, level);

    if (result != ZResult.OK)
    {
        allocator::free(allocator, out.ptr);
        switch (result)
        {
            case ZResult.MEM_ERROR:  return OUT_OF_MEMORY~;
            case ZResult.DATA_ERROR: return BAD_DATA~;
            default:                 return COMPRESS_FAILED~;
        }
    }

    return out[:(usz)out_len];
}
```

The principles, which are what distinguishes a binding people want to use from a
thin wrapper:

1. **`extern` declarations are `@private`.** They are implementation detail.
2. **Slices, not pointer+length.** `char[] data`, never `char* data, usz len`.
3. **Optionals, not error codes.** Translate C's integers into faults at the
   boundary, once.
4. **Allocator explicit, allocator first.** The caller decides where the result
   lives.
5. **Contracts on the public surface**, including who frees the result.
6. **`$assert` any layout you depend on.**

Do that once, in the binding, and the rest of your program never sees C's
conventions.

---

Next: [Standard Library Tour](22-standard-library-tour.md)
