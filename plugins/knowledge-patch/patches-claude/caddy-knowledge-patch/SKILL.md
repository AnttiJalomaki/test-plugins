---
name: caddy-knowledge-patch
description: Use when configuring, upgrading, or troubleshooting Caddy with Caddyfile or JSON. Covers version-specific changes and documented configuration behavior.
---

# Caddy knowledge patch

## Reference index

- [Automatic HTTPS and ECH](references/automatic-https-and-ech.md)
- [HTTP and Caddyfile](references/http-and-caddyfile.md)
- [Observability, CLI, builds, and extensions](references/observability-and-extensions.md)
- [Reverse proxy](references/reverse-proxy.md)
- [Server operations](references/server-operations.md)
- [TLS and PKI](references/tls-and-pki.md)

## Breaking changes and deprecations

### TLS automation rate-limit fields
Version boundary: Removed in 2.9.0

The deprecated `rate_limit` and `burst` configuration fields have been removed from TLS automation.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Wildcard certificate preference
Version boundary: Added in 2.9.0

Set `auto_https prefer_wildcard` in the global options block to prefer a configured wildcard certificate for a covered hostname.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Wildcard certificate selection
Version boundary: Changed in 2.10.0

Caddy now uses configured wildcard certificates for covered subdomains by default. To obtain an individual certificate, set `force_automate` in the site's `tls` block. The experimental `auto_https prefer_wildcard` option was removed.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Host header for HTTPS upstreams
Version boundary: Changed in 2.11.1

The reverse proxy now sets the outgoing `Host` header to `{upstream_hostport}` by default for HTTPS upstreams. For example, `reverse_proxy https://backend.example.net` sends the upstream hostname in `Host` automatically.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Compression for rotated logs
Version boundary: Changed in 2.11.2

Use `roll_compression zstd` in a file log output block to compress rotated logs with Zstandard. The `roll_gzip` option is deprecated and will be removed in a future release. Use `roll_compression` instead.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

## Common workflows

- Manage certificates and redirects using the [certificate automation and redirects guidance](references/automatic-https-and-ech.md#certificate-names-and-http-redirects), [ACME DNS provider and challenge guidance](references/automatic-https-and-ech.md#acme-dns-providers-and-challenges), and [ECH guidance](references/automatic-https-and-ech.md#encrypted-clienthello).
- Configure mutual TLS using the [client certificate authentication guidance](references/tls-and-pki.md#client-certificate-authentication).
- Configure upstreams using the [transport settings](references/reverse-proxy.md#upstream-transport), [health checks and upstream status](references/reverse-proxy.md#health-checks-and-upstream-status), and [load balancing and retries](references/reverse-proxy.md#load-balancing-and-retries) guidance.
- Review [request header handling](references/server-operations.md#request-header-names-size-and-host-validation) and [timeout behavior](references/server-operations.md#timeouts-and-tcp-keepalive) when upgrading an HTTP server.
- Adapt configuration and serve files using the [CLI](references/observability-and-extensions.md#cli-and-build-requirements), [Caddyfile validation](references/http-and-caddyfile.md#caddyfile-validation), and [file serving](references/http-and-caddyfile.md#file-serving-and-directory-listings) guidance.
- Reload and monitor Caddy using the [admin API and reload guidance](references/server-operations.md#admin-api-and-configuration-reloads), [metrics](references/observability-and-extensions.md#metrics), and [logging guidance](references/observability-and-extensions.md#logging-and-log-filters).
