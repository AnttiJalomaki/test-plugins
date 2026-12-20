# Operations, observability, and tools

## Logs and redaction

### Structured logs and timestamp formats

Source: `8.1.0`.

Set `log-format` to `logfmt` for structured logging. Independently, set `log-timestamp-format` to `iso8601` for timestamps with milliseconds and a time-zone offset, or `milliseconds` for milliseconds since the Unix epoch. Both settings default to `legacy`.

```conf
log-format logfmt
log-timestamp-format iso8601
```

### JSON server logs

Source: `9.1.0`.

Set `log-format json` in `valkey.conf` to emit one JSON object per log line with `pid`, `role`, `timestamp`, `level`, and `message` fields.

```conf
log-format json
```

### COMMANDLOG for large requests and replies

Source: `8.1.0`.

`COMMANDLOG` records commands with large requests or replies, making network volume visible alongside slow command execution.

### Command log limits and transaction entries in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`commandlog-request-larger-than` and `commandlog-reply-larger-than` accept memory units, such as `commandlog-request-larger-than 10mb`. An `EXEC` can appear in the slow log and command log based on the total execution time of the transaction.

### MONITOR escaping in 8.1.2

Source: `8.1.0`.

`MONITOR` output escapes double quotes and backslashes correctly starting with 8.1.2. Log consumers can use the escaping to identify argument boundaries.

### Protocol-error log redaction

Source: `8.1.0`.

With `hide-user-data-from-log` enabled, 8.1.0 omits the client input buffer from protocol-error log messages. Version 8.1.8 extends redaction to additional RDB, networking, debug, and hash log messages.

### Command log redaction in transactions and scripts

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.1.2, command log redaction applies to commands run by scripts and is tracked separately for each command in a `MULTI` transaction.

### Server error log redaction

Source: `2026-10-valkey-io-valkey-release-notes`.

With `hide-user-data-from-log` enabled, 8.0.12, 8.1.11, 9.0.7, and 9.1.3 redact error reply text from server logs so those messages omit command arguments.

### Credential redaction for rejected commands

Source: `2026-11-valkey-io-valkey-release-notes`.

The November maintenance releases and 9.2.0 redact credentials for rejected `HELLO`, `AUTH`, and `MIGRATE` commands in `MONITOR` and the command log.

## Metrics, clocks, and diagnostics

### LATENCY LATEST totals and spike counts

Source: `8.1.0`.

With latency monitoring enabled via `latency-monitor-threshold`, `LATENCY LATEST` includes the sum of recorded latencies and the number of recorded spikes for each event.

### Module latency samples with monitoring disabled

Source: `7.2.9`.

Setting `latency-monitor-threshold 0` now suppresses samples submitted through the module API `LatencyAddSample`.

### Thread usage metrics

Source: `9.1.0`.

Use the cumulative main-thread and I/O-thread usage metrics to monitor load. Busy waiting can make CPU usage appear high during idle periods.

### Cluster bus traffic metric

Source: `9.1.0`.

The cluster bus now reports its network traffic in bytes.

### Replication and cluster diagnostics in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`INFO replication` reports `last_successful_sync_duration_ms` for a replica's last full sync. `CLUSTER INFO` exposes `total_cluster_links_established_inbound` and `total_cluster_links_established_outbound` to help identify link churn.

### Hardware clock default

Source: `9.1.0`.

Hardware clock use is enabled by default. Check the `monotonic clock` startup message for the clock in use.

### Clocksource diagnostics

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.1.2, `valkey-server --check-system` skips the clocksource check when the host uses a hardware clock and limits suggestions to available clocksources.

### Monotonic clock selection on virtual machines

Source: `2026-10-valkey-io-valkey-release-notes`.

Version 9.1.3 uses raw TSC for the monotonic clock on VMs only when the kernel clocksource is `tsc`.

### Detecting hot keys in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Set `hotkeys-top-k 10` to enable server-side tracking, use `HOTKEYS GET` to inspect the results, and run `HOTKEYS RESET` to clear them.

## Connections and configuration

### CLIENT LIST filters

Source: `9.0.0`.

Filter `CLIENT LIST` by flags, client name, idle time, library name or version, selected database, IP address, or capabilities.

### Client memory reporting in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Watched key names and Pub/Sub channel and pattern names count toward `CLIENT INFO`'s `tot-mem` and the `maxmemory-clients` limit.

### Reserved client connections in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`priority-subnets` marks client connections from the listed CIDR ranges as prioritized. `maxclients-reserved` limits normal clients to `maxclients` minus the reserved count, and `INFO clients` reports `connected_priority_clients`.

```conf
priority-subnets 192.0.2.0/24
maxclients-reserved 10
```

### Multipath TCP

Source: `9.0.0`.

The server supports Multipath TCP connections.

### Event scheduling and replication throttling in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Use `priority-preemptive-poll-interval-us` to tune polling for time-sensitive cluster, replication, and slot migration events. Set `repl-throttling-enabled yes` to slow client writes when replicas fall behind, reducing disconnects and full syncs.

### Configuration introspection in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Use `CONFIG INFO maxmemory` to query configuration metadata such as type, flags, valid enum values, and numeric bounds where applicable.

### Keyspace notification configuration round trips

Source: `2026-11-valkey-io-valkey-release-notes`.

The November maintenance releases and 9.2.0 preserve the new-key notification flag `n` in `CONFIG GET` and `CONFIG REWRITE` when `notify-keyspace-events` also includes `A`.

### Process title length in 8.0.10

Source: `8.0.3`.

The process title limit increases from 255 to 1024 characters, reducing truncation when the title includes long paths.

### Sentinel configuration directory in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Sentinel requires write access to the directory containing its configuration at startup so it can persist state.

### Sentinel configuration validation in 7.2.14

Source: `7.2.9`.

`SENTINEL SET` rejects values containing control characters. Sentinel escapes control characters when rewriting its configuration.

## CLI and benchmark workflows

### CLI connection defaults in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`valkey-cli` reads `VALKEYCLI_HOST` and `VALKEYCLI_PORT` for the default endpoint and `VALKEYCLI_USER` as an alternative to `--user`.

### Cluster CLI addresses and failures

Source: `2026-11-valkey-io-valkey-release-notes`.

Version 9.2 accepts bracketed IPv6 endpoints, as in `valkey-cli --cluster check '[::1]:7000'`. Starting with 9.1.4 and 9.2.0, `--cluster reshard` and `--cluster rebalance` return a failure exit status when slot migration fails.

### Removing unreachable cluster nodes in 8.1.8

Source: `8.1.0`.

`valkey-cli --cluster del-node` can remove an unreachable node starting with 8.1.8.

### Assignment of uncovered slots in 7.2.14

Source: `7.2.9`.

`valkey-cli --cluster fix` assigns uncovered slots randomly across primaries.

### Benchmark run controls

Source: `9.1.0`.

`valkey-benchmark` accepts `--warmup` and `--duration` to control a run and reports the distribution of requests per second.

```sh
valkey-benchmark --warmup 5 --duration 30
```

### Benchmark datasets in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`valkey-benchmark` can load CSV and TSV datasets and substitute named columns into commands. With a dataset containing a `key` column, use `GET __field:key__` as the command template.

