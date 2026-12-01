# Scripting, Security, and Protocols

## Assertions

### Preview assertions library (1.2.0)

The preview `k6-testing` library exports `expect()` for protocol values and browser locators. Await browser assertions such as `await expect(page.locator('button')).toBeVisible()`.

```javascript
import http from 'k6/http';
import { expect } from 'https://jslib.k6.io/k6-testing/0.5.0/index.js';

export default function () {
  const response = http.get('https://quickpizza.grafana.com/');
  expect(response.status).toBe(200);
}
```

## JavaScript values, streams, and asynchronous execution

### Global text encoding (2.2.0)

`TextEncoder` and `TextDecoder` are available without imports in both init and VU code.

```javascript
const bytes = new TextEncoder().encode('hello');
const text = new TextDecoder().decode(bytes);
```

### Built-in byte encoding, Set operations, and raw JSON (2026-09-grafana-k6-release-notes)

k6 now supports `Uint8Array.fromHex()`, `fromBase64()`, `toHex()`, and `toBase64()`, Set methods including `difference()`, `intersection()`, and `union()`, and `Error.isError()`. Use `JSON.rawJSON()` to serialize an exact numeric literal without converting it to a JavaScript `Number`, and `JSON.isRawJSON()` to recognize raw JSON values.

```javascript
JSON.stringify({ id: JSON.rawJSON('9007199254740993') });
```

### Experimental writable streams (2.2.0)

Import `WritableStream` from `k6/experimental/streams` to write to a WHATWG-style sink. `getWriter()` returns a `WritableStreamDefaultWriter`.

```javascript
import { WritableStream } from 'k6/experimental/streams';

export default async function () {
  const writer = new WritableStream({ write: chunk => console.log(chunk) }).getWriter();
  await writer.write('hello');
  await writer.close();
}
```

### Experimental async groups and metric context (2026-09-grafana-k6-release-notes)

Enable `async-metric-context` to pass an async callback to `group()`. Metrics keep the group tag across `await`, and `group_duration` runs until the callback's promise settles. Custom tags and metadata also propagate through promises, timers, WebSocket listeners, and gRPC stream listeners. Changes stay local to the callback and its asynchronous descendants.

```javascript
import { group } from 'k6';
import http from 'k6/http';

export default async function () {
  await group('browse', async () => {
    await http.asyncRequest('GET', 'https://test.k6.io/');
  });
}
```

```bash
k6 run --features async-metric-context script.js
```

### Pending promises at event-loop exhaustion (2026-11-grafana-k6-release-notes)

A script function that returns a pending promise now produces an error when the event loop runs out of work that could settle it. Normal scenario and test shutdowns follow the usual interruption handling.

### Unhandled promise rejections (2026-11-grafana-k6-release-notes)

k6 classifies unhandled promise rejections as script exceptions, with the script-error abort reason and an `unhandled script exception` log hint.

## HTTP requests and HTML forms

### Warnings for extra HTTP arguments (1.8.0)

k6 now warns about extra arguments it ignores in `http.get()` and `http.head()` calls.

### Digest authentication without a usable challenge (2026-11-grafana-k6-release-notes)

A Digest-authenticated request now returns a regular HTTP 401 response with an empty body if the server supplies no usable challenge.

### Null and undefined HTTP form fields (2026-09-grafana-k6-release-notes)

k6 encodes `null` and `undefined` form fields as empty values and warns when it cannot encode a nested object as a form field.

### Boolean attributes in HTML form serialization (2026-11-grafana-k6-release-notes)

Form serialization now uses the presence of `checked` and `disabled`. A control with `disabled="false"` is excluded from submission, and a checkbox with `checked="false"` is treated as checked.

### First HTML selector match (2.1.0)

`Selection.single(selector)` returns a selection containing at most the first matching element, even when the selector matches multiple elements.

```javascript
import { parseHTML } from 'k6/html';

const doc = parseHTML('<h1>First</h1><h1>Second</h1>');
const title = doc.single('h1').text();
```

## gRPC and HTTP/2 compatibility

### gRPC special float values (1.2.0)

gRPC now marshals the float values `NaN` and `Infinity` as the strings `"NaN"` and `"Infinity"`. Update checks that expect `null` for these values.

### gRPC authority pseudo-header (1.2.0)

The gRPC module supports the HTTP/2 `:authority` pseudo-header.

### Structured gRPC error details (2026-11-grafana-k6-release-notes)

Read `response.error?.details` to inspect structured payloads from `grpc-status-details-bin`, such as validation errors or retry information. k6 resolves standard detail types and custom types loaded through the client, and supplies the error code and message even if it cannot convert the details.

### HTTP/2 compatibility with Go 1.27 (1.8.1)

k6 builds using Go 1.27 negotiate HTTP/2 for VU requests as on earlier Go versions. Connection and `GOAWAY` errors are classified consistently across Go versions, and the buckets for unknown HTTP/2 errors are preserved.

## WebSocket messages and state

### WebSocket close codes and reasons (1.5.0)

In `k6/experimental/websockets`, pass a code and reason to the socket's `close()` method, as in `socket.close(1000, 'Normal closure')`. Read `code` and `reason` from the `close` event.

### WebSocket buffering for typed arrays (1.8.0)

Sending a typed array now increments `bufferedAmount`, so scripts tracking queued WebSocket data can account for typed-array sends.

### WebSocket ready-state constants (2026-09-grafana-k6-release-notes)

The `WebSocket` constructor and socket instances in `k6/websockets` now expose `CONNECTING`, `OPEN`, `CLOSING`, and `CLOSED`. For example, check `socket.readyState === WebSocket.OPEN` before sending.

## TLS certificates and cipher suites

### Fetch missing TLS intermediates (2026-09-grafana-k6-release-notes)

Set `tlsAIAFetch: true` in script options to let k6 fetch missing intermediate certificates for HTTP and gRPC connections while still verifying the server's identity. Fetching is opt-in.

### TLS intermediate certificate bundles (2026-11-grafana-k6-release-notes)

With `tlsAIAFetch` enabled, k6 can complete the certificate chain using intermediates served in PKCS#7/CMS bundles, including PEM-armored bundles.

### ChaCha20 TLS cipher-suite names (2026-11-grafana-k6-release-notes)

TLS cipher-suite configuration now accepts `TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` and `TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256`.

## Cryptography and one-time passwords

### PBKDF2 key derivation (1.6.0)

The global Web Crypto API now supports `PBKDF2` as the algorithm for password-based key derivation with `crypto.subtle.deriveKey()`.

### Zero-length RSA-PSS salts (1.6.0)

RSA-PSS signing and verification now throw an exception when passed `saltLength: 0`.

### Ed25519 and X25519 in Web Crypto (2026-11-grafana-k6-release-notes)

`crypto.subtle` supports Ed25519 signing and verification and X25519 key agreement. Both algorithms support key generation and import and export, including JWK, for example `await crypto.subtle.generateKey('Ed25519', true, ['sign', 'verify'])`.

### ECDH bit lengths (2026-11-grafana-k6-release-notes)

`crypto.subtle.deriveBits()` with ECDH accepts lengths that are not multiples of eight and clears the unused trailing bits of the last byte.

### TOTP generation and verification (1.6.0)

The `TOTP` library takes a Base32 secret and a digit count. Await `gen()` to generate the current code and `verify(code)` to check it.

```javascript
import { TOTP } from 'https://jslib.k6.io/totp/1.0.0/index.js';

export default async function () {
  const totp = new TOTP('GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ', 6);
  const code = await totp.gen();
  console.log(await totp.verify(code));
}
```

## Secret sources and debug header redaction

### URL-based secret sources (1.5.0)

k6 can fetch secrets from an HTTP endpoint configured as a URL-based secret source. A mock implementation is available for testing.

### Secret source environment variable (1.7.0)

Set `K6_SECRET_SOURCE` to the same value you would pass to `--secret-source`.

```bash
K6_SECRET_SOURCE="$SECRET_SOURCE_SPEC" k6 run script.js
```

### Credential header redaction in debug logs (2026-11-grafana-k6-release-notes)

Enable `--http-debug-redact` with `--http-debug`, or set `K6_HTTP_DEBUG_REDACT=true` or `httpDebugRedact: true`. Redaction defaults to off and masks `Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key`, `X-Auth-Token`, and `X-Amz-Security-Token` in HTTP headers and gRPC metadata, preserving authentication schemes, cookie names, and cookie attributes. Full debug logs can still expose secrets in query strings and bodies.
