# Appendix D — Operators and Precedence

`c3c --list-operators` and `c3c --list-precedence` print the authoritative lists for
your compiler.

---

## D.1 Precedence, tightest first

From the compiler's precedence table:

| # | Level | Operators | Associativity |
|---|---|---|---|
| 1 | primary | literals, identifiers, `(...)` | — |
| 2 | call | `.` `()` `[]` postfix `++` `--` `!!` `!` `~` | left |
| 3 | unary | prefix `!` `-` `+` `~` `*` `&` `&&` prefix `++` `--` `(type)` | right |
| 4 | multiplicative | `*` `/` `%` | left |
| 5 | shift | `<<` `>>` | left |
| 6 | bit | `^` `\|` `&` | left |
| 7 | orelse | `??` `?:` | left |
| 8 | additive | `+` `-` `+++` | left |
| 9 | relational | `<` `>` `<=` `>=` `==` `!=` | left |
| 10 | and | `&&` `&&&` | left |
| 11 | or | `\|\|` `\|\|\|` | left |
| 12 | ternary | `? :` | right |
| 13 | assignment | `=` `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` `+++=` | right |

## D.2 Differences from C — read this before porting

C3 reorganised C's precedence. `& ^ |` sit on a **single** level above `+ -`, and
the shifts sit above that; C puts both groups *below* additive arithmetic and gives
`&`, `^`, `|` three separate levels.

The practical behaviour splits into two cases.

### Cases C3 rejects — mixing bitwise operators, or bitwise with comparison

These are **compile errors**, not silent reinterpretations:

```c3
int  r = 1 | 2 ^ 3;              // error
int  r = 1 & 2 | 3;              // error
bool b = flags & MASK == MASK;   // error
```

```
error: You need to add explicit parentheses to clarify precedence.
```

So C's most notorious precedence wart — `a & b == c` parsing as `a & (b == c)` —
cannot occur in C3. You are required to say which you meant.

### Cases that differ silently — bitwise or shift mixed with `+`/`-`

These compile and give different answers from C. All three rows were measured, not
inferred:

| Expression | C3 | C |
|---|---|---|
| `1 + 2 ^ 3` | **2** — `1 + (2^3)` | 0 — `(1+2)^3` |
| `1 << 2 + 3` | **7** — `(1<<2) + 3` | 32 — `1 << (2+3)` |
| `8 >> 1 + 1` | **5** — `(8>>1) + 1` | 2 — `8 >> (1+1)` |
| `1 + 2 & 3` | `1 + (2&3)` | `(1+2) & 3` |

**When porting C, the expressions to audit are the ones that mix shifting or masking
with addition** — bit-packing and offset arithmetic especially. Redundant
parentheses stay correct in both languages, so adding them is always safe.

### `??` and `?:` bind tighter than `+` and `-`

```c3
a ?? b + c      // (a ?? b) + c
```

> **Changed in 0.8**: this was the other way round before. Older C3 code that
> relied on the old precedence changes meaning.

---

## D.3 Operators C3 has and C does not

| Operator | Meaning | Chapter |
|---|---|---|
| `?` (type suffix) | optional type — `int?` | [12](12-optionals-and-faults.md) |
| `!` (postfix) | propagate a fault to the caller | [12](12-optionals-and-faults.md) |
| `!!` (postfix) | unwrap or panic | [12](12-optionals-and-faults.md) |
| `~` (postfix on a fault) | make a failing optional — `MY_FAULT~` | [12](12-optionals-and-faults.md) |
| `??` | substitute a value if an optional failed | [12](12-optionals-and-faults.md) |
| `?:` | elvis — use the condition as the value if truthy | [11](11-statements.md) |
| `&&&` | non-short-circuiting logical AND | below |
| `\|\|\|` | non-short-circuiting logical OR | below |
| `???` | compile-time ternary | below |
| `+++` | compile-time concatenation | [16](16-compile-time.md) |
| `+++=` | compile-time concatenating assignment | [16](16-compile-time.md) |
| `..` | inclusive range, in slicing and `case` | [6](06-arrays-slices-vectors.md) |
| `:` (in a subscript) | start-plus-length slicing — `a[1:3]` | [6](06-arrays-slices-vectors.md) |
| `^` (in a subscript) | index from the end — `a[^1]` | [6](06-arrays-slices-vectors.md) |
| `::` | module path separator | [13](13-modules.md) |
| `.[i]` | index through a pointer-to-array | [5](05-types.md) |
| `&&` (prefix) | address of a temporary | below |
| `=>` | expression body, in `fn` and `macro` | [10](10-functions.md) |
| `$$`, `$`, `#`, `@` prefixes | builtins, compile-time, macro-expression, macro | [4](04-lexical-structure.md) |

### `&&&` and `|||`

Non-short-circuiting variants, which evaluate both sides and are usable in
compile-time constant expressions where a short-circuit would stop evaluation:

```c3
macro bool is_struct_with_default_print($Type)
{
    return ($Type::kind == STRUCT ||| $Type::kind == BITSTRUCT)
        &&& !$defined($Type.to_format)
        &&& !$defined($Type.to_constant_string);
}
```

That is from the standard library's formatter. In compile-time code the
non-short-circuiting form is often what you want, because you need every operand
actually evaluated.

### `???`

The compile-time ternary:

```c3
alias CChar = $$C_CHAR_IS_SIGNED ??? ichar : char;

macro @addr(#val) => $defined(&#val) ??? &#val : &&#val;
```

### `&&` as a prefix operator

`&x` takes the address of an lvalue; `&&x` takes the address of a *temporary*,
materialising one if necessary:

```c3
int* p = &&compute();        // a temporary holds the result
```

> **Fixed in 0.8.7**: `&&a` behaved like `&a` and did not take a temporary address.
> `&&` on a typed constant returned the constant's own read-only storage rather than
> a temporary copy — including in global and `static` initialisers — and `&&` in an
> enum associated value created a new copy on every use. If you use `&&`, 0.8.7 is
> the version you want.

---

## D.4 Operators C has and C3 does not

| C | C3 equivalent |
|---|---|
| `->` | `.` — auto-dereferences |
| `,` (comma operator, in general expressions) | only in `for` init/increment |
| `sizeof(T)` | `T::size` |
| `sizeof expr` | `@sizeof(expr)` |
| `_Alignof(T)` | `T::alignment` |
| `goto` | labelled `break`, or `nextcase` |
| octal `0777` | `0o777` |
| `\101` (octal escape) | `\x41` |

---

## D.5 Overloadable operators

Only these can be given new meaning for your types:

```
[]  &[]  []=  len
~   - (unary)
+   -   *   /   %   &   |   ^   <<  >>
==  <
+=  -=  *=  /=  %=  &=  |=  ^=  <<=  >>=
```

`@operator(==)` also provides `!=`; `@operator(<)` also provides `<=`, `>` and `>=`.

Reversible with `@operator_r` / `@operator_s`:
`+ - * / % & | ^ << >> == <`.

**Not overloadable**: `&&`, `||`, `!`, `!=`, `>`, `>=`, `<=`, `?:`, `??`, `.`, `=`,
`()`, and ranged slicing. Precedence and associativity cannot be changed.

See [Ch. 18](18-operator-overloading.md), which also covers why overloading `^` for
exponentiation is a precedence trap.

---

## D.6 Full token list

Every operator token the lexer recognises, at 0.8.7:

```
&   @   ~   |   ^   :   ,   /   $   .   ;   =   >   #   {   [   <   (
-   %   !   +   ?   }   ]   )   *   _
&&  ->  !!  &=  |=  ^=  $$  &&& |||  +++ +++=  ??? /=  ..  ?:
==  >=  =>  <=  [<  -=  --  *=  %=  !=  ||  +=  ++  ??  >]  ::
<<  >>  ... <<= >>=
<*  *>
```

`[<` and `>]` delimit vector types (`int[<4>]`); `<*` and `*>` delimit doc
comments.

---

[Back to the index](README.md) · Next: [Appendix E — Migrating from 0.7 to 0.8](appendix-e-migration.md)
