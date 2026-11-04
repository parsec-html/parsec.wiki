Parsec has one aim: to be the parser you'd pick over Lexbor on every count that matters to you. Faster on the same pages, measured in one process against Lexbor's own C; at least as conformant on every public suite; memory-safe; and pleasant to use from Rust, C, Python and the browser.

This page follows [ROADMAP.md](https://github.com/parsec-html/parsec/blob/main/ROADMAP.md) and the [milestones](https://github.com/parsec-html/parsec/milestones) on GitHub, adding the issues in each. Nothing moves from planned to done until it ships with its tests, and when it does, the page that documents it here changes too.

## M0. Foundations

[Milestone](https://github.com/parsec-html/parsec/milestone/1). The repository, CI on Linux, macOS and Windows, the shared parser core and the check that keeps it in step with Netweir, fuzzing, this wiki, and the roadmap. That's what the `foundations` branch holds.

## M1. Proof

[Milestone](https://github.com/parsec-html/parsec/milestone/2). Before Parsec claims to be faster than Lexbor, a harness has to show it, and the conformance counts should come from CI rather than from prose.

- [#2](https://github.com/parsec-html/parsec/issues/2) Benchmark Parsec against Lexbor's own C in one process
- [#3](https://github.com/parsec-html/parsec/issues/3) Benchmark selector matching against Lexbor
- [#4](https://github.com/parsec-html/parsec/issues/4) Publish conformance counts from CI

The results replace the borrowed numbers on [Benchmarks](Benchmarks) and in the README.

## M2. HTML, past Lexbor

[Milestone](https://github.com/parsec-html/parsec/milestone/3). Everything Lexbor's HTML module does that Parsec doesn't yet, and the things Lexbor's users have asked it for.

- [#5](https://github.com/parsec-html/parsec/issues/5) Parse bytes, sniffing the encoding as browsers do
- [#6](https://github.com/parsec-html/parsec/issues/6) Chunked input that builds exactly the same tree
- [#7](https://github.com/parsec-html/parsec/issues/7) Report parse errors with their spec names, line and column
- [#8](https://github.com/parsec-html/parsec/issues/8) Source positions on every node and attribute
- [#9](https://github.com/parsec-html/parsec/issues/9) Pretty-printed and html5lib-format serialization
- [#10](https://github.com/parsec-html/parsec/issues/10) A depth limit alongside the time budget
- [#11](https://github.com/parsec-html/parsec/issues/11) Documents that are Send and Sync, checked at compile time
- [#12](https://github.com/parsec-html/parsec/issues/12) Node handles that know when their node was removed

## M3. Selectors that match what a page can decide

[Milestone](https://github.com/parsec-html/parsec/milestone/4). Close the list of pseudo-classes Lexbor parses and never matches, wherever a static document has the answer.

- [#13](https://github.com/parsec-html/parsec/issues/13) Match `:blank` and `:defined`
- [#14](https://github.com/parsec-html/parsec/issues/14) Match `:lang()` and `:dir()`
- [#15](https://github.com/parsec-html/parsec/issues/15) Match the form pseudo-classes Lexbor can't
- [#16](https://github.com/parsec-html/parsec/issues/16) Match `:target` and `:local-link` given a URL
- [#17](https://github.com/parsec-html/parsec/issues/17) Namespace prefixes, the column combinator and `:nth-col()`
- [#18](https://github.com/parsec-html/parsec/issues/18) Lazy queries that stop at the first match (and specificity)
- [#19](https://github.com/parsec-html/parsec/issues/19) Run the web-platform-tests selector cases that don't need layout

## M4. Every way in

[Milestone](https://github.com/parsec-html/parsec/milestone/5). How Lexbor's users, and the bindings built on it, can switch.

- [#20](https://github.com/parsec-html/parsec/issues/20) A C API with a generated header
- [#21](https://github.com/parsec-html/parsec/issues/21) Prebuilt C libraries for Linux, macOS and Windows
- [#22](https://github.com/parsec-html/parsec/issues/22) A guide for moving from Lexbor (started at [Moving from Lexbor](Moving-from-Lexbor))
- [#23](https://github.com/parsec-html/parsec/issues/23) A Python package
- [#24](https://github.com/parsec-html/parsec/issues/24) WebAssembly for npm

## M5. Encoding

[Milestone](https://github.com/parsec-html/parsec/milestone/6). The WHATWG Encoding Standard's 40 encodings, decoding and encoding, streaming into the parser, with the WPT encoding cases in CI.

- [#25](https://github.com/parsec-html/parsec/issues/25) The WHATWG Encoding Standard

## M6. URL

[Milestone](https://github.com/parsec-html/parsec/milestone/7). WHATWG URL, `URLSearchParams`, IDNA, Punycode and Unicode normalization, with the WPT URL pass counts published, then a benchmark against Lexbor's URL parser and Ada.

- [#26](https://github.com/parsec-html/parsec/issues/26) WHATWG URL with published WPT pass counts
- [#27](https://github.com/parsec-html/parsec/issues/27) Benchmark URL parsing against Lexbor and Ada

## M7. CSS

[Milestone](https://github.com/parsec-html/parsec/milestone/8). The CSS Syntax parser, passing `css-parsing-tests` with positions on every rule; then the CSS Object Model, every property in the spec's index, custom properties and `var()`, `calc()`, media queries evaluated against an environment you give, and computed values with inheritance.

- [#28](https://github.com/parsec-html/parsec/issues/28) A CSS Syntax parser that passes css-parsing-tests
- [#29](https://github.com/parsec-html/parsec/issues/29) Custom properties, `var()`, `calc()` and every longhand
- [#30](https://github.com/parsec-html/parsec/issues/30) Media queries and computed values

## M8. XPath

[Milestone](https://github.com/parsec-html/parsec/milestone/9). XPath 1.0 over Parsec's tree, shared with Netweir.

- [#31](https://github.com/parsec-html/parsec/issues/31) XPath 1.0 over Parsec's tree

## 0.1.0

[Milestone](https://github.com/parsec-html/parsec/milestone/10). The first release goes to crates.io, PyPI and npm as `parsec-html` once M1 to M4 are done and the benchmarks show Parsec ahead on every page in the corpus.

- [#32](https://github.com/parsec-html/parsec/issues/32) Release 0.1.0

## Why this order

Proof comes first because nothing else should be claimed without it. HTML and selectors come next because they're what almost every Lexbor binding uses: parse, select, read text, serialize, edit a little. The ways in (C, Python, WebAssembly) follow, since that's how most of Lexbor's users would actually switch. Encoding comes before URL, and URL before CSS: parsing real pages from bytes needs the encodings, and the bindings need that before the larger modules.

Want something sooner, or something that isn't here? Say so in [Discussions](https://github.com/parsec-html/parsec/discussions). The order is set by what people need.
