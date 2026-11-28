# webpack-packager-patches

[![npm](data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22165%22%20height%3D%2220%22%20role%3D%22img%22%20aria-label%3D%22npm%3A%20webpack-packager%22%3E%3Ctitle%3Enpm%3A%20webpack-packager%3C%2Ftitle%3E%3Cfilter%20id%3D%22blur%22%3E%3CfeGaussianBlur%20stdDeviation%3D%2216%22%2F%3E%3C%2Ffilter%3E%3ClinearGradient%20id%3D%22s%22%20x2%3D%220%22%20y2%3D%22100%25%22%3E%3Cstop%20offset%3D%220%22%20stop-color%3D%22%23bbb%22%20stop-opacity%3D%22.1%22%2F%3E%3Cstop%20offset%3D%221%22%20stop-opacity%3D%22.1%22%2F%3E%3C%2FlinearGradient%3E%3CclipPath%20id%3D%22r%22%3E%3Crect%20width%3D%22165%22%20height%3D%2220%22%20rx%3D%223%22%2F%3E%3C%2FclipPath%3E%3Cg%20clip-path%3D%22url(%23r)%22%3E%3Crect%20width%3D%2252%22%20height%3D%2220%22%20fill%3D%22%23555%22%2F%3E%3Crect%20x%3D%2252%22%20width%3D%22113%22%20height%3D%2220%22%20fill%3D%22%23dd4343%22%2F%3E%3Crect%20width%3D%22165%22%20height%3D%2220%22%20fill%3D%22url(%23s)%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22%23fff%22%20text-anchor%3D%22middle%22%20font-family%3D%22Verdana%2CGeneva%2CDejaVu%20Sans%2Csans-serif%22%20text-rendering%3D%22geometricPrecision%22%20font-size%3D%22110%22%3E%3Cimage%20x%3D%225%22%20y%3D%223%22%20width%3D%2214%22%20height%3D%2214%22%20href%3D%22data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZXNtb2tlIiByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU%2BbnBtPC90aXRsZT48cGF0aCBkPSJNMS43NjMgMEMuNzg2IDAgMCAuNzg2IDAgMS43NjN2MjAuNDc0QzAgMjMuMjE0Ljc4NiAyNCAxLjc2MyAyNGgyMC40NzRjLjk3NyAwIDEuNzYzLS43ODYgMS43NjMtMS43NjNWMS43NjNDMjQgLjc4NiAyMy4yMTQgMCAyMi4yMzcgMHpNNS4xMyA1LjMyM2wxMy44MzcuMDE5LS4wMDkgMTMuODM2aC0zLjQ2NGwuMDEtMTAuMzgyaC0zLjQ1NkwxMi4wNCAxOS4xN0g1LjExM3oiLz48L3N2Zz4%3D%22%2F%3E%3Cg%20transform%3D%22scale(.1)%22%3E%3Cg%20aria-hidden%3D%22true%22%20fill%3D%22%23010101%22%3E%3Ctext%20x%3D%22355%22%20y%3D%22150%22%20fill-opacity%3D%22.8%22%20filter%3D%22url(%23blur)%22%20textLength%3D%22250%22%3Enpm%3C%2Ftext%3E%3Ctext%20x%3D%22355%22%20y%3D%22150%22%20fill-opacity%3D%22.3%22%20textLength%3D%22250%22%3Enpm%3C%2Ftext%3E%3C%2Fg%3E%3Ctext%20x%3D%22355%22%20y%3D%22140%22%20textLength%3D%22250%22%3Enpm%3C%2Ftext%3E%3C%2Fg%3E%3Cg%20transform%3D%22scale(.1)%22%3E%3Cg%20aria-hidden%3D%22true%22%20fill%3D%22%23010101%22%3E%3Ctext%20x%3D%221075%22%20y%3D%22150%22%20fill-opacity%3D%22.8%22%20filter%3D%22url(%23blur)%22%20textLength%3D%221030%22%3Ewebpack-packager%3C%2Ftext%3E%3Ctext%20x%3D%221075%22%20y%3D%22150%22%20fill-opacity%3D%22.3%22%20textLength%3D%221030%22%3Ewebpack-packager%3C%2Ftext%3E%3C%2Fg%3E%3Ctext%20x%3D%221075%22%20y%3D%22140%22%20textLength%3D%221030%22%3Ewebpack-packager%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fg%3E%3C%2Fsvg%3E)](https://www.npmjs.com/package/webpack-packager)

A webpack fork that adds a **customizable resource-path resolution hook**.

In [upstream webpack](https://www.npmjs.com/package/webpack), every asset URL — async chunks, WASM binaries, CSS
chunks, workers — is built as `publicPath + filename`. That works well
when assets live on a server, but it makes it impossible to load assets
from memory, from a `Blob` URL, from a custom CDN scheme, or from
anything that is not a plain URL prefix.

`webpack-packager` replaces that fixed concatenation with a
**user-supplied function**, `publicPathFunction`, so the consumer decides
how any resource path is resolved. Default behavior is unchanged, so it
is a drop-in replacement for webpack.

## Table of contents

- [Why](#why)
- [Installation](#installation)
- [Running](#running)
- [Configuration](#configuration)
  - [`output.publicPathFunction`](#outputpublicpathfunction)
  - [`output.workerPublicPathFunction`](#outputworkerpublicpathfunction)
  - [Entry-level overrides](#entry-level-overrides)
- [Runtime API](#runtime-api)
- [Examples](#examples)
  - [Basic custom mapping](#basic-custom-mapping)
  - [Overriding from application code](#overriding-from-application-code)
  - [Loading assets from memory (Blob URLs)](#loading-assets-from-memory-blob-urls)
- [Default behavior and compatibility](#default-behavior-and-compatibility)
- [How it differs from webpack](#how-it-differs-from-webpack)
- [License](#license)

## Why

Some build targets do not have a meaningful "public path":

- A **single-file HTML** player that embeds JS/WASM as Base85/gzip
  strings and resolves them into `Blob` URLs at runtime.
- A browser extension that loads assets from an internal storage API
  instead of a URL.
- Electron apps that resolve assets relative to a custom protocol.
- Any project that maps filenames to URLs through its own router.

Before this fork, those targets had to either patch the webpack runtime
or override internal chunk-loading logic. With `publicPathFunction` you
only provide one function.

## Installation

```bash
npm install --save-dev webpack-cli webpack-packager
```

`webpack-cli` is required because this package exposes the same CLI
interface as webpack and is selected through the `WEBPACK_PACKAGE`
environment variable.

## Running

`webpack-cli` reads the `WEBPACK_PACKAGE` environment variable to decide
which package to load. Point it at `webpack-packager`:

```bash
WEBPACK_PACKAGE=webpack-packager webpack-cli
```

The usual webpack CLI arguments are accepted:

```bash
WEBPACK_PACKAGE=webpack-packager webpack-cli --config webpack.config.js
WEBPACK_PACKAGE=webpack-packager webpack-cli --mode production
```

To make this convenient, add an npm script:

```json
{
  "scripts": {
    "build": "WEBPACK_PACKAGE=webpack-packager webpack-cli --config webpack.config.js"
  }
}
```

On Windows `cmd.exe`, use `cross-env` or `set`:

```bash
cross-env WEBPACK_PACKAGE=webpack-packager webpack-cli
```

## Configuration

### `output.publicPathFunction`

Type: `string`

A **function name or function definition** used to map a resource
filename to its final URL. The value is inserted into the runtime as
`__webpack_require__.P`.

```js
// webpack.config.js
module.exports = {
  output: {
    publicPathFunction:
      "function(path, publicPath) { return '/custom/' + path; }"
  }
};
```

The generated runtime contains:

```js
__webpack_require__.P = function(path, publicPath) { return '/custom/' + path; };
```

Every resource URL that webpack would previously compute as
`publicPath + filename` is now computed as:

```js
__webpack_require__.P(filename, __webpack_require__.p)
```

This covers:

- Async chunk loading (JSONP, ESM, importScripts)
- Prefetch and preload links
- WASM binaries (`fetch`, async-node, streaming)
- CSS chunks (loading, prefetch, preload)
- HMR update chunks and the HMR manifest
- Asset module URLs

The function receives two arguments:

| Argument | Description |
|---|---|
| `path` | The emitted filename, e.g. `"core.ruffle.abc123.js"` |
| `publicPath` | The current `__webpack_require__.p` (the configured publicPath) |

It must return a string usable as a URL (`fetch`, `<script src>`, `importScripts`, etc.).

### `output.workerPublicPathFunction`

Type: `string`

Same idea, but for **worker scripts** created via `new Worker(new URL(...))`.
The value is inserted as `__webpack_require__.W`.

```js
module.exports = {
  output: {
    workerPublicPathFunction:
      "function(path, publicPath) { return '/worker-custom/' + path; }"
  }
};
```

Worker URLs are generated as:

```js
__webpack_require__.W(filename, basePublicPath)
```

If `output.workerPublicPath` is set, it is passed as the second argument
instead of `__webpack_require__.p`.

### Entry-level overrides

Both options can be set per entry. Entry-level values take precedence
over the global `output` value:

```js
module.exports = {
  entry: {
    a: {
      import: "./a",
      publicPathFunction:
        "function(path) { return 'https://cdn-a.example.com/' + path; }"
    },
    b: {
      import: "./b",
      publicPathFunction:
        "function(path) { return 'https://cdn-b.example.com/' + path; }"
    }
  }
};
```

## Runtime API

Three runtime globals are added:

| Global                                          | Runtime location                | Description                         |
|-------------------------------------------------|---------------------------------|-------------------------------------|
| `__webpack_require__.P`                         | `RuntimeGlobals.publicPathFunction` | Path mapping function          |
| `__webpack_require__.W`                         | `RuntimeGlobals.workerPublicPathFunction` | Worker path mapping function |
| `__webpack_public_path_function__`              | build-time free variable        | Assignable alias of `__webpack_require__.P` |
| `__webpack_worker_public_path_function__`       | build-time free variable        | Assignable alias of `__webpack_require__.W` |

These can be assigned at runtime, exactly like `__webpack_public_path__`:

```js
__webpack_public_path_function__ = function (path) {
  return "/app/" + path;
};
```

## Examples

### Basic custom mapping

```js
// webpack.config.js
module.exports = {
  entry: "./index.js",
  output: {
    filename: "[name].js",
    publicPathFunction:
      "function(path, publicPath) { return '/custom/' + path; }",
    assetModuleFilename: "[name][ext]"
  },
  module: {
    rules: [{ test: /\.jpg$/, type: "asset/resource" }]
  }
};
```

```js
// index.js
import asset from "./asset.jpg";
console.log(asset); // "/custom/asset.jpg"
```

### Overriding from application code

```js
// entry.js
__webpack_public_path_function__ = globalThis.__myAssetResolver;

// later
__webpack_public_path_function__ = function (path) {
  return `https://cdn.example.com/${version}/${path}`;
};
```

This works the same way as assigning to `__webpack_public_path__`.

### Loading assets from memory (Blob URLs)

This is the pattern used by single-file HTML builds — encode JS/WASM
into the HTML, decode them lazily, and return `Blob` URLs:

```js
// Set up a global resolver before webpack's runtime loads.
window.MyInlineAssets = function (path) {
  if (path in decodedCache) return decodedCache[path];

  const bytes = decodeAndGunzip(EMBEDDED[path]);
  const url = URL.createObjectURL(
    new Blob([bytes], { type: mimeFor(path) })
  );
  decodedCache[path] = url;
  return url;
};
```

```js
// webpack.config.js
module.exports = {
  output: {
    publicPathFunction: "MyInlineAssets"
  }
};
```

Passing a plain identifier (`"MyInlineAssets"`) inserts it directly as
`__webpack_require__.P = MyInlineAssets;`, so the function can live
outside the bundle.

## Default behavior and compatibility

When neither `publicPathFunction` nor `workerPublicPathFunction` is set,
the generated runtime is:

```js
__webpack_require__.P = function (path, publicPath) {
  return publicPath + path;
};
__webpack_require__.W = function (path, publicPath) {
  return publicPath + path;
};
```

Because every call site now passes both the filename and the current
public path, the result is identical to upstream webpack's
`publicPath + filename`. **No configuration change is required** to
upgrade from webpack — only the number of runtime modules increases by
one (`webpack/runtime/publicPathFunction`).

## How it differs from webpack

- New `output.publicPathFunction` and `output.workerPublicPathFunction`.
- New entry-level `publicPathFunction` option.
- New runtime globals `__webpack_require__.P` and `__webpack_require__.W`.
- New free variables `__webpack_public_path_function__` and
  `__webpack_worker_public_path_function__`.
- All internal resource-path compositions (`publicPath + filename`) now
  go through the corresponding function.
- No API removals and no changes to default output.
