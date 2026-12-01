# HTTP Policy and Data Handling

## Request rules, retries and timeouts

### Per-request retries and upstream 421 responses (3.1.0; 3.2.0)

**3.1.0:** Apply `set-retries` in a `tcp-request` or `http-request` rule to change the retry count at runtime.

```haproxy
    http-request set-retries 1 if { path_beg /status }
```

**3.2.0:** Use `retry-on 421` in a backend to retry requests when an upstream returns 421 Misdirected Request.

### Per-request timeouts and backend selection (3.4; 3.4.3)

**3.4:** `http-request set-timeout` now accepts `connect`, `queue`, and `tarpit`, for example `http-request set-timeout connect 500ms if { path /health }`. The `be_connect_timeout`, `be_queue_timeout`, and `be_tarpit_timeout` fetches return the corresponding backend configuration values in milliseconds.

**3.4.3:** Per-stream timeouts and retry counts set by `set-timeout` and `set-retries` before backend selection now carry into the selected backend.

### Request and response pauses (3.2.0)

Use `http-request pause 250ms` or `http-response pause 250ms` to delay rule processing. Both actions also accept an expression that returns milliseconds.

### Aborted client requests (3.3.0)

`option abortonclose` is now on by default in HTTP backends. It can stop processing a request before forwarding it when the client disconnects. Set it in a frontend to skip the TLS handshake for connections that have already closed.

### Rule-processing fairness (3.2.0-update-2)

TCP and HTTP rule evaluation yields after 50 rules by default so other work can run. Set `tune.max-rules-at-once 100` in `global` to change the batch size.

### Resuming TCP content rules (2026-09-haproxy-release-notes)

`tcp-request content` evaluation now resumes after a yield without restarting the rule list.

### Conditional URI normalization (2026-09-haproxy-release-notes)

`http-request normalize-uri` now applies the configured normalizer when the rule's condition matches.

### ACL match-type validation (3.3.0)

An ACL may specify only one `-m` match type. HAProxy also warns when the fetch keyword implies a different match type, as in `path_beg -m reg`.

### Regex maps on iterating fetches (2026-09-haproxy-release-notes)

`map_regm` in an ACL now preserves iteration over a fetch that returns multiple values.

## Headers, authority, framing and trailers

### Request authority validation (3.2; 2026-11-haproxy-release-notes)

**3.2:** HAProxy 3.2 accepts a narrower set of characters in HTTP request authority and `Host` values, so requests with malformed values accepted by older releases can be rejected after an upgrade.

**2026-11-haproxy-release-notes:** 3.4.8 fills in a missing `Host` header from the request URI's authority. It requires a nonempty `host:port` target for `CONNECT` and rejects absolute `http` or `https` request targets with an empty host.

### Server-name header restrictions (3.3.0)

`http-send-name-header` now rejects `connection`, `content-length`, `host`, and `transfer-encoding` as its output header.

### Bulk binary-header actions (3.4)

Use `add-headers-bin`, `set-headers-bin`, and `del-headers-bin` in HTTP request or response rules to apply a batch of header changes in the variable-length integer encoding used by SPOP. Get encoded blocks from `req.hdrs_bin` or `res.hdrs_bin`, and specify a header-name prefix on the action to constrain which fields an agent can modify.

```haproxy
http-request set-var(txn.saved_headers) req.hdrs_bin
http-request set-headers-bin var(txn.saved_headers)
```

### Buffer limit for HTTP header updates (3.4.3)

HTTP header updates now enforce the regular buffer size, including when the message uses a large buffer.

### Relaxed WebSocket header validation (3.2.0)

The existing `accept-unsafe-violations-in-http-request` and `accept-unsafe-violations-in-http-response` options now also allow missing WebSocket headers.

### Content-Length on bodyless responses (3.2.0-update-2)

HAProxy strips the upstream `Content-Length` on bodyless responses as it parses them. A response rule can then insert a zero length for clients that require it, for example `http-response set-header Content-Length 0 if { status 204 }`.

### HTTP bodies shorter than Content-Length (2026-08-haproxy-release-notes)

If a body ends before its declared `Content-Length`, HTTP/1 closes the connection and HTTP/2 withholds the end-of-message indication.

### HTTP/1 chunk extension quoting (3.3.3)

HAProxy now aborts the connection before forwarding an HTTP/1 request whose chunk extensions contain malformed quoted values. The same check applies in 3.4.

### Trailer forwarding and validation (3.2.0-update-2; 2026-09-haproxy-release-notes)

**3.2.0-update-2:** Set `option http-drop-request-trailers` or `option http-drop-response-trailers` to strip trailers in the corresponding direction before forwarding the message.

**2026-09-haproxy-release-notes:** Updating an HTTP trailer now enforces the trailer length limits.

**2026-09-haproxy-release-notes:** HAProxy now rejects trailers received on tunneled HTTP/2 streams.

### Truncated HTTP/3 frames (2026-09-haproxy-release-notes)

HAProxy 3.4.5 rejects truncated HTTP/3 frames.

### Tunnel timeouts with data filters (2026-09-haproxy-release-notes)

`timeout tunnel` now applies to HTTP tunnels that use data filters.

### Server-Sent Events delivery (2026-10-haproxy-release-notes; 2026-11-haproxy-release-notes)

**2026-10-haproxy-release-notes:** HAProxy automatically enables `http-no-delay` for Server-Sent Events (SSE) responses, so event delivery no longer requires enabling that option explicitly.

**2026-11-haproxy-release-notes:** In 3.4.8, automatic low-latency delivery for SSE also applies to `text/event-stream` responses with media-type parameters, such as `charset=utf-8`.

## Compression, filters and buffers

### Directional compression and algorithm settings (3.4.0; 2026-11-haproxy-release-notes)

**3.4.0:** Use `filter comp-req` for request compression and `filter comp-res` for response compression. The legacy `compression direction` setting is deprecated.

```haproxy
backend web
    mode http
    filter comp-res
    compression algo gzip
    compression type text/plain text/html application/json
    server app 127.0.0.1:8080
```

**2026-11-haproxy-release-notes:** 3.4.9 derives the active compression directions from the configured algorithms and installs implicit compression filters independently for requests and responses. Compression also works with large buffers in this patch.

### HTTP compression size thresholds (3.2.0)

Set minimum HTTP message sizes for compression in bytes, independently for requests and responses. For example, with `compression direction response` and `compression algo-res gzip`, add `compression minsize-res 256` to skip smaller responses.

### Filter sequencing and its removal (3.4.0; 2026-09-haproxy-release-notes)

In 3.4.0, `filter-sequence` sets execution order and skips declared filters omitted from the sequence. Place compression before a bandwidth limiter to apply the limit to compressed traffic. HAProxy 3.4.5 removes `filter-sequence`; remove the directive from configurations before upgrading.

### Explicit FastCGI filter declaration (2026-08-haproxy-release-notes)

A backend using a FastCGI application can explicitly declare the application filter alongside filters other than cache and compression.

### On-demand buffers and buffer-class settings (3.4.0; 3.4)

**3.4.0:** HAProxy can allocate larger buffers on demand for body inspection, so the global `tune.bufsize` can stay smaller. Queued and retried requests can use smaller buffers.

**3.4:** Set `tune.bufsize.small` and `tune.bufsize.large` in `global` to size the two buffer classes. Enable small buffers for queues, Layer 7 retries, and health checks with `option use-small-buffers` in `defaults` or a backend, and size the large buffer for `wait-for-body`.

```haproxy
global
    tune.bufsize.small 4096
    tune.bufsize.large 65536

defaults
    option use-small-buffers
```

## Cache policy and freshness

### Cache bypass for repeated Origin or Referer headers (2026-08-haproxy-release-notes)

HAProxy bypasses the cache when a request repeats an `Origin` or `Referer` header.

### Status for responses blocked by checkcache (2026-10-haproxy-release-notes)

When `option checkcache` blocks an upstream response, HAProxy now returns HTTP 502.

### Cache rules in defaults (2026-11-haproxy-release-notes)

3.4.8 rejects cache rules in `defaults` sections. Move them to the concrete proxies that use the cache.

### Cache variants with different Vary headers (2026-11-haproxy-release-notes)

3.4.8 keeps variants with different sets of `Vary` fields separate when looking up cached responses.

### Cache freshness and the Age header (2026-11-haproxy-release-notes)

3.4.9 accepts `Age: 0` for caching and preserves the upstream `Age` header on forwarded responses. The upstream age reduces the remaining `max-age` lifetime and is also checked against the heuristic lifetime when there is no explicit lifetime.

## HTTP samples, captures and binary data

### HTTP/3 URL samples (3.2.0-update-2)

The `url` fetch returns the complete URI for HTTP/3 requests, as it does for HTTP/2. Use `path` in rules that need only the path component.

### Consistent HTTP version fetches (3.4.0)

On HTTP/1, HTTP/2, and HTTP/3, `req.ver` and `res.ver` return `major.minor`. Their capture variants `capture.req.ver` and `capture.res.ver` return `HTTP/major.minor`.

### Request and response byte counts (3.3.0)

`req.bytes_in` counts bytes received from the client and aliases `bytes_in`. `req.bytes_out` counts bytes sent to the server. `res.bytes_in` counts bytes received from the server and aliases `bytes_out`. `res.bytes_out` counts bytes sent to the client.

### Timeout, certificate, and thread-group fetches (3.4.0)

`cur_connect_timeout`, `cur_queue_timeout`, and `cur_tarpit_timeout` return the active stream timeouts in milliseconds, while `fe_tarpit_timeout` returns the frontend's configured tarpit timeout in milliseconds. `ssl_fc_crtname` returns the selected frontend TLS certificate name, and `tgroup` returns the executing thread's zero-based group index.

### Frontend existence converter (3.4.0)

`fe_exists` tests whether a string sample names a configured frontend, for example `str(site),fe_exists`.

### Capture placement and slot validation (2026-09-haproxy-release-notes; 3.4.3)

**2026-09-haproxy-release-notes:** Backend evaluation now ignores `capture` actions that specify `len` in `http-request` and `tcp-request` rules. Declare length-based captures in the frontend.

**3.4.3:** `capture.req.hdr`, `capture.res.hdr`, and HTTP `capture` actions now reject negative capture IDs.

### Bounds checks for configured indexes (2026-11-haproxy-release-notes)

3.4.9 rejects negative capture lengths, negative stick-counter IDs in `sc-*` actions, and invalid `gpc` and `gpt` array indexes.

### HTTP response body failure counts (2026-09-haproxy-release-notes)

`http_fail_cnt` now counts each response body failure once.

### Binary sample converters (3.3.0)

`base2` formats each input byte as eight binary digits. `le2dec` interprets fixed-size chunks of a binary sample as little-endian unsigned integers and returns their decimal representation as a string.

### Protobuf field lookups and group wire types (3.4.3)

A nested `protobuf` lookup now requires the field at the requested nesting path. The decoder also rejects the deprecated start-group and end-group wire types.

### gRPC sample parsing (2026-11-haproxy-release-notes)

3.4.8 aligns `ungrpc` to gRPC message boundaries. In 3.4.9, use the converter for uncompressed messages only.

### Control-character detection (2026-08-haproxy-release-notes)

Use the `has_ctl` sample converter to test for control characters, for example after decoding a URL path.

```haproxy
http-request deny if { path,url_dec,has_ctl -m bool }
```

### NUL bytes in sample converters (2026-09-haproxy-release-notes)

The `url_dec`, `json_query`, and `jwt_*_query` converters now reject NUL bytes.

### Bearer token header matching (2026-09-haproxy-release-notes)

`http_auth_bearer()` now fails to match when the header is absent. The `http_auth_bearer(<hdr>)` form also corrects the whitespace check for the Bearer scheme.

### Millisecond and microsecond sample offsets (2026-10-haproxy-release-notes)

Time samples with `ms_` and `us_` prefixes now apply offsets in the input value's units.

### Fractional HTTP date output (2026-10-haproxy-release-notes)

When `http_date()` emits fractional seconds, it zero-pads the fractional part.

### Response cookie counts (2026-10-haproxy-release-notes)

Response cookie counts now exclude attributes in `Set-Cookie` headers.

### URL address and port samples (2026-10-haproxy-release-notes)

Both `url_ip` and `url_port` fail to produce a sample when the URL contains a hostname in place of a numeric IP address.

### HTTP fetches in TCP mode (2026-10-haproxy-release-notes)

HTTP fetches exclude pseudo-headers when evaluated in TCP mode.

## JWT, JWE and symmetric cryptography

### JWT verification and certificate registration (3.3.0-update-2; 2026-11-haproxy-release-notes)

**3.3.0-update-2:** The `jwt_verify_cert()` converter verifies a JWT signature with the public key in an X.509 certificate. Mark the certificate’s `crt-store` entry with `jwt on` so it can be used for verification and managed through the Runtime API.

```haproxy
crt-store jwt_keys
    load crt /etc/haproxy/jwt/idp.pem jwt on
```

**2026-11-haproxy-release-notes:** In 3.4.9, JWT verification and decryption both look up certificates in the JWT registry. Register certificates used for decryption with `jwt on`. Adding a certificate to a listener with `add ssl crt-list` now preserves its `crt-store` settings, including the JWT flag.

### Default JWT signature verification (2026-10-haproxy-release-notes)

HAProxy 3.4.7 rejects the `none` algorithm by default in `jwt_verify`. Rules that use this converter to verify unsigned JWTs will now reject them.

### JWT signature inputs (2026-11-haproxy-release-notes)

3.4.9 uses the full binary HMAC secret, including bytes after a NUL, and `jwt_verify` enforces the ECDSA signature length for the selected algorithm.

### JWT decryption converters (3.4.0)

Use `jwt_decrypt_cert` with a certificate, `jwt_decrypt_secret` with a base64-encoded secret, or `jwt_decrypt_jwk` with a JSON Web Key to decrypt a JWT sample.

### JWE allowlists, algorithms and key validation (3.4; 2026-11-haproxy-release-notes; 2026-08-haproxy-release-notes)

**3.4:** Set the global `jwt.decrypt_alg_list` and `jwt.decrypt_enc_list` directives to colon-separated allowlists for the JWE `alg` and `enc` fields, respectively. The certificate-based `jwt_decrypt_cert` converter uses ECDH-ES with an EC certificate.

**2026-11-haproxy-release-notes:** 3.4.9 requires exact `alg` and `enc` names in JWE tokens and accepts only the exact word `ALL` as the wildcard in `jwt.decrypt_alg_list` and `jwt.decrypt_enc_list`. The `dir` and `ECDH-ES` algorithms require an empty encrypted-key field.

**2026-08-haproxy-release-notes:** `jwt_decrypt_secret` validates the decoded secret length against the token’s algorithm.

### JWT queries without a path (2026-10-haproxy-release-notes)

JWT query converters return the entire decoded JWT part when the query path is omitted.

### AES-GCM authenticated data and tag length (3.3.0; 2026-08-haproxy-release-notes)

**3.3.0:** `aes_gcm_enc` and `aes_gcm_dec` now accept an optional AAD argument.

**2026-08-haproxy-release-notes:** `aes_gcm_dec` now requires a full-length authentication tag.

### AES-CBC converters (3.4.0)

`aes_cbc_enc` and `aes_cbc_dec` encrypt and decrypt raw bytes with AES-CBC. The `bits` argument selects 128, 192, or 256 bits.

## Enterprise and ALOHA application security

### Threat labels in the Bot Management Module (enterprise-3.2)

The Threat Detection Engine runs locally and labels application-layer DDoS, brute-force activity, scrapers, and vulnerability scanners. Combine these labels with other traffic signals to choose a response such as rate limiting or a CAPTCHA challenge.

### Per-application WAF profiles (enterprise-3.2)

Create and apply a separate WAF ruleset for each application or location. Each profile exposes its base and custom rules, and logs show which rules triggered.

### Unified Enterprise WAF configuration (enterprise-3.3-and-aloha-18.0)

In Enterprise 3.3, a single WAF module provides a common configuration interface for the default Intelligent WAF Engine and the optional CRS compatibility mode. The two engines can run together.

### Concurrent OWASP CRS v3 and v4 (enterprise-3.3-and-aloha-18.0)

Enterprise 3.3 and ALOHA 18.0 can load both rulesets at once and apply them to different traffic segments, with a separate paranoia level for each version. Use this to test v4 on a subset of traffic and switch that segment back to v3 if needed.

### CAPTCHA verification outages (enterprise-3.2)

If an external verification server is unreachable, the native CAPTCHA Module can treat the challenge as solved and issue a valid cookie that expires after a set time. The module now computes unique CAPTCHA keys to prevent key reuse.

### CAPTCHA callback tokens enabled by default (enterprise-3.3-and-aloha-18.0)

LB-CAPTCHA derives a time-sensitive token from headers on the initial GET and verifies it on the callback POST before forwarding the challenge response to the verification server. Use the `callback-token` function to customize token generation with criteria such as HTTP or TLS client fingerprints.

### Multiple CAPTCHAs per application (enterprise-3.3-and-aloha-18.0)

Assign different CAPTCHA providers or settings to individual resources within one application, such as the login and checkout endpoints.

### Dynamic CAPTCHA HTML (enterprise-3.3-and-aloha-18.0)

Use `custom-html-file-lf` to render custom CAPTCHA HTML with values that vary by request, such as the User-Agent.

### Native OIDC and SAML single sign-on (enterprise-3.2)

Configure proxy-layer SSO with the new OpenID Connect module or the updated SAML module. Both run inside the proxy and use native configuration, removing the dependency on SPOE and an external SSO process for these integrations.

### GPE listening on all ports (enterprise-3.2)

The Global Profiling Engine can listen on all ports with one configuration line.
