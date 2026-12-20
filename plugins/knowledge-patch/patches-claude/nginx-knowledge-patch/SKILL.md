---
name: nginx-knowledge-patch
description: Version-specific configuration, upgrade, and troubleshooting guidance for NGINX Open Source, NGINX Plus, and freenginx.
---

# NGINX knowledge patch

Use this skill when configuring, troubleshooting, or upgrading NGINX Open Source, NGINX Plus, or freenginx. Check the version boundary for the rule you are applying.

## Reference index

- [Security and upgrade boundaries](references/security-and-upgrades.md)
- [Core HTTP and runtime behavior](references/core-http-and-runtime.md)
- [Upstreams and proxying](references/upstreams-and-proxying.md)
- [TLS, certificates, and QUIC](references/tls-certificates-and-quic.md)
- [Stream, mail, and protocol modules](references/stream-mail-and-protocols.md)
- [NGINX Plus operations and modules](references/nginx-plus-operations.md)

## Breaking changes and deprecations

### Upstream keepalive and HTTP proxy defaults
Version boundary: Changed in 1.29.7

Upstream keepalive is enabled by default, and the upstream `keepalive` directive accepts the `local` parameter. The HTTP proxy now defaults to `proxy_http_version 1.1` and no longer sends the `Connection` proxy header by default.

Source: <https://nginx.org/en/CHANGES>

### HTTP/2 and HTTP/3 request header validation
Version boundary: Changed in 1.31.0

NGINX rejects HTTP/2 and HTTP/3 requests containing `Connection`, `Proxy-Connection`, `Keep-Alive`, `Transfer-Encoding`, or `Upgrade`. If a request includes `TE`, its value must be `trailers`.

Source: <https://nginx.org/en/CHANGES>

### Sticky upstream module build flag
Version boundary: Changed in 1.31.0

Use `--without-http_upstream_sticky_module` to disable the sticky upstream module at build time. The previous flag, `--without-http_upstream_sticky`, is deprecated.

Source: <https://nginx.org/en/CHANGES>

### Zero values in buffer-size directives
Version boundary: Changed in 1.31.7

NGINX rejects zero values in buffer-size directives.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>

### Windows IOCP event module
Version boundary: Removed in 1.31.8

The Windows build no longer includes the `iocp` event module.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.8>

### OpenTracing module removal
Version boundary: Removed in R34

OpenTracing was deprecated in R31 and is no longer available in R34. The recommended replacement is the OpenTelemetry dynamic module, available as `nginx-plus-module-otel` from R29.

Source: <https://docs.nginx.com/nginx/releases/#r29> <https://docs.nginx.com/nginx/releases/#r31> <https://docs.nginx.com/nginx/releases/#r34>

## Common workflows

### Header and trailer inheritance
Version boundary: Added in 1.29.3

The `add_header_inherit` and `add_trailer_inherit` directives control how `add_header` and `add_trailer` settings are inherited from the enclosing configuration level.

Source: <https://nginx.org/en/CHANGES>

### DNS SRV discovery for upstreams
Version boundary: Changed in 1.27.3

`service=` became available outside the commercial subscription and requires `resolve`, a hostname without a port, a shared upstream `zone`, and a `resolver` in the upstream or enclosing `http` block. The example queries `_http._tcp.backend.example.com` and uses records with the lowest priority number for primary peers and the rest for backups, while adding `backup` to the server line uses only the lowest-numbered tier and treats it as backup peers.

```nginx
upstream backend {
    zone backend 64k;
    resolver 10.0.0.1;
    server backend.example.com service=http resolve;
}
```

Source: <https://nginx.org/en/docs/http/ngx_http_upstream_module.html#server>

### Streaming chunked uploads to HTTP/2 backends
Version boundary: Added in 1.29.4

An HTTP/1.1 chunked upload is buffered even with `proxy_request_buffering off` unless the upstream protocol is HTTP/1.1 or HTTP/2. For an HTTP/2 backend, set `proxy_http_version 2;` and include `ngx_http_v2_module` in the build.

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_request_buffering> <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_http_version>

### Client OCSP validation options
Version boundary: Added in 1.19.0 (HTTP) and 1.27.2 (stream)

`ssl_ocsp leaf;` checks only the client certificate, and client OCSP validation should use `ssl_verify_client on` or `optional` with a `resolver` for responder hostnames. The optional `ssl_ocsp_cache` shares status across workers and can be reused by name across virtual servers, while `ssl_ocsp_responder` overrides the certificate's responder URL and supports only `http://`.

```nginx
ssl_client_certificate client-ca.pem;
ssl_verify_client on;
ssl_ocsp leaf;
resolver 192.0.2.1;
ssl_ocsp_cache shared:client_ocsp:1m;
ssl_ocsp_responder http://ocsp.example.com/;
```

Source: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#directives> <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#directives>
