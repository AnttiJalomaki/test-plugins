# Migration and Compatibility

See also [Breaking changes and deprecations](../SKILL.md#breaking-changes-and-deprecations), [Common workflows](../SKILL.md#common-workflows), and [Release availability and support](../SKILL.md#release-availability-and-support).

## Upgrade compatibility

### Database, role, and tablespace names
Version boundary: Changed in 19.0

Database, role, and tablespace names cannot contain carriage returns or line feeds, and `pg_upgrade` rejects clusters with such names.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Lock capacity after upgrade
Version boundary: Changed in 19.0

`max_locks_per_transaction` now defaults to 128, up from 64. To match the effective capacity of a previous setting, you must double its value.

Source: <https://www.postgresql.org/docs/19/release-19.html>

## Reindexing after an upgrade or update

### Reindexing float and bit-string btree_gist indexes
Version boundary: Changed in 14.24

After updating, you should reindex `btree_gist` indexes on `float4` or `float8` columns that might contain `NaN`, as well as indexes using `btree_gist` on `bit` or `bit varying` columns.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

### Reindexing B-tree indexes on long ltree values
Version boundary: Changed in 14.24

After updating, you should reindex B-tree indexes on `ltree` values with more than about 14,653 labels. Incorrect comparisons of these values could have left the indexes corrupt.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

### Full-text search and trigram indexes after upgrade
Version boundary: Changed in 18.0

Full-text search reads configuration files and dictionaries using the cluster's default collation provider. After `pg_upgrade`, reindexing all full-text search and `pg_trgm` indexes is recommended for clusters whose non-libc provider handles characters differently from libc under `LC_CTYPE`.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Character classification for full-text search and trigrams
Version boundary: Changed in 19.0

Full-text search and `pg_trgm` now use the database's locale provider to classify characters during parsing. If a database uses a non-libc provider whose locale behaves differently from its `LC_CTYPE`, some results can change and after `pg_upgrade` users should reindex all indexes that use full-text search or `pg_trgm` and recompute any stored `tsvector` values.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Reindexing ltree columns
Version boundary: Changed in 18.2

After updating, rebuild indexes on `ltree` columns, regardless of access method, unless the database uses both the libc collation provider and a single-byte encoding. Otherwise, index searches can miss matching entries.

Source: <https://www.postgresql.org/docs/18/release-18-2.html>

### GiST operator classes for network addresses
Version boundary: Changed in 19.0

The built-in GiST operator classes are now the defaults for `inet` and `cidr`. `pg_upgrade` rejects clusters with indexes that use the `btree_gist` operator classes for those types because they can omit matching rows.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Non-ASCII characters in fuzzystrmatch
Version boundary: Changed in 19.0

`dmetaphone()` and `dmetaphone_alt()` uppercase input using the database's default collation, while `soundex()`, `metaphone()`, and `difference()` treat only ASCII letters as letters. After `pg_upgrade`, users should reindex any indexes that use these functions.

Source: <https://www.postgresql.org/docs/19/release-19.html>

## Constraint repairs and partition detach

### Repairing foreign keys after partition detach
Version boundary: Changed in 17.1

A table detached on a pre-17.1 release could be missing enforcement triggers for foreign keys referencing a partitioned table. Drop and recreate each affected constraint on the detached table, and correct any violating rows before retrying a failed constraint creation.

Source: postgres-17.1.md

### Repairing self-referential foreign keys on partitioned tables
Version boundary: Changed in 17.5

Drop and recreate a partitioned table’s self-referential foreign key if partitions were created or attached on a pre-17.5 release after the key was defined. If existing rows violate the constraint, correct them before retrying.

Source: postgres-17.5.md

### Collations on foreign keys
Version boundary: Changed in 18.0

The referencing and referenced columns must use either deterministic collations or the same nondeterministic collation. If an existing foreign key violates that rule, change the schema before restoring a dump or running `pg_upgrade`.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Constraints after concurrent hash partition detach
Version boundary: Changed in 18.1

`ALTER TABLE ... DETACH PARTITION ... CONCURRENTLY` skips copying a hash partitioning constraint to the detached table. The copied hash expression could depend on the former parent's OID and cause problems on restore or after dropping the parent.

Source: postgres-18.1.md

### Restoring foreign-key deferrability
Version boundary: Changed in 18.4

A `DEFERRABLE INITIALLY DEFERRED` foreign key could lose its deferrability after being switched to `NOT ENFORCED` and back to `ENFORCED`. After updating, you can repair an affected constraint by repeating that transition.

Source: <https://www.postgresql.org/docs/release/18.4/>

## Time zones

### Time-zone changes in tzdata 2026c
Version boundary: Changed in 14.24

`America/Edmonton` switches to year-round UTC−06 beginning in November 2026, with `CST` as its assumed abbreviation, which could change. `Africa/Casablanca` switches to year-round UTC+00 without daylight-saving transitions on September 20, 2026.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

### Time zone abbreviation precedence
Version boundary: Changed in 18.0

A time zone abbreviation is resolved against the session's current time zone first, then against `timezone_abbreviations`. An abbreviation defined in both can therefore resolve differently after upgrading.

Source: <https://www.postgresql.org/docs/18/release-18.html>
