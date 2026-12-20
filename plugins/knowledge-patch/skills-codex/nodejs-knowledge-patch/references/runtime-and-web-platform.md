# Runtime and Web Platform

## Web globals, events, and storage

### Dependent abort signal state
Version boundary: Changed in 23.0.0

Node.js sets a dependent signal’s `aborted` property before firing the source signal’s `abort` event. A listener on the source can already observe `aborted === true` on a dependent signal created with `AbortSignal.any()`.

Source: <https://nodejs.org/en/blog/release/v23.0.0#other-notable-changes>

### Global API opt-out flags
Version boundary: Removed in 23.0.0

The `--no-experimental-fetch`, `--no-experimental-global-webcrypto`, and `--no-experimental-global-customevent` options are no longer available to disable their respective globals.

Source: <https://nodejs.org/en/blog/release/v23.0.0#semver-major-commits>

### Unlimited listener counts
Version boundary: Changed in 23.8.0

`events.getMaxListeners()` now recognizes a configured limit of `0`, which allows unlimited listeners.

Source: <https://nodejs.org/en/blog/release/v23.8.0#commits>

### Serializable DOMException values
Version boundary: Added in 24.3.0

`DOMException` values now support serialization and deserialization through structured cloning.

Source: <https://nodejs.org/en/blog/release/v24.3.0#commits>

### Passive event listeners
Version boundary: Changed in 24.10.0

Calling `preventDefault()` from a passive `EventTarget` listener leaves the event's cancellation state unchanged.

Source: <https://nodejs.org/en/blog/release/v24.10.0#commits>

### Web Storage enabled by default
Version boundary: Changed in 25.0.0

The Web Storage globals `localStorage` and `sessionStorage` are exposed by default. Previous releases required the `--experimental-webstorage` opt-in.

Source: <https://nodejs.org/en/blog/release/v25.0.0#notable-changes>

### Global `ErrorEvent`
Version boundary: Added in 25.0.0

Node.js exposes the web-standard `ErrorEvent` constructor on `globalThis`.

Source: <https://nodejs.org/en/blog/release/v25.0.0#notable-changes>

### Missing `localStorage` path
Version boundary: Changed in 25.2.0

Reading the global `localStorage` property now throws if the storage path is missing.

Source: <https://nodejs.org/en/blog/release/v25.2.0#notable-changes>

### Listener counts for `EventTarget`
Version boundary: Changed in 25.4.0

The standalone `listenerCount()` function from `node:events` now accepts an `EventTarget` and an event type.

```js
import { listenerCount } from 'node:events';

const target = new EventTarget();
target.addEventListener('change', () => {});
console.log(listenerCount(target, 'change')); // 1
```

Source: <https://nodejs.org/en/blog/release/v25.4.0#notable-changes>

### Web Storage without a backing file
Version boundary: Changed in 26.0.0

Reading `globalThis.localStorage` returns `undefined` when no backing file is configured.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### QuotaExceededError interface
Version boundary: Added in 26.0.0

`QuotaExceededError` is a `DOMException` subclass that can be checked with `instanceof QuotaExceededError`.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Native error detection for `DOMException`
Version boundary: Changed in 24.3.0

`DOMException` instances now count as native errors. For example, `Error.isError(new DOMException())` returns `true`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## JavaScript, date and time, and serialization

### Float16Array serialization
Version boundary: Added in 23.5.0

The `node:v8` serialization API supports `Float16Array`.

Source: nodejs-23.5.0-changelog-v23.md

### Time-zone data 2025a
Version boundary: Changed in 23.8.0

The bundled time-zone data uses permanent UTC−03:00 for Paraguay starting in spring 2024 and improves historical data for the Philippines before 1991.

Source: <https://nodejs.org/en/blog/release/v23.8.0#timezone-data-has-been-updated-to-2025a>

### Stable disposal hooks
Version boundary: Changed in 24.2.0

Node.js graduated its `Symbol.dispose` and `Symbol.asyncDispose` support from experimental.

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### Temporal is enabled by default
Version boundary: Changed in 26.0.0

The global `Temporal` date and time API is available by default.

Source: <https://nodejs.org/en/blog/release/v26.0.0#temporal-api>

### Map and WeakMap upserts
Version boundary: Added in 26.0.0

`Map` and `WeakMap` support `getOrInsert(key, value)` and `getOrInsertComputed(key, callback)`. Each returns the stored value and inserts a default for a missing key, with the computed form calling the callback only when it inserts.

```js
const tasksByGroup = new Map();
tasksByGroup.getOrInsertComputed('work', () => []).push('review');
```

Source: <https://nodejs.org/en/blog/release/v26.0.0#v8-146>

### Iterator sequencing
Version boundary: Added in 26.0.0

`Iterator.concat()` yields values from its input iterables in order. For example, `[...Iterator.concat([1, 2], [3])]` produces `[1, 2, 3]`.

Source: <https://nodejs.org/en/blog/release/v26.0.0#v8-146>

### Bundled time-zone data
Version boundary: Changed in 26.6.0

This release updates the bundled time-zone data to 2026c.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

## URLs, MIME, and Blob

### URL patterns in `node:url`
Version boundary: Added in 23.8.0

Import `URLPattern` from `node:url` to match URLs against patterns. The release notes schedule the global constructor for Node.js 24.

```js
import { URLPattern } from 'node:url';

const pattern = new URLPattern({ pathname: '/books/:id' });
console.log(pattern.test('https://example.com/books/42')); // true
```

Source: <https://nodejs.org/en/blog/release/v23.8.0#introduction-of-the-url-pattern-api>

### String arguments to `url.format()`
Version boundary: unversioned, documented as of 2026-02-24

DEP0169 also covers the `url.format(urlString)` overload that takes a string.

Source: nodejs-24.14.0-changelog-v24.md

### Null input to `URLSearchParams`
Version boundary: Changed in 26.4.0

`new URLSearchParams(null).toString()` now returns `'null='`.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Streaming text from a Blob
Version boundary: Added in 26.5.0

Use `Blob.textStream()` to consume a Blob as a stream of text chunks.

```js
for await (const chunk of new Blob(['hello']).textStream()) {
  console.log(chunk);
}
```

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Case-insensitive MIME parameter access
Version boundary: Changed in 26.6.0

`MIMEParams` accessors treat parameter names case-insensitively. For example, `new MIMEType('text/plain; charset=utf-8').params.get('CHARSET')` returns `'utf-8'`.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Blob slice offsets
Version boundary: Changed in 26.7.0

`Blob.prototype.slice()` uses Web IDL clamp conversion for its offsets, rounding fractional values to the nearest integer. For example, `new Blob(['abc']).slice(1.6).size` is `1`.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### URLPattern result property order
Version boundary: Changed in 26.7.0

Properties in `URLPattern.exec()` results are created in Web IDL order, which affects property enumeration and JSON output.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Lone carriage returns in Blob text
Version boundary: Changed in 24.20.0

With `endings: 'native'`, the `Blob` constructor converts lone `\r` characters to the platform's line ending.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### Non-throwing MIME parsing
Version boundary: Added in 26.8.0

`MIMEType.parse(input)` in `node:util` offers non-throwing parsing for MIME type strings.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Unicode 17 URL handling
Version boundary: Changed in 24.13.1

The URL parser uses Ada 3.4.2 with Unicode 17 support for internationalized hostnames.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## Utilities, console, and terminal output

### Stable terminal text styling
Version boundary: Changed in 23.5.0

`util.styleText()` is now stable.

Source: nodejs-23.5.0-changelog-v23.md

### Color checks for arrays of styles
Version boundary: Changed in 23.8.0

`util.styleText()` now applies its color check when the first argument is an array of styles.

Source: <https://nodejs.org/en/blog/release/v23.8.0#commits>

### Disposable readline interfaces
Version boundary: Added in 23.10.0

A readline interface now supports synchronous disposal through `Symbol.dispose`.

Source: <https://nodejs.org/en/blog/release/v23.10.0#commits>

### Nested terminal text formatting
Version boundary: Changed in 24.5.0

`util.styleText()` now preserves the surrounding format when styles are nested.

Source: <https://nodejs.org/en/blog/release/v24.5.0#commits>

### Per-stream console inspection options
Version boundary: Added in 24.10.0

A `Console` can use separate `inspectOptions` for its standard output and standard error streams.

Source: <https://nodejs.org/en/blog/release/v24.10.0#notable-changes>

### Options for `util.deprecate()`
Version boundary: Added in 25.2.0

`util.deprecate()` now accepts options to configure the deprecation wrapper.

Source: <https://nodejs.org/en/blog/release/v25.2.0#notable-changes>

### Hexadecimal terminal colors
Version boundary: Added in 24.16.0

`util.styleText()` accepts hexadecimal colors for styling terminal text.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Documentation deprecation of `util.isNativeError()`
Version boundary: Deprecated in 24.2.0

The documentation deprecates `util.isNativeError()` in favor of `Error.isError()`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Unstyled text with `util.styleText()`
Version boundary: Added in 24.2.0

Pass `'none'` to return text without adding terminal formatting, as in `util.styleText('none', 'Ready')`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Proxy objects in inspection output
Version boundary: Changed in 26.0.0

`util.inspect()` marks proxied objects as proxies in its output.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>
