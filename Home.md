<p align="center">
  <img src="images/parsec-header.svg" alt="Parsec, the parsing foundation for the web, in Rust: a line-drawn rocket leaving pieces of HTML, CSS, JavaScript and XML in its exhaust" width="100%">
</p>

Parsec is the parsing foundation for the web, in Rust: HTML, CSS, JavaScript and XML, one crate at a time, so you build on exactly the parsers you need. HTML came first, then CSS with the cascade, XPath, and the WHATWG Encoding and URL standards; then a JavaScript parser and an XML parser, each with its own tree, in 0.3.0 ([Architecture](Architecture#the-crates-and-how-they-fit) says how they fit, and the [Roadmap](Roadmap) says when).

The HTML parser reads a page the way a browser does, following the WHATWG HTML Standard, gives you a tree you can walk and change, finds what you're after with CSS selectors from Selectors Level 4, and writes the tree back out as HTML.

The HTML parser is built for the people who use [Lexbor](https://github.com/lexbor/lexbor) today, directly or through selectolax, PHP's `Dom\HTMLDocument`, nokolexbor or lazy_html. Lexbor is fast and follows the spec. What Parsec adds, or plans to, is the list Lexbor's users keep asking for: positions on nodes, a worst case that doesn't blow up, documents you can share across threads, XPath, selectors that match everything a static page can decide, and memory safety.

Parsec is also the engine under [Netweir](https://github.com/netweir/netweir), a crawling and extraction framework, and the place the HTML parser was first written. Since [netweir#477](https://github.com/netweir/netweir/pull/477), Netweir takes `parsec-web-core` and `parsec-xpath` 0.3 from crates.io instead of a copy of its own. That's on Netweir's `main`; its next release is the first to ship on them. Netweir gives back the third layer of [Testing](Testing#the-real-web). Every Monday its CI parses 300 pages from a pinned list of 2,709 production URLs with Parsec and with html5ever, a different slice each week, and fails if Parsec panics, hangs or builds a different tree.

This wiki is Parsec's only documentation. There's no website and no rustdoc site yet, so the reference pages here list every public item, taken from the source on `main`.

## Where things stand

> [!NOTE]
> Parsec 0.3.0 is out, on crates.io, PyPI and npm as `parsec-web`, with the C library on the [GitHub release](https://github.com/parsec-html/parsec/releases/tag/v0.3.0). Up to 0.2 the packages were `parsec-html`; what you import stays the same. Until 1.0, a minor release can change the API and a patch release won't.

```sh
cargo add parsec-web
```

The package is `parsec-web`; the crate you `use` is `parsec`. You need Rust 1.88 or newer.

```rust
use parsec::css::SelectorList;

let doc = parsec::parse("<ul><li class=hit>one<li>two</ul>", false);
let hits = SelectorList::parse("li.hit").unwrap().select(&doc, doc.root());
assert_eq!(doc.text(hits[0]), "one");
```

## What works today, and what's next

Everything marked ✅ is in 0.3.0, and `cargo test` checks it. The rest has an issue and a milestone, and [Roadmap](Roadmap) has the order.

| | Area | Where it stands |
|---|---|---|
| ✅ | Whole documents | The HTML Standard's tokenizer and tree builder, scripting on or off. Passes the html5lib tokenizer suite and every web-platform-tests tree-construction case that doesn't need JavaScript; [Conformance](Conformance) has the counts. |
| ✅ | Fragments | Parsed in the context of any element as `innerHTML` does, SVG and MathML included. See [Parsing](Parsing). |
| ✅ | A tree you can walk | Nodes in one [arena](Glossary#arena), addressed by `NodeId`, with parent, child and sibling links. See [The document tree](The-document-tree). |
| ✅ | Editing | Create, insert, move and remove nodes; set, add, rename and remove attributes; rename elements. See [Editing](Editing). |
| ✅ | Serialization | `innerHTML`, `outerHTML`, a start tag alone, or text. See [Serialization](Serialization). |
| ✅ | CSS selectors from Level 4 | `:has()`, `:is()`, `:where()`, `:not()` with lists, `:nth-child(An+B of S)`, `:scope`, `:lang()`, `:dir()`, attribute case flags, the form states and validity (`:valid`, `:in-range`, `:default` and the rest); `:target` and `:local-link` given the page's URL; queries that stop at the first match, and specificity. See [Selectors](Selectors). |
| ✅ | The tokenizer on its own | Feeding a `Sink` you write. See [Tokenizer](Tokenizer). |
| ✅ | Bytes in, encoding sniffed | `parse_bytes` finds the encoding from the BOM, the HTTP charset, the `<meta>` prescan or a fallback, and reparses once if a later `<meta>` disagrees with a guess. Passes the html5lib `encoding/` cases. See [Encoding](Encoding). |
| ✅ | Every encoding the web uses | Decoding and encoding through encoding_rs, Firefox's implementation, passing the web-platform-tests encoding data. See [Encoding](Encoding#decoding-and-encoding-text-yourself). |
| ✅ | WHATWG URL | `parsec-url`: every getter and setter of `URL`, `URLSearchParams`, IDNA, Punycode and Unicode normalization, in a parser of its own that passes all 4,565 web-platform-tests URL cases and beats Ada on real links. See [URL](URL). |
| ✅ | A C API | Shared and static libraries, `parsec.h`, pkg-config and CMake files, with prebuilt packages for Linux, macOS and Windows, x86-64 and ARM, built for each release. Opaque handles, node numbers that can't dangle, and error codes. See [C API](C-API). |
| ✅ | Limits you choose | A time budget per parse, a maximum tree depth, and a fixed cap on input size. See [Limits and hostile input](Limits-and-hostile-input). |
| ✅ | Declarative shadow DOM | `<template shadowrootmode>` attaches a shadow root as browsers do, with slots, the flat tree, `:host` and `::slotted()`; all 7,590 WPT declarative shadow DOM cases pass. See [Shadow DOM](Shadow-DOM). |
| ✅ | Chunked input | `Parser::feed` and `finish` build exactly the tree the whole page would, tested at every cut of every test input. See [Parsing](Parsing#chunked-input). |
| ✅ | Parse errors | With the HTML Standard's names, byte offset, line and column. See [Parsing](Parsing#parse-errors). |
| ✅ | Source positions | A byte range for every node and attribute, with line and column. See [Parsing](Parsing#source-positions). |
| ✅ | A Python package | selectolax's API, documents shared across threads, free-threaded Python with the GIL off, plus XPath that answers as lxml's does, positions and parse errors; pytest checks it in CI. `parsec_html.js` and `parsec_html.xml` for JavaScript and XML. See [Python](Python). |
| ✅ | WebAssembly | The npm package `parsec-web`, with TypeScript types, XPath, spans and parse errors; tested in Node and Firefox; `parseJs`, `pageState` and `parseXml` for JavaScript and XML. See [WASM](WASM). |
| ✅ | Native Node.js | The same package loads a native build on Linux, macOS and Windows, x86-64 and ARM: about 1.5 times as fast, with `parseAsync`. See [Node.js](Node). |
| ✅ | XPath | XPath 1.0 in `parsec-xpath`, shared with Netweir, passing libxml2's expression tests; a work limit stops queries that stay quadratic. See [XPath](XPath). |
| ✅ | JavaScript | `parsec-js`: ECMAScript 2025 scripts and modules to a tree and ESTree JSON, scopes, module records, diagnostics with code frames and incremental reparsing; all 48,408 test262 files that should parse do and all 4,374 that shouldn't fail, at 1.05 times oxc's speed. See [JavaScript](JavaScript). |
| ✅ | State from a page's scripts | `parsec_js::data`: `window.X = …`, `JSON.parse("…")`, Nuxt's and Next.js's shapes, to JSON, without running anything. See [JavaScript](JavaScript). |
| ✅ | XML | `parsec-xml`: XML 1.0 and Namespaces, not validating, with every W3C conformance case that applies passing, entity expansion capped and nothing fetched; XPath over it with the `xpath` feature. See [XML](XML). |
| ✅ | CSS Syntax | `parsec-web-css`: the tokenizer, every parser entry point of the current draft with nesting, An+B, `<urange>` and serialization, with a byte span on every rule, declaration and token. Passes css-parsing-tests but for 12 cases that predate the draft, and every CSS tokenizer test. See [CSS](CSS). |
| ✅ | Typed CSS values | Every property in the specs (822, generated from w3c/webref), each value parsed against its grammar; units, math functions, CSS Color 4 and most of 5; shorthands into longhands; custom properties and `var()`. Each value written in the shortest form CSSOM gives it. 14,758 of WPT's 15,022 static CSS parsing cases pass, with 129 skipped that need computed values, layout or a DOM. See [CSS values](CSS-values). |
| ✅ | The cascade, media queries, computed values | Origins, layers, specificity, `!important` and `style=""` on a Parsec document; `@media` and `@supports` against an environment you give; `@scope`, `@container` against sizes you give, with `style()` ranges and container query units, `@import` through your fetch, `@property`; `@keyframes` and `@counter-style` parsed; computed values as `getComputedStyle()` writes them, for pseudo-elements too (`::before`, `::after`, `::marker`, `::first-line` and the rest). All 1,370 of WPT's media query cases pass, and 11,356 of its 12,111 computed-value cases. See [Cascade](Cascade). |

The marks mean the same on every page of this wiki:

- ✅ shipped, and `cargo test` checks it;
- 🚧 in progress;
- 📋 planned, with an issue.

Parsec has one dependency (`memchr`) and one `unsafe` block. That's a fact about the code rather than something a test checks, so it gets no mark; [Thread safety and memory safety](Thread-safety-and-memory-safety) explains both. [Comparison with Lexbor](Comparison-with-Lexbor) lays the whole picture out module by module.

## Page map

Start here
- [Getting started](Getting-started): add Parsec, parse, select, read, edit, write out.
- [FAQ](FAQ)
- [Glossary](Glossary): the HTML Standard's terms, and Parsec's own, in a sentence or two each.

Reference
- [Parsing](Parsing): `parse`, `parse_with`, `Options`, `ParseError`, `MAX_INPUT`, `parse_fragment`, quirks, scripting, input.
- [The document tree](The-document-tree): `Document`, `NodeId`, `Kind`, `Ns`, `AttrNs`, `Quirks`, navigation, attributes, templates, the name helpers.
- [Editing](Editing): every edit function, `EditError`, and the rules edits keep.
- [Serialization](Serialization): `inner_html`, `outer_html`, `html_alone`, `text`.
- [Selectors](Selectors): what parses, what matches, what's refused, and where Lexbor differs.
- [Tokenizer](Tokenizer): `Tokenizer`, `Sink`, `TextMode`, `Tag`, `Attrs`, `Doctype`, `preprocess`.
- [CSS](CSS): `parsec-web-css`, CSS Syntax Level 3: every entry point, the tree, spans and lines, An+B, serialization, its suite counts and every case it fails.
- [Cascade](Cascade): `parsec_css::cascade`, `::media` and `::supports`: styling a document, media queries, `@supports`, computed values, the WPT counts and what fails.
- [CSS values](CSS-values): `parsec_css::values`: the property table, typed values, colors, math functions, shorthands, custom properties and `var()`, with WPT's counts and what fails.
- [URL](URL): `parsec-url`'s `Url`, `SearchParams`, IDNA, Punycode and normalization, how it's built, its WPT counts and its speed.
- [Python](Python): `parsec_html`, the selectolax-style package: `HTMLParser`, `Node`, `Attributes`, threads, and what differs from selectolax.
- [C API](C-API): `parsec.h`, linking with CMake or pkg-config, ownership and strings, every function and status code.

How it works
- [Architecture](Architecture): the arena, [spans](Glossary#span) into the source, the tokenizer and tree builder, the [adoption agency](Glossary#adoption-agency), [foreign content](Glossary#foreign-content).
- [Limits and hostile input](Limits-and-hostile-input): the budget, the size cap, and which inputs stay linear.
- [Thread safety and memory safety](Thread-safety-and-memory-safety)
- [Conformance](Conformance): the suites, the counts, what's skipped and why.
- [Benchmarks](Benchmarks): Parsec against Lexbor's C and html5ever, page by page, against Lexbor and Ada on URLs, and against Lexbor and cssparser on stylesheets, with the method.

Coming from Lexbor
- [Comparison with Lexbor](Comparison-with-Lexbor)
- [Moving from Lexbor](Moving-from-Lexbor): Lexbor's C calls next to Parsec's, in C and in Rust.

The project
- [Contributing](Contributing): where changes go, building, testing, fuzzing, the CLA.
- [Roadmap](Roadmap)
- [Changelog](Changelog): what's on main, and every release.

## See also

- [Getting started](Getting-started), to go from an empty project to a parsed page.
- [Glossary](Glossary), for the HTML Standard's vocabulary.
- [Changelog](Changelog), for what has landed so far.
