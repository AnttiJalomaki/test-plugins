# COPY, Backup, and Maintenance

## COPY input and filters

### CSV end markers

*Source batch: `18.0`.*

Server-side `COPY FROM` treats `\.` in a CSV file as data. In psql scripts that feed CSV to `COPY FROM STDIN`, a line containing only `\.` still ends the input. Check `\copy` scripts that run with an older psql client against an 18 server.

### System columns in COPY filters

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`COPY FROM ... WHERE` now rejects references to system columns. Rewrite affected filters to use ordinary columns.

## Dump selection and restore compatibility

### String escaping in dumps

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

The server fixes `standard_conforming_strings` at `on` and removes `escape_string_warning`. Regenerate older dumps made with `standard_conforming_strings = off` using version 19 or later of `pg_dump` or `pg_dumpall`, or create the dumps with the setting enabled.

### Restricted psql restores

*Source batch: `17.0`.*

From 17.6, plain dump scripts can use `\restrict` to disable psql meta-commands while processing data from the source server. Restore these scripts with a psql client that supports `\restrict`.

### Dump and restore filter files

*Source batch: `17.0`.*

`pg_dump`, `pg_dumpall`, and `pg_restore` take `--filter=FILE` for file-based object selection. For example, put `include table public.orders` in `dump.filter` and run `pg_dump --filter=dump.filter shop`.

## Incremental and combined backups

### WAL summaries for incremental backups

*Source batch: `17.0`.*

Enable `summarize_wal = on` and use `wal_summary_keep_time` to retain summaries over the LSN range an incremental backup needs. Inspect available ranges with `pg_available_wal_summaries()` and check summarizer progress with `pg_get_wal_summarizer_state()`.

### Hard links in combined backups

*Source batch: `18.0`.*

`pg_combinebackup --link` can hard-link eligible files from the input backups into the output. Use it when the input and output backups can share files, and use the default mode when they must be usable independently.

## Maintenance permissions and scope

### Maintenance search paths

*Source batch: `17.0`.*

Maintenance operations such as `CREATE INDEX`, `REFRESH MATERIALIZED VIEW`, and `VACUUM` use a restricted `search_path`. If an expression index or materialized view calls a function that needs objects outside that path, give the function an explicit path through trusted schemas, for example `ALTER FUNCTION app.normalize(text) SET search_path = pg_catalog, app, pg_temp;`.

### Delegated maintenance

*Source batch: `17.0`.*

Use `GRANT MAINTAIN ON TABLE app.events TO ops;` for one relation or grant the predefined role `pg_maintain` for maintenance across relations. The privilege covers `VACUUM`, `ANALYZE`, `REINDEX`, `REFRESH MATERIALIZED VIEW`, `CLUSTER`, and `LOCK TABLE`.

### Maintenance on inherited and partitioned tables

*Source batch: `18.0`.*

`VACUUM` and `ANALYZE` on a parent now process its inheritance children too. Use `ANALYZE ONLY public.events;` to refresh the partitioned parent's statistics without analyzing each partition.

### Concurrent table repacking

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

PostgreSQL 19's `REPACK` reorganizes a table and reclaims disk space. Use `REPACK (CONCURRENTLY) public.events;` to keep the table available for reads and writes during the repack.

## Autovacuum and parallel vacuum

### Autovacuum worker slots

*Source batch: `18.0`.*

`autovacuum_worker_slots` reserves capacity at server start. Adjust `autovacuum_max_workers` at runtime up to that slot count. Use `autovacuum_vacuum_max_threshold` to cap the dead-tuple threshold calculated for large tables.

### Parallel autovacuum and prioritization

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Use `autovacuum_max_parallel_workers` to control parallel index vacuuming by autovacuum. Autovacuum now scores tables to determine their priority.

### Parallel vacuum cost limit

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

The leader and workers in a parallel `VACUUM` now share `vacuum_cost_limit` when cost-based delay is enabled. Tune the limit for the operation as a whole.

## I/O, relation extension, and caches

### I/O worker configuration

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Remove `io_workers` from configurations carried forward to PostgreSQL 19. Four settings replace it as part of automatic I/O worker scaling. [I/O worker settings](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-PERFORMANCE)

### Asynchronous I/O controls

*Source batch: `18.0`.*

`io_combine_limit` sets the I/O combine limit and `io_max_combine_limit` caps it. Both `effective_io_concurrency` and `maintenance_io_concurrency` now default to `16` and accept positive values on systems without `fadvise()`. Inspect outstanding asynchronous I/O in `pg_aios`.

### Relation file extension

*Source batch: `17.0`.*

From 17.8, set `file_extend_method = write_zeros` to extend relation files by writing zeroes, which preserves Btrfs compression and works around spurious `ENOSPC` from `posix_fallocate()` on older XFS kernels.

### SLRU cache sizing

*Source batch: `17.0`.*

Configure the caches with `commit_timestamp_buffers`, `multixact_member_buffers`, `multixact_offset_buffers`, `notify_buffers`, `serializable_buffers`, `subtransaction_buffers`, and `transaction_buffers`. The automatic sizes for the commit timestamp, subtransaction, and transaction caches scale with `shared_buffers`.
