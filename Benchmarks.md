Parsec against Lexbor's own C and html5ever, in one process, on the same strings. On 13 real pages Parsec parses 1.5 times as many megabytes a second as Lexbor, is ahead on every page, and holds less memory on each. Two of the eight hostile inputs go Lexbor's way, and they're in the tables below with the rest.

> [!NOTE]
> These are one machine's numbers: an Apple M2 Max (12 cores, 32 GB), macOS 26.7, Rust 1.100, on 15 November 2026, Parsec at the commit that added `bench/`. Run it on yours: it takes about five minutes.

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
| formatting then paragraphs | 0.02 MB | 17 MB/s | 30 MB/s | 5 MB/s | **0.56×** |
| distinct formatting per p | 0.28 MB | 23 MB/s | 27 MB/s | 11 MB/s | **0.86×** |
| misnested a | 0.28 MB | 61 MB/s | 39 MB/s | 20 MB/s | 1.57× |
| adoption | 0.16 MB | 60 MB/s | 0.6 s | 1.1 s | 241× |
| table foster | 0.30 MB | 89 MB/s | 60 MB/s | 27 MB/s | 1.48× |

80,000 unclosed `<div>`s take Parsec 3 ms and Lexbor 5.2 seconds: Lexbor's work grows with the square of the depth there. The two rows in bold are where Lexbor wins. Both keep a long list of formatting elements open across thousands of paragraphs; Parsec stays linear on them, but each step costs more than Lexbor's. [#68](https://github.com/parsec-html/parsec/issues/68) is the fix.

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
  formatting then paragraphs   0.02 MB        17       0.6        30       2.1         5       1.1      0.56x
  distinct formatting per p    0.28 MB        23      19.2        27      43.6        11      38.2      0.86x
  misnested a                  0.28 MB        61       9.6        39      37.7        20      19.5      1.57x
  adoption                     0.16 MB        60       3.5     0.6 s       8.7     1.1 s       7.4    240.64x
  table foster                 0.30 MB        89       5.5        60      17.1        27      16.0      1.48x
```

</details>

## Running it

```sh
git clone --recurse-submodules https://github.com/parsec-html/parsec
cd parsec
bench/fetch-pages.sh
cargo run --release --manifest-path bench/Cargo.toml
```

You need CMake and a C compiler for Lexbor. Name pages to run only those, by any part of their name: `cargo run --release --manifest-path bench/Cargo.toml -- wikipedia "shop 1 MB"`. Run it on a quiet machine: a build or a browser in the background moves these numbers by a fifth or more.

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
- [Roadmap](Roadmap#m1-proof), for milestone M1: selector matching against Lexbor ([#3](https://github.com/parsec-html/parsec/issues/3)) is next.
- [Comparison with Lexbor](Comparison-with-Lexbor), for everything other than speed.
