# Server, InnoDB, and Resource Sizing

## Sizing from memory and CPU limits

### Container-aware sizing

Attribution: `9.2-9.3`.

In 9.3, container CPU limits drive defaults for `innodb_buffer_pool_instances`, `innodb_page_cleaners`, `innodb_purge_threads`, `innodb_read_io_threads`, `innodb_parallel_read_threads`, and `innodb_log_writer_threads`, while the memory limit drives `temptable_max_ram`. With `--innodb-dedicated-server`, CPU limits also size `innodb_redo_log_capacity` and memory limits size `innodb_buffer_pool_size`.

### Server sizing controls

Attribution: `9.4-9.6`.

In 9.4, `server_memory` caps the physical memory figure used to calculate configuration defaults, and `back_log` defaults to `10000`. In 9.6, the startup option `--container-aware=OFF` disables detection and use of container CPU and memory limits.

### CPU sizing under cpuset

Attribution: `9.7.0`.

The server now accounts for cpuset cgroup restrictions when calculating the number of logical CPUs available for auto-sizing.

## Buffering, log writers, and worker threads

### InnoDB change-buffer defaults

Attribution: `9.4-9.6`.

`innodb_change_buffer_max_size` defaults to `5` percent of the buffer pool in 9.4, and `innodb_change_buffering` defaults to `ALL` in 9.5.

### InnoDB log-writer default

Attribution: `9.4-9.6`.

In 9.5, when `innodb_log_writer_threads` is unset, it turns on above 32 logical CPUs with binary logging enabled or above 4 with binary logging disabled.

### Hardware-derived Thread Pool defaults

Attribution: `9.4-9.6`.

In 9.5, the Thread Pool uses available vCPUs to configure `thread_pool_size`, `thread_pool_max_transactions_limit`, `thread_pool_query_threads_per_group`, `thread_pool_algorithm`, and `thread_pool_max_unused_threads`. It validates settings and logs a warning when it corrects a value.

### Thread Pool unused-thread default

Attribution: `9.7.2`.

The default for `thread_pool_max_unused_threads` increases from `2` to `32`.

## Table changes and indexing

### Empty-table column changes

Attribution: `9.2-9.3`.

In 9.2, InnoDB defaults to `INPLACE` for `ALTER TABLE` with `ADD COLUMN` or `DROP COLUMN` on an empty table. These default operations no longer increment the row version.

### Dropping a column on a table with virtual columns

Attribution: `9.7.0`.

`ALTER TABLE ... DROP COLUMN ... LOCK=NONE` now works on tables with virtual columns.

### InnoDB DDL row-size checks

Attribution: `2026-10-mysql-release-notes`.

Most `CREATE TABLE` and `ALTER TABLE` operations use legacy row-size validation again. `ALTER TABLE ... ALGORITHM=INSTANT` uses the stricter calculation for large default values.

### MeCab full-text indexing warnings

Attribution: `2026-10-mysql-release-notes`.

Deferred MeCab tokenization failures now produce client warnings on `INSERT` and `UPDATE`, including in autocommit. The row can still commit with missing or partial FULLTEXT index entries.

## Redo-log and purge diagnostics

### InnoDB redo-log diagnostics

Attribution: `9.4-9.6`.

In 9.6, update log collectors to match `ER_IB_WRN_REDO_DISABLED_INFO` (with the current LSN) and `ER_IB_MSG_LOG_WRITER_WAIT_ON_NEW_LOG_FILE_INFO` (with capacity and use) in place of the earlier codes without `_INFO`. InnoDB monitor output also reports redo-log capacity.

### InnoDB purge-lag warnings

Attribution: `2026-10-mysql-release-notes`.

The error log warns when the history-list length crosses `innodb_max_purge_lag` and when purge lag begins delaying DML.
