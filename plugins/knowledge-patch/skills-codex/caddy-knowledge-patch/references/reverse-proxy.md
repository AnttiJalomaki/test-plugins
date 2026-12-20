# Reverse proxy

## Upstream transport and headers

### Reverse-proxy identity header
Version boundary: Changed in 2.10.0

The reverse proxy now identifies itself with a `Via` header, replacing the extra `Server` header it previously added.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Placeholders in upstream TLS server names
Version boundary: Changed in 2.10.1

The reverse proxy handles placeholders in the configured upstream TLS server name when dialing the upstream connection.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### HTTP transport version validation
Version boundary: Changed in 2.10.1

The reverse proxy validates HTTP versions configured for its upstream HTTP transport and rejects invalid settings.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Host header for HTTPS upstreams
Version boundary: Changed in 2.11.1

The reverse proxy now sets the outgoing `Host` header to `{upstream_hostport}` by default for HTTPS upstreams. For example, `reverse_proxy https://backend.example.net` sends the upstream hostname in `Host` automatically.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Upstream keepalive with PROXY protocol
Version boundary: Changed in 2.11.1

Sending the PROXY protocol to an upstream now leaves the reverse proxy's keepalive setting in effect.

Source: <https://github.com/caddyserver/caddy/releases>

### Reverse-proxy trust pools over HTTP/3
Version boundary: Changed in 2.11.6

The reverse proxy now honors the configured `tls_trust_pool` when verifying an upstream with `versions 3`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Proxy headers and trailers
Version boundary: Changed in 2.11.8

The proxy forwards request trailer values and preserves locally configured response headers when an upstream sends a 1xx response. It strips hop-by-hop headers from 1xx responses and from headers transferred by `copy_response_headers` in `handle_response`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## Forward authentication and trusted proxies

### Right-to-left forwarded IP parsing
Version boundary: Added in 2.8

With `trusted_proxies` enabled, Caddy uses the first untrusted IP in the forwarded header, scanning left to right by default. Enable `trusted_proxies_strict` to scan from the right, as recommended for proxies that append addresses to `X-Forwarded-For`.

```caddyfile
{
    servers {
        trusted_proxies static 192.0.2.0/24
        trusted_proxies_strict
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#trusted-proxies-strict>

### Forwarded headers from Unix socket peers
Version boundary: Added in 2.11.1

Enable `trusted_proxies_unix` to trust `X-Forwarded-*` headers on connections accepted through Unix sockets.

```caddyfile
{
    servers {
        trusted_proxies_unix
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Identity headers copied by forward authentication
Version boundary: Changed in 2.11.2

`forward_auth` strips client-supplied values for identity headers named in `copy_headers` before using the authentication service's response headers.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

## Health checks and upstream status

### Separate upstream for active health checks
Version boundary: Added in 2.9.0

Use `health_upstream` to send active checks to a separate endpoint while normal requests still go to the configured proxy upstream. Checks can also specify a request method and body.

```caddyfile
reverse_proxy 127.0.0.1:8080 {
    health_upstream 127.0.0.1:8081
    health_uri /healthz
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Passive health checks for dynamic upstreams
Version boundary: Changed in 2.11.2

The reverse proxy now tracks dynamic upstreams, allowing configured passive health checks to apply to them.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### In-flight requests in upstream status
Version boundary: Changed in 2.11.2

The admin API's `GET /reverse_proxy/upstreams` now accounts for all in-flight requests in its upstream status.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Active health check port
Version boundary: Changed in 2.11.2

Active reverse proxy health checks now honor the configured `health_port`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Active health-check state
Version boundary: Changed in 2.11.6

The reverse proxy tracks active health separately for each distinct check configuration. Handlers that share an upstream can have different health results when their check configurations differ.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

## Load balancing and retries

### Zero-weight upstreams
Version boundary: Changed in 2.9.0

The `weighted_round_robin` policy accepts a weight of zero, so a configured upstream can be left out of that policy's rotation.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Retrying by upstream response status
Version boundary: Added in 2.11.3

`lb_retry_match` can use the upstream's response status to decide whether to retry.

Source: <https://github.com/caddyserver/caddy/releases>

### Refreshing dynamic upstreams during retries
Version boundary: Added in 2.11.3

The reverse proxy can clear its dynamic-upstream cache during retries so it can discover upstreams again.

Source: <https://github.com/caddyserver/caddy/releases>

### Reverse-proxy retries
Version boundary: Changed in 2.11.8

In `lb_retry_match`, a CEL expression must use response data to retry a successful response. Dial failures to FastCGI upstreams and dial failures wrapped by a forward proxy are eligible for the usual dial retries.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## WebSockets and streaming

### WebSockets from HTTP/2 clients
Version boundary: Added in 2.9.0

`reverse_proxy` translates HTTP/2 extended CONNECT for WebSockets into an upstream WebSocket upgrade and translates the response back for the HTTP/2 client.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### WebSockets from HTTP/3 clients
Version boundary: Added in 2.11.1

The reverse proxy can translate HTTP/3 extended CONNECT for WebSockets into an HTTP/1.1 upgrade to the upstream.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Reverse-proxy stream buffer size
Version boundary: Added in 2.11.3

The reverse proxy can configure the buffer size used to copy streamed data.

Source: <https://github.com/caddyserver/caddy/releases>

### TCP half-close on upgraded proxy streams
Version boundary: Changed in 2.11.6

The reverse proxy now propagates TCP half-closes on upgraded streams, allowing one direction to finish while the other can still send data.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Incremental forwarding
Version boundary: Added in 2.11.7

An upstream response with `Incremental: ?1` makes `reverse_proxy` forward it immediately, as with `flush_interval -1`, and makes `encode` stream it. If `request_buffers` or `response_buffers` would prevent incremental forwarding, Caddy returns HTTP 501. Set `proxy_status_name edge` in the reverse proxy block to include a `Proxy-Status` header explaining the refusal.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.7>

## FastCGI transport

### FastCGI request buffering
Version boundary: Changed in 2.9.1

The reverse proxy now buffers requests to FastCGI upstreams by default.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.1>

### FastCGI response status and length
Version boundary: Changed in 2.11.8

A FastCGI response with `Location` and no `Status` becomes an HTTP 302 redirect. When the application declares a `Content-Length`, Caddy limits the response body to that length.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### FastCGI script path validation
Version boundary: Changed in 2.11.9

FastCGI returns HTTP 400 if the escaped and decoded paths would select different scripts. On Windows it also rejects script paths with an NTFS 8.3 short-name component or an alternate data stream.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.9>

### FastCGI environment precedence
Version boundary: Changed in 2.11.9

`env` values configured in `php_fastcgi` or the FastCGI transport take precedence over request headers that map to the same `HTTP_*` name. For HTTP/2 requests, `HTTP_HOST` is derived from the routed host.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.9>
