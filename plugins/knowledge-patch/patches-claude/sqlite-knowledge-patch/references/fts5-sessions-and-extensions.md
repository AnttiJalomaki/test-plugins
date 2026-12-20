# FTS5, Sessions, and Extensions

## FTS5 table and tokenizer configuration

### Dropping FTS5 tables with unavailable tokenizers
Version boundary: Changed in 3.47.0

`DROP TABLE` can remove an FTS5 table even if its custom tokenizer is unavailable or has not been registered.

Source: <https://www.sqlite.org/changes.html>

### Locale-aware FTS5 tokenizers
Version boundary: Added in 3.47.0

Use the `fts5_tokenizer_v2` API to implement a custom locale-aware tokenizer. FTS5 tables with `locale=1` may take advantage of these tokenizers.

```sql
CREATE VIRTUAL TABLE localized_docs USING fts5(body, locale=1);
```

Source: <https://www.sqlite.org/changes.html>

### Persistent unindexed columns in contentless FTS5 tables
Version boundary: Added in 3.47.0

With `contentless_unindexed=1`, a contentless FTS5 table stores the values of its `UNINDEXED` columns persistently in the database.

```sql
CREATE VIRTUAL TABLE docs USING fts5(
  body, source_id UNINDEXED, content='', contentless_unindexed=1
);
```

Source: <https://www.sqlite.org/changes.html>

### Secure-delete on contentless-delete FTS5 tables
Version boundary: Changed in 3.55.0

Setting the FTS5 `secure-delete` option on a contentless-delete table now raises an error. Previously the setting had no effect on those tables.

Source: <https://www.sqlite.org/changes.html>

### FTS5 token lookup for prefix queries
Version boundary: Changed in 3.48.0

FTS5 auxiliary functions can use `xInstToken()` with prefix queries. Enable this using the `insttoken` configuration option or the `fts5_insttoken()` SQL function.

Source: <https://www.sqlite.org/changes.html>

## FTS5 integrity and query behavior

### FTS5 integrity checks with secure-delete
Version boundary: Changed in 3.46.1

FTS5 integrity checks could falsely report index corruption in secure-delete mode. SQLite fixed those false positives in 3.46.1.

Source: <https://www.sqlite.org/changes.html>

### Updates to FTS5 tables containing BLOBs
Version boundary: Changed in 3.50.2

SQLite fixes an issue with `UPDATE` on FTS5 tables that contain BLOB values.

Source: <https://sqlite.org/releaselog/3_50_2.html>

### Queries against a corrupted FTS5 index
Version boundary: Changed in 3.50.3

SQLite fixes a possible memory error when querying an FTS5 index that has been deliberately corrupted in a specific way.

Source: <https://sqlite.org/releaselog/3_50_3.html>

### `fts5vocab` virtual table
Version boundary: Changed in 3.51.1

SQLite fixes a latent bug in the `fts5vocab` virtual table that new optimizations in 3.51.0 exposed.

Source: <https://sqlite.org/releaselog/3_51_1.html>

## FTS3 and FTS4

### Runtime control of two-argument `fts3_tokenizer()`
Version boundary: Added in 3.12.0

Use `SQLITE_DBCONFIG_ENABLE_FTS3_TOKENIZER` with `sqlite3_db_config()` to enable or disable the two-argument SQL function at runtime. In 3.11.0, that form was disabled unless SQLite was built with `SQLITE_ENABLE_FTS3_TOKENIZER`.

Source: <https://www.sqlite.org/changes.html>

### Anchoring a term in an FTS4 field
Version boundary: Added in 3.7.9

A leading `^` in an FTS4 `MATCH` term requires the term to be the first token in its field. For an FTS4 table `docs`, `SELECT * FROM docs WHERE docs MATCH '^hello';` matches fields that begin with `hello`. This can change the meaning of older queries using a leading caret.

Source: <https://www.sqlite.org/changes.html>

## Session changesets and changegroups

### Session extension support for generated columns
Version boundary: Changed in 3.49.0

The session extension can track changes in databases that use generated columns.

Source: <https://www.sqlite.org/changes.html>

### Session changeset application API
Version boundary: Added in 3.51.0

The session extension provides `sqlite3changeset_apply_v3()` for applying changesets.

Source: <https://www.sqlite.org/changes.html>

### Building session changegroups one change at a time
Version boundary: Added in 3.53.0

To add an individual change to a `sqlite3_changegroup`, start it with `sqlite3changegroup_change_begin()`, supply values with `sqlite3changegroup_change_blob()`, `sqlite3changegroup_change_double()`, `sqlite3changegroup_change_int64()`, `sqlite3changegroup_change_null()`, or `sqlite3changegroup_change_text()`, and finish it with `sqlite3changegroup_change_finish()`.

Source: <https://www.sqlite.org/changes.html>

### Changegroup configuration
Version boundary: Added in 3.53.0

The session extension adds `sqlite3changegroup_config()` as a C entry point for configuring changegroups.

Source: <https://sqlite.org/releaselog/3_53_0.html>

## Virtual table APIs and inspection

### `DISTINCT` in virtual tables
Version boundary: Changed in 3.53.0

Virtual tables can now optimize `DISTINCT` in some queries whose result set differs from the `ORDER BY` clause.

Source: <https://sqlite.org/releaselog/3_53_0.html>

### Integrity checks for virtual tables
Version boundary: Changed in 3.44.0

`PRAGMA integrity_check` uses the new `xIntegrity` method to check the contents of FTS3, FTS4, FTS5, R-Tree, and Geopoly virtual tables.

Source: <https://www.sqlite.org/changes.html>

### Invalid arguments to virtual-table IN iterators
Version boundary: Changed in 3.41.0

`sqlite3_vtab_in_first()` and `sqlite3_vtab_in_next()` return `SQLITE_ERROR` when their argument was never selected for multi-value `IN` processing via `sqlite3_vtab_in()`.

Source: <https://www.sqlite.org/changes.html>

### Inspecting an attached schema with `dbstat`
Version boundary: Changed in 3.9.0

Pass the schema name as the table-valued function argument. For an attached schema named `aux`, use `SELECT * FROM dbstat('aux');`. Build with `SQLITE_ENABLE_DBSTAT_VTAB` to include `dbstat` in a standard build.

Source: <https://www.sqlite.org/changes.html>

## Extension loading, availability, and array binding

### Changing functions and collations from an extension
Version boundary: unversioned, documented as of 2026-12-20

SQL `load_extension()` fails if the extension attempts to modify or delete an existing SQL function or collating sequence. Use the C API `sqlite3_load_extension()` to load an extension that makes those changes.

Source: sqlite-core-functions.md

### Percentile functions in the CLI
Version boundary: Added in 3.47.0

The SQLite CLI includes the extension functions `median()`, `percentile()`, `percentile_cont()`, and `percentile_disc()`.

Source: <https://www.sqlite.org/changes.html>

### `carray` and `percentile` in the amalgamation
Version boundary: Changed in 3.51.0

Both extensions now ship in the amalgamation and are disabled by default. To use them from the amalgamation, enable them at compile time with `-DSQLITE_ENABLE_CARRAY` and `-DSQLITE_ENABLE_PERCENTILE`, respectively.

Source: <https://www.sqlite.org/changes.html>

### Array binding in C
Version boundary: Added in 3.53.0

C callers can bind arrays for `carray()` through the new `sqlite3_carray_bind_v2()` entry point.

Source: <https://sqlite.org/releaselog/3_53_0.html>

### `dbdump.c` and `vtshim.c` extensions
Version boundary: Removed in 3.55.0

The SQLite source tree no longer includes `dbdump.c` or `vtshim.c`. Both remain available in older repository checkouts.

Source: <https://www.sqlite.org/changes.html>

## Tcl interface

### Tcl 9 support
Version boundary: Added in 3.47.0

The SQLite Tcl interface supports Tcl 9, and SQLite encourages users to upgrade to it. Earlier Tcl releases from 8.5 onward probably still work, with no guarantee.

Source: <https://www.sqlite.org/changes.html>

### Tcl query rows as dictionaries
Version boundary: Added in 3.51.0

Pass `-asdict` to Tcl's database `eval` command to bind each row as a dict instead of an array. For example, `db eval -asdict {SELECT 1 AS n} row {puts [dict get $row n]}` prints `1`.

Source: <https://www.sqlite.org/changes.html>

### SQL NULL from Tcl functions
Version boundary: Changed in 3.51.0

A user-defined SQL function implemented in Tcl may return SQL NULL by calling `break`. For example, `db function null_value {break}` registers a function that returns NULL when SQL calls `null_value()`.

Source: <https://www.sqlite.org/changes.html>

### Query Result Formatter in Tcl
Version boundary: Added in 3.53.0

The Query Result Formatter (QRF) formats SQL query results for fixed-width displays. The Tcl database interface exposes it through its `format` method.

Source: <https://www.sqlite.org/changes.html>
