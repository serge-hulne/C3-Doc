# 4. Lexical Structure

## 4.1 Comments

```c3
// Line comment.

/* Block comment,
   which /* nests properly */ unlike C's. */

<*
 Doc comment. Attaches to the declaration that follows,
 and is where contracts live.
*>
fn void documented() { }
```

Three kinds, and the third is the one that is new.

**Block comments nest.** `/* a /* b */ c */` is a single comment in C3. In C the
first `*/` closes it and `c */` is a syntax error. This means you can comment out a
region that already contains block comments.

**`<* ... *>` is a doc comment** and is a real syntactic element, not a convention.
It attaches to the following declaration and may contain contract directives
(`@param`, `@require`, `@ensure`, `@return`) which the compiler *acts on*. It is also
what `c3c docgen` reads.

> **Different from C and most other languages**: `/** ... */` is *not* a doc comment
> in C3. It is an ordinary block comment that happens to start with an extra
> asterisk. Javadoc/Doxygen-style comments are ignored entirely — no contracts, no
> `docgen` output. If you are porting a codebase that uses them, they will silently
> do nothing.

Doc comments can attach to struct members, enum values and fault declarations too,
not just functions:

```c3
constset CompileFlags
{
    <* Enable POSIX Extended Regular Expression syntax. *>
    EXTENDED    = 1 << 0,

    <* Perform case-insensitive matching. *>
    IGNORE_CASE = 1 << 1,
}
```

See [Ch. 17](17-contracts.md) for the full directive set.

## 4.2 Identifiers

C3's lexer classifies an identifier by its *shape*, and that classification is part
of the grammar. This is the key structural difference from C's grammar, so it is
worth stating precisely.

| Shape | Token class | Example | Legal for |
|---|---|---|---|
| begins with lowercase or `_` | `IDENT` | `my_value`, `_x` | functions, variables, parameters, struct fields, module path segments |
| begins uppercase, contains ≥1 lowercase | `TYPE_IDENT` | `MyType`, `Ab` | types |
| begins uppercase, contains no lowercase | `CONST_IDENT` | `MAX_SIZE`, `RED` | constants, enum values, faults, feature flags |

The rules are enforced by the parser, with dedicated error messages:

```c3
struct person { }       // error: Names of structs must start with an uppercase letter.
fn void DoThing() { }   // error: ...the function name does not start with a lower case.
module MyModule;        // error: The module name must consist of only lower case letters, 0-9 and '_'.
int Count = 0;          // error: ...global variables need to start with lower case.
```

A type name must contain at least one lowercase letter. `FOO` is therefore always a
constant and never a type, and the parser never has to ask.

This is why C3 does not need C's "typedef problem". In C, `(x)*y` cannot be parsed
without knowing whether `x` is a type; in C3 the answer is visible in the spelling.

### Sigil-prefixed identifiers

Three prefixes create additional classes:

| Prefix | Classes | Example | Meaning |
|---|---|---|---|
| `$` | `$ident`, `$Type`, `$CONST` | `$i`, `$Type`, `$MAX` | compile-time variable, type or constant |
| `#` | `#ident` | `#expr` | macro parameter taken as an unevaluated expression |
| `@` | `@ident`, `@Type`, `@CONST` | `@swap`, `@Json` | macro, or attribute macro |

```c3
macro void @swap(#x, #y)        // @ for the macro name, # for by-reference args
{
    var t = #x;
    #x = #y;
    #y = t;
}

macro usz size_of($Type)        // $Type is a compile-time type parameter
{
    return $Type::size;
}
```

The `@` prefix on a macro name is a convention with teeth: a macro declared as
`@name` *must* be called as `@name(...)`, and one declared without it is called
without it. The idiom is to use `@` when the macro does something a function could
not — takes a block, mutates its arguments, declares variables in the caller's
scope — so that the call site warns you. See [Ch. 15](15-macros.md).

### Module paths

Module path segments must be all-lowercase (letters, digits, `_`), separated by `::`:

```c3
module std::collections::list;
module my_app::net::http;
```

`::` is *only* a path separator. `.` is *only* member access. They are never
interchangeable, which means you can always tell a namespace lookup from a field
access by eye.

## 4.3 Integer literals

```c3
int dec  = 1234;
int hex  = 0xFF;          // or 0XFF
int oct  = 0o777;         // NOT 0777 — see below
int bin  = 0b1010_1010;

int big  = 1_000_000;     // _ allowed anywhere between digits
int grouped = 0xDEAD_BEEF;
```

> **Different from C**: a leading zero is *not* octal. `0777` is seven hundred and
> seventy-seven. Octal requires the explicit `0o` prefix. This removes one of C's
> genuinely bad design decisions, and silently changes the meaning of any literal
> you copy from C that has a leading zero. Check your file permission constants.

Underscores are ignored and may appear between any two digits, in any base.

### Type of an integer literal

An integer literal is `int` unless it does not fit, in which case it widens to the
smallest type that holds it. The literal is signed unless written with an unsigned
suffix.

```c3
int a    = 5;              // int
long b   = 10_000_000_000; // too big for int, so long
uint c   = 0xFFu;          // u suffix
long d   = 42L;
```

The accepted suffixes, case-insensitive, are:

| Suffix | Effect |
|---|---|
| `u` | unsigned |
| `l`, `ll` | long |
| `ul`, `ull` | unsigned long |
| `f` | float (floating-point literals only) |
| `d` | double (floating-point literals only) |

A literal may not end in `_`, and an integer suffix on a floating-point literal is
an error.

> **Changed in 0.8**: the explicit-width suffixes `i8`, `i16`, `i32`, `i64`, `u8`,
> `u16`, `u32`, `u64` were **removed**. Code using `0xff_u32` or `9999i64` — which
> appears in 0.6/0.7-era tutorials — no longer compiles. Use a cast or let the
> assignment target drive the type:
>
> ```c3
> uint c = 0xFF;           // fine, inferred from the target
> uint c = (uint)0xFF;     // explicit
> uint c = 0xFFu;          // the surviving suffix
> ```
>
> 0.8 also changed literal typing to match C semantics more closely, and replaced
> signedness promotion with value promotion, so small unsigned types now promote to
> `int` rather than `uint`.

## 4.4 Floating-point literals

```c3
float  f = 3.14;
double d = 2.718281828459;
double e = 1.5e10;
double h = 0x1.8p3;        // hex float, as C99
float  g = 1.0f;           // f suffix forces float
```

A floating-point literal is `double` by default; the `f` suffix makes it `float`.
When immediately assigned, the target type wins.

## 4.5 Character literals

This is a C3 extension with a real use, and it surprises people.

```c3
char   c1 = 'A';            // 1 byte  → char
ushort c2 = 'AB';           // 2 bytes → ushort
uint   c4 = 'ABCD';         // 4 bytes → uint
ulong  c8 = 'ABCDEFGH';     // 8 bytes → ulong
uint128 c16 = 'ABCDEFGHIJKLMNOP';   // 16 bytes → uint128
```

A multi-character literal packs its bytes into an integer of the matching width,
big-endian in source order. Widths of 1, 2, 4, 8 and 16 bytes are supported. The
classic use is four-character codes in binary file formats:

```c3
const uint RIFF_MAGIC = 'RIFF';
const uint QOI_MAGIC  = 'qoif';

if (header.magic != RIFF_MAGIC) return BAD_FORMAT~;
```

Compare the C equivalent, which is a macro and implementation-defined:

```c
#define FOURCC(a,b,c,d) (((uint32_t)(a)<<24)|((b)<<16)|((c)<<8)|(d))
```

A multi-character literal may not contain Unicode characters — the compiler rejects
it explicitly.

### Escape sequences

The complete set accepted in character and string literals:

| Escape | Value |
|---|---|
| `\a` | bell, 0x07 |
| `\b` | backspace, 0x08 |
| `\e` | escape, 0x1B |
| `\f` | form feed, 0x0C |
| `\n` | newline, 0x0A |
| `\r` | carriage return, 0x0D |
| `\t` | tab, 0x09 |
| `\v` | vertical tab, 0x0B |
| `\0` | NUL |
| `\\` | backslash |
| `\'` | single quote |
| `\"` | double quote |
| `\xHH` | one byte, two hex digits |
| `\uHHHH` | Unicode codepoint, 4 hex digits, encoded UTF-8 |
| `\UHHHHHHHH` | Unicode codepoint, 8 hex digits, encoded UTF-8 |

`\e` for ESC is not standard C but is widely supported as an extension; C3 makes it
official, which matters when you are writing ANSI escape sequences.

Note there is no octal escape (`\101`), consistent with dropping octal literals.

## 4.6 String literals

```c3
String plain = "Hello, World!";
String multi = "line one\nline two";

String adjacent = "concatenated "
                  "automatically";      // as in C
```

The type of a string literal is `String`, which is a slice (`char[]`) — pointer plus
length — not a pointer. See [Ch. 7](07-strings.md).

### Raw strings

Backticks suppress all escape processing:

```c3
String path    = `C:\Users\serge\code`;     // no escaping needed
String pattern = `\d+\.\d+`;                // regex, readable
```

Inside a raw string a literal backtick is written as two backticks.

This is what you want for Windows paths, regular expressions, and embedded code in
other languages.

### Hex and base64 byte arrays

Two prefixes build `char[]` data directly, at compile time:

```c3
char[*] key    = x"4E6F7420612070617373776F7264";
char[*] packed = b64"QzMgaXMgbmVhdA==";
```

```c3
// also valid with ' or ` delimiters
char[*] a = x'DEADBEEF';
char[*] b = x`CAFE BABE`;    // whitespace is ignored in hex arrays
```

These are useful for test vectors, embedded keys, magic headers and lookup tables
where writing `{ 0x4E, 0x6F, ... }` by hand is noise. The result is a compile-time
constant byte array, not a runtime decode.

For embedding an actual file, use `$embed` — see [Ch. 16](16-compile-time.md).

## 4.7 Keywords

The complete reserved-word list at 0.8.7.

### Declarations

```
module  import  fn  macro  const  alias  typedef  struct  union  enum
bitstruct  interface  attrdef  attrmacro  faultdef  excuse  constdef
constset  extern  static  tlocal  inline  var
```

### Statements

```
if  else  for  foreach  foreach_r  while  do  switch  case  default
break  continue  return  defer  nextcase  assert  asm  catch  try
```

### Types

```
void  bool  char  ichar  short  ushort  int  uint  long  ulong
int128  uint128  float  double  float16  float128  bfloat
sz  usz  iptr  uptr  any  fault  typeid  untypedlist
```

### Literals and operators

```
true  false  null  lengthof
```

### Compile-time

```
$assert  $case  $default  $defined  $echo  $else  $embed  $endfor
$endforeach  $endif  $endswitch  $error  $eval  $exec  $expand
$feat  $feature  $for  $foreach  $if  $include  $reflect  $stringify
$switch  $Typefrom  $Typeof  $vaarg
```

### Notes on near-synonyms

A few declarations have two accepted spellings, because 0.8 introduced new ones
without removing the old. The stdlib at 0.8.7 uses the newer form throughout, and
so does this manual:

| Preferred (0.8.5+) | Also accepted | Declares |
|---|---|---|
| `excuse` | `faultdef` | fault constants |
| `constset` | `constdef` | a set of named constants as a type |
| `attrmacro` | `attrdef` | an attribute macro |

`excuse` additionally supports a braced multi-declaration form that `faultdef`
originally did not:

```c3
excuse OUT_OF_MEMORY;
excuse { OUT_OF_MEMORY, INVALID_ALLOC_SIZE }
```

> **Changed in 0.8**: `distinct` was renamed `typedef`, and `def` was renamed
> `alias`. Neither old spelling is accepted any more. See
> [Appendix E](appendix-e-migration.md).

## 4.8 Statement termination and braces

Semicolons terminate statements, as in C. Braces delimit blocks, as in C. Two
divergences:

**No semicolon after a type declaration.**

```c3
struct Person
{
    int age;
}                 // no semicolon here
```

**A macro call used as a statement needs its semicolon, even with a trailing block.**

```c3
@pool()
{
    // ...
};                // the ; is required — this is an expression statement
```

This trips people up constantly. `@pool() { ... }` is a *macro call* whose last
argument happens to be a block; it is not a control-flow construct like `if`. The
statement therefore ends with `;` like any other call. The same applies to any macro
taking a `@body` parameter.

---

Next: [Types](05-types.md)
