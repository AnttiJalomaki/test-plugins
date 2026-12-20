# Storage, Locking, and Correctness

## WAL checkpoints and integrity

### Truncating a WAL with no checkpoint work
Version boundary: Changed in 3.8.8.2

`sqlite3_wal_checkpoint_v2()` with `SQLITE_CHECKPOINT_TRUNCATE` truncates the WAL file even when there are no frames left to checkpoint.

Source: <https://www.sqlite.org/changes.html>

### Interrupting an active WAL checkpoint
Version boundary: Changed in 3.16.0

`sqlite3_interrupt()` can interrupt a checkpoint already in progress.

Source: <https://www.sqlite.org/changes.html>

### WAL checksums after savepoint rollback
Version boundary: Changed in 3.50.2

If dirty pages have already spilled into the write-ahead log when a savepoint is rolled back, SQLite avoids writing WAL frames without checksums.

Source: <https://sqlite.org/releaselog/3_50_2.html>

### WAL status without a checkpoint
Version boundary: Added in 3.51.0

Use `PRAGMA wal_checkpoint=NOOP;` to obtain WAL checkpoint status without running a checkpoint. Pass `SQLITE_CHECKPOINT_NOOP` as the mode to `sqlite3_wal_checkpoint_v2()` for the C equivalent.

Source: <https://www.sqlite.org/changes.html>

### WAL-reset database corruption
Version boundary: Changed in 3.51.3

SQLite fixes a bug that could corrupt a database when resetting its write-ahead log (WAL).

Source: <https://sqlite.org/releaselog/3_51_3.html>

### Database integrity checks
Version boundary: Changed in 3.55.0

`PRAGMA integrity_check` now detects surplus entries in partial indexes. `PRAGMA quick_check` now detects out-of-order primary keys in `WITHOUT ROWID` tables.

Source: <https://www.sqlite.org/changes.html>

## Locking, transactions, and rollback

### Blocking-lock timeout
Version boundary: Added in 3.50.0

On builds that support blocking locks, `sqlite3_setlk_timeout()` sets their timeout independently of the timeout set by `sqlite3_busy_timeout()`.

Source: <https://www.sqlite.org/changes.html>

### Blocking locks during snapshot open and recovery
Version boundary: Changed in 3.50.1

`sqlite3_setlk_timeout()` now applies to blocking locks when opening a snapshot transaction and when another process running recovery blocks the connection.

Source: <https://www.sqlite.org/changes.html>

### Database mutex for `sqlite3_setlk_timeout()`
Version boundary: Changed in 3.50.2

`sqlite3_setlk_timeout()` now holds the database connection mutex while setting the blocking-lock timeout.

Source: <https://sqlite.org/releaselog/3_50_2.html>

### Database corruption resistance when POSIX locks are broken
Version boundary: Changed in 3.51.0

SQLite is more resistant to database corruption when an application breaks POSIX advisory locks with `close()`.

Source: <https://sqlite.org/releaselog/3_51_0.html>

### Deadlock in POSIX lock detection
Version boundary: Changed in 3.51.2

SQLite fixes a deadlock in the detection logic introduced in 3.51.0 for POSIX advisory locks broken by an application's `close()` call.

Source: <https://sqlite.org/releaselog/3_51_2.html>

### Immediate and exclusive transactions with read-only attachments
Version boundary: Changed in 3.34.0

`BEGIN IMMEDIATE` and `BEGIN EXCLUSIVE` work even when one or more attached database files are read-only.

Source: <https://www.sqlite.org/changes.html>

### Pending reads through `ROLLBACK`
Version boundary: Changed in 3.8.7.2

Pending reads can continue through a `ROLLBACK` as long as it leaves the schema unchanged. If it changes the schema, pending queries still fail with `SQLITE_ABORT` or `SQLITE_ABORT_ROLLBACK`.

Source: <https://www.sqlite.org/changes.html>

### Busy handler for RESERVED lock contention
Version boundary: Added in 3.0.5 beta

Build with `-DSQLITE_BUSY_RESERVED_LOCK` to invoke the busy handler when there is contention for a RESERVED lock.

Source: <https://www.sqlite.org/changes.html>

### Transactions on the GDBM backend
Version boundary: Added in 1.0.28

SQLite 1.0.28 added limited transactions that lock tables on the GDBM backend, with no rollback or atomic commit support at that point.

Source: <https://www.sqlite.org/changes.html>

## Journal and file synchronization

### Built-in defaults for `synchronous`
Version boundary: Changed in 3.12.0

Build with `SQLITE_DEFAULT_SYNCHRONOUS` to set the default synchronous level and `SQLITE_DEFAULT_WAL_SYNCHRONOUS` to set the WAL default. `SQLITE_DEFAULT_SYNCHRONOUS` replaces `SQLITE_EXTRA_DURABLE`, which is no longer supported.

Source: <https://www.sqlite.org/changes.html>

### Statement journal spill threshold
Version boundary: Added in 3.12.0

SQLite holds a statement journal in memory until its size exceeds the spill threshold. Set the threshold at compile time with `SQLITE_STMTJRNL_SPILL` or at startup with a call such as `sqlite3_config(SQLITE_CONFIG_STMTJRNL_SPILL, 65536)`.

Source: <https://www.sqlite.org/changes.html>

### Master journal syncing
Version boundary: Changed in 3.2.5

`PRAGMA synchronous=OFF;` disables syncing for the master journal as well as for ordinary rollback journals.

Source: <https://www.sqlite.org/changes.html>

### Full-sync ioctl on Mac OS X
Version boundary: Changed in 3.1.4

SQLite disables the Mac OS X full-sync ioctl when `PRAGMA synchronous` is set to a value other than `FULL`. SQLite 3.1.5 corrected the ioctl name to `F_FULLFSYNC`.

Source: <https://www.sqlite.org/changes.html>

### Hot-journal recovery in the `unix-dotfile` VFS
Version boundary: Changed in 3.47.0

SQLite corrects hot-journal rollback in the seldom-used `unix-dotfile` VFS.

Source: <https://www.sqlite.org/releaselog/3_47_0.html>

### Recovery notices in the SQLite log
Version boundary: Changed in 3.7.17

SQLite logs rollback recovery as `SQLITE_NOTICE_RECOVER_ROLLBACK`. WAL recovery now uses `SQLITE_NOTICE_RECOVER_WAL` in place of `SQLITE_OK`.

Source: <https://www.sqlite.org/changes.html>

## Database copies and serialization

### Synchronous writes for `VACUUM INTO`
Version boundary: Changed in 3.40.0

`VACUUM INTO` honors the `PRAGMA synchronous` setting when writing the destination database.

Source: <https://www.sqlite.org/changes.html>

### Reserved bytes in `VACUUM INTO`
Version boundary: Changed in 3.53.0

When the target is a URI filename, `reserve=N` sets the reserved bytes per page in the copy. `N` can range from 0 to 255. For example, `VACUUM INTO 'file:copy.db?reserve=32';` sets the reserve to 32 bytes.

Source: <https://www.sqlite.org/changes.html>

### Size limits for deserialized in-memory databases
Version boundary: Added in 3.27.0

Use the `SQLITE_FCNTL_SIZE_LIMIT` file control to set the maximum size of an in-memory database created by `sqlite3_deserialize()`. The default limit is 1 GiB and can be changed through `SQLITE_CONFIG_MEMDB_MAXSIZE` or the `SQLITE_MEMDB_DEFAULT_MAXSIZE` compile-time option.

Source: <https://www.sqlite.org/changes.html>

### Serialization read errors
Version boundary: Changed in 3.55.0

`sqlite3_serialize()` returns `NULL` if an I/O error occurs while it reads a file-based database.

Source: <https://www.sqlite.org/changes.html>

## File sizes and format compatibility

### Database resizing through `sqlite_dbpage`
Version boundary: Changed in 3.47.0

An `INSERT` into `sqlite_dbpage` can grow or shrink the database file.

Source: <https://www.sqlite.org/changes.html>

### Databases near the maximum size
Version boundary: Changed in 3.50.2

SQLite fixes a stack overflow that could occur when a database was within 60 pages of its maximum size.

Source: <https://sqlite.org/releaselog/3_50_2.html>

### File compatibility with `SQLITE_ENABLE_NULL_TRIM`
Version boundary: Added in 3.17.0

The optional `SQLITE_ENABLE_NULL_TRIM` build flag can make database files smaller for some applications, at the risk of incompatibility with older SQLite versions.

Source: <https://www.sqlite.org/changes.html>

### Maximum database page size in custom builds
Version boundary: Changed in 3.7.1

SQLite silently ignores the `SQLITE_MAX_PAGE_SIZE` build option. The maximum increased from 32 KiB to a fixed 64 KiB.

Source: <https://www.sqlite.org/changes.html>

### Database files across byte orders
Version boundary: Changed in 2.6.3

SQLite can read and write both little-endian and big-endian database files, so a file can be moved between machines with different byte orders.

Source: <https://www.sqlite.org/changes.html>

### Automatic database format conversion
Version boundary: Changed in 2.6.0

Starting in 2.6.0, the SQLite 2 library automatically and irreversibly converts database files created by 2.5.6 or earlier when opening them. Make backup copies before opening older files with 2.6.0.

Source: <https://www.sqlite.org/changes.html>

### In-memory driver in SQLite 1
Version boundary: Added in 1.0.14

Open `memory:` as the database name to use the in-memory driver. The memory and GDBM drivers were removed in 2.0-alpha-2.

Source: <https://www.sqlite.org/changes.html>

## VFS file controls and paths

### VFS capability for subpage reads
Version boundary: Added in 3.47.1

SQLite adds `SQLITE_IOCAP_SUBPAGE_READ` to address problems on some non-standard VFSes after `SQLITE_DIRECT_OVERFLOW_READ` became the default in 3.45.0.

Source: <https://www.sqlite.org/changes.html>

### `SQLITE_FCNTL_NULL_IO` file control
Version boundary: Added in 3.48.0

SQLite defines the `SQLITE_FCNTL_NULL_IO` file-control opcode.

Source: <https://www.sqlite.org/changes.html>

### Symbolic links in Unix database paths
Version boundary: Changed in 3.39.0

On Unix, SQLite resolves all symbolic links in a database path before opening the file. With `SQLITE_OPEN_NOFOLLOW`, the open fails if any component of the path is a symbolic link.

Source: <https://www.sqlite.org/changes.html>

### URI parameters on journal and WAL filenames
Version boundary: Changed in 3.31.0

`sqlite3_uri_parameter()` accepts rollback-journal and WAL filenames as well as database filenames.

Source: <https://www.sqlite.org/changes.html>

### Implementing PRAGMAs in a custom VFS
Version boundary: Added in 3.7.11

A VFS can handle the `SQLITE_FCNTL_PRAGMA` file control to add PRAGMAs or override built-in ones.

Source: <https://www.sqlite.org/changes.html>

### Default memory-mapping ceiling
Version boundary: Changed in 3.55.0

The default value of the `SQLITE_MAX_MMAP_SIZE` build option rises to 64 GiB.

Source: <https://www.sqlite.org/changes.html>

## JavaScript and WASM VFSes

### Read-only mode in the JavaScript OPFS VFS
Version boundary: Changed in 3.47.0

The JavaScript/WASM `opfs` VFS handles `mode=ro` correctly.

Source: <https://www.sqlite.org/changes.html>

### OPFS SAHPool downgrade compatibility
Version boundary: Changed in 3.50.0

Older OPFS SAHPool VFS versions cannot read databases created in that VFS by SQLite 3.50.0 or later. SQLite 3.50.0 can still open existing databases created by older versions of the VFS.

Source: <https://www.sqlite.org/changes.html>

### Web Locks VFS for JavaScript/WASM
Version boundary: Added in 3.53.0

The `opfs-wl` VFS provides the same functionality as `opfs` and uses Web Locks, which can provide fairer lock sharing. It requires `Atomics.waitAsync()` and therefore needs newer browsers than `opfs`.

Source: <https://www.sqlite.org/changes.html>
