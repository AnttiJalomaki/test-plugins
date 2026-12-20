---
name: nginx-knowledge-patch
description: "NGINX"
---

# NGINX knowledge patch

## Reference index

- [Security and upgrade boundaries](references/security-and-upgrades.md)
- [Core HTTP and runtime behavior](references/core-http-and-runtime.md)
- [Stream, mail, and protocol modules](references/stream-mail-and-protocols.md)
- [TLS, certificates, and QUIC](references/tls-certificates-and-quic.md)
- [Upstreams and proxying](references/upstreams-and-proxying.md)
- [NGINX Plus operations and modules](references/nginx-plus-operations.md)

## Breaking changes and deprecations

- Check [security fix boundaries](references/security-and-upgrades.md) and [third-party module compatibility](references/security-and-upgrades.md#third-party-module-compatibility) before upgrading.
- Review [upstream keepalive and HTTP proxy defaults](references/upstreams-and-proxying.md#upstream-keepalive-and-http-proxy-defaults) and the [sticky upstream module build flag](references/upstreams-and-proxying.md#sticky-upstream-module-build-flag).
- Review [HTTP/2 and HTTP/3 request header validation](references/stream-mail-and-protocols.md#http2-and-http3-request-header-validation), [host and port validation](references/stream-mail-and-protocols.md#host-and-port-validation), and [header lines without a colon](references/core-http-and-runtime.md#header-lines-without-a-colon).
- For Windows builds, see the [Windows IOCP event module](references/core-http-and-runtime.md#windows-iocp-event-module).
- For NGINX Plus upgrades, see [platform changes](references/nginx-plus-operations.md#r36-platform-changes), [repository migration](references/nginx-plus-operations.md#repository-migration-before-upgrading), and replacements for [OpenTracing](references/nginx-plus-operations.md#opentracing-module-removal), [legacy APIs](references/nginx-plus-operations.md#replacement-for-the-upstream-and-status-apis), and the [extras package](references/nginx-plus-operations.md#replacement-for-the-extras-package).

## Common workflows

- Set up [DNS SRV discovery](references/upstreams-and-proxying.md#dns-srv-discovery-for-upstreams), [keepalive cache sharing](references/upstreams-and-proxying.md#upstream-keepalive-cache-sharing), or [session affinity](references/upstreams-and-proxying.md#upstream-affinity-from-application-sessions).
- Configure [HTTP/2 to proxied upstreams](references/upstreams-and-proxying.md#http2-to-proxied-upstreams), [streaming chunked uploads](references/upstreams-and-proxying.md#streaming-chunked-uploads-to-http2-backends), or [response trailer forwarding](references/upstreams-and-proxying.md#forwarding-upstream-response-trailers).
- Configure [certificate caching](references/tls-certificates-and-quic.md#opt-in-caching-for-variable-selected-server-credentials), [client OCSP validation](references/tls-certificates-and-quic.md#client-ocsp-validation-options), or [stream ALPN](references/tls-certificates-and-quic.md#client-facing-alpn-in-stream).
- Review [Early Hints conditions](references/core-http-and-runtime.md#variable-conditions-for-early-hints), [header and trailer inheritance](references/core-http-and-runtime.md#header-and-trailer-inheritance), and [Control API operations](references/core-http-and-runtime.md#control-api-operations).
- Set up NGINX Plus [licensing](references/nginx-plus-operations.md#per-instance-jwt-licensing), [usage reporting](references/nginx-plus-operations.md#initial-and-hourly-usage-reporting), or [upstream health checks](references/nginx-plus-operations.md#reusing-http-health-check-connections).
