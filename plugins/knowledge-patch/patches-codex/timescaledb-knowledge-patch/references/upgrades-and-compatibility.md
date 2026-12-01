# Upgrades and compatibility

## PostgreSQL compatibility and upgrade order

### PostgreSQL 14 support cutoff

*(2.19.0)*

TimescaleDB 2.19 is the last minor release to support PostgreSQL 14. The next minor release supports PostgreSQL 15, 16, and 17.

### PostgreSQL version support

*(2.23.0)*

TimescaleDB 2.23 adds full PostgreSQL 18 support and runs on PostgreSQL 15 through 18. PostgreSQL 15 is deprecated, with support scheduled to continue until June 2026. [Release changelog](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md#2230-2025-10-29)

### PostgreSQL 15 support cutoff

*(2.28.0)*

The 2.28 series is the last to support PostgreSQL 15, including its patch releases. Upgrading to 2.29.0 requires PostgreSQL 16, 17, or 18. [Support schedule](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md#2280-2026-06-16)

### PostgreSQL minor-version upgrade order

*(2026-11-timescale-timescaledb-release-notes)*

TimescaleDB 2.32.0 supports PostgreSQL through 18.6, 17.11, and 16.15, respectively, and scheduled jobs fail on newer minors. Upgrade to TimescaleDB 2.32.1, which also supports older PostgreSQL minor releases, before installing PostgreSQL 18.7, 17.12, 16.16, or a later minor in those major versions. [2.32.0 compatibility](https://github.com/timescale/timescaledb/releases/tag/2.32.0) · [2.32.1 upgrade order](https://github.com/timescale/timescaledb/releases/tag/2.32.1)

## Hypercore table access method migration

### Hypercore access method deprecation

*(2.21.0)*

The `hypercore` table access method is deprecated in 2.21.0. Upgrades to 2.22.0 or later are blocked while any relation still uses it. Convert each affected relation to `heap` before upgrading. [Migration support](https://github.com/timescale/timescaledb/pull/8341)

```sql
ALTER TABLE metrics SET ACCESS METHOD heap;
```

### Hypercore table access method removal

*(2.22.0)*

The `hypercore` table access method has been removed. [Table access method removal](https://github.com/timescale/timescaledb/pull/8364)

### Hypercore table access method and secondary indexes

*(2.18.0)*

Hypertables support `ALTER TABLE ... SET ACCESS METHOD hypercore`. The Hypercore table access method supports secondary indexes on columnstore data, including indexes on columns used in the columnstore ordering. A server setting supplies the default for `hypercore_use_access_method`.

```sql
ALTER TABLE metrics SET ACCESS METHOD hypercore;
CREATE INDEX metrics_time_idx ON metrics (time);
```

## Compression API and settings-view migration

### Columnstore API deprecations

*(2.18.0)*

The following compression APIs are deprecated and slated for removal in the next major release.

- Replace `decompress_chunk` with `CALL convert_to_rowstore(...)` and `compress_chunk` with `CALL convert_to_columnstore(...)`.
- Replace the functions `add_compression_policy`, `remove_compression_policy`, `hypertable_compression_stats`, and `chunk_compression_stats` with `add_columnstore_policy`, `remove_columnstore_policy`, `hypertable_columnstore_stats`, and `chunk_columnstore_stats`, respectively.
- Replace the views `hypertable_compression_settings`, `chunk_compression_settings`, and `compression_settings` with `hypertable_columnstore_settings`, `chunk_columnstore_settings`, and `columnstore_settings`, respectively.
- Replace the table parameters `timescaledb.compress`, `timescaledb.compress_segmentby`, and `timescaledb.compress_orderby` with `timescaledb.enable_columnstore`, `timescaledb.segmentby`, and `timescaledb.orderby`, respectively.

```sql
ALTER TABLE metrics SET (
    timescaledb.enable_columnstore = true,
    timescaledb.segmentby = 'device_id',
    timescaledb.orderby = 'time DESC'
);
CALL convert_to_columnstore('_timescaledb_internal._hyper_1_1_chunk');
```

### Hypertable columnstore settings view

*(2.24.0)*

Use `timescaledb_information.hypertable_columnstore_settings` in place of `timescaledb_information.compression_settings` to inspect hypertable columnstore settings. [Hypertable columnstore settings](https://www.tigerdata.com/docs/api/latest/hypercore/hypertable_columnstore_settings)

## Bloom sparse-index upgrade compatibility

### Bloom sparse-index upgrade

*(2.24.0)*

Upgrading to 2.24 disables the bloom sparse indexes on chunks compressed before the upgrade and logs a warning if affected indexes exist. Decompress and compress those chunks to rebuild the indexes in the new format. Chunks compressed after the upgrade already use the new format. [Bloom index compatibility](https://github.com/timescale/timescaledb/pull/8761)

```sql
CALL convert_to_rowstore('_timescaledb_internal._hyper_1_1_chunk');
CALL convert_to_columnstore('_timescaledb_internal._hyper_1_1_chunk');
```

If the pre-upgrade installation used the official AMD64 APT package, its legacy hashing scheme is compatible. This server setting enables reading its legacy indexes in SELECT queries. [Legacy bloom indexes](https://github.com/timescale/timescaledb/pull/8761)

```conf
timescaledb.read_legacy_bloom1_v1 = on
```

### Upgrade block for `int2` bloom indexes

*(2.27.0)*

Manually drop affected bloom sparse indexes on compressed `int2` columns before upgrading. The upgrade blocks databases with these indexes because they can cause `SELECT` to omit matching rows. [Upgrade block](https://github.com/timescale/timescaledb/pull/9579)

### Automatic removal of incompatible smallint bloom indexes

*(github-releases)*

Starting with 2.28.2, the extension upgrade automatically drops incompatible bloom sparse indexes on compressed `smallint` (`int2`) columns. [Upgrade migration](https://github.com/timescale/timescaledb/pull/10164)

### Composite bloom index migration

*(2.27.0)*

To keep using composite bloom indexes built in 2.26, run the migration script when upgrading to 2.27. It renames the legacy metadata columns through a catalog-only migration. [Migration script](https://github.com/timescale/timescaledb-extras/blob/main/utils/2.27.x-fix-composite-bloom-columns.sql)

## Sparse-index downgrade and subsequent upgrade

### First and last sparse indexes

*(2.28.0)*

Newly compressed chunks use `first` and `last` sparse indexes for `orderby` metadata. If those indexes remain after a downgrade, a subsequent upgrade is blocked. [Metadata on new chunks](https://github.com/timescale/timescaledb/pull/9784) · [Upgrade guard](https://github.com/timescale/timescaledb/pull/9967)

## Removed helpers, functions, and debug schema

### Removed chunk table helper

*(2.20.0)*

`_timescaledb_functions.create_chunk_table` has been removed.

### `time_bucket_ng` removed

*(2.25.0)*

The `time_bucket_ng` function has been removed. [Function removal](https://github.com/timescale/timescaledb/pull/8229)

### Debug schema removed

*(2.25.0)*

The `_timescaledb_debug` schema has been removed. [Schema removal](https://github.com/timescale/timescaledb/pull/9016)

### Relation ACL repair function removed

*(2.27.0)*

Remove calls to `_timescaledb_functions.repair_relation_acls` from maintenance scripts that run on 2.27. [Function removal](https://github.com/timescale/timescaledb/pull/9458)

## Catalog query compatibility

### Chunk catalog column removed

*(2.26.0)*

`_timescaledb_catalog.chunk` no longer has a `dropped` column. Update catalog queries that select or filter on it before upgrading. [Catalog change](https://github.com/timescale/timescaledb/pull/9142)

### Chunk constraint compatibility view

*(2.28.0)*

`_timescaledb_catalog.chunk_constraint` is now a temporary compatibility view. Migrate queries that read it to supported informational views before the compatibility view is removed. [Catalog change](https://github.com/timescale/timescaledb/pull/9915) · [Informational views](https://www.tigerdata.com/docs/reference/timescaledb/informational-views)

### Compression metadata in the catalogs

*(2.29.0)*

The chunk catalog stores relation references as `regclass` and no longer tracks compressed relations as separate chunks. Compression also stops creating separate hypertable catalog entries. Update catalog queries that rely on those entries. [Chunk entries](https://github.com/timescale/timescaledb/pull/10118) · [Hypertable entries](https://github.com/timescale/timescaledb/pull/10204) · [Relation references](https://github.com/timescale/timescaledb/pull/10231)

### Compression settings during upgrade

*(2.27.1)*

The upgrade removes orphaned `compression_settings` entries before migrating the catalog table. [Migration cleanup](https://github.com/timescale/timescaledb/pull/9795)

## Extension updates and recreation

### Skipping psql startup files during an extension upgrade

*(github-releases)*

Connect with `psql -X` for the extension update. This skips `.psqlrc` commands that could load the old extension version before the update runs. [Upgrade instructions](https://github.com/timescale/timescaledb/releases/tag/2.27.1)

```sh
psql -X -d metrics -c 'ALTER EXTENSION timescaledb UPDATE;'
```

### Extension updates in a transaction block

*(2.29.0)*

`ALTER EXTENSION timescaledb UPDATE` can now run inside an explicit transaction block. [Transactional extension update](https://github.com/timescale/timescaledb/pull/10313)

### Extension recreation in the same session

*(2.26.0)*

A session can now run `CREATE EXTENSION timescaledb` after dropping the extension in that session. [Extension recreation](https://github.com/timescale/timescaledb/pull/9376)

### Extension updates with all-tables publications

*(2026-09-timescale-timescaledb-release-notes)*

2.30.0 fixes an extension update failure in databases with a `FOR ALL TABLES` publication by allowing deletes from the policy chunk statistics table. [Update failure](https://github.com/timescale/timescaledb/issues/10477) · [Policy stats fix](https://github.com/timescale/timescaledb/pull/10539)

### Upgrades with leftover materialization ranges

*(2026-11-timescale-timescaledb-release-notes)*

2.32.1 fixes a failure in the migration to 2.28.0 when dropped continuous aggregates left behind materialization ranges. [Migration fix](https://github.com/timescale/timescaledb/pull/11094)

## Images, source builds, and platform packages

### Container image distribution

*(2.18.0)*

The release stops building Bitnami images and recommends the `timescale/timescaledb-ha` image.

### PostgreSQL ABI check for source builds

*(2.18.0)*

Source builds now reject PostgreSQL versions with a known incompatible extension ABI.

### Windows installation archives for 2.27.0

*(github-releases)*

For a 2.27.0 install on Windows x86-64, use the replacement archive for your PostgreSQL major version. The original release attachments have a packaging defect. [PostgreSQL 15](https://database-eng-exceptional-releases.s3.amazonaws.com/2.27.0/timescaledb-postgresql-15-windows-amd64.zip) · [PostgreSQL 16](https://database-eng-exceptional-releases.s3.amazonaws.com/2.27.0/timescaledb-postgresql-16-windows-amd64.zip) · [PostgreSQL 17](https://database-eng-exceptional-releases.s3.amazonaws.com/2.27.0/timescaledb-postgresql-17-windows-amd64.zip) · [PostgreSQL 18](https://database-eng-exceptional-releases.s3.amazonaws.com/2.27.0/timescaledb-postgresql-18-windows-amd64.zip)

### PostgreSQL 16 packages on AL/10

*(2026-10-timescale-timescaledb-release-notes)*

If the original 2.31.0 package for PostgreSQL 16 on AL/10 failed to install, retry the upgrade to fetch the corrected package. [Package update](https://github.com/timescale/timescaledb/releases/tag/2.31.0)

## Loader hooks with pgAudit

### Loader hook order with pgAudit

*(2026-10-timescale-timescaledb-release-notes)*

Put `pgaudit` after `timescaledb` in `shared_preload_libraries` so their hooks work together. Restart PostgreSQL after upgrading if you need the new hook ordering. [Loader changes](https://github.com/timescale/timescaledb/releases/tag/2.31.0)

```conf
shared_preload_libraries = 'timescaledb,pgaudit'
```

## Security fixes

### Security fixes in 2.29.1

*(github-releases)*

Upgrade to 2.29.1 or later for the security fixes listed in the 2.29.1 release notes. [Security advisory](https://github.com/timescale/timescaledb/security/advisories/GHSA-hcfx-29v5-2rcw)
