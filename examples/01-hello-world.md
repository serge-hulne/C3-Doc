# Example 1 — Hello, World

The smallest complete C3 program, and what each line is doing.

## Source

`hello.c3`

```c3
import std::io;

fn void main()
{
    io::printn("Hello, World!");
}
```

## Build and run

```sh
c3c compile-run hello.c3
```

```
Program linked to executable 'hello'.
Launching hello...
Hello, World!
```

## Line by line

### `import std::io;`

Makes the `std::io` module available. After this, the module's **last path segment**
becomes a usable prefix, so `io::printn` resolves to `std::io::printn`.

There is no header file, no include guard, and no link step to configure. The
standard library ships inside the compiler.

→ [Ch. 13 — Modules](../13-modules.md)

### `fn void main()`

`fn` introduces a function; the return type comes next, then the name, then the
parameters.

Write `()` for no parameters, never `(void)` — `void` is not a parameter type in C3.

Five signatures are accepted for `main`:

```c3
fn void main()
fn int  main()
fn void main(String[] args)
fn int  main(String[] args)
fn int  main(CInt argc, char** argv)     // C-style; the int return is required
```

`main` may not return an optional. If you want `!` propagation at the top level, see
[example 4](04-errors.md).

→ [Ch. 10 — Functions](../10-functions.md)

### `io::printn("Hello, World!");`

Prints the argument followed by a newline. The naming is systematic across the io
module:

| Function | Does |
|---|---|
| `io::print(x)` | print, no newline |
| `io::printn(x)` | print with a newline |
| `io::printf(fmt, args...)` | formatted, no newline |
| `io::printfn(fmt, args...)` | formatted with a newline |
| `io::eprint`, `io::eprintn`, `io::eprintf`, `io::eprintfn` | the same, to stderr |

The `n` suffix means "newline", and it is the one you want by default.

`printn` takes any single value, not just a string:

```c3
io::printn(42);
io::printn(3.14);
io::printn(true);
io::printn(some_struct);     // field dump: { name: Ash, age: 15 }
```

→ [Ch. 22 — Standard Library Tour](../22-standard-library-tour.md)

## Two things worth noticing

**There is no `module` declaration.** A file without one belongs to an implicit
module named after the file. That is fine for a one-file program and a bad habit for
anything larger, because the implicit name is not something you control.

The version `c3c init` generates is explicit:

```c3
module hello;

import std::io;

fn int main(String[] args)
{
    io::printn("Hello, World!");
    return 0;
}
```

**`::` is not `.`.** `io::printn` is a path into a module; `point.x` is member
access. They are never interchangeable, which means you can always tell a namespace
lookup from a field access by eye. `::` is also what type properties use —
`int::size` — see [Ch. 5](../05-types.md).

## Using the arguments

```c3
module hello;

import std::io;

fn int main(String[] args)
{
    io::printfn("program: %s", args[0]);
    io::printfn("argument count: %d", args.len);

    foreach (i, arg : args[1..])
    {
        io::printfn("  [%d] %s", i, arg);
    }

    return 0;
}
```

```sh
c3c compile-run hello.c3 -- one two three
```

```
program: ./hello
argument count: 4
  [0] one
  [1] two
  [2] three
```

`args` is a `String[]` — a slice, so `args.len` is always correct and there is no
separate `argc` to keep in step. `args[1..]` slices off the program name; the bounds
are **inclusive**, but with the end omitted it means "to the end".

Note `--` on the command line: arguments after it go to your program rather than to
`c3c`.

→ [Ch. 6 — Arrays, Slices and Vectors](../06-arrays-slices-vectors.md)

---

Next: [Values and Types](02-values-and-types.md)
