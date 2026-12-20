# Operations, protocols, and observability

## Protocol parsing and replies

### RESP request terminators
Version boundary: Changed in 8.1.8

The RESP request parser checks for exact CRLF terminators.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### COMMAND INFO in RESP3
Version boundary: Changed in 8.1.9

In RESP3, `COMMAND INFO` returns an empty array in the subcommands field for commands with no subcommands. Earlier versions returned an empty set there.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### LATENCY LATEST response fields
Version boundary: Changed in 8.1.0

`LATENCY LATEST` adds the sum of recorded latencies and the number of recorded spikes to each event in its response. Clients that parse the response need to accept the extra fields.

Source: <https://valkey.io/blog/valkey-8-1-0-ga>

### MONITOR output escaping
Version boundary: Changed in 8.1.2

`MONITOR` escapes double quotes and backslashes in its output.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

## Server logs and redaction

### Log formats and timestamps
Version boundary: Added in 8.1.0

Set `log-format` to `legacy` (default) or `logfmt`. Set `log-timestamp-format` independently to `legacy` (default), `iso8601` (with a time-zone offset), or `milliseconds` (since the epoch).

```conf
log-format logfmt
log-timestamp-format iso8601
```

Source: <https://valkey.io/blog/valkey-8-1-0-ga>

### JSON server logs
Version boundary: Added in 9.1.0

Set `log-format json` to emit one JSON object per log line with `pid`, `role`, `timestamp`, `level`, and `message`.

```conf
log-format json
```

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### Protocol-error log redaction
Version boundary: Changed in 8.1.0

When `hide-user-data-from-log` is enabled, protocol-error logs omit input-buffer data.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Server log redaction
Version boundary: Changed in 9.1.1

With `hide-user-data-from-log` enabled, additional server log messages redact key names and user data.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.1.1/00-RELEASENOTES>

### Error text redaction in server logs
Version boundary: Changed in 8.0.12, 8.1.11, 9.0.7, and 9.1.3

When `hide-user-data-from-log` is enabled, Valkey redacts error reply text in the server log because the text can contain command arguments.

Source: <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

## Command logging and redaction

### Command logging for large payloads
Version boundary: Added in 8.1.0

`COMMANDLOG` records large requests and replies, so you can investigate the contribution of network payloads to end-to-end latency.

Source: <https://valkey.io/blog/valkey-8-1-0-ga>

### Command log redaction in transactions and scripts
Version boundary: Changed in 9.1.2

Command log redaction is applied independently to each command in a `MULTI` transaction. It also applies to commands executed from scripts.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Large-payload log thresholds
Version boundary: Changed in 9.2.0

`commandlog-request-larger-than` and `commandlog-reply-larger-than` accept memory units.

```conf
commandlog-request-larger-than 10mb
commandlog-reply-larger-than 10mb
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Transaction entries in the slow log and command log
Version boundary: Changed in 9.2.0

`EXEC` transactions appear in the slow log and command log when their total execution time crosses the respective threshold.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Credential redaction for rejected commands
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

`MONITOR` and the command log redact credentials from rejected `HELLO`, `AUTH`, and `MIGRATE` commands.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Client connections and memory

### Paused clients
Version boundary: Changed in 8.1.2

The server keeps command processing paused for affected clients, and `CLIENT UNBLOCK` leaves those clients paused.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### CLIENT LIST filters
Version boundary: Added in 9.0.0

`CLIENT LIST` can filter connections by flags, client name, idle time, library name or version, selected database, IP address, and capabilities.

Source: <https://valkey.io/blog/introducing-valkey-9>

### Multipath TCP
Version boundary: Added in 9.0.0

Valkey supports Multipath TCP connections.

Source: <https://valkey.io/blog/introducing-valkey-9>

### Reserved client connections
Version boundary: Added in 9.2.0

`priority-subnets` marks connections from the listed CIDR ranges as prioritized. `maxclients-reserved` limits normal connections to `maxclients` minus the reservation, and `INFO clients` reports `connected_priority_clients`.

```conf
priority-subnets 192.0.2.0/24
maxclients-reserved 10
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Client memory reporting and eviction accounting
Version boundary: Changed in 9.2.0

Watched key names and Pub/Sub channel and pattern names count toward `CLIENT INFO`'s `tot-mem` and the `maxmemory-clients` limit.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Monitoring, clocks, and configuration

### Process title length
Version boundary: Changed in 8.1.9

The maximum process title length increases from 255 to 1024 characters, reducing truncation with long installation paths.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Thread usage metrics
Version boundary: Added in 9.1.0

Cumulative usage metrics for the main thread and I/O threads help measure load when busy waiting makes CPU usage appear high.

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### Hardware clock default
Version boundary: Changed in 9.1.0

Valkey enables hardware clock use by default.

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### Clocksource diagnostics
Version boundary: Changed in 9.1.2

`valkey-server --check-system` skips the clocksource check on hosts using a hardware clock. When it suggests a clocksource, it only lists choices available on that host.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Monotonic clock selection on virtual machines
Version boundary: Changed in 9.1.3

On virtual machines, Valkey uses raw TSC for its monotonic clock only when the kernel clocksource is `tsc`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Server-side hot key detection
Version boundary: Added in 9.2.0

Set `hotkeys-top-k` to enable detection. Read the results with `HOTKEYS GET` and clear them with `HOTKEYS RESET`.

```conf
hotkeys-top-k 10
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Priority polling for cluster and replication events
Version boundary: Added in 9.2.0

`priority-preemptive-poll-interval-us` tunes priority polling for system-critical events such as cluster heartbeats, replication, and slot migration during heavy client traffic.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Configuration introspection
Version boundary: Added in 9.2.0

`CONFIG INFO` returns configuration metadata such as types, flags, valid enum values, and numeric ranges.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Keyspace notification configuration round trips
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

`CONFIG GET` and `CONFIG REWRITE` preserve the `n` flag for new-key notifications when `notify-keyspace-events` also contains `A`.

```conf
notify-keyspace-events AnK
```

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
