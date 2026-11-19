Parsec on npm is `parsec-html`: the parser compiled to WebAssembly, with TypeScript types, for Node and for browsers. Node names follow the DOM wherever the DOM has a name for the thing, so code written against a browser's tree reads the same.

On this page: [Install](#install) · [A first page](#a-first-page) · [Loading it](#loading-it) · [Parsing](#parsing) · [Document](#document) · [Node](#node) · [Memory](#memory) · [Size](#size) · [Working on it](#working-on-it)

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

`options` is `{ scripting?: boolean, maxDepth?: number }`: `scripting` parses `<noscript>` as a browser with JavaScript on does, and `maxDepth` keeps the tree at most that deep, as Chromium does at 512. Input over 512 MiB throws.

## Document

| Member | Gives |
|---|---|
| `root` | the document node (`nodeType` 9), or a fragment's root (11), which holds its nodes |
| `documentElement`, `head`, `body` | those elements, or `undefined` |
| `html` | the whole document as markup |
| `text` | every text node's text, in tree order |
| `select(selector)` | every matching element, in document order |
| `selectFirst(selector)` | the first match, found without looking further, or `undefined` |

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

A selector that doesn't parse throws an `Error` saying where; so does an edit that would put a node inside itself or move one between documents.

Not there yet: setting `innerHTML` or text, creating nodes, and source positions, which come with [#8](https://github.com/parsec-html/parsec/issues/8).

## Memory

A `Document` and each `Node` you're handed hold the parsed tree alive between them. The package is built with weak references, so the garbage collector frees them once you drop them; `doc.free()`, or `using doc = parse(...)`, frees one sooner.

## Size

The WebAssembly is 662 KB, 279 KB gzipped. It's built with `opt-level = "s"` and `wasm-opt -Os`: `"z"` saved 59 KB but parsed the 13 pages in [`bench/`](Benchmarks) 40% slower (131 ms against 186 ms in Node 22, measured at a load of 5.8). CI writes the sizes into each run's summary.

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
