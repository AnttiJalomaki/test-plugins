# Runtime and Web Platform

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Legacy APIs, deprecations, and utility errors](#legacy-apis-deprecations-and-utility-errors)
- [Events, abort signals, and timers](#events-abort-signals-and-timers)
- [Web Storage and web exceptions](#web-storage-and-web-exceptions)
- [URLs and MIME handling](#urls-and-mime-handling)
- [Blobs and typed arrays](#blobs-and-typed-arrays)
- [Language collections, Temporal, resource management, and time zones](#language-collections-temporal-resource-management-and-time-zones)
- [REPL, readline, terminal styles, and TTY modes](#repl-readline-terminal-styles-and-tty-modes)

## Legacy APIs, deprecations, and utility errors

### Runtime deprecations

**Source batch: 23.0.0.**

Use `crypto.getFips()` and `crypto.setFips()` in place of `crypto.fips`, and `dirent.parentPath` in place of `dirent.path`. A short GCM authentication tag on a decipher created without an explicit `authTagLength` now triggers the `DEP0182` runtime warning.

### Removed legacy APIs

**Source batch: 23.0.0.**

Replace `process.assert()` with `node:assert` and `zlib.bytesRead` with `zlib.bytesWritten`. `node:util` removed `log()` and the predicates `isBoolean()`, `isDate()`, `isError()`, `isFunction()`, `isNull()`, `isNullOrUndefined()`, `isNumber()`, `isObject()`, `isPrimitive()`, `isRegExp()`, `isString()`, `isSymbol()`, and `isUndefined()`.

### Runtime deprecation warnings

**Source batch: 26.0.0.**

`module.register()` now emits the `DEP0205` runtime warning. The crypto deprecations `DEP0203` and `DEP0204` and the stream deprecation `DEP0201` also moved to runtime warnings. [Module hooks](https://github.com/nodejs/node/pull/62401) · [Crypto warnings](https://github.com/nodejs/node/pull/62453) · [Stream warning](https://github.com/nodejs/node/pull/62173)

### Prototype handling in `util.deprecate()`

**Source batch: 25.2.0.**

Pass `{ modifyPrototype: false }` as the final argument to skip prototype changes on the deprecation wrapper. [Deprecation options](https://github.com/nodejs/node/pull/59982)

```js
import { deprecate } from 'node:util';

const legacy = deprecate(() => 'ok', 'legacy() is deprecated', 'DEP_LEGACY', {
  modifyPrototype: false,
});
legacy();
```

### System error messages from errno

**Source batch: 23.1.0.**

`util.getSystemErrorMessage()` looks up a platform-specific message for a numeric system error code. Pass the `errno` property from the error reported by a system call.

```js
import { readFileSync } from 'node:fs';
import { getSystemErrorMessage } from 'node:util';

try {
  readFileSync('missing.txt');
} catch (error) {
  console.error(getSystemErrorMessage(error.errno));
}
```

### REPL and zlib constructor calls in 24.0.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

Calling `REPLServer` or a zlib class as a function is deprecated. Use `new` for direct construction or call a factory such as `repl.start()` or `zlib.createGzip()`. [REPL constructor](https://github.com/nodejs/node/pull/54869) · [zlib constructors](https://github.com/nodejs/node/pull/55718)

## Events, abort signals, and timers

### Dependent abort signal state

**Source batch: 23.0.0.**

An `AbortSignal.any()` result already has `aborted` and `reason` set when an `abort` listener on the source signal runs. Reading the combined signal from that listener therefore sees the abort immediately.

### AbortSignal listener warnings

**Source batch: 23.5.0.**

`AbortSignal` instances have listener-count warnings disabled by default. Set an explicit limit with `events.setMaxListeners(limit, signal)` to enable warnings on a signal.

### Zero listener limits on EventTarget

**Source batch: 23.8.0.**

`events.getMaxListeners(target)` returns `0` after `events.setMaxListeners(0, target)` on an `EventTarget`. A zero limit disables listener-count warnings.

### Counting EventTarget listeners

**Source batch: 25.4.0.**

The static `listenerCount(target, type)` function from `node:events` accepts an `EventTarget`, including an `AbortSignal`. [EventTarget support](https://github.com/nodejs/node/pull/60214)

### Passive event listeners

**Source batch: 24.10.0.**

In an `EventTarget` listener registered with `{ passive: true }`, `event.preventDefault()` leaves the event uncanceled. Use a non-passive listener if it needs to cancel a cancelable event.

### Timer delay warnings

**Source batch: 23.0.0.**

Negative and `NaN` delays now emit `TimeoutNegativeWarning` and `TimeoutNaNWarning`, respectively. Those delays still schedule on a 1 ms timeout.

## Web Storage and web exceptions

### Web Storage availability and localStorage

**Source batch: 25.0.0.** Web Storage enabled by default.

`localStorage` and `sessionStorage` are enabled by default. Pass `--no-experimental-webstorage` to disable them. [Web Storage change](https://github.com/nodejs/node/pull/57666)

**Source batch: 25.2.0.** `localStorage` without a storage path.

In 25.2.0, accessing `localStorage` itself can throw when no storage path has been configured with `--localstorage-file`. 25.2.1 reverts that getter change and clarifies that Web Storage is still experimental. [Getter change](https://github.com/nodejs/node/pull/60351) · [25.2.1 notes](https://nodejs.org/en/blog/release/v25.2.1#2025-11-17-version-2521-current-aduh95)

**Source batch: 26.0.0.** `localStorage` without a file.

The `localStorage` getter returns `undefined` when no `--localstorage-file` is configured. [Getter change](https://github.com/nodejs/node/pull/61333)

### Global `ErrorEvent`

**Source batch: 25.0.0.**

Use the global `ErrorEvent` constructor to create web-standard events with error details. [Global constructor](https://github.com/nodejs/node/pull/58920)

### Cloning DOM exceptions

**Source batch: 24.3.0.**

`DOMException` can be serialized and deserialized, including through `structuredClone()` and worker messages. For example, `structuredClone(new DOMException('Stopped', 'AbortError')).name` is `'AbortError'`.

### `QuotaExceededError` interface

**Source batch: 26.0.0.**

`QuotaExceededError` is now a `DOMException` subclass. Code can check for it with `instanceof QuotaExceededError` when it needs to distinguish that error from other DOM exceptions. [Exception interface](https://github.com/nodejs/node/pull/62293)

## URLs and MIME handling

### Runtime deprecation of `url.parse()` in 24.0.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

The legacy `url.parse()` now triggers a runtime deprecation. For relative URLs, pass an explicit base to the WHATWG API with `new URL(input, base)`. [Legacy URL deprecation](https://github.com/nodejs/node/pull/55017)

### Deprecated string input to `url.format()`

**Source batch: 24.14.0.**

`DEP0169` also covers `url.format(urlString)`. For an absolute URL string, pass a WHATWG URL object, as in `url.format(new URL(input))`. [Deprecation documentation](https://github.com/nodejs/node/pull/61644)

### URL input validation in 24.9.0

**Source batch: nodejs-24.20.0-changelog-part-003.**

`urlToHttpOptions()` now validates the input type. Pass a WHATWG `URL` instance, as in `urlToHttpOptions(new URL('https://example.com/'))`. [URL validation](https://github.com/nodejs/node/pull/59753)

### URLPattern matching and result ordering

**Source batch: 23.8.0.** URLPattern in `node:url`.

Import `URLPattern` from `node:url` in 23.8.0 to match URL components and extract named groups.

```js
import { URLPattern } from 'node:url';

const pattern = new URLPattern({ pathname: '/users/:id' });
console.log(pattern.exec('https://example.com/users/42')?.pathname.groups.id); // 42
```

**Source batch: 26.7.0-update-2.** URLPattern result property order.

`URLPattern.exec()` now creates result properties in Web IDL order. This affects the order seen by property enumeration and JSON serialization. [URLPattern property order](https://github.com/nodejs/node/pull/64733)

### Null URL query parameters

**Source batch: 26.4.0.**

`new URLSearchParams(null).toString()` now returns `'null='`. Use `new URLSearchParams()` to create an empty parameter list. [Null handling](https://github.com/nodejs/node/pull/63782)

### Unicode 17 URL handling in 24.13.1

**Source batch: 24.13.0.**

URL hostname processing uses Unicode 17 data through Ada 3.4.2. [URL parser update](https://github.com/nodejs/node/pull/61593)

### MIME parsing and parameter access

**Source batch: 26.6.0.** Case-insensitive MIME parameter access.

`MIMEParams` accessors now match parameter names case-insensitively. For example, `new MIMEType('text/plain; charset=utf-8').params.get('CHARSET')` returns `'utf-8'`. [MIME parameter access](https://github.com/nodejs/node/pull/64123)

**Source batch: nodejs-26.6.0-changelog-part-001.** Non-throwing MIME parsing in 26.8.0.

Use `MIMEType.parse()` from `node:util` for input that may be malformed. For example, `MIMEType.parse(header)?.essence` reads the media type without requiring an exception handler for invalid syntax. [MIME parser](https://github.com/nodejs/node/pull/64965)

## Blobs and typed arrays

### Blob slicing, line endings, and streaming text

**Source batch: 26.7.0-update-2.** Fractional Blob slice offsets.

`Blob.slice()` now applies Web IDL's clamp conversion to offsets, rounding fractional offsets to the nearest integer and ties to even. For example, `new Blob(['abc']).slice(1.5).size` is `1`. [Blob slice conversion](https://github.com/nodejs/node/pull/64739)

**Source batch: 24.20.0.** Lone carriage returns in Blob line endings.

With `{ endings: 'native' }`, the `Blob` constructor now converts a lone carriage return in a string part to the platform's line ending. [Blob line ending normalization](https://github.com/nodejs/node/pull/64115)

**Source batch: nodejs-24.20.0-changelog-part-001.** Streaming Blob text.

In 24.19.0, `Blob#textStream()` returns a web `ReadableStream` of decoded UTF-8 strings. Use it to process text incrementally. [Blob text stream](https://github.com/nodejs/node/pull/64036)

```js
for await (const text of new Blob(['hello']).textStream()) {
  console.log(text);
}
```

### Base64 and hex on `Uint8Array`

**Source batch: 25.0.0.**

Decode with `Uint8Array.fromBase64()` or `Uint8Array.fromHex()`. Encode a byte array with `.toBase64()` or `.toHex()`. [V8 update](https://github.com/nodejs/node/pull/59805)

```js
const bytes = Uint8Array.fromBase64('aGk=');
console.log(bytes.toHex()); // 6869
```

### Float16Array serialization

**Source batch: 23.5.0.**

`node:v8` now supports round-tripping `Float16Array` values through `serialize()` and `deserialize()` when the type is available.

## Language collections, Temporal, resource management, and time zones

### Temporal enabled by default

**Source batch: 26.0.0.**

The global `Temporal` API is available without a startup flag. Use `Temporal.Now.instant()` to get the current instant. [Temporal](https://nodejs.org/en/blog/release/v26.0.0#temporal-api)

### Map and WeakMap upserts

**Source batch: 26.0.0.**

V8 14.6 adds `getOrInsert(key, value)` and `getOrInsertComputed(key, callback)` to `Map` and `WeakMap`. Both return the existing value for a present key. For a missing key, `new Map().getOrInsertComputed('jobs', () => [])` computes, stores, and returns the new array. [V8 update](https://nodejs.org/en/blog/release/v26.0.0#v8-146)

### Iterator sequencing

**Source batch: 26.0.0.**

`Iterator.concat()` lazily yields each input iterable in order. `Array.from(Iterator.concat([1, 2], [3]))` returns `[1, 2, 3]`. [V8 update](https://nodejs.org/en/blog/release/v26.0.0#v8-146)

### Explicit resource management

**Source batch: 24.2.0.**

Node.js graduates its `Symbol.dispose` and `Symbol.asyncDispose` support from experimental. Use `await using` with a `Worker` to terminate it at scope exit, or `using` with a histogram from `monitorEventLoopDelay()` to stop sampling at scope exit.

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';

{
  using delay = monitorEventLoopDelay();
  delay.enable();
  await new Promise((resolve) => setTimeout(resolve, 50));
  console.log(delay.mean);
}
```

### Time zone data 2025a

**Source batch: 23.8.0.**

Paraguay uses UTC−03:00 year-round starting in spring 2024. The update also corrects historical offsets for the Philippines before 1991.

### Time zone data 2026a

**Source batch: 25.9.0.**

The bundled time zone database is updated to 2026a. [Time zone update](https://github.com/nodejs/node/pull/62164)

### Time zone data in 26.6.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

26.6.0 bundles time zone data version 2026c. Check `process.versions.tz` when comparing time zone results across runtimes. [Time zone update](https://github.com/nodejs/node/pull/64588)

## REPL, readline, terminal styles, and TTY modes

### Unicode line breaks in readline

**Source batch: 24.0.0.**

`readline` recognizes the Unicode line and paragraph separators `U+2028` and `U+2029` as line boundaries.

### Multiline REPL editing

**Source batch: 24.1.0.**

While entering a multiline command, use the Up and Down arrow keys to move between lines and edit earlier input before evaluation.

### REPL completion on proxies and getters

**Source batch: 24.2.0.**

Tab completion no longer follows proxies or getters. Enter the property name explicitly when completing it would require evaluating a getter or triggering a proxy trap.

### Custom REPL error handling

**Source batch: 25.9.0.**

Embedded REPLs created through `node:repl` can customize how evaluation errors are handled. [REPL error handling](https://github.com/nodejs/node/pull/62188)

### Terminal styling and color selection

**Source batch: 23.8.0.** Color checks for style arrays.

When color is disabled for an output stream, `util.styleText()` now returns plain text for arrays of styles such as `['red', 'bold']`.

**Source batch: 24.4.0.** Empty `NO_COLOR` values.

An empty `NO_COLOR` now behaves as though the variable were unset. Set `NO_COLOR=1` to disable automatic terminal colors.

**Source batch: 24.5.0.** Nested terminal styles.

`util.styleText()` preserves surrounding formatting when its input contains nested styles.

**Source batch: nodejs-24.20.0-changelog-part-002.** Hex colors for terminal output in 24.16.0.

`util.styleText()` accepts hexadecimal colors, so terminal output can use RGB colors outside the named ANSI palette. [Hex color support](https://github.com/nodejs/node/pull/61556)

**Source batch: nodejs-24.20.0-changelog-part-004.** Unstyled text in 24.2.0.

`util.styleText()` accepts `'none'` as a format. For example, `styleText(useColor ? 'cyan' : 'none', label)` keeps the formatting call the same for both settings. [Unstyled text option](https://github.com/nodejs/node/pull/58437)

### Terminal raw modes

**Source batch: 26.8.0.**

The TTY API adds `raw-vt` and `io` raw modes. [TTY modes](https://github.com/nodejs/node/pull/64140)
