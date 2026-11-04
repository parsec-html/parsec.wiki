Parsec is an HTML parser written in Rust. It reads a page the way a browser does, following the WHATWG HTML Standard, gives you a tree you can walk and change, finds what you're after with CSS selectors from Selectors Level 4, and writes the tree back out as HTML.

It's being built for the people who use [Lexbor](https://github.com/lexbor/lexbor) today, directly or through selectolax, PHP's `Dom\HTMLDocument`, nokolexbor or lazy_html. Lexbor is fast and follows the spec. What Parsec adds, or plans to, is the list Lexbor's users keep asking for: positions on nodes, a worst case that doesn't blow up, documents you can share across threads, XPath, selectors that match everything a static page can decide, and memory safety.

This wiki is Parsec's only documentation. There's no website and no rustdoc site yet, so the reference pages here list every public item, taken from the source on the `foundations` branch.

## Where things stand

Parsec isn't released. You depend on it from git:

```toml
[dependencies]
parsec-html = { git = "https://github.com/parsec-html/parsec" }
```

The package is `parsec-html`; the crate you `use` is `parsec`. You need Rust 1.88 or newer.

```rust
use parsec::css::SelectorList;

let doc = parsec::parse("<ul><li class=hit>one<li>two</ul>", false);
let hits = SelectorList::parse("li.hit").unwrap().select(&doc, doc.root());
assert_eq!(doc.text(hits[0]), "one");
```

## What works today

Everything in this list ships on the `foundations` branch, and `cargo test` checks it.

- Parsing a whole document with the HTML Standard's tokenizer and tree builder, scripting on or off. It passes the html5lib tokenizer suite and every web-platform-tests tree-construction case that doesn't need JavaScript. [Conformance](Conformance) has the counts.
- Fragments, parsed in the context of any element as `innerHTML` does, SVG and MathML included. See [Parsing](Parsing).
- A tree you can walk: nodes in one arena, addressed by `NodeId`, with parent, child and sibling links. See [The document tree](The-document-tree).
- Editing: create, insert, move and remove nodes; set, add, rename and remove attributes; rename elements. See [Editing](Editing).
- Serialization as `innerHTML`, `outerHTML`, a start tag alone, or text. See [Serialization](Serialization).
- CSS selectors from Level 4: `:has()`, `:is()`, `:where()`, `:not()` with lists, `:nth-child(An+B of S)`, `:scope`, attribute case flags and the form states. See [Selectors](Selectors).
- The tokenizer on its own, feeding a `Sink` you write. See [Tokenizer](Tokenizer).
- Limits you choose: a time budget per parse, and a fixed cap on input size. See [Limits and hostile input](Limits-and-hostile-input).
- One dependency (`memchr`) and one `unsafe` block. See [Thread safety and memory safety](Thread-safety-and-memory-safety).

What isn't there yet matters just as much: byte input with encoding sniffing, chunked input, parse errors, source positions, a C API, Python and WebAssembly packages, XPath, a CSS parser, URL parsing. Each one has an issue and a milestone. [Comparison with Lexbor](Comparison-with-Lexbor) lays it out module by module, and [Roadmap](Roadmap) has the order.

## Page map

Start here
- [Getting started](Getting-started): add Parsec, parse, select, read, edit, write out.
- [FAQ](FAQ)

Reference
- [Parsing](Parsing): `parse`, `parse_with`, `Options`, `ParseError`, `MAX_INPUT`, `parse_fragment`, quirks, scripting, input.
- [The document tree](The-document-tree): `Document`, `NodeId`, `Kind`, `Ns`, `AttrNs`, `Quirks`, navigation, attributes, templates, the name helpers.
- [Editing](Editing): every edit function, `EditError`, and the rules edits keep.
- [Serialization](Serialization): `inner_html`, `outer_html`, `html_alone`, `text`.
- [Selectors](Selectors): what parses, what matches, what's refused, and where Lexbor differs.
- [Tokenizer](Tokenizer): `Tokenizer`, `Sink`, `TextMode`, `Tag`, `Attrs`, `Doctype`, `preprocess`.

How it works
- [Architecture](Architecture): the arena, spans into the source, the tokenizer and tree builder, the adoption agency, foreign content.
- [Limits and hostile input](Limits-and-hostile-input): the budget, the size cap, and which inputs stay linear.
- [Thread safety and memory safety](Thread-safety-and-memory-safety)
- [Conformance](Conformance): the suites, the counts, what's skipped and why.
- [Benchmarks](Benchmarks): what's been measured so far, and what hasn't.

Coming from Lexbor
- [Comparison with Lexbor](Comparison-with-Lexbor)
- [Moving from Lexbor](Moving-from-Lexbor): Lexbor's C calls next to Parsec's Rust ones.

The project
- [Contributing](Contributing): the Netweir sync, building, testing, fuzzing, the CLA.
- [Roadmap](Roadmap)
