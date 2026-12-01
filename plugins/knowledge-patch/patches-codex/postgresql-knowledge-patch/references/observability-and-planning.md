# Observability, Statistics, and Planning

## Optimizer and statement statistics

### Default statistics targets

Source batch: `17.0`.

A default target appears as SQL `NULL` in `pg_attribute.attstattarget` and `pg_statistic_ext.stxstattarget`. Use `ALTER TABLE app.events ALTER COLUMN category SET STATISTICS DEFAULT;` to restore a column's default target.

### Statement statistics resets and timestamps

Source batch: `17.0`.

Use `SELECT pg_stat_statements_reset(minmax_only => true);` to reset extrema while retaining other counters. Read `stats_since` for the entry's creation time and `minmax_stats_since` for the start of its current min/max collection window.

### Optimizer statistics after `pg_upgrade`

Source batch: `18.0`.

`pg_upgrade` carries forward ordinary optimizer statistics by default. Extended statistics still need to be rebuilt with `ANALYZE`; use `pg_upgrade --no-statistics` to opt out of preservation, or run `vacuumdb --analyze-only --missing-stats-only appdb` as a superuser to fill missing statistics after the upgrade.

## Vacuum progress and shared statistics resets

### Vacuum progress counters

Source batch: `17.0`.

In `pg_stat_progress_vacuum`, use `max_dead_tuple_bytes` and `dead_tuple_bytes` for space accounting, and `num_dead_item_ids` for the item count. The view also exposes `indexes_total` and `indexes_processed` during index processing.

### Shared statistics resets

Source batch: `17.0`.

`pg_stat_reset_shared()` and `pg_stat_reset_shared(NULL)` reset all shared statistics. Use `SELECT pg_stat_reset_shared('slru');` or `SELECT pg_stat_reset_slru();` to reset all SLRU statistics specifically.

## I/O, WAL, and memory monitoring

### I/O and WAL monitoring

Source batch: `18.0`.

`pg_stat_io` replaces `op_bytes` with `read_bytes`, `write_bytes`, and `extend_bytes`. Move monitoring of `wal_write`, `wal_sync`, `wal_write_time`, and `wal_sync_time` from `pg_stat_wal` to the WAL rows in `pg_stat_io`, where `track_wal_io_timing` now applies. Use `pg_stat_get_backend_io(pid)` and `pg_stat_get_backend_wal(pid)` for per-backend counters.

### Memory context monitoring

Source batch: `18.0`.

`pg_backend_memory_contexts.path` records ancestry in place of `parent`. The root is now level 1 in both the view and output from `pg_log_backend_memory_contexts()`.

## Wait events and subscription errors

### Wait-event descriptions in SQL

Source batch: `release-catalog`.

PostgreSQL 17 provides `pg_wait_events`. Join on both the event type and name to look up what a backend in `pg_stat_activity` is waiting for. [Wait-event view](https://www.postgresql.org/docs/17/view-pg-wait-events.html)

```sql
SELECT a.pid, a.wait_event, e.description
FROM pg_stat_activity AS a
JOIN pg_wait_events AS e
  ON e.type = a.wait_event_type AND e.name = a.wait_event;
```

### Buffer wait events

Source batch: `2026-11-postgresql-release-notes`.

The wait-event type `BUFFERPIN` becomes `BUFFER`, and the event `BufferPin` becomes `BufferCleanup`. Update monitoring that matches `BufferContent` to handle the replacement events `BufferShared`, `BufferShareExclusive`, and `BufferExclusive`.

### Subscription synchronization statistics

Source batch: `2026-11-postgresql-release-notes`.

In `pg_stat_subscription_stats`, replace `sync_error_count` with `sync_table_error_count` for table synchronization errors. Sequence synchronization errors are tracked separately.

## Cache and lock capacity

### SLRU cache sizing

Source batch: `17.0`.

Configure the caches with `commit_timestamp_buffers`, `multixact_member_buffers`, `multixact_offset_buffers`, `notify_buffers`, `serializable_buffers`, `subtransaction_buffers`, and `transaction_buffers`. The automatic sizes for the commit timestamp, subtransaction, and transaction caches scale with `shared_buffers`.

### Lock capacity after upgrade

Source batch: `2026-11-postgresql-release-notes`.

`max_locks_per_transaction` now defaults to 128. Double an explicit value carried over from an older release to keep equivalent lock capacity under the new allocation scheme.

## Planner advice and JIT

### Planner advice

Source batch: `2026-11-postgresql-release-notes`.

Use `pg_plan_advice` to guide the planner's choices and `pg_stash_advice` to store advice and automatically apply it to matching queries.

### JIT defaults

Source batch: `2026-11-postgresql-release-notes`.

JIT compilation defaults to off. Set `jit = on` where query workloads benefit from it.
