# Observability, CLI, builds, and extensions

## Metrics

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

### Metrics for catch-all hosts
Version boundary: unversioned, documented as of 2026-12-20

With `per_host` enabled, HTTP servers group unconfigured hosts under `_other` by default, while HTTPS servers observe those hosts individually. For per-host labels on every HTTP host, set both `per_host` and `observe_catchall_hosts` in the global `metrics` block if potentially unbounded cardinality is acceptable.

Source: <https://caddyserver.com/docs/caddyfile/options#metrics>

### Pushing metrics with OTLP
Version boundary: Added in 2.11.3

Caddy can push metrics through the OpenTelemetry Protocol (OTLP).

Source: <https://github.com/caddyserver/caddy/releases>

## Logging and log filters

### Default logger filters
Version boundary: Changed in 2.10.1

The default logger now honors configured `include` and `exclude` namespace filters.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Logger namespace inclusion
Version boundary: Changed in 2.11.8

A logger's `include` entry for a parent namespace now includes its child modules.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Blocks on `log_skip`
Version boundary: Changed in 2.10.1

The Caddyfile adapter rejects a block attached to `log_skip`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Request and response bodies in access logs
Version boundary: Added in 2.11.1

Use `log_append response_body {http.response.body}` on a site with access logging enabled to include the response body. The new `{http.request.body_base64}` placeholder represents the request body in Base64, and `log_append` has an early evaluation option.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Access log levels per request
Version boundary: Added in 2.11.8

On a site with access logging enabled, `log_level /healthz DEBUG` sets the access log level to `DEBUG` for requests to `/healthz`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### RFC 3339 time placeholder
Version boundary: Added in 2.11.8

`{time.now.rfc3339}` expands to the current time in RFC 3339 format.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Journald log encoding
Version boundary: Added in 2.11.3

The journald encoder can wrap another log encoder. When wrapping JSON, it preserves the `ts` timestamp field.

Source: <https://github.com/caddyserver/caddy/releases>

### Log sampling intervals
Version boundary: Changed in 2.11.3

The Caddyfile accepts duration strings such as `1s` for the log sampling interval.

Source: <https://github.com/caddyserver/caddy/releases>

### Hashing query values in logs
Version boundary: Changed in 2.11.6

The `query` log filter can hash query parameter values in logged URLs.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Filtering Set-Cookie response headers in logs
Version boundary: Added in 2.11.6

The `set_cookie` log filter handles `Set-Cookie` response header values in log output.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

## Log rotation and file permissions

See also [compression for rotated logs](../SKILL.md#compression-for-rotated-logs).

### Time-based log rotation
Version boundary: Added in 2.11.1

File logs can rotate on a time schedule as well as by file size.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### File log rotation intervals in days
Version boundary: Changed in 2.11.6

The `roll_interval` setting accepts the day suffix `d`, as in `roll_interval 7d`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Log directory and rotated file permissions
Version boundary: Changed in 2.11.2

File log output can set directory permissions through `DirMode`. The configured `FileMode` now carries through log rotation.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Default directory permissions derived from log file mode
Version boundary: Changed in 2.11.8

When file log output uses `dir_mode from_file` and no file mode is configured, Caddy derives the directory permissions from the default log file mode.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## CLI and build requirements

### Formatting one config at a time
Version boundary: Changed in 2.9.0

`caddy fmt` rejects multiple file arguments and accepts a single path via `--config`, as in `caddy fmt --config ./Caddyfile`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Standard input for `caddy adapt`
Version boundary: Added in 2.10.1

`caddy adapt` can read configuration from standard input, so it can adapt a generated configuration directly from a pipeline.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Bcrypt cost in `caddy hash-password`
Version boundary: Added in 2.10.1

`caddy hash-password` accepts a cost parameter when generating a bcrypt password hash.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### Go build requirement
Version boundary: Changed in 2.10.0

Caddy moved to Go 1.24 and switched to supporting only the latest Go minor release.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### DNS provider build compatibility
Version boundary: Changed in 2.10.0

Caddy builds that include a DNS provider module require a provider version compatible with the libdns 1.0 beta APIs.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Go 1.25 for builds
Version boundary: Changed in 2.10.1

Building Caddy 2.10.1 requires Go 1.25.0 or newer.

Source: <https://github.com/caddyserver/caddy/releases>

### Go build and release targets
Version boundary: Changed in 2.11.1

The first published stable 2.11 release is 2.11.1. Custom builds moved to Go 1.26, and the release dropped the `windows/arm` build target.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### CLI names for custom builds
Version boundary: Added in 2.11.2

Custom builds can use `CustomBinaryName` and `CustomLongDescription` to set the CLI's binary name and long description.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Go minimum for plugin dependencies
Version boundary: Changed in 2.11.6

Updating a plugin's Caddy dependency to 2.11.6 requires Go 1.26. The release notes direct maintainers to update that dependency only when an exported API the plugin uses changes.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Go version for release binaries
Version boundary: Changed in 2.11.8

Release binaries are built with Go 1.27. Go 1.26 remains the minimum for building Caddy.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## Plugin APIs and events

### App lookup after failed provisioning
Version boundary: Changed in 2.10.1

If an app fails to provision or validate, subsequent calls to `Context.App` or `Context.AppIfConfigured` report the failure.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.1>

### State inherited by nested Caddyfile directives
Version boundary: Added in 2.11.3

Caddyfile directive parsers can use `Helper.BlockState` to pass state down to directives in nested blocks.

Source: <https://github.com/caddyserver/caddy/releases>

### Named-route context for Caddyfile plugins
Version boundary: Added in 2.11.9

A directive parser that receives `h httpcaddyfile.Helper` can call `h.IsNamedRoute()` to check whether the directive is inside a named route.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.9>

### Event handlers
Version boundary: unversioned, documented as of 2026-12-20

In the global `events` block, `on` binds a named event to a handler module. The third-party `exec` handler can pass event data to a script through placeholders.

```caddyfile
{
    events {
        on cert_obtained exec ./my-script.sh {event.data.certificate_path}
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#on>

## 2.11.0-beta.2

### JSON module inventory
Version boundary: Added in 2.11.0-beta.2

Run `caddy list-modules --json` to get the installed module inventory as JSON.

Source: <https://github.com/caddyserver/caddy/releases>

### Tracing span attributes
Version boundary: Added in 2.11.0-beta.2

Caddy's tracing module can add configured attributes to spans.

Source: <https://github.com/caddyserver/caddy/releases>

### Windows service notifications
Version boundary: Added in 2.11.0-beta.2

Caddy reports status and errors when running as a Windows service.

Source: <https://github.com/caddyserver/caddy/releases>
