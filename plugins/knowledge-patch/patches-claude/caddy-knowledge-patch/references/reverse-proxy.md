# Reverse proxy

Source-batch footnotes preserve attribution; versions in the guidance identify specific behavior changes.

## Forwarding identity and authorization headers

### Reverse-proxy identity header[^source-1]

The reverse proxy identifies itself through `Via`. Update any checks that relied on its extra `Server` header.

### HTTPS upstream Host header[^source-2]

`reverse_proxy` now sets `Host` to `{upstream_hostport}` by default for HTTPS upstreams. If the backend routes on the original incoming host and port, preserve them explicitly.

```caddyfile
reverse_proxy https://backend.example.net {
    header_up Host {http.request.hostport}
}
```

### Forward-auth header behavior on upgrade[^source-3][^source-4]

In 2.9.0, a `forward_auth` `copy_headers` entry leaves the original request header alone when the authorization response omits the source header.

In 2.11.2, `forward_auth` clears client-supplied values for the destination headers named in `copy_headers`. If the authorization response omits a configured source header, the corresponding destination header is absent from the downstream request.

## Selecting backends and checking health

### Zero-weight upstreams[^source-3]

`lb_policy weighted_round_robin 5 0` excludes the second configured upstream from selection by that policy. The weights follow the configured upstream order.

### Active checks through a separate endpoint[^source-3]

`health_upstream` sends active checks to a separate endpoint while preserving the original backend address in `{http.reverse_proxy.active.target_upstream}`. Active probes can also specify a `health_method` and `health_body`.

```caddyfile
reverse_proxy app1:8080 app2:8080 {
    health_uri /ready
    health_upstream health-agent:9000
    health_headers {
        X-Backend {http.reverse_proxy.active.target_upstream}
    }
}
```

### Active health-check port[^source-4]

Active reverse-proxy probes now honor the configured `health_port`.

### Active health-check isolation[^source-5]

Active reverse-proxy health is tracked per distinct check configuration. Handlers that share an upstream can use different probes without sharing failing health state.

### Passive health checks for dynamic upstreams[^source-4]

With passive health checks enabled, the reverse proxy tracks failures for dynamically discovered backends.

### Upstream request counts[^source-4]

The admin API's `GET /reverse_proxy/upstreams` includes all in-flight upstream requests in its counts.

## Retrying requests

### Request bodies on dial retries[^source-4]

An upstream dial failure leaves the request body open for the reverse proxy to send on the next attempt.

### Response-based proxy retries in 2.11.3[^source-6]

`lb_retry_match` can use the upstream response status when deciding whether to retry a request.

### Dynamic upstream refresh on retries in 2.11.3[^source-6]

The reverse proxy can clear a dynamic upstream cache during retries so it can resolve current backends before trying again.

### Reverse-proxy retries[^source-7]

Request-only CEL expressions in `lb_retry_match` no longer retry successful upstream responses. Reference response data in the expression to enable response-based retries. Dial failures to FastCGI backends or through a forward proxy now follow the normal dial retry rules.

## Configuring transport, streaming, and upgraded connections

### Upstream TLS server-name placeholders[^source-8]

When the reverse proxy's HTTP transport opens an upstream TLS connection, it now uses the expanded value of a placeholder in `tls_server_name`.

### HTTP transport version validation[^source-8]

The reverse proxy rejects unsupported values in the HTTP transport's `versions` setting.

### TLS verification for HTTP/3 upstreams[^source-5]

With `versions 3`, the proxy's HTTP transport honors the configured `tls_trust_pool` and expands placeholders in `tls_server_name`.

### Upstream keepalive defaults[^source-2]

The reverse proxy fills in defaults for omitted keepalive parameters when only some are configured. Enabling upstream PROXY protocol now leaves keepalive enabled according to the transport settings.

### HTTP/2 WebSocket proxying[^source-3]

`reverse_proxy` accepts WebSockets over HTTP/2 extended CONNECT and translates them for upstream WebSocket upgrade handling. Extended CONNECT handling is specific to WebSockets.

### HTTP/3 WebSocket proxying[^source-2]

`reverse_proxy` accepts WebSockets over HTTP/3 extended CONNECT and converts them to HTTP/1.1 WebSocket upgrades for the upstream.

### Proxy stream buffer in 2.11.3[^source-6]

The reverse proxy exposes a setting for the buffer used to copy streamed data.

### Incremental HTTP forwarding in 2.11.7[^source-5]

An upstream response with `Incremental: ?1` makes `reverse_proxy` forward it immediately, as with `flush_interval -1`, and makes `encode` stream it. If `request_buffers` or `response_buffers` prevents incremental forwarding, the proxy returns 501. Set `proxy_status_name edge` in the `reverse_proxy` block to include a `Proxy-Status` header explaining the refusal.

### TCP half-close on upgraded proxy streams[^source-5]

`reverse_proxy` propagates a TCP half-close on an upgraded stream, allowing the other side to finish sending.

### Proxy trailers and interim headers[^source-7]

The proxy forwards request trailer values and preserves configured response headers across upstream 1xx responses. It strips hop-by-hop fields from 1xx responses and when `copy_response_headers` copies upstream headers.

## Forwarding requests to FastCGI and PHP

### FastCGI request buffering in 2.9.1[^source-3]

The FastCGI transport buffers request bodies by default so it can determine a content length before forwarding the request.

### FastCGI environment[^source-5]

The FastCGI transport populates `SERVER_ADDR` by default. It excludes the incoming `Proxy` header from the backend's `HTTP_PROXY` environment variable.

### PHP front-controller fallback[^source-7]

The default `php_fastcgi` fallback sends missing paths to PHP as `index.php` even when that file is absent. If the site relies on the file server's 404 for such paths, review its FastCGI try policy.

### FastCGI script path validation[^source-7]

FastCGI derives `SCRIPT_FILENAME`, `PATH_INFO`, and `DOCUMENT_URI` from the normalized request path. In 2.11.9, requests return HTTP 400 if their escaped and decoded paths select different scripts or if a Windows script path uses an 8.3 alias or an NTFS alternate data stream.

### FastCGI environment precedence[^source-7]

In 2.11.9, `HTTP_HOST` comes from the host Caddy routed. Explicit FastCGI `env` settings take precedence over `HTTP_*` environment values derived from request headers.

### FastCGI response status and length[^source-7]

A FastCGI response with `Location` and no explicit `Status` becomes a 302. Caddy stops forwarding a FastCGI response body at its declared `Content-Length`.

---

[^source-1]: Source batch: `2.10.0`.
[^source-2]: Source batch: `2.11.1`.
[^source-3]: Source batch: `2.9.0`.
[^source-4]: Source batch: `2.11.2`.
[^source-5]: Source batch: `2026-10-caddyserver-caddy-release-notes`.
[^source-6]: Source batch: `releases`.
[^source-7]: Source batch: `2026-11-caddyserver-caddy-release-notes`.
[^source-8]: Source batch: `2.10.1`.
