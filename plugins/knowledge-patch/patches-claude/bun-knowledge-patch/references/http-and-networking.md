# HTTP and networking

- [HTTP servers and routing](#http-servers-and-routing)
- [Fetch, HTTP clients, and proxies](#fetch-http-clients-and-proxies)
- [WebSocket clients and servers](#websocket-clients-and-servers)
- [TCP, UDP, DNS, and Unix sockets](#tcp-udp-dns-and-unix-sockets)
- [TLS and certificates](#tls-and-certificates)
- [Node HTTP and HTTP/2 APIs](#node-http-and-http2-apis)
- [Cookies and upgrades](#cookies-and-upgrades)

Related topics

- [Frontend development and HTML](build-and-frontend.md#frontend-development-and-html)
- [S3 objects and transfers](databases-and-storage.md#s3-objects-and-transfers)
- [Child processes, workers, and cluster](node-compatibility.md#child-processes-workers-and-cluster)
- [Removed HTTP server inspector option](../SKILL.md#removed-http-server-inspector-option)
- [WebSocket client agent option](../SKILL.md#websocket-client-agent-option)

## HTTP servers and routing

### Built-in HTTP routing
Version boundary: Changed in Bun 1.2.3

`Bun.serve()` renamed `static` to `routes`. The route map supports method-specific handlers, async responses, and typed parameters on `req.params`. The `fetch` handler is optional when `routes` is set.

```ts
Bun.serve({
  routes: {
    "/users/:id": {
      GET: (req) => Response.json({ id: req.params.id }),
    },
  },
})
```

Source: <https://bun.sh/blog/bun-v1.2.3#built-in-routing-for-bun-serve>

### Hono default exports
Version boundary: Changed in Bun 1.2.4

A Hono instance can again be the default export of a Bun server entry point. Bun accepts `export default app` even when the instance has Hono’s own `routes` property.

Source: <https://bun.sh/blog/bun-v1.2.4#fixed-regression-from-v1-2-3-affecting-hono>

### HSTS headers behind TLS-terminating proxies
Version boundary: Changed in Bun 1.2.5

`Bun.serve()` and `node:http` preserve the `Strict-Transport-Security` response header over HTTP, so it can reach clients through a proxy that terminates HTTPS.

Source: <https://bun.sh/blog/bun-v1.2.5#fixed-strict-transport-security-headers>

### Catch-all route callbacks
Version boundary: Changed in Bun 1.2.6

The global `"/*"` route in `Bun.serve()` accepts a callback, as in `Bun.serve({ routes: { "/*": () => new Response("Hello") } })`.

Source: <https://bun.sh/blog/bun-v1.2.6#fixed-global-catch-all-routes-with-callback-handlers-in-bun-serve>

### HTTP response body writes for HEAD requests
Version boundary: Changed in Bun 1.2.10

With `node:http` `createServer({ rejectNonStandardBodyWrites: true })`, writing a response body for a HEAD request throws. With the option omitted, set to `undefined`, or set to `false`, the server ignores the body write.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-rejectnonstandardbodywrites-behavior-in-node-js-http-module>

### Method-specific static HTTP routes
Version boundary: Changed in Bun 1.2.14

In `Bun.serve()` route maps, HTTP method keys can now map directly to an HTML import or a static `Response`. Matching method-specific routes take precedence over `/*`.

```ts
import homepage from "./index.html";

Bun.serve({
  routes: {
    "/": { GET: homepage, OPTIONS: new Response(null, { status: 204 }) },
  },
});
```

Source: <https://bun.sh/blog/bun-v1.2.14>

### Files in static routes
Version boundary: Added in Bun 1.2.16

Pass a `Bun.file()` directly as a route value to serve the file without reading it into a buffer yourself.

```js
Bun.serve({ routes: { "/report.pdf": Bun.file("./report.pdf") } });
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### Conditional requests for static routes
Version boundary: Added in Bun 1.2.20

`Bun.serve()` automatically generates an `ETag` for static routes, such as a route whose value is a `Response`. If a request's `If-None-Match` matches the tag, Bun returns `304 Not Modified`.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Close idle HTTP server connections
Version boundary: Added in Bun 1.2.22

On a `node:http` server, call `server.closeIdleConnections()` after `server.close()` to close idle keep-alive sockets while active requests finish.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Errors thrown by HTMLRewriter handlers
Version boundary: Changed in Bun 1.2.22

Exceptions thrown inside `HTMLRewriter` handlers propagate as catchable JavaScript errors.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Content-Type for static responses with Unicode
Version boundary: Changed in Bun 1.3.3

`Bun.serve()` now sends the `Content-Type` header for static `Response` objects created with a string body containing Unicode characters.

Source: <https://bun.sh/blog/bun-v1.3.3>

### URLPattern
Version boundary: Added in Bun 1.3.4

Bun exposes the global `URLPattern` Web API, which accepts a pattern string or an options object. Use `test()` for a boolean match or `exec()` to get the match and its groups, with `null` for a URL that fails to match.

```js
const pattern = new URLPattern({ pathname: "/users/:id" });
const match = pattern.exec("https://example.com/users/123");
console.log(match?.pathname.groups.id); // "123"
```

Source: <https://bun.sh/blog/bun-v1.3.4>

### Server protocol type declaration
Version boundary: Changed in Bun 1.3.4

The TypeScript type for the server returned by `Bun.serve()` now includes its existing `protocol` property.

Source: <https://bun.sh/blog/bun-v1.3.4>

### Deferred connection acceptance in `Bun.serve()`
Version boundary: Changed in Bun 1.3.12

`Bun.serve()` enables `TCP_DEFER_ACCEPT` on Linux and the `dataready` accept filter on FreeBSD. The kernel defers accepting the connection until the client sends data, such as an HTTP request or TLS ClientHello.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Streaming file responses on HTTPS and Windows
Version boundary: Changed in Bun 1.3.13

In `Bun.serve()`, file responses such as `new Response(Bun.file("./video.mp4"))` now stream incrementally over HTTPS and on Windows, both in static routes and in handler responses.

Source: <https://bun.sh/blog/bun-v1.3.13>

### Byte ranges for file responses
Version boundary: Added in Bun 1.3.13

`Bun.serve()` automatically handles `Range` headers on whole-file `200` responses backed by `Bun.file()` in static routes, dynamic routes, and `fetch` handlers. A valid single range such as `bytes=0-1023`, `bytes=1024-`, or `bytes=-500` produces `206 Partial Content` with `Content-Range). Invalid ranges return `416 Range Not Satisfiable`, and multi-range requests receive the full body.

Source: <https://bun.sh/blog/bun-v1.3.13>

### CardDAV address book creation requests
Version boundary: Changed in Bun 1.3.13

`Bun.serve()` and `fetch()` now recognize the CardDAV `MKADDRESSBOOK` HTTP method.

Source: <https://bun.sh/blog/bun-v1.3.13>

### HTTP/3 in `Bun.serve()`
Version boundary: Added in Bun 1.3.14

Set `http3: true` with `tls` to serve HTTP/3 over UDP on the same port as TCP, with the same `fetch` handler and routes. HTTP/1.1 and HTTP/2 responses advertise HTTP/3 via `Alt-Svc`. For an HTTP/3-only server, also set `http1: false`.

```js
Bun.serve({
  port: 443,
  tls: { cert: Bun.file("cert.pem"), key: Bun.file("key.pem") },
  http3: true,
  fetch: () => new Response("hi"),
});
```

This feature is highly experimental. Do not deploy `http3: true` to production yet. Unix socket addresses skip the HTTP/3 listener, `server.upgrade()` returns `false` over HTTP/3, and 0-RTT is disabled. Trailers and `Expect: 100-continue` are unsupported.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Directory routes in `Bun.serve()`
Version boundary: Added in Bun 1.4.0

A route with a `dir` value serves files beneath that directory and serves `index.html` for directories. Bun supplies content types and cache validators, handles conditional and range requests, and on Linux prevents symlinks from resolving outside the served directory.

```js
Bun.serve({ routes: { "/static/*": { dir: "./public" } } });
```

Source: <https://bun.sh/blog/bun-v1.4>

### File response preconditions
Version boundary: Changed in Bun 1.4.0

Static routes and `Bun.file()` responses return `304 Not Modified` when `If-Modified-Since` shows that the file is unchanged. A failed `If-Match` or `If-Unmodified-Since` check returns `412 Precondition Failed`.

Source: <https://bun.sh/blog/bun-v1.4>

### HTTP stream backpressure
Version boundary: Changed in Bun 1.4

`Bun.serve()` pauses and resumes streamed request and response bodies according to connection backpressure. In particular, a response stream's `pull()` waits for the send buffer to drain when it fills, and `fetch()` applies backpressure to incoming response bodies.

Source: <https://bun.sh/blog/bun-v1.4>

### Duplicate and empty HTTP header values
Version boundary: Changed in Bun 1.4.0

`fetch()` responses and `Bun.serve()` requests join duplicate header values, including custom ones, with a comma. `fetch()` retains present but empty headers as `""`, and `getSetCookie()` still exposes separate `Set-Cookie` values.

Source: <https://bun.sh/blog/bun-v1.4>

### Graceful HTTP server shutdown
Version boundary: Changed in Bun 1.4.0

`server.stop()` closes idle connections immediately, lets active responses finish, and resolves after the last connection closes. If a partial request keeps shutdown pending, `server.stop(true)` can force the connection closed even after graceful shutdown has started.

Source: <https://bun.sh/blog/bun-v1.4>

### Method-specific `Bun.serve()` routes
Version boundary: Changed in Bun 1.4.0

A route with a `GET` handler uses that handler for `HEAD` when the route has no explicit `HEAD` handler.

Source: <https://bun.sh/blog/bun-v1.4>

### Per-host client certificates in `Bun.serve()`
Version boundary: Changed in Bun 1.4.0

`Bun.serve({ tls: [...] })` enforces `requestCert` and `rejectUnauthorized` on individual `serverName` entries. When `http3: true`, the same settings apply over QUIC.

Source: <https://bun.sh/blog/bun-v1.4>

### Streaming UTF-8 text from requests and responses
Version boundary: Added in Bun 1.4.0

`Request.textStream()` and `Response.textStream()` return a `ReadableStream<string>` with UTF-8 decoding across chunk boundaries, a stripped leading BOM, and U+FFFD for invalid sequences.

```js
const response = await fetch("https://example.com");
for await (const chunk of response.textStream()) process.stdout.write(chunk);
```

Source: <https://bun.sh/blog/bun-v1.4>

### Response errors in `Bun.serve()`
Version boundary: Changed in Bun 1.4

A returned `Response` with an already-used body or a status outside 100–999, including `Response.error()`, invokes the server's `error()` handler. Once the status line is committed, `error()` cannot run again for that response.

Source: <https://bun.sh/blog/bun-v1.4>

### HTTP/2 in `Bun.serve()`
Version boundary: Added in Bun 1.4.1

Set `http2: true` to serve HTTP/2 alongside HTTP/1.1 on the same port with the same `routes` and `fetch` handler. TLS connections negotiate with ALPN, cleartext clients must send the HTTP/2 preface, and `http1: false` refuses HTTP/1.x clients. HTTP/2 currently lacks WebSocket and response trailer support.

```js
Bun.serve({ http2: true, fetch: () => new Response("hello") });
```

Source: <https://bun.sh/blog/bun-v1.4.1#bun-serve-supports-http-2>

### Conditional range requests in Bun.serve
Version boundary: Added in Bun 1.4.3

A file download request with `Range` and `If-Range` gets `206 Partial Content` if the file is unchanged, or `200 OK` with the full body if it changed. To resume at byte 1000, send `Range: bytes=1000-` and set `If-Range` to the earlier response's `Last-Modified` value.

Source: <https://bun.com/blog/bun-v1.4.3>

### Async generators as response bodies
Version boundary: Added in Bun 1.0.27

Pass an async generator to `Response` to stream its yielded chunks.

```js
async function* body() {
  yield new TextEncoder().encode("hello");
}

const response = new Response(body());
console.log(await response.text());
```

Source: <https://bun.sh/blog>

## Fetch, HTTP clients, and proxies

### Zstandard responses in `fetch()`
Version boundary: Changed in Bun 1.2.14

Bun's HTTP client automatically decompresses responses with `Content-Encoding: zstd`. The default `Accept-Encoding` is now `gzip, deflate, br, zstd`, and callers can explicitly request Zstandard with `Accept-Encoding: zstd`.

Source: <https://bun.sh/blog/bun-v1.2.14>

### Custom Connection header in fetch
Version boundary: Changed in Bun 1.2.19

`fetch()` honors a caller-provided `Connection` header, so requests can override `keep-alive`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Default User-Agent for fetch()
Version boundary: Added in Bun 1.2.21

Run `bun --user-agent "MyApp/1.0" app.js` to override the default HTTP `User-Agent` for `fetch()` requests made by the application.

Source: <https://bun.sh/blog/bun-v1.2.21>

### HTTP CONNECT requests
Version boundary: Added in Bun 1.2.23

Servers created with `http.createServer()` from `node:http` support the HTTP `CONNECT` method.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Custom headers for fetch proxies
Version boundary: Added in Bun 1.3.4

Pass `proxy: { url, headers }` to `fetch()` to send custom headers on the `CONNECT` request for HTTPS targets or the direct proxy request for HTTP targets. A supplied `Proxy-Authorization` header takes precedence over credentials in the proxy URL.

```js
await fetch("https://example.com", {
  proxy: {
    url: "http://proxy.example.com:8080",
    headers: { "Proxy-Authorization": "Bearer example-token" },
  },
});
```

Source: <https://bun.sh/blog/bun-v1.3.4>

### HTTP agent connection reuse
Version boundary: Changed in Bun 1.3.4

A `node:http` agent created with `keepAlive: true` now reuses eligible connections across requests that share the agent.

Source: <https://bun.sh/blog/bun-v1.3.4>

### Outgoing HTTP header casing
Version boundary: Changed in Bun 1.3.7

`fetch()` and `node:https` preserve the original casing of outgoing header names. For example, `fetch()` sends `Content-Type` with that casing whether you supply it in a plain object or set it with `headers.set("Content-Type", "text/plain")` on a `Headers` instance.

Source: <https://bun.sh/blog/bun-v1.3.7>

### HTTP header count limit
Version boundary: Changed in Bun 1.3.7

Bun raises the maximum number of headers in an HTTP request or response from 100 to 200.

Source: <https://bun.sh/blog/bun-v1.3.7>

### GET request bodies in `node:http`
Version boundary: Changed in Bun 1.3.7

`node:http` now supports request bodies on GET requests.

Source: <https://bun.sh/blog/bun-v1.3.7>

### `NO_PROXY` applies to explicit proxies
Version boundary: Changed in Bun 1.3.9

`fetch()` and the built-in `WebSocket` constructor bypass the proxy for destinations matching `NO_PROXY`, including when the caller passes a `proxy` option.

Source: <https://bun.sh/blog/bun-v1.3.9>

### HTTP proxy requests on keep-alive connections
Version boundary: Changed in Bun 1.3.9

HTTP proxy servers built with Bun can handle multiple sequential requests with absolute URLs on the same keep-alive connection.

Source: <https://bun.sh/blog/bun-v1.3.9>

### Keepalive with custom TLS settings
Version boundary: Changed in Bun 1.3.10

`fetch()` and `bun install` automatically use keepalive pooling for connections with custom TLS settings, including client certificates for mutual TLS and custom CA certificates.

Source: <https://bun.sh/blog/bun-v1.3.10>

### Reuse of HTTPS proxy tunnels
Version boundary: Changed in Bun 1.3.12

Sequential proxied HTTPS requests can reuse the CONNECT tunnel and the TLS session inside it. The pool is keyed by proxy host and port, proxy credentials, target host and port, and TLS configuration.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Proxy environment changes take effect in `fetch()`
Version boundary: Changed in Bun 1.3.12

Changes to `process.env.HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` or their lowercase variants take effect on the next `fetch()` call.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Experimental HTTP/2 in `fetch()`
Version boundary: Added in Bun 1.3.14

Use `fetch("https://example.com", { protocol: "http2" })` to require HTTP/2 over TLS, with `"h2"` as an alias. An endpoint without HTTP/2 support fails with `HTTP2Unsupported`. To opt in globally, use `bun run --experimental-http2-fetch app.js` or set `BUN_FEATURE_FLAG_EXPERIMENTAL_HTTP2_CLIENT=1`. A request pinned to `"http1.1"` or `"h1"` uses HTTP/1.1 regardless of that setting.

The HTTP/2 client supports streaming uploads and transparently retries `REFUSED_STREAM` and graceful `GOAWAY` for replayable bodies, up to five attempts. HTTP proxies and CONNECT tunnels, Unix sockets, server push, and cleartext HTTP/2 are unsupported.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Experimental HTTP/3 in `fetch()`
Version boundary: Added in Bun 1.3.14

Use `fetch("https://example.com", { protocol: "http3" })` or the alias `"h3"`. This is a highly experimental early preview and the API may change.

For automatic upgrades, use `bun --experimental-http3-fetch app.ts` or set `BUN_FEATURE_FLAG_EXPERIMENTAL_HTTP3_CLIENT=1`. An HTTPS response advertising HTTP/3 via `Alt-Svc` enables QUIC on subsequent eligible requests to that origin. Proxied, Unix socket, `sendfile`, and protocol-pinned requests are ineligible for automatic upgrades. Cross-origin redirects reevaluate from HTTP/1.1.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Request compression in `fetch()`
Version boundary: Added in Bun 1.4.0

Set `compress` to `true`, an encoding (`gzip`, `deflate`, `br`, or `zstd`), or an object with `encoding` and an optional `level`. Bun compresses buffered bodies and sets `Content-Encoding` and the compressed `Content-Length`, while streaming bodies pass through unchanged.

```js
await fetch("https://example.com/upload", {
  method: "POST",
  body: JSON.stringify({ message: "hello" }),
  compress: "gzip",
});
```

Source: <https://bun.sh/blog/bun-v1.4>

### TLS identity checks before sending a request
Version boundary: Changed in Bun 1.4.0

A `fetch()` option of `tls: { checkServerIdentity }` runs the callback after the TLS handshake and before sending any of the request, including on each redirect hop. Returning an `Error` rejects the fetch with that error and prevents the request on that hop from being sent.

Source: <https://bun.sh/blog/bun-v1.4>

### Fetch failure and body state
Version boundary: Changed in Bun 1.4.0

Network errors reject `fetch()` or a response body read with `TypeError` and retain `.code`. A failed read sets `bodyUsed` and further reads reject with `ERR_BODY_ALREADY_USED`, while aborting the signal makes pending and later reads reject with `AbortError` or the abort reason even if the body already arrived.

Source: <https://bun.sh/blog/bun-v1.4>

### Redirect proxy selection
Version boundary: Changed in Bun 1.4.0

`fetch()` reevaluates `http_proxy` and `no_proxy` on each redirect hop, so the redirect destination determines which proxy rules apply.

Source: <https://bun.sh/blog/bun-v1.4>

### URL objects in proxy options
Version boundary: Added in Bun 1.4

Both `fetch()` and the built-in `WebSocket` client accept a `URL` instance as `proxy` or as the `url` field in a `proxy` object. For example, `fetch("https://example.com", { proxy: new URL("http://proxy.example:8080") })` uses the given HTTP proxy.

Source: <https://bun.sh/blog/bun-v1.4>

### Response header deadline in `fetch()`
Version boundary: Changed in Bun 1.4.0

The idle timeout, which still defaults to 300 seconds, sets a single deadline for receiving the entire response header block. Partial headers leave that deadline in place.

Source: <https://bun.sh/blog/bun-v1.4>

### Backpressure on downloads
Version boundary: Changed in Bun 1.4.1

`fetch()` and S3 downloads pause once 256 KiB of the body is unread. Discarding a `Response` without reading it closes its connection.

Source: <https://bun.sh/blog/bun-v1.4.1#bun-write-path-response-streams-to-disk>

### Unix sockets in `fetch()`
Version boundary: Changed in Bun 1.4.1

`fetch(url, { unix, tls: { ca } })` honors the custom CA and can reuse the socket connection across requests. Relative `unix` paths also resolve correctly after `process.chdir()`.

Source: <https://bun.sh/blog/bun-v1.4.1#fetch-reuses-unix-socket-connections>

### Invalid JSON diagnostics from `.json()`
Version boundary: Changed in Bun 1.4.2

On `Response`, `Blob`, `Bun.file()`, and `proc.stdout`, `.json()` now rejects invalid JSON with the same `SyntaxError` message as `JSON.parse()`.

Source: <https://bun.sh/blog/bun-v1.4.2>

### Fetch sessions
Version boundary: Added in Bun 1.4.3

A `Bun.FetchSession` has a private connection pool and TLS, proxy, and keep-alive defaults that per-request options can override, with the session's `tls.checkServerIdentity` running once per connection. The bound `session.fetch` can be passed to clients that accept a fetch function, and `session.close()` or `using` closes idle connections.

Source: <https://bun.com/blog/bun-v1.4.3>

### Proxy tunnel rejections in fetch
Version boundary: Changed in Bun 1.4.3

When a proxy answers `CONNECT` with a non-2xx status, `fetch()` rejects with `ERR_PROXY_TUNNEL`. The error exposes the proxy's `status` and `headers`.

Source: <https://bun.com/blog/bun-v1.4.3>

### Separate TLS options for HTTPS proxies
Version boundary: Added in Bun 1.4.4

By default, `tls` applies to both an HTTPS proxy and the destination server. When you set `proxy.tls`, the proxy uses only those settings and the destination uses only `tls`.

Source: <https://bun.com/blog/bun-v1.4.4>

### Request options and response headers
Version boundary: unversioned, documented as of 2026-12-20

`fetch()` ignores `integrity`, and `Request` ignores `credentials`, `integrity`, `referrer`, and `referrerPolicy` and lacks `keepalive` and `duplex`. A string-backed `Response` omits the default `content-type` from its `headers`, although `Bun.serve()` still sends it.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Preconnect for `fetch()` from the CLI
Version boundary: Added in Bun 1.1.21

Use `--fetch-preconnect` to start opening a connection to a URL before the application makes its first fetch request.

```sh
bun --fetch-preconnect https://example.com ./app.js
```

Source: <https://bun.sh/blog>

## WebSocket clients and servers

### WebSocket exports from node:http
Version boundary: Added in Bun 1.2.2

`const { WebSocket, CloseEvent, MessageEvent } = require("node:http")` gives the same constructors as the corresponding globals.

Source: <https://bun.sh/blog/bun-v1.2.2#added-websocket-exports-in-node-http>

### WebSocket upgrades in explicit routes
Version boundary: Changed in Bun 1.2.5

A handler under `Bun.serve()`'s `routes` can upgrade a request using its second argument, the server. With a `websocket` handler configured, the route can return without a response when `server.upgrade(req)` succeeds.

Source: <https://bun.sh/blog/bun-v1.2.5#fixed-websocket-upgrades-with-bun-serve-routes>

### WebSocket client compression
Version boundary: Added in Bun 1.2.18

The built-in `WebSocket` client negotiates `permessage-deflate` by default with servers that support it. Read `ws.extensions` after the connection opens to see the negotiated compression parameters.

Source: <https://bun.sh/blog/bun-v1.2.18>

### WebSocket error payload
Version boundary: Changed in Bun 1.2.19

A `WebSocket`'s `"error"` event now carries an `Error` object where it previously carried a string.

Source: <https://bun.sh/blog/bun-v1.2.19>

### WebSocket client subprotocol negotiation
Version boundary: Changed in Bun 1.2.22

Pass the offered protocols as the second argument, as in `new WebSocket(url, ["chat", "superchat"])`, and read the server's selection from `ws.protocol` after the connection opens. Bun rejects an invalid selection or a handshake that omits a required selection.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Override WebSocket handshake headers
Version boundary: Added in Bun 1.2.22

Pass a `headers` object to override `Host`, `Sec-WebSocket-Protocol`, or `Sec-WebSocket-Key`, as in `new WebSocket(url, { headers: { Host: "proxy.example.com" } })`. Bun generates required headers you omit, and a supplied `Sec-WebSocket-Key` must encode 16 bytes in base64.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Server WebSocket subscriptions
Version boundary: Added in Bun 1.3.2

`ws.subscriptions` on a `ServerWebSocket` gives the connection's current topics without duplicates. It returns an empty array once the socket closes.

Source: <https://bun.sh/blog/bun-v1.3.2>

### HTTP and HTTPS proxies for WebSocket clients
Version boundary: Added in Bun 1.3.6

For `ws://` and `wss://` connections through HTTP or HTTPS proxies, pass the built-in `WebSocket` constructor a `proxy` URL with optional Basic auth credentials, or an object with `url` and custom `headers`. The `tls` option now accepts the full `fetch()` TLS configuration, including `ca`, `cert`, `key`, and `passphrase`.

```js
new WebSocket("wss://example.com", {
  proxy: { url: "http://proxy:8080", headers: { "Proxy-Authorization": "Bearer token" } },
});
```

Source: <https://bun.sh/blog/bun-v1.3.6>

### WebSocket decompressed message limit
Version boundary: Changed in Bun 1.3.6

The built-in WebSocket client rejects messages larger than 128 MB after decompression.

Source: <https://bun.sh/blog/bun-v1.3.6>

### Basic authentication from WebSocket URLs
Version boundary: Changed in Bun 1.3.7

`new WebSocket("ws://user:pass@example.com/socket")` sends a Basic `Authorization` header during the upgrade handshake. An explicit `Authorization` header in the constructor options takes precedence.

Source: <https://bun.sh/blog/bun-v1.3.7>

### WebSocket clients over Unix domain sockets
Version boundary: Added in Bun 1.3.13

The `WebSocket` client accepts `ws+unix://` and `wss+unix://`, with TLS over the socket for the latter, and both schemes bypass proxies and default the `Host` header to `localhost`. Use `new WebSocket("ws+unix:///tmp/app.sock:/api/stream?x=1")` to append an HTTP request path and query after the socket path.

Source: <https://bun.sh/blog/bun-v1.3.13>

### WebSocket client compression opt-out
Version boundary: Changed in Bun 1.3.14

`new WebSocket(url, { perMessageDeflate: false })` suppresses the compression offer in the upgrade request with both the global client and `ws`. The handshake fails if the server responds with `Sec-WebSocket-Extensions` when the client offered no extensions.

Source: <https://bun.sh/blog/bun-v1.3.14>

### WebSocket broadcast return values
Version boundary: Changed in Bun 1.4.0

`server.publish()`, `ws.publish()`, `ws.publishText()`, and `ws.publishBinary()` return `0` if a subscriber dropped the message or the topic had no subscribers. A return value of `-1` indicates backpressure, while a positive return value gives the byte count.

Source: <https://bun.sh/blog/bun-v1.4>

### WebSocket close timing and validation
Version boundary: Changed in Bun 1.4.0

Client `close()` and `terminate()` queue the `close` event, so wait for it before relying on `CLOSED`. `close()` accepts codes 1000–1003, 1007–1014, and 3000–4999, throws `InvalidAccessError` for other codes and `SyntaxError` for reasons over 123 UTF-8 bytes, and `ping()` and `pong()` throw `RangeError` for payloads over 125 bytes in the client, server, and `ws` APIs.

Source: <https://bun.sh/blog/bun-v1.4>

### WebSocket client backpressure
Version boundary: Changed in Bun 1.4.1

Bun's client exposes `socket.pause()`, `socket.resume()`, and `socket.isPaused`. Pausing stops TCP reads, though messages already decoded can still arrive. `bufferedAmount` reports queued outgoing bytes, and `pause()`, `resume()`, and `bufferedAmount` work in `ws` too.

Source: <https://bun.sh/blog/bun-v1.4.1#websocket-supports-pause-and-resume>

### Binary payload types on server WebSockets
Version boundary: Changed in Bun 1.4.1

Set `ws.binaryType = "blob"` on a `ServerWebSocket` or built-in `ws` socket to receive binary messages as `Blob` objects. On a `ws` server socket, `"arraybuffer"` mode now yields an `ArrayBuffer`.

Source: <https://bun.sh/blog/bun-v1.4.1#binarytype-blob-on-server-websockets>

### Built-in `ws` compatibility and defaults
Version boundary: Changed in Bun 1.4.4

`createWebSocketStream()` supports backpressure, `WebSocketServer` accepts arbitrary `Duplex` sockets, and `perMessageDeflate` negotiates compression. Client options such as `createConnection`, `lookup`, `handshakeTimeout` and `followRedirects` now take effect. `maxPayload` is enforced for clients and servers and defaults to 100 MiB.

`ws` servers start without an idle timeout, automatic pings or a backpressure limit. An `'error'` event without a listener becomes an uncaught exception, so add listeners to each client and server socket. `send()` throws while the socket is `CONNECTING`.

Source: <https://bun.com/blog/bun-v1.4.4>

### Global WebSocket closing handshake
Version boundary: Changed in Bun 1.4.4

The global `WebSocket` fires `close` once the connection has closed. Calling `close()` without a code sends an empty Close frame and both ends report 1005, including `Bun.serve`'s close handler. An unanswered handshake reports 1006 after 30 seconds by default. Use `BUN_CONFIG_WS_CLOSE_TIMEOUT` to change the timeout or `ws.terminate()` to close immediately.

Source: <https://bun.com/blog/bun-v1.4.4>

### Global WebSocket failure events
Version boundary: Changed in Bun 1.4.4

Handshake, TLS, proxy and protocol failures fire `error` followed by `close` with code 1006. Read the failure description from `event.message` on the error event and the Node-style code from `event.error.code`. If an open socket loses its TCP connection, only `close` fires, with 1006.

Source: <https://bun.com/blog/bun-v1.4.4>

### Server WebSocket flow control and errors
Version boundary: Changed in Bun 1.4.4

In `Bun.serve`, `ws.pause()` stops reads so TCP backpressure reaches the client, and `ws.resume()` restarts reads. A `websocket.error(error, ws)` handler now also receives the socket when a WebSocket handler throws.

Source: <https://bun.com/blog/bun-v1.4.4>

### Global WebSocket binary message type
Version boundary: unversioned, documented as of 2026-12-21

The global `WebSocket` defaults to `binaryType: "nodebuffer"`, so binary messages arrive as `Buffer` objects. Node.js defaults to `"blob"`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## TCP, UDP, DNS, and Unix sockets

### UDP batching and backpressure
Version boundary: Added in Bun 1.2

`Bun.udpSocket()` can batch datagrams using `sendMany()`, which takes one `[data, port, address]` tuple per datagram. Supply a `socket.drain` callback to resume sending when backpressure clears.

Source: <https://bun.sh/blog/bun-v1.2#bun-udpsocket>

### UDP socket reuse
Version boundary: Changed in Bun 1.2.1

On Linux, `node:dgram` sockets can use `reusePort: true` to load-balance datagrams across processes bound to the same port. On other platforms, `reuseAddr: true` allows a socket to bind to an address already in use.

Source: <https://bun.sh/blog/bun-v1.2.1#fixed-dgram-socket-address-port-reuse>

### JavaScript errors in socket handlers
Version boundary: Changed in Bun 1.2.4

`node:net` converts socket exceptions to JavaScript `Error` instances before passing them to a `net.Socket` error handler.

Source: <https://bun.sh/blog/bun-v1.2.4#fixed-net-socket-error-handling>

### Socket address parsing
Version boundary: Added in Bun 1.2.4

`node:net` exports Node.js-compatible `SocketAddress`. Use `SocketAddress.parse()` to read the address family, address, and port from an IP socket address.

```js
import { SocketAddress } from "node:net"
const address = SocketAddress.parse("[0::1]:1234")
console.log(address.family, address.address, address.port) // ipv6 ::1 1234
```

Source: <https://bun.sh/blog/bun-v1.2.4#net-socketaddress>

### Abortable TCP servers
Version boundary: Added in Bun 1.2.5

Pass `signal` in `net.Server.listen()` options to close the server when the signal aborts. An already-aborted signal closes the server immediately, as in `server.listen({ port: 0, signal: AbortSignal.abort() })`.

Source: <https://bun.sh/blog/bun-v1.2.5#abortsignal-support-in-node-net>

### UDP local address after connecting
Version boundary: Changed in Bun 1.2.6

`Bun.udpSocket()` and `node:dgram` report the current local address after connecting. For example, a wildcard-bound IPv4 socket that connects to a loopback peer reports `127.0.0.1` as its local address.

Source: <https://bun.sh/blog/bun-v1.2.6#fixed-cached-udp-socket-address-reset-after-connection>

### Endpoint properties on `Bun.connect()` sockets
Version boundary: Added in Bun 1.2.9

Sockets from `Bun.connect()` expose `localAddress`, `localFamily`, `remoteFamily`, and `remotePort` with the same meanings as on `node:net.Socket`.

Source: <https://bun.sh/blog/bun-v1.2.9#added-fields-to-bun-connect-socket>

### IP address matching with `net.BlockList`
Version boundary: Added in Bun 1.2.12

Bun implements `BlockList` from `node:net`. Add individual IP addresses, ranges, or subnets with `addAddress()`, `addRange()`, or `addSubnet()`, then test an address with `check()`.

```js
import { BlockList } from "node:net";

const blocked = new BlockList();
blocked.addSubnet("203.0.113.0", 24);
console.log(blocked.check("203.0.113.7")); // true
```

Source: <https://bun.sh/blog/bun-v1.2.12>

### String ports in `node:net`
Version boundary: Changed in Bun 1.2.13

`node:net` converts a string passed as the port argument to a number when possible. For example, `createServer().listen("3000")` listens on TCP port 3000.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Connection controls in `node:net`
Version boundary: Added in Bun 1.2.16

Set `server.maxConnections` to cap simultaneous connections. Both `net.Socket` and `net.Server` support `net.BlockList` for filtering connections.

Source: <https://bun.sh/blog/bun-v1.2.16>

### Rejected promises in TCP connection listeners
Version boundary: Added in Bun 1.2.18

With `events.captureRejections = true` set before creating a `net.Server`, a rejected promise from an async `connection` listener destroys the incoming socket and emits `error` on that socket.

Source: <https://bun.sh/blog/bun-v1.2.18>

### Invalid addresses from custom DNS lookup
Version boundary: Changed in Bun 1.2.18

If the custom `lookup` callback passed to `net.connect()` supplies a non-string value where a single address is expected, the socket emits an `error` with code `ERR_INVALID_IP_ADDRESS`.

Source: <https://bun.sh/blog/bun-v1.2.18>

### IPv6 scope ID property
Version boundary: Changed in Bun 1.2.19

For IPv6 results from `os.networkInterfaces()`, the numeric `scope_id` property was renamed to `scopeid` to match Node.js.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Local port of a Bun socket
Version boundary: Added in Bun 1.3

Read `socket.localPort` from a socket returned by `Bun.connect()` to get the local port number.

Source: <https://bun.sh/blog/bun-v1.3>

### Windows named-pipe access checks
Version boundary: Changed in Bun 1.3.4

On Windows, `fs.access()` and `fs.accessSync()` can check named-pipe paths such as `\\.\pipe\my-pipe`.

Source: <https://bun.sh/blog/bun-v1.3.4>

### `Socket.reload()` handler types
Version boundary: Changed in Bun 1.3.9

The TypeScript declaration now matches the runtime requirement to wrap the handler in a `socket` property, as in `socket.reload({ socket: handler })`.

Source: <https://bun.sh/blog/bun-v1.3.9>

### UDP port reuse and implicit binding
Version boundary: Changed in Bun 1.3.11

`node:dgram` supports `reusePort: true` on platforms with `SO_REUSEPORT`, including macOS, and applies `SO_REUSEADDR` only when explicitly passed `reuseAddr: true`. On macOS, sending from an unbound IPv4 UDP socket now binds it implicitly to `0.0.0.0` on an automatically assigned port.

Source: <https://bun.sh/blog/bun-v1.3.11>

### UDP errors and truncated datagrams
Version boundary: Changed in Bun 1.3.12

On Linux, `Bun.udpSocket()` passes ICMP errors to the `error` handler and keeps the socket open. The `data` callback receives a fifth argument, `flags`, whose `truncated` property indicates that the received datagram exceeded the buffer.

```js
const socket = await Bun.udpSocket({
  socket: {
    data(_socket, payload, _port, _address, flags) {
      if (!flags.truncated) console.log(payload);
    },
    error(err) {
      console.error(err);
    },
  },
});
```

Source: <https://bun.sh/blog/bun-v1.3.12>

### Unix domain socket lifecycle
Version boundary: Changed in Bun 1.3.12

For `Bun.listen()`, `Bun.serve()`, and `net.Server`, binding to an existing Unix socket file fails with `EADDRINUSE`. Closing the listener removes its socket file.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Long Unix socket paths on macOS
Version boundary: Changed in Bun 1.3.12

On macOS, `Bun.serve({ unix })` and `fetch(url, { unix })` support Unix socket paths longer than 104 bytes.

Source: <https://bun.sh/blog/bun-v1.3.12>

### DNS result order and promise exports
Version boundary: Changed in Bun 1.3.12

`node:dns/promises` exports `getDefaultResultOrder()` and `getServers()`. `dns.getDefaultResultOrder()` returns the configured string, one of `"ipv4first"`, `"ipv6first"`, or `"verbatim"`.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Socket keepalive delay units
Version boundary: Changed in Bun 1.4.0

`Bun.Socket#setKeepAlive(true, delay)` takes milliseconds and leaves `TCP_KEEPIDLE` unchanged for delays under 1,000 ms. Use `socket.setKeepAlive(true, 60_000)` for 60 seconds, and expect `setKeepAlive(true)` to return `true`.

Source: <https://bun.sh/blog/bun-v1.4>

### Linux DNS lookup through the system resolver
Version boundary: Changed in Bun 1.4.0

On Linux, `dns.lookup()`, `dns.promises.lookup()`, and hostname resolution in `net.connect()` use `getaddrinfo()`, so `dns.setServers()` has no effect on those calls. `dns.resolve*()` continues to use c-ares, and `Bun.dns.lookup(host, { backend: "c-ares" })` explicitly selects that backend.

Source: <https://bun.sh/blog/bun-v1.4>

### Synchronous errors from UDP socket methods
Version boundary: Changed in Bun 1.4.0

`node:dgram` `bind()` on an already-bound socket throws `ERR_SOCKET_ALREADY_BOUND` synchronously. Calling `bind()`, `send()`, `address()`, `remoteAddress()`, or `close()` after closing the socket throws `ERR_SOCKET_DGRAM_NOT_RUNNING`.

Source: <https://bun.sh/blog/bun-v1.4>

### Accepted sockets and TLS handshake timeouts
Version boundary: Changed in Bun 1.4.0

`net.Server` and `tls.Server` no longer resume accepted sockets automatically, so bytes arriving before a `data` listener attaches are buffered. On a TLS handshake timeout, Bun emits `tlsClientError` followed by the socket's `timeout` event and leaves the socket open.

Source: <https://bun.sh/blog/bun-v1.4>

### Exceptions from Node-style callbacks
Version boundary: Changed in Bun 1.4.0

Exceptions thrown in `node:fs`, `node:dns`, and `crypto.pbkdf2()` callbacks now reach `uncaughtException` in place of `unhandledRejection`. Exceptions in TLS `onread` callbacks and `secureConnection` listeners also become uncaught exceptions.

Source: <https://bun.sh/blog/bun-v1.4>

### Local binding and half-closing TCP sockets
Version boundary: Changed in Bun 1.4.0

Pass `localAddress` and `localPort` to `net.Socket#connect()` or `Bun.connect()` to choose the local endpoint for an outbound connection. `net.Socket#end()` closes the write side while leaving the read side open.

Source: <https://bun.sh/blog/bun-v1.4>

### Experimental QUIC API
Version boundary: Added in Bun 1.4.0

`node:quic` implements the experimental Node 26 API, including `listen()`, `connect()`, bidirectional and unidirectional streams, HTTP/3 and raw QUIC, datagrams, 0-RTT resumption, path migration, stateless resets, per-SNI certificates, qlog, and keylog.

```js
import { readFileSync } from "node:fs";
import { listen } from "node:quic";

await listen((session) => {
  session.onstream = (stream) => stream.closed.catch(() => {});
}, {
  sni: { "*": { keys: [readFileSync("key.pem")], certs: [readFileSync("cert.pem")] } },
  onheaders() {
    this.sendHeaders({ ":status": "200" });
    this.writer.endSync();
  },
});
```

Source: <https://bun.sh/blog/bun-v1.4>

### Loopback resolution for `.localhost` names
Version boundary: Changed in Bun 1.4.1

`fetch()`, `WebSocket`, `Bun.connect()`, and `bun install` resolve `localhost` and `*.localhost` to `::1` and `127.0.0.1` without querying the system resolver. This change is scoped to those APIs and the installer.

Source: <https://bun.sh/blog/bun-v1.4.1#localhost-and-localhost-resolve-to-loopback-everywhere>

### UDP multicast membership
Version boundary: unversioned, documented as of 2026-12-20

`addMembership()` leaves an unbound `node:dgram` socket unbound. Call `bind()` before joining a multicast group.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### DNS resolver limitations
Version boundary: unversioned, documented as of 2026-12-20

`node:dns` lacks `resolveTlsa()` and ignores the `Resolver` option `maxTimeout`. Only the promise-based `dns.promises.Resolver` can be subclassed.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### TCP file descriptor handling
Version boundary: unversioned, documented as of 2026-12-20

`net.Server.listen(handle)` only accepts a handle of the form `{ fd }`. `new net.Socket({ fd })` wraps an existing descriptor for writes only, and `BlockList` lacks `toJSON()` and `fromJSON()`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Port reuse for TCP listeners
Version boundary: Added in Bun 1.1.38

`Bun.listen()` and `node:net` accept `reusePort` to let multiple TCP listeners bind to the same port on systems that support port reuse.

```js
import { createServer } from "node:net";

createServer().listen({ host: "127.0.0.1", port: 3000, reusePort: true });
```

Source: <https://bun.sh/blog>

### DNS caching and address-family order
Version boundary: unversioned, documented as of 2026-12-21

`dns.lookup()` accepts an empty hostname, and `dns.resolve*()` caches answers for their TTL up to one hour. Calling `dns.setDefaultResultOrder()` on the main thread also sets which address family `fetch()` and `Bun.connect()` try first throughout the process, including workers. Calling it from a worker changes only that worker's `dns.lookup()` default.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## TLS and certificates

### Additional CA certificate bundles
Version boundary: Changed in Bun 1.2.3

Set `NODE_EXTRA_CA_CERTS=/path/to/bundle.crt` to load a full bundle of additional trusted CA certificates for TLS connections.

Source: <https://bun.sh/blog/bun-v1.2.3#load-full-certificate-bundles-from-node-extra-ca-certs>

### TLS protocol version errors
Version boundary: Added in Bun 1.2.6

TLS configuration errors now use `ERR_TLS_INVALID_PROTOCOL_VERSION` for invalid protocol versions and `ERR_TLS_PROTOCOL_VERSION_CONFLICT` for conflicting version options.

Source: <https://bun.sh/blog/bun-v1.2.6#improved-tls-certificate-handling>

### Certificate verification error code
Version boundary: Changed in Bun 1.2.9

Bun now reports `UNKNOWN_CERTIFICATE_VERIFICATION_ERROR` where it previously reported `UNKKNOW_CERTIFICATE_VERIFICATION_ERROR`.

Source: <https://bun.sh/blog/bun-v1.2.9#fixed-certificate-verification-error-spelling>

### HTTPS server validation of `rejectUnauthorized`
Version boundary: Changed in Bun 1.2.11

Passing a string such as `"false"` as the `rejectUnauthorized` option to `node:https` `createServer()` now throws a `TypeError`. Pass a boolean for this option.

Source: <https://bun.sh/blog/bun-v1.2.11>

### Half-open TLS sockets
Version boundary: Changed in Bun 1.2.11

When `new tls.TLSSocket(socket, { allowHalfOpen: true })` receives a `net.Socket` or a `stream.Duplex`, the resulting TLS socket's `allowHalfOpen` is `false`. The same applies when the socket argument is `undefined`.

Source: <https://bun.sh/blog/bun-v1.2.11>

### Bundled root certificates in `node:tls`
Version boundary: Added in Bun 1.2.17

In this release, `getCACertificates()` returns only Bun's bundled trusted root certificates, as an array of PEM strings.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Opt in to the operating system's CA store
Version boundary: Added in Bun 1.2.23

Run `bun run --use-system-ca index.js` or set `NODE_USE_SYSTEM_CA=1` to trust the operating system's root certificates for TLS in addition to the built-in Mozilla CA store.

Source: <https://bun.sh/blog/bun-v1.2.23>

### System CA paths for TLS
Version boundary: Changed in Bun 1.3.2

TLS verification again loads the operating system's default CA paths. This restores system trust store support after a 1.3.0 regression that could cause HTTPS requests to fail with `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Bundled TLS roots
Version boundary: Changed in Bun 1.3.10

The bundled CA store moves from NSS 3.117 to 3.119 and drops four distrusted CommScope Public Trust roots (ECC Root-01, ECC Root-02, RSA Root-01, and RSA Root-02).

Source: <https://bun.sh/blog/bun-v1.3.10>

### Query system CA certificates without opting in
Version boundary: Changed in Bun 1.3.14

`tls.getCACertificates("system")` returns the OS trust store even without `--use-system-ca` or `NODE_USE_SYSTEM_CA=1`. The opt-in controls inclusion of system CAs in the `"default"` set.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Windows system certificate stores
Version boundary: Changed in Bun 1.3.14

With `--use-system-ca` or `NODE_USE_SYSTEM_CA=1` on Windows, Bun reads the `ROOT`, `CA`, and `TrustedPeople` stores, including Group Policy and enterprise locations. It filters certificates by server-auth extended key usage.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Server-side STARTTLS
Version boundary: Added in Bun 1.4

Use `socket.upgradeTLS({ isServer: true })` for the server side of an in-place TLS upgrade.

Source: <https://bun.sh/blog/bun-v1.4>

### Default server name in `tls.connect()`
Version boundary: Changed in Bun 1.3.13

When `servername` is omitted, `tls.connect()` now uses `host` for both SNI and certificate identity checks. If you connect by IP or through localhost and the certificate is issued for another name, pass that name as `servername` to avoid `ERR_TLS_CERT_ALTNAME_INVALID`.

Source: <https://bun.sh/blog/bun-v1.4>

### Certificate verification on Bun TCP sockets
Version boundary: Changed in Bun 1.4.0

`Bun.connect({ tls })`, `socket.upgradeTLS()`, and `Bun.listen()` with `requestCert: true` default to `rejectUnauthorized: true`. On a failed `Bun.connect()` verification, the `handshake` handler receives a socket with `authorized: false`, writes return `-1`, and the socket closes without delivering data. Pass the server’s private CA in `tls` when applicable.

Source: <https://bun.sh/blog/bun-v1.4>

### Client certificate checks in `node:tls` servers
Version boundary: Changed in Bun 1.4.0

`tls.createServer()` requests client certificates only with literal `requestCert: true` and rejects unverified clients by default, emitting `tlsClientError` and destroying the connection. For `tls.Server` and `tls.connect()`, only literal `rejectUnauthorized: false` disables verification through that option, and `tls.Server` ignores `NODE_TLS_REJECT_UNAUTHORIZED`.

Source: <https://bun.sh/blog/bun-v1.4>

### TLS session events and certificate configuration
Version boundary: Added in Bun 1.4.0

`node:tls` supports `session` and `keylog` events, `SNICallback`, `ALPNCallback`, PFX certificates, and errors with `code`, `library`, and `reason`. Use `secureContext.addCACert()` for one context or `tls.setDefaultCACertificates()` to set the process-wide defaults.

Source: <https://bun.sh/blog/bun-v1.4>

### Certificate hex casing
Version boundary: Changed in Bun 1.4.0

`X509Certificate#serialNumber`, the modulus from `toLegacyObject()`, and hex values returned by `tls.TLSSocket#getPeerCertificate()` use uppercase. Normalize the case before comparing against a lowercase serial pin.

Source: <https://bun.sh/blog/bun-v1.4>

### TLS server name in `fetch()`
Version boundary: Changed in Bun 1.4.1

The URL hostname supplies the default TLS server name and certificate identity while a custom `Host` header still goes to HTTP. To verify an IP endpoint against a named certificate, use `fetch("https://10.0.0.5/", { tls: { servername: "internal.example" } })`.

Source: <https://bun.sh/blog/bun-v1.4.1#fetch-verifies-tls-against-the-url-not-the-host-header>

### TLS handshake verification
Version boundary: Changed in Bun 1.4.3

`fetch()`, `WebSocket`, `Bun.connect()`, `Bun.RedisClient`, and `Bun.SQL` verify the server during the TLS handshake. `fetch()` rejects when a supplied `tls.checkServerIdentity` is a non-function or returns a truthy value.

Source: <https://bun.com/blog/bun-v1.4.3>

### Bundled TLS roots
Version boundary: Changed in Bun 1.4.3

Bun's bundled trust store moves to NSS 3.128 (Firefox 156). It adds SECOM and Telia roots and removes Entrust Root Certification Authority, ePKI, Atos TrustedRoot 2011, and SecureSign Root CA12.

Source: <https://bun.com/blog/bun-v1.4.3>

### Explicit client certificate requests on Bun servers
Version boundary: Changed in Bun 1.4.4

On `Bun.serve` and `Bun.listen`, setting `ca` alone no longer requests a client certificate. Set both `ca` and `requestCert: true` for mutual TLS.

Source: <https://bun.com/blog/bun-v1.4.4>

### Error code for expired certificates from unknown issuers
Version boundary: Changed in Bun 1.4.5

TLS verification reports `CERT_HAS_EXPIRED` when the certificate is expired and its issuer is unknown, matching Node.js.

Source: <https://bun.sh/blog/bun-v1.4.5>

### Certificate revocation lists and partial trust chains
Version boundary: Changed in Bun 1.4.5

When `allowPartialTrustChain` is enabled and `crl` is supplied, the chain must end at a self-issued certificate, matching Node.js.

Source: <https://bun.sh/blog/bun-v1.4.5>

### Custom root certificate validation
Version boundary: Changed in Bun 1.4.5

Bun applies stricter validation specifically to custom root certificates, so some legacy roots are now rejected.

Source: <https://bun.sh/blog/bun-v1.4.5>

### TLS session resumption and socket methods
Version boundary: unversioned, documented as of 2026-12-20

`node:tls` lacks `pskCallback`, OCSP stapling through `requestOCSP`, and the server’s `'newSession'` and `'resumeSession'` events. Bun ignores `ticketKeys`, so resumption cannot span processes.

`tlsSocket.renegotiate()` always fails, while `getEphemeralKeyInfo()` and `getSharedSigalgs()` return no information.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### HTTPS server TLS controls and sockets
Version boundary: unversioned, documented as of 2026-12-21

`https.Server` extends `tls.Server`. It supports `setSecureContext()`, `addContext()`, `getTicketKeys()`, `setTicketKeys()`, `SNICallback`, and ALPN through `ALPNProtocols` or `ALPNCallback`. It emits `'secureConnection'`, `'tlsClientError'`, and `'keylog'`. Both client sockets and server request sockets are `tls.TLSSocket` instances.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Pre-shared keys in `node:tls`
Version boundary: unversioned, documented as of 2026-12-21

Use `pskCallback` with `maxVersion: "TLSv1.2"` and select PSK cipher suites with `ciphers`, for example `ciphers: "PSK"`. TLS 1.3 never calls the callback. With TLS 1.3 enabled, a server with a certificate, including one selected by SNI, also accepts TLS 1.3 clients without the key.

A PSK handshake carries no certificate. Set the client's `checkServerIdentity` to `(host, cert) => (cert.raw ? tls.checkServerIdentity(host, cert) : undefined)`. A PSK does not satisfy `requestCert`.

Resumption skips the callback. With a PSK callback, a server resumes sessions only if its context has a `sessionIdContext` and the session was issued under that context for the same server name. A key can hold up to 512 bytes. An identity or `pskIdentityHint` can hold up to 256 bytes.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Node HTTP and HTTP/2 APIs

### HTTP/2 client request option validation
Version boundary: Changed in Bun 1.2.11

`node:http2` client requests now throw a `TypeError` for invalid types in `endStream`, `weight`, `parent`, `exclusive`, and `silent`. For example, `silent` must be a boolean and `weight` must be a number.

Source: <https://bun.sh/blog/bun-v1.2.11>

### HTTP/2 server header block size
Version boundary: Added in Bun 1.2.14

Set `maxSendHeaderBlockLength` in `node:http2` server options to limit the size of an outgoing header block in a frame, as in `http2.createServer({ maxSendHeaderBlockLength: 1024 * 1024 })`.

Source: <https://bun.sh/blog/bun-v1.2.14>

### HTTP/2 client stream IDs
Version boundary: Added in Bun 1.2.14

A `node:http2` client session supports `session.setNextStreamID(id)` to set the connection's next stream ID.

Source: <https://bun.sh/blog/bun-v1.2.14>

### Node-compatible HTTP parser binding
Version boundary: Added in Bun 1.2.16

Code that uses Node.js's low-level `HTTPParser` can load it through `process.binding("http_parser")` or `node:_http_common`.

```js
const { HTTPParser } = process.binding("http_parser");
const parser = new HTTPParser();
parser.initialize(HTTPParser.REQUEST, {});
parser.execute(Buffer.from("GET / HTTP/1.1\r\nHost: example.com\r\n\r\n"));
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### HTTP/2 remoteSettings with default settings
Version boundary: Changed in Bun 1.2.18

A client session from `node:http2` emits `remoteSettings` even when the server sends an empty `SETTINGS` frame and uses the defaults.

Source: <https://bun.sh/blog/bun-v1.2.18>

### Forward TCP connections to a secure HTTP/2 server
Version boundary: Changed in Bun 1.3.9

A `node:net` server can pass accepted TCP sockets to a `node:http2` `Http2SecureServer` by emitting `connection` on the HTTP/2 server with the raw socket.

```js
import { createServer } from "node:net";
import { createSecureServer } from "node:http2";
import { readFileSync } from "node:fs";

const h2 = createSecureServer({
  key: readFileSync("key.pem"),
  cert: readFileSync("cert.pem"),
});
h2.on("stream", (stream) => {
  stream.respond({ ":status": 200 });
  stream.end("Hello");
});
createServer((socket) => h2.emit("connection", socket)).listen(8443);
```

Source: <https://bun.sh/blog/bun-v1.3.9>

### HTTP/2 settings compatibility
Version boundary: Changed in Bun 1.3.11

The `node:http2` helpers `getPackedSettings()`, `getUnpackedSettings()`, and `getDefaultSettings()` now follow Node.js behavior, including support for `enableConnectProtocol` and `customSettings`.

Source: <https://bun.sh/blog/bun-v1.3.11>

### `node:http` client events and connection handling
Version boundary: Changed in Bun 1.3.4

The rewritten client received further compatibility improvements in Bun 1.4.0. `http.ClientRequest` supports Node-compatible `Upgrade` and `CONNECT` handling, the `information` event for 1xx responses, and custom `createConnection` hooks.

Source: <https://bun.sh/blog/bun-v1.4>

### `node:http` server timeouts and socket options
Version boundary: Changed in Bun 1.4.0

`headersTimeout`, `requestTimeout`, and `keepAliveTimeout` use Node's `connectionsCheckingInterval` sweep, with a raw 408 response on header or request timeout. The server honors `maxRequestsPerSocket` for HTTP/1.1 pipelining and the per-server `maxHeaderSize` and `insecureHTTPParser` options.

Source: <https://bun.sh/blog/bun-v1.4>

### `node:http2` server push and protocol support
Version boundary: Changed in Bun 1.4.0

`pushStream()` and `createPushResponse()` support server push, and the module supports `respondWithFD()`, raw headers, graceful shutdown, extended CONNECT, AltSvc and Origin frames, and `diagnostics_channel` instrumentation. Set `allowHTTP1: true` on the compatibility server to allow HTTP/1 fallback.

Source: <https://bun.sh/blog/bun-v1.4>

### Node HTTP/2 server APIs
Version boundary: Changed in Bun 1.4.1

`Http2SecureServer` supports `closeIdleConnections()`, so Fastify's `forceCloseConnections: "idle"` works on secure HTTP/2 servers. On server sessions, `session.server` now returns the server.

Source: <https://bun.com/blog/bun-v1.4.1#node-js-compatibility-improvements>

### HTTP server listeners
Version boundary: unversioned, documented as of 2026-12-20

`http.Server` has a separate class hierarchy from `net.Server` and ignores the `listen(handle)` overload and the `fd`, `ipv6Only`, and `signal` listen options. The server’s `keepAlive` and `keepAliveInitialDelay` options have no effect.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### HTTPS server and socket APIs
Version boundary: unversioned, documented as of 2026-12-20

`https.Server` uses `http.Server` with TLS options and lacks `setSecureContext()`, `addContext()`, `SNICallback`, and `handshakeTimeout` support. HTTPS uses its own request socket type, with `encrypted`, `authorized`, and `servername` available and `getPeerCertificate()` and `getCipher()` absent.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Ignored HTTP/2 options
Version boundary: unversioned, documented as of 2026-12-20

`node:http2` accepts but ignores `maxDeflateDynamicTableSize`, `peerMaxConcurrentStreams`, `streamResetBurst`, `streamResetRate`, and `maxOriginSetSize`.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

### Listening on an HTTP file descriptor
Version boundary: unversioned, documented as of 2026-12-21

`http.Server.listen({ fd })` accepts a file descriptor on platforms other than Windows.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Cookies and upgrades

### Cookies in `Bun.serve()`
Version boundary: Added in Bun 1.2.7

Use `request.cookies` to read request cookies through a `Bun.CookieMap`. Bun adds `Set-Cookie` headers to the response when you modify the map, and `request.cookies.delete(name)` sends an expired cookie with an empty value.

```js
Bun.serve({
  routes: {
    "/preferences": (request) => {
      request.cookies.set("theme", "dark", { sameSite: "strict" });
      return new Response("OK");
    },
  },
});
```

Source: <https://bun.sh/blog/bun-v1.2.7>

### Standalone `Bun.Cookie` and `Bun.CookieMap`
Version boundary: Added in Bun 1.2.7

Use `serialize()` on a `Bun.Cookie` for one `Set-Cookie` value, or `toSetCookieHeaders()` on a `Bun.CookieMap` for an array of values. The default path is `/` and the default SameSite policy is lax.

```js
const cookie = new Bun.Cookie("theme", "dark");
cookie.value = "light";
console.log(cookie.serialize());

const cookies = new Bun.CookieMap();
cookies.set("theme", "dark");
cookies.set("layout", "compact");
console.log(cookies.toSetCookieHeaders());
```

Source: <https://bun.sh/blog/bun-v1.2.7>

### Multiple `Set-Cookie` headers in `node:http`
Version boundary: Changed in Bun 1.2.7

To send multiple cookies, repeat `set-cookie` in the array of header pairs passed to `response.writeHead()`.

```js
import { createServer } from "node:http";

createServer((request, response) => {
  response.writeHead(200, [
    ["set-cookie", "theme=dark"],
    ["set-cookie", "layout=compact"],
  ]);
  response.end("OK");
}).listen(3000);
```

Source: <https://bun.sh/blog/bun-v1.2.7>

### Cookies and route parameters on cloned requests
Version boundary: Changed in Bun 1.2.15

`BunRequest.clone()` preserves `cookies` and `params`, so both properties are available on a cloned route request.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Object input for `Bun.CookieMap`
Version boundary: Changed in Bun 1.2.15

`new Bun.CookieMap({ theme: "dark" })` accepts a record of cookie names and values directly.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Cookies on WebSocket upgrades
Version boundary: Changed in Bun 1.3.1

Cookies set with `req.cookies.set()` before `server.upgrade()` are sent in the `Set-Cookie` header of the HTTP 101 response, with or without custom upgrade headers.

Source: <https://bun.sh/blog/bun-v1.3.1>
