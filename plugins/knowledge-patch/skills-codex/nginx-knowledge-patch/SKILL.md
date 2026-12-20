---
name: nginx-knowledge-patch
description: "NGINX"
---

# NGINX knowledge patch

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

### Windows IOCP event module
Version boundary: Removed in 1.31.8

The Windows build no longer includes the `iocp` event module.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.8>

## NGINX Plus upgrade changes

### R36 platform changes
Version boundary: Changed in R36

R36 adds Debian 13, Rocky Linux 10, and SLES 16. It removes Alpine Linux 3.19 and deprecates Alpine Linux 3.20.

Source: <https://docs.nginx.com/nginx/releases/#r36>

### OpenTracing module removal
Version boundary: Removed in R34

OpenTracing was deprecated in R31 and is no longer available in R34. The recommended replacement is the OpenTelemetry dynamic module, available as `nginx-plus-module-otel` from R29.

Source: <https://docs.nginx.com/nginx/releases/#r29> <https://docs.nginx.com/nginx/releases/#r31> <https://docs.nginx.com/nginx/releases/#r34>

### Replacement for the upstream and status APIs
Version boundary: Removed in R16

R13 introduces the NGINX Plus API as the replacement for `upstream_conf` and Extended Status. R15 is the last release to support the legacy APIs, and R16 no longer distributes their modules.

Source: <https://docs.nginx.com/nginx/releases/#r13> <https://docs.nginx.com/nginx/releases/#r15> <https://docs.nginx.com/nginx/releases/#r16>

### Replacement for the extras package
Version boundary: Removed in R11

R10 is the last release to include `nginx-plus-extras`. To upgrade, migrate to `nginx-plus` and install the dynamic modules you need.

Source: <https://docs.nginx.com/nginx/releases/#r10> <https://docs.nginx.com/nginx/releases/#r11>

## Common workflows

- Look up [security fixes by release](references/security-and-upgrades.md#advisories-and-mainline-fix-boundaries).
- Configure [HTTP routing and subrequests](references/core-http-and-runtime.md#request-routing-access-checks-and-subrequests), [Early Hints and client connections](references/core-http-and-runtime.md#early-hints-and-client-connections), or [Control API reloads](references/core-http-and-runtime.md#control-api-and-reloads).
- Set up [upstream discovery and affinity](references/upstreams-and-proxying.md#upstream-selection-affinity-and-discovery), [connection reuse and retries](references/upstreams-and-proxying.md#connection-reuse-retries-and-upstream-limits), or [backend requests and headers](references/upstreams-and-proxying.md#backend-requests-and-headers).
- Configure [certificate and key loading](references/tls-certificates-and-quic.md#certificate-and-key-loading), [OCSP validation](references/tls-certificates-and-quic.md#certificate-verification-and-ocsp), or [upstream TLS credentials](references/tls-certificates-and-quic.md#upstream-tls-credentials).
- Configure [stream listeners](references/stream-mail-and-protocols.md#stream-and-listener-sockets), [PROXY protocol](references/stream-mail-and-protocols.md#proxy-protocol), or [mail authentication](references/stream-mail-and-protocols.md#mail-authentication-and-smtp-handoff).
- Review [NGINX Plus installation and licensing](references/nginx-plus-operations.md#release-support-installation-and-licensing) or configure [upstream health checks](references/nginx-plus-operations.md#upstream-access-health-checks-and-affinity).
