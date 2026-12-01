# Metrics, Outputs, and Runtime

## Metric aggregation and thresholds

### Threshold percentile validation

(2.1.0)

Percentile aggregations such as `p(95)` require a value from `0` through `100`. A value outside that range or `NaN` now fails threshold parsing.

### Counter rate over zero duration

(2.2.0)

A Counter's `rate` stays unset when the observed duration is zero, preventing spurious `rate` threshold failures caused by an infinite value.

### Gauge extrema in Cloud output v2

(1.8.0)

Cloud output v2 corrects swapped Gauge minimum and maximum values, so peak and floor queries return the corresponding extrema.

### HTTPS proxy request timings

(2026-09-grafana-k6-release-notes)

For HTTPS requests through an HTTPS proxy, k6 now reports corrected `http_req_sending` and `http_req_duration` values. Thresholds on these metrics can see lower values after upgrading.

## Metric outputs and transport

### TLS default for experimental metric outputs

(1.2.0)

The experimental OpenTelemetry and Prometheus outputs now default to TLS 1.3. The receiving endpoint must support TLS 1.3 when using this default.

### OpenTelemetry HTTP Basic Auth

(2.1.0)

For the OpenTelemetry HTTP exporter, set `K6_OTEL_HTTP_EXPORTER_USERNAME` and `K6_OTEL_HTTP_EXPORTER_PASSWORD`, or set `username` and `password` in the output config.

```bash
K6_OTEL_EXPORTER_PROTOCOL=http/protobuf K6_OTEL_HTTP_EXPORTER_USERNAME=user K6_OTEL_HTTP_EXPORTER_PASSWORD="$OTEL_PASSWORD" k6 run --out opentelemetry script.js
```

### OTLP/HTTP response size limit

(1.8.0)

The OTLP/HTTP exporters cap response bodies from receiving endpoints at 4 MiB.

### Prometheus remote-write TLS floor

(1.6.0)

Set `K6_PROMETHEUS_RW_TLS_MIN_VERSION` to control the minimum TLS version for the experimental Prometheus remote-write output.

```bash
K6_PROMETHEUS_RW_TLS_MIN_VERSION=1.3 k6 run script.js -o experimental-prometheus-rw
```

### Static Prometheus remote-write labels

(2026-09-grafana-k6-release-notes)

Set `K6_PROMETHEUS_RW_LABELS` to comma-separated `key=value` pairs to attach static labels to every time series sent by the Prometheus remote-write output.

```bash
K6_PROMETHEUS_RW_LABELS='environment=production,server=srv1' k6 run --out experimental-prometheus-rw script.js
```

### Prometheus remote-write session credentials

(2026-11-grafana-k6-release-notes)

Set `K6_PROMETHEUS_RW_SIGV4_TOKEN` alongside the SigV4 region, access key, and secret key to sign remote-write requests with temporary session credentials.

### Prometheus remote-write proxy

(2026-11-grafana-k6-release-notes)

The Prometheus remote-write output now supports sending requests through a configured proxy.

### InfluxDB output behind a reverse proxy

(2026-09-grafana-k6-release-notes)

The InfluxDB output now supports URL path prefixes. For example, use `k6 run --out influxdb=https://host/influxdb/database script.js` to send metrics through the `/influxdb` proxy path.

### Built-in web dashboard

(2.0.0)

The web dashboard ships in the core binary. Enable it with `k6 run --out=web-dashboard script.js`.

## Experimental asynchronous metric context and tracing

### Experimental async groups and metric context

(2026-09-grafana-k6-release-notes)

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

### Experimental execution tracing

(2026-11-grafana-k6-release-notes)

Enable `native-tracing` with a traces output to emit `k6.run` → `scenario` → `vu` → `iteration` spans, with browser spans nested under the iteration. Failed iterations record errors, and iterations cut short at scenario end are marked interrupted.

```bash
k6 run --features=native-tracing --traces-output=otel=http://localhost:4318 script.js
```

## Logs and debug redaction

### Credential header redaction in debug logs

(2026-11-grafana-k6-release-notes)

Enable `--http-debug-redact` with `--http-debug`, or set `K6_HTTP_DEBUG_REDACT=true` or `httpDebugRedact: true`. Redaction defaults to off and masks `Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key`, `X-Auth-Token`, and `X-Amz-Security-Token` in HTTP headers and gRPC metadata, preserving authentication schemes, cookie names, and cookie attributes. Full debug logs can still expose secrets in query strings and bodies.

### Nanosecond log timestamps

(2026-09-grafana-k6-release-notes)

Use `--log-ns-timestamps` with JSON logs or with plain-text logs when `--no-color` is set.

```bash
k6 --log-ns-timestamps --log-format=json run script.js
```

### Deep object logging

(1.5.0)

`console.log()` traverses nested objects and arrays. It displays functions and classes as `[object Function]` and circular references as `[Circular]`.

### Binary values in console logs

(1.6.0)

`console.log()` displays `ArrayBuffer` contents as hexadecimal bytes and typed arrays with their type, length, and element values, including when nested in objects.

## HTTP, gRPC, and HTML behavior

### Warnings for extra HTTP arguments

(1.8.0)

k6 now warns about extra arguments it ignores in `http.get()` and `http.head()` calls.

### HTTP/2 compatibility with Go 1.27

(1.8.1)

k6 builds using Go 1.27 negotiate HTTP/2 for VU requests as on earlier Go versions. Connection and `GOAWAY` errors are classified consistently across Go versions, and the buckets for unknown HTTP/2 errors are preserved.

### Null and undefined HTTP form fields

(2026-09-grafana-k6-release-notes)

k6 encodes `null` and `undefined` form fields as empty values and warns when it cannot encode a nested object as a form field.

### Digest authentication without a usable challenge

(2026-11-grafana-k6-release-notes)

A Digest-authenticated request now returns a regular HTTP 401 response with an empty body if the server supplies no usable challenge.

### Boolean attributes in HTML form serialization

(2026-11-grafana-k6-release-notes)

Form serialization now uses the presence of `checked` and `disabled`. A control with `disabled="false"` is excluded from submission, and a checkbox with `checked="false"` is treated as checked.

### First HTML selector match

(2.1.0)

`Selection.single(selector)` returns a selection containing at most the first matching element, even when the selector matches multiple elements.

```javascript
import { parseHTML } from 'k6/html';

const doc = parseHTML('<h1>First</h1><h1>Second</h1>');
const title = doc.single('h1').text();
```

### gRPC special float values

(1.2.0)

gRPC now marshals the float values `NaN` and `Infinity` as the strings `"NaN"` and `"Infinity"`. Update checks that expect `null` for these values.

### gRPC authority pseudo-header

(1.2.0)

The gRPC module supports the HTTP/2 `:authority` pseudo-header.

### Structured gRPC error details

(2026-11-grafana-k6-release-notes)

Read `response.error?.details` to inspect structured payloads from `grpc-status-details-bin`, such as validation errors or retry information. k6 resolves standard detail types and custom types loaded through the client, and supplies the error code and message even if it cannot convert the details.

## TLS certificates and cipher suites

### Fetch missing TLS intermediates

(2026-09-grafana-k6-release-notes)

Set `tlsAIAFetch: true` in script options to let k6 fetch missing intermediate certificates for HTTP and gRPC connections while still verifying the server's identity. Fetching is opt-in.

### TLS intermediate certificate bundles

(2026-11-grafana-k6-release-notes)

With `tlsAIAFetch` enabled, k6 can complete the certificate chain using intermediates served in PKCS#7/CMS bundles, including PEM-armored bundles.

### ChaCha20 TLS cipher-suite names

(2026-11-grafana-k6-release-notes)

TLS cipher-suite configuration now accepts `TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256` and `TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256`.

## WebSockets

### WebSocket close codes and reasons

(1.5.0)

In `k6/experimental/websockets`, pass a code and reason to the socket's `close()` method, as in `socket.close(1000, 'Normal closure')`. Read `code` and `reason` from the `close` event.

### WebSocket buffering for typed arrays

(1.8.0)

Sending a typed array now increments `bufferedAmount`, so scripts tracking queued WebSocket data can account for typed-array sends.

### WebSocket ready-state constants

(2026-09-grafana-k6-release-notes)

The `WebSocket` constructor and socket instances in `k6/websockets` now expose `CONNECTING`, `OPEN`, `CLOSING`, and `CLOSED`. For example, check `socket.readyState === WebSocket.OPEN` before sending.

## JavaScript encoding, streams, and promises

### Global text encoding

(2.2.0)

`TextEncoder` and `TextDecoder` are available without imports in both init and VU code.

```javascript
const bytes = new TextEncoder().encode('hello');
const text = new TextDecoder().decode(bytes);
```

### Built-in byte encoding, Set operations, and raw JSON

(2026-09-grafana-k6-release-notes)

k6 now supports `Uint8Array.fromHex()`, `fromBase64()`, `toHex()`, and `toBase64()`, Set methods including `difference()`, `intersection()`, and `union()`, and `Error.isError()`. Use `JSON.rawJSON()` to serialize an exact numeric literal without converting it to a JavaScript `Number`, and `JSON.isRawJSON()` to recognize raw JSON values.

```javascript
JSON.stringify({ id: JSON.rawJSON('9007199254740993') });
```

### Experimental writable streams

(2.2.0)

Import `WritableStream` from `k6/experimental/streams` to write to a WHATWG-style sink. `getWriter()` returns a `WritableStreamDefaultWriter`.

```javascript
import { WritableStream } from 'k6/experimental/streams';

export default async function () {
  const writer = new WritableStream({ write: chunk => console.log(chunk) }).getWriter();
  await writer.write('hello');
  await writer.close();
}
```

### Pending promises at event-loop exhaustion

(2026-11-grafana-k6-release-notes)

A script function that returns a pending promise now produces an error when the event loop runs out of work that could settle it. Normal scenario and test shutdowns follow the usual interruption handling.

### Unhandled promise rejections

(2026-11-grafana-k6-release-notes)

k6 classifies unhandled promise rejections as script exceptions, with the script-error abort reason and an `unhandled script exception` log hint.

## Crypto and one-time passwords

### Ed25519 and X25519 in Web Crypto

(2026-11-grafana-k6-release-notes)

`crypto.subtle` supports Ed25519 signing and verification and X25519 key agreement. Both algorithms support key generation and import and export, including JWK, for example `await crypto.subtle.generateKey('Ed25519', true, ['sign', 'verify'])`.

### PBKDF2 key derivation

(1.6.0)

The global Web Crypto API now supports `PBKDF2` as the algorithm for password-based key derivation with `crypto.subtle.deriveKey()`.

### Zero-length RSA-PSS salts

(1.6.0)

RSA-PSS signing and verification now throw an exception when passed `saltLength: 0`.

### ECDH bit lengths

(2026-11-grafana-k6-release-notes)

`crypto.subtle.deriveBits()` with ECDH accepts lengths that are not multiples of eight and clears the unused trailing bits of the last byte.

### TOTP generation and verification

(1.6.0)

The `TOTP` library takes a Base32 secret and a digit count. Await `gen()` to generate the current code and `verify(code)` to check it.

```javascript
import { TOTP } from 'https://jslib.k6.io/totp/1.0.0/index.js';

export default async function () {
  const totp = new TOTP('GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ', 6);
  const code = await totp.gen();
  console.log(await totp.verify(code));
}
```
