# Migration and Compatibility

## Major-version upgrade checks

### Database, role, and tablespace names
Version boundary: Changed in 19.0

Database, role, and tablespace names cannot contain carriage returns or line feeds, and `pg_upgrade` rejects clusters with such names.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### GiST operator classes for network addresses
Version boundary: Changed in 19.0

The built-in GiST operator classes are now the defaults for `inet` and `cidr`. `pg_upgrade` rejects clusters with indexes that use the `btree_gist` operator classes for those types because they can omit matching rows.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### MULE_INTERNAL encoding
Version boundary: Removed in 19.0

Databases using `MULE_INTERNAL` must be dumped and restored with a different encoding.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Optimizer statistics during pg_upgrade
Version boundary: Changed in 18.0

`pg_upgrade` now preserves optimizer statistics by default, except for extended statistics. Use `--no-statistics` to skip preservation.

Source: <https://www.postgresql.org/docs/18/release-18.html>

## Reindexing and index expressions

### Full-text search and trigram indexes after upgrade
Version boundary: Changed in 18.0

Full-text search reads configuration files and dictionaries using the cluster's default collation provider. After `pg_upgrade`, reindexing all full-text search and `pg_trgm` indexes is recommended for clusters whose non-libc provider handles characters differently from libc under `LC_CTYPE`.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Character classification for full-text search and trigrams
Version boundary: Changed in 19.0

Full-text search and `pg_trgm` now use the database's locale provider to classify characters during parsing. If a database uses a non-libc provider whose locale behaves differently from its `LC_CTYPE`, some results can change and after `pg_upgrade` users should reindex all indexes that use full-text search or `pg_trgm` and recompute any stored `tsvector` values.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Non-ASCII characters in fuzzystrmatch
Version boundary: Changed in 19.0

`dmetaphone()` and `dmetaphone_alt()` uppercase input using the database's default collation, while `soundex()`, `metaphone()`, and `difference()` treat only ASCII letters as letters. After `pg_upgrade`, users should reindex any indexes that use these functions.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Reindexing ltree columns
Version boundary: Changed in 18.2

After updating, rebuild indexes on `ltree` columns, regardless of access method, unless the database uses both the libc collation provider and a single-byte encoding. Otherwise, index searches can miss matching entries.

Source: <https://www.postgresql.org/docs/18/release-18-2.html>

### JSON null-stripping functions in index expressions
Version boundary: Changed in 18.3

New clusters and clusters upgraded with `pg_upgrade` to 18.3 or later mark `json_strip_nulls()` and `jsonb_strip_nulls()` immutable again. On an existing cluster created with 18.0 through 18.2, if the volatility marking affects your use of these functions, run this catalog update as superuser in each affected database and in `template0` and `template1`.

```sql
UPDATE pg_catalog.pg_proc SET provolatile = 'i' WHERE oid IN ('3261','3262');
```

Source: <https://www.postgresql.org/docs/18/release-18-3.html>

### Reindexing float and bit-string btree_gist indexes
Version boundary: Changed in 14.24

After updating, you should reindex `btree_gist` indexes on `float4` or `float8` columns that might contain `NaN`, as well as indexes using `btree_gist` on `bit` or `bit varying` columns.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

### Reindexing B-tree indexes on long ltree values
Version boundary: Changed in 14.24

After updating, you should reindex B-tree indexes on `ltree` values with more than about 14,653 labels. Incorrect comparisons of these values could have left the indexes corrupt.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

## Release availability and minor upgrades

### PostgreSQL 14 end of support
Version boundary: unversioned, documented as of 2026-12-20

November 12, 2026 was the scheduled end of fixes for PostgreSQL 14. The release announcement recommends planning an upgrade to a newer, supported version for production deployments.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

### Upgrading to 18.4 from before 18.2
Version boundary: Changed in 18.4

When upgrading to 18.4 from a version earlier than 18.2, consult the 18.2 release notes.

Source: <https://www.postgresql.org/docs/release/18.4/>

### August 2026 release availability
Version boundary: unversioned, documented as of 2026-12-20

The August 13, 2026 announcement includes maintenance releases 18.6, 17.11, 16.15, and 15.19. PostgreSQL 19 Beta 3 was released alongside them as a prerelease.

Source: <https://www.postgresql.org/docs/release/>

### Release archive entries
Version boundary: unversioned, documented as of 2026-12-21

The release archive lists PostgreSQL 19.0 and maintenance releases 18.7, 17.12, 16.16, 15.20, and 14.25.

Source: <https://www.postgresql.org/docs/release/>
