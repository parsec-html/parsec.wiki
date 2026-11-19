The CSS module's third part: `parsec_css::cascade` styles a Parsec document the way a browser cascades, and gives you any element's computed value as `getComputedStyle()` would. Under it, `parsec_css::media` evaluates media queries and `parsec_css::supports` evaluates `@supports`, both against an environment you hand in rather than a screen. It's all in the `parsec-html-css` crate, on top of [CSS](CSS) and [CSS values](CSS-values), with one new dependency, on Parsec's own HTML parser for the document and its selector engine.

What it doesn't do is layout. A computed value that needs boxes to work out, `width: 50%` as pixels or `grid-template-columns: repeat(auto-fill, …)` as tracks, stays as its computed value, which isn't what `getComputedStyle()` gives for those. `@container` and `@scope` rules don't apply, `@import` isn't fetched, and `@property`, `@keyframes` and `@counter-style` are parsed but not used.

On this page: [Using it](#using-it) · [The cascade](#the-cascade) · [Computed values](#computed-values) · [Media queries](#media-queries) · [@supports](#supports) · [Conformance](#conformance) · [What fails, and why](#what-fails-and-why) · [Speed](#speed) · [Fuzzing](#fuzzing) · [Next to Lexbor](#next-to-lexbor)

## Using it

```rust
use parsec_css::cascade::{Origin, Styler};
use parsec_css::media::Environment;

let doc = parsec::parse(
    "<style>@media (min-width: 600px) { p { font-size: 2em } } .x { color: red !important }</style>\
     <p class=x style='color: blue'>hi</p>",
    false,
);
let env = Environment { width: 800.0, ..Environment::default() };
let mut styler = Styler::new(env).with_document_styles(&doc);
styler.add("p { margin: 1em 0 }", Origin::User);
let styled = styler.style(&doc);

let p = parsec::css::SelectorList::parse("p").unwrap().select_first(&doc, doc.root()).unwrap();
assert_eq!(styled.get(p, "color").as_deref(), Some("rgb(255, 0, 0)")); // !important beats style=""
assert_eq!(styled.get(p, "font-size").as_deref(), Some("32px"));
assert_eq!(styled.get(p, "margin-top").as_deref(), Some("32px"));
```

- `Styler::new(env)` starts with the HTML Standard's user agent stylesheet (`HTML_UA_STYLESHEET`, from its rendering section); `Styler::bare(env)` starts with nothing.
- `add(css, origin)` adds a sheet; `add_with_media(css, origin, media)` adds one that applies only where `media` matches, as `<link media>` does; `with_document_styles(&doc)` adds the document's own `<style>` elements, their `media` attributes included.
- `style(&doc)` styles every element and gives a `Styled`; `get(element, property)` is the computed value, written out. `style_element(&doc, el)` styles one element and its ancestors only, which is all one element's values need.
- `style_attributes(false)` leaves `style=""` out.

## The cascade

CSS Cascading and Inheritance Level 5, §6, in that order:

1. **Origin and importance.** Normal user agent, user, author; then important author, user, user agent.
2. **Element-attached styles.** `style=""` beats every rule at its origin and importance, layers and specificity included.
3. **Layers.** `@layer a, b;` names them in order, `@layer a { }` and `@layer a.b { }` fill them, and `@layer { }` makes an anonymous one each time. Later layers beat earlier ones, a layer's own rules beat its sublayers', and unlayered rules beat all of them; for `!important` it's the other way round, so the first layer wins and unlayered loses.
4. **Specificity**, per complex selector: `a, #b { }` is two rules with two specificities, as the spec has it.
5. **Order of appearance.**

Rules nest as CSS Nesting says: `.a { & > b { } }` is `:is(.a) > b`, and a nested rule without `&` is a descendant. `@media` and `@supports` apply their rules only when they hold, inside a style rule too. A shorthand is split into its longhands as it's cascaded, so `margin` then `margin-top` does what you'd think; with `var()` in it, each longhand waits for substitution. `all` sets every property but `direction` and `unicode-bidi`.

To keep matching cheap, rules are kept by the id, class, type or attribute their rightmost compound needs, and an element tries only the ones it could match.

## Computed values

Each element is computed after its parent, per §4.4:

- **The CSS-wide keywords.** `inherit`, `initial`, `unset`; `revert` rolls back to the origin before, and `revert-layer` to the layer before, and then the origin before.
- **Inheritance.** What isn't declared inherits if the property does (the property table says), and is its initial value if not.
- **Custom properties and `var()`.** An element's custom properties resolve against each other and the parent's ([CSS values](CSS-values#custom-properties-and-var)), and a value with `var()` is substituted and parsed then. If it doesn't parse, it's invalid at computed-value time, which is `unset`.
- **Lengths** are absolute: `em` against the element's font size (the parent's in `font-size`), `rem` the root's, viewport units the environment's, and container units, with no container, the small viewport's. `ex`, `ch` and the like are half an `em`, the specs' fallback with no font. Angles are in degrees and times in seconds. Math functions are worked out once their lengths are known.
- **Colours** are worked out: named and system colours as `rgb()`, `currentcolor` as the element's colour, and relative colours and `color-mix()` computed in their space, as CSS Color 5 has them.
- **Per-property rules**, the common ones: `font-size` keywords, `larger` and `smaller`; `font-weight`'s `bold`, `bolder` and `lighter`; `line-height` lengths; border, outline and column-rule widths, 0 when their style draws nothing; `display` blockified for the root and for flex and grid items; `opacity` as a number between 0 and 1; filter functions' percentages, defaults and limits; `<position>`s as percentages and `calc()`; gradients' defaults left out.
- **Shorthands** write themselves from their longhands, as `getComputedStyle()` does for the ones whose longhands line up.

## Media queries

`MediaQueryList::parse(&values)` reads a `<media-query-list>` as Media Queries Level 5 has it: media types with `not` and `only`; conditions with `and`, `or` and `not` and parentheses; plain features (`(min-width: 600px)`), boolean ones (`(hover)`), and ranges, one-sided (`(width >= 600px)`) and two (`(400px < width < 800px)`); ratios and math in values. A query that doesn't parse is `not all`, and the rest of the list stands. `to_string()` writes it back as `mediaText` does.

`matches(&env)` evaluates it against an `Environment`: the media type, the viewport and the screen in CSS pixels, the resolution, colour depth, the font size `em` is in, and a value for each discrete feature. `Environment::default()` is a 1280×720 colour screen at 1dppx that can hover with a fine pointer, light scheme, no preferences. Evaluation is three-valued: a feature nobody knows, or a value it can't take, is unknown, and unknown is false, `not` or no `not`.

The features: `width`, `height`, `aspect-ratio`, `device-width`, `device-height`, `device-aspect-ratio`, `resolution`, `color`, `color-index` and `monochrome` as ranges (with `min-` and `max-`), and `orientation`, `scan`, `grid`, `update`, `overflow-block`, `overflow-inline`, `color-gamut`, `dynamic-range`, `video-dynamic-range`, `inverted-colors`, `pointer`, `any-pointer`, `hover`, `any-hover`, `scripting`, `prefers-reduced-motion`, `prefers-reduced-transparency`, `prefers-reduced-data`, `prefers-contrast`, `prefers-color-scheme`, `forced-colors`, `display-mode` and `environment-blending` as keywords.

## @supports

`supports(&values)` evaluates a `<supports-condition>`: `not`, `and`, `or` and parentheses, a declaration (supported when its value parses for its property, through the [property table](CSS-values#the-property-table)), `selector()` (when Parsec's selector engine parses it), and `font-format()` and `font-tech()` (when they name a format or technology the specs define). Anything else in parentheses is false. `supports_text(css)` is `CSS.supports(conditionText)`, which also takes a bare declaration, and `supports_declaration(property, value)` the two-argument form.

## Conformance

Three more suites from web-platform-tests, all at the same pinned commit ([`1a2a0c5`](https://github.com/web-platform-tests/wpt/tree/1a2a0c5b99c748d173acff45965fa74921e091d7)) with its licence, all in `cargo test` and the CI summary.

| Suite | Data | Passed | Failed | Skipped |
|---|---|---:|---:|---:|
| Media queries | `tests/wpt-media`, from `css/mediaqueries` | 1,370 | 0 | 14 |
| Computed values | `tests/wpt-computed`, from `css/*/parsing` and `css/*/inheritance*`, with the files | 10,974 | 1,067 | 357 |
| Cascade | `tests/wpt-cascade`, from `css/css-cascade`, with the files | 104 | 19 | 10 |

```text
wpt media queries: 1370 passed, 0 failed, 14 skipped
  applies: 1052 passed, 0 failed
  parseable: 283 passed, 0 failed
  serialize: 35 passed, 0 failed
wpt computed values: 10974 passed, 1067 failed, 357 skipped
  computed: 10525 passed, 1038 failed
  inherited: 229 passed, 10 failed
  initial: 220 passed, 19 failed
wpt cascade: 104 passed, 19 failed, 10 skipped
```

These tests are JavaScript that asks the browser things, so each has a Node script in `crates/parsec-css/scripts` that runs the files in a sandbox with no DOM, where what a test asks goes through a probe, and records what the test expects:

- **Media queries** (`wpt-media-cases.js`). Whether a query applies (through a `<style media>` and the computed style it gives, or `matchMedia().matches`), whether it parses (whether `mediaText` comes back `not all`), and how `matchMedia().media` writes it. A probe in a test answers yes, and the assertion then says what the test wants. Most of the cases are the Mozilla suite, `test_media_queries.html`, which changes the viewport between tests; the viewport is recorded with each case. Where it asks outside a test (to find the colour depth or resolution to test around), the probe answers for the environment the runner gives. The 14 skipped probe more than once in a test.
- **Computed values** (`wpt-computed-cases.js`). Every `test_computed_value(property, specified, computed)`, the colour tests' `fuzzy_test_computed_color`, and `inheritance-testcommon.js`'s `assert_inherited`, `assert_not_inherited` and `assert_initial`. The runner parses the test file itself with Parsec, applies its `<style>`s and the user agent stylesheet, sets the value on `#target` as the test does, in an 800×600 viewport as WPT's is, and checks the computed value, and that it computes the same when set again. 12,041 cases from 378 files. The 357 skipped are tests that change the page from script or need a pseudo-element.
- **Cascade** (`wpt-cascade-cases.js`). Tests that add `<style>` elements from script and read a computed style: the additions are recorded, and an element is found again by the selector the test used. The layer tests are most of them.

Each runner has a `known-failures.txt`; the run fails if anything else fails or a listed case passes. `UPDATE_KNOWN_FAILURES=1 cargo test -p parsec-html-css --test wpt_computed` (or `wpt_media`, `wpt_cascade`) rewrites one, and `scripts/fetch-wpt-cascade.sh COMMIT` moves all three to another WPT commit.

## What fails, and why

The computed values' 1,067, by what's behind them:

| What | Why |
|---|---|
| Values that need layout | `getComputedStyle()` gives used values for some properties: `grid-template-columns` and `grid-template-rows` as track sizes (156 cases), `transform-origin` and `perspective-origin` as pixels, `width`, `height` and `margin` percentages. There are no boxes here. |
| Per-property computed forms not done | `scale`, `rotate` and `translate` written at their shortest, `animation-range`, `mask` and `mask-image`, `font-synthesis`, `columns`, `text-wrap`, `offset-path`, `clip-path` and `shape-outside` shapes, `vertical-align`'s longhands. |
| Colour corners | 121 cases: hue powerlessness at the thresholds browsers use, mixes whose colours are mixes, and `color-layers()`. |
| Values the parser rejects | Everything [CSS values](CSS-values#what-fails-and-why) rejects can't compute either. |

The cascade's 19: `@scope` (13), which doesn't apply yet, and the tentative `revert-rule` keyword (6).

## Speed

Timed in `bench/` (`cargo run --release --manifest-path bench/Cargo.toml -- css`, at the end of the CSS tables): each of the 13 real pages parsed, then every element's computed values from the user agent stylesheet and the page's own `<style>` elements, median of five runs, freeing not timed. Most of these pages bring their CSS in by `<link>`, which isn't fetched, so for them it's the user agent sheet alone; the five with `<style>` CSS are the ones to look at.

| Page | Elements | `<style>` CSS | ms |
|---|---:|---:|---:|
| reddit-programming | 1,280 | 284 KB | 196.1 |
| bbc-news | 1,668 | 71 KB | 47.1 |
| nytimes | 6,454 | 43 KB | 76.8 |
| wikipedia-population | 10,276 | 32 KB | 118.8 |
| wikipedia-html | 8,069 | 21 KB | 94.6 |
| whatwg-full | 337,200 | none | 1,972.2 |
| All 13 | | | 2,766.3 |

That's the second of two runs on 18 November 2026, each started with the one-minute load under 2.8; the first was within 1% on the total (2,770.5). It's about 6 µs an element with the user agent sheet alone (the HTML spec, 337,200 elements, in two seconds), and more where a page's own CSS is big: reddit's 284 KB of rules, many of them selectors that can only be tried by matching, cost 150 µs an element. Rules are bucketed by their rightmost id, class, type or attribute, so an element only tries the ones that could match; the selectors that can't be bucketed are the cost.

There's nothing to time against: Lexbor's style module attaches declarations to elements, but doesn't cascade them into computed values, evaluate media queries or inherit.

## Fuzzing

The `parse` fuzz target also parses its input as a media query list and a supports condition, writes the media query list, evaluates both, and cascades the input as an author stylesheet onto a small page, reading a few computed values back. It ran clean for five minutes locally, 236,000 inputs.

## Next to Lexbor

| | Lexbor 3.0.1 | Parsec |
|---|---|---|
| Stylesheets onto a document | Its style module attaches `<style>` and `style=""` declarations to elements | The cascade in full: origins, layers, specificity, importance, `style=""`, nesting |
| Media queries | Parsed by some at-rules; not evaluated (its [roadmap](https://lexbor.com/roadmap/)) | Parsed, written back and evaluated against an environment you give; all 1,370 WPT cases |
| `@supports` | Not evaluated | Yes |
| Computed values, inheritance | No ([discussion #265](https://github.com/lexbor/lexbor/discussions/265)) | Yes, as `getComputedStyle()` writes them; 10,974 of WPT's 12,041 |
| `var()` | No ([lexbor#232](https://github.com/lexbor/lexbor/issues/232)) | Yes |
| Layout | No | No |

## See also

- [CSS values](CSS-values), for the typed values, colours and custom properties this computes with.
- [CSS](CSS), for the syntax parser underneath.
- [Conformance](Conformance), for every suite Parsec runs.
