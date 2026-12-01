# 23. Testing and Benchmarking

Testing is built into the compiler. There is no framework to choose, no test runner
to wire up, and no separate build configuration — you mark a function `@test` and
run `c3c test`.

## 23.1 Writing a test

```c3
module mylib::tests;

import std::core::test;
import mylib;

fn void addition_works() @test
{
    test::eq(4, mylib::add(2, 2));
}

fn void handles_zero() @test
{
    test::eq(0, mylib::add(0, 0));
}
```

```sh
c3c test
```

Test functions take no parameters, return `void`, and may live anywhere the compiler
compiles — conventionally in `test/`, which `c3c init` creates and
`test-sources` points at.

`assert` works in a test, but the `test::` macros give better failure messages
because they print both values:

```c3
assert(result == 4);                  // "assertion failed"
test::eq(4, result);                  // "expected 4, got 5"
```

## 23.2 The assertion macros

```c3
import std::core::test;

test::eq(expected, actual)
test::ne(a, b)
test::gt(a, b)        // a > b
test::ge(a, b)        // a >= b
test::lt(a, b)        // a < b
test::le(a, b)        // a <= b

test::eq_approx(a, b)                    // floats
test::eq_approx(a, b, places: 3)         // to 3 decimal places

test::@check(condition, "format", args...)   // arbitrary condition, custom message

test::@error(expr)                       // expr must return SOME fault
test::@error(expr, EXPECTED_FAULT)       // expr must return THIS fault
```

The library's own worked example, which is a good template:

```c3
module sample::m;
import std::io;

excuse DIVISION_BY_ZERO;

fn double? divide(int a, int b)
{
    if (b == 0) return DIVISION_BY_ZERO~;
    return (double)a / (double)b;
}

fn void test_div() @test
{
    test::eq(2, divide(6, 3)!!);
    test::ne(1, 2);
    test::ge(3, 3);
    test::gt(2, divide(3, 3)!!);
    test::lt(2, 3);
    test::le(2, 3);
    test::eq_approx(divide(1, 3)!!, 0.333, places: 3);
    test::@check(2 == 2, "divide: %d", divide(6, 3)!!);
    test::@error(divide(3, 0));
    test::@error(divide(3, 0), DIVISION_BY_ZERO);
}
```

`test::@error` is the one worth noting: it asserts that an expression *fails*, and
optionally that it fails with a specific fault. Testing the error paths of a
fallible function is otherwise fiddly, because you have to catch the fault yourself
and then assert you caught the right one.

`@check` takes the condition as a `#` parameter and expands it as text, so the
failure message shows the source of the condition, not just `false`.

## 23.3 Setup and teardown

```c3
Database* db;

fn void setup()
{
    db = database::open_in_memory()!!;
}

fn void teardown()
{
    db.close();
}

fn void query_returns_rows() @test
{
    test::@setup(&setup, &teardown);

    Row[] rows = db.query("SELECT 1")!!;
    test::eq(1, rows.len);
}
```

`@setup` registers both functions and runs the setup immediately; the teardown runs
when the test finishes. The teardown argument is optional.

Note that this is per-test, called inside the test body, rather than a declarative
fixture attached to a module. If several tests share a fixture, the usual shape is a
small helper:

```c3
macro with_db(; @body)
{
    test::@setup(&setup, &teardown);
    @body();
}
```

## 23.4 Running tests

```sh
c3c test                          # project
c3c test mytarget                 # a specific target
c3c compile-test file1.c3 file2.c3  # loose files
```

Useful flags:

| Flag | Effect |
|---|---|
| `--test-filter <pattern>` | run only matching tests |
| `--test-breakpoint` | trigger a debugger breakpoint on failure |
| `--test-nosort` | do not sort the tests |
| `--test-noleak` | disable leak detection |
| `--test-show-output` / `--test-nocapture` | let tests print as they run |
| `--test-quiet` | no full names; output only on failure |
| `--test-log-level=<verbose\|debug\|info\|warn\|error\|critical>` | set log priority |
| `--suppress-run` | build the test binary without running it |

By default stdout is captured per test and shown only for failures, which keeps a
passing run quiet. `--test-show-output` when you are debugging with `printn`.

### Leak detection is on by default

`c3c test` runs each test under a tracking allocator and fails the test if it leaks.
This is a genuinely good default — it means every test is also a memory test, with
no extra work — and `--test-noleak` turns it off if you have a deliberate
allocation that outlives a test.

To assert leak-freedom for a specific scope rather than a whole test:

```c3
fn void no_leaks_here() @test
{
    mem::@assert_leak()
    {
        char[] buf = mem::new_array(char, 100);
        free(buf);
    };
}
```

And to see what a scope allocated:

```c3
mem::@report_heap_allocs_in_scope()
{
    do_work();
};
```

## 23.5 Testing with allocators

Because allocators are values, a test can substitute one. Two patterns worth
knowing.

**Make failures happen.** Wrap an allocator so the nth allocation fails, and check
your error paths actually work:

```c3
fn void handles_oom() @test
{
    FailingAllocator fa;
    fa.init(mem, fail_after: 3);

    mem::@scoped(&fa)
    {
        test::@error(build_large_structure());
    };
}
```

This is hard in C and easy here, because `mem::@scoped` redirects allocation inside
code that does not take an allocator parameter.

**Keep tests independent of the heap.** An arena per test, reset at the end, makes
tests immune to allocation-order effects:

```c3
fn void isolated() @test
{
    char[1 << 16] backing;
    ArenaAllocator arena;
    arena.init(backing[..]);

    mem::@scoped(&arena)
    {
        // ... everything allocated here disappears with the stack frame
    };
}
```

## 23.6 Benchmarks

Same mechanism, different attribute:

```c3
fn void bench_parse() @benchmark
{
    @pool()
    {
        parse(SAMPLE_INPUT);
    };
}
```

```sh
c3c benchmark                     # project
c3c compile-benchmark file.c3     # loose files
c3c benchmark --benchmark-csv-report
```

The CSV report is what you want for tracking performance over time in CI.

Two things to get right or the numbers are meaningless:

**Build with optimisation.** A benchmark at `-O0` measures the bounds checks.

```sh
c3c benchmark -O3
```

But remember from [Ch. 2](02-getting-started.md) that `-O2` and above also turn
*off* safety checks — so benchmark at `-O3` and test at `-O1`. They are different
runs for different purposes.

**Keep the work from being optimised away.** If nothing consumes the result, LLVM
will delete the computation:

```c3
fn void bench_hash() @benchmark
{
    ulong total;
    for (int i = 0; i < 1000; i++)
    {
        total += hash::fnv64a(DATA);
    }
    $$expect(total != 0, true);     // force the result to be observed
}
```

## 23.7 How the runner works

Worth a paragraph because it explains the design. The compiler collects the test and
benchmark functions into compile-time lists:

```c3
$$TEST_NAMES      // String[] of every @test function's name
$$TEST_FNS        // the function pointers
$$BENCHMARK_NAMES
$$BENCHMARK_FNS
```

`std::core::runtime` is an ordinary C3 module that walks those lists. So the test
runner is written in C3, not built into the compiler — and you can replace it:

```sh
c3c test --testfn my_runner
```

```json
{ "testfn": "my_runner" }
```

That is how you integrate with an external reporting format, or run tests in an
environment where the default runner's assumptions do not hold.

## 23.8 Practice

**Test the generic instantiations you actually use.** A generic module that is never
instantiated is barely type-checked ([Ch. 19](19-generics.md)). A test that
instantiates `List{MyType}` is sometimes the only thing compiling that code at all.

**Test the fault paths with `test::@error`.** The return type tells you a function
can fail; only a test tells you it fails *correctly*.

**Run the suite at `-O1`, not `-O2`.** Contracts, bounds checks and `assert` are all
live at `-O1` and gone at `-O2`. A green suite at `-O2` has not exercised them.

**Let the leak checker work for you.** It is on by default; do not reach for
`--test-noleak` to make a failing test pass.

**Occasionally run under a sanitizer:**

```sh
c3c test --sanitize=address
```

Too slow for every run, right for CI.

**A reasonable CI matrix:**

```sh
c3c test -O1                       # correctness, with all checks live
c3c test -O3                       # catches checks-dependent behaviour
c3c test --sanitize=address        # memory errors the tracker cannot see
c3c benchmark -O3 --benchmark-csv-report
```

---

Next: [The Build System](24-build-system.md)
