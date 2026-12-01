# Lakehouse and object storage

## Contents

- [Catalog and file-system migrations](#catalog-and-file-system-migrations)
- [S3 authentication, encryption, writes, and timeouts](#s3-authentication-encryption-writes-and-timeouts)
- [Google Cloud Storage, Azure, and local file systems](#google-cloud-storage-azure-and-local-file-systems)
- [File-system caching and scheduling](#file-system-caching-and-scheduling)
- [Parquet and ORC across connectors](#parquet-and-orc-across-connectors)
- [Glue catalog interoperability](#glue-catalog-interoperability)
- [Delta Lake types, metadata, and table definitions](#delta-lake-types-metadata-and-table-definitions)
- [Delta Lake writes, deletion vectors, and maintenance](#delta-lake-writes-deletion-vectors-and-maintenance)
- [Hive formats, parsing, and timestamps](#hive-formats-parsing-and-timestamps)
- [Hive metadata, partitions, caching, and splits](#hive-metadata-partitions-caching-and-splits)
- [Hudi reads and split sizing](#hudi-reads-and-split-sizing)
- [Iceberg table types, schema, partitions, and locations](#iceberg-table-types-schema-partitions-and-locations)
- [Iceberg metadata tables and statistics](#iceberg-metadata-tables-and-statistics)
- [Iceberg maintenance, snapshots, retention, and concurrency](#iceberg-maintenance-snapshots-retention-and-concurrency)
- [Iceberg views and materialized views](#iceberg-views-and-materialized-views)
- [Iceberg REST, Glue, JDBC, and metastore catalogs](#iceberg-rest-glue-jdbc-and-metastore-catalogs)

## Catalog and file-system migrations

### Alluxio storage removal

(482)

Migrate fault-tolerant exchanges off Alluxio-backed storage. In Delta Lake, Hive, Hudi, and Iceberg, Alluxio use is now limited to file-system caching.

### Catalog properties removed

(480)

Remove `hive.write-validation-threads`, `hive.fs.new-file-inherit-ownership`, and `gcs.use-access-token` from Delta Lake, Hive, Hudi, and Iceberg catalogs.

### Databricks Unity catalog integration removal

(473)

Release 473 removes the deprecated Databricks Unity catalog integration from Delta Lake and Hive.

### Glue v1 metastore removal

(473)

Release 473 removes the `glue-v1` metastore type from Delta Lake, Hive, and Hudi. Migrate catalogs that use this metastore type before upgrading.

### Lakehouse connector

(477)

Create a Lakehouse catalog with `connector.name=lakehouse`.

### Lakehouse maintenance procedures

(2026-10-trino-release-notes)

Run procedures such as `system.sync_partition_metadata` and `system.vacuum`, and table procedures such as `optimize` and `expire_snapshots`, through the Lakehouse catalog for the corresponding table formats. [#26753](https://github.com/trinodb/trino/issues/26753) [#26754](https://github.com/trinodb/trino/issues/26754)

### Legacy object storage migration

(470)

The Delta Lake, Hive, Hudi, and Iceberg connectors deprecate their legacy file systems for Azure Storage, Google Cloud Storage, IBM Cloud Object Storage, S3, and S3-compatible object stores. Migration guides are available for Azure Storage, Google Cloud Storage, and S3.

(481)

Migrate Delta Lake, Hive, Iceberg, and Lakehouse catalogs to native file systems for Azure Storage, Google Cloud Storage, IBM Cloud Object Storage, S3, and S3-compatible systems. `fs.hadoop.enabled` now applies only to HDFS.


## S3 authentication, encryption, writes, and timeouts

### Cross-region reads with native S3

(475)

Delta Lake, Hive, and Iceberg can retrieve data from buckets in other regions through the native S3 filesystem.

### Native S3 authentication

(483)

Delta Lake, Hive, Hudi, Iceberg, and Lakehouse catalogs select the authentication mode with `s3.auth-type`. Set `s3.auth-type=IAM_ROLE` when `s3.iam-role` is configured, migrate `s3.use-web-identity-token-credentials-provider` to `s3.auth-type=WEB_IDENTITY`, and use `s3.auth-type=ANONYMOUS` to read public buckets.

### Native S3 request signing

(476)

Delta Lake, Hive, and Iceberg can select the AWS signing protocol used to authenticate requests through the native S3 filesystem.

### Native S3 write compatibility

(2026-10-trino-release-notes)

In Hive, Delta Lake, Iceberg, and Lakehouse, `s3.checksum-algorithm` accepts `CRC32`, `CRC32C`, `SHA1`, or `SHA256` for writes. For S3-compatible endpoints that reject the expect-continue handshake or lack chunked encoding support, set `s3.expect-continue-enabled=false` or `s3.chunked-encoding-enabled=false`, respectively. [#31523](https://github.com/trinodb/trino/issues/31523) [#30534](https://github.com/trinodb/trino/issues/30534) [#31524](https://github.com/trinodb/trino/issues/31524)

### Native S3 write storage classes

(475)

The native S3 filesystem supports all S3 storage classes for writes from Delta Lake, Hive, and Iceberg.

### S3 security mapping with SSE-C

(469)

S3 security mappings support server-side encryption with customer-provided keys (SSE-C) for Delta Lake, Hive, Hudi, and Iceberg.

### S3 socket timeout rename

(477)

Replace `s3.socket-read-timeout` with `s3.socket-timeout` in Delta Lake, Hive, Hudi, and Iceberg catalog configurations. For example, set `s3.socket-timeout=30s`.

### S3 storage class for writes

(471)

Set the `s3.storage-class` catalog property to select the storage class for objects written to S3. Delta Lake, Hive, Hudi, and Iceberg support the property.

### S3 writes after network failures

(479-update-2)

Release 479 fixes a spurious `FileAlreadyExistsException` that could follow a network failure during an S3 write in Delta Lake, Hive, Hudi, or Iceberg. [#27330](https://github.com/trinodb/trino/issues/27330)


## Google Cloud Storage, Azure, and local file systems

### Azure connection pool and request timeouts

(481)

Set `azure.connection-pool-max-idle-time` and `azure.http-request-timeout` in Delta Lake, Hive, Hudi, Iceberg, or Lakehouse catalog configuration to tune connection idle time and HTTP request duration.

### Azure-backed queries

(480-update-2)

Release 480 fixes query failures with the Azure exchange manager and with Azure file-system access in Delta Lake, Hive, Hudi, and Iceberg. [#28058](https://github.com/trinodb/trino/issues/28058)

### AzureFS user-assigned managed identity

(476)

Delta Lake, Hive, Hudi, and Iceberg can authenticate to AzureFS with a user-assigned managed identity.

### Custom Google Cloud Storage endpoint

(469)

Set `gcs.endpoint` in a Delta Lake, Hive, Hudi, or Iceberg catalog to use a custom Google Cloud Storage endpoint.

### GCS application default credentials

(479)

Set `gcs.auth-type=APPLICATION_DEFAULT` to use application default credentials with Delta Lake, Hive, Hudi, or Iceberg. `SERVICE_ACCOUNT` now requires credentials.

### Google Cloud Storage authentication setting

(478)

Use `gcs.auth-type` in Delta Lake, Hive, Hudi, and Iceberg catalog configurations. The `gcs.use-access-token` property is deprecated.

### Google Cloud Storage paths containing `#`

(480-update-2)

Delta Lake, Hudi, and Iceberg can access Google Cloud Storage files whose paths contain `#`. [#28292](https://github.com/trinodb/trino/issues/28292)

### Local file-system support

(471)

Delta Lake, Hive, Hudi, and Iceberg catalogs can use the local file system for table data.

### Subdirectory-scoped Azure credentials

(482-update-2)

Delta Lake and Iceberg can use vended credentials scoped to a subdirectory in Azure Storage with hierarchical namespaces enabled. [#29293](https://github.com/trinodb/trino/issues/29293)

### Unauthenticated Google Cloud Storage

(477)

Delta Lake, Hive, Hudi, and Iceberg catalogs can use Google Cloud Storage without credentials.


## File-system caching and scheduling

### Cache-aware scheduling configuration

(481)

Replace the catalog property `fs.cache.preferred-hosts-count` with `node-scheduler.cache-preferred-hosts-count` in the coordinator configuration.

### File-system cache metric attribution

(469-update-2)

When several Delta Lake, Hive, or Iceberg catalogs use file-system caching, JMX metrics report the correct catalog information.

### File-system cache read metrics

(477)

Use `EXPLAIN ANALYZE VERBOSE` to see metrics for reads from the file-system cache in Delta Lake, Hive, and Iceberg.

### Shared file-system cache

(2026-10-trino-release-notes)

Configure the per-node shared cache with `cache-manager.config-files`. For Hive, Delta Lake, Iceberg, and Lakehouse, set `fs.cache.enabled` in the catalog and move `fs.cache.directories`, `fs.cache.max-sizes`, `fs.cache.max-disk-usage-percentages`, `fs.cache.ttl`, and `fs.cache.page-size` into the `alluxio` cache manager's configuration. [#29184](https://github.com/trinodb/trino/issues/29184)


## Parquet and ORC across connectors

### Large Parquet footers

(477-update-2)

Release 477 fixes a worker out-of-memory crash that could occur while decoding unusually large Parquet footers in Delta Lake, Hive, Hudi, and Iceberg. [#25973](https://github.com/trinodb/trino/issues/25973)

### ORC files with large row counts

(476-update-2)

Hive and Iceberg can read ORC files with large row counts in cases that previously failed with `HIVE_CANNOT_OPEN_SPLIT`. [#25634](https://github.com/trinodb/trino/issues/25634)

### ORC filters on `char` columns

(483-update-2)

Release 483 corrects results for queries that filter on `char` columns in ORC files in Hive, Iceberg, and Lakehouse. [#30187](https://github.com/trinodb/trino/issues/30187)

### Oversized Parquet column values

(479-update-2)

Delta Lake, Hive, Hudi, and Iceberg now fail the query when a Parquet column contains values too large to read. The worker stays up. [#27148](https://github.com/trinodb/trino/issues/27148)

### Parquet dates stored as integers

(476)

Delta Lake, Hive, Hudi, and Iceberg can read `date` columns stored as integer values in Parquet files in cases that previously failed.

### Parquet read correctness

(477)

Delta Lake, Hive, Hudi, and Iceberg correct results for affected Parquet files written by old versions of PyArrow and for decimal columns whose declared precision differs from the precision in Parquet metadata.

### Parquet string encoding

(482)

Delta Lake, Hive, and Iceberg can use delta-length byte-array encoding for high-cardinality string columns in Parquet writes. Opt out with `parquet.writer.delta-length-byte-array-encoding-enabled=false`.

### Parquet writer row limits

(482)

In Delta Lake, Hive, Iceberg, and Lakehouse, cap rows per Parquet writer row group with `parquet.writer.block-row-count=100000` in the catalog or its `parquet_writer_block_row_count` catalog session property.

### Parquet writer settings

(480)

Migrate these removed properties in Delta Lake, Hive, Hudi, and Iceberg catalogs.

- Replace `parquet.optimized-writer.validation-percentage` with `parquet.writer.validation-percentage`.
- Replace `hive.parquet.writer.block-size` with `parquet.writer.block-size`.
- Replace `hive.parquet.writer.page-size` with `parquet.writer.page-size`.


## Glue catalog interoperability

### Custom Glue endpoints

(473)

Delta Lake, Hive, Hudi, and Iceberg honor overrides of the Glue endpoint URL.

### Glue views without a storage descriptor

(476)

Delta Lake, Hive, and Iceberg can query Glue views whose catalog entries omit `StorageDescriptor`.


## Delta Lake types, metadata, and table definitions

### Delta Lake binary partition columns

(482)

Use a partition column type other than `varbinary` when creating a Delta Lake table.

### Delta Lake checksum metadata

(481)

Delta Lake loads metadata and protocol information from checksum files. Disable this with `delta.load-metadata-from-checksum-file=false` in the catalog or the catalog session property `load_metadata_from_checksum_file` set to `false`.

### Delta Lake cloned table reads

(471)

The Delta Lake connector can read cloned tables.

### Delta Lake default compression

(469)

New Delta Lake data files use `ZSTD` by default. The previous default was `SNAPPY`.

### Delta Lake live-files cache removed

(480)

Remove `metadata.live-files.cache-size`, `metadata.live-files.cache-ttl`, and `checkpoint-filtering.enabled` from Delta Lake configuration.

### Delta Lake statistics for supported columns

(476)

Delta Lake computes statistics for supported columns even when the table includes column types that lack statistics support.

### Delta Lake table location metadata

(482)

Read the table location from the Delta Lake `$properties` metadata table.

### Delta Lake table replacement

(480)

`CREATE OR REPLACE TABLE` with a changed table definition no longer risks the table corruption fixed in this release.

### Delta Lake time travel by timestamp

(476)

Use `FOR TIMESTAMP AS OF` to read a Delta Lake table as of a point in time.

```sql
SELECT *
FROM delta.analytics.events FOR TIMESTAMP AS OF TIMESTAMP '2025-06-04 12:00:00 UTC';
```

### Delta Lake UniForm drop restriction

(2026-10-trino-release-notes)

`DROP TABLE` is disallowed for Delta Lake tables with UniForm enabled. [#31083](https://github.com/trinodb/trino/issues/31083)

### Delta Lake variant reads

(471)

The Delta Lake connector can read columns of type `variant`.

### Delta Lake variant reads after optimization

(476)

Delta Lake tables with `variant` columns can be read after running the `optimize` table procedure.

### Delta Lake writes to Databricks Runtime 17.3 tables

(479-update-2)

The Delta Lake connector can now write to tables created by Databricks Runtime 17.3. [#27100](https://github.com/trinodb/trino/issues/27100)

### Hashed Delta Lake file paths

(2026-10-trino-release-notes)

Set `delta.object-store-layout.enabled=true` in a Delta Lake catalog or `object_store_layout_enabled=true` on a Delta Lake table to write data under hash-based directory prefixes. Lakehouse also supports the table property for Delta Lake tables. [#24199](https://github.com/trinodb/trino/issues/24199)

### Null Delta Lake variant values

(477)

The Delta Lake connector can read tables containing null values in `variant` columns in cases that previously failed.

### Null JSON map values in Delta Lake

(478-update-2)

Delta Lake can read `map(..., json)` columns with `NULL` map values. [#26700](https://github.com/trinodb/trino/issues/26700)


## Delta Lake writes, deletion vectors, and maintenance

### Concurrent Delta Lake modifications

(472)

The Delta Lake connector handles highly concurrent table modifications more reliably.

### Delta Lake deletes on indexed Parquet files

(481)

`DELETE` now targets the correct rows on Delta Lake tables backed by Parquet files with column indexes, including files written by Spark.

### Delta Lake deletion vectors

(469-update-2)

Release 469 corrects results from reads and updates on Delta Lake tables with deletion vectors enabled.

### Delta Lake deletion vectors after failed writes

(483-update-2)

Release 483 prevents failed writes from leaving orphaned deletion-vector files. [#30342](https://github.com/trinodb/trino/issues/30342)

### Delta Lake deletion-vector checkpoints and partition paths

(477)

Release 477 corrects malformed checkpoint writes when deletion vectors are enabled and incorrect reads when a deletion-vector table has special characters in a partition path.

### Delta Lake deletion-vector interoperability

(483-update-2)

Release 483 fixes deletion-vector writes that produced files other Delta Lake readers rejected. [#30355](https://github.com/trinodb/trino/issues/30355)

### Delta Lake failed-write cleanup

(482)

Release 482 fixes a data-loss case where cleanup of a failed write could remove active files from a Delta Lake table with deletion vectors.

### Delta Lake S3 conditional writes and permissions

(479)

Replace `s3.exclusive-create` with `delta.s3.transaction-log-conditional-writes.enabled` for Delta Lake. In release 479, writing to Delta Lake tables on S3 requires the `s3:PutObjectTagging` permission unless the new property is set to `false`.

(480)

Release 480 drops the `s3:PutObjectTagging` permission requirement for writes to Delta Lake tables on S3.

### Delta Lake vacuum safety

(470)

Release 470 fixes a bug that could corrupt Delta Lake tables when running the `vacuum` procedure.

### Delta Lake vacuum with deletion vectors

(2026-10-trino-release-notes)

`system.vacuum` supports tables with deletion vectors. [#22809](https://github.com/trinodb/trino/issues/22809)

### Large Delta Lake checkpoints

(471-update-2)

Release 471 fixes write failures for large Delta Lake checkpoint files.

### `MERGE` on cloned Delta Lake tables

(473-474)

Release 474 fixes `MERGE` failures when the target Delta Lake table is a clone.


## Hive formats, parsing, and timestamps

### Encrypted Parquet reads in Hive

(478)

The Hive connector supports reading encrypted Parquet files.

### Extended Hive boolean literals

(477)

Hive text-file formats honor `extended_boolean_literal`.

### Historical dates in ORC files written by Hive

(478)

Apache Hive can correctly read dates and timestamps before `1582-10-15` in ORC files written by the Trino Hive connector.

### Hive Elephantbird protobuf reads

(477)

The Hive connector can deserialize Twitter Elephantbird protobuf data.

### Hive Esri GeoJSON

(481)

The Hive connector can read tables in Esri GeoJSON format.

### Hive Esri JSON reads

(477)

The Hive connector can read Esri JSON tables.

### Hive last-column parsing

(2026-10-trino-release-notes)

Set the Hive table property `last_column_takes_rest=true` to read the remainder of each line into the last column for `TEXTFILE`, `RCTEXT`, and `SEQUENCEFILE` tables. [#30938](https://github.com/trinodb/trino/issues/30938)

### Hive OpenCSV quoting and escaping

(477)

The Hive connector can read OpenCSV tables with quoting and escaping disabled.

### Hive OpenX JSON timestamp parsing

(476)

The OpenX JSON reader accepts additional timestamp formats beyond those with a space between the date and time.

### Hive storage format default

(2026-10-trino-release-notes)

`hive.storage-format` defaults to `PARQUET` in Hive and Lakehouse. Set `hive.storage-format=ORC` to keep using ORC by default. [#30818](https://github.com/trinodb/trino/issues/30818)

### Hive timestamps with surrounding whitespace

(475)

The Hive Regex and OpenX JSON deserializers correctly read timestamp values with leading or trailing spaces.

### Nanosecond timestamps in Hive

(480)

Hive reads nanosecond-precision Parquet timestamps into `timestamp(9) with time zone` columns.

### Non-finite values in Hive JSON files

(469-update-2)

The Hive connector prevents `NaN`, `Infinity`, and `-Infinity` from being written as invalid JSON.

### Partitioned Hive tables using OpenX JSON

(475)

Release 475 fixes failures and incorrect results when reading partitioned Hive tables using the OpenX JSON SerDe.

### Timestamp operations with Hive Metastore 4

(480)

`INSERT` and `ANALYZE` work on Hive tables with `timestamp` columns backed by Hive Metastore 4.


## Hive metadata, partitions, caching, and splits

### Glacier reads and the Hive filter rename

(471)

Use this Hive catalog setting to include restored S3 Glacier objects in reads.

```properties
hive.s3.storage-class-filter=READ_NON_GLACIER_AND_RESTORED
```

(475)

Replace `hive.s3.storage-class-filter` with `hive.s3-glacier-filter` in the Hive catalog configuration.

```properties
hive.s3-glacier-filter=READ_NON_GLACIER_AND_RESTORED
```

### Hive AWS SDK retry metrics

(469)

Hive reports logical AWS SDK client retries separately from lower-level HTTP client retries.

### Hive date partition projection

(477)

Date partition projection honors the `partition_projection_format` column property.

### Hive directory listing cache exclusions

(476)

Set `hive.file-status-cache.excluded-tables` in the Hive catalog configuration to bypass the directory listing cache for selected tables.

```properties
hive.file-status-cache.excluded-tables=analytics.events
```

### Hive files without bucket names

(481-update-2)

Release 481 fixes a bucket-number parsing failure on Hive tables backed by files without bucket names. [#28632](https://github.com/trinodb/trino/issues/28632)

### Hive metadata cache flush with metastore impersonation

(478-update-2)

The Hive connector's `flush_metadata_cache` procedure can run with metastore impersonation enabled. [#27059](https://github.com/trinodb/trino/issues/27059)

### Hive metastore lock cleanup

(475-update-2)

The Hive connector releases metastore locks if lock acquisition fails. [#25380](https://github.com/trinodb/trino/issues/25380)

### Hive split sizing

(482)

Use `hive.parquet.max-split-size` to cap Parquet splits and `hive.max-split-size` for other formats. Remove `hive.max-initial-splits` and `hive.max-initial-split-size` from catalog configuration.

### Hive table listings with invalid Glue metadata

(479-update-2)

Hive table listings can now succeed when AWS Glue contains invalid table metadata. [#27525](https://github.com/trinodb/trino/issues/27525)

### Hive text-file read time

(477-update-2)

Release 477 corrects the physical input read time metric for Hive tables containing text files. [#26612](https://github.com/trinodb/trino/issues/26612)

### Hive view column comments

(475)

Hive exposes column comments on views.

### Injected Hive partition projection

(475)

Hive queries can use multiple predicates on partition projection columns of the injected type.

### Table creation with Hive Metastore 3.1

(481-update-2)

Release 481 fixes table creation failures when the Hive connector uses Hive Metastore 3.1. [#28798](https://github.com/trinodb/trino/issues/28798)


## Hudi reads and split sizing

### Empty Hudi partitions

(473)

Hudi queries can read empty partitions without getting stuck.

### Hudi Parquet read batch size

(477)

Set `parquet.max-read-block-row-count` in the Hudi catalog or override it with the catalog session property `parquet_max_read_block_row_count`.

```sql
SET SESSION hudi.parquet_max_read_block_row_count = 4096;
```

### Hudi queries over empty HDFS directories

(479-update-2)

Hudi queries over HDFS can now run when the scanned directories include empty ones. [#26897](https://github.com/trinodb/trino/issues/26897)

### Hudi split-size limit

(483)

Set `hudi.max-split-size` in the catalog to cap the size of read splits.


## Iceberg table types, schema, partitions, and locations

### Catalog-generated locations for Iceberg tables

(483-update-2)

`CREATE TABLE` can use a table location generated by the catalog, including an Iceberg REST catalog. [#26742](https://github.com/trinodb/trino/issues/26742)

### Encrypted Iceberg Parquet reads

(483)

The Iceberg and Lakehouse connectors can read Iceberg tables backed by encrypted Parquet files.

### Iceberg analysis before the first snapshot

(475)

`ANALYZE` works on Iceberg tables that have no snapshots.

### Iceberg bloom filter columns

(469)

Set `parquet_bloom_filter_columns` for Parquet or `orc_bloom_filter_columns` for ORC to specify which columns get bloom filters.

```sql
CREATE TABLE iceberg.analytics.events (
    event_id bigint
) WITH (format = 'PARQUET', parquet_bloom_filter_columns = ARRAY['event_id']);
```

### Iceberg column names containing dots

(470)

When adding an Iceberg column with a literal dot in its name, quote the name as one identifier.

```sql
ALTER TABLE iceberg.analytics.events ADD COLUMN "event.id" bigint;
```

### Iceberg commit retries

(470)

Set the `max_commit_retry` table property to control how many times Iceberg retries a commit.

```sql
CREATE TABLE iceberg.analytics.events (event_id bigint)
WITH (max_commit_retry = 8);
```

### Iceberg compression properties on table creation

(473)

When creating a table, the Iceberg connector writes the selected codec to the Iceberg table property for the data file format, such as `write.parquet.compression-codec` for Parquet.

### Iceberg data locations

(482)

Set `data_location` on an Iceberg table with `object_store_layout_enabled` set to either `true` or `false`.

### Iceberg equality deletes on nested fields

(470)

Queries can read Iceberg tables with equality deletes that reference nested fields.

### Iceberg nested collection types

(480)

Use `ALTER COLUMN ... SET DATA TYPE` to change a type nested inside an Iceberg `array` or `map` column.

```sql
ALTER TABLE iceberg.analytics.devices
    ALTER COLUMN measurements.element SET DATA TYPE bigint;
```

### Iceberg Parquet compression compatibility

(480)

Iceberg can read tables with `write.parquet.compression-codec=LZ4`. Trino writes the codec property value in the form required by the Iceberg specification.

### Iceberg Parquet footer caching

(482)

Configure Parquet footer caching with the `iceberg.parquet-footer-cache.type` catalog property.

### Iceberg partition spec updates

(480)

Updating the partition spec with `ALTER TABLE ... SET PROPERTIES` preserves existing partition columns that the operation should retain.

### Iceberg partitioned object paths

(482)

Use the Iceberg table property `write.object-storage.partitioned-paths` to control whether object-storage paths include partition paths.

### Iceberg partitions per writer

(476)

Override the catalog setting `iceberg.max-partitions-per-writer` for the current session with the catalog session property `max_partitions_per_writer`.

```sql
SET SESSION iceberg.max_partitions_per_writer = 64;
```

### Iceberg split sizing

(482)

Use `iceberg.max-split-size` in the catalog or `max_split_size` as a catalog session property. Replace uses of `experimental_split_size`.

### Iceberg statistics on table replacement

(478)

Replacing an Iceberg table collects distinct-value counts for all columns.

### Iceberg support for S3 Tables

(471)

The Iceberg connector supports S3 Tables.

### Iceberg table compression codec

(477)

Configure the codec on the Iceberg table with `compression_codec`. Remove uses of the `compression_codec` session property.

```sql
CREATE TABLE iceberg.analytics.events (event_id bigint)
WITH (compression_codec = 'ZSTD');
```

### Iceberg tables with multiple nested partition columns

(469-update-2)

Queries can read Iceberg tables that use multiple nested columns for partitioning.

### Iceberg v3 `variant`

(481)

Iceberg v3 tables have experimental support for the Iceberg specification's `variant` type. The SPI, JDBC driver, and CLI support the type, and older CLI versions render the values as JSON.

### Iceberg v3 nanosecond timestamps

(481)

Iceberg v3 tables support reads and writes of `timestamp(9)` and `timestamp(9) with time zone`.

### Iceberg v3 spatial columns

(482)

Iceberg v3 tables support reads and writes of `geometry` and `geography` columns.

### Iceberg v3 tables

(480)

The connector can create, write to, and delete from Iceberg v3 tables, including tables with column defaults and row lineage. `optimize`, `expire_snapshots`, and `remove_orphan_files` also support v3.

```sql
CREATE TABLE iceberg.analytics.jobs (job_id bigint, attempts integer DEFAULT 0)
WITH (format_version = 3);
```

### Iceberg variant metadata limit

(482)

Iceberg supports up to 128 MB of `variant` metadata, up from 16 MB.

### Iceberg write-size table properties

(482)

Move `target_max_file_size` and `parquet_writer_row_group_size` from session settings to table properties. The `parquet_writer_block_size` session alias was also removed, and Iceberg persists the table values as `write.target-file-size-bytes` and `write.parquet.row-group-size-bytes`.

```sql
CREATE TABLE iceberg.analytics.events (id bigint)
WITH (target_max_file_size = '512MB', parquet_writer_row_group_size = '128MB');
```

### KMS connection for encrypted Parquet

(2026-10-trino-release-notes)

Iceberg and Lakehouse can configure the KMS connection for encrypted Parquet reads using `aws.kms.region`, `aws.kms.endpoint`, `aws.kms.iam-role`, `aws.kms.access-key`, and `aws.kms.secret-key`. [#30371](https://github.com/trinodb/trino/issues/30371)

### Writer limits for partitioned Iceberg tables

(471)

Writes to partitioned Iceberg tables respect the `task.max-writer-count` configuration property.


## Iceberg metadata tables and statistics

### Iceberg `$files` after partitioning changes

(479-update-2)

The `$files` metadata table can now be queried after the table's partitioning changes. [#26746](https://github.com/trinodb/trino/issues/26746)

### Iceberg `$files` through Lakehouse

(480-update-2)

Query the Iceberg `$files` metadata table through the Lakehouse catalog to inspect the table's files. Release 480 fixes failures on this path. [#26751](https://github.com/trinodb/trino/issues/26751)

### Iceberg change history completeness

(469-update-2)

Release 469 fixes incomplete results from the Iceberg `table_changes` table function.

### Iceberg extended-statistics settings removed

(480)

Remove `iceberg.extended-statistics.enabled` from catalog configuration and `extended_statistics_enabled` from catalog session settings.

### Iceberg file modification times with equality deletes

(480-update-2)

`$file_modified_time` can be read from Iceberg tables that have equality-delete files. [#27850](https://github.com/trinodb/trino/issues/27850)

### Iceberg file snapshot IDs

(481)

Query `added_snapshot_id` in the Iceberg `$files` metadata table to identify the snapshot that added each file.

```sql
SELECT added_snapshot_id FROM iceberg.analytics."events$files";
```

### Iceberg joins on metadata columns

(480-update-2)

Release 480 fixes failures when a join uses Iceberg metadata columns. [#27984](https://github.com/trinodb/trino/issues/27984)

### Iceberg manifest content

(480)

Query the new `content` column in `$manifests` or `$all_manifests` to distinguish data manifests from delete manifests.

### Iceberg manifest entries and equality deletes

(469)

Use `$entries` for manifest entries in the current snapshot and `$all_entries` for entries across snapshots.

```sql
SELECT * FROM iceberg.analytics."events$entries";
SELECT * FROM iceberg.analytics."events$all_entries";
```

(470)

The `$entries` and `$all_entries` metadata tables can be queried for Iceberg tables with equality deletes.

(481-update-2)

Release 481 fixes a failure when reading the Iceberg `$entries` and `$all_entries` metadata tables. [#29211](https://github.com/trinodb/trino/issues/29211)

### Iceberg manifest metadata

(476)

The `$all_manifests` metadata table adds `added_delete_files_count`, `existing_delete_files_count`, `deleted_delete_files_count`, and `reference_snapshot_id`.

### Iceberg partition column

(472)

Select the hidden `"$partition"` column to inspect the partition values for each row in an Iceberg table.

```sql
SELECT "$partition" FROM iceberg.analytics.events;
```

### Iceberg partition statistics for added columns

(475)

The Iceberg `$partitions` metadata table can return statistics for columns added after table creation.

### Iceberg split generation metrics

(476)

Use `EXPLAIN ANALYZE VERBOSE` to see detailed Iceberg split generation metrics.

### Iceberg statistics after a column type change

(482-update-2)

Iceberg can read column statistics after the column's type changes. [#29802](https://github.com/trinodb/trino/issues/29802)

### Iceberg table inventory

(475)

Query `system.iceberg_tables` within an Iceberg catalog to list only Iceberg tables.

```sql
SELECT * FROM iceberg.system.iceberg_tables;
```

### Iceberg table property metadata

(473)

The Iceberg `$properties` metadata table exposes additional table properties. [#24812](https://github.com/trinodb/trino/issues/24812)

### Iceberg typed file bounds

(482)

The `$files` metadata table exposes `lower_bounds` and `upper_bounds` as typed rows. Replace field-ID map lookups and map-to-JSON casts in existing queries with named field access where individual bounds are needed.

```sql
SELECT lower_bounds.id, upper_bounds.id FROM iceberg.analytics."events$files";
```

### Metadata timestamps in UTC

(2026-10-trino-release-notes)

Hive's `$file_modified_time` and Iceberg's zoned timestamps in `$snapshots`, `$history`, and `$metadata_log_entries` are returned in UTC. Iceberg's `$history` reports when each snapshot became current and lists only snapshots that became current. [#31239](https://github.com/trinodb/trino/issues/31239) [#31356](https://github.com/trinodb/trino/issues/31356) [#31102](https://github.com/trinodb/trino/issues/31102)


## Iceberg maintenance, snapshots, retention, and concurrency

### Concurrent Iceberg `MERGE` statements

(471-update-2)

Concurrent `MERGE` statements on Iceberg tables can succeed in cases that previously failed conflict detection.

### Concurrent Iceberg table modifications

(475-update-2)

Release 475 fixes a failure that could occur when multiple queries modify the same Iceberg table concurrently. [#25445](https://github.com/trinodb/trino/issues/25445)

### Concurrent writes to Iceberg tables with many manifests

(476-update-2)

Release 476 fixes query timeouts that could occur during concurrent writes to Iceberg tables with many manifest files. [#24751](https://github.com/trinodb/trino/issues/24751)

### Explaining Iceberg optimization

(478)

Iceberg supports `EXPLAIN` and `EXPLAIN ANALYZE` for `ALTER TABLE … EXECUTE OPTIMIZE`.

### Iceberg `OPTIMIZE` with concurrent deletes

(475-update-2)

Release 475 fixes commit conflicts that could cause `OPTIMIZE` to fail when certain `DELETE` queries run against the same table. [#25584](https://github.com/trinodb/trino/issues/25584)

### Iceberg bucket execution

(476-update-2)

Release 476 fixes an intermittent failure that could occur with `iceberg.bucket-execution` enabled. [#25125](https://github.com/trinodb/trino/issues/25125)

### Iceberg equality-delete cleanup

(480)

A partition-filtered `optimize` can clean up equality-delete files scoped to the selected partitions.

### Iceberg equality-delete configuration removal

(2026-10-trino-release-notes)

Remove `iceberg.equality-deletes-blocks-hash-enabled` from Iceberg and Lakehouse catalog configurations. [#31286](https://github.com/trinodb/trino/issues/31286)

### Iceberg file imports from another table

(478-update-2)

Release 478 fixes a column-count mismatch error that could occur when running Iceberg's `add_files_from_table` procedure. [#26774](https://github.com/trinodb/trino/issues/26774)

### Iceberg file retention

(2026-10-trino-release-notes)

Set the Iceberg table property `gc_enabled=false` to prevent snapshot expiration, orphan file removal, and `DROP TABLE` from deleting table files. [#31218](https://github.com/trinodb/trino/issues/31218)

### Iceberg manifest optimization

(470)

Use the `optimize_manifests` table procedure to rewrite a table's Iceberg manifests.

```sql
ALTER TABLE iceberg.analytics.events EXECUTE optimize_manifests;
```

### Iceberg manifest optimization before the first snapshot

(478)

`optimize_manifests` can run on Iceberg tables with no snapshots.

### Iceberg manifest optimization on partitioned tables

(477-update-2)

Release 477 fixes a coordinator out-of-memory failure that could occur when running `optimize_manifests` on partitioned Iceberg tables. [#26323](https://github.com/trinodb/trino/issues/26323)

### Iceberg manifest optimization with null partitions

(477)

`optimize_manifests` accepts tables with null values in top-level partition columns.

### Iceberg metadata cleanup and retention

(469)

When the Iceberg table property `write.metadata.delete-after-commit.enabled` is `true`, commits remove the oldest tracked version metadata files.

(480)

Set `delete_after_commit_enabled` to clean up old metadata files after a commit and `max_previous_versions` to control how many prior metadata versions to retain.

```sql
CREATE TABLE iceberg.analytics.events (event_id bigint)
WITH (delete_after_commit_enabled = true, max_previous_versions = 10);
```

### Iceberg migration with special characters in partition column names

(475)

The Iceberg `migrate` procedure accepts tables partitioned on columns with special characters in their names.

### Iceberg optimization of required columns

(483)

`OPTIMIZE` fails if a `NOT NULL` column contains a `NULL`, preventing the operation from corrupting the table.

### Iceberg orphan-file removal metrics

(478)

`remove_orphan_files` returns execution metrics.

### Iceberg procedure execution metrics

(481)

Iceberg reports execution metrics for `add_files`, `add_files_from_table`, and `optimize`.

### Iceberg reads after deletes

(472)

Reads from Iceberg tables return corrected results after rows have been deleted.

### Iceberg reads of Avro files migrated from Hive

(478-update-2)

Release 478 fixes incorrect results when Iceberg reads Avro files migrated from Hive. [#26863](https://github.com/trinodb/trino/issues/26863)

### Iceberg snapshot expiration options

(479)

`expire_snapshots` accepts `retain_last` to keep a minimum number of recent snapshots and `clean_expired_metadata` to clean up expired metadata.

```sql
ALTER TABLE iceberg.analytics.events EXECUTE expire_snapshots(
    retention_threshold => '7d', retain_last => 3, clean_expired_metadata => true
);
```

### Iceberg snapshot rollback

(469)

Use the `rollback_to_snapshot` table procedure. The catalog-level `system.rollback_to_snapshot` procedure is deprecated.

```sql
ALTER TABLE iceberg.analytics.events EXECUTE rollback_to_snapshot(snapshot_id => 8954597067493422955);
```

### Iceberg sort order

(2026-10-trino-release-notes)

In Iceberg and Lakehouse, the `sorted_by` argument to `optimize` sets the sort order used when rewriting Iceberg data files. The Iceberg `sorted_by` table property also supports nested fields. [#31274](https://github.com/trinodb/trino/issues/31274) [#19620](https://github.com/trinodb/trino/issues/19620)

```sql
ALTER TABLE iceberg.analytics.events EXECUTE optimize(sorted_by => ARRAY['event_time']);
```

### Registering Iceberg metadata from a custom location

(2026-10-trino-release-notes)

Pass `metadata_location` to the Iceberg `register_table` procedure when the table's metadata file is outside the default metadata directory. [#31164](https://github.com/trinodb/trino/issues/31164)


## Iceberg views and materialized views

### Iceberg JDBC catalog view listings

(483-update-2)

View listings for a schema in an Iceberg JDBC catalog now exclude views from unrelated schemas. [#29738](https://github.com/trinodb/trino/issues/29738)

### Iceberg materialized view cleanup

(475)

Refreshing an Iceberg materialized view cleans up old snapshots.

(480)

Refreshing an Iceberg materialized view cleans up unused files.

### Iceberg materialized view metadata

(483)

Query metadata tables such as `$files`, `$snapshots`, and `$partitions` for Iceberg materialized views.

```sql
SELECT * FROM iceberg.analytics."daily_orders$snapshots";
```

### Iceberg materialized view refresh failures

(477-update-2)

Release 477 fixes a regression that could cause `REFRESH MATERIALIZED VIEW` to fail in Iceberg. [#26051](https://github.com/trinodb/trino/issues/26051)

### Iceberg materialized view replacement

(482)

`CREATE OR REPLACE MATERIALIZED VIEW` now preserves the data of an Iceberg materialized view with a fixed storage location in the case that previously lost it.

### Iceberg materialized views with unavailable base tables

(479)

Within the grace period, queries can read an Iceberg materialized view's stored results when a base Iceberg table is missing or corrupt.

### Iceberg REST and JDBC view locations

(482)

Set the `location` property when creating a view in an Iceberg REST or JDBC catalog. `CREATE OR REPLACE VIEW` now preserves the existing custom storage location.

### Iceberg view maintenance

(2026-10-trino-release-notes)

Iceberg supports `ALTER VIEW ... REFRESH`, comments on materialized views, and running table procedures such as `optimize` and `expire_snapshots` on materialized views. Connectors implementing materialized-view procedures expose the table handle with `ConnectorMetadata.getMaterializedViewTableHandleForExecute()`. [#30954](https://github.com/trinodb/trino/issues/30954) [#31279](https://github.com/trinodb/trino/issues/31279) [#21797](https://github.com/trinodb/trino/issues/21797) [#30868](https://github.com/trinodb/trino/issues/30868)

```sql
ALTER MATERIALIZED VIEW iceberg.analytics.daily_orders EXECUTE optimize;
COMMENT ON MATERIALIZED VIEW iceberg.analytics.daily_orders IS 'Daily order totals';
```


## Iceberg REST, Glue, JDBC, and metastore catalogs

### BigLake table creation

(2026-10-trino-release-notes)

Set `iceberg.rest-catalog.server-assigned-table-location-enabled=true` to create tables through a BigLake Iceberg REST catalog with locations assigned by the catalog. [#30438](https://github.com/trinodb/trino/issues/30438)

### Iceberg column comments in Glue

(483-update-2)

Setting a column comment can now succeed when it contains characters that Glue rejects, such as newlines. [#30353](https://github.com/trinodb/trino/issues/30353)

### Iceberg Glue catalog IDs

(475)

The Iceberg Glue catalog honors `hive.metastore.glue.catalogid` when it is set.

### Iceberg Glue column and comment listings

(482-update-2)

Listings of columns or comments in an Iceberg Glue catalog can complete when access to one of the tables is denied. [#29995](https://github.com/trinodb/trino/issues/29995)

### Iceberg JDBC catalog schema V0

(480-update-2)

Release 480 restores table reads for Iceberg JDBC catalogs configured with `iceberg.jdbc-catalog.schema-version=V0`. [#28419](https://github.com/trinodb/trino/issues/28419)

### Iceberg metadata after a Hive metastore commit failure

(483-update-2)

Release 483 protects table metadata when the Hive metastore catalog reports a failed `CREATE TABLE` commit after the table has already been created. [#29973](https://github.com/trinodb/trino/issues/29973)

### Iceberg metadata caching with Hive metastore

(470)

Iceberg catalogs backed by the Hive metastore can cache table metadata.

### Iceberg REST catalog authentication with IAM roles

(475)

The Iceberg connector can authenticate to a REST catalog using an IAM role.

### Iceberg REST catalog credential changes

(2026-10-trino-release-notes)

With `iceberg.rest-catalog.vended-credentials-enabled=true`, enable the warehouse's native file system, for example `fs.s3.enabled=true`. For `GOOGLE` security in Iceberg and Lakehouse, migrate catalog service-account keys from `gcs.json-key-file-path` to `iceberg.rest-catalog.google-json-key-file-path` or `iceberg.rest-catalog.google-json-key`. [#30634](https://github.com/trinodb/trino/issues/30634) [#31240](https://github.com/trinodb/trino/issues/31240)

### Iceberg REST catalog Google credentials

(483)

With `iceberg.rest-catalog.security=GOOGLE`, omit `gcs.json-key-file-path` to use Application Default Credentials for the Iceberg REST catalog.

### Iceberg REST catalog HTTP headers

(481)

Configure custom HTTP headers for requests to an Iceberg REST catalog.

### Iceberg REST catalog integrations

(480)

Iceberg REST catalogs support BigLake metastore and can use temporary GCS credentials supplied by the catalog.

### Iceberg REST catalog OAuth token exchange

(479)

Control OAuth token exchange with `iceberg.rest-catalog.oauth2.token-exchange-enabled` in the catalog configuration.

### Iceberg REST catalog OAuth token refresh

(473-474)

OAuth token refresh is enabled by default for Iceberg REST catalogs. Disable it in the Iceberg catalog configuration with this setting.

```properties
iceberg.rest-catalog.oauth2.token-refresh-enabled=false
```

### Iceberg REST catalog session timeout

(473-474)

Set `iceberg.rest-catalog.session-timeout` in the Iceberg catalog configuration to control the REST catalog session timeout. It defaults to `1h`.

```properties
iceberg.rest-catalog.session-timeout=30m
```

### Iceberg REST catalog SigV4 authentication

(477)

Replace `iceberg.rest-catalog.sigv4-enabled` with `iceberg.rest-catalog.security=SIGV4` in the Iceberg catalog configuration.

### Iceberg REST catalog SigV4 default credentials

(2026-10-trino-release-notes)

SigV4 signing can use the default AWS credentials provider chain when the Iceberg REST catalog has no configured IAM role or access keys. [#25257](https://github.com/trinodb/trino/issues/25257)

### Iceberg REST catalog SigV4 requests

(483-update-2)

Release 483 fixes a query failure that could occur when using an Iceberg REST catalog with SigV4 request signing. [#30163](https://github.com/trinodb/trino/issues/30163)

### Iceberg REST catalog vended credentials

(481)

Iceberg REST catalogs can vend Azure credentials and refresh vended credentials for S3, GCS, and Azure.

### Iceberg REST path-scoped credentials

(482)

Iceberg REST catalogs support storage credentials scoped to a path prefix.

### Iceberg REST request and metadata controls

(2026-10-trino-release-notes)

Set `iceberg.rest-catalog.max-retries` to cap request retries, `iceberg.rest-catalog.metrics-reporting-enabled=false` to disable metric reporting, and `iceberg.rest-catalog.case-insensitive-name-matching.cache-max-size` to bound the name-mapping cache. Set `iceberg.rest-catalog.snapshot-loading-mode=REFS` for catalogs that support loading only referenced snapshots. [#31073](https://github.com/trinodb/trino/issues/31073) [#31075](https://github.com/trinodb/trino/issues/31075) [#30856](https://github.com/trinodb/trino/issues/30856) [#30612](https://github.com/trinodb/trino/issues/30612)

### Iceberg REST schema listings during namespace drops

(482-update-2)

Listing schemas in an Iceberg REST catalog can complete when a nested namespace is dropped concurrently. [#29500](https://github.com/trinodb/trino/issues/29500)

### Iceberg schema DDL with unsupported properties

(478)

`SHOW CREATE SCHEMA` can run on schemas with unsupported properties when using a REST, Glue, or Nessie catalog.
