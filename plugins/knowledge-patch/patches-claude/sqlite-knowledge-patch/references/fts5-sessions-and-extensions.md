# FTS5, Sessions, and Extensions

## FTS tokenizers, storage, and auxiliary functions

### Locale-aware FTS5 tokenizers

*Source batch: 3.47.0.*

Use the `fts5_tokenizer_v2` API to implement a locale-aware tokenizer and set `locale=1` on FTS5 tables that need locale support.
```sql
CREATE VIRTUAL TABLE documents USING fts5(body, locale=1);
```

### Stored unindexed columns in contentless FTS5

*Source batch: 3.47.0.*

Set `contentless_unindexed=1` to persist the values of `UNINDEXED` columns in a contentless FTS5 table.
```sql
CREATE VIRTUAL TABLE documents_with_ids USING fts5(
  body, external_id UNINDEXED, content='', contentless_unindexed=1
);
```

### FTS5 prefix tokens in auxiliary functions

*Source batch: 3.48.0.*

FTS5 auxiliary functions can use `xInstToken()` with prefix queries when token collection is enabled. Set `insttoken` for the table or wrap the search expression in `fts5_insttoken()` for one query.

```sql
INSERT INTO documents(documents, rank) VALUES('insttoken', 1);
SELECT * FROM documents WHERE documents MATCH fts5_insttoken('pref*');
```

### Dropping FTS5 tables with unavailable tokenizers

*Source batch: 3.47.0.*

`DROP TABLE` can remove an FTS5 table even when its custom tokenizer is unavailable or unregistered.

### Enabling registration through `fts3_tokenizer()`

SQLite 3.11.0 disabled the two-argument SQL form of `fts3_tokenizer()` by default, with `SQLITE_ENABLE_FTS3_TOKENIZER` as a build-time opt-in. From 3.12.0, enable it per connection with `sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_FTS3_TOKENIZER, 1, NULL)`. [Build option](https://www.sqlite.org/compile.html#enable_fts3_tokenizer) · [Connection option](https://www.sqlite.org/c3ref/c_dbconfig_defensive.html#sqlitedbconfigenablefts3tokenizer)

### Anchoring a term in an FTS4 field

From 3.7.9, prefix an FTS4 search term with `^` in a `MATCH` query to require it to be the first token of its field. [FTS4 reference](https://www.sqlite.org/fts3.html#fts4)

```sql
CREATE VIRTUAL TABLE docs USING fts4(body);
INSERT INTO docs VALUES ('SQLite reference'), ('Using SQLite');
SELECT body FROM docs WHERE docs MATCH '^sqlite'; -- SQLite reference
```

## FTS correctness and integrity

### FTS5 integrity checks with secure-delete

*Source batch: 3.46.0.*

SQLite 3.46.1 fixes false corruption reports from integrity checks on FTS5 indexes with `secure-delete` enabled.

### Updating FTS5 tables containing BLOBs

*Source batch: 3.50.2.*

SQLite fixes `UPDATE` operations on FTS5 tables that contain `BLOB` values.

### Queries against corrupted FTS5 indexes

*Source batch: 3.50.3.*

SQLite 3.50.3 fixes a possible memory error when querying an FTS5 index that has been deliberately corrupted in a specific way.

### `fts5vocab` virtual table

*Source batch: 3.51.1.*

SQLite 3.51.1 fixes a latent bug in `fts5vocab` that the query optimizations in 3.51.0 exposed. [FTS5 vocabulary table reference](https://www.sqlite.org/fts5.html#the_fts5vocab_virtual_table_module)

## Sessions and changegroups

### Session extension support for generated columns

*Source batch: 3.49.0.*

The session extension can track changes in databases whose tables use generated columns.

### Sessions on `WITHOUT ROWID` tables

From 3.17.0, the session extension can capture changes to `WITHOUT ROWID` tables as well as rowid tables. [Session extension](https://www.sqlite.org/sessionintro.html)

### Applying session changesets with `sqlite3changeset_apply_v3()`

*Source batch: 3.51.0-update-2.*

The session extension adds the C interface `sqlite3changeset_apply_v3()` for applying a changeset to a database. [Changeset apply reference](https://www.sqlite.org/session/sqlite3changeset_apply.html)

### Adding individual changes to a changegroup

*Source batch: 3.53.0.*

Call `sqlite3changegroup_change_begin()`, supply column values with the `sqlite3changegroup_change_*` setters for blob, double, int64, null, and text, then call `sqlite3changegroup_change_finish()` to add one change. [Changegroup API](https://www.sqlite.org/session/sqlite3changegroup_change_begin.html)

### Configuring a session changegroup

*Source batch: 3.53.0-update-2.*

The session extension exposes `sqlite3changegroup_config()` to configure a `sqlite3_changegroup` object. [Changegroup configuration reference](https://sqlite.org/session/sqlite3changegroup_config.html)

## Virtual-table implementations

### Virtual-table integrity checks

From 3.44.0, `PRAGMA integrity_check` can verify virtual-table content through the module's `xIntegrity` method. FTS3, FTS4, FTS5, R-Tree, and Geopoly implement the method. [Virtual-table API](https://www.sqlite.org/vtab.html#xintegrity)

### Built-in virtual tables with an untrusted schema

From 3.44.0, SQLite marks FTS3, FTS4, FTS5, R-Tree, and Geopoly `SQLITE_VTAB_INNOCUOUS`, allowing triggers to use them with `trusted_schema` disabled. [Virtual-table flags](https://www.sqlite.org/c3ref/c_vtab_constraint_support.html#sqlitevtabinnocuous) · [Trusted schema](https://www.sqlite.org/pragma.html#pragma_trusted_schema)

### Declining a virtual-table query plan

From 3.26.0, `xBestIndex()` can return `SQLITE_CONSTRAINT` to tell SQLite to discard the proposed plan and consider other candidates. [Virtual-table API](https://www.sqlite.org/vtab.html#xbestindex)

### Writable `WITHOUT ROWID` virtual tables

From 3.21.0, a `WITHOUT ROWID` virtual table can support writes if its declared primary key contains exactly one column. [Virtual-table declarations](https://www.sqlite.org/vtab.html#worid)

## C arrays, percentiles, and generated series

### Building carray and percentile into SQLite

*Source batch: 3.51.0.*

The amalgamation includes both extensions and leaves them disabled by default. Compile `sqlite3.c` with `-DSQLITE_ENABLE_CARRAY` or `-DSQLITE_ENABLE_PERCENTILE` to enable the corresponding extension. [carray build option](https://www.sqlite.org/compile.html#enable_carray) · [Percentile build option](https://www.sqlite.org/compile.html#enable_percentile)

### Binding C arrays with `sqlite3_carray_bind_v2()`

*Source batch: 3.53.0-update-2.*

SQLite adds `sqlite3_carray_bind_v2()` for binding a C array to the statement parameter passed to `carray()`. [Array binding reference](https://sqlite.org/c3ref/carray_bind.html)

### Percentile functions in the CLI

*Source batch: 3.47.0.*

The SQLite CLI includes the `median()`, `percentile()`, `percentile_cont()`, and `percentile_disc()` extension functions.
```sql
WITH samples(x) AS (VALUES (1), (3), (9))
SELECT median(x) FROM samples; -- 3.0
```

### Required start value for `generate_series()`

From 3.37.0, `generate_series()` requires `START`. Pass it explicitly in existing zero-argument calls, or build with `-DZERO_ARGUMENT_GENERATE_SERIES` to preserve the legacy default. [Series extension](https://www.sqlite.org/series.html)

### Output bounds in `generate_series()`

*Source batch: 3.47.0-update-2.*

`generate_series()` can use predicates on its `value` column to bound the generated rows. An upper bound in `WHERE` can limit the series even when the call omits `stop`.

```sql
SELECT value FROM generate_series(1) WHERE value BETWEEN 10 AND 12;
```

## Database page inspection and resizing

### Inspecting an attached schema with `dbstat`

Build with `SQLITE_ENABLE_DBSTAT_VTAB` to include `dbstat`. From 3.9.0, pass a schema name as the table-valued function’s argument to inspect that schema’s pages. [Build option](https://www.sqlite.org/compile.html#enable_dbstat_vtab) · [DBSTAT reference](https://www.sqlite.org/dbstat.html)

```sql
ATTACH ':memory:' AS aux;
CREATE TABLE aux.events(id INTEGER PRIMARY KEY);
SELECT name, pageno FROM dbstat('aux');
```

### Resizing database files through `sqlite_dbpage`

*Source batch: 3.47.0.*

An `INSERT` into `sqlite_dbpage` can grow or shrink the database file.
