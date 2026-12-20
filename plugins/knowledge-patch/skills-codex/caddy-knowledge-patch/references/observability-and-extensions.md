# Observability, CLI, builds, and extensions

Release-note attributions: October release notes: `2026-10-caddyserver-caddy-release-notes`; November release notes: `2026-11-caddyserver-caddy-release-notes`.

## Log output, permissions, rotation, and sampling

### Log file modes and sampling (2.9.0)

Use `mode 0640` under `output file` to set the permissions of the log file, including an existing file. The global `log` block accepts a `sampling` block with `interval`, `first`, and `thereafter` to control how often repeated entries are kept.

### Log directory and rotation permissions (2.11.2)

File log outputs can set directory permissions through `DirMode`. Rotated log files retain the configured file mode.

### Time-based log rotation (2.11.1)

File log outputs can rotate on a time schedule as well as by file size.

### Log rotation compression (2.11.2)

File log outputs can compress rotated logs with Zstandard. Use `roll_compression` in place of the deprecated `roll_gzip` option.

```caddyfile
log {
    output file /var/log/caddy/access.log {
        roll_compression zstd
    }
}
```

### Log rotation intervals in days (October release notes)

File log outputs now accept day durations, such as `roll_interval 7d`.

### Log sampling durations in 2.11.3

The Caddyfile accepts duration strings as the sampling `interval`.

```caddyfile
{
    log {
        sampling {
            interval 2s
            first 10
            thereafter 50
        }
    }
}
```

### Journald log encoding in 2.11.3

The `journald` encoder wraps another log encoder for journald. A wrapped JSON encoder preserves the `ts` timestamp field.

## Access log values, filters, and levels

### Request and response body logging (2.11.1)

`log_append` can record `{http.response.body}` and the request body, including `{http.request.body_base64}` for binary input. Its `early` option evaluates the value before downstream handlers run.

```caddyfile
:8080 {
    log
    log_append response_body {http.response.body}
    respond "OK"
}
```

### Access log levels by request (November release notes)

Use `log_level` with a request matcher to set the access log entry's level.

```caddyfile
@healthchecks path /healthz
log_level @healthchecks DEBUG
```

### Log filtering for cookies and queries (October release notes)

Use the `set_cookie` log filter for response `Set-Cookie` fields. The `query` filter can now hash selected query parameter values.

### Request failures in logs (October release notes)

Reverse-proxy access logs record 499 when a client disconnects. Access logs also surface write timeout errors, and recovered handler panics are logged at ERROR level.

### Blocks on `log_skip` (2.10.1)

Caddyfile adaptation rejects blocks attached to `log_skip`. Use a matcher argument such as `log_skip /healthz`.

### Default logger filters (2.10.1)

The default logger now applies its configured `include` and `exclude` filters.

### Logger namespace inclusion (November release notes)

A log `include` entry for a parent namespace now includes its child modules. Site logger selection also matches the request host case-insensitively.

## Metrics

### Global and per-host metrics (2.9.0)

Put `metrics` in the global options block, outside `servers`. Enable `per_host` inside the metrics block to add hostname labels. The active configuration determines the exported HTTP metrics, and the registry gains Go runtime and process collectors.

### Catch-all host metrics (2.11.1)

With per-host metrics enabled, `observe_catchall_hosts` opts in to tracking individual host labels for catch-all traffic.

### Pushing metrics in 2.11.3

Caddy can push metrics to an OpenTelemetry collector using OTLP.

## Tracing and QUIC diagnostics

### Tracing span IDs (2.9.0)

With tracing enabled, access logs include `spanID` and Caddyfile handlers can use `{http.vars.span_id}` to read the current span ID.

### Tracing configuration (2.11.1)

The tracing module accepts custom span attributes. OpenTelemetry's `OTEL_TRACES_EXPORTER` environment variable selects the span exporter.

### HTTP handler tracing

Set `trace` in a `servers` block to log each invoked HTTP handler at `DEBUG` level. Enable that level with the global `debug` option, and account for handler configuration appearing in the logs.

### QUIC diagnostics (2.9.0)

Set `QLOGDIR` to a writable directory in the Caddy process environment to collect QUIC qlog traces.

## CLI configuration input and module inventory

### CLI input changes (2.9.0)

`caddy add-package` accepts a version suffix in `<module>@<version>`. `caddy fmt --config ./Caddyfile` selects a single file, and passing multiple positional config paths now fails.

### Standard input for adaptation in 2.10.1

`caddy adapt` can read configuration from standard input.

### Bcrypt cost in 2.10.1

`caddy hash-password` accepts a cost parameter when generating a bcrypt hash.

### Module inventory as JSON (2.11.1)

Use `caddy list-modules --json` to read the installed module inventory in scripts.

### Custom CLI branding (2.11.2)

Custom builds can set `caddycmd.CustomBinaryName` and `caddycmd.CustomLongDescription` to change the binary name and long help description displayed by the CLI.

## Build requirements and extension APIs

### Go build requirement (2.10.0)

The supported build toolchain moves to the latest Go minor release. Build 2.10.0 with Go 1.24 and 2.10.1 with Go 1.25.0 or newer.

### Stable release and build targets (2.11.1)

2.11.1 is the first stable 2.11 release. Custom builds use Go 1.26, and the release drops the 32-bit Windows ARM target (`windows/arm`).

### Go minimum for plugin dependencies (October release notes)

Go 1.26 is the minimum for builds using the 2.11.6 Caddy module, including plugins that update their Caddy dependency. The release guidance for plugin maintainers is to update the dependency when an exported API the plugin uses changes.

### Go version in release binaries (November release notes)

Official 2.11.8 binaries are built with Go 1.27.

### DNS provider compatibility (2.10.0)

Custom builds need DNS provider modules updated for the libdns 1.0 beta APIs. Upgrade the provider along with Caddy when rebuilding.

### Event API migration (2.10.0)

The `Event` type moved into the core package. Extensions that use the event type should reference `caddy.Event`.

### App lookup after failed provisioning (2.10.1)

Repeated calls to `Context.App` and `Context.AppIfConfigured` continue to return the error when the app fails provisioning or validation.

### Caddyfile block state in 2.11.3

Directive plugins can use `httpcaddyfile.Helper.BlockState` to pass state from enclosing Caddyfile blocks to nested directives.

### Certificate event hooks

In the global `events` block, `on cert_obtained exec ./reload.sh {event.data.certificate_path}` passes the certificate path to a script through the `exec` event-handler plugin.
