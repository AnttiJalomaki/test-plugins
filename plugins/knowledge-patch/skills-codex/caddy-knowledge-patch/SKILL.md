---
name: caddy-knowledge-patch
description: "Caddy"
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

### Request header size
Version boundary: Changed in 2.11.6

The default request header limit is now 16 KiB, down from Go's 1 MB default. Requests above the limit receive HTTP 431. Use the `max_header_size` server option to raise it.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Exceptions for dotted and underscored request headers
Version boundary: Changed in 2.11.6

Caddy now drops request headers with dots in their names by default. Use `expected_dot_headers` and `expected_underscore_headers` to keep specific field names.

```caddyfile
{
    servers {
        expected_dot_headers X.App-Trace
        expected_underscore_headers X_Legacy_ID
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Server-wide allowance for underscored request headers
Version boundary: Changed in 2.11.6

The `allow_underscore_in_headers` server option is available again. Enable it to allow underscores in request header names across the server.

```caddyfile
{
    servers {
        allow_underscore_in_headers
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Global and per-host metrics
Version boundary: Changed in 2.9.0

The Caddyfile `metrics` option now belongs directly in the global options block. Metrics are scoped to the active configuration, and host labels are opt-in.

```caddyfile
{
    metrics {
        per_host
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Compression for rotated logs
Version boundary: Changed in 2.11.2

Use `roll_compression zstd` in a file log output block to compress rotated logs with Zstandard. The `roll_gzip` option is deprecated and will be removed in a future release. Use `roll_compression` instead.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

## Common workflows

- Manage certificates with [certificate automation](references/automatic-https-and-ech.md#certificate-automation), [ACME providers and challenges](references/automatic-https-and-ech.md#acme-providers-and-challenges), and [Encrypted ClientHello](references/automatic-https-and-ech.md#encrypted-clienthello).
- Configure [client certificate authentication](references/tls-and-pki.md#client-certificate-authentication) and [trust pools](references/tls-and-pki.md#trust-pools-and-internal-pki).
- Compose HTTP routes with [snippets and named routes](references/http-and-caddyfile.md#snippets-and-named-routes), [request matchers](references/http-and-caddyfile.md#request-matching-and-route-order), and [file handlers](references/http-and-caddyfile.md#files-and-directory-listings).
- Configure proxy [health checks](references/reverse-proxy.md#health-checks-and-upstream-status), [load balancing and retries](references/reverse-proxy.md#load-balancing-and-retries), and [PHP and FastCGI](references/reverse-proxy.md#php-and-fastcgi).
- Configure [listeners and forwarded addresses](references/server-operations.md#listeners-and-forwarded-addresses) and manage [reloads and shutdown](references/server-operations.md#startup-reloads-and-shutdown).
- Review [timeouts and TCP keepalive](references/server-operations.md#timeouts-and-tcp-keepalive), [configuration validation](references/server-operations.md#admin-api-and-configuration-validation), and [Go build requirements](references/observability-and-extensions.md#build-requirements-and-targets) when upgrading.
- Set up [access logs](references/observability-and-extensions.md#access-logs-and-filtering), [file log rotation](references/observability-and-extensions.md#file-log-output-and-rotation), and [metrics and tracing](references/observability-and-extensions.md#metrics-and-tracing).
