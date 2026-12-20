---
name: caddy-knowledge-patch
description: "Caddy"
---

# Caddy knowledge patch

Check each rule's version boundary against the deployed or target release.

## References

- [Automatic HTTPS and ECH](references/automatic-https-and-ech.md)
- [HTTP and Caddyfile](references/http-and-caddyfile.md)
- [Observability, CLI, builds, and extensions](references/observability-and-extensions.md)
- [Reverse proxy](references/reverse-proxy.md)
- [Server operations](references/server-operations.md)
- [TLS and PKI](references/tls-and-pki.md)

## Breaking changes and deprecations

- [Removed TLS automation rate-limit fields](references/automatic-https-and-ech.md#tls-automation-rate-limit-fields) and [wildcard certificate selection](references/automatic-https-and-ech.md#wildcard-certificate-selection)
- [Host header for HTTPS upstreams](references/reverse-proxy.md#host-header-for-https-upstreams) and [client authentication on specific hostnames](references/tls-and-pki.md#client-authentication-on-specific-hostnames)
- [Request header size](references/server-operations.md#request-header-size), [dotted and underscored request headers](references/server-operations.md#exceptions-for-dotted-and-underscored-request-headers), and [request-body and response idle deadlines](references/server-operations.md#request-body-and-response-idle-deadlines)
- [Configuration validation](references/http-and-caddyfile.md#route-ordering-and-configuration-validation) and [file candidates and PHP routing](references/http-and-caddyfile.md#file-candidates-and-php-routing)
- [Global and per-host metrics](references/observability-and-extensions.md#global-and-per-host-metrics), [compression for rotated logs](references/observability-and-extensions.md#compression-for-rotated-logs), and [Go and dependency requirements](references/observability-and-extensions.md#go-and-dependency-requirements)

## Common workflows

- Manage certificates and HTTPS redirects. [Certificate automation and wildcard selection](references/automatic-https-and-ech.md#certificate-automation-and-wildcard-selection), [ACME DNS providers and resolvers](references/automatic-https-and-ech.md#acme-dns-providers-and-resolvers), [HTTP-to-HTTPS redirects](references/automatic-https-and-ech.md#http-to-https-redirects), [Encrypted ClientHello](references/automatic-https-and-ech.md#encrypted-clienthello)
- Configure TLS client authentication. [Client certificate authentication](references/tls-and-pki.md#client-certificate-authentication), [CA trust pools](references/tls-and-pki.md#ca-trust-pools)
- Write Caddyfile routes and serve files. [Snippets and named routes](references/http-and-caddyfile.md#snippets-and-named-routes), [request matchers](references/http-and-caddyfile.md#request-matchers-and-host-validation), [static files and directory listings](references/http-and-caddyfile.md#static-files-and-directory-listings)
- Configure and monitor upstreams. [Upstream transport and headers](references/reverse-proxy.md#upstream-transport-and-headers), [health checks and upstream status](references/reverse-proxy.md#health-checks-and-upstream-status), [load balancing and retries](references/reverse-proxy.md#load-balancing-and-retries), [FastCGI transport](references/reverse-proxy.md#fastcgi-transport)
- Reload and drain servers. [Admin API and configuration reloads](references/server-operations.md#admin-api-and-configuration-reloads), [graceful shutdown](references/server-operations.md#graceful-shutdown-and-storage)
- Set up logging, metrics, and tracing. [Log configuration and access logs](references/observability-and-extensions.md#log-configuration-and-access-logs), [file log rotation](references/observability-and-extensions.md#file-log-rotation), [metrics and tracing](references/observability-and-extensions.md#metrics-and-tracing)
