# C APIs and Configuration

## Preparing SQL and managing statements

### Validating SQL without logging prepare errors

*Source batch: 3.48.0.*

Pass `SQLITE_PREPARE_DONT_LOG` to `sqlite3_prepare_v3()` to keep malformed SQL out of the error log. The return code still reports whether preparation succeeded.

```c
sqlite3_stmt *stmt = NULL;
int rc = sqlite3_prepare_v3(db, sql, -1, SQLITE_PREPARE_DONT_LOG, &stmt, NULL);
sqlite3_finalize(stmt);
```

### Preparing SQL derived from the schema

*Source batch: 3.53.0.*

Virtual table implementations can pass `SQLITE_PREPARE_FROM_DDL` to `sqlite3_prepare_v3()` so SQLite treats SQL derived from the database schema as schema-originated. [Prepare flags](https://www.sqlite.org/c3ref/c_prepare_dont_log.html#sqlitepreparefromddl)

### Progress callbacks during statement preparation

From 3.41.0, long-running `sqlite3_prepare()` calls and its variants can invoke the registered progress handler and respond to `sqlite3_interrupt()`. Account for callbacks during preparation when installing or updating callback state. [Progress handler](https://www.sqlite.org/c3ref/progress_handler.html) · [Interrupt API](https://www.sqlite.org/c3ref/interrupt.html)

### Detecting incomplete SQL input

*Source batch: 2026-10-sqlite-release-notes.*

Use `sqlite3_incomplete()` to detect unfinished SQL input when deciding whether to show a continuation prompt. [Statement completeness API](https://www.sqlite.org/c3ref/complete.html)

### Statement expiration after `ATTACH` and `DETACH`

Starting with SQLite 3.1.1 beta, `ATTACH` and `DETACH` expire previously prepared statements. Code caching statements with the original prepare API should be ready to recompile them after changing the attachment set.

## Connection controls and limits

### Connection controls for ATTACH and SQL comments

*Source batch: 3.49.0.*

Three new `sqlite3_db_config()` options default to enabled. The calls below respectively prevent `ATTACH` from creating database files, make `ATTACH` open database files read-only, and disable SQL comments.

```c
sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_ATTACH_CREATE, 0, (int *)0);
sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_ATTACH_WRITE, 0, (int *)0);
sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_COMMENTS, 0, (int *)0);
```

### Comments in stored schemas

*Source batch: 3.50.0.*

SQLite accepts comments when loading an existing `sqlite_schema` even if `SQLITE_DBCONFIG_ENABLE_COMMENTS` is off. The setting still controls comments in newly submitted SQL. SQLite 3.50.3 fixes comment parsing throughout `CREATE TRIGGER` statements. [Connection configuration reference](https://www.sqlite.org/c3ref/c_dbconfig_defensive.html#sqlitedbconfigenablecomments)

### Connection controls for TEMP triggers and views

From 3.35.0, `SQLITE_DBCONFIG_ENABLE_TRIGGER` and `SQLITE_DBCONFIG_ENABLE_VIEW` apply to objects in `main` and attached schemas. The `TEMP` schema always permits triggers and views under these settings. [Connection configuration](https://www.sqlite.org/c3ref/c_dbconfig_defensive.html#sqlitedbconfigenabletrigger)

### SQL parser depth limit

*Source batch: 3.53.0.*

Use `SQLITE_LIMIT_PARSER_DEPTH` with `sqlite3_limit()` to control parser depth per connection. [Run-time limits](https://www.sqlite.org/c3ref/c_limit_attached.html#sqlitelimitparserdepth)

### Schema and trigger limits

*Source batch: 2026-10-sqlite-release-notes.*

Use `SQLITE_LIMIT_SCHEMA` and `SQLITE_LIMIT_TRIGGER_STEPS` with `sqlite3_limit()` to control schema size and trigger steps per connection. [Run-time limits](https://www.sqlite.org/c3ref/c_limit_attached.html#sqlitelimitschema)

### Minimum `SQLITE_LIMIT_LENGTH`

*Source batch: 3.48.0.*

The lowest value you can set for `SQLITE_LIMIT_LENGTH` is 30 bytes, up from 1.

### Higher default SQL function argument limit

*Source batch: 3.48.0.*

The default maximum number of arguments to a SQL function increases from 127 to 1000.

### Configuration calls after initialization

From 3.42.0, `sqlite3_config()` accepts `SQLITE_CONFIG_LOG` and `SQLITE_CONFIG_PCACHE_HDRSZ` after `sqlite3_initialize()`. Code can set the error logger or query the page-cache header size after another component initializes SQLite. [Configuration options](https://www.sqlite.org/c3ref/c_config_covering_index_scan.html#sqliteconfiglog)

## Functions, text results, and string builders

### Declaring result subtypes on SQL functions

From 3.45.0, register functions that call `sqlite3_result_subtype()` with `SQLITE_RESULT_SUBTYPE` in the function flags. Without the flag, setting a subtype can silently do nothing. Building with `-DSQLITE_STRICT_SUBTYPE=1` turns an undeclared call into an SQL error. [Function flags](https://www.sqlite.org/c3ref/c_deterministic.html#sqliteresultsubtype) · [Build option](https://www.sqlite.org/compile.html#strict_subtype)

```c
sqlite3_create_function(db, "tagged_value", 1, SQLITE_UTF8 | SQLITE_RESULT_SUBTYPE,
                        context, tagged_value, NULL, NULL);
```

### NUL-terminated UTF-8 in the C API

*Source batch: 3.53.0.*

Pass `SQLITE_UTF8_ZT` as the encoding to `sqlite3_bind_text64()` or `sqlite3_result_text64()` when the UTF-8 text has a NUL terminator. [Encoding constants](https://www.sqlite.org/c3ref/c_any.html#sqliteutf8zt)

### Truncating a SQLite string builder

*Source batch: 3.53.0-update-2.*

Use `sqlite3_str_truncate()` to shorten the contents of an existing `sqlite3_str` builder in place. [String builder reference](https://sqlite.org/c3ref/str_append.html)

### Returning string-builder results

*Source batch: 2026-10-sqlite-release-notes.*

Use `sqlite3_result_str()` to return a string built with `sqlite3_str` from a C-defined SQL function. [Result API](https://www.sqlite.org/c3ref/result_str.html)

### Connection error messages from extensions

*Source batch: 3.51.0.*

Extensions can use `sqlite3_set_errmsg()` to set the database connection's error message. [C API reference](https://www.sqlite.org/c3ref/set_errmsg.html)

### Registering functions after preparing SQL

From SQLite 3.0.8, an application can register a new SQL function while previously prepared statements still exist on the connection.

### Overriding `LIKE` and `GLOB`

Registering replacements for `like()` or `glob()` with `sqlite3_create_function()` also changes the corresponding infix operator. Register both the two- and three-argument forms of `like()` for consistent behavior, since `LIKE ... ESCAPE ...` calls the three-argument form. [LIKE reference](https://www.sqlite.org/lang_corefunc.html#like) · [GLOB reference](https://www.sqlite.org/lang_corefunc.html#glob)

### Loading extensions that replace functions or collations

An extension loaded through SQL `load_extension()` can add functions and collations. Use the C API `sqlite3_load_extension()` for extensions that modify or delete existing functions or collations. [Function reference](https://www.sqlite.org/lang_corefunc.html#load_extension)

## Callbacks, tracing, and diagnostics

### Added-column defaults in preupdate hooks

*Source batch: 3.47.0.*

Preupdate hooks see the non-NULL default of a column added with `ALTER TABLE ... ADD COLUMN` when reading an existing row that has no stored value for that column.

### Authorizing functions in column defaults

*Source batch: 2026-10-sqlite-release-notes.*

The authorizer sees functions in `CREATE TABLE` default expressions both when the statement is issued and when SQLite uses the default value. Loading the schema at database open skips these callbacks. [Authorizer API](https://www.sqlite.org/c3ref/set_authorizer.html)

### Authorizer callbacks during schema reparsing

From 3.14, SQLite suppresses the `sqlite3_set_authorizer()` callback while it reparses a schema. Account for this if using the callback to record authorization events. [Authorizer API](https://www.sqlite.org/c3ref/set_authorizer.html)

### Tracing nested SQL

From 3.18.0, text reported by `sqlite3_trace_v2()` for a nested statement consistently begins with the SQL comment marker `--`. [Trace API](https://www.sqlite.org/c3ref/trace_v2.html)

### Timing of legacy trace callbacks

From SQLite 3.0.7, `sqlite3_trace()` invokes the callback just before a statement executes. Earlier builds invoked it when compiling the statement, which matters when comparing traces of code that reuses prepared statements.

### Temporary buffer spill counters

*Source batch: 3.51.0.*

Use `SQLITE_DBSTATUS_TEMPBUF_SPILL` to monitor temporary buffers spilling to disk. The new `sqlite3_db_status64()` returns 64-bit counters, and the option also works with `sqlite3_db_status()`. [Status options](https://www.sqlite.org/c3ref/c_dbstatus_options.html) · [C API reference](https://www.sqlite.org/c3ref/db_status.html)

### Checking that a table exists from C

From 3.8.8, pass `NULL` for the column name in `sqlite3_table_column_metadata()` to check for a table by name. The API also supports `WITHOUT ROWID` tables and is available without the `SQLITE_ENABLE_COLUMN_METADATA` build flag. [Column metadata API](https://www.sqlite.org/c3ref/table_column_metadata.html)

### Source check-in macros

*Source batch: 3.51.0.*

`sqlite3.h` exposes `SQLITE_SCM_BRANCH` for the source branch, `SQLITE_SCM_TAGS` for the space-separated check-in tags, and `SQLITE_SCM_DATETIME` for the check-in time in ISO 8601 format.

### Source identifier hash length

SQLite 3.18.0 changed the hash in `sqlite_source_id()`, `sqlite3_sourceid()`, and `SQLITE_SOURCE_ID` from 40 hexadecimal digits (SHA-1) to 64 (SHA3-256). Parsers that accept source identifiers from both eras need to handle both lengths. [Source ID](https://www.sqlite.org/c3ref/libversion.html)

## Page-cache configuration

### Replacing a custom page-cache configuration

SQLite 3.7.10 deprecated `sqlite3_pcache_methods` and the `SQLITE_CONFIG_PCACHE` and `SQLITE_CONFIG_GETPCACHE` options. Use `sqlite3_pcache_methods2` with `SQLITE_CONFIG_PCACHE2` to install a page cache and `SQLITE_CONFIG_GETPCACHE2` to retrieve its configuration. [Page-cache API](https://www.sqlite.org/c3ref/pcache_methods2.html)

## SQLite 2 C API compatibility

### Replacing `sqlite_open_aux_file()`

SQLite 2.8.1 removed the experimental `sqlite_open_aux_file()` API. Use `ATTACH DATABASE` on the existing connection to open the auxiliary database.

```sql
ATTACH DATABASE 'aux.db' AS aux;
```

### Binary encoding helpers in the SQLite 2 library

SQLite 2.4.10 included `sqlite_encode_binary()` and `sqlite_decode_binary()` in its source tree. SQLite 2.8.14 bundled them into the library, so applications can link against that library for both functions.

### Mixed result widths with `sqlite_get_table()`

From SQLite 2.4.3, `sqlite_get_table()` returns an error when one call contains `SELECT` statements with different result-column counts. Put statements with different widths in separate calls.
