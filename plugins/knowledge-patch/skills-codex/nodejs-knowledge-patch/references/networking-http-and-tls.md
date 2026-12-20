# Networking, HTTP, and TLS

## TCP, UDP, and DNS

### UDP port reuse
Version boundary: Added in 23.1.0

Node.js adds UDP support for libuv’s `UV_UDP_REUSEPORT` flag, which lets multiple UDP sockets bind the same address and port on supported platforms.

Source: nodejs-23.1.0-changelog-v23.md

### TCP port reuse
Version boundary: Added in 23.1.0

Node.js adds TCP support for libuv’s `UV_TCP_REUSEPORT` flag, which lets multiple TCP listeners bind the same address and port on supported platforms.

Source: nodejs-23.1.0-changelog-v23.md

### TCP client and server block lists
Version boundary: Added in 23.4.0

Pass a `net.BlockList` as the `blockList` option to `net.connect()` to filter outgoing connections or to `net.createServer()` to filter incoming connections.

```js
import { BlockList, createServer } from 'node:net';

const blockList = new BlockList();
blockList.addAddress('192.0.2.1');
createServer({ blockList }).listen(8080);
```

Source: nodejs-23.4.0-changelog-v23.md

### UDP socket block lists
Version boundary: Added in 23.5.0

UDP sockets in `node:dgram` now support block lists.

Source: nodejs-23.5.0-changelog-v23.md

### DNS TLSA records
Version boundary: Added in 23.9.0

Node.js can query and parse TLSA records. Pass the TLSA record name as the script's first argument.

```js
import { resolve } from 'node:dns/promises';

console.log(await resolve(process.argv[2], 'TLSA'));
```

Source: <https://nodejs.org/en/blog/release/v23.9.0#notable-changes>

### Custom socket lookup errors
Version boundary: Changed in 23.10.0

A socket now emits an error if its custom `lookup` passes a non-string address to its callback.

Source: <https://nodejs.org/en/blog/release/v23.10.0#commits>

### Negative DNS resolver timeouts
Version boundary: Changed in 24.4.0

A negative DNS resolver timeout now selects a timeout of 1,000 milliseconds.

Source: <https://nodejs.org/en/blog/release/v24.4.0#commits>

### Maximum DNS resolver timeout
Version boundary: Added in 24.5.0

DNS resolvers now support configuring a maximum timeout.

Source: <https://nodejs.org/en/blog/release/v24.5.0#other-notable-changes>

### Saving network block-list rules
Version boundary: Added in 24.5.0

Applications can now save `net.BlockList` rules for file-based management.

Source: <https://nodejs.org/en/blog/release/v24.5.0#other-notable-changes>

### Network family autoselection timeout
Version boundary: Changed in 25.2.0

The default timeout for a connection attempt during network family autoselection increased to 500 ms.

Source: <https://nodejs.org/en/blog/release/v25.2.0#notable-changes>

### Hostnames with embedded NUL bytes
Version boundary: Changed in 24.17.0

Hostname validation in `node:dns` and `node:net` now rejects embedded NUL bytes.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### Socket `blockList` release candidate
Version boundary: Changed in 26.4.0

The socket `blockList` option now has release-candidate stability.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### TCP keepalive interval and probe count
Version boundary: Changed in 26.4.0

`net.Socket.setKeepAlive()` now supports setting the probe interval (`TCP_KEEPINTVL`) and probe count (`TCP_KEEPCNT`).

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Synchronous UDP socket setup
Version boundary: Added in 26.4.0

`node:dgram` sockets can bind and connect synchronously with `bindSync()` and `connectSync()`.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Early TCP binding
Version boundary: Added in 26.4.0

Use `net.BoundSocket` to bind a TCP socket synchronously ahead of using it.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Large address replies to DNS ANY queries
Version boundary: Changed in 22.23.2

`dns.resolveAny()` now handles large replies containing address records.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### Literal IP addresses in UDP sockets
Version boundary: Changed in 24.19.0

`node:dgram` skips `dns.lookup()` for literal IP addresses.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Synchronous connection from a bound TCP socket
Version boundary: Added in 26.6.0

`net.BoundSocket` can now initiate a TCP connection synchronously after binding.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### TCP servers and sockets in worker transfers
Version boundary: Added in 26.6.0

Worker threads can transfer TCP `net.Server` and `net.Socket` instances.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Unix-domain paths in bound sockets
Version boundary: Added in 26.7.0

`net.BoundSocket` accepts Unix-domain socket paths (`AF_UNIX`).

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### TCP handle transfers on Windows
Version boundary: Added in 26.7.0

Node.js supports transferring TCP handles on Windows.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### UDP bind errors with callbacks
Version boundary: Changed in 26.8.0

`dgram.Socket.bind()` now surfaces bind errors when called with a callback.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### IP Type of Service on TCP sockets
Version boundary: Added in 24.15.0

Use `socket.setTOS(value)` and `socket.getTOS()` on a `net.Socket` to set and read the connection's IP Type of Service field.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### DNS server port validation
Version boundary: Changed in 26.8.0

`dns.setServers()` now validates the port range when a DNS server address specifies a port.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## HTTP, HTTPS, and proxy configuration

### HTTP creation diagnostics
Version boundary: Added in 23.2.0

Subscribe through `node:diagnostics_channel` to `http.client.request.created` for client request creation and `http.server.response.created` for server response creation.

Source: nodejs-23.2.0-changelog-v23.md

### Default request headers
Version boundary: Added in 23.5.0

`http.request()` accepts `setDefaultHeaders` to control whether Node.js sets default request headers.

Source: nodejs-23.5.0-changelog-v23.md

### Environment proxy for fetch
Version boundary: Added in 24.0.0

Set `NODE_USE_ENV_PROXY=1` to opt built-in `fetch()` into using a proxy configured through the environment. With a proxy listening locally, an HTTP request can be configured as follows.

```sh
NODE_USE_ENV_PROXY=1 HTTP_PROXY=http://localhost:3128 node -e "fetch('http://example.com').then(res => console.log(res.status))"
```

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-minor-commits>

### HTTP constructors called without `new`
Version boundary: Deprecated in 24.2.0

Calling `node:http` class constructors without `new` is deprecated.

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### Built-in HTTP and HTTPS client proxies
Version boundary: Added in 24.5.0

Set `NODE_USE_ENV_PROXY=1` or pass `--use-env-proxy` to have the global HTTP and HTTPS agents use `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` or their lowercase forms. For per-agent settings, pass `proxyEnv` to `http.Agent` or `https.Agent` and use that agent in `request()`.

```js
import { Agent } from 'node:https'

const agent = new Agent({
  proxyEnv: { HTTPS_PROXY: 'http://proxy.example.com:8080' },
})
```

Source: <https://nodejs.org/en/blog/release/v24.5.0#2025-07-31-version-2450-current-aduh95>

### HTTP server keep-alive timeout buffer
Version boundary: Added in 24.6.0

Use `server.keepAliveTimeoutBuffer` to configure the extra time an HTTP server allows before closing an idle keep-alive socket.

Source: <https://nodejs.org/en/blog/release/v24.6.0#notable-changes>

### Private HTTP modules
Version boundary: Deprecated in 24.6.0

Node.js has given the private `_http_*` modules a documentation-only deprecation.

Source: <https://nodejs.org/en/blog/release/v24.6.0#notable-changes>

### HTTP client keep-alive timeout buffer
Version boundary: Added in 24.7.0

Pass `agentKeepAliveTimeoutBuffer` to `new http.Agent()` to configure the client-side buffer applied to the server's keep-alive timeout hint.

Source: <https://nodejs.org/en/blog/release/v24.7.0#other-notable-changes>

### HTTP upgrade selection
Version boundary: Added in 24.9.0

The `shouldUpgradeCallback` server option controls whether an HTTP request is upgraded. For example, `createServer({ shouldUpgradeCallback: () => false })` declines all upgrades.

Source: <https://nodejs.org/en/blog/release/v24.9.0#notable-changes>

### HTTP option conversion validates its URL input
Version boundary: Changed in 24.9.0

`urlToHttpOptions()` from `node:url` now checks that its input is a `URL`.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### HTTP server option for bodyless requests
Version boundary: Added in 25.1.0

Set `optimizeEmptyRequests` on an HTTP server to enable optimized handling of requests without a body.

```js
const { createServer } = require('node:http');

createServer({ optimizeEmptyRequests: true }, (req, res) => {
  res.end('OK');
}).listen(3000);
```

Source: <https://nodejs.org/en/blog/release/v25.1.0#notable-changes>

### Global proxy configuration at runtime
Version boundary: Added in 25.4.0

Call `setGlobalProxyFromEnv()` from `node:http` to apply the environment's global proxy settings from application code.

Source: <https://nodejs.org/en/blog/release/v25.4.0#notable-changes>

### HTTP header count limit applies to `rawHeaders`
Version boundary: Changed in 25.5.0

The HTTP parser now applies `maxHeadersCount` to the headers exposed through `rawHeaders`.

Source: <https://nodejs.org/en/blog/release/v25.5.0#commits>

### Null-prototype HTTP header collections
Version boundary: Changed in 25.8.2

`http.IncomingMessage` now exposes `headersDistinct` and `trailersDistinct` as objects with a null prototype. Use `Object.hasOwn(message.headersDistinct, 'content-type')` to check for a header.

Source: <https://nodejs.org/en/blog/release/v25.8.2#notable-changes>

### HTTP response header alias
Version boundary: Removed in 26.0.0

The HTTP response method `writeHeader()` was removed. Use `writeHead()` instead.

Source: <https://nodejs.org/en/blog/release/v26.0.0#deprecations-and-removals>

### Proxy credentials in tunnel errors
Version boundary: Changed in 24.17.0

Proxy tunnel errors now redact proxy credentials.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### HTTP agent response matching
Version boundary: Changed in 26.3.1

The HTTP client's `http.Agent` now guards against response queue poisoning that could assign responses to the wrong requests (CVE-2026-48931).

Source: <https://nodejs.org/en/blog/release/v26.3.1>

### Informational HTTP responses
Version boundary: Added in 24.18.0

Use `http.ServerResponse.writeInformation()` to send an arbitrary informational HTTP status code (1xx) before the final response.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Closing HTTP connections before the first request
Version boundary: Changed in 26.4.0

`http.Server.closeIdleConnections()` now also closes sockets on which the server has yet to receive a request.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### HTTP request header count limit
Version boundary: Changed in 22.23.2

The HTTP server now rejects requests that exceed its maximum header count.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### Configurable HTTP header value validation
Version boundary: Added in 24.19.0

Use the `httpValidation` option to configure how `node:http` validates header values.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Absolute-form HTTP request paths
Version boundary: Changed in 24.19.0

The HTTP client now validates `options.path` when it contains an absolute-form request target.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### HTTP incoming-message abort signal on close
Version boundary: Changed in 26.7.0

A normal close of an HTTP `IncomingMessage` leaves its abort signal untriggered.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### HTTP client request high-water mark
Version boundary: Changed in 26.7.0

The HTTP client request’s `highWaterMark` option now applies to its outgoing message.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### HTTP write errors and completion
Version boundary: Changed in 26.7.0

HTTP outgoing messages now reserve `writableFinished === true` and the `'finish'` event for successful completion.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Credentials in invalid proxy URL errors
Version boundary: Changed in 26.13.1

HTTP now redacts proxy credentials from errors for invalid proxy URLs.

Source: <https://nodejs.org/en/blog/release/v26.13.1>

### HTTPS agent reuse by TLS policy
Version boundary: Changed in 26.13.1

`https.Agent` uses separate reuse keys for different TLS policies.

Source: <https://nodejs.org/en/blog/release/v26.13.1>

### Incoming HTTP request abort signal
Version boundary: Added in 24.16.0

An HTTP `IncomingMessage` exposes an `AbortSignal` as `req.signal`. A request handler can pass it to work that supports cancellation.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### HTTP outgoing-message backpressure
Version boundary: Changed in 24.16.0

An HTTP `OutgoingMessage` emits `'drain'` only after its write buffers drain.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### IPv6 in HTTP and HTTPS proxy requests
Version boundary: Changed in 24.9.0

The built-in HTTP and HTTPS clients now handle IPv6 addresses when using a proxy.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Leading dots in proxy exclusions
Version boundary: Changed in 26.1.0

The built-in HTTP client matches leading-dot `NO_PROXY` entries as hostname suffixes. For example, `NO_PROXY=.example.com` bypasses the proxy for `api.example.com`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## HTTP/2 and HTTP/3

### HTTP/2 ALPN selection
Version boundary: Added in 23.5.0

HTTP/2 supports the `ALPNCallback` option for TLS protocol selection.

Source: nodejs-23.5.0-changelog-v23.md

### Graceful HTTP/2 server shutdown
Version boundary: Changed in 24.0.0

HTTP/2 servers track their sessions and close them gracefully when `server.close()` is called.

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-major-commits>

### HTTP/2 client stream diagnostics
Version boundary: Added in 24.1.0

Subscribe through `node:diagnostics_channel` to `http2.client.stream.created` and `http2.client.stream.start` to observe HTTP/2 client streams being created and started.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### HTTP/2 priority signaling
Version boundary: Removed in 24.2.0

Node.js 24 removes support for HTTP/2 priority signaling. Priority signaling is deprecated across Node.js release lines.

Source: <https://nodejs.org/en/blog/release/v24.2.0#remove-support-for-http2-priority-signaling>

### HTTP/2 padding callback
Version boundary: Removed in 24.2.0

HTTP/2 no longer supports the `options.selectPadding` callback.

Source: <https://nodejs.org/en/blog/release/v24.2.0#commits>

### HTTP/2 stream diagnostics
Version boundary: Added in 24.2.0

Subscribe through `node:diagnostics_channel` to `http2.server.stream.created`, `http2.server.stream.start`, `http2.server.stream.finish`, or `http2.server.stream.error` for server streams. Client streams gained `http2.client.stream.finish`, `http2.client.stream.error`, and `http2.client.stream.close`.

Source: <https://nodejs.org/en/blog/release/v24.2.0#commits>

### HTTP/2 server stream close diagnostics
Version boundary: Added in 24.3.0

Subscribe to `http2.server.stream.close` through `node:diagnostics_channel` to observe HTTP/2 server streams closing.

Source: <https://nodejs.org/en/blog/release/v24.3.0#commits>

### Sent HTTP/2 headers in raw form
Version boundary: Changed in 24.6.0

`Http2Stream.sentHeaders` is now populated when the headers are sent in raw form.

Source: <https://nodejs.org/en/blog/release/v24.6.0#commits>

### Raw HTTP/2 response headers
Version boundary: Added in 24.7.0

`ServerHttp2Stream.respond()` accepts a flat array of alternating header names and values, as in `stream.respond(['content-type', 'text/plain'])`.

Source: <https://nodejs.org/en/blog/release/v24.7.0#other-notable-changes>

### HTTP/2 client request body diagnostics
Version boundary: Added in 25.2.0

HTTP/2 client streams now expose diagnostics channels for request bodies.

Source: <https://nodejs.org/en/blog/release/v25.2.0#commits>

### HTTP/2 session origin set limit
Version boundary: Changed in 24.17.0

Node.js now caps the number of origins in an HTTP/2 session’s `originSet`.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### HTTP/2 close event order
Version boundary: Changed in 24.18.0

During HTTP/2 session shutdown, the session emits `'close'` before the stream emits `'close'`.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### HTTP/2 Early Hints header validation
Version boundary: Changed in 24.18.0

HTTP/2 `writeEarlyHints()` now also validates headers other than `link`.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Raw headers on HTTP/2 push and trailers events
Version boundary: unversioned, documented as of 2026-06-23

The HTTP/2 `'push'` and `'trailers'` event listeners receive a `rawHeaders` argument.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Incoming HTTP/3 status values
Version boundary: Changed in 26.8.0

QUIC exposes the incoming HTTP/3 `:status` pseudo-header as a number.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### HTTP/2 session memory accounting
Version boundary: Changed in 26.13.1

Inbound HTTP/2 DATA retained by streams now counts toward `maxSessionMemory`.

Source: <https://nodejs.org/en/blog/release/v26.13.1>

### Retained HTTP/2 headers and session memory
Version boundary: Changed in 24.18.1

HTTP/2 now keeps retained header memory charged against the session’s memory limit.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### HTTP/1 fallback settings on HTTP/2 servers
Version boundary: Added in 24.15.0

For a secure HTTP/2 server with `allowHTTP1: true`, pass fallback-specific settings to `http2.createSecureServer()` under `http1Options`, for example `http1Options: { requestTimeout: 30_000 }`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### HTTP/2 single-value header validation
Version boundary: Added in 24.15.0

Set `strictSingleValueFields: false` to relax HTTP/2 validation of fields that normally allow one value.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Raw headers in HTTP/2 client requests
Version boundary: Added in 24.0.0

`ClientHttp2Session.request()` accepts a flat array of alternating header names and values, as in `session.request([':path', '/', 'accept', 'text/plain'])`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## TLS and trust stores

### Bundled root certificates
Version boundary: Changed in 23.2.0

The bundled CA store now uses NSS 3.104. It adds FIRMAPROFESIONAL CA ROOT-A WEB, TWCA CYBER Root CA, SecureSign Root CA12, SecureSign Root CA14, and SecureSign Root CA15.

Source: nodejs-23.2.0-changelog-v23.md

### Bundled root certificates
Version boundary: Changed in 23.7.0

The bundled root certificate store now uses NSS 3.107.

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### System CA certificates on macOS and Windows
Version boundary: Added in 23.8.0

Run `node --use-system-ca app.js` on macOS or Windows to include trusted system CA certificates alongside the CA source selected by `--use-bundled-ca` or `--use-openssl-ca`.

Source: <https://nodejs.org/en/blog/release/v23.8.0#support-for-using-system-ca-certificates-store-on-macos-and-windows>

### System CA certificates on more platforms
Version boundary: Changed in 23.9.0

The `--use-system-ca` flag can now load system CA certificates on Linux and other platforms beyond Windows and macOS. Run `node --use-system-ca app.js` to opt in.

Source: <https://nodejs.org/en/blog/release/v23.9.0#commits>

### Inspecting TLS CA certificates
Version boundary: Added in 23.10.0

Call `getCACertificates()` from `node:tls` to inspect CA certificates available to Node.js.

Source: <https://nodejs.org/en/blog/release/v23.10.0#other-notable-changes>

### System CA intermediates
Version boundary: Changed in 23.10.0

`--use-system-ca` now supports intermediate certificates from the system certificate store.

Source: <https://nodejs.org/en/blog/release/v23.10.0#commits>

### Replacing the default TLS CA list at runtime
Version boundary: Added in 24.5.0

`tls.setDefaultCACertificates()` replaces the list returned by `tls.getCACertificates('default')` and used by TLS clients when they omit their own CA list. To add system CAs to the current defaults, pass the combined list.

```js
import * as tls from 'node:tls'

tls.setDefaultCACertificates(
  tls.getCACertificates('default').concat(tls.getCACertificates('system')),
)
```

Source: <https://nodejs.org/en/blog/release/v24.5.0#add-setdefaultcacertificates-to-nodetls>

### System CA environment variable
Version boundary: Added in 24.6.0

Set `NODE_USE_SYSTEM_CA=1` when starting Node.js to opt in to using system CA certificates.

```sh
NODE_USE_SYSTEM_CA=1 node app.js
```

Source: <https://nodejs.org/en/blog/release/v24.6.0#notable-changes>

### Bundled TLS root certificates
Version boundary: Changed in 24.7.0

NSS 3.114 adds TrustAsia TLS ECC Root CA, TrustAsia TLS RSA Root CA, and SwissSign RSA TLS Root CA 2022 - 1 to the bundled store. It removes GlobalSign Root CA, Entrust.net Premium 2048 Secure Server CA, Baltimore CyberTrust Root, Comodo AAA Services root, XRamp Global CA Root, Go Daddy Class 2 CA, and Starfield Class 2 CA.

Source: <https://nodejs.org/en/blog/release/v24.7.0#root-certificates-updated-to-nss-3114>

### Bundled TLS root certificates
Version boundary: Changed in 24.11.1

The bundled root certificate store uses NSS 3.116.

Source: <https://nodejs.org/en/blog/release/v24.11.1#commits>

### Default TLS socket error handler
Version boundary: Changed in 24.13.0

Node.js now supplies a default error handler for `tls.TLSSocket`.

Source: <https://nodejs.org/en/blog/release/v24.13.0#notable-changes>

### TLS callback exceptions
Version boundary: Changed in 24.13.0

Node.js now routes exceptions thrown by TLS callbacks through its TLS error handlers.

Source: <https://nodejs.org/en/blog/release/v24.13.0#notable-changes>

### Hostname normalization for TLS identity checks
Version boundary: Changed in 24.17.0

TLS now normalizes the hostname before checking the server’s identity.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### Case-insensitive TLS SNI context matching
Version boundary: Changed in 24.17.0

TLS servers now match client SNI hostnames to registered contexts case-insensitively.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### TLS session reuse by authenticated host
Version boundary: Changed in 24.17.0

A TLS session can now be reused only for the host it authenticated.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### Bundled TLS root certificates
Version boundary: Changed in 24.18.0

The bundled TLS root certificate store now uses NSS 3.123.1.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### TLS certificate compression
Version boundary: Added in 26.4.0

The `certificateCompression` option controls compression of certificates during TLS handshakes.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Negotiated TLS groups
Version boundary: Added in 26.5.0

TLS now reports which group was negotiated for a connection.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### HTTPS agent reuse with PFX object arrays
Version boundary: Changed in 22.23.2

The HTTPS agent now distinguishes arrays of PFX objects when deciding which connections it can reuse.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### HTTPS identity checks during TLS session reuse
Version boundary: Changed in 22.23.2

HTTPS now takes the server identity check into account when deciding whether to reuse a TLS session.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### IPv6 addresses in TLS certificate checks
Version boundary: Changed in 26.6.0

TLS identity checks match IPv6 hosts against IP address Subject Alternative Names in the certificate.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Bundled TLS root certificates
Version boundary: Changed in 26.7.0

The bundled root certificate list is updated to NSS 3.125.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### System CA setting scoped to each environment
Version boundary: Changed in 24.20.0

`--use-system-ca` applies separately to each Node.js environment, such as the main thread or a worker.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### Bundled TLS root certificates
Version boundary: Changed in 26.8.0

The bundled root certificate list uses NSS 3.126.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Invalid TLS ALPN options
Version boundary: Changed in 26.8.0

TLS throws a JavaScript exception for invalid `ALPNProtocols` values.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Mutual TLS session resumption
Version boundary: Changed in 26.13.1

TLS disables session resumption for mutual TLS (mTLS) when no session ID context is configured.

Source: <https://nodejs.org/en/blog/release/v26.13.1>

### Server name changes during TLS handshakes
Version boundary: Changed in 26.13.1

TLS keeps the server name indication (SNI) fixed during renegotiation, a HelloRetryRequest, and session resumption.

Source: <https://nodejs.org/en/blog/release/v26.13.1>

### CA configuration in TLS SNI contexts
Version boundary: Changed in 26.13.1

TLS applies the CA configuration of the selected SNI context even when that context has no certificate.

Source: <https://nodejs.org/en/blog/release/v26.13.1>

## QUIC

### QUIC in the built-in module list
Version boundary: Changed in 23.8.0

`module.builtinModules` omits `node:quic` unless the QUIC opt-in flag is enabled.

Source: <https://nodejs.org/en/blog/release/v23.8.0#commits>

### `CryptoKey` in QUIC session keys
Version boundary: Removed in 25.9.0

The QUIC session keys option no longer accepts `CryptoKey` objects.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Port reuse for QUIC endpoints
Version boundary: Added in 24.18.0

The experimental QUIC endpoint API supports `reusePort: true` on `QuicEndpoint` to enable port reuse.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### QUIC JavaScript certificate objects
Version boundary: Changed in 26.4.0

QUIC now exposes certificates as `X509Certificate` objects.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### QUIC server session event timing
Version boundary: Changed in 26.6.0

QUIC servers emit the session event after processing the TLS ClientHello.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### QUIC session statistics after close
Version boundary: Changed in 26.6.0

QUIC session statistics remain available after the session closes.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### TLS certificate compression over QUIC
Version boundary: Added in 26.6.0

QUIC now supports TLS certificate compression during the handshake.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### QUIC per-context options
Version boundary: unversioned, documented as of 2026-08-05

The documented per-context `QuicSession` options exclude `ca` and `crl`.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Serialized QUIC stream reset codes
Version boundary: Changed in 26.7.0

QUIC stream reset codes are serialized as strings.

Source: <https://nodejs.org/en/blog/release/v26.7.0>

### Listing QUIC endpoints
Version boundary: Added in 24.20.0

The experimental QUIC API exports `listEndpoints()` to list endpoints.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### QUIC preferred address default
Version boundary: Changed in 24.20.0

The experimental QUIC API now defaults the preferred address policy to `'ignore'`.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### QUIC endpoint block lists
Version boundary: Added in 24.20.0

Experimental QUIC endpoints support block lists for rejecting traffic from selected addresses.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### QUIC session creation rate limiting
Version boundary: Added in 24.20.0

The experimental QUIC API supports rate limiting for new sessions.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### QUIC hostname verification
Version boundary: Added in 24.20.0

The experimental QUIC API supports verifying the peer certificate against a hostname.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### QUIC timeouts and connection limits
Version boundary: Added in 24.20.0

Experimental QUIC adds a handshake timeout and default connection limits. QUIC streams also support an idle timeout.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### QUIC application options
Version boundary: Added in 24.20.0

Experimental QUIC sessions accept `applicationOptions` for application-level settings.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### QUIC transport parameters
Version boundary: Added in 24.20.0

Experimental QUIC sessions expose getters for local and remote transport parameters. The session options also support setting the initial round-trip time.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### QUIC protocol and server name negotiation
Version boundary: Added in 26.1.0

Experimental QUIC can negotiate among multiple ALPN protocols and supports TLS Server Name Indication (SNI).

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>
