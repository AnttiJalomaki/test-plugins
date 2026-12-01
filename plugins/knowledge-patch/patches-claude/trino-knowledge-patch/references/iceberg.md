# Iceberg

Load the sections relevant to the task. Batch attributions identify when each change applies; related migrations keep their earlier and later behavior together.

## Table definitions, data types, and write properties

### Iceberg bloom filter columns (469)

Set `parquet_bloom_filter_columns` for Parquet or `orc_bloom_filter_columns` for ORC to specify which columns get bloom filters.

```sql
CREATE TABLE iceberg.analytics.events (
    event_id bigint
) WITH (format = 'PARQUET', parquet_bloom_filter_columns = ARRAY['event_id']);
```

### Iceberg tables with multiple nested partition columns (469-update-2)

Queries can read Iceberg tables that use multiple nested columns for partitioning.

### Iceberg commit retries (470)

Set the `max_commit_retry` table property to control how many times Iceberg retries a commit.

```sql
CREATE TABLE iceberg.analytics.events (event_id bigint)
WITH (max_commit_retry = 8);
```

### Iceberg column names containing dots (470)

When adding an Iceberg column with a literal dot in its name, quote the name as one identifier.

```sql
ALTER TABLE iceberg.analytics.events ADD COLUMN "event.id" bigint;
```

### Iceberg equality deletes on nested fields (470)

Queries can read Iceberg tables with equality deletes that reference nested fields.

### Writer limits for partitioned Iceberg tables (471)

Writes to partitioned Iceberg tables respect the `task.max-writer-count` configuration property.

### Iceberg compression properties and compatibility

**473 — Iceberg compression properties on table creation.**

When creating a table, the Iceberg connector writes the selected codec to the Iceberg table property for the data file format, such as `write.parquet.compression-codec` for Parquet.

**477 — Iceberg table compression codec.**

Configure the codec on the Iceberg table with `compression_codec`. Remove uses of the `compression_codec` session property.

```sql
CREATE TABLE iceberg.analytics.events (event_id bigint)
WITH (compression_codec = 'ZSTD');
```

**480 — Iceberg Parquet compression compatibility.**

Iceberg can read tables with `write.parquet.compression-codec=LZ4`. Trino writes the codec property value in the form required by the Iceberg specification.

### Iceberg partitions per writer (476)

Override the catalog setting `iceberg.max-partitions-per-writer` for the current session with the catalog session property `max_partitions_per_writer`.

```sql
SET SESSION iceberg.max_partitions_per_writer = 64;
```

### Iceberg v3 tables (480)

The connector can create, write to, and delete from Iceberg v3 tables, including tables with column defaults and row lineage. `optimize`, `expire_snapshots`, and `remove_orphan_files` also support v3.

```sql
CREATE TABLE iceberg.analytics.jobs (job_id bigint, attempts integer DEFAULT 0)
WITH (format_version = 3);
```

### Iceberg nested collection types (480)

Use `ALTER COLUMN ... SET DATA TYPE` to change a type nested inside an Iceberg `array` or `map` column.

```sql
ALTER TABLE iceberg.analytics.devices
    ALTER COLUMN measurements.element SET DATA TYPE bigint;
```

### Iceberg partition spec updates (480)

Updating the partition spec with `ALTER TABLE ... SET PROPERTIES` preserves existing partition columns that the operation should retain.

### Iceberg v3 `variant` (481)

Iceberg v3 tables have experimental support for the Iceberg specification's `variant` type. The SPI, JDBC driver, and CLI support the type, and older CLI versions render the values as JSON.

### Iceberg v3 nanosecond timestamps (481)

Iceberg v3 tables support reads and writes of `timestamp(9)` and `timestamp(9) with time zone`.

### Iceberg data locations (482)

Set `data_location` on an Iceberg table with `object_store_layout_enabled` set to either `true` or `false`.

### Iceberg partitioned object paths (482)

Use the Iceberg table property `write.object-storage.partitioned-paths` to control whether object-storage paths include partition paths.

### Iceberg Parquet footer caching (482)

Configure Parquet footer caching with the `iceberg.parquet-footer-cache.type` catalog property.

### Iceberg split sizing (482)

Use `iceberg.max-split-size` in the catalog or `max_split_size` as a catalog session property. Replace uses of `experimental_split_size`.

### Iceberg write-size table properties (482)

Move `target_max_file_size` and `parquet_writer_row_group_size` from session settings to table properties. The `parquet_writer_block_size` session alias was also removed, and Iceberg persists the table values as `write.target-file-size-bytes` and `write.parquet.row-group-size-bytes`.

```sql
CREATE TABLE iceberg.analytics.events (id bigint)
WITH (target_max_file_size = '512MB', parquet_writer_row_group_size = '128MB');
```

### Iceberg v3 spatial columns (482)

Iceberg v3 tables support reads and writes of `geometry` and `geography` columns.

### Iceberg variant metadata limit (482)

Iceberg supports up to 128 MB of `variant` metadata, up from 16 MB.

## Metadata tables, statistics, and query inspection

### Iceberg manifest entry metadata tables

**469 — Iceberg manifest entry metadata tables.**

Use `$entries` for manifest entries in the current snapshot and `$all_entries` for entries across snapshots.

```sql
SELECT * FROM iceberg.analytics."events$entries";
SELECT * FROM iceberg.analytics."events$all_entries";
```

**470 — Iceberg metadata reads with equality deletes.**

The `$entries` and `$all_entries` metadata tables can be queried for Iceberg tables with equality deletes.

**481-update-2 — Iceberg manifest entry reads.**

Release 481 fixes a failure when reading the Iceberg `$entries` and `$all_entries` metadata tables. [#29211](https://github.com/trinodb/trino/issues/29211)

### Iceberg change history completeness (469-update-2)

Release 469 fixes incomplete results from the Iceberg `table_changes` table function.

### Iceberg partition column (472)

Select the hidden `"$partition"` column to inspect the partition values for each row in an Iceberg table.

```sql
SELECT "$partition" FROM iceberg.analytics.events;
```

### Iceberg table property metadata (473)

The Iceberg `$properties` metadata table exposes additional table properties. [#24812](https://github.com/trinodb/trino/issues/24812)

### Iceberg table inventory (475)

Query `system.iceberg_tables` within an Iceberg catalog to list only Iceberg tables.

```sql
SELECT * FROM iceberg.system.iceberg_tables;
```

### Iceberg partition statistics for added columns (475)

The Iceberg `$partitions` metadata table can return statistics for columns added after table creation.

### Iceberg analysis before the first snapshot (475)

`ANALYZE` works on Iceberg tables that have no snapshots.

### Manifest counts, references, and content

**476 — Iceberg manifest metadata.**

The `$all_manifests` metadata table adds `added_delete_files_count`, `existing_delete_files_count`, `deleted_delete_files_count`, and `reference_snapshot_id`.

**480 — Iceberg manifest content.**

Query the new `content` column in `$manifests` or `$all_manifests` to distinguish data manifests from delete manifests.

### Iceberg split generation metrics (476)

Use `EXPLAIN ANALYZE VERBOSE` to see detailed Iceberg split generation metrics.

### Iceberg statistics on table replacement (478)

Replacing an Iceberg table collects distinct-value counts for all columns.

### File metadata, snapshot IDs, and typed bounds

**479-update-2 — Iceberg `$files` after partitioning changes.**

The `$files` metadata table can now be queried after the table's partitioning changes. [#26746](https://github.com/trinodb/trino/issues/26746)

**480-update-2 — Iceberg file modification times with equality deletes.**

`$file_modified_time` can be read from Iceberg tables that have equality-delete files. [#27850](https://github.com/trinodb/trino/issues/27850)

**480-update-2 — Iceberg `$files` through Lakehouse.**

Query the Iceberg `$files` metadata table through the Lakehouse catalog to inspect the table's files. Release 480 fixes failures on this path. [#26751](https://github.com/trinodb/trino/issues/26751)

**481 — Iceberg file snapshot IDs.**

Query `added_snapshot_id` in the Iceberg `$files` metadata table to identify the snapshot that added each file.

```sql
SELECT added_snapshot_id FROM iceberg.analytics."events$files";
```

**482 — Iceberg typed file bounds.**

The `$files` metadata table exposes `lower_bounds` and `upper_bounds` as typed rows. Replace field-ID map lookups and map-to-JSON casts in existing queries with named field access where individual bounds are needed.

```sql
SELECT lower_bounds.id, upper_bounds.id FROM iceberg.analytics."events$files";
```

### Iceberg extended-statistics settings removed (480)

Remove `iceberg.extended-statistics.enabled` from catalog configuration and `extended_statistics_enabled` from catalog session settings.

### Iceberg joins on metadata columns (480-update-2)

Release 480 fixes failures when a join uses Iceberg metadata columns. [#27984](https://github.com/trinodb/trino/issues/27984)

### Iceberg statistics after a column type change (482-update-2)

Iceberg can read column statistics after the column's type changes. [#29802](https://github.com/trinodb/trino/issues/29802)

## Maintenance, retention, imports, and concurrent writes

### Iceberg snapshot rollback (469)

Use the `rollback_to_snapshot` table procedure. The catalog-level `system.rollback_to_snapshot` procedure is deprecated.

```sql
ALTER TABLE iceberg.analytics.events EXECUTE rollback_to_snapshot(snapshot_id => 8954597067493422955);
```

### Iceberg metadata cleanup after commit

**469 — Iceberg metadata cleanup after commit.**

When the Iceberg table property `write.metadata.delete-after-commit.enabled` is `true`, commits remove the oldest tracked version metadata files.

**480 — Iceberg metadata version retention.**

Set `delete_after_commit_enabled` to clean up old metadata files after a commit and `max_previous_versions` to control how many prior metadata versions to retain.

```sql
CREATE TABLE iceberg.analytics.events (event_id bigint)
WITH (delete_after_commit_enabled = true, max_previous_versions = 10);
```

### Iceberg manifest optimization (470)

Use the `optimize_manifests` table procedure to rewrite a table's Iceberg manifests.

```sql
ALTER TABLE iceberg.analytics.events EXECUTE optimize_manifests;
```

### Concurrent Iceberg `MERGE` statements (471-update-2)

Concurrent `MERGE` statements on Iceberg tables can succeed in cases that previously failed conflict detection.

### Iceberg reads after deletes (472)

Reads from Iceberg tables return corrected results after rows have been deleted.

### Iceberg migration with special characters in partition column names (475)

The Iceberg `migrate` procedure accepts tables partitioned on columns with special characters in their names.

### Concurrent Iceberg table modifications (475-update-2)

Release 475 fixes a failure that could occur when multiple queries modify the same Iceberg table concurrently. [#25445](https://github.com/trinodb/trino/issues/25445)

### Iceberg `OPTIMIZE` with concurrent deletes (475-update-2)

Release 475 fixes commit conflicts that could cause `OPTIMIZE` to fail when certain `DELETE` queries run against the same table. [#25584](https://github.com/trinodb/trino/issues/25584)

### Iceberg bucket execution (476-update-2)

Release 476 fixes an intermittent failure that could occur with `iceberg.bucket-execution` enabled. [#25125](https://github.com/trinodb/trino/issues/25125)

### Concurrent writes to Iceberg tables with many manifests (476-update-2)

Release 476 fixes query timeouts that could occur during concurrent writes to Iceberg tables with many manifest files. [#24751](https://github.com/trinodb/trino/issues/24751)

### Iceberg manifest optimization with null partitions (477)

`optimize_manifests` accepts tables with null values in top-level partition columns.

### Iceberg manifest optimization on partitioned tables (477-update-2)

Release 477 fixes a coordinator out-of-memory failure that could occur when running `optimize_manifests` on partitioned Iceberg tables. [#26323](https://github.com/trinodb/trino/issues/26323)

### Iceberg orphan-file removal metrics (478)

`remove_orphan_files` returns execution metrics.

### Iceberg manifest optimization before the first snapshot (478)

`optimize_manifests` can run on Iceberg tables with no snapshots.

### Explaining Iceberg optimization (478)

Iceberg supports `EXPLAIN` and `EXPLAIN ANALYZE` for `ALTER TABLE … EXECUTE OPTIMIZE`.

### Iceberg file imports from another table (478-update-2)

Release 478 fixes a column-count mismatch error that could occur when running Iceberg's `add_files_from_table` procedure. [#26774](https://github.com/trinodb/trino/issues/26774)

### Iceberg reads of Avro files migrated from Hive (478-update-2)

Release 478 fixes incorrect results when Iceberg reads Avro files migrated from Hive. [#26863](https://github.com/trinodb/trino/issues/26863)

### Iceberg snapshot expiration options (479)

`expire_snapshots` accepts `retain_last` to keep a minimum number of recent snapshots and `clean_expired_metadata` to clean up expired metadata.

```sql
ALTER TABLE iceberg.analytics.events EXECUTE expire_snapshots(
    retention_threshold => '7d', retain_last => 3, clean_expired_metadata => true
);
```

### Iceberg equality-delete cleanup (480)

A partition-filtered `optimize` can clean up equality-delete files scoped to the selected partitions.

### Iceberg procedure execution metrics (481)

Iceberg reports execution metrics for `add_files`, `add_files_from_table`, and `optimize`.

### Iceberg optimization of required columns (483)

`OPTIMIZE` fails if a `NOT NULL` column contains a `NULL`, preventing the operation from corrupting the table.

### Iceberg sort order (2026-10-trino-release-notes)

In Iceberg and Lakehouse, the `sorted_by` argument to `optimize` sets the sort order used when rewriting Iceberg data files. The Iceberg `sorted_by` table property also supports nested fields. [#31274](https://github.com/trinodb/trino/issues/31274) [#19620](https://github.com/trinodb/trino/issues/19620)

```sql
ALTER TABLE iceberg.analytics.events EXECUTE optimize(sorted_by => ARRAY['event_time']);
```

### Iceberg file retention (2026-10-trino-release-notes)

Set the Iceberg table property `gc_enabled=false` to prevent snapshot expiration, orphan file removal, and `DROP TABLE` from deleting table files. [#31218](https://github.com/trinodb/trino/issues/31218)

### Registering Iceberg metadata from a custom location (2026-10-trino-release-notes)

Pass `metadata_location` to the Iceberg `register_table` procedure when the table's metadata file is outside the default metadata directory. [#31164](https://github.com/trinodb/trino/issues/31164)

### Iceberg equality-delete configuration removal (2026-10-trino-release-notes)

Remove `iceberg.equality-deletes-blocks-hash-enabled` from Iceberg and Lakehouse catalog configurations. [#31286](https://github.com/trinodb/trino/issues/31286)

## Views and materialized views

### Iceberg materialized view cleanup

**475 — Iceberg materialized view snapshot cleanup.**

Refreshing an Iceberg materialized view cleans up old snapshots.

**480 — Iceberg materialized view cleanup.**

Refreshing an Iceberg materialized view cleans up unused files.

### Iceberg materialized view refresh failures (477-update-2)

Release 477 fixes a regression that could cause `REFRESH MATERIALIZED VIEW` to fail in Iceberg. [#26051](https://github.com/trinodb/trino/issues/26051)

### Iceberg materialized views with unavailable base tables (479)

Within the grace period, queries can read an Iceberg materialized view's stored results when a base Iceberg table is missing or corrupt.

### Iceberg REST and JDBC view locations (482)

Set the `location` property when creating a view in an Iceberg REST or JDBC catalog. `CREATE OR REPLACE VIEW` now preserves the existing custom storage location.

### Iceberg materialized view replacement (482)

`CREATE OR REPLACE MATERIALIZED VIEW` now preserves the data of an Iceberg materialized view with a fixed storage location in the case that previously lost it.

### Iceberg materialized view metadata (483)

Query metadata tables such as `$files`, `$snapshots`, and `$partitions` for Iceberg materialized views.

```sql
SELECT * FROM iceberg.analytics."daily_orders$snapshots";
```

### Iceberg JDBC catalog view listings (483-update-2)

View listings for a schema in an Iceberg JDBC catalog now exclude views from unrelated schemas. [#29738](https://github.com/trinodb/trino/issues/29738)

### Iceberg view maintenance (2026-10-trino-release-notes)

Iceberg supports `ALTER VIEW ... REFRESH`, comments on materialized views, and running table procedures such as `optimize` and `expire_snapshots` on materialized views. Connectors implementing materialized-view procedures expose the table handle with `ConnectorMetadata.getMaterializedViewTableHandleForExecute()`. [#30954](https://github.com/trinodb/trino/issues/30954) [#31279](https://github.com/trinodb/trino/issues/31279) [#21797](https://github.com/trinodb/trino/issues/21797) [#30868](https://github.com/trinodb/trino/issues/30868)

```sql
ALTER MATERIALIZED VIEW iceberg.analytics.daily_orders EXECUTE optimize;
COMMENT ON MATERIALIZED VIEW iceberg.analytics.daily_orders IS 'Daily order totals';
```

## Catalog integrations, Glue, and JDBC

### Iceberg metadata caching with Hive metastore (470)

Iceberg catalogs backed by the Hive metastore can cache table metadata.

### Iceberg support for S3 Tables (471)

The Iceberg connector supports S3 Tables.

### Iceberg Glue catalog IDs (475)

The Iceberg Glue catalog honors `hive.metastore.glue.catalogid` when it is set.

### Iceberg schema DDL with unsupported properties (478)

`SHOW CREATE SCHEMA` can run on schemas with unsupported properties when using a REST, Glue, or Nessie catalog.

### Iceberg JDBC catalog schema V0 (480-update-2)

Release 480 restores table reads for Iceberg JDBC catalogs configured with `iceberg.jdbc-catalog.schema-version=V0`. [#28419](https://github.com/trinodb/trino/issues/28419)

### Iceberg Glue column and comment listings (482-update-2)

Listings of columns or comments in an Iceberg Glue catalog can complete when access to one of the tables is denied. [#29995](https://github.com/trinodb/trino/issues/29995)

### Iceberg metadata after a Hive metastore commit failure (483-update-2)

Release 483 protects table metadata when the Hive metastore catalog reports a failed `CREATE TABLE` commit after the table has already been created. [#29973](https://github.com/trinodb/trino/issues/29973)

### Catalog-generated locations for Iceberg tables (483-update-2)

`CREATE TABLE` can use a table location generated by the catalog, including an Iceberg REST catalog. [#26742](https://github.com/trinodb/trino/issues/26742)

### Iceberg column comments in Glue (483-update-2)

Setting a column comment can now succeed when it contains characters that Glue rejects, such as newlines. [#30353](https://github.com/trinodb/trino/issues/30353)

### BigLake table creation (2026-10-trino-release-notes)

Set `iceberg.rest-catalog.server-assigned-table-location-enabled=true` to create tables through a BigLake Iceberg REST catalog with locations assigned by the catalog. [#30438](https://github.com/trinodb/trino/issues/30438)

## REST catalog authentication and requests

### Iceberg REST catalog session timeout (473-474)

Set `iceberg.rest-catalog.session-timeout` in the Iceberg catalog configuration to control the REST catalog session timeout. It defaults to `1h`.

```properties
iceberg.rest-catalog.session-timeout=30m
```

### Iceberg REST catalog OAuth token refresh (473-474)

OAuth token refresh is enabled by default for Iceberg REST catalogs. Disable it in the Iceberg catalog configuration with this setting.

```properties
iceberg.rest-catalog.oauth2.token-refresh-enabled=false
```

### Iceberg REST catalog authentication with IAM roles (475)

The Iceberg connector can authenticate to a REST catalog using an IAM role.

### Iceberg REST catalog SigV4 authentication (477)

Replace `iceberg.rest-catalog.sigv4-enabled` with `iceberg.rest-catalog.security=SIGV4` in the Iceberg catalog configuration.

### Iceberg REST catalog OAuth token exchange (479)

Control OAuth token exchange with `iceberg.rest-catalog.oauth2.token-exchange-enabled` in the catalog configuration.

### Iceberg REST catalog integrations (480)

Iceberg REST catalogs support BigLake metastore and can use temporary GCS credentials supplied by the catalog.

### Iceberg REST catalog vended credentials (481)

Iceberg REST catalogs can vend Azure credentials and refresh vended credentials for S3, GCS, and Azure.

### Iceberg REST catalog HTTP headers (481)

Configure custom HTTP headers for requests to an Iceberg REST catalog.

### Iceberg REST path-scoped credentials (482)

Iceberg REST catalogs support storage credentials scoped to a path prefix.

### Iceberg REST schema listings during namespace drops (482-update-2)

Listing schemas in an Iceberg REST catalog can complete when a nested namespace is dropped concurrently. [#29500](https://github.com/trinodb/trino/issues/29500)

### Google credentials and native file systems for REST catalogs

**483 — Iceberg REST catalog Google credentials.**

With `iceberg.rest-catalog.security=GOOGLE`, omit `gcs.json-key-file-path` to use Application Default Credentials for the Iceberg REST catalog.

**2026-10-trino-release-notes — Iceberg REST catalog credential changes.**

With `iceberg.rest-catalog.vended-credentials-enabled=true`, enable the warehouse's native file system, for example `fs.s3.enabled=true`. For `GOOGLE` security in Iceberg and Lakehouse, migrate catalog service-account keys from `gcs.json-key-file-path` to `iceberg.rest-catalog.google-json-key-file-path` or `iceberg.rest-catalog.google-json-key`. [#30634](https://github.com/trinodb/trino/issues/30634) [#31240](https://github.com/trinodb/trino/issues/31240)

### Iceberg REST catalog SigV4 requests (483-update-2)

Release 483 fixes a query failure that could occur when using an Iceberg REST catalog with SigV4 request signing. [#30163](https://github.com/trinodb/trino/issues/30163)

### Iceberg REST catalog SigV4 default credentials (2026-10-trino-release-notes)

SigV4 signing can use the default AWS credentials provider chain when the Iceberg REST catalog has no configured IAM role or access keys. [#25257](https://github.com/trinodb/trino/issues/25257)

### Iceberg REST request and metadata controls (2026-10-trino-release-notes)

Set `iceberg.rest-catalog.max-retries` to cap request retries, `iceberg.rest-catalog.metrics-reporting-enabled=false` to disable metric reporting, and `iceberg.rest-catalog.case-insensitive-name-matching.cache-max-size` to bound the name-mapping cache. Set `iceberg.rest-catalog.snapshot-loading-mode=REFS` for catalogs that support loading only referenced snapshots. [#31073](https://github.com/trinodb/trino/issues/31073) [#31075](https://github.com/trinodb/trino/issues/31075) [#30856](https://github.com/trinodb/trino/issues/30856) [#30612](https://github.com/trinodb/trino/issues/30612)

## Encrypted Parquet

### Encrypted Iceberg Parquet and KMS configuration

**483 — Encrypted Iceberg Parquet reads.**

The Iceberg and Lakehouse connectors can read Iceberg tables backed by encrypted Parquet files.

**2026-10-trino-release-notes — KMS connection for encrypted Parquet.**

Iceberg and Lakehouse can configure the KMS connection for encrypted Parquet reads using `aws.kms.region`, `aws.kms.endpoint`, `aws.kms.iam-role`, `aws.kms.access-key`, and `aws.kms.secret-key`. [#30371](https://github.com/trinodb/trino/issues/30371)
