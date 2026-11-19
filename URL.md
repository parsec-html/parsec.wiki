`parsec-url` (`crates/parsec-url`) is the URL module: the [WHATWG URL Standard](https://url.spec.whatwg.org/) with the same getters and setters the JavaScript `URL` has, `URLSearchParams`, and the host, IDNA and Punycode steps under them. Parsing is done by Servo's [`url`](https://crates.io/crates/url) 2.5.8 and [`idna`](https://crates.io/crates/idna) 1.1.0. What this crate adds is the standard's shape, so `url.pathname()` here is `url.pathname` in a browser, and the web-platform-tests URL suite run against it, with every count published.

On this page: [Using it](#using-it) · [`Url`](#url) · [`SearchParams`](#searchparams) · [Hosts, IDNA and Punycode](#hosts-idna-and-punycode) · [Conformance](#conformance) · [What fails, and why](#what-fails-and-why) · [Speed](#speed) · [Next to Lexbor](#next-to-lexbor)

## Using it

It isn't on crates.io yet. From git:

```toml
[dependencies]
parsec-url = { git = "https://github.com/parsec-html/parsec" }
```

```rust
use parsec_url::Url;

let base = Url::parse("https://example.com/a/b?x=1").unwrap();
let mut url = Url::parse_with_base("../c?q=two words#top", &base).unwrap();
assert_eq!(url.href(), "https://example.com/c?q=two%20words#top");

let mut params = url.search_params();
params.append("page", "2");
url.set_search_params(&params);
assert_eq!(url.search(), "?q=two+words&page=2");
```

## `Url`

| Rust | JavaScript | Notes |
|---|---|---|
| `Url::parse(input)` | `new URL(input)` | `Result<Url, ParseError>` |
| `Url::parse_with_base(input, &base)` | `new URL(input, base)` | Parse the base once and reuse it. |
| `Url::can_parse(input, Option<&Url>)` | `URL.canParse()` | |
| `href()`, `set_href(v)` | `href` | `set_href` returns a `Result`, because the `href` setter throws. |
| `origin()` | `origin` | A `String`; `"null"` for an opaque origin. |
| `protocol()`, `set_protocol(v)` | `protocol` | With the colon: `"https:"`. |
| `username()`, `set_username(v)` | `username` | |
| `password()`, `set_password(v)` | `password` | |
| `host()`, `set_host(v)` | `host` | Host and port. |
| `hostname()`, `set_hostname(v)` | `hostname` | Host alone. |
| `port()`, `set_port(v)` | `port` | Empty when it's the scheme's default. |
| `pathname()`, `set_pathname(v)` | `pathname` | |
| `search()`, `set_search(v)` | `search` | With the `?`, or empty. |
| `hash()`, `set_hash(v)` | `hash` | With the `#`, or empty. |
| `search_params()` | `searchParams` | A copy; see below. |
| `set_search_params(&params)` | changing `searchParams` | An empty list takes the `?` away too. |
| `as_url()` | | The `url` crate's `Url`, for everything else it offers. |

Every setter but `set_href` behaves as the JavaScript one does: give it a value the spec rejects and the URL stays as it was, with no error. `Url` is `Clone`, `Eq`, `Ord`, `Hash`, `Display` and `FromStr`, and converts to and from `url::Url`.

`searchParams` in a browser is live: change it and the URL changes. A Rust value can't do that without shared ownership, so here it's a copy you write back with `set_search_params`, which does what the browser does on each change.

## `SearchParams`

`URLSearchParams`: an ordered list of name-value pairs.

| Rust | JavaScript |
|---|---|
| `SearchParams::parse(init)` | `new URLSearchParams(init)`; one leading `?` is dropped |
| `iter().collect()` from pairs | `new URLSearchParams([[n, v], …])` |
| `len()`, `is_empty()` | `size` |
| `append(name, value)` | `append` |
| `delete(name, Option<value>)` | `delete` |
| `get(name)` | `get`, `Option<&str>` |
| `get_all(name)` | `getAll` |
| `has(name, Option<value>)` | `has` |
| `set(name, value)` | `set`: the first pair gets the value, the rest go |
| `sort()` | `sort`, stable, by UTF-16 code units as the spec says, so `🌈` sorts before `ﬃ` |
| `to_string()` | `toString()` |
| `iter()` | iteration |

Parsing and serializing are `application/x-www-form-urlencoded` as the URL Standard defines it: `+` is a space, bytes that aren't UTF-8 after percent-decoding become U+FFFD, and only `*-._` and ASCII letters and digits go out unescaped. `tests/search_params.rs` checks all of this with the cases from WPT's `urlencoded-parser`, `urlsearchparams-sort` and `urlsearchparams-stringifier` tests, which keep their data in JavaScript rather than JSON.

## Hosts, IDNA and Punycode

| Function | What it is |
|---|---|
| `domain_to_ascii(d)` | The standard's [domain to ASCII](https://url.spec.whatwg.org/#concept-domain-to-ascii), with the forbidden-code-point check the host parser adds. `"Bücher.example"` becomes `"xn--bcher-kva.example"`; `Err(InvalidDomain)` if it's rejected. |
| `domain_to_unicode(d)` | [Domain to Unicode](https://url.spec.whatwg.org/#concept-domain-to-unicode), for showing a host to a person. Never fails; a label with an error comes back marked with U+FFFD. |
| `Host::parse(s)` | The host parser for special schemes: a domain, IPv4 or IPv6. |
| `punycode::encode_str`, `punycode::decode_to_string` | RFC 3492 Punycode, one label, no `xn--`. |

## Conformance

`crates/parsec-url/tests/wpt.rs` runs the JSON files from WPT's `url/resources`, pinned in `crates/parsec-url/tests/wpt` at WPT commit [`6dac967`](https://github.com/web-platform-tests/wpt/tree/6dac9676f582f047bf6056e84c053ceebb2c212a/url/resources), the way WPT's own `.any.js` files use them. Each WPT `test()` counts once. `cargo test` runs it, and CI publishes the counts with the others ([Conformance](Conformance#counts-from-ci)).

| WPT test | Data | Passed | Failed | Skipped |
|---|---|---:|---:|---:|
| `url-constructor` | `urltestdata.json` | 839 | 65 | 0 |
| `url-origin` | `urltestdata.json` | 410 | 11 | 0 |
| `url-setters` | `setters_tests.json` | 263 | 21 | 0 |
| `toascii` | `toascii.json` | 240 | 21 | 522 |
| `IdnaTestV2` | `IdnaTestV2.json` | 1,918 | 757 | 1 |
| `IdnaTestV2-removed` | `IdnaTestV2-removed.json` | 20 | 0 | 0 |
| **All** | | **3,690** | **875** | **523** |

That's 81% of the cases run. Take away one IDNA rule, below, and it's 98%. The skipped ones: in `toascii`, the `<a>` and `<area>` halves, which test what HTML elements do with a bad URL, not URL parsing; in `IdnaTestV2`, the one empty input, which WPT skips too because it can't go through `new URL()`.

Lone surrogates in the JSON become U+FFFD before parsing. `new URL()` takes a `USVString`, so a browser makes the same swap, and a Rust string can't hold one anyway. Not vendored: `urltestdata-javascript-only.json`, which is all lone-surrogate cases for JavaScript, and `percent-encoding.json`, which needs the legacy encodings ([#25](https://github.com/parsec-html/parsec/issues/25)).

## What fails, and why

Every failing case is named in [`tests/wpt/known-failures.txt`](https://github.com/parsec-html/parsec/blob/main/crates/parsec-url/tests/wpt/known-failures.txt). The run fails on a failure that isn't listed, and on a listed case that starts passing, so the list can't drift from the truth. `WPT_LIST_FAILURES=1 cargo test -p parsec-url --test wpt -- --nocapture` prints a fresh one.

They're all the `url` crate being behind the standard. One that wasn't, a `port` setter given only tabs and newlines, is fixed in the wrapper: the spec checks for an empty value before stripping those, and the crate after.

The 875, by cause:

- **795 are one rule.** In June 2026 the URL Standard stopped letting IDNA fail an ASCII domain: `xn--a`, which isn't valid Punycode, is now a host you keep as it's written, where it used to be an error ([WPT change](https://github.com/web-platform-tests/wpt/commits/master/url/resources/IdnaTestV2.json)). `idna` 1.1.0 still rejects it. That's all 757 `IdnaTestV2` failures, all 21 in `toascii`, and 17 more across the rest.
- **file: URLs**, 42 cases: a host before a Windows drive letter is now kept (`file://host/C:/`), and so are empty path segments (`file:////foo`).
- **blob: URLs**, 4: one whose inner URL isn't `http:` or `https:` now has an opaque origin.
- **Opaque paths ending in spaces**, 13: the last space before a `?` or `#` becomes `%20`, and so it does when a setter takes the query or fragment off.
- **The rest**, 21: `///x` against an `http:` base parses as `http://x/` (7); `/.` before an empty segment is handled differently in non-special paths (6); `^` is now percent-encoded in paths (3); `\` in a relative non-special URL is a path character (3); `C:` means nothing special in a non-file URL (1); and clearing the path of `foo:///some/path` leaves `foo://` (1).

I checked the `url` crate's `main` branch on 18 November 2026: it fixes 11 of these (some file: and blob: cases and the `^`), and none of the 795.

None of them can be fixed from outside: they're inside the `url` crate's host and path parsers, which a wrapper can't reach without parsing the URL a second time. So they stay listed, and the fix is the plan in the design: a URL parser of Parsec's own behind this same API, held to the current standard and to Ada's speed.

## Speed

`bench/` times `parsec-url` against Lexbor's `lxb_url_parse` and [Ada](https://github.com/ada-url/ada) 4.0.0, the C++ parser Node.js uses. [Benchmarks](Benchmarks#urls) has the method and the full table.

| List | URLs | Parsec | Lexbor | Ada |
|---|---:|---:|---:|---:|
| `href` and `src` on the 13 benchmark pages | 83,113 | 181 ns | 240 ns | 142 ns |
| WPT `urltestdata.json` inputs | 904 | 181 ns | 184 ns | 155 ns |

On real links Parsec is 1.33 times as fast as Lexbor, and all three agree on every one of the 83,113. Ada is 1.27 times as fast as Parsec. That's the `url` crate's speed, and with the conformance gap above it's the case for a parser of Parsec's own.

## Next to Lexbor

Lexbor's URL module ([url.h](https://github.com/lexbor/lexbor/blob/145872a2e5d6c22d923afcd3c386a21e59f9a0e2/source/lexbor/url/url.h)) has the same parts: URL, `URLSearchParams`, IDNA and Punycode. Its own tests are 287 cases of its own; it doesn't run WPT's or publish a count, and it has open conformance bugs ([lexbor#438](https://github.com/lexbor/lexbor/issues/438) to [lexbor#442](https://github.com/lexbor/lexbor/issues/442)). PHP's `Uri\WhatWg\Url` carries about 18 patches on top of it.

## See also

- [Conformance](Conformance), for every suite Parsec runs.
- [Benchmarks](Benchmarks#urls), for the URL timings and how to run them.
- [Comparison with Lexbor](Comparison-with-Lexbor#url-punycode-unicode), module by module.
