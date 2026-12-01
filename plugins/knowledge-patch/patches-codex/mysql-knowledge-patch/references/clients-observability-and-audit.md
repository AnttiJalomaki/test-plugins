# Clients, Observability, and Audit

## Client commands and data export

### Client command opt-in (9.4-9.6)

9.4 turns off most `mysql` client commands by default. Launch scripts that need them with `mysql --commands=ON`.

### Long interactive client passwords (2026-10-mysql-release-notes)

The `mysql -p` prompt accepts credentials longer than 79 bytes, including long token-style credentials.

### Dumping user accounts (9.2-9.3)

In 9.3, `mysqldump --users > accounts.sql` emits `CREATE USER` and `GRANT` statements. Use `--include-user` or `--exclude-user` to filter accounts and `--add-drop-user` to prepend a `DROP USER` for each included account.

### mysqldump defaults (9.2-9.3)

In 9.2, `--column-statistics` is off by default, and `--compact` turns off `--tz-utc`. For a compact dump, account for the session time zone when restoring `TIMESTAMP` data.

### Time zone import warnings (9.7.2)

When importing a zoneinfo directory, `mysql_tzinfo_to_sql` suppresses warnings for metadata files such as `zone.tab`, `tzdata.zi`, and `leap-seconds.list`.

## Feature usage and diagnostics

### Option Tracker counters (9.2-9.3)

In 9.3, `SHOW GLOBAL STATUS LIKE 'option_tracker_usage%';` exposes per-feature `option_tracker_usage:<feature_name>` counters even without the component installed. In `mysql_option.option_usage.USAGE_DATA`, read the new `usedCounter` field because the component stops writing or updating the Boolean `used` field.

### Shell usage tracking (9.4-9.6)

In 9.6, `component_option_tracker.mysql_shell_support` controls tracking for Shell and its VS Code extension. New status variables include `option_tracker_usage-MySQL_Shell_Dump` and `option_tracker_usage-MySQL_Shell_Upgrade_Checker`.

### Diagnostic Monitor client (9.4-9.6)

9.5 Enterprise Edition adds `mysqldm`, which runs a predefined set of diagnostic queries and writes JSON results. Its options control the output directory, iteration count, and delay between iterations.

### Health Monitor in Community Edition (2026-10-mysql-release-notes)

The Health Monitor component is available in Community Edition, with full metrics on Linux and basic memory, filesystem, and CPU metrics on macOS. Unavailable metrics appear as SQL `NULL` in Performance Schema, and Windows is unsupported in this release.

### Temporary account-lock visibility (9.4-9.6)

In 9.6, query `performance_schema.temporary_account_locks` for temporary locks. In `performance_schema.host_cache`, `COUNT_ACCOUNT_LOCKED_ERRORS` counts permanent account lock errors and `COUNT_TEMPORARY_ACCOUNT_LOCKED_ERRORS` counts temporary ones.

## Telemetry configuration

### Linux telemetry network namespaces (9.2-9.3)

In 9.3, set a namespace per OTLP signal with `telemetry.otel_exporter_otlp_traces_network_namespace`, `telemetry.otel_exporter_otlp_metrics_network_namespace`, or `telemetry.otel_exporter_otlp_logs_network_namespace`.

### Telemetry exporter defaults (9.4-9.6)

In 9.5, `telemetry.log_enabled`, `telemetry.metrics_enabled`, and `telemetry.trace_enabled` default to off, and the `telemetry.otel_exporter_otlp_{logs,metrics,traces}_endpoint` settings start unset. In 9.6, the general and slow query logs are available to log telemetry through `performance_schema.setup_loggers`.

### Telemetry secret providers (9.4-9.6)

9.5 adds `telemetry.secret_provider` for a custom secret-decoding service and `telemetry.otel_exporter_otlp_{logs,metrics,traces}_secret_headers` for per-signal secret headers. It also exposes `telemetry.resource_provider` and the `telemetry.run_level` status variable.

## Audit configuration and recovery

### Audit Log component and rotation privilege (9.4-9.6)

9.6 adds an Enterprise Audit Log component with configurable output location, format, and buffer size. Changes to `audit_log_rotate_on_size` require `AUDIT_ADMIN`.

### Time-based audit log rotation (9.7.0)

Set `audit_log.rotate_on_time` to rotate the Audit Log component's file based on elapsed time.

### Audit log retention validation (9.7.0)

The server now accepts changes to `audit_log_prune_seconds` and checks its upper bound against settings including `log_offload.log_analytics_schedule` and `audit_log_rotate_on_time`.

### Audit filter recovery at startup (9.7.0)

Set the global `audit_log.filter_recovery_mode` for the component or `audit_log_filter_recovery_mode` for the plugin to control startup when a stored filter is invalid. The modes are `LOG_ALL_IF_INVALID_FILTER_DETECTED` (replace the invalid filter in memory and log all events), `LOG_NOTHING_IF_INVALID_FILTER_DETECTED` (log nothing), and `ABORT_IF_INVALID_FILTER_DETECTED` (abort startup).
