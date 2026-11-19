Parsec on npm is `parsec-html`: the parser compiled to WebAssembly, with TypeScript types, for Node and for browsers. Node names follow the DOM wherever the DOM has a name for the thing, so code written against a browser's tree reads the same. It also has XPath 1.0, where every node was written in the source, and the parse errors.

On this page: [Install](#install) · [A first page](#a-first-page) · [Loading it](#loading-it) · [Parsing](#parsing) · [Document](#document) · [Node](#node) · [XPath](#xpath) · [Spans](#spans) · [Parse errors](#parse-errors) · [Memory](#memory) · [Size](#size) · [Working on it](#working-on-it)

## Install

> [!NOTE]
> Parsec isn't released. The package goes to npm with 0.1.0; until then you build it from the repository (see [Working on it](#working-on-it)).

## A first page

```js
import { parse } from "parsec-html";

const doc = parse(`
  <ul>
    <li class=item data-sku=A1><a href=/a>Kettle</a>
    <li class=item data-sku=B2><a href=/b>Toaster</a>
  </ul>`);

for (const item of doc.select("li.item")) {
  const link = item.selectFirst("a");
  console.log(item.getAttribute("data-sku"), link.textContent, link.getAttribute("href"));
}
doc.selectFirst("[data-sku=B2]").remove();
console.log(doc.body.outerHTML);
```

## Loading it

The package holds two builds, and `package.json` picks between them:

- **Node** gets one that loads its `.wasm` itself, so `import { parse } from "parsec-html"` (or `require`) is all you need.
- **Browsers and bundlers** get the web build, which you start once:

```js
import init, { parse } from "parsec-html";
await init();
```

## Parsing

| Call | |
|---|---|
| `parse(html, options?)` | a whole document, as a browser builds it |
| `parseFragment(html, context?, options?)` | the markup as the contents of a `context` element (`"div"` if you leave it out), as `innerHTML` parses it: `parseFragment("<td>1", "tr")` |

`options` is `{ scripting?: boolean, maxDepth?: number, spans?: boolean, errors?: boolean }`: `scripting` parses `<noscript>` as a browser with JavaScript on does, `maxDepth` keeps the tree at most that deep, as Chromium does at 512, `spans` records where each node and attribute was written ([Spans](#spans)), and `errors` keeps the parse errors ([Parse errors](#parse-errors)). Input over 512 MiB throws.

## Document

| Member | Gives |
|---|---|
| `root` | the document node (`nodeType` 9), or a fragment's root (11), which holds its nodes |
| `documentElement`, `head`, `body` | those elements, or `undefined` |
| `html` | the whole document as markup |
| `text` | every text node's text, in tree order |
| `select(selector)` | every matching element, in document order |
| `selectFirst(selector)` | the first match, found without looking further, or `undefined` |
| `xpath(expr)` | an XPath 1.0 query from the document node; see [XPath](#xpath) |
| `errors` | the [parse errors](#parse-errors), an array of `ParseError` |

## Node

| Member | Gives |
|---|---|
| `nodeType` | 1 element, 3 text, 8 comment, 9 document, 10 doctype, 11 fragment |
| `nodeName` | `DIV` for an HTML element, `foreignObject` for SVG's, `#text`, `#comment`, `#document`, a doctype's name |
| `localName` | an element's name, lowercase for HTML; `undefined` for anything else |
| `parentNode`, `firstChild`, `lastChild`, `nextSibling`, `previousSibling` | the neighbours, or `undefined` |
| `childNodes`, `children` | every child, or only the elements |
| `content` | a template's contents, which selectors and `childNodes` don't reach, as in a browser |
| `select`, `selectFirst` | as on the document, under this node; as `querySelectorAll`, the node itself isn't counted, and combinators look past it |
| `matches(selector)` | whether this element matches |
| `getAttribute(name)`, `hasAttribute`, `getAttributeNames()` | names as written (`xlink:href`), looked up in lowercase on HTML elements |
| `setAttribute(name, value)`, `removeAttribute(name)` | edits, as the DOM's; `removeAttribute` says whether there was one |
| `id` | the `id` attribute, or `""` |
| `textContent`, `outerHTML`, `innerHTML` | text and markup, read-only for now |
| `remove()` | takes the node out; it stays readable, and can be put back |
| `appendChild(child)`, `insertBefore(child, reference)` | move a node of the same document; `reference` must be one of this node's children |
| `isSameNode(other)` | whether two handles name the same node |
| `xpath(expr)` | an XPath 1.0 query with this node as the context |
| `span`, `endSpan`, `attributeSpan(name)` | where the node, its end tag or one attribute was written; see [Spans](#spans) |

A selector that doesn't parse throws an `Error` saying where; so does an edit that would put a node inside itself or move one between documents.

Not there yet: setting `innerHTML` or text, and creating nodes.

## XPath

```js
const doc = parse("<ul id=l><li class=a>one<li>two</ul>");
doc.xpath("//li");                 // [Node, Node]
doc.xpath("//li/@class");          // ["a"]
doc.xpath("count(//li)");          // 2
doc.xpath("boolean(//table)");     // false
doc.xpath("//li")[1].xpath("string(preceding-sibling::li)"); // "one"
```

The TypeScript type is `XPathResult`: `(Node | string)[] | string | number | boolean`. A node-set is an array in document order, of `Node`s for elements, text, comments and the document, and of strings for attributes, which have no node of their own here. A query that doesn't parse, or uses a `$variable`, throws; there's no way to pass variables from JavaScript yet. Names match lowercase and in no namespace, as lxml matches HTML: `//div` finds every div, `//DIV` none.

The first query after a change indexes the document, once, and later queries reuse the index until the next edit. A removed node can be queried too: its subtree is a tree of its own. The engine and its limits are on [XPath](XPath).

## Spans

Parse with `{ spans: true }` and a node's `span` says where it was written:

```js
const src = "<p class=note>Hi</p>\n<div>x</div>";
const doc = parse(src, { spans: true });
const p = doc.selectFirst("p");
src.slice(p.span.start, p.span.end); // "<p class=note>"
p.endSpan;               // </p>, from 16 to 20
p.attributeSpan("class"); // class=note, from 3 to 13
doc.selectFirst("div").span.line; // 2
```

A `Span` has `start` and `end`, indexes into the string you parsed in UTF-16 units, as JavaScript counts, so `src.slice(span.start, span.end)` is the source exactly, emoji and other characters past the Basic Multilingual Plane included. It also has the `line` and `column` of `start`, both from 1. The column counts characters, not UTF-16 units: an emoji moves the index by two and the column by one.

The parser counts UTF-8 bytes. For a string with anything beyond ASCII, the package keeps a copy of it and, the first time a span or error is read, a table of UTF-16 units per 64 bytes, so each conversion after that looks at 64 bytes at most. ASCII strings need neither, and nothing is kept without `spans` or `errors`.

`span` is an element's start tag from `<` to `>`, or a whole text node, comment or doctype; `endSpan` is the end tag that closed an element. All three are `undefined` without `{ spans: true }`, for what the parser implied (`<html>`, `<head>`, `<body>`, `<tbody>` nobody wrote), and for what an edit made.

## Parse errors

```js
const doc = parse("<p>a\n</b>", { errors: true });
for (const e of doc.errors) console.log(`${e.line}:${e.column}: ${e.code}`);
// 1:1: expected-doctype-but-got-start-tag
// 2:1: unexpected-end-tag
```

Each `ParseError` has `code`, the HTML Standard's name for it (or html5lib's, for the errors of tree construction, which the standard leaves unnamed), `offset`, an index into the string as a span's `start` is, and `line` and `column`. Without `{ errors: true }` the array is empty. They're records of what the parser recovered from, not exceptions: the document still parsed.

## Memory

A `Document` and each `Node` you're handed hold the parsed tree alive between them. The package is built with weak references, so the garbage collector frees them once you drop them; `doc.free()`, or `using doc = parse(...)`, frees one sooner.

## Size

The WebAssembly is 869 KB, 361 KB gzipped. XPath and spans added 110 KB of that (46 KB gzipped) and parse errors 21 KB (7 KB): `main` before them built to 739 KB, 308 KB gzipped. It's built with `opt-level = "s"` and `wasm-opt -Os`: `"z"` saved 59 KB but parsed the 13 pages in [`bench/`](Benchmarks) 40% slower (131 ms against 186 ms in Node 22, measured at a load of 5.8). CI writes the sizes into each run's summary.

## Working on it

You need Rust with the `wasm32-unknown-unknown` target and [wasm-pack](https://github.com/drager/wasm-pack).

```sh
cd bindings/wasm
wasm-pack test --node                               # the API, in Node
wasm-pack test --headless --firefox --test browser  # the same, in Firefox
./build.sh                                          # the package, in pkg/
mkdir -p node_modules && ln -s ../pkg node_modules/parsec-html
node --test tests/package.test.mjs                  # the package as installed
```
