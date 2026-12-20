# Observability, Statistics, and Planning

For PostgreSQL 19 entries, see [PostgreSQL 19 Beta 3 prerelease availability](../SKILL.md#august-2026-release-availability).

## Vacuum progress

### Vacuum progress counters
Version boundary: Changed in 17.0

In `pg_stat_progress_vacuum`, use `max_dead_tuple_bytes` in place of `max_dead_tuples`, and `num_dead_item_ids` in place of `num_dead_tuples`. `dead_tuple_bytes` reports the size of accumulated dead-tuple data, and `indexes_total` and `indexes_processed` track index processing.

Source: postgres-17.0.md

## Statistics and I/O

### Shared statistics resets
Version boundary: Changed in 17.0

`pg_stat_reset_shared()` and `pg_stat_reset_shared(NULL)` now reset all shared statistics. For SLRU statistics alone, use `pg_stat_reset_shared('slru')` or `pg_stat_reset_slru()`.

Source: postgres-17.0.md

### SLRU buffer configuration
Version boundary: Added in 17.0

Configure individual SLRU caches with `commit_timestamp_buffers`, `multixact_member_buffers`, `multixact_offset_buffers`, `notify_buffers`, `serializable_buffers`, `subtransaction_buffers`, and `transaction_buffers`. The commit timestamp, subtransaction, and transaction buffer defaults scale automatically with `shared_buffers`.

Source: postgres-17.0.md

### Resetting statement timing extrema
Version boundary: Added in 17.0

The optional fourth argument to `pg_stat_statements_reset()`, `minmax_only`, defaults to `false`. Passing `true` resets only the min/max statistics, and the view exposes entry creation and last min/max reset times in `stats_since` and `minmax_stats_since`.

Source: postgres-17.0.md

### I/O and WAL monitoring queries
Version boundary: Changed in 18.0

In `pg_stat_io`, use `read_bytes`, `write_bytes`, and `extend_bytes` in place of the removed `op_bytes` column. WAL I/O and the timing controlled by `track_wal_io_timing` now appear in `pg_stat_io`, and `pg_stat_wal` drops `wal_write`, `wal_sync`, `wal_write_time`, and `wal_sync_time`.

Source: <https://www.postgresql.org/docs/18/release-18.html>

## Wait events

### Lightweight-lock wait event names
Version boundary: Changed in 17.3

`pg_stat_activity` no longer appends a spurious `Lock` suffix to `LWLock` wait event names. The names again match their entries in `pg_wait_events`.

Source: postgres-17.3.md

### Buffer wait events
Version boundary: Changed in 19.0

The `BUFFERPIN` wait event type is now `BUFFER`, and `BufferPin` is now `BufferCleanup`. `BufferShared`, `BufferShareExclusive`, and `BufferExclusive` replace `BufferContent`.

Source: <https://www.postgresql.org/docs/19/release-19.html>

## Query planning and JIT

### Planner advice
Version boundary: Added in 19.0

The `pg_plan_advice` extension lets you control query planner decisions. The `pg_stash_advice` extension applies plan advice automatically based on the query.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### JIT default
Version boundary: Changed in 19.0

JIT is disabled by default. Sites that run many large analytical queries must enable it manually to continue using it.

Source: <https://www.postgresql.org/docs/19/release-19.html>
