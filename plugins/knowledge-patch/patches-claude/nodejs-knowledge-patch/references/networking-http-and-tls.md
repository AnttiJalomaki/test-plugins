# Networking, HTTP, and TLS

## Proxy configuration and connection reuse

### Credentials in invalid proxy URL errors

*Source batch: `2026-11-node.js-release-notes`.*

HTTP client errors for invalid proxy URLs now redact embedded proxy credentials.

### HTTP agent connection reuse

*Source batch: `26.3.1`.*

`http.Agent` protects the response queue so that responses stay associated with the correct requests when HTTP/1 connections are reused. [Response queue fix](https://github.com/nodejs/node/commit/bc0b53813e)

### HTTP client proxy configuration

**Proxy configuration for fetch — `24.0.0`.**

Set `NODE_USE_ENV_PROXY=1` at startup to make built-in `fetch()` honor `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`.

```sh
NODE_USE_ENV_PROXY=1 HTTPS_PROXY=http://proxy.example:8080 node app.mjs
```

**HTTP and HTTPS client proxies — `24.5.0`.**

Start Node.js with `--use-env-proxy` or `NODE_USE_ENV_PROXY=1` to make the default `node:http` and `node:https` agents honor `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` (or their lowercase forms). For requests that need their own proxy settings, pass a `proxyEnv` object to the agent.

```js
import { Agent, get } from 'node:https';

const agent = new Agent({
  proxyEnv: { HTTPS_PROXY: 'http://proxy.example.com:8080' },
});
get('https://example.com/', { agent }, (response) => response.resume());
```

**Global proxy configuration at runtime — `25.4.0`.**

Call `setGlobalProxyFromEnv()` from `node:http` during application startup to apply `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` to requests made through the default HTTP and HTTPS agents and built-in `fetch()`. [Proxy configuration API](https://github.com/nodejs/node/pull/60953)

**IPv6 with HTTP client proxies in 24.9.0 — `nodejs-24.20.0-changelog-part-003`.**

The built-in proxy support in `node:http` and `node:https` now handles IPv6 addresses. [Proxy IPv6 support](https://github.com/nodejs/node/pull/59894)

**Leading dots in HTTP proxy exclusions — `nodejs-26.6.0-changelog-part-002`.**

In 26.1.0, the built-in HTTP client matches leading-dot `NO_PROXY` entries as hostname suffixes. For example, `NO_PROXY=.example.com` bypasses the proxy for `api.example.com`. [Proxy exclusion matching](https://github.com/nodejs/node/pull/62333)

### HTTPS connection reuse with PFX arrays

*Source batch: `22.23.2`.*

`https.Agent` now distinguishes credential configurations supplied as `pfx` arrays of objects when selecting connections to reuse. [PFX configuration matching](https://github.com/nodejs/node/commit/acaf4266b2)

### Proxy tunnel errors

*Source batch: `24.17.0`.*

Proxy tunnel errors now redact proxy credentials. [Credential redaction](https://github.com/nodejs/node/commit/9224427b92)

## TLS trust stores and root certificates

### Bundled TLS root certificates

**Bundled TLS root certificates — `23.2.0`.**

The bundled trust store now uses NSS 3.104. It adds FIRMAPROFESIONAL CA ROOT-A WEB, TWCA CYBER Root CA, SecureSign Root CA12, SecureSign Root CA14, and SecureSign Root CA15.

**Bundled TLS root certificates — `23.7.0`.**

The bundled TLS trust store now uses the NSS 3.107 root certificates.

**Bundled TLS root certificates — `23.10.0`.**

The bundled root certificates now use the NSS 3.108 trust store.

**Bundled TLS root certificates — `24.7.0`.**

The NSS 3.114 bundle adds TrustAsia TLS ECC Root CA, TrustAsia TLS RSA Root CA, and SwissSign RSA TLS Root CA 2022 - 1. It removes GlobalSign Root CA, Entrust.net Premium 2048 Secure Server CA, Baltimore CyberTrust Root, Comodo AAA Services root, XRamp Global CA Root, Go Daddy Class 2 CA, and Starfield Class 2 CA.

**Bundled TLS root certificates — `24.11.0`.**

24.11.1 updates the bundled TLS trust store to the NSS 3.116 roots. [Root certificate update](https://github.com/nodejs/node/pull/59956)

**Bundled TLS roots in 24.13.1 — `24.13.0`.**

The bundled TLS trust store now uses the NSS 3.119 root certificates. [Root certificate update](https://github.com/nodejs/node/pull/61419)

**Bundled TLS root certificates — `25.4.0`.**

The bundled TLS trust store uses the NSS 3.117 root certificates. [Root certificate update](https://github.com/nodejs/node/pull/60741)

**Bundled TLS root certificates — `25.9.0`.**

The bundled TLS root store uses the NSS 3.121 certificates. [Root certificate update](https://github.com/nodejs/node/pull/62485)

**Bundled TLS root certificates — `26.8.0`.**

The bundled TLS trust store now uses the NSS 3.126 root certificates. [Bundled trust store update](https://github.com/nodejs/node/pull/65495)

### Setting default TLS trust certificates

*Source batch: `24.5.0`.*

`tls.setDefaultCACertificates()` replaces the default CA list used by TLS clients that omit `ca`. To retain the current defaults and add roots from the system store, combine the two lists before setting them.

```js
import { getCACertificates, setDefaultCACertificates } from 'node:tls';

setDefaultCACertificates([
  ...getCACertificates('default'),
  ...getCACertificates('system'),
]);
```

### System CA configuration

**System CA certificates on macOS and Windows — `23.8.0`.**

Pass `--use-system-ca` to add trusted certificates from the macOS or Windows system store to the CAs selected by `--use-bundled-ca` or `--use-openssl-ca`.

```sh
node --use-system-ca app.js
```

**System CA certificates on additional platforms — `23.9.0`.**

`--use-system-ca` now also loads system trust certificates on Linux and other platforms outside macOS and Windows, using OpenSSL's default certificate locations.

**System CA intermediates — `23.10.0`.**

With `--use-system-ca`, TLS can now use intermediate certificates from the system store to build a certificate chain.

**System CA certificates from the environment — `24.6.0`.**

Set `NODE_USE_SYSTEM_CA=1` at startup for the same trust configuration as `--use-system-ca`.

```sh
NODE_USE_SYSTEM_CA=1 node app.mjs
```

**System CAs per Node environment — `24.20.0`.**

The `--use-system-ca` setting now applies per Node environment, so worker environments can have their own system CA setting. [CA option scope](https://github.com/nodejs/node/pull/60678)

### TLS CA inspection

*Source batch: `23.10.0`.*

Use `getCACertificates()` from `node:tls` to inspect the CA certificates used by default for Node.js TLS clients.

## TLS handshakes, identity, and sessions

### CA configuration on SNI contexts

*Source batch: `2026-11-node.js-release-notes`.*

TLS applies the CA configured on the selected SNI context even when that context supplies no certificate. This affects client certificate verification for virtual hosts with their own CA settings.

### Case-insensitive TLS SNI matching

*Source batch: `24.17.0`.*

TLS servers match names registered with `server.addContext()` against the client's SNI name case-insensitively. [SNI matching](https://github.com/nodejs/node/commit/31beb4f707)

### Exceptions in TLS `SNICallback`

*Source batch: `25.8.2`.*

Node.js now catches synchronous exceptions thrown by a TLS server’s `SNICallback` during certificate selection. [TLS change](https://github.com/nodejs/node/commit/4bfda307c0)

### Invalid ALPN protocol options in 26.8.0

*Source batch: `nodejs-26.6.0-changelog-part-001`.*

TLS now throws on invalid `ALPNProtocols` input. Code that constructs TLS options dynamically can handle that configuration error without the process aborting. [TLS option validation](https://github.com/nodejs/node/pull/65076)

### Legacy TLS APIs in 24.0.0

*Source batch: `nodejs-24.20.0-changelog-part-004`.*

`tls.createSecurePair()` was removed. Use `new tls.TLSSocket(socket, options)` to wrap an existing socket, and pass server options to `tls.createServer(options)` because `tls.Server.prototype.setOptions()` reached end of life. [Secure pair removal](https://github.com/nodejs/node/pull/57361) · [Server options removal](https://github.com/nodejs/node/pull/57339)

### Negotiated TLS groups

*Source batch: `26.5.0`.*

TLS now reports the group selected during the handshake, which lets applications inspect the key exchange that was actually negotiated. [Negotiated group reporting](https://github.com/nodejs/node/pull/64119)

### OpenSSL default security level

*Source batch: `24.8.0`.*

The TLS documentation now records OpenSSL's default security level as 2. At that level, RSA and finite-field Diffie–Hellman keys need at least 2048 bits.

### Server identity checks on HTTPS session reuse

*Source batch: `22.23.2`.*

HTTPS now accounts for the configured `checkServerIdentity` callback when reusing cached TLS sessions. [TLS session identity checks](https://github.com/nodejs/node/commit/51123159fe)

### SNI across TLS handshakes

*Source batch: `2026-11-node.js-release-notes`.*

The server name supplied via SNI must stay the same during TLS renegotiation, after a TLS 1.3 `HelloRetryRequest`, and when resuming a TLS session.

### TLS certificate compression

*Source batch: `26.4.0`.*

The `certificateCompression` TLS option controls compression of certificate messages during the handshake. [Certificate compression](https://github.com/nodejs/node/pull/62217)

### TLS certificate identity for IPv6 hosts

*Source batch: `24.20.0`.*

TLS certificate verification now matches IPv6 literal hosts against IP Address subject alternative names. Use an IP Address SAN for a certificate issued to an IPv6 literal. [IPv6 identity matching](https://github.com/nodejs/node/pull/64145)

### TLS error handling

*Source batch: `24.13.0`.*

Exceptions thrown by TLS callbacks now go through TLS error handlers. `tls.TLSSocket` also provides a default error handler. [Callback exceptions](https://github.com/nodejs/node/commit/20591b0618) · [Default handler](https://github.com/nodejs/node/commit/4ba536a5a6)

### TLS policy isolation in `https.Agent`

*Source batch: `2026-11-node.js-release-notes`.*

`https.Agent` now uses distinct reuse keys for different TLS policies. This isolates TLS configurations when requests share an agent.

### TLS server identity checks

*Source batch: `24.17.0`.*

TLS normalizes the hostname used to verify the server certificate's identity. [Hostname normalization](https://github.com/nodejs/node/commit/8e75c73f91)

### TLS session resumption with client certificates

*Source batch: `2026-11-node.js-release-notes`.*

Mutual TLS disables session resumption when the server has no `sessionIdContext`. Configure a session ID context on mTLS servers that need resumption.

### TLS session reuse by host

*Source batch: `24.17.0`.*

TLS binds reusable sessions to the authenticated host. If you cache session data for `tls.connect()`, keep it keyed by that host. [Session host binding](https://github.com/nodejs/node/commit/a77af4867b)

## HTTP/2 protocol and sessions

### ALPN selection on HTTP/2 servers

*Source batch: `23.5.0`.*

Pass an `ALPNCallback` to `http2.createSecureServer()` to select a protocol from the client's ALPN offer. For example, `({ protocols }) => protocols.includes('h2') ? 'h2' : undefined` accepts clients that offer HTTP/2.

### Graceful HTTP/2 server shutdown

*Source batch: `24.0.0`.*

`server.close()` on an HTTP/2 server initiates graceful shutdown of its tracked sessions. In-flight streams can finish as the sessions close.

### HTTP/1 fallback options in 24.15.0

*Source batch: `nodejs-24.20.0-changelog-part-002`.*

When enabling HTTP/1 fallback on an HTTP/2 TLS server with `allowHTTP1: true`, pass fallback-specific settings in `http1Options`, such as `http1Options: { requestTimeout: 30_000 }`. [HTTP/1 fallback configuration](https://github.com/nodejs/node/pull/61713)

### HTTP/2 Early Hints header validation

*Source batch: `24.18.0`.*

`writeEarlyHints()` on an HTTP/2 response now validates headers other than `link` as well. [Early Hints validation](https://github.com/nodejs/node/pull/62017)

### HTTP/2 flow-control settings in 24.13.1

*Source batch: `24.13.0`.*

`initialWindowSize` in HTTP/2 settings must be an integer from 0 to 2,147,483,647 bytes. The setting is now validated against that protocol range. [Window size validation](https://github.com/nodejs/node/pull/61402)

### HTTP/2 header whitespace validation in 24.2.0

*Source batch: `nodejs-24.20.0-changelog-part-004`.*

Set `strictFieldWhitespaceValidation: false` in HTTP/2 session options to accept header values with leading or trailing whitespace from peers that need that compatibility. [HTTP/2 leniency option](https://github.com/nodejs/node/pull/58116)

### HTTP/2 incoming reset limits

*Source batch: `23.0.0`.*

HTTP/2 servers accept `streamResetRate` and `streamResetBurst` to configure the rate and burst of incoming stream resets the server tolerates.

### HTTP/2 origin set limit

*Source batch: `24.17.0`.*

HTTP/2 now caps the size of `Http2Session.originSet`. When choosing a session for another origin, check that the origin appears in the set. [Origin set limit](https://github.com/nodejs/node/commit/cc7c11b4d1)

### HTTP/2 padding callback removal in 24.2.0

*Source batch: `nodejs-24.20.0-changelog-part-004`.*

HTTP/2 no longer supports the `selectPadding` option. Remove that callback from session configuration. [Padding option removal](https://github.com/nodejs/node/pull/58373)

### HTTP/2 priority signaling removed

*Source batch: `24.2.0`.*

Node.js 24 no longer supports HTTP/2 priority signaling. Remove calls to `Http2Stream.priority()` and stop relying on request priority options or `priority` events to control stream scheduling.

### HTTP/2 session memory limits

*Source batch: `22.23.2`.*

Retained header memory now counts toward the HTTP/2 session's `maxSessionMemory` budget. [Header memory accounting](https://github.com/nodejs/node/commit/f14d78b9e0)

### HTTP/2 shutdown event order

*Source batch: `24.18.0`.*

When shutdown closes associated streams, the HTTP/2 session's `'close'` event can now arrive before the streams' `'close'` events. [Session close ordering](https://github.com/nodejs/node/pull/63414)

### HTTP/2 single-value header validation in 24.15.0

*Source batch: `nodejs-24.20.0-changelog-part-002`.*

Set `strictSingleValueFields: false` to relax checks on repeated values for HTTP/2 fields that are normally limited to one value. [Header validation option](https://github.com/nodejs/node/pull/59917)

### Inbound data in the HTTP/2 session memory budget

*Source batch: `2026-11-node.js-release-notes`.*

HTTP/2 now counts inbound DATA retained by streams toward the session’s `maxSessionMemory` budget. Unread request or response data can use up more of the configured budget.

### Raw headers on HTTP/2 push and trailer events

*Source batch: `nodejs-26.6.0-changelog-part-002`.*

The 26.2.0 documentation records `rawHeaders` as the third listener argument for the HTTP/2 `'push'` and `'trailers'` events. For example, `stream.on('trailers', (headers, flags, rawHeaders) => console.log(rawHeaders))` reads the raw trailer fields. [HTTP/2 event arguments](https://github.com/nodejs/node/pull/63259)

### Raw HTTP/2 request headers

*Source batch: `24.0.0`.*

`ClientHttp2Session.request()` accepts a flat array of alternating header names and values. With a connected session, `session.request([':path', '/', 'x-tag', 'a', 'x-tag', 'b'])` sends both `x-tag` entries.

### Raw HTTP/2 response headers

*Source batch: `24.7.0`.*

Pass alternating header names and values to `ServerHttp2Stream.respond()` to send repeated fields in a flat array, for example `stream.respond([':status', '200', 'set-cookie', 'a=1', 'set-cookie', 'b=2'])`.

### Sent headers for raw HTTP/2 requests

*Source batch: `24.6.0`.*

`Http2Stream.sentHeaders` is populated when the request uses the flat array form of outbound headers.

## QUIC and HTTP/3

### Listing QUIC endpoints

*Source batch: `26.4.0`.*

The `node:quic` module exports `listEndpoints()` to enumerate its endpoints. [Endpoint listing](https://github.com/nodejs/node/pull/63536) · [Export fix](https://github.com/nodejs/node/pull/63874)

### Numeric HTTP/3 status headers

*Source batch: `26.8.0`.*

The incoming HTTP/3 `:status` pseudo-header is now a number. For example, compare it with `200` in strict equality checks. [HTTP/3 status type](https://github.com/nodejs/node/pull/63589)

### Per-context QUIC trust options

*Source batch: `26.7.0-update-2`.*

Omit `ca` and `crl` from per-context `QuicSession` options when configuring QUIC trust. [QUIC session options](https://github.com/nodejs/node/pull/64769)

### QUIC certificate buffers

*Source batch: `25.5.0`.*

QUIC copies certificate buffers passed as `options.certs`, leaving the caller's buffers available for reuse. [Certificate buffer handling](https://github.com/nodejs/node/pull/61403)

### QUIC certificate compression

*Source batch: `26.6.0`.*

QUIC now supports TLS certificate compression during the handshake. [QUIC certificate compression](https://github.com/nodejs/node/pull/64434)

### QUIC certificate objects

*Source batch: `26.4.0`.*

QUIC exposes certificates as `X509Certificate` objects, so JavaScript can inspect properties such as `subject` and `issuer`. [Certificate objects](https://github.com/nodejs/node/pull/63191)

### QUIC endpoint block lists

*Source batch: `24.20.0`.*

QUIC endpoints can now use a block list to restrict which peer addresses can use the endpoint. [Endpoint block list support](https://github.com/nodejs/node/pull/63483)

### QUIC endpoint port reuse

*Source batch: `24.18.0`.*

Set `reusePort: true` in the `QuicEndpoint` options to let endpoints bind to the same local UDP address and port on supported platforms. [QUIC port reuse](https://github.com/nodejs/node/commit/c20aa4c47b)

### QUIC hostname verification

*Source batch: `nodejs-24.20.0-changelog-part-001`.*

QUIC supports hostname verification against the peer certificate. Use the expected peer hostname when authenticating the connection. [Hostname verification](https://github.com/nodejs/node/commit/b68f8eadb9)

### QUIC preferred addresses

*Source batch: `24.20.0`.*

The QUIC preferred address policy now defaults to `'ignore'`. Clients that need to use the server's advertised preferred address must opt in. [Preferred address default](https://github.com/nodejs/node/pull/63483)

### QUIC server session event timing

*Source batch: `26.6.0`.*

QUIC servers now emit the session after processing the TLS ClientHello, so session handlers run after the client's initial handshake metadata has been processed. [QUIC session timing](https://github.com/nodejs/node/pull/64132)

### QUIC session configuration

*Source batch: `nodejs-24.20.0-changelog-part-001`.*

Pass application-protocol settings in the session's `applicationOptions`. Session options can also set the initial round-trip time. [Application options](https://github.com/nodejs/node/commit/42aa3f6612) · [Initial RTT](https://github.com/nodejs/node/commit/84d3100256)

### QUIC session creation rate limits

*Source batch: `nodejs-24.20.0-changelog-part-001`.*

QUIC can rate-limit new session creation. Account for throttling when opening many sessions in a burst. [Session creation rate limiting](https://github.com/nodejs/node/commit/11778a7925)

### QUIC statistics after close

*Source batch: `26.6.0`.*

QUIC session statistics remain available after the session closes, so close handlers can collect the final counters. [QUIC session statistics](https://github.com/nodejs/node/pull/64489)

### QUIC timeouts

*Source batch: `nodejs-24.20.0-changelog-part-001`.*

QUIC supports a handshake timeout and a separate idle timeout for individual streams. The stream timeout applies at stream granularity within a connection. [Handshake timeout](https://github.com/nodejs/node/commit/6b7185351b) · [Stream idle timeout](https://github.com/nodejs/node/commit/7652bd9c6d)

### QUIC transport parameters

*Source batch: `nodejs-24.20.0-changelog-part-001`.*

QUIC sessions expose separate getters for local and remote transport parameters, so applications can inspect the parameters advertised by each side. [Transport parameter getters](https://github.com/nodejs/node/commit/4c00ab9d29)

### Serialized QUIC reset codes

*Source batch: `26.7.0-update-2`.*

Serialized QUIC stream resets now represent the reset code as a string. [QUIC reset serialization](https://github.com/nodejs/node/pull/64577)

## HTTP requests, responses, and servers

### Absolute-form HTTP request paths

*Source batch: `26.5.0`.*

The HTTP client now validates `options.path` when it contains an absolute-form request target, such as a full URL sent to a forward proxy. [Absolute-form path validation](https://github.com/nodejs/node/pull/64108)

### Closing idle HTTP sockets before the first request

*Source batch: `26.4.0`.*

`server.closeIdleConnections()` now also closes accepted sockets that have yet to start their first HTTP request. This covers idle connections opened before shutdown even when they have never sent a request. [Idle socket handling](https://github.com/nodejs/node/pull/63470)

### Custom HTTP informational responses

*Source batch: `24.18.0`.*

An HTTP/1 server can use `response.writeInformation()` to send a 1xx response such as 102 Processing before the final response. [Informational responses](https://github.com/nodejs/node/pull/63155)

```js
import { createServer } from 'node:http';

createServer((request, response) => {
  response.writeInformation(102, {});
  response.end('Done');
}).listen(3000);
```

### Default HTTP request headers

*Source batch: `23.5.0`.*

Set `setDefaultHeaders: false` in `http.request()` options to disable automatic default headers. Supply any required headers explicitly.

### Deprecated HTTP and internal module entry points

*Source batch: `25.0.0`.*

Use `response.writeHead()` in place of the deprecated `writeHeader()` alias. Import from `node:stream` and `node:tls` in place of the deprecated `_stream_*`, `_tls_common`, and `_tls_wrap` modules. [HTTP alias](https://github.com/nodejs/node/pull/59060) · [Stream modules](https://github.com/nodejs/node/pull/58337) · [TLS modules](https://github.com/nodejs/node/pull/57643)

### Deprecated HTTP constructor calls

*Source batch: `24.2.0`.*

Calling `node:http` class constructors as functions is deprecated. Use `new` when constructing these classes directly.

### Deprecated private HTTP modules

*Source batch: `24.6.0`.*

Direct imports of `_http_*` modules are documentation-deprecated. For example, get `Agent` from `node:http` in place of importing `_http_agent`.

### Empty HTTP request streams

*Source batch: `25.1.0`.*

Enable `optimizeEmptyRequests` on an HTTP server to end the request body stream early when a request has no body. [HTTP server option](https://github.com/nodejs/node/pull/59778)

```js
import { createServer } from 'node:http';

createServer({ optimizeEmptyRequests: true }, (req, res) => {
  res.end('OK');
}).listen(3000);
```

### HTTP abort signals on normal close

*Source batch: `26.7.0`.*

A normal HTTP message close now leaves `IncomingMessage.signal` un-aborted. Use the signal for cancellation when the message is interrupted. [HTTP abort behavior](https://github.com/nodejs/node/pull/64392)

### HTTP client backpressure

*Source batch: `26.7.0`.*

The `highWaterMark` option passed to `http.request()` now applies to the outgoing `ClientRequest` as well. [Client request high-water mark](https://github.com/nodejs/node/pull/64653)

### HTTP client keep-alive timeout buffer

*Source batch: `24.7.0`.*

Set `agentKeepAliveTimeoutBuffer` in milliseconds on an HTTP agent to expire idle sockets before the server's advertised keep-alive timeout. For example, `new Agent({ keepAlive: true, agentKeepAliveTimeoutBuffer: 1500 })` subtracts 1.5 seconds from the server's timeout hint.

### HTTP completion after a write error

*Source batch: `26.7.0`.*

An HTTP write error now leaves `writableFinished` false and suppresses the outgoing message's `'finish'` event. [HTTP write completion](https://github.com/nodejs/node/pull/64847)

### HTTP header value validation

*Source batch: `24.19.0`.*

`node:http` adds the `httpValidation` option to configure how HTTP header values are validated. [Header validation option](https://github.com/nodejs/node/pull/61597)

### HTTP raw header count

*Source batch: `25.5.0`.*

HTTP/1 `rawHeaders` now honors the configured `maxHeadersCount` limit. [Header count enforcement](https://github.com/nodejs/node/pull/61285)

### HTTP request header count limit

*Source batch: `22.23.2`.*

HTTP/1 servers now reject requests whose header count exceeds `server.maxHeadersCount`. [Header count enforcement](https://github.com/nodejs/node/commit/c8525ac3a6)

### HTTP response alias removed

*Source batch: `26.0.0`.*

`http.ServerResponse` no longer exposes the `writeHeader()` alias. [Alias removal](https://github.com/nodejs/node/pull/60635)

### HTTP server keep-alive timeout buffer

*Source batch: `24.6.0`.*

Set `keepAliveTimeoutBuffer` in `http.createServer()` options to keep newly accepted sockets open beyond the advertised `keepAliveTimeout`. The server adds this buffer, which defaults to 1,000 ms, to its internal socket timeout to reduce connection resets during reuse.

### Null-prototype HTTP header collections in 24.14.1

*Source batch: `24.14.0`.*

In 24.14.1, `IncomingMessage.headersDistinct` and `IncomingMessage.trailersDistinct` have null prototypes. Use `Object.hasOwn(message.headersDistinct, 'content-type')` to check for a header. [24.14.1 release notes](https://nodejs.org/en/blog/release/v24.14.1#notable-changes)

### Removed outgoing HTTP header accessors in 24.0.0

*Source batch: `nodejs-24.20.0-changelog-part-004`.*

The private `OutgoingMessage` header accessors were removed. Migrate reads of `_headers` to `message.getHeaders()` and use `message.getHeaderNames()` to enumerate header names. [Header accessor removal](https://github.com/nodejs/node/pull/57551)

### Request bodies on HTTP upgrades

*Source batch: `26.0.0`.*

HTTP/1 upgrades now handle a request body separately from upgraded-protocol data. Read the body from the request and treat the upgrade handler’s `head` buffer as upgraded-protocol data. [Upgrade handling](https://github.com/nodejs/node/pull/60016)

### Selective HTTP upgrades

*Source batch: `24.9.0`.*

Set `shouldUpgradeCallback` in the options to `http.createServer()`, for example `{ shouldUpgradeCallback: req => req.url === '/ws' }`. A rejected upgrade follows the normal `'request'` path, an accepted upgrade emits `'upgrade'`, and an accepted socket is destroyed if no upgrade listener is registered.

## DNS, TCP, UDP, and address filtering

### Default DNS resolver timeout

*Source batch: `24.4.0`.*

A negative resolver timeout, including the default `-1`, now sets the DNS query timeout to 1,000 ms. Set a positive `timeout` on `new Resolver({ timeout: 3000 })` to choose a different value.

### DNS server port validation in 26.8.0

*Source batch: `nodejs-26.6.0-changelog-part-001`.*

`dns.setServers()` now validates the range of explicit port numbers. For example, `dns.setServers(['127.0.0.1:5353'])` selects a local resolver on port 5353. [DNS port validation](https://github.com/nodejs/node/pull/65021)

### Hostname and port input changes

*Source batch: `25.0.0`.*

Pass a nonempty hostname to `dns.lookup()` and use a DNS name for the TLS `servername` option. Legacy URL parsing rejects invalid ports that used to be tolerated. [DNS lookup](https://github.com/nodejs/node/pull/58619) · [TLS server names](https://github.com/nodejs/node/pull/58533) · [Legacy URL ports](https://github.com/nodejs/node/pull/58617)

### Hostnames with embedded NUL bytes

*Source batch: `24.17.0`.*

The `node:dns` and `node:net` modules now reject hostnames containing embedded NUL bytes. [Hostname validation](https://github.com/nodejs/node/commit/138c70294b)

### IP Type of Service on TCP sockets in 24.15.0

*Source batch: `nodejs-24.20.0-changelog-part-002`.*

Use `socket.setTOS(value)` and `socket.getTOS()` on a `net.Socket` to set and read the connection's IP Type of Service field. [Socket Type of Service](https://github.com/nodejs/node/pull/61503)

### Large DNS address replies

*Source batch: `22.23.2`.*

`dns.resolveAny()` now handles large replies containing address records. [DNS reply handling](https://github.com/nodejs/node/commit/22efc051a3)

### Literal UDP addresses

*Source batch: `26.5.0`.*

`node:dgram` skips `dns.lookup()` for literal IP addresses. [Literal IP handling](https://github.com/nodejs/node/pull/64133)

### Maximum DNS resolver timeout

*Source batch: `24.5.0`.*

DNS resolvers now support a configurable maximum timeout.

### Network block list stability

*Source batch: `26.4.0`.*

The networking block list API is now marked release candidate. [Stability change](https://github.com/nodejs/node/pull/63050)

### Network-family autoselection timeout

*Source batch: `25.2.0`.*

The default connection-attempt timeout used by network-family autoselection is now 500 ms. Set it explicitly if fallback attempts should start sooner. [Timeout change](https://github.com/nodejs/node/pull/60334)

```sh
node --network-family-autoselection-attempt-timeout=250 app.js
```

### Parsing IP socket addresses

*Source batch: `23.4.0`.*

`SocketAddress.parse()` from `node:net` parses an IP address with a port and returns `undefined` for invalid input. Enclose IPv6 addresses in brackets, as in `SocketAddress.parse('[::1]:8080')`.

### Saving network block lists

*Source batch: `24.5.0`.*

`net.BlockList` now supports saving its rules to a file.

### Synchronous connections from bound TCP sockets

*Source batch: `26.6.0`.*

A `net.BoundSocket` can now initiate an outbound TCP connection synchronously from its pre-bound local address. [Bound socket connection](https://github.com/nodejs/node/pull/64375)

### Synchronous TCP binding

*Source batch: `26.4.0`.*

`net.BoundSocket` lets applications bind a local TCP address synchronously before beginning to listen. [Early TCP binding](https://github.com/nodejs/node/pull/63951)

### Synchronous UDP binding and connection

*Source batch: `26.4.0`.*

UDP sockets can establish their local binding with `socket.bindSync()` or associate with a peer with `socket.connectSync()` before control returns to the caller. [Synchronous bind](https://github.com/nodejs/node/pull/63838) · [Synchronous connect](https://github.com/nodejs/node/pull/63932)

### Synchronous Unix-domain socket binding

*Source batch: `26.7.0`.*

`net.BoundSocket` now supports AF_UNIX paths, extending synchronous binding to Unix-domain socket endpoints. [Unix-domain socket binding](https://github.com/nodejs/node/pull/64399)

### TCP and UDP port reuse

*Source batch: `23.1.0`.*

Set `reusePort: true` in TCP `listen()` options or UDP socket creation options. On supported operating systems, independently bound sockets can share the same local address and port and receive a share of incoming traffic.

```js
import { createServer } from 'node:net';
import { createSocket } from 'node:dgram';

createServer().listen({ port: 8080, reusePort: true });
createSocket({ type: 'udp4', reusePort: true }).bind(41234);
```

### TCP connection block lists

*Source batch: `23.4.0`.*

Pass a `net.BlockList` as `blockList` to `net.createServer()` to reject matching peer addresses, or to `net.connect()` to reject matching destination addresses.

```js
import { BlockList, createServer } from 'node:net';

const blockList = new BlockList();
blockList.addSubnet('192.0.2.0', 24);
createServer({ blockList }).listen(8080);
```

### TCP handles in worker threads

*Source batch: `26.6.0`.*

TCP servers and sockets can now be transferred between worker threads. For an existing TCP socket, send it in the message and the transfer list with `worker.postMessage(socket, [socket])`. [TCP handle transfers](https://github.com/nodejs/node/pull/64225)

### TCP keep-alive probe interval and count

*Source batch: `26.4.0`.*

`socket.setKeepAlive()` now supports setting the interval between probes (`TCP_KEEPINTVL`) and the number of unanswered probes (`TCP_KEEPCNT`) in addition to the initial delay. [Keep-alive settings](https://github.com/nodejs/node/pull/63825)

### TLSA DNS queries

*Source batch: `23.9.0`.*

Use `resolveTlsa()` from `node:dns` or `node:dns/promises` to query TLSA records. For HTTPS on port 443, pass the DNS record name `_443._tcp.<hostname>`.

```js
import { resolveTlsa } from 'node:dns/promises';

// Pass the hostname as the first command-line argument.
const records = await resolveTlsa(`_443._tcp.${process.argv[2]}`);
console.log(records);
```

### UDP bind errors with callbacks in 26.8.0

*Source batch: `nodejs-26.6.0-changelog-part-001`.*

`socket.bind()` now surfaces bind failures even when it receives a listening callback. Attach an `'error'` listener to the socket to handle asynchronous bind errors. [UDP bind errors](https://github.com/nodejs/node/pull/62602)

### UDP block lists

*Source batch: `23.5.0`.*

Pass `net.BlockList` instances as `receiveBlockList` and `sendBlockList` in `dgram.createSocket()` options to filter incoming sources and outgoing destinations, respectively.

```js
import { createSocket } from 'node:dgram';
import { BlockList } from 'node:net';

const blocked = new BlockList();
blocked.addAddress('192.0.2.1');
createSocket({ type: 'udp4', receiveBlockList: blocked }).bind(41234);
```

### Windows worker TCP handle transfers

*Source batch: `26.7.0`.*

Worker-to-worker TCP handle transfers now also work on Windows. [Windows TCP handle transfer](https://github.com/nodejs/node/pull/64460)
