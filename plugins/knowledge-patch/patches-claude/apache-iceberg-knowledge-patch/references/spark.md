# Spark Integration

## Reader compatibility, types, and scan planning

### Comet reader availability and removal

(1.8.0) The Spark integration can use Comet's vectorized reader for Iceberg Parquet files.

(1.11.0-guides) Iceberg 1.11.0 removes the Apache DataFusion Comet integration from the Spark module. [#15674](https://github.com/apache/iceberg/pull/15674)

### Spark reads and types

(1.10.0) Spark can read Variant values and dictionary-encoded UUIDs in Parquet. The Spark 4.0 integration also reads and writes Iceberg's unknown type. [#13219](https://github.com/apache/iceberg/pull/13219) [#13324](https://github.com/apache/iceberg/pull/13324) [#13445](https://github.com/apache/iceberg/pull/13445)

### Geospatial columns in Spark

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Spark 4.1 maps Iceberg geometry and geography to Spark's geospatial types and supports reading and writing them in Parquet. Reads of those types fall back to the row-based reader. [#16851](https://github.com/apache/iceberg/pull/16851) [#17073](https://github.com/apache/iceberg/pull/17073) [#17149](https://github.com/apache/iceberg/pull/17149)

### Spark vectorized Variant reads

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Spark can read Parquet Variant columns with the vectorized reader. [#16292](https://github.com/apache/iceberg/pull/16292)

### Spark vectorized ORC reads with deletes

(official-releases) In Iceberg 1.11.0, Spark's vectorized ORC reader applies Iceberg's delete filter. This allows vectorized ORC scans to filter out deleted rows. [#14746](https://github.com/apache/iceberg/pull/14746)

### Remote scan planning in Spark

(1.11.0) Spark can use a REST catalog that supports scan planning to plan Iceberg scans remotely. [#13400](https://github.com/apache/iceberg/pull/13400) [#14963](https://github.com/apache/iceberg/pull/14963)

### Spark storage-partitioned joins

(1.10.0) Storage-partitioned joins can reconcile compatible bucket transforms and reduce hourly partitions to daily partitions. [#13167](https://github.com/apache/iceberg/pull/13167) [#13166](https://github.com/apache/iceberg/pull/13166)

### Adaptive and session scan sizing

(1.11.0) Spark 4.1 adds session configuration for adaptive split sizing and parallelism. [#16088](https://github.com/apache/iceberg/pull/16088)

(1.11.0-guides) Spark 4.0 also supports the session settings for adaptive split sizing and scan parallelism. [#16344](https://github.com/apache/iceberg/pull/16344)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Spark can override the scan split size for a session, including on Spark 3.5 and 4.0. [#16154](https://github.com/apache/iceberg/pull/16154) [#17199](https://github.com/apache/iceberg/pull/17199)

## Row lineage, deletes, and metadata inspection

### Spark row-lineage reads

(1.9.0) Spark can read the two row-lineage metadata columns from format-v3 tables.

```sql
SELECT _row_id, _last_updated_sequence_number FROM prod.db.events;
```

### Spark row lineage across readers and compaction

(1.10.0) Format-v3 lineage is available through the Avro reader and the vectorized Parquet Arrow reader, including scans with distributed planning. Compaction preserves row lineage, and Spark 4.0 supports lineage through its conditional nullification mechanism. [#13070](https://github.com/apache/iceberg/pull/13070) [#12928](https://github.com/apache/iceberg/pull/12928) [#13061](https://github.com/apache/iceberg/pull/13061) [#13555](https://github.com/apache/iceberg/pull/13555) [#13310](https://github.com/apache/iceberg/pull/13310)

### Row lineage in Spark mutations

(apache-iceberg-1.10.0-github-releases) On Spark 3.4 and 3.5, `MERGE INTO` and `UPDATE` maintain row lineage on format-v3 tables. [#12736](https://github.com/apache/iceberg/pull/12736) [#13344](https://github.com/apache/iceberg/pull/13344)

### Spark position-delete migration

(1.9.0) After upgrading a table to format v3, Spark can rewrite its v2 position-delete files as deletion vectors.

### Spark 3.4 deletion-vector inspection

(apache-iceberg-1.9.0-github-releases) The `.position_deletes` metadata table reads deletion vectors and exposes their content offset and size. [#12599](https://github.com/apache/iceberg/pull/12599)

### Spark delete-file cache

(1.10.0) Spark adds a configuration option to disable executor caching of delete files. [#12893](https://github.com/apache/iceberg/pull/12893)

### Key metadata in Spark manifest tables

(1.11.0) The Spark 4.1 integration exposes encryption key metadata in manifest metadata tables. [#15041](https://github.com/apache/iceberg/pull/15041)

### Snapshot operation for delete-only Spark writes

(official-releases) In Iceberg 1.6.0, a Spark write that uses `RowDelta` to add only delete files records a `delete` snapshot operation. Consumers that filter snapshots by operation should account for those row-level deletes. [#10123](https://github.com/apache/iceberg/pull/10123)

### Spark 4.2 row-change summaries

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Spark 4.2 records insert, update, and delete write summaries in Iceberg snapshot summaries. [#17955](https://github.com/apache/iceberg/pull/17955)

## Schema, views, and SQL behavior

### Views through SparkSessionCatalog

(1.8.0) `SparkSessionCatalog` supports views, so applications can access them through the Spark session catalog.

### Spark changelog view column names

(apache-iceberg-1.9.0-github-releases) `create_changelog_view` handles column names that require delimiters, such as a literal column name containing a dot. [#12418](https://github.com/apache/iceberg/pull/12418)

### Spark schema changes with defaults

(1.10.0) Spark rejects `ADD COLUMN` when the new column includes a default value. [#13464](https://github.com/apache/iceberg/pull/13464)

### Spark 4.0 stored procedures

(1.10.0) Iceberg's Spark 4.0 integration uses Spark's native stored-procedure implementation. [#13106](https://github.com/apache/iceberg/pull/13106)

### Spark MERGE schema evolution

(1.11.0) Spark 4.1 can evolve the target table schema during `MERGE INTO`. A target table property controls whether this is allowed. [#14970](https://github.com/apache/iceberg/pull/14970) [#15825](https://github.com/apache/iceberg/pull/15825)

### Defaults in Spark schema conversion

(1.11.0) Spark schema conversion now carries default values through the conversion. [#14407](https://github.com/apache/iceberg/pull/14407)

### Identifier-field reliance

(1.11.0; apache-iceberg-1.11.0-github-releases) The table property `identifier-fields.rely` controls whether Spark may rely on the table's Iceberg identifier fields.

(apache-iceberg-1.11.0-github-releases) [#15495](https://github.com/apache/iceberg/pull/15495)

```sql
ALTER TABLE prod.db.events SET TBLPROPERTIES ('identifier-fields.rely' = 'true');
```

### Spark view schema binding

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Spark can configure whether view output is cast to the stored view schema. The schema-binding setting is also available on Spark 3.5 and 4.0. [#17499](https://github.com/apache/iceberg/pull/17499) [#17838](https://github.com/apache/iceberg/pull/17838)

### Spark table replacement with changed partition transforms

(official-releases) In Iceberg 0.13.0, Spark's `REPLACE TABLE AS SELECT` handles a changed partition transform by converting the column's old partition fields to separately named void transforms. [#3421](https://github.com/apache/iceberg/issues/3421)

## Importing, migrating, and relocating tables

### Spark file-import partition inference

(apache-iceberg-1.9.0-github-releases) On Spark 3.4 and 3.5, `add_files` infers the partition spec for a source file table from the source partitions. This matters when the Iceberg target has evolved its partition spec. [#12327](https://github.com/apache/iceberg/pull/12327) [#12508](https://github.com/apache/iceberg/pull/12508)

### Missing files during Spark table import

(apache-iceberg-1.10.0-github-releases) Callers of `SparkTableUtil.importSparkTable` can opt to skip missing source files. [#12212](https://github.com/apache/iceberg/pull/12212)

### Spark migration with missing files

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) On Spark 3.5, 4.0, and 4.1, `migrate` and `snapshot` accept `ignore_missing_files => true` to proceed while skipping missing source files. [#16643](https://github.com/apache/iceberg/pull/16643) [#16684](https://github.com/apache/iceberg/pull/16684) [#16710](https://github.com/apache/iceberg/pull/16710) [#16754](https://github.com/apache/iceberg/pull/16754)

```sql
CALL spark_catalog.system.migrate(table => 'db.legacy', ignore_missing_files => true);
```

### Format version for Spark table snapshots

(apache-iceberg-1.10.1-github-releases) The Spark 3.4, 3.5, and 4.0 integrations pass `format-version` through when creating a snapshot table. [#14170](https://github.com/apache/iceberg/pull/14170) [#14169](https://github.com/apache/iceberg/pull/14169) [#14163](https://github.com/apache/iceberg/pull/14163)

### Spark snapshot location validation

(1.11.0) `SnapshotTableAction` validates that the source and destination locations do not overlap. Supply distinct, non-overlapping paths when snapshotting a table. [#14933](https://github.com/apache/iceberg/pull/14933)

### Spark migration of bucketed tables

(1.11.0) Spark rejects bucketed tables as input to the Iceberg migration operation. [#15429](https://github.com/apache/iceberg/pull/15429)

### Snapshot procedure with Variant columns

(1.11.0-guides) The `snapshot` procedure accepts source tables with `Variant` columns. [#15964](https://github.com/apache/iceberg/pull/15964)

### Table-path relocation and file-list controls

(1.8.0) Spark's `RewriteTablePath` procedure rewrites stored file paths for table relocation.

(1.10.0) Incremental table-path rewrites filter content files by snapshot ID. `RewriteTablePathSparkAction` writes its file list through the Iceberg `FileIO`. [#12885](https://github.com/apache/iceberg/pull/12885) [#13459](https://github.com/apache/iceberg/pull/13459)

(1.11.0) Spark's table-path rewrite handles partition-statistics files during table relocation. [#13956](https://github.com/apache/iceberg/pull/13956)

(apache-iceberg-1.11.0-github-releases) Set `create_file_list => false` to run a table-path rewrite without generating the file list used for copying. [#13837](https://github.com/apache/iceberg/pull/13837) [#14180](https://github.com/apache/iceberg/pull/14180)

```sql
CALL prod.system.rewrite_table_path(
  table => 'db.events',
  source_prefix => 's3://old/warehouse',
  target_prefix => 's3://new/warehouse',
  create_file_list => false
);
```

## Rewrites, compaction, and table maintenance

### Spark file-rewrite selection

(1.8.0) The `rewrite_data_files` procedure supports configurable case sensitivity for filters. Spark can also select files for rewriting using a configurable delete-file ratio.

### Spark data-rewrite result field

(apache-iceberg-1.10.0-github-releases) The `rewrite_data_files` result includes `removed_delete_files_count` on Spark 3.4, 3.5, and 4.0. [#13657](https://github.com/apache/iceberg/pull/13657) [#13862](https://github.com/apache/iceberg/pull/13862)

### Branch-scoped Spark data rewrites

(1.11.0) Spark's `rewrite_data_files` procedure can target an Iceberg branch for compaction. [#14964](https://github.com/apache/iceberg/pull/14964)

### Spark clustering with Hilbert curves

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Spark's `rewrite_data_files` procedure can cluster rows along a Hilbert curve when rewriting files by multiple columns. [#16827](https://github.com/apache/iceberg/pull/16827)

### Spark data-file rewrite controls

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) `max-file-group-input-files` caps the number of input files per rewrite group. A rewrite option can also enable executor caching of delete files on Spark 3.5, 4.0, and 4.1. [#17544](https://github.com/apache/iceberg/pull/17544) [#17707](https://github.com/apache/iceberg/pull/17707) [#17868](https://github.com/apache/iceberg/pull/17868) [#17907](https://github.com/apache/iceberg/pull/17907) [#17909](https://github.com/apache/iceberg/pull/17909)

```sql
CALL prod.system.rewrite_data_files(
  table => 'db.events',
  options => map('max-file-group-input-files', '1000')
);
```

### Spark dangling-delete maintenance

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The Spark maintenance action `RemoveDanglingDeleteFilesAction` can scan a table to drop delete-file references that no longer apply to its data files. [#15727](https://github.com/apache/iceberg/pull/15727) [#18130](https://github.com/apache/iceberg/pull/18130)

### Manifest rewrite caching and sorting

(apache-iceberg-1.10.0-github-releases) `rewrite_manifests` defaults `use_caching` to `false`. Set `use_caching => true` to enable it. [#13549](https://github.com/apache/iceberg/pull/13549)

(1.11.0) Pass the desired sort order through the `sort_by` argument to Spark's `rewrite_manifests` procedure. [#15467](https://github.com/apache/iceberg/pull/15467)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The `sort_by` argument to `rewrite_manifests` is now available on Spark 3.5 and 4.0. [#18065](https://github.com/apache/iceberg/pull/18065)

### Filtering Spark position-delete rewrites

(apache-iceberg-1.10.0-github-releases) Pass a SQL predicate as `where` to scope a `rewrite_position_delete_files` call. [#13549](https://github.com/apache/iceberg/pull/13549)

```sql
CALL prod.system.rewrite_position_delete_files(
  table => 'db.events', where => 'event_date IS NOT NULL'
);
```

### Spark Z-order rewrites on dates

(apache-iceberg-1.10.1-github-releases) Spark Z-order rewrites handle columns of Spark SQL `DateType`. [#14108](https://github.com/apache/iceberg/pull/14108)

### TimestampNTZ in Spark Z-order

(1.11.0) Spark Z-order rewrites can use timestamp-without-time-zone columns (`TimestampNTZ`). [#15778](https://github.com/apache/iceberg/pull/15778)

### Spark Z-order column-name restriction

(apache-iceberg-1.11.0-github-releases) A Z-order rewrite rejects a column name that conflicts with the internal `ICEZVALUE` column. Rename the conflicting column before running the rewrite. [#15706](https://github.com/apache/iceberg/pull/15706)

### Spark compaction with partial commit progress

(official-releases) Iceberg 1.6.0 adds a limit on the number of failed commits allowed by Spark's `RewriteDataFiles` when partial progress is enabled. [#9611](https://github.com/apache/iceberg/pull/9611)

### Prefix listing for Spark orphan-file removal

(apache-iceberg-1.10.0-github-releases) The Spark 3.4 and 4.0 integrations support prefix listing in `remove_orphan_files` for storage implementations that provide it. [#13264](https://github.com/apache/iceberg/pull/13264)

### Streamed Spark orphan-file results

(1.11.0) The Spark orphan-file removal action can stream the result list with `stream-results=true`. [#14278](https://github.com/apache/iceberg/pull/14278)

### Spark maintenance on encrypted tables

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Spark encrypts new manifests when running `rewrite_manifests` on an encrypted table and rejects `rewrite_table_path` on those tables. [#17987](https://github.com/apache/iceberg/pull/17987) [#17988](https://github.com/apache/iceberg/pull/17988)

### Spark delegation of table purges

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Set the Spark catalog property `rest.catalog-purge=true` to let a REST catalog perform the purge for `DROP TABLE PURGE`. [#15614](https://github.com/apache/iceberg/pull/15614) [#17185](https://github.com/apache/iceberg/pull/17185) [#17186](https://github.com/apache/iceberg/pull/17186)

### Spark table-statistics procedure

(1.8.0) Spark can compute Iceberg table statistics through the `ComputeTableStats` procedure.

## Streaming and write configuration

### Spark incremental scans from the root snapshot

(apache-iceberg-1.7.2-github-releases) When the start timestamp resolves to the root snapshot and the end timestamp is omitted, Spark now scans the requested range.

### Spark streaming batch size

(1.10.0) `maxRecordPerMicrobatch` is a soft limit. A streaming microbatch can contain more records than the configured value. [#12988](https://github.com/apache/iceberg/pull/12988)

### Spark streaming checkpoint I/O

(1.11.0) Spark streaming checkpoints use separate I/O from the Iceberg table. Configure filesystem access for the checkpoint location independently of the table's `FileIO`. [#15239](https://github.com/apache/iceberg/pull/15239)

### Spark AvailableNow streaming trigger

(apache-iceberg-1.11.0-github-releases) An Iceberg Structured Streaming source supports `Trigger.AvailableNow()`, which processes the available input in one or more micro-batches and then stops. [#13824](https://github.com/apache/iceberg/pull/13824) [#14026](https://github.com/apache/iceberg/pull/14026)

```scala
import org.apache.spark.sql.streaming.Trigger

spark.readStream.table("prod.db.events")
  .writeStream.format("console")
  .trigger(Trigger.AvailableNow())
  .start().awaitTermination()
```

### Spark session snapshot properties

(apache-iceberg-1.11.0-github-releases) Spark writes can take custom Iceberg snapshot properties from the Spark session configuration, allowing a session to attach the same metadata to multiple writes. [#14545](https://github.com/apache/iceberg/pull/14545)

### Ambiguous Spark publish_changes requests

(apache-iceberg-1.11.0-github-releases) `publish_changes` fails when more than one snapshot matches the requested WAP ID. Use a distinct WAP ID for each staged snapshot you intend to publish this way. [#14955](https://github.com/apache/iceberg/pull/14955)

### Default Spark fanout writers

(official-releases) With Spark 3.5, Iceberg 1.4.0 uses fanout writers by default for unsorted tables. [#8621](https://github.com/apache/iceberg/pull/8621)

### Spark streaming merge appends

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Streaming appends can opt into merge appends so a write commit can merge manifests. The setting is available on Spark 3.5, 4.0, and 4.1. [#17347](https://github.com/apache/iceberg/pull/17347) [#17403](https://github.com/apache/iceberg/pull/17403)
