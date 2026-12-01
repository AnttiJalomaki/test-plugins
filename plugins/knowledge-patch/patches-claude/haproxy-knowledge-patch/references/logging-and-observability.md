# Logging and Observability

## Access logs and diagnostic samples

### Transaction-stage and per-action log profiles (3.1.0; 3.4.0)

**3.1.0:** Assign a log profile to a log destination to choose formats for `accept`, `request`, `connect`, `response`, `close`, `error`, or `any`. Use the `do-log` action to emit a log entry during rule processing.

**3.4.0:** Use `do-log profile <name>` to select a `log-profile` for an individual rule.

```haproxy
log-profile health_log
    on http-req format "%[path]"

frontend site
    mode http
    bind :80
    log 127.0.0.1 local0
    http-request do-log profile health_log if { path /health }
    http-request return status 200 if { path /health }
```

### Conditional diagnostic samples (3.1.0)

The `when(condition)` converter returns its input when the condition is true and produces no sample otherwise. Apply it to `bs.debug_str` or `fs.debug_str` to include internal diagnostics only in selected log entries.

### Interrupted-operation diagnostics (3.1.0)

Use the `last_entity` and `waiting_entity` fetches to identify the last evaluated rule or the operation interrupted by a timeout or error, such as a Lua call or a wait for a complete body.

### Termination events and their decoder (3.2.0; 3.2)

**3.2.0:** Use `log-format "$HAPROXY_HTTP_LOG_FMT %[term_events]"` to log the comma-separated termination events for a request. Decode the event values with the bundled `term_events` utility.

**3.2:** Build the decoder in the HAProxy source tree and pass it the brace-delimited value from the log as one argument.

```sh
make dev/term_events/term_events
dev/term_events/term_events '{,,e1,S1s1,,,F7}'
```

### Dates for failures before stream creation (3.2.0)

`accept_date` and `request_date` fall back to the session date when their own values are unavailable, such as when logging a TLS handshake error before stream creation.

### HTTP/2 error log scope (3.4.0)

Set `tune.h2.log-errors` in `global` to log stream errors (the default), restrict logging to connection errors, or disable HTTP/2 error logging.

### TLS key log formats (3.4)

Use `log-format "$HAPROXY_KEYLOG_FC_LOG_FMT"` for frontend TLS key logging or `log-format "$HAPROXY_KEYLOG_BC_LOG_FMT"` for backend TLS key logging.

### JSON, CBOR and UTF-8 log formatting (2026-09-haproxy-release-notes)

**2026-09-haproxy-release-notes:** The `+json` log-format option now escapes the full range of non-printable bytes.

**2026-09-haproxy-release-notes:** The `+cbor` log-format option passes the original logged bytes through, including control characters.

**2026-09-haproxy-release-notes:** HAProxy 3.4.6 adds the `+utf8` log-format option to preserve valid UTF-8 sequences.

```haproxy
log-format "%{+json,+utf8}r"
```

## Log forwarding and event rings

### Syslog parsing and framing (3.2.0-update-2)

In `log-forward`, `option dont-parse-log` skips syslog parsing. Set `format raw` on the `log` destination to preserve the original message. For TCP streams, `option assume-rfc6587-ntf` forces non-transparent framing even when a frame lacks the leading `<`.

```haproxy
log-forward syslog
    bind :1514
    option dont-parse-log
    option assume-rfc6587-ntf
    log 127.0.0.1:5514 format raw local0
```

### Syslog hostname policy (3.2.0-update-2)

Use `option host replace` in `log-forward` to write the sender's source IP to the syslog `HOSTNAME` field. The directive also accepts `fill`, `keep`, and `append`.

### Event ring delimiters and sanitization (3.2.0-update-2; 2026-09-haproxy-release-notes)

**3.2.0-update-2:** Pass `-0` to `show events` to delimit ring events with NUL bytes, allowing consumers to read multiline events as single records.

**2026-09-haproxy-release-notes:** Pass `-s` to the Runtime API command to sanitize event ring output.

```text
show events -s
```

### Log ring servers on UNIX sockets (2026-09-haproxy-release-notes)

In 3.4.6, a `server` in a `ring` section can target a UNIX socket.

```haproxy
ring application_logs
    server collector /run/log-collector.sock
```

### Reconnection after long-lived log sessions (2026-09-haproxy-release-notes)

In 3.4.6, log sinks can reconnect after a session that lasted more than about 25 days.

### Log forwarding session cleanup (2026-10-haproxy-release-notes)

A `log-forward` TCP session now ends when the sending client closes the connection.

### Line breaks in forwarded logs (2026-11-haproxy-release-notes)

In 3.4.9, an embedded line feed in a forwarded log message no longer creates a separate event.

## Tracing and OpenTelemetry

### Subsystem and TLS tracing (3.1.0; 3.2.0; 3.3.0-update-2)

**3.1.0:** Configure traces in their dedicated configuration section or control them through the Runtime API. Trace sources include `h1`, `h2`, `h3`, `quic`, `qmux`, `fcgi`, `spop`, `peers`, and `check`.

**3.2.0:** The Runtime API `trace` command now accepts the `ssl` source for TLS events.

**3.3.0-update-2:** The `ssl` trace source now includes details on ciphers, curves, and signature algorithms.

### ACME tracing (3.3.0)

Start tracing ACME events at startup and send them to standard output.

```haproxy
traces
    trace acme sink stdout level user event +any verbosity clean start now
```

### Lua HTTP/2 frame tracer (3.2.0-update-2)

Load `dev/h2/h2-tracer.lua` with `lua-load` and add `filter lua.h2-tracer` to a TCP-mode listener carrying HTTP/2. The filter logs frames in both directions. For encrypted traffic, terminate TLS on the listener so the filter can read the frames.

### Experimental OpenTelemetry add-on (3.4.0; 3.4; 3.4.0-update-2)

OpenTelemetry is available as an add-on and replaces the deprecated OpenTracing filter. Compile the experimental add-on into the proxy and configure `filter opentelemetry`. The two configuration files specify event subscriptions and where to export spans, logs, and metrics, with gRPC, HTTP, and local file output supported.

Use ACL conditions in the OpenTelemetry event configuration to select which events to capture. Captured events can carry key-value attributes and custom log messages. [Add-on configuration documentation](https://github.com/haproxytech/haproxy-opentelemetry)

## Statistics, metrics and administration

### Experimental statistics persistence across reloads (3.3.0; 3.3.0-update-2)

**3.3.0:** Set `shm-stats-file` in `global` and give each tracked frontend, backend, and server a unique, stable `guid`. This experimental feature uses Linux shared memory to preserve statistics across reloads. A restart loses them. In `show stat typed`, `V` or `P` follows the origin, nature, and scope letters and marks the metric as volatile or persistent.

```haproxy
global
    expose-experimental-directives
    shm-stats-file /dev/shm/myshm

frontend example
    guid a88e2a95-547e-47f1-b406-ea82ea47abcc
    bind :80
    default_backend webservers

backend webservers
    guid 3db38dc1-4aa8-4172-b7de-affb7f1f51a8
    server web1 172.16.0.12:80 guid 775e29c2-0b97-4f19-9976-dba604b833f4
```

**3.3.0-update-2:** Up to 64 processes can update the same `shm-stats-file` simultaneously, including old and new workers that overlap during a reload.

### Prometheus metrics (3.2.0-update-2)

The exporter adds proxy `current_session_rate`, agent-check status, code, and duration, and the warning count from `show info`.

### Stick-table update metric (3.4.0)

`haproxy_sticktable_local_updates` is a Prometheus gauge reporting cumulative local updates per stick table. Its change over time shows the update rate.

### Stats page version visibility (3.4.0)

The Stats page hides the version by default. Add `stats show-version` to display it.

### Stats administration scope and POST validation (3.4.3)

The stats page now limits `stats admin` actions to proxies allowed by `stats scope`. It also validates the `Origin` header on POST requests.

### Maximum-rate statistics (3.4)

Peak connection, session, and request rates are calculated by default. Use `stats calculate-max-counters off` to stop computing these counters.

### CPU usage fetches (3.4)

`cpu_usage_thr`, `cpu_usage_grp`, and `cpu_usage_proc` return CPU usage on a 0–100 scale over the last polling loop for the calling thread, its thread group, and all running threads, respectively.

## Glitches, memory and task diagnostics

### HTTP/1 glitch thresholds and counters (3.4.0; 3.4.0-update-2)

**3.4.0:** Set `tune.h1.fe.glitches-threshold` and `tune.h1.be.glitches-threshold` for HTTP/1 glitch detection on the frontend and backend, respectively. When glitch-based termination is configured, HAProxy starts trying to close the connection gracefully at 75% of the threshold.

**3.4.0-update-2:** Use `fc_glitches` and `bc_glitches` to read glitch counts on HTTP/1 frontend and backend connections, respectively. Stick tables can track these glitches with `glitch_cnt` and `glitch_rate`.

### CPU-gated protocol glitch termination (3.2.0)

Set `tune.glitches.kill.cpu-usage` to a percentage from 0 to 100 and configure `tune.h2.fe.glitches-threshold` or `tune.quic.frontend.glitches-threshold`. At the default of 0, the glitch limit applies regardless of CPU usage.

### Descriptive debug counters (3.2.0-update-2)

`debug counters` now describes protocol glitch counters and reports detected `epoll` races, including races handled by HAProxy.

### Memory-pool diagnostics (3.2.0-update-2)

Run `show pools detailed` to see which pools have been merged. The `backup` option for `-dM` preserves a copy of freed areas for comparison on the next allocation, at twice the memory cost.

### Lock and allocation waits in task profiling (3.3.3)

Task profiling modes `on` and `auto` now exclude lock waits by default. Add `lock` to measure lock waits or `memory` to measure time spent waiting for memory allocation, and toggle either category through the Runtime API.

### Memory profiling by execution context (3.4)

Run `show profiling memory` on the Runtime API to inspect allocations with execution-context detail.

### Core dumps and embedded dependencies (3.4; 2026-11-haproxy-release-notes)

**3.4:** Set `set-dumpable libs` in `global` to embed the matching binaries and libraries in core dumps. Extract them with `libs-from-core`.

**2026-11-haproxy-release-notes:** 3.4.9 can read the `set-dumpable` setting from the `HAPROXY_FORCE_DUMPABLE` environment variable.
