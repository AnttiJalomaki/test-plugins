# Observability, Statistics, and Planning

## Query plans

### Planner advice
Version boundary: Added in 19.0

The `pg_plan_advice` extension lets you control query planner decisions. The `pg_stash_advice` extension applies plan advice automatically based on the query.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### JIT default
Version boundary: Changed in 19.0

JIT is disabled by default. Sites that run many large analytical queries must enable it manually to continue using it.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### I/O reporting in `EXPLAIN`
Version boundary: unversioned, documented as of 2026-12-21

Use the `IO` option to request I/O information in the plan output, for example `EXPLAIN (ANALYZE, IO) SELECT * FROM pg_catalog.pg_class;`.

Source: <https://www.postgresql.org/about/featurematrix/>

## I/O, WAL, and buffer configuration

### I/O and WAL monitoring queries
Version boundary: Changed in 18.0

In `pg_stat_io`, use `read_bytes`, `write_bytes`, and `extend_bytes` in place of the removed `op_bytes` column. WAL I/O and the timing controlled by `track_wal_io_timing` now appear in `pg_stat_io`, and `pg_stat_wal` drops `wal_write`, `wal_sync`, `wal_write_time`, and `wal_sync_time`.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### I/O worker configuration
Version boundary: Removed in 19.0

Four new settings replace `io_workers`, and the number of I/O worker processes can scale automatically.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### SLRU buffer configuration
Version boundary: Added in 17.0

Configure individual SLRU caches with `commit_timestamp_buffers`, `multixact_member_buffers`, `multixact_offset_buffers`, `notify_buffers`, `serializable_buffers`, `subtransaction_buffers`, and `transaction_buffers`. The commit timestamp, subtransaction, and transaction buffer defaults scale automatically with `shared_buffers`.

Source: postgres-17.0.md

## Wait events and locks

### Lightweight-lock wait event names
Version boundary: Changed in 17.3

`pg_stat_activity` no longer appends a spurious `Lock` suffix to `LWLock` wait event names. The names again match their entries in `pg_wait_events`.

Source: postgres-17.3.md

### Buffer wait events
Version boundary: Changed in 19.0

The `BUFFERPIN` wait event type is now `BUFFER`, and `BufferPin` is now `BufferCleanup`. `BufferShared`, `BufferShareExclusive`, and `BufferExclusive` replace `BufferContent`.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Lock statistics
Version boundary: unversioned, documented as of 2026-12-21

Query the `pg_stat_lock` system view for lock statistics.

Source: <https://www.postgresql.org/about/featurematrix/>

## Progress and statistics resets

### Vacuum progress counters
Version boundary: Changed in 17.0

In `pg_stat_progress_vacuum`, use `max_dead_tuple_bytes` in place of `max_dead_tuples`, and `num_dead_item_ids` in place of `num_dead_tuples`. `dead_tuple_bytes` reports the size of accumulated dead-tuple data, and `indexes_total` and `indexes_processed` track index processing.

Source: postgres-17.0.md

### Shared statistics resets
Version boundary: Changed in 17.0

`pg_stat_reset_shared()` and `pg_stat_reset_shared(NULL)` now reset all shared statistics. For SLRU statistics alone, use `pg_stat_reset_shared('slru')` or `pg_stat_reset_slru()`.

Source: postgres-17.0.md

### Resetting statement timing extrema
Version boundary: Added in 17.0

The optional fourth argument to `pg_stat_statements_reset()`, `minmax_only`, defaults to `false`. Passing `true` resets only the min/max statistics, and the view exposes entry creation and last min/max reset times in `stats_since` and `minmax_stats_since`.

Source: postgres-17.0.md
