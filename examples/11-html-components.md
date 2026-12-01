# Example 11 — Type-Safe HTML Generation

Building HTML by composing functions instead of interpolating strings. This is the
most idiomatic C3 of the eleven examples — it leans on variadic constructors, the
temp allocator, `OutStream`, and a struct-of-options parameter, and each of those is
doing real work.

The code is a real `C3Mponents` project, inspired by Go's
[gomponents](https://github.com/maragudk/gomponents).

## What it looks like to use

```c3
fn Node* greeting_card(String name, bool is_admin)
{
    return html::div(
        html::class_attr("card"),
        html::h2(c3mponents::text(name)),
        c3mponents::if_node(is_admin, html::span(
            html::class_attr("badge"),
            c3mponents::text("Admin"),
        )),
    );
}
```

```html
<div class="card"><h2>Alice</h2><span class="badge">Admin</span></div>
```

The compiler checks the structure, the editor autocompletes the element names, and
escaping is on by default. Compare the string-template equivalent, where a typo in
`</div>` is a runtime problem and `name` is an XSS hole unless you remember to
escape it.

## The node type

`src/node.c3`

```c3
module c3mponents;

import std::core::dstring;

enum NodeKind : char
{
    ELEM,       // <div class="foo">...</div>
    ATTR,       // class="foo"
    ATTR_BOOL,  // required
    TEXT,       // HTML-escaped text
    RAW,        // unescaped
    GROUP,      // transparent collection
    DOCTYPE,    // <!doctype html> + first child
    NONE        // nothing — used for conditionals
}

struct Node
{
    NodeKind kind;
    String name;       // tag name (ELEM) or attribute name (ATTR, ATTR_BOOL)
    String content;    // text (TEXT, RAW) or attribute value (ATTR)
    Node*[] children;  // ELEM, GROUP, DOCTYPE
}
```

One struct for eight node kinds, discriminated by the enum. `enum NodeKind : char`
sets the backing type to one byte, so `Node` stays small.

This is the tagged-union pattern without a union: all three payload fields exist in
every node and some are unused. That trades a little memory for a lot of
simplicity, and since every node is temp-allocated and short-lived, it is the right
trade here. A `union` would save 16 bytes per node and cost a layer of access.

→ [Ch. 8 — Structs, Unions, Enums](../08-aggregate-types.md)

### `NONE` as the conditional

```c3
NONE        // Null/empty node (used for conditional rendering)
```

```c3
fn Node* if_node(bool cond, Node* node) => cond ? node : none();
```

Rather than a nullable child or a separate branch, a falsy condition produces a node
that renders as nothing. That is what lets `if_node(...)` sit inline in an argument
list, which is the whole reason the usage code reads well.

## Variadic constructors

`src/core.c3`

```c3
module c3mponents;

import std::core::mem;

fn Node* el(String tag, Node* ...children)
{
    Node* node = mem::tnew(Node);
    node.kind = ELEM;
    node.name = tag;
    if (children.len > 0)
    {
        Node*[] arr = mem::talloc_array(Node*, children.len);
        foreach (i, child : children) arr[i] = child;
        node.children = arr;
    }
    return node;
}

fn Node* attr(String name, String value)
{
    Node* node = mem::tnew(Node);
    node.kind = ATTR;
    node.name = name;
    node.content = value;
    return node;
}

fn Node* bool_attr(String name)
{
    Node* node = mem::tnew(Node);
    node.kind = ATTR_BOOL;
    node.name = name;
    return node;
}

fn Node* text(String t)
{
    Node* node = mem::tnew(Node);
    node.kind = TEXT;
    node.content = t;
    return node;
}
```

### `Node* ...children` — typed varargs

```c3
fn Node* el(String tag, Node* ...children)
```

A **typed** variadic: every argument must be a `Node*`, and `children` arrives as a
`Node*[]` slice. Type-safe, no runtime type information, and `children.len` is
available.

This is what makes nesting work:

```c3
html::div(
    html::class_attr("card"),
    html::h2(text("Alice")),
    html::p(text("Hello")),
)
```

C3 has three variadic forms and the choice matters:

| Form | Arguments | Use for |
|---|---|---|
| `Node* ...children` | all the same type, arrive as a slice | this |
| `args...` | each becomes an `any` | `io::printf` |
| `...` | raw C varargs | `extern` only |

→ [Ch. 10 — Functions](../10-functions.md)

### The copy loop is unnecessary

```c3
Node*[] arr = mem::talloc_array(Node*, children.len);
foreach (i, child : children) arr[i] = child;
node.children = arr;
```

The copy is needed, but the loop is not — `children` is already a slice, so:

```c3
Node*[] arr = mem::talloc_array(Node*, children.len);
arr[..] = children[..];
node.children = arr;
```

Range assignment copies the whole slice in one operation. Or let the standard library
do it:

```c3
node.children = mem::@tclone_slice(children);
```

**Why copy at all?** Because a vararg slice is backed by temporary storage for the
call, and the `Node` outlives that. Keeping `children` directly would leave
`node.children` pointing at a dead argument area. This is the escaping-view hazard
from [example 7](07-allocators.md), and the copy is the correct fix.

→ [Ch. 6 — Arrays and Slices](../06-arrays-slices-vectors.md)

### Everything is temp-allocated

```c3
Node* node = mem::tnew(Node);
```

Not `mem::new` — `mem::tnew`. Every node comes from the temp allocator, which is
why the whole library has **no `free` anywhere** and no destructor for a tree.

The header comment states the contract:

```c3
// All allocations use the temp allocator; wrap usage in @pool() for
// automatic memory management:
//
//   @pool() {
//       Node* page = html::html_el(...);
//       DString buf;
//       buf.tinit(4096);
//       page.render(&buf);
//       io::printn(buf.str_view());
//   };
```

This is exactly the right use of a pool. Building an HTML document is a burst of
hundreds of small, short-lived allocations with one shared lifetime — the worst case
for `malloc`/`free` and the best case for an arena. Nothing is freed individually;
the pool releases the lot at the closing brace.

**The constraint that comes with it**: a `Node*` tree must not escape its `@pool`.
Return a rendered `String` copied to the heap, never the tree. The library's
`to_string` returns a temp-allocated `String`, which means it too is pool-bound —
correct, and worth documenting loudly in the public API:

```c3
<*
 Render this node to a string.

 @return "a temp-allocated String, valid until the enclosing @pool() ends"
*>
fn String Node.to_string(Node* self)
```

→ [Ch. 14 — Memory and Allocators](../14-memory-and-allocators.md)

## Rendering

```c3
fn void Node.render(Node* self, DString* buf)
{
    if (self == null || self.kind == NONE) return;

    switch (self.kind)
    {
        case ELEM:
            buf.append_char('<');
            buf.append_string(self.name);
            // First pass: attributes, inside the opening tag
            foreach (child : self.children)
            {
                if (child != null) child.render_as(buf, true);
            }
            buf.append_char('>');
            if (!is_void_element(self.name))
            {
                // Second pass: elements, between the tags
                foreach (child : self.children)
                {
                    if (child != null) child.render_as(buf, false);
                }
                buf.append_string("</");
                buf.append_string(self.name);
                buf.append_char('>');
            }

        case ATTR:
            buf.append_char(' ');
            buf.append_string(self.name);
            buf.append_string("=\"");
            html_escape(self.content, buf);
            buf.append_char('"');

        case ATTR_BOOL:
            buf.append_char(' ');
            buf.append_string(self.name);

        case TEXT:
            html_escape(self.content, buf);

        case RAW:
            buf.append_string(self.content);

        case GROUP:
            foreach (child : self.children)
            {
                if (child != null) child.render_as(buf, false);
            }

        case DOCTYPE:
            buf.append_string("<!doctype html>");
            if (self.children.len > 0 && self.children[0] != null)
            {
                self.children[0].render(buf);
            }

        case NONE:
            // nothing
    }
}
```

### No `break` statements

Eight cases, no `break`. C3 has **no implicit fallthrough** — each `case` body ends
where the next begins. The `-Wimplicit-fallthrough` bug class does not exist.

The switch is also **exhaustive** over `NodeKind`, so there is no `default`. Add a
ninth node kind and this stops compiling until you handle it, which is the point.

→ [Ch. 11 — Statements](../11-statements.md)

### The two-pass trick

```c3
foreach (child : self.children) child.render_as(buf, true);    // attributes
buf.append_char('>');
foreach (child : self.children) child.render_as(buf, false);   // elements
```

HTML needs attributes inside the opening tag and elements between the tags, but the
constructor takes them intermixed:

```c3
html::div(html::class_attr("card"), html::h2(...))
```

So `render` walks the children twice, filtering by kind:

```c3
fn void Node.render_as(Node* self, DString* buf, bool attr_context)
{
    if (self == null || self.kind == NONE) return;

    // Groups expand in place, so attributes inside groups stay visible
    if (self.kind == GROUP)
    {
        foreach (child : self.children)
        {
            if (child != null) child.render_as(buf, attr_context);
        }
        return;
    }

    bool is_attr = self.kind == ATTR || self.kind == ATTR_BOOL;
    if (attr_context == is_attr) self.render(buf);
}
```

Two passes over a small array beats requiring callers to separate attributes from
children, and the API quality is worth the cost. The `GROUP` recursion is the
careful bit: a group has to be transparent in *both* passes, or attributes nested
inside one would be lost.

### Escaping by default

```c3
case TEXT:
    html_escape(self.content, buf);     // escapes & < > " '

case RAW:
    buf.append_string(self.content);    // does not
```

`text()` escapes; `raw()` does not and is named so you have to mean it. This is the
right default — the dangerous operation is the one you have to spell out.

## `DString` and `OutStream`

```c3
fn void Node.render(Node* self, DString* buf)
```

```c3
@pool()
{
    DString buf;
    buf.tinit(4096);          // temp-allocated, 4 KB initial capacity
    page.render(&buf);
    io::printn(buf.str_view());
};
```

`DString` is C3's growable string buffer. `tinit` makes it temp-backed, so it needs
no `free`, and the 4 KB hint avoids several reallocations.

`buf.str_view()` is a **borrowed** `String` over the buffer's bytes — no copy, and
invalid once `buf` is gone. `buf.copy_str(mem)` is the owning version.

### Taking `OutStream` instead

`DString` implements `OutStream`:

```c3
typedef DString (OutStream) = DStringOpaque*;
```

So the renderer could accept the interface rather than the concrete type:

```c3
fn void? Node.render_to(Node* self, OutStream out)
{
    io::fprintf(out, "<%s", self.name)!;
    // ...
}
```

and then write to anything:

```c3
page.render_to(io::stdout())!;          // straight to the terminal
page.render_to(&socket)!;                // straight to a client — no buffering
page.render_to(&buf)!;                   // still works for a DString
```

For a web server this is the version you want: rendering directly to the socket
avoids building the whole document in memory first. The cost is that every write can
fail, so the signature becomes `void?` and the body needs `!` — which is why the
original, which only ever targets a buffer, reasonably skips it.

→ [Ch. 20 — Interfaces and `any`](../20-interfaces-and-any.md),
[Ch. 7 — Strings](../07-strings.md)

## Struct-of-options parameters

`src/components.c3`

```c3
module c3mponents::components;

struct Html5Props
{
    String title;        // required
    String description;  // optional
    String language;     // optional, e.g. "en"
    Node*[] head;        // optional, extra <head> children
    Node*[] body;        // required
}

fn Node* html5(Html5Props p)
{
    return c3mponents::doctype(
        html::html_el(
            c3mponents::if_node(p.language.len > 0, html::lang(p.language)),
            html::head(
                html::meta(html::charset("utf-8")),
                html::meta(html::name("viewport"),
                           html::content("width=device-width, initial-scale=1")),
                html::title_el(c3mponents::text(p.title)),
                c3mponents::if_node(
                    p.description.len > 0,
                    html::meta(html::name("description"),
                               html::content(p.description))
                ),
                c3mponents::group(...p.head),
            ),
            html::body(
                c3mponents::group(...p.body),
            ),
        ),
    );
}
```

```c3
Node* page = components::html5({
    .title    = "My App",
    .language = "en",
    .body     = {
        html::h1(c3mponents::text("Hello!")),
    },
});
```

Several C3 features combining:

**Designated initialisers with zeroing.** Omitted fields are zero — `description` is
an empty `String`, `head` an empty slice. So "optional" needs no sentinel and no
separate overload.

**Testing presence by length.** `p.language.len > 0` rather than a null check,
because a zeroed `String` is a zero-length slice.

**Inferred compound literal.** `components::html5({ ... })` needs no `(Html5Props)`
prefix — the type comes from the parameter.

**Splatting a slice into varargs.** `c3mponents::group(...p.head)` passes every
element of the slice as a separate argument. That is what lets a caller supply a
variable number of head elements.

This is the alternative to many optional parameters, and it scales better: adding a
field does not change any existing call site.

An improvement worth making — document and check the required fields:

```c3
<*
 Build a complete HTML5 document.

 @param p : "document properties; `title` and `body` are required"
 @require p.title.len > 0 : "an HTML5 document needs a title"
*>
fn Node* html5(Html5Props p)
```

→ [Ch. 8](../08-aggregate-types.md), [Ch. 17 — Contracts](../17-contracts.md)

## Module structure

```c3
module c3mponents;                   // Node, el, attr, text, raw, group, if_node
module c3mponents::html;             // div, span, h1..h6, class_attr, href, ...
module c3mponents::components;       // html5, higher-level helpers
```

```c3
import c3mponents;
import c3mponents::html;
import c3mponents::components;
```

| Import | Prefix | Holds |
|---|---|---|
| `c3mponents` | `c3mponents::` | core types and primitives |
| `c3mponents::html` | `html::` | every HTML5 element and attribute |
| `c3mponents::components` | `components::` | higher-level helpers |

Three layers: primitives, generated element wrappers, conveniences. A caller can
use the top layer and drop to `el("custom-element", ...)` when it needs to.

Note `html::class_attr` and `html::title_el` — `class` is not a C3 keyword, but
`title` collides with the element function, so the attribute and element versions
need distinguishing. Suffixing one is the pragmatic answer; `html::html_el` has the
same reason.

→ [Ch. 13 — Modules](../13-modules.md)

## What this example demonstrates

| Feature | Where |
|---|---|
| Typed varargs (`Node* ...children`) | `el` |
| Splatting a slice into varargs (`...p.head`) | `html5` |
| Enum with an explicit backing type | `NodeKind : char` |
| Exhaustive switch, no `default`, no `break` | `render` |
| Temp allocation throughout, no `free` | every constructor |
| `@pool` as the lifetime boundary | the usage contract |
| `DString` for buffered building | `render` |
| `OutStream` as an abstraction | the improvement suggested above |
| Designated initialisers as optional parameters | `Html5Props` |
| Zero-initialisation making optionals free | `p.description.len > 0` |
| Recursive methods on a tree | `render`, `render_as` |
| Layered modules | the three `c3mponents::*` modules |

## Suggested improvements, in order

1. **Replace the copy loop** with `arr[..] = children[..]` or `mem::@tclone_slice`.
2. **Document the pool contract** on every public function returning a `Node*` or a
   temp `String`, with `@return`.
3. **Add an `OutStream` renderer** so a server can stream rather than buffer.
4. **Add `@require` on `html5`** for the required fields.
5. **Add `@test` functions** asserting the rendered output:

   ```c3
   fn void escapes_text() @test
   {
       @pool()
       {
           Node* n = html::div(c3mponents::text("<script>"));
           test::eq("<div>&lt;script&gt;</div>", n.to_string());
       };
   }
   ```

That last one is where a library like this earns its keep — the rendering rules are
exactly the kind of thing that breaks silently, and they are trivial to assert.

---

[Back to the examples index](README.md) · [Back to the manual](../README.md)
