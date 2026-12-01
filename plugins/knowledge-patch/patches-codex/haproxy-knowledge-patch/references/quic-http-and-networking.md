# QUIC, HTTP, and Networking

## QUIC handshake, congestion control, and platform support

### QUIC handshake rules

(3.1.0)

Use `quic-initial` rules to act during the QUIC handshake. Supported actions are `accept`, `reject`, `dgram-drop` for a silent drop, and `send-retry` to force a Retry.

```haproxy
    quic-initial send-retry
```

### QUIC pacing and BBR status

(3.1.0)

QUIC packet pacing is experimental in 3.1, and the experimental `bbr` congestion-control algorithm for QUIC requires it.

(3.2.0)

Selecting `quic-cc-algo bbr` no longer requires experimental directives. Pacing is now enabled with QUIC congestion control and can be disabled globally with `tune.quic.disable-tx-pacing`.

### OpenSSL QUIC support and platform optimizations

(3.2.0)

QUIC now supports OpenSSL 3.5. Run `haproxy -vv` to see whether the system supports the optional socket-owner and GSO optimizations.

(3.2.0-update-2)

Builds using OpenSSL 3.5 detect its native QUIC API automatically. The native API supports 0-RTT and removes the need to enable the QUIC compatibility layer for this build.

### QUIC memory limits

(3.2.0)

An uploading stream can use up to 90% of its connection's allocated memory by default. Set the global `tune.quic.frontend.stream-data-ratio` to adjust the share, or `tune.quic.frontend.max-tx-mem` to cap aggregate transmit-buffer memory, which is unlimited by default.

### Source addresses for QUIC listener replies

(2026-11-haproxy-release-notes)

On a wildcard listener, 3.4.8 sends QUIC Retry, Version Negotiation, and stateless reset packets from the local address that received the datagram.

### QUIC availability samples

(2026-10-haproxy-release-notes)

The `quic_enabled()` fetch now yields a Boolean sample even when QUIC is disabled.

## Experimental upstream HTTP/3 and QMux

### Experimental HTTP/3 to servers

(3.3.0)

Enable `expose-experimental-directives` in `global` and use a `quic4@` server address with TLS options to connect to an HTTP/3 upstream.

```haproxy
backend webservers
    mode http
    server web1 quic4@172.16.0.11:443 check ssl verify required ca-file /etc/haproxy/ssl/myca.pem
```

Backend QUIC congestion controls are `tune.quic.be.cc.cubic-min-losses`, `tune.quic.be.cc.hystart`, `tune.quic.be.cc.max-frame-loss`, `tune.quic.be.cc.max-win-size`, and `tune.quic.be.cc.reorder-ratio`. Connection and stream controls are `tune.quic.be.max-idle-timeout`, `tune.quic.be.sec.glitches-threshold`, `tune.quic.be.stream.data-ratio`, `tune.quic.be.stream.max-concurrent`, and `tune.quic.be.stream.rxbuf`. Send-side controls include `tune.quic.be.tx.pacing`, `tune.quic.be.tx.udp-gso`, and `tune.quic.mem.tx-max`.

### Backend QUIC connection sharing

(3.3.0-update-2)

Backend QUIC supports SNI, session resumption, `NEW_TOKEN`, and 0-RTT. Connection reuse stays within the owning thread regardless of `tune.idle-pool.shared`.

### Experimental QMux over TCP

(3.4.0)

Set `expose-experimental-directives` in `global` and advertise `h3` in ALPN on a TCP TLS `bind` or `server` line to negotiate QMux. Use `alpn h3,h2` to offer HTTP/2 as a fallback.

```haproxy
global
    expose-experimental-directives

frontend ingress
    mode http
    bind :443 ssl crt /etc/haproxy/site.pem alpn h3,h2
    default_backend app

backend app
    mode http
    server app1 192.0.2.10:443 ssl verify required ca-file /etc/haproxy/ca.pem alpn h3,h2
```

### QUIC connection controls

(3.4.0)

`quic-cc-algo` now works on `server` lines to choose upstream congestion control independently of listeners, a change also backported to 3.3. Set `tune.quic.fe.stream.max-total` in `global` to cap requests over a QUIC connection's lifetime. On reaching the cap, HTTP/3 sends GOAWAY and lets active transfers finish before closing.

### QUIC and QMux stream limits

(2026-11-haproxy-release-notes)

3.4.9 keeps the advertised QUIC stream limit within the configured cap, including `stream.max-total` when stream elasticity is enabled. QMux over TCP also honors the configured frontend bidirectional stream limit.

## HTTP/2 flow control and stream limits

### HTTP/2 receive buffers

(3.1.0)

HTTP/2 now adjusts stream receive windows automatically. Use `tune.h2.fe.rxbuf` and `tune.h2.be.rxbuf` to tune receive buffering on frontends and backends, respectively.

### Idle HTTP/2 liveness checks

(3.2.0-update-2)

Set `idle-ping 15s` on a `bind` or `server` line carrying HTTP/2 to send PING frames at that interval on idle connections. The connection closes if the peer fails to answer before the next ping is due.

### HTTP/2 frame and lifetime stream limits

(3.4.0)

Use `tune.h2.fe.max-frames-at-once` and `tune.h2.be.max-frames-at-once` in `global` to cap incoming frames processed at once, and `tune.h2.fe.max-rst-at-once` to cap frontend `RST_STREAM` frames processed at once. Set `tune.h2.fe.max-total-streams` to recycle a frontend connection after a fixed total number of streams.

### Adaptive frontend stream concurrency

(3.4.0)

`tune.streams-elasticity` reduces per-connection HTTP/2 and HTTP/3 stream concurrency as frontend connection load approaches `maxconn`, using a percentage target at full load. `tune.h2.fe.max-concurrent-streams` also accepts `rq-load` to adjust concurrency by the executing thread's run-queue load and `min` to set the advertised floor with `rq-load`.

### Frontend HTTP/2 switch

(2026-11-haproxy-release-notes)

In 3.4.9, use `tune.h2.fe.enabled off` in `global` to disable HTTP/2 on frontends. The `h2_enabled` fetch reports whether frontends may use HTTP/2.

```haproxy
global
    tune.h2.fe.enabled off
```

## Protocol glitches and connection termination

### CPU-gated protocol glitch termination

(3.2.0)

Set `tune.glitches.kill.cpu-usage` to a percentage from 0 to 100 and configure `tune.h2.fe.glitches-threshold` or `tune.quic.frontend.glitches-threshold`. At the default of 0, the glitch limit applies regardless of CPU usage.

### HTTP/1 glitch thresholds

(3.4.0)

Set `tune.h1.fe.glitches-threshold` and `tune.h1.be.glitches-threshold` for HTTP/1 glitch detection on the frontend and backend, respectively. When glitch-based termination is configured, HAProxy starts trying to close the connection gracefully at 75% of the threshold.

### HTTP/1 glitch monitoring

(3.4.0-update-2)

Use `fc_glitches` and `bc_glitches` to read glitch counts on HTTP/1 frontend and backend connections, respectively. Stick tables can track these glitches with `glitch_cnt` and `glitch_rate`.

## HTTP framing, authority, trailers, and tunnels

### Stricter HTTP authority validation

(3.2)

HAProxy 3.2 accepts a narrower set of characters in HTTP request authority and `Host` values, so requests with malformed values accepted by older releases can be rejected after an upgrade.

### HTTP/1 request authority

(2026-11-haproxy-release-notes)

3.4.8 fills in a missing `Host` header from the request URI's authority. It requires a nonempty `host:port` target for `CONNECT` and rejects absolute `http` or `https` request targets with an empty host.

### HTTP/1 chunk extension quoting

(3.3.3)

HAProxy now aborts the connection before forwarding an HTTP/1 request whose chunk extensions contain malformed quoted values. The same check applies in 3.4.

### Relaxed WebSocket header validation

(3.2.0)

The existing `accept-unsafe-violations-in-http-request` and `accept-unsafe-violations-in-http-response` options now also allow missing WebSocket headers.

### Content-Length on bodyless responses

(3.2.0-update-2)

HAProxy strips the upstream `Content-Length` on bodyless responses as it parses them. A response rule can then insert a zero length for clients that require it, for example `http-response set-header Content-Length 0 if { status 204 }`.

### HTTP bodies shorter than Content-Length

(2026-08-haproxy-release-notes)

If a body ends before its declared `Content-Length`, HTTP/1 closes the connection and HTTP/2 withholds the end-of-message indication.

### Internal HTTP client request framing

(3.3.0-update-2)

The internal HTTP client sends a `Content-Length` header for requests whose payload length is known. Those requests can now reach servers that reject chunked request bodies.

### Dropping HTTP trailers

(3.2.0-update-2)

Set `option http-drop-request-trailers` or `option http-drop-response-trailers` to strip trailers in the corresponding direction before forwarding the message.

### HTTP trailer update limits

(2026-09-haproxy-release-notes)

Updating an HTTP trailer now enforces the trailer length limits.

### HTTP/2 tunnel trailers

(2026-09-haproxy-release-notes)

HAProxy now rejects trailers received on tunneled HTTP/2 streams.

### Truncated HTTP/3 frames

(2026-09-haproxy-release-notes)

HAProxy 3.4.5 rejects truncated HTTP/3 frames.

### Tunnel timeouts with data filters

(2026-09-haproxy-release-notes)

`timeout tunnel` now applies to HTTP tunnels that use data filters.

### Server-Sent Events delivery

(2026-10-haproxy-release-notes)

HAProxy automatically enables `http-no-delay` for Server-Sent Events (SSE) responses, so event delivery no longer requires enabling that option explicitly.

(2026-11-haproxy-release-notes)

In 3.4.8, automatic low-latency delivery for SSE also applies to `text/event-stream` responses with media-type parameters, such as `charset=utf-8`.

## HTTP rules and sample semantics

### HTTP/3 URL samples

(3.2.0-update-2)

The `url` fetch returns the complete URI for HTTP/3 requests, as it does for HTTP/2. Use `path` in rules that need only the path component.

### Consistent HTTP version fetches

(3.4.0)

On HTTP/1, HTTP/2, and HTTP/3, `req.ver` and `res.ver` return `major.minor`. Their capture variants `capture.req.ver` and `capture.res.ver` return `HTTP/major.minor`.

### Bulk binary-header actions

(3.4)

Use `add-headers-bin`, `set-headers-bin`, and `del-headers-bin` in HTTP request or response rules to apply a batch of header changes in the variable-length integer encoding used by SPOP. Get encoded blocks from `req.hdrs_bin` or `res.hdrs_bin`, and specify a header-name prefix on the action to constrain which fields an agent can modify.

```haproxy
http-request set-var(txn.saved_headers) req.hdrs_bin
http-request set-headers-bin var(txn.saved_headers)
```

### Buffer limit for HTTP header updates

(3.4.3)

HTTP header updates now enforce the regular buffer size, including when the message uses a large buffer.

### Resuming TCP content rules

(2026-09-haproxy-release-notes)

`tcp-request content` evaluation now resumes after a yield without restarting the rule list.

### Conditional URI normalization

(2026-09-haproxy-release-notes)

`http-request normalize-uri` now applies the configured normalizer when the rule's condition matches.

### Regex maps on iterating fetches

(2026-09-haproxy-release-notes)

`map_regm` in an ACL now preserves iteration over a fetch that returns multiple values.

### Bearer token header matching

(2026-09-haproxy-release-notes)

`http_auth_bearer()` now fails to match when the header is absent. The `http_auth_bearer(<hdr>)` form also corrects the whitespace check for the Bearer scheme.

### Control-character detection

(2026-08-haproxy-release-notes)

Use the `has_ctl` sample converter to test for control characters, for example after decoding a URL path.

```haproxy
http-request deny if { path,url_dec,has_ctl -m bool }
```

### NUL bytes in sample converters

(2026-09-haproxy-release-notes)

The `url_dec`, `json_query`, and `jwt_*_query` converters now reject NUL bytes.

### Protobuf field lookups and group wire types

(3.4.3)

A nested `protobuf` lookup now requires the field at the requested nesting path. The decoder also rejects the deprecated start-group and end-group wire types.

### gRPC sample parsing

(2026-11-haproxy-release-notes)

3.4.8 aligns `ungrpc` to gRPC message boundaries. In 3.4.9, use the converter for uncompressed messages only.

### Binary sample converters

(3.3.0)

`base2` formats each input byte as eight binary digits. `le2dec` interprets fixed-size chunks of a binary sample as little-endian unsigned integers and returns their decimal representation as a string.

### Millisecond and microsecond sample offsets

(2026-10-haproxy-release-notes)

Time samples with `ms_` and `us_` prefixes now apply offsets in the input value's units.

### Fractional HTTP date output

(2026-10-haproxy-release-notes)

When `http_date()` emits fractional seconds, it zero-pads the fractional part.

### Response cookie counts

(2026-10-haproxy-release-notes)

Response cookie counts now exclude attributes in `Set-Cookie` headers.

### URL address and port samples

(2026-10-haproxy-release-notes)

Both `url_ip` and `url_port` fail to produce a sample when the URL contains a hostname in place of a numeric IP address.

### HTTP fetches in TCP mode

(2026-10-haproxy-release-notes)

HTTP fetches exclude pseudo-headers when evaluated in TCP mode.

## DNS, TCP, and socket behavior

### DNS address families and defaults

(3.2.0)

Set `dns-accept-family` globally to select `ipv4` or `ipv6`. With `dns-accept-family auto`, IPv6 resolution depends on a connectivity check at startup and every 30 seconds.

(3.2.0-update-2)

Start HAProxy with `-4` to force IPv4 DNS resolution process-wide. The 3.2 default is `dns-accept-family ipv4,ipv6`.

(3.3.0)

`dns-accept-family` now defaults to `auto`.

### DNS recovery after routing outages

(3.3.0-update-2)

DNS queries configured through `resolvers` can resume after a temporary network outage without restarting HAProxy. Queries can return to the primary route once it is available again.

### Startup policy for unresolved server names

(2026-11-haproxy-release-notes)

3.4.9 adds the global `unresolvable-server-fqdn` setting to control how startup handles server hostnames that cannot be resolved.

### DNS resolver configuration validation

(2026-11-haproxy-release-notes)

In 3.4.9, use positive values for `resolve_retries`, `timeout resolve`, and `timeout retry`. Servers sharing an SRV record must use the same `resolvers` section, and extra arguments ignored on datagram nameservers now trigger a warning.

### TCP nameservers on FreeBSD

(3.3.3)

HAProxy can now start on FreeBSD with TCP nameservers configured.

### TCP congestion control

(3.3.0)

Use `cc` on a `bind` or `server` line to select a TCP congestion-control algorithm, for example `bind :80 cc cubic`.

### TCP MD5 authentication

(3.3.0)

Use the `tcp-md5sig` argument on `bind` and `server` lines to support TCP MD5 signatures on proxied BGP connections.

### Kernel send buffers

(3.2.0)

Use the global directives `tune.notsent-lowat.client` and `tune.notsent-lowat.server` to limit unsent data queued in kernel socket buffers on the client and server sides, respectively.

### Listener labels

(3.2.0-update-2)

Use a label such as `bind :80 label public` to mark listeners for external configuration tools. The label has no effect on listener behavior.
