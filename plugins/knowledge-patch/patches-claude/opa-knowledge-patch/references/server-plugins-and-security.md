# Server, Plugins, and Security

Source-batch attributions accompany the guidance; explicit release numbers retain their stated scope.

## API authorization, routing, and HTTP handling

### Data API path injection fix

*Source batch: 1.4.0.*

OPA 1.4.0 fixes CVE-2025-46569 in the standalone server. Upgrade older servers if untrusted callers can reach the API and authorization permits requests without exact `input.path` matching, or if a client service passes unsanitized third-party text into Data API request paths.

### Data API paths in authorization policies

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.21.2 and 1.22.0 resolve encoded request paths consistently in the Data API handler and in the path supplied to basic authorization policies. Recheck custom path-based authorization rules when upgrading.

### Gzip handling in server mode

*Source batch: 1.12.0.*

OPA 1.11.1 fixes a server-side gzip memory-exhaustion issue that occurs before token authentication and policy authorization. On affected servers, requiring mutual TLS on every endpoint blocks unauthenticated access before request decoding.

### Compile and Query request bodies in server authorization

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

In OPA 1.22.0, server authorization policies can inspect the request body for the Compile and Query APIs. The compiler applies the authorization schema check to the authorization package.

### Standard Go server routing

*Source batch: 1.6.0.*

The OPA server now routes requests with `net/http.ServeMux`. Go integrations that use `gorilla/mux` APIs to interact with OPA's router directly need to adapt to the standard multiplexer.

### HTTP request header timeout

*Source batch: 1.19.0.*

All OPA HTTP servers use a 32-second `ReadHeaderTimeout` for reading request headers.

### Response gzip buffering

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

When `server.encoding.gzip` is enabled in OPA 1.21.0, response compression buffers at most the configured `min_length`, with a 512-byte floor, before streaming the remainder.

## Outbound authentication, TLS, and request headers

### Bearer authentication on redirects

*Source batch: 1.2.0.*

The REST bearer authentication plugin skips adding the `Authorization` header to requests made in response to redirects.

### AWS SSO credentials for REST services

*Source batch: 1.5.0.*

OPA's REST client can use the AWS SSO credentials provider for AWS-authenticated service requests.

### Azure Key Vault signing for client assertions

*Source batch: 1.5.0.*

OPA's REST client can sign client assertions through Azure Key Vault, so the signing key can stay in Key Vault.

### Per-request work in custom HTTP authentication plugins

*Source batch: 1.15.0.*

OPA caches the result of `HTTPAuthPlugin.NewClient()` once per REST client instance. Move per-request authentication and side effects such as request counting to `Prepare()`.

### TLS client certificate reload interval

*Source batch: 1.15.0.*

Use `cert_reread_interval_seconds` in the REST client certificate configuration to control how often OPA rereads the certificate and key. By default, OPA rereads them on every request.

### Server TLS policy for outbound REST connections

*Source batch: 1.15.0.*

REST TLS configurations inherit the minimum TLS version and cipher suites configured for the OPA server.

### Web identity credentials for AWS Assume Role

*Source batch: 1.15.0.*

The REST client's AWS signing configuration accepts service-account web identity credentials as the source credentials for Assume Role.

### Outbound User-Agent format

*Source batch: 1.18.0.*

OPA now sends `Open-Policy-Agent/<version> (<os>, <arch>)` as its default `User-Agent` for bundles, discovery, decision logs, status, `http.send`, and AWS KMS/ECR. Update log filters and WAF rules that match the old `Open Policy Agent/` prefix.

## Configuration and runtime resources

### Unknown configuration options

*Source batch: 1.19.0.*

OPA logs startup warnings for unrecognized options in validated configuration sections and continues startup. Go callers using `config.ParseConfig` can read the same messages from `Config.Warnings`.

### Environment substitution in configuration and discovery

*Source batch: 1.9.0.*

OPA 1.7.0 preserves unresolved environment substitutions and applies substitution to discovery configuration after policy evaluation. Starting in 1.8.0, a variable explicitly set to an empty string is treated as set.

### Apply server configuration changes

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

When OPA 1.22.0 reloads a changed configuration file, it restarts the serving routine to apply the updated configuration.

### Automatic container resource limits

*Source batch: 1.18.0.*

OPA again sets `GOMAXPROCS` from container CPU limits and now sets `GOMEMLIMIT` from container memory limits.

### Release checks without telemetry

*Source batch: 1.9.0.*

Starting in 1.7.0, OPA fetches the latest release version without sending telemetry data as part of the check.

## Discovery, bundle downloads, and plugin lifecycle

### Bundle polling interval validation

*Source batch: 1.12.0.*

OPA 1.12.0 validates configured bundle polling intervals to prevent accidental polling at nanosecond intervals.

### Discovery polling after configuration changes

*Source batch: 1.12.0.*

OPA 1.12.3 fixes reconfiguration of `discovery.polling.min_delay_seconds` and `discovery.polling.max_delay_seconds`, which could otherwise delay discovery updates far beyond the configured interval.

### OCI bundles behind an image index

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

The OPA 1.21.0 OCI downloader can resolve bundles referenced through an OCI image index.

### Conditional requests for superseded bundles

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 can optionally include superseded bundle ETags in the download request's `If-None-Match` header.

### Status plugin shutdown timeout

*Source batch: 1.5.0.*

The status plugin now honors the graceful shutdown timeout when OPA shuts down.

### Plugin manager deadlock during configuration

*Source batch: 1.15.0.*

OPA 1.14.1 and 1.15.0 fix an intermittent plugin manager deadlock during `opa.configure`.

### Plugin shutdown hang

*Source batch: 1.17.0.*

OPA 1.16.1 fixes a plugin manager regression that could hang the service during shutdown.

### Plugin HTTP routes and middleware

*Source batch: 1.9.0.*

Embedded servers can register plugin handlers by name and path in 1.7.0. Plugins can also supply middleware for OPA's HTTP handlers.

## Server UI, sockets, and memory usage

### URL prefixes and the server query form

*Source batch: 1.6.0.*

When OPA is served under a URL prefix, its embedded web UI now sends queries to the prefixed URL.

*Source batch: 1.17.0.*

OPA 1.16.0 removes the query form from the server's HTML index page. Use the Data API to query decisions over HTTP.

### HTTP/2 and abstract Unix domain sockets

*Source batch: 1.15.0.*

Starting in OPA 1.14.0, `opa run --h2c` supports serving HTTP/2 over a Unix domain socket.

*Source batch: 1.17.0.*

Starting in OPA 1.16.0, the server skips `chmod` for abstract Unix domain sockets.

### Server memory leak fixed in 1.18.1

*Source batch: 1.18.0.*

OPA 1.18.1 fixes a memory leak introduced in 1.17.0. Upgrade if an OPA server shows excess memory usage.
