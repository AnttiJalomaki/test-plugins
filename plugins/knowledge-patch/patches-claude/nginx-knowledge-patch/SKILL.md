---
name: nginx-knowledge-patch
description: Load when configuring, upgrading, or troubleshooting version-specific behavior in NGINX Open Source, NGINX Plus, or freenginx.
---

# NGINX knowledge patch

Use the version boundary on each item to check whether it applies to your release.

## References

- [Core HTTP and runtime behavior](references/core-http-and-runtime.md)
- [NGINX Plus operations and modules](references/nginx-plus-operations.md)
- [Security and upgrade boundaries](references/security-and-upgrades.md)
- [Stream, mail, and protocol modules](references/stream-mail-and-protocols.md)
- [TLS, certificates, and QUIC](references/tls-certificates-and-quic.md)
- [Upstreams and proxying](references/upstreams-and-proxying.md)

## Breaking changes and deprecations

- [Stable and mainline security fixes](references/security-and-upgrades.md#stable-and-mainline-release-security-fixes) and [affected release ranges](references/security-and-upgrades.md#security-advisory-versions-and-affected-ranges)
- [Upstream keepalive and HTTP proxy defaults](references/upstreams-and-proxying.md#upstream-keepalive-and-http-proxy-defaults), [HTTP/2 and HTTP/3 request header validation](references/core-http-and-runtime.md#http2-and-http3-request-header-validation), and [host and port validation](references/core-http-and-runtime.md#host-and-port-validation)
- [Mainline XSLT external entity loading](references/core-http-and-runtime.md#mainline-xslt-external-entity-loading) and [freenginx XSLT external entity loading](references/core-http-and-runtime.md#external-entities-in-the-xslt-filter)
- [Sticky upstream module build flag](references/security-and-upgrades.md#sticky-upstream-module-build-flag), [Windows IOCP event module](references/security-and-upgrades.md#windows-iocp-event-module), and [binary compatibility for third-party modules](references/security-and-upgrades.md#build-flags-platform-support-and-binary-compatibility)
- NGINX Plus [repository migration](references/nginx-plus-operations.md#repository-migration-before-upgrading), [licensing and usage reporting](references/nginx-plus-operations.md#licensing-and-usage-reporting), and [platform and module changes](references/nginx-plus-operations.md#release-support-upgrades-and-replacements)

## Common workflows

- [DNS SRV discovery, load balancing, and session affinity](references/upstreams-and-proxying.md#discovery-balancing-and-affinity)
- [HTTP/2 upstream requests and chunked uploads](references/upstreams-and-proxying.md#upstream-protocols-requests-and-headers) and [Early Hints and response trailers](references/upstreams-and-proxying.md#upstream-responses-trailers-and-read-limits)
- [Certificate and key caching](references/tls-certificates-and-quic.md#certificates-keys-and-certificate-caches), [client certificate verification and OCSP](references/tls-certificates-and-quic.md#client-certificates-ocsp-and-certificate-name-checks), and [upstream TLS credentials](references/tls-certificates-and-quic.md#upstream-tls-credentials)
- [Listener settings](references/stream-mail-and-protocols.md#listeners-and-socket-settings), [PROXY protocol metadata](references/stream-mail-and-protocols.md#proxy-protocol-and-tlvs), and [mail authentication](references/stream-mail-and-protocols.md#mail-authentication-and-smtp-forwarding)
- [Predicate locations and subrequests](references/core-http-and-runtime.md#routing-redirects-and-subrequests), [header and trailer inheritance](references/core-http-and-runtime.md#header-and-trailer-inheritance), and the [Control API](references/core-http-and-runtime.md#control-api-and-worker-lifecycle)
- NGINX Plus [OIDC and ACME](references/nginx-plus-operations.md#authentication-and-tls) and [upstream health checks](references/nginx-plus-operations.md#upstream-routing-affinity-and-health-checks)
