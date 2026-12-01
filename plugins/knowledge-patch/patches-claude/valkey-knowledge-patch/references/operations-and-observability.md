# Operations, protocols, and observability

Batch attributions: `8.1.0`, `9.0.0`, `9.1.0`, `2026-09-valkey-io-valkey-release-notes`, `2026-10-valkey-io-valkey-release-notes`, `2026-11-valkey-io-valkey-release-notes`.

## RESP compatibility

### Request terminators and COMMAND INFO reply types

Version 8.1.8 strictly validates CRLF delimiters in RESP requests, and 9.0.5 rejects malformed RESP requests with invalid CRLF terminators. Clients generating RESP frames must terminate fields with `\r\n`.

For commands without subcommands, the RESP3 `COMMAND INFO` subcommands field is an empty Array in 8.1.9 and 9.0.5. Older 8.1 releases returned an empty Set for that field.

## Log formats and command inspection

### Structured logs and timestamp formats (8.1.0)

Set `log-format` to `logfmt` for structured logging. Independently, set `log-timestamp-format` to `iso8601` for timestamps with milliseconds and a time-zone offset, or `milliseconds` for milliseconds since the Unix epoch. Both settings default to `legacy`.

```conf
log-format logfmt
log-timestamp-format iso8601
```

### JSON server logs (9.1.0)

Set `log-format json` in `valkey.conf` to emit one JSON object per log line with `pid`, `role`, `timestamp`, `level`, and `message` fields.

```conf
log-format json
```

### COMMANDLOG for large requests and replies (8.1.0)

`COMMANDLOG` records commands with large requests or replies, making network volume visible alongside slow command execution.

### Command log limits and transaction entries in 9.2

`commandlog-request-larger-than` and `commandlog-reply-larger-than` accept memory units, such as `commandlog-request-larger-than 10mb`. An `EXEC` can appear in the slow log and command log based on the total execution time of the transaction.

### MONITOR escaping in 8.1.2

`MONITOR` output escapes double quotes and backslashes correctly starting with 8.1.2. Log consumers can use the escaping to identify argument boundaries.

## Log redaction

### Protocol-error log redaction

With `hide-user-data-from-log` enabled, 8.1.0 omits the client input buffer from protocol-error log messages. Version 8.1.8 extends redaction to additional RDB, networking, debug, and hash log messages.

### Server error log redaction

With `hide-user-data-from-log` enabled, 8.0.12, 8.1.11, 9.0.7, and 9.1.3 redact error reply text from server logs so those messages omit command arguments.

### Command log redaction in transactions and scripts

In 9.1.2, command log redaction applies to commands run by scripts and is tracked separately for each command in a `MULTI` transaction.

### Credential redaction for rejected commands

Versions 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0 redact credentials for rejected `HELLO`, `AUTH`, and `MIGRATE` commands in `MONITOR` and the command log.

## Latency, utilization, and traffic

### LATENCY LATEST totals and spike counts (8.1.0)

With latency monitoring enabled via `latency-monitor-threshold`, `LATENCY LATEST` includes the sum of recorded latencies and the number of recorded spikes for each event.

### Thread usage metrics (9.1.0)

Use the cumulative main-thread and I/O-thread usage metrics to monitor load. Busy waiting can make CPU usage appear high during idle periods.

### Cluster bus traffic metric (9.1.0)

The cluster bus now reports its network traffic in bytes.

### Replication and cluster diagnostics in 9.2

`INFO replication` reports `last_successful_sync_duration_ms` for a replica's last full sync. `CLUSTER INFO` exposes `total_cluster_links_established_inbound` and `total_cluster_links_established_outbound` to help identify link churn.

## Client connections and memory

### CLIENT LIST filters (9.0.0)

Filter `CLIENT LIST` by flags, client name, idle time, library name or version, selected database, IP address, or capabilities.

### Multipath TCP (9.0.0)

The server supports Multipath TCP connections.

### Reserved client connections in 9.2

`priority-subnets` marks client connections from the listed CIDR ranges as prioritized. `maxclients-reserved` limits normal clients to `maxclients` minus the reserved count, and `INFO clients` reports `connected_priority_clients`.

```conf
priority-subnets 192.0.2.0/24
maxclients-reserved 10
```

### Client memory reporting in 9.2

Watched key names and Pub/Sub channel and pattern names count toward `CLIENT INFO`'s `tot-mem` and the `maxmemory-clients` limit.

## Clock selection and diagnostics

### Hardware clock default (9.1.0)

Hardware clock use is enabled by default. Check the `monotonic clock` startup message for the clock in use.

### Clocksource diagnostics

In 9.1.2, `valkey-server --check-system` skips the clocksource check when the host uses a hardware clock and limits suggestions to available clocksources.

### Monotonic clock selection on virtual machines

Version 9.1.3 uses raw TSC for the monotonic clock on VMs only when the kernel clocksource is `tsc`.

## Hot keys, configuration, and scheduling

### Detecting hot keys in 9.2

Set `hotkeys-top-k 10` to enable server-side tracking, use `HOTKEYS GET` to inspect the results, and run `HOTKEYS RESET` to clear them.

### Configuration introspection in 9.2

Use `CONFIG INFO maxmemory` to query configuration metadata such as type, flags, valid enum values, and numeric bounds where applicable.

### Event scheduling and replication throttling in 9.2

Use `priority-preemptive-poll-interval-us` to tune polling for time-sensitive cluster, replication, and slot migration events. Set `repl-throttling-enabled yes` to slow client writes when replicas fall behind, reducing disconnects and full syncs.

### Keyspace notification configuration round trips

Versions 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0 preserve the new-key notification flag `n` in `CONFIG GET` and `CONFIG REWRITE` when `notify-keyspace-events` also includes `A`.
