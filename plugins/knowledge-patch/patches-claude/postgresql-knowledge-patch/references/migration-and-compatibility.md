# Migration and Compatibility

## Index and foreign-key repairs

### Repairing partitioned foreign keys

*Source batch: `17.0`.*

After updating, drop and recreate affected foreign keys on detached partitions that reference a partitioned table (17.1) and self-referencing foreign keys on partitioned tables that gained partitions after the constraint was created (17.5). Correct violating rows before recreating a constraint, and use the 17.1 diagnostic query to identify affected detached-table constraints.

### Foreign-key collations on upgrade

*Source batch: `18.0`.*

Each pair of referencing and referenced columns must both use deterministic collations or share the same nondeterministic collation. Correct incompatible pairs before dump/restore or `pg_upgrade`, since recreating the foreign key fails.

### Reindexing `btree_gist` indexes

*Source batch: `14.24`.*

After updating, run `REINDEX INDEX` on `btree_gist` indexes over `float4` or `float8` columns that might contain `NaN`, and on `btree_gist` indexes over `bit` or `bit varying` columns.

### Reindexing B-tree indexes on `ltree`

*Source batch: `14.24`.*

After updating, run `REINDEX INDEX` on B-tree indexes over `ltree` values with more than about 14,653 labels. Older comparisons could misorder those values and leave the index corrupt.

### GiST indexes on network addresses

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`pg_upgrade` rejects indexes that use the `btree_gist` operator classes for `inet` or `cidr`. Drop affected indexes before the upgrade and recreate them with the built-in GiST operator classes, which are now the defaults for both types.

## Locale, text classification, and encoding

### Full-text search collation after upgrade

*Source batch: `18.0`.*

Full-text search reads configuration and dictionaries using the cluster's default collation provider. After `pg_upgrade`, rebuild full-text search and `pg_trgm` indexes on clusters whose non-libc provider differs from libc for `LC_CTYPE` character handling.

### Full-text and trigram character classification

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Full-text search and `pg_trgm` now classify characters during parsing with each database's locale provider. After `pg_upgrade`, recompute stored `tsvector` values where the database's non-libc provider classifies characters differently from its `LC_CTYPE`.

### Non-ASCII characters in fuzzystrmatch

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`dmetaphone()` and `dmetaphone_alt()` uppercase input using the database's default collation, and `soundex()`, `metaphone()`, and `difference()` recognize only ASCII letters. After `pg_upgrade`, rebuild indexes that use any of these five functions.

### MULE_INTERNAL encoding removal

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

To migrate a database using `MULE_INTERNAL`, dump and restore it with a supported encoding.

## Upgrade identifiers and lock capacity

### Database, role, and tablespace names

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Before `pg_upgrade`, rename any database, role, or tablespace with a carriage return or line feed in its name. PostgreSQL 19 rejects those names.

### Lock capacity after upgrade

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`max_locks_per_transaction` now defaults to 128. Double an explicit value carried over from an older release to keep equivalent lock capacity under the new allocation scheme.

## Release availability and support

### August 2026 maintenance releases

*Source batch: `release-catalog`.*

The August 13, 2026 announcement lists 18.6, 17.11, 16.15, 15.19, and 14.24 as the maintenance updates for their respective major versions. [Release announcement](https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/)

### PostgreSQL 19 Beta 3

*Source batch: `release-catalog`.*

The same August 13 announcement made PostgreSQL 19 Beta 3 available for prerelease testing. [Release announcement](https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/)

### PostgreSQL 14 end of support

*Source batch: `14.24`.*

PostgreSQL 14 stops receiving fixes on November 12, 2026. Move to a supported major version to continue receiving fixes.
