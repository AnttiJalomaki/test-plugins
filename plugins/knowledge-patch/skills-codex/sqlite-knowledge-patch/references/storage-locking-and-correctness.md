# Storage, Locking, and Correctness

## Blocking locks and timeout coordination

### Timeout for blocking database locks (batch `3.50.0`)

On builds that support blocking locks, `sqlite3_setlk_timeout()` sets their timeout independently of `sqlite3_busy_timeout()`. In 3.50.1, the blocking timeout also applies when opening a snapshot transaction or waiting for another process to finish recovery. [API reference](https://www.sqlite.org/c3ref/setlk_timeout.html)

### Connection mutex for `sqlite3_setlk_timeout()` (batch `3.50.2`)

`sqlite3_setlk_timeout()` now holds the database connection mutex while setting the timeout, synchronizing the change with other operations that use the same mutex.

### POSIX lock detection deadlock (batch `3.51.0`)

SQLite 3.51.2 fixes a deadlock in the detection added in 3.51.0 for POSIX advisory locks released by `close()`. [POSIX locking reference](https://www.sqlite.org/howtocorrupt.html#posix_close_bug)

### Busy callbacks for reserved locks

SQLite 3.0.5 beta introduced `-DSQLITE_BUSY_RESERVED_LOCK` to make the busy handler run when a connection encounters contention for a `RESERVED` lock.

## Transactions, checkpoints, and WAL recovery

### Immediate and exclusive transactions with read-only attachments

From 3.34.0, `BEGIN IMMEDIATE` and `BEGIN EXCLUSIVE` can start with one or more read-only database files attached. [Transaction modes](https://www.sqlite.org/lang_transaction.html#immediate)

### Pending reads through `ROLLBACK`

SQLite 3.8.7.2 allows pending reads to continue through `ROLLBACK` if it leaves the schema unchanged. If rollback changes the schema, stepping an affected statement can return `SQLITE_ABORT` or `SQLITE_ABORT_ROLLBACK`. [Transaction reference](https://www.sqlite.org/lang_transaction.html)

### Deferring foreign-key `RESTRICT` checks

From 3.12.0, `PRAGMA defer_foreign_keys=ON` also suppresses the immediate check imposed by `ON DELETE RESTRICT` or `ON UPDATE RESTRICT`. The foreign key must still be satisfied at commit. [Deferral pragma](https://www.sqlite.org/pragma.html#pragma_defer_foreign_keys) · [Foreign-key actions](https://www.sqlite.org/foreignkeys.html#fk_actions)

### WAL checkpoint status (batch `3.51.0`)

Use the `NOOP` checkpoint mode to report the WAL frame count and the number of frames already checkpointed. From C, pass `SQLITE_CHECKPOINT_NOOP` to `sqlite3_wal_checkpoint_v2()`. [PRAGMA reference](https://www.sqlite.org/pragma.html#pragma_wal_checkpoint) · [C API reference](https://www.sqlite.org/c3ref/wal_checkpoint_v2.html)

```sql
PRAGMA wal_checkpoint=NOOP;
```

### Interrupting an active checkpoint

From 3.16.0, `sqlite3_interrupt()` can interrupt an in-progress WAL checkpoint on the connection. [Interrupt API](https://www.sqlite.org/c3ref/interrupt.html) · [WAL checkpoints](https://www.sqlite.org/wal.html#ckpt)

### Truncating a fully checkpointed WAL

From 3.8.8.2, a successful `sqlite3_wal_checkpoint_v2()` in `SQLITE_CHECKPOINT_TRUNCATE` mode truncates the WAL file even when there are no frames left to checkpoint. [Checkpoint API](https://www.sqlite.org/c3ref/wal_checkpoint_v2.html)

### WAL checksums after savepoint rollback (batch `3.50.2`)

SQLite avoids writing WAL frames without checksums when a savepoint is rolled back after dirty pages have already spilled to the WAL. [Forum report](https://sqlite.org/forum/forumpost/b490f726db)

### WAL reset corruption (batch `3.51.0`)

SQLite 3.51.3 fixes a database corruption bug during WAL reset. [WAL reset bug](https://www.sqlite.org/wal.html#walresetbug)

### Master journal syncing with `synchronous=OFF`

From SQLite 3.2.5, `PRAGMA synchronous=OFF` skips syncing the master journal for transactions spanning attached databases as well as each database's rollback journal.

### Full sync in early Mac OS X builds

SQLite 3.1.4 gated the Mac OS X full-sync path on `PRAGMA synchronous=FULL`. SQLite 3.1.5 corrected the `F_FULLFSYNC` ioctl constant used by that path.

## Database copies and size boundaries

### Reserved bytes in `VACUUM INTO` (batch `3.53.0`)

With URI filenames enabled, put `reserve=N` in the destination URI to set the number of reserved bytes per page in the copy. The range is 0 through 255. [VACUUM INTO reference](https://www.sqlite.org/lang_vacuum.html#vacuuminto) · [Reserved bytes](https://www.sqlite.org/fileformat2.html#resbyte)

```sql
VACUUM INTO 'file:copy.db?reserve=32';
```

### Synchronizing `VACUUM INTO` output

From 3.40.0, `VACUUM INTO` honors `PRAGMA synchronous`. The connection's synchronous setting therefore matters when using `VACUUM INTO` to make a durable copy. [VACUUM INTO](https://www.sqlite.org/lang_vacuum.html#vacuuminto) · [Synchronous pragma](https://www.sqlite.org/pragma.html#pragma_synchronous)

### Databases near the maximum size (batch `3.50.2`)

SQLite fixes a stack overflow that could occur when a database was within 60 pages of its maximum size.

## VFS behavior, browser storage, and paths

### Read-only opens in the JavaScript OPFS VFS (batch `3.47.0`)

The JavaScript/WASM `opfs` VFS correctly honors `mode=ro` when opening a database.

### OPFS SAHPool database compatibility (batch `3.50.0`)

SQLite 3.50.0 can open OPFS SAHPool databases created by earlier releases. Databases created by the 3.50.0 or later SAHPool VFS require a VFS at least as new as 3.50.0.

### Web Locks for OPFS in WASM (batch `3.53.0`)

The `opfs-wl` VFS uses Web Locks for OPFS database locking. Select it with `vfs=opfs-wl` on browsers that provide `Atomics.waitAsync()`. [SQLite 3.53.0 release notes](https://sqlite.org/releaselog/3_53_0.html)

### Hot journal recovery with `unix-dotfile` (batch `3.47.0`)

The `unix-dotfile` VFS correctly rolls back hot journals.

### Subpage reads in custom VFSes (batch `3.47.0`)

SQLite 3.47.1 adds `SQLITE_IOCAP_SUBPAGE_READ` for VFS implementations to advertise support for subpage reads. This addresses compatibility issues from the switch to default-enabled `SQLITE_DIRECT_OVERFLOW_READ` in 3.45.0.

### `SQLITE_FCNTL_NULL_IO` file control (batch `3.48.0-update-2`)

SQLite 3.48.0 adds `SQLITE_FCNTL_NULL_IO` to the file-control opcodes for `sqlite3_file_control()`. [File-control reference](https://www.sqlite.org/c3ref/c_fcntl_begin_atomic_write.html#sqlitefcntlnullio)

### Implementing pragmas in a custom VFS

From 3.7.11, a VFS can implement new pragmas or override built-in pragmas by handling `SQLITE_FCNTL_PRAGMA` in its `xFileControl()` method. [File-control opcode](https://www.sqlite.org/c3ref/c_fcntl_begin_atomic_write.html#sqlitefcntlpragma)

### Symbolic links in Unix database paths

From 3.39.0, the Unix VFS canonicalizes database paths by resolving symbolic links. Passing `SQLITE_OPEN_NOFOLLOW` to `sqlite3_open_v2()` rejects a link anywhere in the path, including a parent directory. [Open flags](https://www.sqlite.org/c3ref/c_open_autoproxy.html)

## In-memory databases, serialization, and temporary storage

### Serialization build defaults

From 3.36.0, `sqlite3_serialize()` and `sqlite3_deserialize()` are built by default. Use `-DSQLITE_OMIT_DESERIALIZE` to exclude them. Builds from 3.23.0 through 3.35.x required `-DSQLITE_ENABLE_DESERIALIZE`. [Omit option](https://www.sqlite.org/compile.html#omit_deserialize) · [Enable option](https://www.sqlite.org/compile.html#enable_deserialize)

### Sharing a `memdb` database

From 3.36.0, connections in the same process can share a `memdb` database when the database name starts with `/`. With URI filenames enabled, run the same attachment on each connection. [URI filenames](https://www.sqlite.org/uri.html)

```sql
ATTACH 'file:/shared?vfs=memdb' AS shared;
```

### Size limits for deserialized databases

From 3.27.0, use `SQLITE_FCNTL_SIZE_LIMIT` to configure the upper size bound of a database opened with `sqlite3_deserialize()`. The default is 1 GiB and can be overridden with the global `SQLITE_CONFIG_MEMDB_MAXSIZE` option or the `SQLITE_MEMDB_DEFAULT_MAXSIZE` build option. [File control](https://www.sqlite.org/c3ref/c_fcntl_begin_atomic_write.html#sqlitefcntlsizelimit) · [Global configuration](https://www.sqlite.org/c3ref/c_config_covering_index_scan.html#sqliteconfigmemdbmaxsize)

### Temporary storage settings in SQLite 2

SQLite 2.8.14 makes `PRAGMA temp_store` and `PRAGMA default_temp_store` effective. It also adds the `sqlite_temp_directory` global for choosing the directory used for temporary files.

## File compatibility and legacy storage

### Selecting the legacy database file format

From 3.31.0, `PRAGMA legacy_file_format` is a no-op. Use `SQLITE_DBCONFIG_LEGACY_FILE_FORMAT` with `sqlite3_db_config()` when writing files for legacy readers. [Connection configuration](https://www.sqlite.org/c3ref/c_dbconfig_defensive.html#sqlitedbconfiglegacyfileformat)

### File compatibility with `SQLITE_ENABLE_NULL_TRIM`

Building with `-DSQLITE_ENABLE_NULL_TRIM` can shrink database files written by SQLite 3.17.0 or later. Older SQLite readers may be unable to open files written with this option. [Build option](https://www.sqlite.org/compile.html#enable_null_trim)

### Byte order of SQLite 2 database files

From SQLite 2.6.3, the library can read and write both big-endian and little-endian SQLite 2 databases. This lets applications move those files between machines with different byte orders.

### Automatic SQLite 2.6 file conversion

Opening a database created by SQLite 2.5.6 or earlier with SQLite 2.6.0 or a later 2.x library automatically and irreversibly converts the old index format. Open a backup copy if an older reader still needs the original file.

### Relative database paths and `chdir()`

From SQLite 2.7.4, `sqlite_open()` remembers the full path even if called with a relative filename. The connection can continue using the database after the process changes its working directory.

### GDBM and `memory:` databases from SQLite 1

SQLite 1.x provided a GDBM backend and a `memory:` backend. SQLite 2.0 removed both drivers, so opening old GDBM-backed files requires a build that still includes the GDBM driver.

### Integrity-check pragma in early SQLite 2

SQLite 2.4.0 renamed `PRAGMA sanity_check` to `PRAGMA integrity_check` and made it available in all builds.

## Query result and optimizer correctness

### Results of queries using `IN` (batch `3.47.0`)

SQLite 3.47.1 fixes incorrect results for some `IN` queries affected by the new optimizations in 3.47.0.

### DISTINCT results with the count-of-view optimization (batch `3.49.0`)

SQLite 3.49.2 fixes incorrect results for queries with `DISTINCT` when the count-of-view optimization applies.

### IN results when using a UNIQUE constraint (batch `3.49.0`)

SQLite 3.49.2 fixes incorrect results that could occur when an `IN` operator uses a `UNIQUE` constraint that includes the table's primary-key column.

### Memory error in the `NOT NULL` optimization (batch `3.49.2`)

SQLite 3.49.2 fixes a memory error that could occur in the `NOT NULL` optimization introduced in 3.40.0.

### `IS` constraints in `RIGHT JOIN` queries (batch `3.50.2`)

SQLite corrects query results when transitive `IS` constraints are applied to a `RIGHT JOIN`.

### Results of queries using `AND` (batch `3.50.3`)

SQLite 3.50.3 fixes incorrect query results caused by over-optimizing an `AND` expression. [Forum report](https://sqlite.org/forum/forumpost/f4878de3e7dd4764)

### Nested EXISTS query results (batch `3.51.0`)

SQLite 3.51.1 fixes incorrect results in nested `EXISTS` queries affected by the new optimizer. SQLite 3.51.2 fixes additional problems in the `EXISTS`-to-join optimization.
