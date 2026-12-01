# Lakehouse and Storage

Load the sections relevant to the task. Batch attributions identify when each change applies; related migrations keep their earlier and later behavior together.

## Lakehouse catalogs and maintenance

### Lakehouse connector (477)

Create a Lakehouse catalog with `connector.name=lakehouse`.

### Lakehouse maintenance procedures (2026-10-trino-release-notes)

Run procedures such as `system.sync_partition_metadata` and `system.vacuum`, and table procedures such as `optimize` and `expire_snapshots`, through the Lakehouse catalog for the corresponding table formats. [#26753](https://github.com/trinodb/trino/issues/26753) [#26754](https://github.com/trinodb/trino/issues/26754)

## File-system migration and local storage

### Legacy object storage deprecation and removal

**470 — Legacy object storage file systems deprecated.**

The Delta Lake, Hive, Hudi, and Iceberg connectors deprecate their legacy file systems for Azure Storage, Google Cloud Storage, IBM Cloud Object Storage, S3, and S3-compatible object stores. Migration guides are available for Azure Storage, Google Cloud Storage, and S3.

**481 — Legacy object storage removed.**

Migrate Delta Lake, Hive, Iceberg, and Lakehouse catalogs to native file systems for Azure Storage, Google Cloud Storage, IBM Cloud Object Storage, S3, and S3-compatible systems. `fs.hadoop.enabled` now applies only to HDFS.

### Local file-system support (471)

Delta Lake, Hive, Hudi, and Iceberg catalogs can use the local file system for table data.

### Alluxio storage removal (482)

Migrate fault-tolerant exchanges off Alluxio-backed storage. In Delta Lake, Hive, Hudi, and Iceberg, Alluxio use is now limited to file-system caching.

### Catalog properties removed (480)

Remove `hive.write-validation-threads`, `hive.fs.new-file-inherit-ownership`, and `gcs.use-access-token` from Delta Lake, Hive, Hudi, and Iceberg catalogs.

## S3 storage, authentication, and requests

### S3 security mapping with SSE-C (469)

S3 security mappings support server-side encryption with customer-provided keys (SSE-C) for Delta Lake, Hive, Hudi, and Iceberg.

### S3 write storage classes

**471 — S3 storage class for writes.**

Set the `s3.storage-class` catalog property to select the storage class for objects written to S3. Delta Lake, Hive, Hudi, and Iceberg support the property.

**475 — Native S3 write storage classes.**

The native S3 filesystem supports all S3 storage classes for writes from Delta Lake, Hive, and Iceberg.

### Cross-region reads with native S3 (475)

Delta Lake, Hive, and Iceberg can retrieve data from buckets in other regions through the native S3 filesystem.

### Native S3 request signing (476)

Delta Lake, Hive, and Iceberg can select the AWS signing protocol used to authenticate requests through the native S3 filesystem.

### S3 socket timeout rename (477)

Replace `s3.socket-read-timeout` with `s3.socket-timeout` in Delta Lake, Hive, Hudi, and Iceberg catalog configurations. For example, set `s3.socket-timeout=30s`.

### S3 writes after network failures (479-update-2)

Release 479 fixes a spurious `FileAlreadyExistsException` that could follow a network failure during an S3 write in Delta Lake, Hive, Hudi, or Iceberg. [#27330](https://github.com/trinodb/trino/issues/27330)

### Native S3 authentication (483)

Delta Lake, Hive, Hudi, Iceberg, and Lakehouse catalogs select the authentication mode with `s3.auth-type`. Set `s3.auth-type=IAM_ROLE` when `s3.iam-role` is configured, migrate `s3.use-web-identity-token-credentials-provider` to `s3.auth-type=WEB_IDENTITY`, and use `s3.auth-type=ANONYMOUS` to read public buckets.

### Native S3 write compatibility (2026-10-trino-release-notes)

In Hive, Delta Lake, Iceberg, and Lakehouse, `s3.checksum-algorithm` accepts `CRC32`, `CRC32C`, `SHA1`, or `SHA256` for writes. For S3-compatible endpoints that reject the expect-continue handshake or lack chunked encoding support, set `s3.expect-continue-enabled=false` or `s3.chunked-encoding-enabled=false`, respectively. [#31523](https://github.com/trinodb/trino/issues/31523) [#30534](https://github.com/trinodb/trino/issues/30534) [#31524](https://github.com/trinodb/trino/issues/31524)

## Google Cloud Storage and Azure

### Custom Google Cloud Storage endpoint (469)

Set `gcs.endpoint` in a Delta Lake, Hive, Hudi, or Iceberg catalog to use a custom Google Cloud Storage endpoint.

### AzureFS user-assigned managed identity (476)

Delta Lake, Hive, Hudi, and Iceberg can authenticate to AzureFS with a user-assigned managed identity.

### Unauthenticated Google Cloud Storage (477)

Delta Lake, Hive, Hudi, and Iceberg catalogs can use Google Cloud Storage without credentials.

### Google Cloud Storage authentication migration

**478 — Google Cloud Storage authentication setting.**

Use `gcs.auth-type` in Delta Lake, Hive, Hudi, and Iceberg catalog configurations. The `gcs.use-access-token` property is deprecated.

**479 — GCS application default credentials.**

Set `gcs.auth-type=APPLICATION_DEFAULT` to use application default credentials with Delta Lake, Hive, Hudi, or Iceberg. `SERVICE_ACCOUNT` now requires credentials.

### Google Cloud Storage paths containing `#` (480-update-2)

Delta Lake, Hudi, and Iceberg can access Google Cloud Storage files whose paths contain `#`. [#28292](https://github.com/trinodb/trino/issues/28292)

### Azure connection pool and request timeouts (481)

Set `azure.connection-pool-max-idle-time` and `azure.http-request-timeout` in Delta Lake, Hive, Hudi, Iceberg, or Lakehouse catalog configuration to tune connection idle time and HTTP request duration.

### Subdirectory-scoped Azure credentials (482-update-2)

Delta Lake and Iceberg can use vended credentials scoped to a subdirectory in Azure Storage with hierarchical namespaces enabled. [#29293](https://github.com/trinodb/trino/issues/29293)

## Shared caches and Glue access

### File-system cache metric attribution (469-update-2)

When several Delta Lake, Hive, or Iceberg catalogs use file-system caching, JMX metrics report the correct catalog information.

### Custom Glue endpoints (473)

Delta Lake, Hive, Hudi, and Iceberg honor overrides of the Glue endpoint URL.

### Glue views without a storage descriptor (476)

Delta Lake, Hive, and Iceberg can query Glue views whose catalog entries omit `StorageDescriptor`.

### File-system cache read metrics (477)

Use `EXPLAIN ANALYZE VERBOSE` to see metrics for reads from the file-system cache in Delta Lake, Hive, and Iceberg.

### Cache-aware scheduling configuration (481)

Replace the catalog property `fs.cache.preferred-hosts-count` with `node-scheduler.cache-preferred-hosts-count` in the coordinator configuration.

### Shared file-system cache (2026-10-trino-release-notes)

Configure the per-node shared cache with `cache-manager.config-files`. For Hive, Delta Lake, Iceberg, and Lakehouse, set `fs.cache.enabled` in the catalog and move `fs.cache.directories`, `fs.cache.max-sizes`, `fs.cache.max-disk-usage-percentages`, `fs.cache.ttl`, and `fs.cache.page-size` into the `alluxio` cache manager's configuration. [#29184](https://github.com/trinodb/trino/issues/29184)

## Parquet and ORC across connectors

### Parquet dates stored as integers (476)

Delta Lake, Hive, Hudi, and Iceberg can read `date` columns stored as integer values in Parquet files in cases that previously failed.

### ORC files with large row counts (476-update-2)

Hive and Iceberg can read ORC files with large row counts in cases that previously failed with `HIVE_CANNOT_OPEN_SPLIT`. [#25634](https://github.com/trinodb/trino/issues/25634)

### Parquet read correctness (477)

Delta Lake, Hive, Hudi, and Iceberg correct results for affected Parquet files written by old versions of PyArrow and for decimal columns whose declared precision differs from the precision in Parquet metadata.

### Large Parquet footers (477-update-2)

Release 477 fixes a worker out-of-memory crash that could occur while decoding unusually large Parquet footers in Delta Lake, Hive, Hudi, and Iceberg. [#25973](https://github.com/trinodb/trino/issues/25973)

### Oversized Parquet column values (479-update-2)

Delta Lake, Hive, Hudi, and Iceberg now fail the query when a Parquet column contains values too large to read. The worker stays up. [#27148](https://github.com/trinodb/trino/issues/27148)

### Parquet writer settings (480)

Migrate these removed properties in Delta Lake, Hive, Hudi, and Iceberg catalogs.

- Replace `parquet.optimized-writer.validation-percentage` with `parquet.writer.validation-percentage`.
- Replace `hive.parquet.writer.block-size` with `parquet.writer.block-size`.
- Replace `hive.parquet.writer.page-size` with `parquet.writer.page-size`.

### Parquet writer row limits (482)

In Delta Lake, Hive, Iceberg, and Lakehouse, cap rows per Parquet writer row group with `parquet.writer.block-row-count=100000` in the catalog or its `parquet_writer_block_row_count` catalog session property.

### Parquet string encoding (482)

Delta Lake, Hive, and Iceberg can use delta-length byte-array encoding for high-cardinality string columns in Parquet writes. Opt out with `parquet.writer.delta-length-byte-array-encoding-enabled=false`.

### ORC filters on `char` columns (483-update-2)

Release 483 corrects results for queries that filter on `char` columns in ORC files in Hive, Iceberg, and Lakehouse. [#30187](https://github.com/trinodb/trino/issues/30187)

## Delta Lake table definitions, metadata, and reads

### Delta Lake default compression (469)

New Delta Lake data files use `ZSTD` by default. The previous default was `SNAPPY`.

### Delta Lake variant reads

**471 — Delta Lake variant reads.**

The Delta Lake connector can read columns of type `variant`.

**476 — Delta Lake variant reads after optimization.**

Delta Lake tables with `variant` columns can be read after running the `optimize` table procedure.

**477 — Null Delta Lake variant values.**

The Delta Lake connector can read tables containing null values in `variant` columns in cases that previously failed.

### Cloned Delta Lake tables

**471 — Delta Lake cloned table reads.**

The Delta Lake connector can read cloned tables.

**473-474 — `MERGE` on cloned Delta Lake tables.**

Release 474 fixes `MERGE` failures when the target Delta Lake table is a clone.

### Delta Lake time travel by timestamp (476)

Use `FOR TIMESTAMP AS OF` to read a Delta Lake table as of a point in time.

```sql
SELECT *
FROM delta.analytics.events FOR TIMESTAMP AS OF TIMESTAMP '2025-06-04 12:00:00 UTC';
```

### Delta Lake statistics for supported columns (476)

Delta Lake computes statistics for supported columns even when the table includes column types that lack statistics support.

### Null JSON map values in Delta Lake (478-update-2)

Delta Lake can read `map(..., json)` columns with `NULL` map values. [#26700](https://github.com/trinodb/trino/issues/26700)

### Delta Lake writes to Databricks Runtime 17.3 tables (479-update-2)

The Delta Lake connector can now write to tables created by Databricks Runtime 17.3. [#27100](https://github.com/trinodb/trino/issues/27100)

### Delta Lake live-files cache removed (480)

Remove `metadata.live-files.cache-size`, `metadata.live-files.cache-ttl`, and `checkpoint-filtering.enabled` from Delta Lake configuration.

### Delta Lake table replacement (480)

`CREATE OR REPLACE TABLE` with a changed table definition no longer risks the table corruption fixed in this release.

### Delta Lake checksum metadata (481)

Delta Lake loads metadata and protocol information from checksum files. Disable this with `delta.load-metadata-from-checksum-file=false` in the catalog or the catalog session property `load_metadata_from_checksum_file` set to `false`.

### Delta Lake table location metadata (482)

Read the table location from the Delta Lake `$properties` metadata table.

### Delta Lake binary partition columns (482)

Use a partition column type other than `varbinary` when creating a Delta Lake table.

### Delta Lake UniForm drop restriction (2026-10-trino-release-notes)

`DROP TABLE` is disallowed for Delta Lake tables with UniForm enabled. [#31083](https://github.com/trinodb/trino/issues/31083)

### Hashed Delta Lake file paths (2026-10-trino-release-notes)

Set `delta.object-store-layout.enabled=true` in a Delta Lake catalog or `object_store_layout_enabled=true` on a Delta Lake table to write data under hash-based directory prefixes. Lakehouse also supports the table property for Delta Lake tables. [#24199](https://github.com/trinodb/trino/issues/24199)

## Delta Lake writes, deletion vectors, and maintenance

### Delta Lake deletion vectors (469-update-2)

Release 469 corrects results from reads and updates on Delta Lake tables with deletion vectors enabled.

### Delta Lake vacuum safety and deletion vectors

**470 — Delta Lake vacuum safety.**

Release 470 fixes a bug that could corrupt Delta Lake tables when running the `vacuum` procedure.

**2026-10-trino-release-notes — Delta Lake vacuum with deletion vectors.**

`system.vacuum` supports tables with deletion vectors. [#22809](https://github.com/trinodb/trino/issues/22809)

### Large Delta Lake checkpoints (471-update-2)

Release 471 fixes write failures for large Delta Lake checkpoint files.

### Concurrent Delta Lake modifications (472)

The Delta Lake connector handles highly concurrent table modifications more reliably.

### Delta Lake deletion-vector checkpoints and partition paths (477)

Release 477 corrects malformed checkpoint writes when deletion vectors are enabled and incorrect reads when a deletion-vector table has special characters in a partition path.

### Delta Lake S3 conditional writes and permissions

**479 — Delta Lake conditional writes on S3.**

Replace `s3.exclusive-create` with `delta.s3.transaction-log-conditional-writes.enabled` for Delta Lake. In release 479, writing to Delta Lake tables on S3 requires the `s3:PutObjectTagging` permission unless the new property is set to `false`.

**480 — Delta Lake writes on S3.**

Release 480 drops the `s3:PutObjectTagging` permission requirement for writes to Delta Lake tables on S3.

### Delta Lake deletes on indexed Parquet files (481)

`DELETE` now targets the correct rows on Delta Lake tables backed by Parquet files with column indexes, including files written by Spark.

### Delta Lake failed-write cleanup (482)

Release 482 fixes a data-loss case where cleanup of a failed write could remove active files from a Delta Lake table with deletion vectors.

### Delta Lake deletion-vector interoperability (483-update-2)

Release 483 fixes deletion-vector writes that produced files other Delta Lake readers rejected. [#30355](https://github.com/trinodb/trino/issues/30355)

### Delta Lake deletion vectors after failed writes (483-update-2)

Release 483 prevents failed writes from leaving orphaned deletion-vector files. [#30342](https://github.com/trinodb/trino/issues/30342)

## Hive and shared metastore configuration

### Hive AWS SDK retry metrics (469)

Hive reports logical AWS SDK client retries separately from lower-level HTTP client retries.

### Hive Glacier reads and property rename

**471 — Restored S3 Glacier reads in Hive.**

Use this Hive catalog setting to include restored S3 Glacier objects in reads.

```properties
hive.s3.storage-class-filter=READ_NON_GLACIER_AND_RESTORED
```

**475 — Hive Glacier filter rename.**

Replace `hive.s3.storage-class-filter` with `hive.s3-glacier-filter` in the Hive catalog configuration.

```properties
hive.s3-glacier-filter=READ_NON_GLACIER_AND_RESTORED
```

### Glue v1 metastore removal (473)

Release 473 removes the `glue-v1` metastore type from Delta Lake, Hive, and Hudi. Migrate catalogs that use this metastore type before upgrading.

### Databricks Unity catalog integration removal (473)

Release 473 removes the deprecated Databricks Unity catalog integration from Delta Lake and Hive.

### Hive view column comments (475)

Hive exposes column comments on views.

### Injected Hive partition projection (475)

Hive queries can use multiple predicates on partition projection columns of the injected type.

### Hive metastore lock cleanup (475-update-2)

The Hive connector releases metastore locks if lock acquisition fails. [#25380](https://github.com/trinodb/trino/issues/25380)

### Hive directory listing cache exclusions (476)

Set `hive.file-status-cache.excluded-tables` in the Hive catalog configuration to bypass the directory listing cache for selected tables.

```properties
hive.file-status-cache.excluded-tables=analytics.events
```

### Hive date partition projection (477)

Date partition projection honors the `partition_projection_format` column property.

### Hive text-file read time (477-update-2)

Release 477 corrects the physical input read time metric for Hive tables containing text files. [#26612](https://github.com/trinodb/trino/issues/26612)

### Hive metadata cache flush with metastore impersonation (478-update-2)

The Hive connector's `flush_metadata_cache` procedure can run with metastore impersonation enabled. [#27059](https://github.com/trinodb/trino/issues/27059)

### Hive table listings with invalid Glue metadata (479-update-2)

Hive table listings can now succeed when AWS Glue contains invalid table metadata. [#27525](https://github.com/trinodb/trino/issues/27525)

### Timestamp operations with Hive Metastore 4 (480)

`INSERT` and `ANALYZE` work on Hive tables with `timestamp` columns backed by Hive Metastore 4.

### Table creation with Hive Metastore 3.1 (481-update-2)

Release 481 fixes table creation failures when the Hive connector uses Hive Metastore 3.1. [#28798](https://github.com/trinodb/trino/issues/28798)

### Hive files without bucket names (481-update-2)

Release 481 fixes a bucket-number parsing failure on Hive tables backed by files without bucket names. [#28632](https://github.com/trinodb/trino/issues/28632)

### Hive split sizing (482)

Use `hive.parquet.max-split-size` to cap Parquet splits and `hive.max-split-size` for other formats. Remove `hive.max-initial-splits` and `hive.max-initial-split-size` from catalog configuration.

### Hive storage format default (2026-10-trino-release-notes)

`hive.storage-format` defaults to `PARQUET` in Hive and Lakehouse. Set `hive.storage-format=ORC` to keep using ORC by default. [#30818](https://github.com/trinodb/trino/issues/30818)

### Metadata timestamps in UTC (2026-10-trino-release-notes)

Hive's `$file_modified_time` and Iceberg's zoned timestamps in `$snapshots`, `$history`, and `$metadata_log_entries` are returned in UTC. Iceberg's `$history` reports when each snapshot became current and lists only snapshots that became current. [#31239](https://github.com/trinodb/trino/issues/31239) [#31356](https://github.com/trinodb/trino/issues/31356) [#31102](https://github.com/trinodb/trino/issues/31102)

## Hive file formats and parsing

### Non-finite values in Hive JSON files (469-update-2)

The Hive connector prevents `NaN`, `Infinity`, and `-Infinity` from being written as invalid JSON.

### Partitioned Hive tables using OpenX JSON (475)

Release 475 fixes failures and incorrect results when reading partitioned Hive tables using the OpenX JSON SerDe.

### Hive timestamps with surrounding whitespace (475)

The Hive Regex and OpenX JSON deserializers correctly read timestamp values with leading or trailing spaces.

### Hive OpenX JSON timestamp parsing (476)

The OpenX JSON reader accepts additional timestamp formats beyond those with a space between the date and time.

### Hive Esri JSON reads (477)

The Hive connector can read Esri JSON tables.

### Hive Elephantbird protobuf reads (477)

The Hive connector can deserialize Twitter Elephantbird protobuf data.

### Extended Hive boolean literals (477)

Hive text-file formats honor `extended_boolean_literal`.

### Hive OpenCSV quoting and escaping (477)

The Hive connector can read OpenCSV tables with quoting and escaping disabled.

### Encrypted Parquet reads in Hive (478)

The Hive connector supports reading encrypted Parquet files.

### Historical dates in ORC files written by Hive (478)

Apache Hive can correctly read dates and timestamps before `1582-10-15` in ORC files written by the Trino Hive connector.

### Nanosecond timestamps in Hive (480)

Hive reads nanosecond-precision Parquet timestamps into `timestamp(9) with time zone` columns.

### Hive Esri GeoJSON (481)

The Hive connector can read tables in Esri GeoJSON format.

### Hive last-column parsing (2026-10-trino-release-notes)

Set the Hive table property `last_column_takes_rest=true` to read the remainder of each line into the last column for `TEXTFILE`, `RCTEXT`, and `SEQUENCEFILE` tables. [#30938](https://github.com/trinodb/trino/issues/30938)

## Hudi reads and split sizing

### Empty Hudi partitions (473)

Hudi queries can read empty partitions without getting stuck.

### Hudi Parquet read batch size (477)

Set `parquet.max-read-block-row-count` in the Hudi catalog or override it with the catalog session property `parquet_max_read_block_row_count`.

```sql
SET SESSION hudi.parquet_max_read_block_row_count = 4096;
```

### Hudi queries over empty HDFS directories (479-update-2)

Hudi queries over HDFS can now run when the scanned directories include empty ones. [#26897](https://github.com/trinodb/trino/issues/26897)

### Hudi split-size limit (483)

Set `hudi.max-split-size` in the catalog to cap the size of read splits.
