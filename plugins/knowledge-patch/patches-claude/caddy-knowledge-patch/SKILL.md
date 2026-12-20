---
name: caddy-knowledge-patch
description: Version-specific Caddy guidance for upgrades, Caddyfile and JSON configuration, and server operations.
---

# Caddy knowledge patch

Use this skill when upgrading Caddy or checking release-specific behavior for a configuration or operating task.

## References

- [Automatic HTTPS and ECH](references/automatic-https-and-ech.md)
- [HTTP and Caddyfile](references/http-and-caddyfile.md)
- [Observability, CLI, builds, and extensions](references/observability-and-extensions.md)
- [Reverse proxy](references/reverse-proxy.md)
- [Server operations](references/server-operations.md)
- [TLS and PKI](references/tls-and-pki.md)

## Breaking changes and deprecations

- [Removal of TLS automation rate-limit fields](references/tls-and-pki.md#tls-automation-rate-limit-fields) and [wildcard certificate selection](references/automatic-https-and-ech.md#wildcard-certificate-selection)
- [`roll_gzip` deprecation and compression for rotated logs](references/observability-and-extensions.md#compression-for-rotated-logs)
- [Reverse-proxy identity header](references/reverse-proxy.md#reverse-proxy-identity-header) and [Host header for HTTPS upstreams](references/reverse-proxy.md#host-header-for-https-upstreams)
- [Idle request-body reads and response writes](references/server-operations.md#idle-request-body-reads-and-response-writes), [request header size](references/server-operations.md#request-header-size), and [exceptions for dotted and underscored request headers](references/server-operations.md#exceptions-for-dotted-and-underscored-request-headers)
- [Client authentication on specific hostnames](references/tls-and-pki.md#client-authentication-on-specific-hostnames) and [conflicting client authentication policies](references/tls-and-pki.md#conflicting-client-authentication-policies)
- [Configuration validation](references/http-and-caddyfile.md#configuration-validation) and [build requirements and release targets](references/observability-and-extensions.md#build-requirements-and-release-targets)

## Common workflows

- [Manage certificates and wildcard names](references/automatic-https-and-ech.md#managed-names-and-wildcard-certificates), [configure ACME DNS](references/tls-and-pki.md#acme-dns-providers-and-resolvers), and [configure ECH](references/automatic-https-and-ech.md#encrypted-clienthello)
- [Reuse Caddyfile snippets and named routes](references/http-and-caddyfile.md#snippets-and-named-routes) and [configure file matching and directory indexes](references/http-and-caddyfile.md#file-matching-and-directory-indexes)
- [Configure upstream selection and health checks](references/reverse-proxy.md#upstream-selection-and-health-checks) and [retries](references/reverse-proxy.md#retries-and-dynamic-upstreams)
- [Configure access logging](references/observability-and-extensions.md#access-logging-and-logger-filters), [file log rotation](references/observability-and-extensions.md#file-log-rotation), and [metrics and tracing](references/observability-and-extensions.md#metrics-and-tracing)
- [Adapt configuration from standard input](references/observability-and-extensions.md#standard-input-for-caddy-adapt) and [reload configuration with SIGUSR1](references/server-operations.md#configuration-reload-with-sigusr1)
