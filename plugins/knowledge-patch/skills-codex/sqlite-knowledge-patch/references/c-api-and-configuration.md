# C APIs and Configuration

## Preparing SQL, setting limits, and tracing

### Preparing SQL for validation without log warnings
Version boundary: Added in 3.48.0

Pass `SQLITE_PREPARE_DONT_LOG` to `sqlite3_prepare_v3()` to suppress error-log warnings for ill-formed SQL while checking whether a statement prepares successfully.

```c
sqlite3_stmt *stmt = NULL;
int rc = sqlite3_prepare_v3(db, sql, -1, SQLITE_PREPARE_DONT_LOG, &stmt, NULL);
sqlite3_finalize(stmt);
```

Source: <https://www.sqlite.org/changes.html>

### Detecting incomplete SQL input
Version boundary: Added in 3.54.0

SQLite exposes `sqlite3_incomplete()` for checking incomplete SQL input. The CLI uses it to manage its prompts.

Source: <https://www.sqlite.org/releaselog/current.html>

### Minimum `SQLITE_LIMIT_LENGTH`
Version boundary: Changed in 3.48.0

The minimum allowed value of `SQLITE_LIMIT_LENGTH` rises from 1 to 30.

Source: <https://www.sqlite.org/changes.html>

### Configurable parser depth limit
Version boundary: Added in 3.53.0

Use `SQLITE_LIMIT_PARSER_DEPTH` with `sqlite3_limit()` to control the SQL parser depth limit for a connection.

Source: <https://www.sqlite.org/changes.html>

### Schema and trigger-step limits
Version boundary: Added in 3.54.0

`sqlite3_limit()` accepts `SQLITE_LIMIT_SCHEMA` and `SQLITE_LIMIT_TRIGGER_STEPS`. For example, `sqlite3_limit(db, SQLITE_LIMIT_TRIGGER_STEPS, 1000)` sets the trigger-step limit on `db`.

Source: <https://www.sqlite.org/releaselog/current.html>

### Limit on common table expressions
Version boundary: Added in 3.55.0

Use `sqlite3_limit(db, SQLITE_LIMIT_CTES, 10)` to set a common table expression limit on `db`. The limit helps protect applications that accept untrusted SQL.

Source: <https://www.sqlite.org/changes.html>

### Expression depth counts subqueries and generated columns
Version boundary: Changed in 3.55.0

`SQLITE_LIMIT_EXPR_DEPTH` now also counts nested subqueries and chains of generated columns.

Source: <https://www.sqlite.org/changes.html>

### Nested SQL in trace output
Version boundary: Changed in 3.18.0

In `sqlite3_trace_v2()` output, nested SQL statements should always begin with the `--` comment marker.

Source: <https://www.sqlite.org/changes.html>

### VDBE tracing from C
Version boundary: Added in 3.55.0

`sqlite3_db_config()` accepts `SQLITE_DBCONFIG_VDBE_TRACE` as an alternative to `PRAGMA vdbe_trace`.

Source: <https://www.sqlite.org/changes.html>

## Connection settings and authorization

### Connection settings for ATTACH and SQL comments
Version boundary: Added in 3.49.0

The `sqlite3_db_config()` options `SQLITE_DBCONFIG_ENABLE_ATTACH_CREATE`, `SQLITE_DBCONFIG_ENABLE_ATTACH_WRITE`, and `SQLITE_DBCONFIG_ENABLE_COMMENTS` all default to on. The call below disallows creating a database file through `ATTACH` on the connection.

```c
int enabled;
int rc = sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_ATTACH_CREATE, 0, &enabled);
```

Source: <https://www.sqlite.org/changes.html>

### Comments in stored schemas
Version boundary: Changed in 3.50.0

When `SQLITE_DBCONFIG_ENABLE_COMMENTS` is off, comments are blocked only in new SQL. SQLite still allows comments when reading SQL from a pre-existing `sqlite_schema` table.

Source: <https://www.sqlite.org/changes.html>

### TEMP triggers and views under connection-level controls
Version boundary: Changed in 3.35.0

`SQLITE_DBCONFIG_ENABLE_TRIGGER` and `SQLITE_DBCONFIG_ENABLE_VIEW` control their respective objects in `main` and attached database schemas. TEMP triggers and views are always allowed.

Source: <https://www.sqlite.org/changes.html>

### Authorizer callbacks during schema reparsing
Version boundary: Changed in 3.14

SQLite disables the authorizer callback while reparsing the schema.

Source: <https://www.sqlite.org/changes.html>

### Authorizing functions in column defaults
Version boundary: Changed in 3.54.0

SQLite invokes the authorizer callback for SQL functions in `CREATE TABLE` default clauses when the statement is issued and when the default value is used. Reading the schema at database open skips this callback for defaults.

Source: <https://www.sqlite.org/releaselog/current.html>

## Functions, values, and metadata

### Registering functions with prepared statements present
Version boundary: Changed in 3.0.8

You can register a new user-defined SQL function with `sqlite3_create_function()` while one or more prepared statements already exist.

Source: <https://www.sqlite.org/changes.html>

### Added-column defaults in preupdate hooks
Version boundary: Changed in 3.47.0

Preupdate hooks recognize non-NULL defaults on columns added with `ALTER TABLE ADD COLUMN`.

Source: <https://www.sqlite.org/changes.html>

### Encoding flag for zero-terminated UTF-8
Version boundary: Added in 3.53.0

Pass `SQLITE_UTF8_ZT` as the encoding argument to `sqlite3_bind_text64()` or `sqlite3_result_text64()` when the value is zero-terminated UTF-8.

Source: <https://www.sqlite.org/changes.html>

### Returning string-builder results
Version boundary: Added in 3.54.0

C extensions can use `sqlite3_result_str()` to return a string built with `sqlite3_str` as a SQL function result.

Source: <https://www.sqlite.org/releaselog/current.html>

### Connection error messages from extensions
Version boundary: Added in 3.51.0

Extensions can set a database connection's error message with `sqlite3_set_errmsg()`.

Source: <https://www.sqlite.org/changes.html>

### Checking table existence with column metadata
Version boundary: Changed in 3.8.8

Pass a `NULL` column name to `sqlite3_table_column_metadata()` to check for a table’s existence. The API also gained `WITHOUT ROWID` support and became available in default builds without `SQLITE_ENABLE_COLUMN_METADATA`.

Source: <https://www.sqlite.org/changes.html>

## Library configuration and status

### Log and page-cache configuration after initialization
Version boundary: Changed in 3.42.0

`sqlite3_config()` accepts `SQLITE_CONFIG_LOG` and `SQLITE_CONFIG_PCACHE_HDRSZ` after `sqlite3_initialize()` has run.

Source: <https://www.sqlite.org/changes.html>

### Custom page-cache configuration
Version boundary: Deprecated in 3.7.10

The `sqlite3_pcache_methods` structure and the `SQLITE_CONFIG_PCACHE` and `SQLITE_CONFIG_GETPCACHE` options are deprecated. Their replacements are `sqlite3_pcache_methods2`, `SQLITE_CONFIG_PCACHE2`, and `SQLITE_CONFIG_GETPCACHE2`.

Source: <https://www.sqlite.org/changes.html>

### Temporary-buffer spill status
Version boundary: Added in 3.51.0

Use `SQLITE_DBSTATUS_TEMPBUF_SPILL` to monitor temporary-buffer spills through `sqlite3_db_status()` or the new `sqlite3_db_status64()`.

Source: <https://www.sqlite.org/changes.html>

### Introspection PRAGMAs enabled by default
Version boundary: Changed in 3.30.0

`PRAGMA function_list`, `PRAGMA module_list`, and `PRAGMA pragma_list` are enabled by default in all builds. Compile with `-DSQLITE_OMIT_INTROSPECTION_PRAGMAS` to disable them.

Source: <https://www.sqlite.org/changes.html>

### Source-control metadata in `sqlite3.h`
Version boundary: Added in 3.51.0

`SQLITE_SCM_BRANCH` identifies the source branch, `SQLITE_SCM_TAGS` lists the check-in's tags separated by spaces, and `SQLITE_SCM_DATETIME` gives the check-in time in ISO 8601 format.

Source: <https://www.sqlite.org/changes.html>

### Source identifier hash length
Version boundary: Changed in 3.18.0

The hash in `sqlite_source_id()`, `sqlite3_sourceid()`, and `SQLITE_SOURCE_ID` changed from 40 hexadecimal digits (SHA-1) to 64 (SHA3-256).

Source: <https://www.sqlite.org/changes.html>

### Linking SQLite 2.8 and 3.0 together
Version boundary: Changed in 3.0.7

SQLite 2.8 and 3.0 can be linked into the same program and used from the same ANSI C source file.

Source: <https://www.sqlite.org/changes.html>

## VFS interfaces and file controls

### VFS capability for subpage reads
Version boundary: Added in 3.47.1

SQLite adds `SQLITE_IOCAP_SUBPAGE_READ` to address problems on some non-standard VFSes after `SQLITE_DIRECT_OVERFLOW_READ` became the default in 3.45.0.

Source: <https://www.sqlite.org/changes.html>

### `SQLITE_FCNTL_NULL_IO` file control
Version boundary: Added in 3.48.0

SQLite defines the `SQLITE_FCNTL_NULL_IO` file-control opcode.

Source: <https://www.sqlite.org/changes.html>

### Implementing PRAGMAs in a custom VFS
Version boundary: Added in 3.7.11

A VFS can handle the `SQLITE_FCNTL_PRAGMA` file control to add PRAGMAs or override built-in ones.

Source: <https://www.sqlite.org/changes.html>

### URI parameters on journal and WAL filenames
Version boundary: Changed in 3.31.0

`sqlite3_uri_parameter()` accepts rollback-journal and WAL filenames as well as database filenames.

Source: <https://www.sqlite.org/changes.html>

## Serialization and deserialization

### Size limits for deserialized in-memory databases
Version boundary: Added in 3.27.0

Use the `SQLITE_FCNTL_SIZE_LIMIT` file control to set the maximum size of an in-memory database created by `sqlite3_deserialize()`. The default limit is 1 GiB and can be changed through `SQLITE_CONFIG_MEMDB_MAXSIZE` or the `SQLITE_MEMDB_DEFAULT_MAXSIZE` compile-time option.

Source: <https://www.sqlite.org/changes.html>

### Serialization read errors
Version boundary: Changed in 3.55.0

`sqlite3_serialize()` returns `NULL` if an I/O error occurs while it reads a file-based database.

Source: <https://www.sqlite.org/changes.html>
