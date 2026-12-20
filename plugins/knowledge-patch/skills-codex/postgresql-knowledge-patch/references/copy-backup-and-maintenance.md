# COPY, Backup, and Maintenance

## COPY and restore compatibility

### Standard string syntax and old dumps
Version boundary: Changed in 19.0

The server keeps `standard_conforming_strings` on and removes `escape_string_warning`, while clients still support servers with `standard_conforming_strings = off`. Dumps made with pre-19 `pg_dump` or `pg_dumpall` and `standard_conforming_strings = off` will fail to load correctly into 19 and later, so users should use 19 or later dump tools or set `standard_conforming_strings = on` when creating dumps.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### CSV end markers
Version boundary: Changed in 18.0

Server-side `COPY FROM` no longer treats `\.` in a CSV file as end of input. Where that marker still applies, including CSV read from `STDIN` by psql, it must appear alone on its line, and older psql clients may encounter `\copy` problems with an 18 server.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### System columns in COPY filters
Version boundary: Changed in 19.0

The `WHERE` clause of `COPY FROM` cannot reference system columns.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Restricted psql restores
Version boundary: Added in 17.6

`pg_dump` emits `\restrict` before data from the source server in SQL restore scripts. In `psql`, restricted mode blocks subsequent meta-commands while it is active.

Source: postgres-17.6.md

### JSON export with `COPY`
Version boundary: unversioned, documented as of 2026-12-21

`COPY TO` supports JSON output, for example `COPY (SELECT 1 AS id) TO STDOUT WITH (FORMAT json);`.

Source: <https://www.postgresql.org/about/featurematrix/>

## Base backups

### Client decompression in `pg_basebackup`
Version boundary: unversioned, documented as of 2026-12-20

`pg_basebackup` supports compressing a backup on the server and decompressing it on the client.

Source: <https://www.postgresql.org/about/featurematrix/>

## Storage and table maintenance

### I/O worker configuration
Version boundary: Removed in 19.0

Four new settings replace `io_workers`, and the number of I/O worker processes can scale automatically.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Relation file extension method
Version boundary: Added in 17.8

Set `file_extend_method = write_zeros` to extend relation files by writing zero blocks. This avoids `posix_fallocate()` disabling Btrfs compression or causing spurious `ENOSPC` on XFS with older Linux kernels.

Source: <https://www.postgresql.org/docs/17/release-17-8.html>

### SLRU buffer configuration
Version boundary: Added in 17.0

Configure individual SLRU caches with `commit_timestamp_buffers`, `multixact_member_buffers`, `multixact_offset_buffers`, `notify_buffers`, `serializable_buffers`, `subtransaction_buffers`, and `transaction_buffers`. The commit timestamp, subtransaction, and transaction buffer defaults scale automatically with `shared_buffers`.

Source: postgres-17.0.md

### Cost-based delay for parallel vacuum
Version boundary: Changed in 19.0

When cost-based delay is enabled for parallel `VACUUM`, the leader and all workers share the `vacuum_cost_limit` budget.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Autovacuum workers and table priority
Version boundary: Added in 19.0

`autovacuum_max_parallel_workers` controls parallel autovacuum of table indexes. Autovacuum uses a scoring system to prioritize tables.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Concurrent table repacking
Version boundary: Added in 19.0

`REPACK` reclaims disk space and reorganizes table contents. The `CONCURRENTLY` option allows reads and writes to continue during repacking.

```sql
REPACK (CONCURRENTLY) orders;
```

Source: <https://www.postgresql.org/docs/19/release-19.html>
