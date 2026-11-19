Parsec against Lexbor's own C and html5ever, in one process, on the same strings. On 13 real pages Parsec parses 1.5 times as many megabytes a second as Lexbor, is ahead on every page, and holds less memory on each. Over the same pages its selectors are 3.2 times as fast as Lexbor's. On the links in those pages, its URL parser is 2.28 times as fast as Lexbor's and 1.33 times as fast as Ada's. On real stylesheets it tokenizes 1.85 times as fast as Lexbor's CSS module and parses 1.9 times as fast, and parses 1.08 times as fast as Servo's cssparser. It's ahead on all eight hostile inputs too, and they're in the tables below with the rest.

> [!NOTE]
> These are one machine's numbers: an Apple M2 Max (12 cores, 32 GB), macOS 26.7, Rust 1.100, on 15 November 2026, Parsec at the commit that added `bench/` for the parse tables, and with netweir-html at 6034a8e synced in for the selector table. Run it on yours: it takes about five minutes.

## The method

[`bench/`](https://github.com/parsec-html/parsec/tree/main/bench) is its own Cargo workspace, so the test job on three operating systems never builds Lexbor's C.

- **Lexbor 3.0.1** comes in as a git submodule at its release tag and is built by CMake with its own default flags (`-O2`, Release), as a static library. The benchmark declares the three functions it needs: `lxb_html_document_create`, `lxb_html_document_parse` and `lxb_html_document_destroy`.
- **html5ever 0.40.1** builds `markup5ever_rcdom`'s `RcDom`, the tree its own project uses for tests.
- **Parsec** is `parsec::parse(html, false)`.

Each parser gets the same Rust string, already in memory, and builds a whole document with scripting off, which is Lexbor's default. Freeing the document isn't timed. After three warm-up runs, a time is the median of at least 30 runs; small pages get more, up to half a second's worth. MB/s is the page's size over that median.

**Peak memory** is how much the heap grew while one document was built and held. The benchmark's global allocator counts every allocation, and Lexbor's `malloc`, `realloc`, `calloc` and `free` are sent through the same allocator with `lexbor_memory_setup`, so all three are counted the same way. Lexbor sets aside memory pools up front, which is part of why its small pages look large.

**The real pages** are 13 snapshots from the Internet Archive, fetched raw and checked against SHA-256 hashes in [`bench/pages.txt`](https://github.com/parsec-html/parsec/blob/main/bench/pages.txt). The repository holds their addresses, not the pages. `bench/fetch-pages.sh` downloads them into `bench/corpus/`. **The shop listings** are generated in `bench/src/pages.rs`, the same shape as Netweir's benchmark page. **The hostile inputs** are the eight from `crates/parsec/examples/hostile.rs` ([Limits and hostile input](Limits-and-hostile-input)). Each runs in a child process with a two-minute limit, so a parser that hangs or crashes shows up as that instead of stopping the table, and a parse that takes over a second is timed five times rather than 30.

## Real pages

| Page | Size | Parsec MB/s | Lexbor MB/s | html5ever MB/s | Parsec peak | Lexbor peak | html5ever peak | Parsec vs Lexbor |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [Wikipedia: HTML](https://web.archive.org/web/20261102011533/https://en.wikipedia.org/wiki/HTML) | 0.81 MB | 568 | 297 | 97 | 3.2 MB | 8.7 MB | 5.1 MB | 1.91× |
| [Wikipedia: countries by population](https://web.archive.org/web/20261102024433/https://en.wikipedia.org/wiki/List_of_countries_and_dependencies_by_population) | 1.39 MB | 698 | 351 | 110 | 5.6 MB | 12.8 MB | 7.5 MB | 1.99× |
| [MDN: HTML](https://web.archive.org/web/20261101224401/https://developer.mozilla.org/en-US/docs/Web/HTML) | 0.19 MB | 567 | 385 | 101 | 0.7 MB | 2.0 MB | 1.0 MB | 1.47× |
| [GitHub: rust-lang/rust](https://web.archive.org/web/20261102174509/https://github.com/rust-lang/rust) | 0.33 MB | 642 | 357 | 103 | 1.3 MB | 3.3 MB | 1.6 MB | 1.80× |
| [BBC News](https://web.archive.org/web/20261102000823/https://www.bbc.com/news) | 0.40 MB | 1,621 | 684 | 200 | 1.6 MB | 2.6 MB | 1.3 MB | 2.37× |
| [Hacker News](https://web.archive.org/web/20261102000030/https://news.ycombinator.com/) | 0.04 MB | 321 | 198 | 58 | 0.1 MB | 1.5 MB | 0.4 MB | 1.62× |
| [Stack Overflow question](https://web.archive.org/web/20261111220417/https://stackoverflow.com/questions/1732348/regex-match-open-tags-except-xhtml-self-contained-tags) | 1.16 MB | 676 | 348 | 100 | 4.6 MB | 9.5 MB | 6.4 MB | 1.94× |
| [Python docs: built-in types](https://web.archive.org/web/20260913103434/https://docs.python.org/3/library/stdtypes.html) | 0.77 MB | 308 | 186 | 58 | 4.6 MB | 12.4 MB | 9.5 MB | 1.66× |
| [New York Times](https://web.archive.org/web/20261103143613/https://www.nytimes.com/) | 1.57 MB | 1,783 | 673 | 237 | 6.3 MB | 7.3 MB | 4.3 MB | 2.65× |
| [Reddit: r/programming](https://web.archive.org/web/20261102025229/https://www.reddit.com/r/programming/) | 0.58 MB | 1,438 | 700 | 206 | 2.4 MB | 3.0 MB | 1.7 MB | 2.05× |
| [eBay](https://web.archive.org/web/20261105000543/https://www.ebay.com/) | 0.53 MB | 1,130 | 535 | 180 | 2.2 MB | 3.6 MB | 1.9 MB | 2.11× |
| [HTML Standard: parsing](https://web.archive.org/web/20261101205750/https://html.spec.whatwg.org/multipage/parsing.html) | 0.83 MB | 407 | 238 | 91 | 3.2 MB | 9.5 MB | 7.2 MB | 1.71× |
| [HTML Standard, one page](https://web.archive.org/web/20261102074225/https://html.spec.whatwg.org/) | 15.78 MB | 297 | 206 | 71 | 94.1 MB | 195.5 MB | 162.4 MB | 1.44× |
| **All 13** | **24.36 MB** | **370** | **242** | **82** | | | | **1.53×** |

"All 13" is every page's bytes over the sum of their medians, so the big spec page weighs most. The gap is widest on the New York Times, BBC News and eBay, and narrowest on the one-page HTML Standard and MDN. html5ever holds less memory than Parsec on four pages: BBC News, the New York Times, Reddit and eBay.

## Generated shop listings

| Page | Parsec MB/s | Lexbor MB/s | html5ever MB/s | Parsec peak | Lexbor peak | html5ever peak | Parsec vs Lexbor |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 MB | 528 | 260 | 78 | 3.9 MB | 12.1 MB | 8.4 MB | 2.03× |
| 10 MB | 532 | 261 | 78 | 39.2 MB | 113.4 MB | 83.4 MB | 2.04× |

## Hostile inputs

Times below 1 MB/s are given in seconds per parse instead.

| Input | Size | Parsec | Lexbor | html5ever | Parsec vs Lexbor |
|---|---:|---:|---:|---:|---:|
| unclosed divs | 0.40 MB | 131 MB/s | 5.2 s | 8.8 s | 1,705× |
| unclosed tables | 0.28 MB | 155 MB/s | 93 MB/s | 34 MB/s | 1.66× |
| nested inline | 0.48 MB | 147 MB/s | 101 MB/s | 34 MB/s | 1.45× |
| formatting then paragraphs | 0.02 MB | 68 MB/s | 29 MB/s | 5 MB/s | 2.33× |
| distinct formatting per p | 0.28 MB | 29 MB/s | 26 MB/s | 11 MB/s | 1.11× |
| misnested a | 0.28 MB | 61 MB/s | 39 MB/s | 20 MB/s | 1.57× |
| adoption | 0.16 MB | 60 MB/s | 0.6 s | 1.1 s | 241× |
| table foster | 0.30 MB | 89 MB/s | 60 MB/s | 27 MB/s | 1.48× |

80,000 unclosed `<div>`s take Parsec 3 ms and Lexbor 5.2 seconds: Lexbor's work grows with the square of the depth there. Parsec is ahead on all eight. The two formatting rows used to go Lexbor's way, at 0.56× and 0.86×: both keep a long list of formatting elements open across thousands of paragraphs, and every new formatting tag was compared with the whole list, attribute by attribute. A cached hash per element made that one number per entry ([#68](https://github.com/parsec-html/parsec/issues/68); see [Limits and hostile input](Limits-and-hostile-input)).

<details>
<summary>The raw output of this run</summary>

```text
Lexbor 3.0.1, html5ever 0.40.1, Parsec fd18b9c; macos aarch64, 12 threads available

MB/s, peak MB                     size              Parsec              Lexbor           html5ever  vs Lexbor
Real pages
  wikipedia-html               0.81 MB       568       3.2       297       8.7        97       5.1      1.91x
  wikipedia-population         1.39 MB       698       5.6       351      12.8       110       7.5      1.99x
  mdn-html                     0.19 MB       567       0.7       385       2.0       101       1.0      1.47x
  github-rust                  0.33 MB       642       1.3       357       3.3       103       1.6      1.80x
  bbc-news                     0.40 MB      1621       1.6       684       2.6       200       1.3      2.37x
  hacker-news                  0.04 MB       321       0.1       198       1.5        58       0.4      1.62x
  stackoverflow                1.16 MB       676       4.6       348       9.5       100       6.4      1.94x
  python-stdtypes              0.77 MB       308       4.6       186      12.4        58       9.5      1.66x
  nytimes                      1.57 MB      1783       6.3       673       7.3       237       4.3      2.65x
  reddit-programming           0.58 MB      1438       2.4       700       3.0       206       1.7      2.05x
  ebay                         0.53 MB      1130       2.2       535       3.6       180       1.9      2.11x
  whatwg-parsing               0.83 MB       407       3.2       238       9.5        91       7.2      1.71x
  whatwg-full                 15.78 MB       297      94.1       206     195.5        71     162.4      1.44x
  all real pages              24.36 MB       370                 242                  82                1.53x
Generated shop listings
  shop 1 MB                    1.00 MB       528       3.9       260      12.1        78       8.4      2.03x
  shop 10 MB                  10.00 MB       532      39.2       261     113.4        78      83.4      2.04x
Hostile inputs
  unclosed divs                0.40 MB       131       8.4     5.2 s      16.5     8.8 s      14.9   1705.10x
  unclosed tables              0.28 MB       155       2.8        93      16.1        34       7.8      1.66x
  nested inline                0.48 MB       147       5.9       101      16.5        34      15.0      1.45x
  formatting then paragraphs   0.02 MB        68       0.6        29       2.1         5       1.1      2.33x
  distinct formatting per p    0.28 MB        29      21.3        26      43.6        11      38.2      1.11x
  misnested a                  0.28 MB        61       9.6        39      37.7        20      19.5      1.57x
  adoption                     0.16 MB        60       3.5     0.6 s       8.7     1.1 s       7.4    240.64x
  table foster                 0.30 MB        89       5.5        60      17.1        27      16.0      1.48x
```

</details>

## Selectors

The same 13 real pages, each parsed once by Parsec and once by Lexbor before any timing, then each of the 32 selectors from `crates/parsec/examples/select.rs` run over every document: Parsec's `SelectorList::select` against Lexbor's `lxb_selectors_find`. A time is the median of 30 runs after one warm-up, for all 13 documents together. html5ever has no selector engine of its own, so it isn't here.

Lexbor is set up the way its own [`normal_way.c`](https://github.com/lexbor/lexbor/blob/v3.0.1/examples/lexbor/selectors/normal_way.c) example does it, with `LXB_SELECTORS_OPT_MATCH_FIRST` so an element matched by two selectors in a list is counted once, as `querySelectorAll` counts it. Each selector list is parsed before timing, by both.

Parsec takes 226 ms for all 32 and Lexbor 728, so Parsec is 3.2 times as fast, and ahead on every selector. The closest are `body *:last-child`, `nav ul li a` and `[class]`, between 1.1 and 1.2 times. The widest is `p:nth-child(2n+1)`, at 31 times.

| Selector | Parsec ms | Lexbor ms | Parsec vs Lexbor | Matches |
|---|---:|---:|---:|---:|
| `*` | 5.47 | 12.39 | 2.27× | 411,995 |
| `a` | 6.00 | 11.54 | 1.92× | 81,232 |
| `div a` | 8.00 | 12.19 | 1.52× | 48,669 |
| `ul > li` | 5.78 | 11.45 | 1.98× | 7,996 |
| `li + li` | 5.83 | 11.42 | 1.96× | 17,239 |
| `li ~ li` | 6.12 | 11.47 | 1.88× | 17,306 |
| `[href]` | 7.38 | 10.29 | 1.40× | 82,212 vs 82,220 |
| `a[href^='/']` | 7.45 | 11.67 | 1.57× | 1,396 |
| `a[href$='.html']` | 7.20 | 11.77 | 1.64× | 215 |
| `a[href*='?']` | 8.74 | 17.59 | 2.01× | 450 |
| `[class]` | 8.28 | 10.03 | 1.21× | 75,152 |
| `img[alt]` | 5.58 | 11.21 | 2.01× | 672 |
| `div:first-child` | 5.72 | 11.43 | 2.00× | 6,002 |
| `li:last-child` | 5.62 | 11.59 | 2.06× | 4,412 |
| `p:nth-child(2n+1)` | 11.03 | 339.32 | 30.77× | 23,947 |
| `tr:nth-of-type(odd)` | 6.41 | 25.05 | 3.91× | 2,681 |
| `span:only-child` | 5.63 | 11.49 | 2.04× | 9,623 |
| `:root > body` | 5.69 | 11.45 | 2.01× | 13 |
| `div:not([class])` | 6.51 | 11.33 | 1.74× | 3,833 |
| `:is(h1, h2, h3)` | 11.05 | 16.68 | 1.51× | 615 |
| `article:has(img)` | 5.90 | 11.46 | 1.94× | 19 |
| `meta[name][content]` | 5.57 | 11.24 | 2.02× | 143 |
| `script:empty` | 5.62 | 11.30 | 2.01× | 147 |
| `td:nth-last-child(2)` | 5.67 | 11.56 | 2.04× | 4,692 |
| `nav ul li a` | 11.60 | 13.74 | 1.18× | 1,475 |
| `div > div > div` | 5.88 | 11.36 | 1.93× | 7,755 |
| `[data-testid]` | 6.91 | 12.98 | 1.88× | 1,079 |
| `input[name]` | 5.88 | 11.37 | 1.94× | 22 |
| `a:first-of-type` | 6.99 | 12.48 | 1.79× | 59,159 |
| `section h2 + p` | 6.07 | 11.57 | 1.91× | 26 |
| `li:nth-child(-n+3)` | 5.79 | 11.69 | 2.02× | 10,961 |
| `body *:last-child` | 14.56 | 16.15 | 1.11× | 163,928 |
| **all 32** | **226** | **728** | **3.22×** | |

The match counts are shown so a time is never compared across different answers. They agree everywhere except `[href]`, where Lexbor finds eight more: it also matches SVG's `xlink:href`. A selector with no namespace prefix matches only attributes in no namespace, as `querySelectorAll` does in a browser, so Parsec doesn't.

Before [netweir/netweir#324](https://github.com/netweir/netweir/pull/324), `p:nth-child(2n+1)` took Parsec 314 ms, because finding an element's position meant counting its earlier siblings again for every element. Now the positions under a parent are counted once per query, and the whole battery went from 1.3 to 3.2 times Lexbor's speed.

To run only this table: `cargo run --release --manifest-path bench/Cargo.toml -- selectors`. It needs the real pages from `bench/fetch-pages.sh`.

## Decoding

Bytes to UTF-8 text against Lexbor's encoding module, run with `parsec-html-bench encoding` (not part of a full run). [Encoding](Encoding#speed) has the table and how to read it. In short: on real pages transcoded to Shift_JIS, windows-1251 and GBK, Parsec decodes 8 to 10 GB/s and Lexbor, decoding and then encoding to UTF-8, 240 to 377 MB/s. On dense text the gap is 1.5 to 3.8 times. Lexbor's decoders alone, writing code points you'd still convert, beat Parsec on dense GBK.

The same run checks Lexbor's decoders against the web-platform-tests character pages. They match on EUC-JP, ISO-2022-JP, EUC-KR and Big5. On Shift_JIS they get 5,240 of 7,393 characters right.

## URLs

The same 13 pages, now as a source of links: every `href` and `src` value on them, 83,113 strings, each parsed against its page's address from `bench/pages.txt` (none of the pages has a `<base href>`). Then the 904 inputs of WPT's `urltestdata.json`, against their own bases, which are mostly the odd cases. Three parsers:

- **Parsec** is `parsec-url` ([URL](URL)), Parsec's own URL parser.
- **Lexbor 3.0** is `lxb_url_parse`, with `lxb_url_parser_clean` after each parse, as its header asks.
- **[Ada](https://github.com/ada-url/ada) 4.0.0**, the C++ parser in Node.js, comes in as a submodule at its release tag and is compiled by the `cc` crate at `-O3` with `NDEBUG`, as its CMake release build is. Ada's C API parses the base again on every call that has one, which the other two don't do, so `bench/src/ada.cpp` calls its C++ `ada::parse` with a base already parsed.

Every base is parsed before timing, by each parser. Each URL is built and freed. A time is the median of 30 passes over the whole list, after one warm-up, given as nanoseconds per URL.

| List | URLs | Parsec | Lexbor | Ada | Parsec vs Lexbor | Parsec vs Ada |
|---|---:|---:|---:|---:|---:|---:|
| `href` and `src` on the 13 pages | 83,113 | 107 ns | 243 ns | 142 ns | 2.28× | 1.33× |
| WPT `urltestdata.json` inputs | 904 | 124 ns | 183 ns | 157 ns | 1.48× | 1.27× |

That's two runs on 18 November 2026, both with the one-minute load under 3; the first gave 104, 239 and 141 ns on the pages, within 3% of these. A third, with the branch merged with `main`, gave 105, 247 and 148; its full output is below. Parsec is ahead of both on both lists: 2.3 times as fast as Lexbor and a third faster than Ada on real links. Before its own parser, when `parsec-url` was the `url` crate, it took 181 ns on the same links, 1.27 times as long as Ada.

The answers are checked as well as the times. On the real links all three parse all 83,113, and Lexbor's and Ada's `href`s match Parsec's on every one. On the WPT inputs, which are mostly the odd cases, Parsec and Ada both parse 634 and agree on every `href`; Lexbor parses 626, and its results differ from Parsec's on 16.

<details>
<summary>The raw output of a third run, on the branch merged with main</summary>

```text
Lexbor 3.0.1, html5ever 0.40.1, Ada 4.0.0, Parsec 2f1d5cb; macos aarch64, 12 threads available


URLs, median of 30 passes: ns per URL (URLs that parsed)
                                       URLs           Parsec           Lexbor              Ada  vs Lexbor     vs Ada
  hrefs and srcs on the 13 real pages    83113     105 ( 83113)     247 ( 83113)     148 ( 83113)      2.36x      1.41x
    Lexbor disagrees with Parsec on 0
    Ada disagrees with Parsec on 0
  WPT urltestdata.json inputs           904     133 (   634)     186 (   626)     153 (   634)      1.40x      1.15x
    Lexbor disagrees with Parsec on 16
    Ada disagrees with Parsec on 0
```

</details>

To run only this table: `cargo run --release --manifest-path bench/Cargo.toml -- urls`. It needs the real pages and the `bench/ada` submodule, and a C++20 compiler.

## CSS

Tokenizing and parsing stylesheets, against Lexbor's CSS module and Servo's [cssparser](https://crates.io/crates/cssparser) 0.38, run with `parsec-html-bench css` and at the end of a full run. Ten sheets, 1.87 MB: the `<style>` elements of each real page with more than a kilobyte of them, taken together as one sheet per page (five pages), and the five stylesheets in [`bench/stylesheets.txt`](https://github.com/parsec-html/parsec/blob/main/bench/stylesheets.txt), Bootstrap 5.3.3 plain and minified, Bulma 1.0.2, Font Awesome 6.6.0 and normalize.css 8.0.1, fetched by `bench/fetch-pages.sh` and checked against their SHA-256.

- **Tokenizing** is every token in the sheet, comments skipped: Parsec's `Tokenizer`, Lexbor's `lxb_css_syntax_token` and `lxb_css_syntax_token_consume` in a loop (in `bench/src/lexbor_css.c`, because reading a token's type needs Lexbor's struct layout), and cssparser's `next_including_whitespace` into every nested block.
- **Parsing** is the whole sheet with every block's contents parsed into declarations and nested rules, all kept until the clock stops. For Parsec that's `parse_stylesheet_deep`, which parses each block's contents as it reaches them. For Lexbor it's `lxb_css_stylesheet_parse`, with the parser and its selectors module made once; it also parses each selector and the values of the 105 properties it knows, which is more work than a syntax parse. cssparser builds nothing of its own, so it's given the least a caller would: `StyleSheetParser` and `RuleBodyParser`, keeping each prelude and declaration value as its tokens.

A time is the median of 30 runs after one warm-up; freeing isn't timed. MB/s is the sheet's size over that median.

| All ten, MB/s | Parsec | Lexbor | cssparser | Parsec vs Lexbor | Parsec vs cssparser |
|---|---:|---:|---:|---:|---:|
| Tokenizing | 389 | 210 | 318 | 1.85× | 1.22× |
| Parsing | 211 | 112 | 196 | 1.88× | 1.08× |

That's the second of two runs on 18 November 2026, at commit `82fee36`, each started with the one-minute load at 2.5; the first gave 370, 214 and 318 MB/s tokenizing and 220, 115 and 190 parsing, so 1.16 times cssparser's speed. Parsec is ahead of Lexbor on every sheet at both, 1.2 to 2.8 times tokenizing and 1.6 to 2.7 times parsing, and tokenizes faster than cssparser on every sheet. It parses faster than cssparser on every sheet in the first run, by 1.09 to 1.27 times, and on nine of ten in the second; Bulma came out level, 232 to 234, where the first run had 263 to 233.

Until [#88](https://github.com/parsec-html/parsec/issues/88) this row was 148 MB/s, three quarters of cssparser's speed: the parse kept each rule's block as component values and then walked it again with `contents`. `parse_stylesheet_deep` parses each block's declarations and rules straight from the tokenizer as it reaches them, one pass, and that's the whole difference.

<details>
<summary>The raw output of the second run</summary>

```text
CSS: 10 stylesheets, 1.87 MB, MB/s (median of 30)
                                       KB    Parsec   Lexbor cssparser   vs L   vs c    Parsec   Lexbor cssparser   vs L   vs c
                                                            tokenize                                       parse                    
  wikipedia-html <style>               21       436      209       346  2.08x  1.26x       205      111       175  1.85x  1.17x
  wikipedia-population <style>         32       474      231       381  2.05x  1.24x       242      115       215  2.11x  1.12x
  bbc-news <style>                     71       409      194       331  2.11x  1.24x       203      105       170  1.93x  1.20x
  nytimes <style>                      43       393      200       319  1.97x  1.23x       210      103       180  2.03x  1.16x
  reddit-programming <style>          284       266      217       233  1.23x  1.14x       171       97       150  1.77x  1.14x
  bootstrap.css                       281       389      167       334  2.33x  1.17x       215      112       198  1.93x  1.08x
  bootstrap-min.css                   233       411      231       351  1.78x  1.17x       214      116       193  1.85x  1.11x
  bulma.css                           763       465      231       365  2.02x  1.27x       232      135       234  1.72x  0.99x
  fontawesome.css                     133       336      182       244  1.85x  1.38x       183       69       161  2.66x  1.14x
  normalize.css                         6       809      292       515  2.77x  1.57x       426      192       366  2.21x  1.16x
  all stylesheets                    1866       389      210       318  1.85x  1.22x       211      112       196  1.88x  1.08x
```

</details>

### Typed values

The same sheets parsed with `parse_stylesheet_deep` and then every declaration's value parsed for its property with `values::parse_declaration_value`, against Lexbor's `lxb_css_stylesheet_parse`, which types the 105 properties it knows as it goes. Timed the same way, printed after the table above.

| All ten, MB/s | Parsec | Lexbor | Parsec vs Lexbor |
|---|---:|---:|---:|
| Parse, every value typed | 145 | 114 | 1.26× |

Second of two runs on 19 November 2026, each started with the one-minute load under 2.1; the first gave 143 to 115 (1.24×). Parsec is ahead on every sheet in both, from 1.04× (the New York Times' `<style>`) to 1.9× (Font Awesome). Before [#92](https://github.com/parsec-html/parsec/issues/92) it was 0.70× to 1.17×; [CSS values](CSS-values#speed) says what changed. Parsec types all 822 properties where Lexbor types 105, and Lexbor also parses selectors.

<details>
<summary>The raw output of the second run</summary>

```text
CSS with typed values, MB/s (median of 30)
                                       KB    Parsec   Lexbor   vs L
  wikipedia-html <style>               21       118      113  1.05x
  wikipedia-population <style>         32       174      116  1.50x
  bbc-news <style>                     71       115      109  1.06x
  nytimes <style>                      43       112      107  1.04x
  reddit-programming <style>          284       118      107  1.10x
  bootstrap.css                       281       135      107  1.26x
  bootstrap-min.css                   233       125      117  1.07x
  bulma.css                           763       183      136  1.34x
  fontawesome.css                     133       134       70  1.90x
  normalize.css                         6       302      178  1.69x
  all stylesheets                    1866       145      114  1.26x
  (33134 declaration values parsed and typed by Parsec)
```

</details>

### The cascade

The same run then styles each of the 13 real pages: parsed, then every element's computed values from the HTML user agent stylesheet and the page's own `<style>` elements (`<link>`ed sheets aren't fetched), median of five. Lexbor has no computed values to compare with. All 13 take 2,311 ms, the HTML spec's 337,200 elements 1,594 of them; reddit's 284 KB of `<style>` costs 191 ms for 1,280 elements. [Cascade](Cascade#speed) has the table.

To run only this table: `cargo run --release --manifest-path bench/Cargo.toml -- css`. It needs the real pages and the stylesheets from `bench/fetch-pages.sh`.

## Running it

```sh
git clone --recurse-submodules https://github.com/parsec-html/parsec
cd parsec
bench/fetch-pages.sh
cargo run --release --manifest-path bench/Cargo.toml
```

You need CMake and a C compiler for Lexbor, and a C++20 compiler for Ada. `bench/fetch-pages.sh` fetches the stylesheets for the CSS table too. Name pages to run only those, by any part of their name: `cargo run --release --manifest-path bench/Cargo.toml -- wikipedia "shop 1 MB"`. Run it on a quiet machine: a build or a browser in the background moves these numbers by a fifth or more.

The table's first line names the versions and the machine. `bench/fetch-pages.sh --print` prints the hashes of what it downloaded, for adding a page to `bench/pages.txt`.

## Netweir's end-to-end number

Before `bench/`, the only number was Netweir's [`bench/parse.py`](https://github.com/netweir/netweir/blob/main/bench/parse.py): parse a generated shop page from Python and pull out every price, title and link, against selectolax (Lexbor inside). It reports 3.0 ms against 5.7 ms at 1 MB and 31 ms against 64 ms at 10 MB. That includes Python and the queries, and the two libraries do the queries differently, so it's a scraper's number, not a parser's.

## Timing Parsec alone

`crates/parsec/examples` has four small programs. Run them from the repository root in release mode (the workspace's release profile uses thin LTO and one codegen unit):

| Command | What it times |
|---|---|
| `cargo run --release --example parse FILE` | `parse(&html, false)` on the file, 300 times; prints the best time and the node count. The file is read as UTF-8 and the program panics if it isn't. |
| `cargo run --release --example tokenize FILE` | `preprocess` plus the tokenizer alone with a counting sink, 300 times; prints the best time and a count of tags, attributes and text bytes. Also UTF-8 only. |
| `cargo run --release --example select DIR [ROUNDS]` | Parses every `.html` file in `DIR` (decoded lossily as UTF-8), moves [template contents](Glossary#template-contents) into the tree, then runs a battery of 32 selectors over every document; prints the best of `ROUNDS` rounds (5 by default) and the total number of matches. |
| `cargo run --release --example hostile` | The eight hostile inputs described in [Limits and hostile input](Limits-and-hostile-input); prints size, time and node count for each. |

For example:

```sh
curl -sL https://html.spec.whatwg.org/ -o /tmp/spec.html
cargo run --release --example parse /tmp/spec.html
```

The times exclude reading the file. They're best-of-N, which shows what the code can do on a warm cache rather than what a cold first parse costs. If you compare against another parser, give it the same bytes, the same number of runs, and the same machine, and include the cost of decoding if the other parser decodes for you.

## See also

- [Limits and hostile input](Limits-and-hostile-input), for the hostile inputs `hostile.rs` times.
- [Roadmap](Roadmap#m1-proof), for milestone M1, which these benchmarks finished.
- [Comparison with Lexbor](Comparison-with-Lexbor), for everything other than speed.
