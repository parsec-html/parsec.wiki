There's been no release yet. Parsec 0.1.0 will be the first, once milestones M1 to M4 are done ([#32](https://github.com/parsec-html/parsec/issues/32)); [Roadmap](Roadmap) says what that takes. Until then, this page records what has landed on `main`, so you can see what a git dependency gets you. Every release from 0.1.0 on will be recorded here, newest first, with what changed and what you might need to change in your own code.

## Unreleased

### Bytes in, and every encoding

[PR #79](https://github.com/parsec-html/parsec/pull/79), for [#5](https://github.com/parsec-html/parsec/issues/5) and [#25](https://github.com/parsec-html/parsec/issues/25). A new package beside the core, `parsec-html-encoding` (crate `parsec_encoding`):

- `parse_bytes` takes a page as bytes and finds its encoding as the HTML Standard says: byte order mark, transport charset, `<meta>` prescan, fallback. It reparses once when a later `<meta>` disagrees with a guess. `sniff`, `prescan` and `locale_default` are there on their own too.
- encoding_rs, re-exported, for decoding and encoding every WHATWG encoding.
- The html5lib `encoding/` tests and the web-platform-tests encoding data in `cargo test`. [Encoding](Encoding) has the counts.

### URL

Added `crates/parsec-url` ([#26](https://github.com/parsec-html/parsec/issues/26)): the WHATWG URL Standard with every getter and setter of `URL`, `URLSearchParams`, IDNA and Punycode, built on Servo's `url` and `idna` crates. `cargo test` runs the web-platform-tests URL suite and CI publishes the counts: 3,690 of 4,565 cases pass, and every failure is listed with its cause on [URL](URL). `bench/` now times URL parsing against Lexbor and Ada too ([#27](https://github.com/parsec-html/parsec/issues/27), [Benchmarks](Benchmarks#urls)).

### Foundations

[PR #1](https://github.com/parsec-html/parsec/pull/1), merged on 4 November 2026. Before it, the repository held a licence and a one-line README. It brought in:

- The parser core, `crates/parsec`. The package is `parsec-html` and the library is `parsec`. It's Netweir's `crates/netweir-html`, copied by `scripts/sync-from-netweir.sh` with its crate names changed, and `NETWEIR_COMMIT` records the commit it came from. Everything marked ✅ on [Home](Home#what-works-today-and-whats-next) arrived here.
- Its tests, as Netweir runs them: the html5lib tokenizer tests from a submodule, the web-platform-tests tree-construction cases pinned in `crates/parsec/tests/tree-construction`, the selector and editing tests, and the fuzz target. [Conformance](Conformance) has the counts.
- CI: fmt, clippy, cargo-deny and `cargo test` on Linux, macOS and Windows; the [drift check](Glossary#drift-check) against Netweir; nightly fuzzing, OpenSSF Scorecard and a CLA check.
- The project files: the README, ROADMAP, CONTRIBUTING, the CLA, the Code of Conduct, SECURITY, GOVERNANCE, SUPPORT, NOTICE, issue and pull request templates, Dependabot and `deny.toml`.

## See also

- [Roadmap](Roadmap), for what comes next and in what order.
- [Getting started](Getting-started#add-parsec), to pin the commit you depend on.
