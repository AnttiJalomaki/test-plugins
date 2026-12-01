# Observability, CLI, builds, and extensions

Source-batch footnotes preserve attribution; versions in the guidance identify specific behavior changes.

## Sampling, rotating, and setting permissions on logs

### Log file modes and sampling[^source-1]

Use `mode 0640` under `output file` to set the permissions of the log file, including an existing file. The global `log` block accepts a `sampling` block with `interval`, `first`, and `thereafter` to control how often repeated entries are kept.

### Log sampling durations in 2.11.3[^source-2]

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

### Time-based log rotation[^source-3]

File log outputs can rotate on a time schedule as well as by file size.

### Log rotation compression[^source-4]

File log outputs can compress rotated logs with Zstandard. Use `roll_compression` in place of the deprecated `roll_gzip` option.

```caddyfile
log {
    output file /var/log/caddy/access.log {
        roll_compression zstd
    }
}
```

### Log directory and rotation permissions[^source-4]

File log outputs can set directory permissions through `DirMode`. Rotated log files retain the configured file mode.

### Log rotation intervals in days[^source-5]

File log outputs now accept day durations, such as `roll_interval 7d`.

## Filtering and enriching access logs

### Default logger filters[^source-6]

The default logger now applies its configured `include` and `exclude` filters.

### Blocks on `log_skip`[^source-6]

Caddyfile adaptation rejects blocks attached to `log_skip`. Use a matcher argument such as `log_skip /healthz`.

### Log filtering for cookies and queries[^source-5]

Use the `set_cookie` log filter for response `Set-Cookie` fields. The `query` filter can now hash selected query parameter values.

### Logger namespace inclusion[^source-7]

A log `include` entry for a parent namespace now includes its child modules. Site logger selection also matches the request host case-insensitively.

### Access log levels by request[^source-7]

Use `log_level` with a request matcher to set the access log entry's level.

```caddyfile
@healthchecks path /healthz
log_level @healthchecks DEBUG
```

### Request and response body logging[^source-3]

`log_append` can record `{http.response.body}` and the request body, including `{http.request.body_base64}` for binary input. Its `early` option evaluates the value before downstream handlers run.

```caddyfile
:8080 {
    log
    log_append response_body {http.response.body}
    respond "OK"
}
```

### Request failures in logs[^source-5]

Reverse-proxy access logs record 499 when a client disconnects. Access logs also surface write timeout errors, and recovered handler panics are logged at ERROR level.

### Journald log encoding in 2.11.3[^source-2]

The `journald` encoder wraps another log encoder for journald. A wrapped JSON encoder preserves the `ts` timestamp field.

## Collecting and exporting metrics

### Global and per-host metrics[^source-1]

Put `metrics` in the global options block, outside `servers`. Enable `per_host` inside the metrics block to add hostname labels. The active configuration determines the exported HTTP metrics, and the registry gains Go runtime and process collectors.

### Catch-all host metrics[^source-3]

With per-host metrics enabled, `observe_catchall_hosts` opts in to tracking individual host labels for catch-all traffic.

### Pushing metrics in 2.11.3[^source-2]

Caddy can push metrics to an OpenTelemetry collector using OTLP.

## Tracing requests and diagnosing QUIC

### Tracing span IDs[^source-1]

With tracing enabled, access logs include `spanID` and Caddyfile handlers can use `{http.vars.span_id}` to read the current span ID.

### Tracing configuration[^source-3]

The tracing module accepts custom span attributes. OpenTelemetry's `OTEL_TRACES_EXPORTER` environment variable selects the span exporter.

### HTTP handler tracing[^source-8]

Set `trace` in a `servers` block to log each invoked HTTP handler at `DEBUG` level. Enable that level with the global `debug` option, and account for handler configuration appearing in the logs.

### QUIC diagnostics[^source-1]

Set `QLOGDIR` to a writable directory in the Caddy process environment to collect QUIC qlog traces.

## Using the CLI

### CLI input changes[^source-1]

`caddy add-package` accepts a version suffix in `<module>@<version>`. `caddy fmt --config ./Caddyfile` selects a single file, and passing multiple positional config paths now fails.

### Standard input for adaptation in 2.10.1[^source-9]

`caddy adapt` can read configuration from standard input.

### Bcrypt cost in 2.10.1[^source-9]

`caddy hash-password` accepts a cost parameter when generating a bcrypt hash.

### Module inventory as JSON[^source-3]

Use `caddy list-modules --json` to read the installed module inventory in scripts.

### Runtime memory limit[^source-9]

`caddy run` sets Go's `GOMEMLIMIT` automatically.

## Building Caddy and extending its APIs

### Go build requirement[^source-9]

The supported build toolchain moves to the latest Go minor release. Build 2.10.0 with Go 1.24 and 2.10.1 with Go 1.25.0 or newer.

### DNS provider compatibility[^source-9]

Custom builds need DNS provider modules updated for the libdns 1.0 beta APIs. Upgrade the provider along with Caddy when rebuilding.

### Stable release and build targets[^source-3]

2.11.1 is the first stable 2.11 release. Custom builds use Go 1.26, and the release drops the 32-bit Windows ARM target (`windows/arm`).

### Go minimum for plugin dependencies[^source-5]

Go 1.26 is the minimum for builds using the 2.11.6 Caddy module, including plugins that update their Caddy dependency. The release guidance for plugin maintainers is to update the dependency when an exported API the plugin uses changes.

### Go version in release binaries[^source-7]

Official 2.11.8 binaries are built with Go 1.27.

### Event API migration[^source-9]

The `Event` type moved into the core package. Extensions that use the event type should reference `caddy.Event`.

### App lookup after failed provisioning[^source-6]

Repeated calls to `Context.App` and `Context.AppIfConfigured` continue to return the error when the app fails provisioning or validation.

### Custom CLI branding[^source-4]

Custom builds can set `caddycmd.CustomBinaryName` and `caddycmd.CustomLongDescription` to change the binary name and long help description displayed by the CLI.

### Caddyfile block state in 2.11.3[^source-2]

Directive plugins can use `httpcaddyfile.Helper.BlockState` to pass state from enclosing Caddyfile blocks to nested directives.

### Certificate event hooks[^source-8]

In the global `events` block, `on cert_obtained exec ./reload.sh {event.data.certificate_path}` passes the certificate path to a script through the `exec` event-handler plugin.

---

[^source-1]: Source batch: `2.9.0`.
[^source-2]: Source batch: `releases`.
[^source-3]: Source batch: `2.11.1`.
[^source-4]: Source batch: `2.11.2`.
[^source-5]: Source batch: `2026-10-caddyserver-caddy-release-notes`.
[^source-6]: Source batch: `2.10.1`.
[^source-7]: Source batch: `2026-11-caddyserver-caddy-release-notes`.
[^source-8]: Source batch: `global-and-tls-options`.
[^source-9]: Source batch: `2.10.0`.
