# HTTP and networking

Each item identifies its source batch; version-specific behavior is kept with the relevant API.

## Servers, routes, files, and shutdown

### Awaitable HTTP server shutdown (1.2-guide)

`await server.stop()` waits for in-flight HTTP connections to close.

### Callback catch-all routes (1.2.6)

A global `"/*"` route in `Bun.serve()` can now use a callback such as `routes: { "/*": () => new Response("Catch-all") }`.

### Conditional requests for static responses (1.2.20)

`Bun.serve()` generates an `ETag` for static route responses. A request with a matching `If-None-Match` receives `304 Not Modified`.

```js
const server = Bun.serve({ port: 0, routes: { "/data": Response.json({ ok: true }) } });
const url = new URL("/data", server.url);
const etag = (await fetch(url)).headers.get("etag");
const response = await fetch(url, { headers: { "If-None-Match": etag } });
console.log(response.status); // 304
await server.stop();
```

### Content type for Unicode static responses (1.3.3)

`Bun.serve()` static `Response` objects constructed from strings now include the default `Content-Type` header when the string contains Unicode characters.

### Default-exported Hono apps (1.2.4)

A Hono entry point can use `export default app` again. Bun now starts the app without trying to validate Hono's own `routes` property as a `Bun.serve()` route map.

### Deferred HTTP connection acceptance (1.3.12)

`Bun.serve()` uses `TCP_DEFER_ACCEPT` on Linux and the `dataready` accept filter on FreeBSD to defer accepting new TCP connections until the client sends data.

### Directory routes (1.4)

Use a `{ dir }` route in `Bun.serve()` to serve a directory with automatic `Content-Type`, `ETag`, `Last-Modified`, and byte-range handling. Directory requests resolve to `index.html`.

```js
Bun.serve({ routes: { "/static/*": { dir: "./public" } } });
```

### Disabled HTTP routes (1.4-4)

In `Bun.serve()`, a route set to `false` returns 404 when there is no `fetch` fallback. For example, `Bun.serve({ routes: { "/legacy": false } })` returns 404 for `/legacy`.

### File response preconditions (1.4)

`Bun.serve()` applies conditional request headers to file responses as well as static routes. A matching `If-None-Match` or a satisfied `If-Modified-Since` check for an unchanged file yields `304`, and a failed `If-Match` or `If-Unmodified-Since` precondition yields `412`.

### File responses over TLS and on Windows (1.3.13)

`Bun.serve()` streams file-backed `Response` bodies incrementally over TLS and on Windows, including static routes and responses returned from `fetch`.

### Files as route values (1.2.16)

Pass a `Bun.file()` directly as a route value in `Bun.serve()` to serve the file without reading it into a buffer first.

```js
Bun.serve({
  routes: {
    "/logo.png": Bun.file("./public/logo.png"),
  },
});
```

### HTTP body backpressure (1.4)

`Bun.serve()` pauses incoming request bodies and outgoing response streams when the consumer falls behind, and `fetch()` applies backpressure to incoming response bodies. A response stream's `pull()` resumes when the socket can accept more data.

### HTTP byte ranges for file responses (1.3.13)

`Bun.serve()` automatically handles `Range` on whole-file `200` responses from static routes, dynamic handlers, and `fetch`. A valid single range returns `206` with `Content-Range`, including suffix and open-ended ranges. Invalid single ranges return `416`, and multi-range requests receive the full body.

```js
const server = Bun.serve({
  port: 0,
  routes: { "/video.mp4": new Response(Bun.file("./video.mp4")) },
});
const response = await fetch(new URL("/video.mp4", server.url), {
  headers: { Range: "bytes=0-1023" },
});
```

### HTTP clustering on Linux (1.2-guide)

Workers created with `node:cluster` can listen on the same HTTP port. Connection balancing through `reusePort` is effective on Linux.

### HTTP request framing in `Bun.serve()` (1.4-2)

When using `Transfer-Encoding` on requests to `Bun.serve()`, send a single `chunked` coding. Unsupported or repeated codings get `400`. A single chunk with more than 16 KiB of extensions gets `413` and closes the connection.

### HTTP server debugger migration (1.4-update-2)

`Bun.serve()` ignores the removed `inspector` option. Start the server with `bun --inspect server.ts` to attach a debugger.

### HTTP server listeners (nodejs-compatibility)

`http.Server` does not inherit from `net.Server`. It ignores `listen(handle)`, the `fd`, `ipv6Only`, and `signal` listen options, and the server-level `keepAlive` and `keepAliveInitialDelay` options.

### HTTP server protocol type (1.3.4)

The TypeScript return type of `Bun.serve()` now includes the server's `protocol` property.

### HTTP server shutdown with idle connections (1.4-2)

`server.stop()` closes idle keep-alive connections immediately. An incomplete request can keep shutdown pending. Call `server.stop(true)` to force-close remaining connections, even after graceful shutdown has started.

### HTTP/2 in `Bun.serve()` (1.4.1)

Set `http2: true` to serve HTTP/2 and HTTP/1.x on the same port with the same handler and routes. Set `http1: false` for HTTP/2 only, and use clients that negotiate via ALPN over TLS or send the HTTP/2 preface on cleartext connections (WebSockets and response trailers are unsupported over HTTP/2).

```js
Bun.serve({ http2: true, fetch: () => new Response("ok") });
```

### HTTP/3 in Bun.serve (1.3.14)

The experimental `http3: true` server option requires TLS and opens a UDP listener on the same port as TCP. Bun advertises it through `Alt-Svc`, and `http1: false` selects HTTP/3-only operation. WebSocket upgrades over HTTP/3 return `false`.

```js
Bun.serve({
  port: 8443,
  tls: { cert: Bun.file("cert.pem"), key: Bun.file("key.pem") },
  http3: true,
  fetch: () => new Response("OK"),
});
```

### Invalid server responses (1.4-4)

`Bun.serve()` routes a returned `Response` through its `error()` handler if its body was already consumed or its status is outside 100–999. This includes `Response.error()`, which has status 0.

### Method-specific HEAD routes (1.4-2)

A `Bun.serve()` route with a `GET` handler uses that handler for `HEAD` by default. Set an explicit `HEAD` handler when it needs different behavior.

### Method-specific static routes (1.2.14)

In `Bun.serve()`, method-specific routes accept HTML imports and fixed `Response` objects. Matching method-specific routes now take precedence over a global `"/*"` catch-all.

```js
import page from "./index.html";

Bun.serve({
  routes: {
    "/": { GET: page },
    "/health": { GET: new Response("OK") },
  },
});
```

### Resume file downloads with `If-Range` (2026-10-bun-release-notes-1)

Send the original response's `Last-Modified` value as `If-Range` alongside a `Range` such as `bytes=1000-`. For a valid range on a file served by `Bun.serve()`, an unchanged file yields `206` and a changed file yields `200` with the full body.

### Secure HTTP/2 server shutdown and session access (2026-09-bun-release-notes)

Bun 1.4.1 exposes `closeIdleConnections()` on `node:http2` secure servers, which Fastify uses for `forceCloseConnections: "idle"`. Server-side sessions expose their server through `session.server`.

## Cookies and CSRF

### Cookies and route parameters on request clones (1.2.15)

`BunRequest.clone()` now preserves the request's `cookies` and `params`.

### Cookies in `Bun.serve()` (1.2.7)

`request.cookies` is a `Bun.CookieMap` that parses the incoming `Cookie` header on first access. Bun adds `Set-Cookie` headers to the returned response when you mutate the map, including an expired cookie with an empty value when you call `request.cookies.delete("theme")`.

```js
Bun.serve({
  routes: {
    "/theme": {
      POST: (request) => {
        request.cookies.set("theme", "dark", { sameSite: "strict" });
        return new Response("Theme saved");
      },
    },
  },
});
```

### Cookies on WebSocket upgrades (1.3.1)

Cookies set through `req.cookies.set()` before `server.upgrade(req)` appear as `Set-Cookie` headers on the HTTP 101 response, including when the upgrade specifies custom headers.

### CSRF tokens (1.2.5)

Use `Bun.CSRF.generate` to issue CSRF tokens and `Bun.CSRF.verify` to validate submitted tokens before handling state-changing requests.

### Initializing a cookie map from an object (1.2.15)

`new Bun.CookieMap({ theme: "dark" })` accepts a plain object of cookie names and values without applying HTTP header validation to the object.

### Multiple `Set-Cookie` headers in `node:http` (1.2.7)

Pass separate `set-cookie` pairs in the header array accepted by `response.writeHead()` to send multiple cookies.

```js
import { createServer } from "node:http";

createServer((_request, response) => {
  response.writeHead(200, [
    ["set-cookie", "theme=dark"],
    ["set-cookie", "layout=compact"],
  ]);
  response.end("OK");
}).listen(3000);
```

### Session-bound CSRF tokens (1.4-2)

Pass the same `sessionId` to `Bun.CSRF.generate()` and `Bun.CSRF.verify()`. Verification fails if the value differs or only one call supplies it.

```js
const sessionId = "session-123";
const token = Bun.CSRF.generate({ sessionId });
Bun.CSRF.verify(token, { sessionId });
```

### Standalone cookie serialization (1.2.7)

Outside `Bun.serve()`, use `Bun.Cookie.serialize()` for a single cookie and `Bun.CookieMap.toSetCookieHeaders()` for an array of header values. Both default to `Path=/` and `SameSite=Lax`.

```js
const cookie = new Bun.Cookie("theme", "dark");
console.log(cookie.serialize()); // "theme=dark; Path=/; SameSite=lax"

const cookies = new Bun.CookieMap();
cookies.set("theme", "dark");
console.log(cookies.toSetCookieHeaders()); // ["theme=dark; Path=/; SameSite=Lax"]
```

## WebSockets

### `ws` event and server defaults (2026-10-bun-release-notes-2)

Add an `'error'` listener to clients and accepted sockets because an unhandled error is now an uncaught exception. The default `maxPayload` is 100 MiB on clients and servers, and servers no longer inherit `Bun.serve()`'s idle timeout, automatic pings, or backpressure limit.

### `ws` streams and transport options (2026-10-bun-release-notes-2)

Bun's built-in `ws` now implements `createWebSocketStream()` with backpressure, honors `createConnection` and `lookup`, and supports `handshakeTimeout`, `closeTimeout`, `followRedirects`, `maxRedirects`, `origin`, `auth`, `protocolVersion`, `autoPong`, and `skipUTF8Validation`. Its `WebSocketServer` negotiates `perMessageDeflate` and can upgrade a `Duplex`, including sockets from secure HTTP/2 servers with `allowHTTP1: true`.

### Binary receive types on server WebSockets (1.4.1)

Set `ws.binaryType = "blob"` on a `ServerWebSocket` or built-in `ws` server socket to receive binary frames as `Blob` objects. For the built-in `ws` server, `"arraybuffer"` mode now delivers an `ArrayBuffer`.

### Corked WebSocket callbacks (1.4-4)

`ServerWebSocket.cork()` passes the socket to its callback, so `ws.cork(socket => socket.send("ready"))` can use the callback argument directly.

### Disable WebSocket client compression (1.3.14)

Passing `{ perMessageDeflate: false }` to the built-in `WebSocket` or `ws` client omits the extension offer. Bun rejects a handshake if the server responds with extensions when the client offered none.

### Native WebSocket closing handshake (2026-10-bun-release-notes-2)

The native client's `close` event waits for the closing handshake and reports 1006 on timeout, with a 30-second default configurable through `BUN_CONFIG_WS_CLOSE_TIMEOUT`. Calling `close()` without a code sends an empty Close frame and reports 1005 on both ends, while `terminate()` closes immediately.

### Native WebSocket failure events (2026-10-bun-release-notes-2)

Handshake, TLS, proxy, and protocol failures emit an `error` followed by a `close` with code 1006. Read `event.message` and `event.error.code` from the error event, while a TCP connection lost after `open` emits only the `close`.

### Proxy agents in `ws` (1.3.6)

The `ws` module now honors its `agent` option for proxy connections.

### Server WebSocket backpressure (2026-10-bun-release-notes-2)

In `Bun.serve()`, call `ws.pause()` to stop reading from the socket and apply TCP backpressure to the sender. Call `ws.resume()` to resume reads.

### Server WebSocket error callback (2026-10-bun-release-notes-2)

`Bun.serve()` passes the originating socket as the second argument to `websocket.error(error, ws)` when a WebSocket handler throws.

### Server WebSocket publish results (1.4-2)

`server.publish()` and `ws.publish()` return `0` if there are no subscribers or any subscriber drops the message, `-1` if any subscriber is backpressured, and the byte count otherwise. The same applies to `ws.publishText()` and `ws.publishBinary()`.

### Server WebSocket types (1.3-guide)

`Bun.Server<Data>` takes the type of the WebSocket's `.data` as its type parameter. Use `Bun.Server<undefined>` for a server without WebSockets and migrate annotations from `Bun.ServeOptions` to `Bun.Serve.Options`.

### WebSocket Blob messages (1.4-update-2)

`ServerWebSocket.send()` and `publish()` transmit in-memory `Blob` values as binary frames. Read file-backed blobs first, for example with `ws.send(await Bun.file("payload.bin").arrayBuffer())`.

### WebSocket client agents and close events (1.4-2)

Use `import WebSocket from "ws"` if the client requires an `agent` option. With Bun's client, `close()` and `terminate()` queue the `close` event. Wait for that event before assuming `readyState` is `CLOSED`.

### WebSocket client backpressure (1.4.1)

On Bun's `WebSocket` client, `socket.pause()` and `socket.resume()` return booleans and stop or resume TCP reads. Check `socket.isPaused` for the current state and `socket.bufferedAmount` for queued outgoing bytes, and allow for already-decoded messages to arrive after pausing.

### WebSocket client compression (1.2.18)

The built-in `WebSocket` client negotiates `permessage-deflate` by default with servers that support it. Read `socket.extensions` after the `open` event to see which extensions the connection negotiated.

### WebSocket client proxies (1.3.6)

The `WebSocket` client accepts a `proxy` URL with optional Basic credentials or an object with `url` and `headers`. Both `ws://` and `wss://` work through HTTP and HTTPS proxies, and `tls` accepts the same TLS options as `fetch()`.

```ts
new WebSocket("wss://example.com", {
  proxy: { url: "http://proxy.example.com:8080", headers: { "Proxy-Authorization": "Bearer token" } },
});
```

### WebSocket client subprotocol negotiation (1.2.22)

Pass the offered protocols as the second argument, as in `new WebSocket(url, ["chat", "superchat"])`, and read the selected protocol from `ws.protocol`. The client rejects an invalid or missing required selection and emits `error` before `close` on handshake failure.

### WebSocket clients over Unix domain sockets (1.3.13)

Use `ws+unix://` or `wss+unix://` with `WebSocket`. Append `:` after the socket path to supply a request path and query. The client defaults the `Host` header to `localhost`, bypasses proxies, and negotiates TLS over the socket with `wss+unix://`.

```js
const ws = new WebSocket("ws+unix:///tmp/app.sock:/api/stream?x=1");
```

### WebSocket constructors in `node:http` (1.2.2)

`node:http` re-exports the global `WebSocket`, `CloseEvent`, and `MessageEvent` constructors.

### WebSocket control-frame limits (1.4-2)

`WebSocket#close()` accepts codes `1000`–`1003`, `1007`–`1014`, and `3000`–`4999`. Invalid codes throw `InvalidAccessError`, and reasons longer than 123 UTF-8 bytes throw `SyntaxError`. Client and server `ping()` and `pong()` throw `RangeError` for payloads longer than 125 bytes.

### WebSocket decompression limit (1.3.6)

The WebSocket client rejects compressed messages that exceed 128 MB after decompression.

### WebSocket error objects (1.2.19)

The built-in WebSocket client's `error` event now carries an `Error` object.

### WebSocket handshake credentials (1.3.7)

`new WebSocket("ws://user:pass@example.com/socket")` sends URL credentials as Basic authentication during the upgrade handshake. An explicit `Authorization` header in `options.headers` takes precedence.

### WebSocket handshake events (1.4)

The `ws` client emits `upgrade` and `unexpected-response`, allowing callers to handle the HTTP response during the handshake.

### WebSocket handshake header overrides (1.2.22)

The client constructor's `headers` option can override `Host`, `Sec-WebSocket-Protocol`, and `Sec-WebSocket-Key`. Supply a Base64-encoded 16-byte value when overriding `Sec-WebSocket-Key`.

```js
const ws = new WebSocket("ws://localhost:8080", {
  headers: { Host: "chat.example.com" },
});
```

### WebSocket subscription state (1.3.2)

`ServerWebSocket.subscriptions` returns a de-duplicated array of the socket's current pub/sub topics. It returns `[]` in the `close` handler.

### WebSocket upgrade validation (1.4-2)

`server.upgrade()` requires `Upgrade: websocket` and a well-formed `Sec-WebSocket-Key` to succeed. Unsupported `Sec-WebSocket-Version` values get `426`. Check the return value before treating the connection as upgraded.

### WebSocket upgrades in named routes (1.2.5)

A path-specific `Bun.serve()` handler receives the server as its second argument. Return `undefined` when `server.upgrade(req)` succeeds.

```js
Bun.serve({
  routes: {
    "/chat": (req, server) => {
      if (server.upgrade(req)) return;
      return new Response("WebSocket upgrade required", { status: 400 });
    },
  },
  websocket: {
    message(ws, message) {
      ws.send(message);
    },
  },
});
```

## TLS, certificates, and trust

### Accepted sockets and TLS server options (1.4-2)

`net.Server` and `tls.Server` buffer incoming data until the accepted socket is resumed or a `'data'` listener is attached. For `node:tls`, only literal `requestCert: true` requests client certificates and only literal `rejectUnauthorized: false` opts out of verification. By default an unverified client certificate triggers `'tlsClientError'` and closes the connection, regardless of `NODE_TLS_REJECT_UNAUTHORIZED`. A handshake timeout emits `'tlsClientError'` followed by the socket's `'timeout'` event and leaves that socket open.

### Bundled TLS root certificates (2026-10-bun-release-notes-1)

The bundled NSS 3.128 trust store adds SECOM and Telia roots and removes Entrust Root Certification Authority, ePKI, Atos TrustedRoot 2011, and SecureSign Root CA12.

### Bundled TLS trust roots (1.3.10)

The bundled root store moves to NSS 3.119 and removes CommScope Public Trust ECC Root-01, ECC Root-02, RSA Root-01, and RSA Root-02.

### Certificate verification error code (1.2.9)

Update error-code checks from `UNKKNOW_CERTIFICATE_VERIFICATION_ERROR` to `UNKNOWN_CERTIFICATE_VERIFICATION_ERROR`.

### Certificate verification in Bun's TCP APIs (1.4-2)

`Bun.connect({ tls })`, `socket.upgradeTLS()`, and `Bun.listen()` with `requestCert: true` default to `rejectUnauthorized: true`. On verification failure, the handshake handler sees `socket.authorized === false`, writes return `-1`, and the connection closes. Supply the trusted private CA in `tls.ca` when connecting to an internal server.

### Custom TLS root validation (2026-11-bun-release-notes)

Bun validates custom TLS root certificates more strictly and may reject legacy roots that previously passed verification.

### Default server name in `tls.connect()` (1.4-2)

Omitting `servername` now uses `host` for SNI and certificate identity checks. If you connect by IP or through a local port forward, pass the certificate's hostname explicitly, as in `tls.connect({ host: "127.0.0.1", port: 5432, servername: "db.example.com", ca })`.

### Half-open TLS sockets (1.2.11)

`new TLSSocket(socket, { allowHalfOpen: true })` from `node:tls` sets `allowHalfOpen` to `false` when `socket` is a `net.Socket`, a `stream.Duplex`, or `undefined`.

### HSTS behind TLS-terminating proxies (1.2.5)

Both `Bun.serve()` and `node:http` now preserve `Strict-Transport-Security` on plain HTTP responses, so the application can supply the header when a reverse proxy terminates TLS.

### HTTPS certificate verification (1.3.14)

`https.request()` honors a custom `checkServerIdentity` callback, and default TLS identity verification falls back to the subject Common Name when the certificate has no SAN entries. Set `requestCert: true` in `https.createServer()` to request client certificates even when you supply `ca`.

### Inspect system CA certificates (1.3.14)

`tls.getCACertificates("system")` loads the OS trust store on demand regardless of the default trust configuration.

### Inspecting bundled TLS root certificates (1.2.17)

Call `getCACertificates()` from `node:tls` to retrieve Bun's bundled root CA certificates as an array of PEM strings.

### Keep-alive with custom TLS settings (1.3.10)

`fetch()` and `bun install` automatically reuse HTTP connections with matching custom TLS settings, including client certificates and custom CA certificates.

### Per-host client certificates in `Bun.serve()` (1.4-2)

With a `tls` array, Bun enforces each `serverName` entry's `requestCert` and `rejectUnauthorized` settings for that host, including over QUIC with `http3: true`.

### Runtime CA certificate bundles (1.2.3)

Set `NODE_EXTRA_CA_CERTS=/path/to/bundle.pem` to trust all CA certificates in a PEM bundle for runtime TLS connections.

### Server-side STARTTLS (1.4)

Set `isServer: true` in `socket.upgradeTLS()` to switch an existing TCP socket to TLS in server mode.

### Single-entry TLS arrays (1.2.21)

`Bun.serve()` accepts a `tls` array with one configuration object, such as `tls: [{ cert, key }]`.

### System CA paths for TLS (1.3.2)

TLS verification again loads the operating system's default CA paths, fixing a 1.3.0 regression that could cause `UNABLE_TO_GET_ISSUER_CERT_LOCALLY` for certificates trusted by the OS.

### TLS callbacks, events, and CA configuration (1.4-3)

`node:tls` supports PFX credentials, `SNICallback`, `ALPNCallback`, and the socket events `'session'` and `'keylog'`. Call `tls.setDefaultCACertificates(certs)` to set process-wide defaults or `secureContext.addCACert(cert)` to add a CA to one context.

### TLS certificate and protocol compatibility (1.2.6)

Bun exposes `translatePeerCertificate()` from `_tls_common` for converting peer certificate data. TLS version validation reports `ERR_TLS_INVALID_PROTOCOL_VERSION` for invalid versions and `ERR_TLS_PROTOCOL_VERSION_CONFLICT` for conflicting settings.

### TLS certificate expiration errors (2026-11-bun-release-notes)

When a certificate is both expired and from an unknown issuer, TLS verification now reports `CERT_HAS_EXPIRED`.

### TLS certificate wildcards (1.3.6)

TLS hostname verification applies stricter wildcard matching under RFC 6125 §6.4.3.

### TLS client certificate requests (2026-10-bun-release-notes-2)

For mTLS with `Bun.serve()` or `Bun.listen()`, set `requestCert: true` alongside `ca`. Setting `ca` alone no longer triggers a certificate request.

### TLS partial trust chains with revocation lists (2026-11-bun-release-notes)

When `allowPartialTrustChain` is enabled and `crl` is supplied, the certificate chain must end at a self-issued certificate.

### TLS server name in `fetch()` (1.4.1)

By default, `fetch()` uses the URL hostname for SNI and certificate verification. A custom `Host` header still goes to the HTTP server, and an explicit `tls.servername` overrides the TLS name when connecting by IP.

```js
await fetch("https://192.0.2.1/", { tls: { servername: "internal.example" } });
```

### TLS session resumption (nodejs-compatibility)

`node:tls` ignores `ticketKeys` and lacks the server events `'newSession'` and `'resumeSession'`, so session resumption across processes is unavailable. `pskCallback` and OCSP stapling via `requestOCSP` are unsupported, and socket renegotiation always fails.

### TLS settings for HTTPS proxies (2026-10-bun-release-notes-2)

With an HTTPS proxy, top-level `tls` settings apply to both connections by default. Set `proxy.tls` to give the proxy its own TLS configuration and reserve top-level `tls` for the origin.

### TLS verification timing and custom fetch identity checks (2026-10-bun-release-notes-1, 1.4-2)

**2026-10-bun-release-notes-1:**

`fetch()`, `WebSocket`, `Bun.connect()`, `Bun.RedisClient`, and `Bun.SQL` now verify servers during the TLS handshake. In `fetch()`, supply a function for `tls.checkServerIdentity` and return a falsy value to accept the certificate. A truthy return value rejects the request.

**1.4-2:**

`tls.checkServerIdentity(hostname, cert)` runs after the handshake and before request bytes are sent, including on each redirect hop. Returning an `Error` rejects the fetch with that error. When pinning a specific host's certificate, use `redirect: "manual"` if redirects need separate validation.

### Use the system TLS trust store (1.2.23)

Run `bun run --use-system-ca index.js` or set `NODE_USE_SYSTEM_CA=1` to use the operating system's trusted root certificates in addition to the bundled roots.

### Windows system CA stores (1.3.14)

On Windows, system CA loading includes server-auth-eligible certificates from `ROOT`, `CA`, and `TrustedPeople`, including Group Policy and enterprise stores. This allows TLS clients using system trust to build chains with intermediates installed in Windows.

## Fetch, proxies, and request bodies

### Cancel a fetch transfer (1.4-3)

Cancelling a fetch body with `response.body.cancel()` or `reader.cancel()` aborts the underlying transfer and closes the connection, so the server can observe the cancellation.

### CardDAV address book creation (1.3.13)

`fetch()` sends the `MKADDRESSBOOK` method as supplied, and `Bun.serve()` accepts incoming requests that use it.

### Compress request bodies in `fetch()` (1.4)

Set `compress` to `true`, `"gzip"`, `"deflate"`, `"br"`, `"zstd"`, or an `{ encoding, level }` object. Bun compresses buffered bodies and sets `Content-Encoding` and the compressed `Content-Length` automatically. Streaming bodies pass through unchanged.

```js
await fetch("https://example.com/upload", {
  method: "POST",
  body: JSON.stringify({ message: "hello" }),
  compress: { encoding: "gzip", level: 6 },
});
```

### Custom proxy headers in `fetch()` (1.3.4)

`fetch()` accepts `proxy: { url, headers }` alongside the existing proxy URL string. Bun sends the headers in `CONNECT` requests for HTTPS destinations and directly to the proxy for HTTP destinations, with an explicit `Proxy-Authorization` value taking precedence over credentials in the proxy URL.

```js
await fetch("https://example.com", {
  proxy: {
    url: "http://proxy.example.com:8080",
    headers: { "Proxy-Authorization": "Bearer token" },
  },
});
```

### Default fetch user agent (1.2.21)

`bun --user-agent "MyApp/1.0" app.js` sets the default `User-Agent` for requests made with `fetch()` in the process.

### Fetch and request options (nodejs-compatibility)

`fetch()` ignores `integrity`. `Request` also ignores `credentials`, `referrer`, and `referrerPolicy`, and lacks `keepalive` and `duplex`.

### Fetch body errors and cloning (1.4-2)

Clone a request or response before reading its body or locking its stream. Otherwise `clone()` throws `TypeError` with `ERR_BODY_ALREADY_USED`. Network failures from `fetch()` and body reads now reject with `TypeError` while preserving the system error `code`. A failed body read sets `bodyUsed`, so retry with a new fetch. Aborting also rejects pending or later body reads when the response had already arrived.

### Fetch connections over Unix sockets (1.4.1)

`fetch(url, { unix, tls: { ca } })` honors the custom CA on TLS connections over a Unix socket. Fetch now keeps Unix socket connections alive for reuse and resolves relative socket paths correctly after `process.chdir()`.

### Fetch proxy failures (2026-10-bun-release-notes-1)

A non-2xx response to a proxy's `CONNECT` request now causes `fetch()` to reject with `ERR_PROXY_TUNNEL`. Read the proxy's reply from the error's `status` and `headers` properties.

### Fetch response-header deadline (1.4-update-2)

`fetch()` applies its default 300-second idle timeout to receipt of the complete response header block. Receiving a partial header no longer resets the deadline.

### Flush client headers before streaming the body (1.2.18)

After calling `req.flushHeaders()` on a `node:http` client request, subsequent body writes are sent to the server.

### HTTP/2 in fetch (1.3.14)

Opt in to experimental HTTP/2 negotiation over TLS with `bun run --experimental-http2-fetch app.js` or `BUN_FEATURE_FLAG_EXPERIMENTAL_HTTP2_CLIENT=1`. Per-request `protocol: "http2"` (or `"h2"`) works without the global opt-in and fails with `HTTP2Unsupported` if the server lacks HTTP/2 support. Use `"http1.1"` or `"h1"` to force HTTP/1.1. HTTP/2 currently requires direct HTTPS connections.

### HTTP/3 in fetch (1.3.14)

Pass `{ protocol: "http3" }` (or `"h3"`) as the second argument to `fetch()` to select experimental HTTP/3 directly. For automatic upgrades, enable `bun --experimental-http3-fetch app.ts` or set `BUN_FEATURE_FLAG_EXPERIMENTAL_HTTP3_CLIENT=1`. An HTTPS response advertising HTTP/3 via `Alt-Svc` can upgrade later requests to the same origin. Proxy, Unix socket, sendfile, and protocol-pinned requests are ineligible for automatic upgrades.

### HTTPS proxy tunnel reuse (1.3.12)

`fetch()` can reuse a CONNECT tunnel across sequential HTTPS requests that match the proxy host and port, proxy credentials, target host and port, and TLS configuration.

### Isolated fetch connection pools (2026-10-bun-release-notes-1)

`Bun.FetchSession` gives a group of requests its own connection pool and TLS, proxy, and keep-alive defaults, which individual requests can override. Its bound `fetch` can be passed directly to a client, `tls.checkServerIdentity` runs once per connection, and `close()` or `using` closes idle connections.

```js
using session = new Bun.FetchSession({ tls: { servername: "example.com" } });
const request = session.fetch;
await (await request("https://example.com")).text();
```

### Override the fetch Connection header (1.2.19)

Bun's HTTP client honors a caller-supplied `Connection` header, such as `fetch(url, { headers: { Connection: "close" } })`.

### Port-specific proxy bypass (1.3.7)

`NO_PROXY=localhost:8080` bypasses the fetch proxy only for requests to `localhost` on port `8080`.

### Preconnect for fetch at startup (release-index)

Run `bun --fetch-preconnect https://api.example.com ./app.ts` to start opening a connection to the HTTP origin before the script makes its first request.

### Proxy bypass for explicit proxies (1.3.9)

Requests to destinations that match `NO_PROXY` bypass the proxy even when `fetch()` or `new WebSocket()` receives an explicit `proxy` option.

### Proxy environment changes at runtime (1.3.12)

Changes to `HTTP_PROXY`, `HTTPS_PROXY`, or `NO_PROXY` through `process.env`, including lowercase variants, take effect on the next `fetch()`.

### Stream response text (1.4)

`Response.textStream()` returns a `ReadableStream<string>` that decodes the body as UTF-8. Iterate it with `for await (const chunk of response.textStream())` to consume text incrementally.

### Stream text from requests (1.4-update-2)

`Request.textStream()` consumes the request body as a `ReadableStream<string>`. Use `for await (const chunk of request.textStream())` to process uploads as UTF-8 text without buffering the whole body.

### Streaming fetch uploads (1.2-guide)

Bun accepts an async generator function directly as the request body, as in `await fetch(url, { method: "POST", body: async function* () { yield "hello"; } })`.

### URL objects as fetch proxies (1.3.5)

`fetch()` accepts a `URL` instance as the `proxy` value, as in `{ proxy: new URL("http://localhost:8080") }`.

### Zstandard in fetch (1.2.14)

Bun's default `Accept-Encoding` header is now `gzip, deflate, br, zstd`. The HTTP client automatically decompresses responses with `Content-Encoding: zstd`.

## HTTP protocol compatibility

### Close idle HTTP connections (1.2.22)

Call `server.closeIdleConnections()` on a `node:http` server to close sockets without an active request. During shutdown, call it after `server.close()`.

### Duplicate and empty HTTP headers (1.4-2)

`fetch()` responses and `Bun.serve()` requests join duplicate header values with commas, including custom headers. Empty fetch response headers read as `""`. Use `headers.getSetCookie()` to retrieve individual `Set-Cookie` values.

### Forward TCP connections to an HTTP/2 server (1.3.9)

A `net.Server` can pass accepted TCP sockets to a `node:http2` secure server by emitting `connection` on the HTTP/2 server with the raw socket.

```js
import { readFileSync } from "node:fs";
import { createSecureServer } from "node:http2";
import { createServer } from "node:net";

const h2 = createSecureServer({
  key: readFileSync("key.pem"),
  cert: readFileSync("cert.pem"),
});
h2.on("stream", (stream) => {
  stream.respond({ ":status": 200 });
  stream.end("OK");
});
createServer((socket) => h2.emit("connection", socket)).listen(8443);
```

### GET request bodies in node:http (1.3.7)

`node:http` supports sending a request body with the GET method.

### HTTP agent connection reuse (1.3.4)

`node:http` now honors `keepAlive: true` when pooling eligible connections for subsequent requests through the same `http.Agent`.

### HTTP body writes for HEAD requests (1.2.10)

With `node:http`, use `createServer({ rejectNonStandardBodyWrites: true })` to make `response.write()` throw for HEAD responses. With `false`, `undefined`, or the default options, the body write is ignored.

### HTTP CONNECT data (1.3.6)

The `node:http` server's `connect` event now delivers bytes sent in the same TCP segment as the request headers in its `head` argument.

### HTTP CONNECT requests (1.2.23)

Servers created with `node:http`'s `createServer()` now handle `CONNECT`, enabling HTTP proxies.

### HTTP header count limit (1.3.7)

The maximum number of headers in an HTTP request or response rises from 100 to 200.

### HTTP parser binding compatibility (1.2.16)

Dependencies that use the Node.js HTTP parser binding can access `HTTPParser` through `process.binding("http_parser")` or `node:_http_common`.

### HTTP proxy requests on keep-alive connections (1.3.9)

Bun's HTTP server accepts successive requests with absolute URLs in the request line on the same keep-alive connection. An HTTP proxy can serve multiple such requests without closing the connection after the first one.

### HTTP/1.1 chunk extensions (1.2.14)

Bun now accepts HTTP/1.1 chunked transfer encoding with chunk extensions.

### HTTP/1.1 client and server options (1.4-3)

`node:http` clients emit `'information'` for interim responses and support custom `createConnection` callbacks and protocol upgrades. Servers honor `headersTimeout`, `requestTimeout`, and `keepAliveTimeout` through the `connectionsCheckingInterval` sweep. They also honor `maxRequestsPerSocket` with pipelined requests and per-server `maxHeaderSize` and `insecureHTTPParser`.

### HTTP/2 client stream IDs (1.2.14)

Call `session.setNextStreamID(3)` on a new `node:http2` client session to set the ID for its next stream.

### HTTP/2 default peer settings (1.2.18)

A session from `http2.connect()` emits `remoteSettings` even when the server sends an empty SETTINGS frame to use protocol defaults.

### HTTP/2 outbound header block limit (1.2.14)

Set `maxSendHeaderBlockLength` in `node:http2` server options to limit outgoing header blocks, for example `createServer({ maxSendHeaderBlockLength: 1024 * 1024 })` for a 1 MiB limit.

### HTTP/2 port passed to `net.connect()` (1.2.11)

The HTTP/2 client passes the port as a string to `net.connect()`. For example, `http2.connect("http://localhost:80")` forwards `"80"` as the port.

### HTTP/2 push and protocol negotiation (1.4-3)

Use `pushStream()` or `createPushResponse()` for server push and `respondWithFD()` to send a file descriptor. Secure compatibility servers accept `allowHTTP1: true`, and HTTP/2 sessions support Alt-Svc and Origin frames, extended CONNECT, and `diagnostics_channel` instrumentation. On receipt of GOAWAY, `goawayCode` and `goawayLastStreamID` are available before the `'goaway'` event and remain readable after destruction.

### HTTP/2 settings limits (1.3.7)

`node:http2` enforces `maxHeaderListSize` using cumulative header size including HPACK entry overhead. The `customSettings` option accepts up to 10 custom settings.

### HTTPS server and socket methods (nodejs-compatibility)

`https.Server` uses `http.Server` with TLS options. HTTPS request sockets expose `encrypted`, `authorized`, and `servername` but lack `getPeerCertificate()` and `getCipher()`, and the HTTPS server lacks `setSecureContext()`, `addContext()`, `SNICallback`, and `handshakeTimeout` support.

### Ignored HTTP/2 limits (nodejs-compatibility)

`node:http2` accepts but ignores `maxDeflateDynamicTableSize`, `peerMaxConcurrentStreams`, `streamResetBurst`, `streamResetRate`, and `maxOriginSetSize`.

### Outgoing HTTP header casing (1.3.7)

`fetch()` and `node:https` preserve the original casing of explicitly supplied header names on outgoing requests. This also applies to names passed to `Headers.set()`.

### Promisified HTTP/2 connections (1.3-guide)

Bun supports `util.promisify(http2.connect)` for awaiting a client connection from `node:http2`.

## Sockets, DNS, URLs, and QUIC

### `net.SocketAddress` (1.2.4)

Bun now implements `SocketAddress` from `node:net`. Use `SocketAddress.parse()` to read the address family, IP address, and port from a socket address string.

```js
import { SocketAddress } from "node:net";

const addr = SocketAddress.parse("[0::1]:1234");
console.log(addr.family, addr.address, addr.port); // ipv6 ::1 1234
```

### Aborting a TCP listener (1.2.5)

Pass `server.listen({ port: 0, signal: controller.signal })` on a `node:net` server to close the listener when `controller.abort()` is called. A signal that is already aborted closes it immediately.

### Cluster scheduling and socket passing (1.4-3)

`node:cluster` supports round-robin scheduling, `cluster.SCHED_NONE` shared handles, and UDP clustering. Pass a socket to a worker with `worker.send(message, socket)`.

### DNS promise exports (1.3.12)

`node:dns/promises` exports `getDefaultResultOrder()` and `getServers()`. The `node:dns` version of `getDefaultResultOrder()` now returns `"ipv4first"`, `"ipv6first"`, or `"verbatim"`.

### DNS resolution results (1.2.23)

The `dns.resolve()` callback receives `(err, records)`. For A and AAAA lookups, `dns.promises.resolve()` returns an array of address strings.

### DNS resolver differences (nodejs-compatibility)

Subclass `dns.promises.Resolver` if you need to extend a resolver. The callback-style `dns.Resolver` cannot be subclassed, the `maxTimeout` option is ignored, and `resolveTlsa()` is unavailable.

### Invalid custom DNS lookup results (1.2.18)

When `net.connect()` expects a single address from a custom `lookup` callback, a non-string address emits a socket `error` with code `ERR_INVALID_IP_ADDRESS`.

### IP address rules with `node:net` `BlockList` (1.2.12)

Use `BlockList` to check whether an address matches rules added with `addAddress()`, `addRange()`, or `addSubnet()`.

```js
import { BlockList } from "node:net";

const blocked = new BlockList();
blocked.addSubnet("192.0.2.0", 24);
console.log(blocked.check("192.0.2.10")); // true
```

### Linux hostname resolution (1.4-2)

`dns.lookup()` and `net.connect()` now use the system resolver on Linux, supporting system and VPN DNS configuration. Use `dns.resolve*()` or `Bun.dns.lookup(hostname, { backend: "c-ares" })` for lookups through c-ares. `dns.setServers()` controls c-ares resolution through `node:dns`.

### Loopback resolution for `.localhost` names (1.4.1)

`fetch()`, `WebSocket`, `Bun.connect()`, and `bun install` resolve `localhost` and `*.localhost` directly to loopback addresses on macOS, Windows, and Linux. This bypasses the system resolver for those APIs.

### Native UDP sockets (1.2-guide)

Create a socket with `await Bun.udpSocket({ port: 0, socket: { data(socket, data, port, address) {} } })`. Send a batch with `socket.sendMany([["hello", 12345, "127.0.0.1"]])` and set `socket: { drain(socket) { /* resume sending */ } }` in the options to resume sending after backpressure.

### Outbound TCP binding and half-closes (1.4-3)

Pass `localAddress` and `localPort` to `net.Socket#connect()` or `Bun.connect()` to bind the outbound socket locally. In `node:net` and `node:tls`, `socket.end()` now closes the write side while allowing reads from the peer.

### QUIC sessions and TLS configuration (1.4-3)

`node:quic` supports raw QUIC and HTTP/3 applications, bidirectional and unidirectional streams, datagrams, 0-RTT resumption, and path migration. Pass `{ sni: { "*": { keys: [key], certs: [cert] } } }` as the second argument to `listen(onSession, options)` for a default certificate, or key the map by server name.

### Rejected TCP connection listeners (1.2.18)

With `events.captureRejections = true`, a rejected promise from a `net.Server` connection listener destroys the incoming socket and emits `error` on that socket.

### Socket file descriptors (1.3.3)

`node:net` and `node:tls` sockets expose their file descriptor through `socket._handle.fd`.

### Socket inactivity timeouts (1.3.13)

`node:net` resets the inactivity timer from `socket.setTimeout()` when it receives data as well as when it sends data.

### Socket reload options type (1.3.9)

Call `socket.reload({ socket: handler })` to replace a Bun socket's callbacks. The TypeScript signature now requires the same `socket` property as the runtime.

### String ports in `node:net` (1.2.13)

`Server.listen()` accepts a numeric string as its positional port argument and converts it to a number. For example, `createServer().listen("3000")` opens TCP port 3000.

### TCP and IPC connection option validation (1.2.18)

`net.connect()` and `net.createConnection()` throw a `TypeError` with code `ERR_INVALID_ARG_TYPE` for a non-string `host` or IPC `path`. Connecting to a missing Unix socket path emits an `error` event with code `ENOENT`.

### TCP connection limits and block lists (1.2.16)

`node:net` servers now honor `server.maxConnections`. Pass a `net.BlockList` as the `blockList` option to filter incoming connections on a server or outgoing connections from a socket.

### TCP file descriptor wrapping (nodejs-compatibility)

`new net.Socket({ fd })` wraps an existing descriptor for writes only. When passing a handle to `net.Server.listen()`, use an object with `fd`.

### TCP keepalive delay (1.4-2)

`Bun.Socket#setKeepAlive(true, delay)` takes milliseconds. For a 60-second delay, pass `60_000`. Values below `1000` leave the kernel's idle delay unchanged.

### TCP servers listening on invalid descriptors (1.2.18)

`net.Server.listen({ fd })` emits an `error` event if the supplied file descriptor is invalid.

### TCP socket address fields (1.2.9)

Sockets from `Bun.connect()` expose `localAddress`, `localFamily`, `remoteFamily`, and `remotePort` with the same meanings as on `node:net.Socket`.

### TCP socket reset (1.3-guide)

Call `socket.resetAndDestroy()` on a `node:net` TCP socket to close it with a TCP reset.

### UDP address and port reuse (1.2.1)

On Linux, set `reusePort: true` on each `node:dgram` socket to load-balance datagrams across processes bound to the same port. Use `reuseAddr: true` for address reuse on other platforms.

```ts
import { createSocket } from "node:dgram";

const socket = createSocket({ type: "udp4", reusePort: true });
socket.bind(8000);
```

### UDP binding and port reuse (1.3.11)

`node:dgram` supports `reusePort: true` on macOS, where the first `send()` on an unbound IPv4 socket also binds it to `0.0.0.0` with an ephemeral port. `createSocket()` sets `SO_REUSEADDR` only if you pass `reuseAddr: true`, so a conflicting bind can now return `EADDRINUSE` with the default options.

### UDP errors and truncated datagrams (1.3.12)

On Linux, `Bun.udpSocket()` reports ICMP errors to the `socket.error` handler and keeps the socket open. The fifth argument to `socket.data` exposes the `truncated` flag.

```js
const socket = await Bun.udpSocket({
  socket: {
    data(_socket, payload, _port, _address, flags) {
      if (!flags.truncated) console.log(payload.toString());
    },
  },
});
```

### UDP local address after connecting (1.2.6)

`Bun.udpSocket` and `node:dgram` now refresh their local address after connecting. For example, a wildcard-bound `node:dgram` socket connected to `127.0.0.1` reports `127.0.0.1` from `socket.address().address`.

### UDP multicast membership (nodejs-compatibility)

Call `socket.bind()` before `socket.addMembership()` on a `node:dgram` socket. Adding membership does not bind the socket implicitly.

### UDP socket error handling (1.4-2)

A second `node:dgram` `bind()` throws `ERR_SOCKET_ALREADY_BOUND` synchronously. Catch it around the call. `bind()`, `send()`, `address()`, `remoteAddress()`, and `close()` on a closed socket throw `ERR_SOCKET_DGRAM_NOT_RUNNING`.

### Unix socket listener lifecycle (1.3.12)

For `Bun.listen()`, `Bun.serve()`, and `net.Server`, binding to an occupied Unix socket path now fails with `EADDRINUSE`, and stopping or closing the listener removes its socket file. On macOS, `Bun.serve()` and `fetch()` also accept `unix` paths longer than 104 bytes.

### URL pattern matching (1.3.4)

The global `URLPattern` constructor accepts a pattern string or a `URLPatternInit` object. Use `test()` for a boolean match and `exec()` to get capture groups or `null`.

```js
const pattern = new URLPattern({ pathname: "/users/:id" });
const match = pattern.exec("https://example.com/users/123");
console.log(match?.pathname.groups.id); // "123"
```

### Writes to a closed socket handle (1.2.18)

`net.Socket.write()` throws `EBADF` if its underlying handle has already closed.

### X.509 hex fields (1.4-2)

`X509Certificate.serialNumber`, the legacy certificate modulus, and the corresponding peer-certificate fields now use uppercase hex. Normalize case when comparing stored serials or moduli.
