# Server Runtime and Security

## Secure request paths and authorize API calls

### Data API path injection fix

*Source batch: `1.4.0`.*

OPA 1.4.0 fixes CVE-2025-46569 in the standalone server. Upgrade older servers if untrusted callers can reach the API and authorization permits requests without exact `input.path` matching, or if a client service passes unsanitized third-party text into Data API request paths.

### Data API paths in authorization policies

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.21.2 and 1.22.0 resolve encoded request paths consistently in the Data API handler and in the path supplied to basic authorization policies. Recheck custom path-based authorization rules when upgrading.

### Gzip handling in server mode

*Source batch: `1.12.0`.*

OPA 1.11.1 fixes a server-side gzip memory-exhaustion issue that occurs before token authentication and policy authorization. On affected servers, requiring mutual TLS on every endpoint blocks unauthenticated access before request decoding.

### Compile and Query request bodies in server authorization

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

In OPA 1.22.0, server authorization policies can inspect the request body for the Compile and Query APIs. The compiler applies the authorization schema check to the authorization package.

## Upload policies and return API metadata

### Rego version for REST policy uploads

*Source batch: `1.0.0`.*

The REST policy API parses uploaded modules using the runtime's configured Rego version. A server started with `--v0-compatible` accepts legacy Rego syntax on upload.

### Rule labels in Data and Query API responses

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

In OPA 1.21.0, pass `rule_labels=true` on GET or POST requests to the Data API (`/v1/data`) or Query API (`/v1/query`) to include the evaluated rules' merged metadata labels in the top-level `rule_labels` response field.

```sh
curl -H 'Content-Type: application/json' --data '{"input":{"role":"admin"}}'   'http://localhost:8181/v1/data/example/allow?rule_labels=true'
```

### Request and response metadata for custom built-ins

*Source batch: `1.17.0`.*

Starting in OPA 1.16.0, extra top-level Data API request fields reach Go built-ins through `BuiltinContext.RequestMetadata`, and built-ins can populate `BuiltinContext.ResponseMetadata` to add top-level response fields. The decision log records them under `custom.request_metadata` and `custom.response_metadata`, and response metadata is emitted only when populated. OPA 1.17.0 extends request and response metadata to the Compile API.

```sh
curl -H 'Content-Type: application/json' \
  --data '{"input":{"user":"alice"},"com.example.opa/metadata":{"tenant":"acme"}}' \
  http://localhost:8181/v1/data/example/allow
```

## Serve HTTP, sockets, and response compression

### Standard Go server routing

*Source batch: `1.6.0`.*

The OPA server now routes requests with `net/http.ServeMux`. Go integrations that use `gorilla/mux` APIs to interact with OPA's router directly need to adapt to the standard multiplexer.

### Embedded UI under a URL prefix

*Source batch: `1.6.0`.*

When OPA is served under a URL prefix, its embedded web UI now sends queries to the prefixed URL.

### Server index page query form

*Source batch: `1.17.0`.*

OPA 1.16.0 removes the query form from the server's HTML index page. Use the Data API to query decisions over HTTP.

### Cleartext HTTP/2 on Unix domain sockets

*Source batch: `1.15.0`.*

Starting in OPA 1.14.0, `opa run --h2c` supports serving HTTP/2 over a Unix domain socket.

### Abstract Unix domain sockets

*Source batch: `1.17.0`.*

Starting in OPA 1.16.0, the server skips `chmod` for abstract Unix domain sockets.

### HTTP request header timeout

*Source batch: `1.19.0`.*

All OPA HTTP servers use a 32-second `ReadHeaderTimeout` for reading request headers.

### Response gzip buffering

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

When `server.encoding.gzip` is enabled in OPA 1.21.0, response compression buffers at most the configured `min_length`, with a 512-byte floor, before streaming the remainder.

## Configure runtime behavior and access logging

### Unknown configuration options

*Source batch: `1.19.0`.*

OPA logs startup warnings for unrecognized options in validated configuration sections and continues startup. Go callers using `config.ParseConfig` can read the same messages from `Config.Warnings`.

### Apply server configuration changes

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

When OPA 1.22.0 reloads a changed configuration file, it restarts the serving routine to apply the updated configuration.

### Automatic container resource limits

*Source batch: `1.18.0`.*

OPA again sets `GOMAXPROCS` from container CPU limits and now sets `GOMEMLIMIT` from container memory limits.

### Server memory leak fixed in 1.18.1

*Source batch: `1.18.0`.*

OPA 1.18.1 fixes a memory leak introduced in 1.17.0. Upgrade if an OPA server shows excess memory usage.

### Release checks without telemetry

*Source batch: `1.9.0`.*

Starting in 1.7.0, OPA fetches the latest release version without sending telemetry data as part of the check.

### Diagnostic API access logs

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 logs diagnostic API access at `debug` level only.

### HTTP access-log level

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

In OPA 1.22.0, `--log-level-request` sets the level of the HTTP server's “Received request.” and “Sent response.” entries. It defaults to `info`. Set it to `debug` to hide these entries at the general `info` level.

```sh
opa run --server --log-level=info --log-level-request=debug
```

## Build and distribute OPA

### Minimum Go version for source builds

*Source batch: `1.0.0`.*

Building the OPA module requires Go 1.22 or later.

### Vendored Go dependencies

*Source batch: `1.12.0`.*

Starting in 1.10.0, the OPA source tree omits `vendor/`. Offline source builds need the Go module dependencies prepared separately.

### Builds with OCI disabled

*Source batch: `1.12.0`.*

OPA 1.12.0 fixes a build failure in the downloader when compiling with the `opa_no_oci` Go build tag.

### ARM64 release artifacts

*Source batch: `1.12.0`.*

Starting in 1.10.0, OPA ships dynamically linked ARM64 executables for Linux and macOS. The `openpolicyagent/opa:latest` image also supports ARM64.

### Custom build version metadata

*Source batch: `1.5.0`.*

The runtime preserves user-supplied `commit` and `timestamp` version metadata.

### Capabilities file included in 1.4.2

*Source batch: `1.4.0`.*

Use OPA 1.4.2 to obtain `capabilities/v1.4.1.json`, which was missing from the 1.4.1 release.

## Release toolchains and security rebuilds

### Go toolchains and security fixes

*Source batch: `1.0.0`.*

OPA 1.0.1 was built with Go 1.23.5 to address CVE-2024-45341 and CVE-2024-45336.

*Source batch: `1.4.0`.*

OPA 1.4.1 was built with Go 1.24.2 to address CVE-2025-22870 and CVE-2025-22871.

*Source batch: `1.9.0`.*

OPA 1.9.0 updates the release build toolchain to Go 1.25.1.

*Source batch: `1.12.0`.*

OPA 1.12.0 uses Go 1.25.5 for release builds.

*Source batch: `1.13.0`.*

OPA 1.13.0 release builds use Go 1.25.6. The 1.13.2 binaries and container images use Go 1.25.7, which fixes [GO-2026-4337](https://pkg.go.dev/vuln/GO-2026-4337).

*Source batch: `1.15.0`.*

OPA 1.14.0 uses Go 1.26.0 for release builds. OPA 1.14.1 and 1.15.0 use Go 1.26.1.

*Source batch: `1.17.0`.*

OPA 1.16.2 builds its binaries and images with Go 1.26.3 for standard-library security fixes. OPA 1.17.1 uses Go 1.26.4 to address GO-2026-5039 and GO-2026-5037 in code used by the HTTP handler and crypto built-ins.

*Source batch: `1.19.0`.*

OPA 1.19.0 release builds use Go 1.26.5, and the AST package supports Go 1.27 and `jsonv2`. Upgrade prebuilt binaries and images to 1.19.1 for Go 1.26.6 security fixes affecting the HTTP handler and cryptographic built-ins.

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.20.2 and 1.21.0 use Go 1.27.1 for release builds.

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 deprecates the `_static` binaries and builds release artifacts with Go 1.27.3. The 1.21.2 security rebuild uses Go 1.27.2 and `golang.org/x/net` 0.60.0.

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.22.4 updates the published binaries and container images with the Go HTTP/1 fix for CVE-2026-97054. For source builds, select a Go toolchain that carries the fix. OPA 1.23.0 release builds use Go 1.27.4.
