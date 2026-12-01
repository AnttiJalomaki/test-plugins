# External data and formats

## Contents

- [Iceberg tables and catalogs](#iceberg-tables-and-catalogs)
- [Delta Lake, Paimon, and Hudi](#delta-lake-paimon-and-hudi)
- [External table engines and databases](#external-table-engines-and-databases)
- [Object storage, paths, and partitioned files](#object-storage-paths-and-partitioned-files)
- [Columnar formats and schemas](#columnar-formats-and-schemas)
- [Text, binary, image, and archive formats](#text-binary-image-and-archive-formats)

## Iceberg tables and catalogs

### Altering data lake settings

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Data lake tables support `ALTER TABLE ... MODIFY SETTING` to update their table settings in place.

### Attaching data lake tables

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

Data lake tables attach from stored metadata without reading object storage. Their row counts are omitted from system table statistics.

### BigLake service account authentication

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Set `google_service_account_key` on a BigLake `DataLakeCatalog` database to authenticate with a service account key, including from outside the cloud environment.

### Data lake table sizes in system.tables

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`system.tables` reports `NULL` for `total_rows` and `total_bytes` on tables that read a data lake table indirectly, including `Alias`, `Merge`, `Buffer`, and loaded proxies over data lake tables.

### DataLakeCatalog ADLS locations

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

In 26.9.28.166 stable, `DataLakeCatalog` accepts table locations with the `abfs://` scheme as well as `abfss://`.

### Experimental Iceberg drops in Unity

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`DROP TABLE` is supported in `DataLakeCatalog` databases backed by Unity catalog v2.

### Flat namespaces in Iceberg REST catalogs

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Use `SETTINGS flat_namespaces = 1` on a `DataLakeCatalog` backed by an Iceberg REST catalog with single-level namespaces, such as Polaris federated to Glue. The engine lists only top-level namespaces and omits the `parent` parameter.

### Glue and Unity catalogs

(25.3; batch `25.1-25.12`; 2026-01-14)

`DataLakeCatalog` can read Iceberg tables through Glue and Iceberg or Delta Lake tables through Unity. Glue, Unity, REST, and Hive Metastore catalogs reached beta in 25.8.

```sql
CREATE DATABASE glue_lake ENGINE = DataLakeCatalog
SETTINGS catalog_type = 'glue', region = 'us-west-2',
         aws_access_key_id = '<access key>', aws_secret_access_key = '<secret key>';
CREATE DATABASE unity_lake ENGINE = DataLakeCatalog('https://catalog.example.com/api/2.1/unity-catalog')
SETTINGS catalog_type = 'unity', warehouse = '<workspace>', catalog_credential = '<credential>';
SELECT * FROM glue_lake.`db.table`;
```

### Glue catalog existence checks

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

In a Glue `DataLakeCatalog` database, `EXISTS TABLE` returns `0` for an absent table and propagates other Glue lookup errors. A Glue database that disappears during listing contributes zero rows to `SHOW TABLES` and `system.tables`.

### Iceberg Boolean and narrow integer columns

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Iceberg `CREATE TABLE` and `ALTER TABLE` support `Bool` as Iceberg `boolean` and `Int8`, `UInt8`, `Int16`, and `UInt16` as Iceberg `int`, read back as `Int32`. Boolean partition values are written as Avro booleans and can be matched by `DELETE` and `DROP PARTITION`.

### Iceberg HDFS access and write restrictions

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Iceberg writes on HDFS.** HDFS rejects the conditional writes required to commit storage-managed Iceberg updates. `CREATE TABLE ... ENGINE = IcebergHDFS(...)` with an explicit column list also fails. Existing Iceberg data on HDFS remains readable.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Iceberg tables on HDFS through a catalog.** `DataLakeCatalog` can read `hdfs://` table locations with the default `vended_credentials` setting. These tables are read-only and require `READ ON HDFS`, with grant filters matching the authority, for example `hdfs://namenode:9000`.

### Iceberg REST locations and vended credentials

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**Iceberg REST table creation with vended credentials.** In an Iceberg REST `DataLakeCatalog` database, `CREATE TABLE` without engine arguments delegates table location selection and the first metadata write to the catalog. This allows creation with `vended_credentials = 1`.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Iceberg catalog table locations.** `CREATE TABLE` in a `DataLakeCatalog` database registers an Iceberg table location as a full URI, without requiring `write_full_path_in_iceberg_metadata`. When engine arguments are omitted and the namespace location is a placeholder such as `not_used`, the catalog chooses the table location.

### Iceberg REST snapshot loading

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Set the `DataLakeCatalog` database option `snapshot_loading_mode = 'refs'` to request only snapshots referenced by branches or tags. The default comes from the REST catalog's advertised configuration and falls back to `'all'`.

### Iceberg and Paimon metadata discovery

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

Automatic metadata discovery uses files directly in Iceberg's `metadata/` or Paimon's `schema/` and `snapshot/` directories, skipping nested folders and sibling folders with similar names. Iceberg `OPTIMIZE TABLE` also leaves objects in such folders alone, including `data_backup/` and `metadata/nested/`.

### Iceberg background maintenance on reload

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Iceberg tables loaded from stored metadata enable background compaction and old-file cleanup only when the corresponding settings are explicit in the table definition.

### Iceberg columns in Glue

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

Creating or writing Iceberg tables through `DataLakeCatalog` with `catalog_type = 'glue'` registers the columns in the Glue table definition in 26.10.12.13. Athena and other Glue consumers can query the registered columns.

### Iceberg data deletion on DROP TABLE

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`DROP TABLE` in a `DataLakeCatalog` database honors the query-level `iceberg_delete_data_on_drop` setting.

### Iceberg data file sizing and upload concurrency

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**Iceberg insert upload concurrency.** `iceberg_insert_max_data_files_in_upload` caps the number of completed data files each Iceberg S3 insert stream can upload in the background. The default is 8 per stream.

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Iceberg data file size limits.** `iceberg_insert_max_bytes_in_data_file` and `iceberg_compaction_max_bytes_in_data_file` measure compressed bytes written to storage, matching `write.target-file-size-bytes`.

### Iceberg field IDs in Avro and ORC

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Iceberg writes embed field IDs in Avro and ORC files so readers can track renamed columns. For Iceberg ORC files, a `String` column is written as ORC `string`.

### Iceberg files in multiple S3 buckets

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

An Iceberg table stored in S3 can read data files located in other S3 buckets.

### Iceberg floating-point file statistics

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Iceberg writes record `lower_bounds`, `upper_bounds`, and `nan_value_counts` for `Float32` and `Float64` columns. Bounds exclude NaNs and order `-0.0` before `+0.0`.

### Iceberg format version 1 interoperability

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Tables created with `iceberg_format_version = 1` write the legacy `schema` and `partition-spec` metadata fields required by readers such as PyIceberg. An `INSERT` fills in these fields on older ClickHouse-written tables, and reads resolve the current schema through `schemas` and `current-schema-id`.

### Iceberg hashing of pre-epoch timestamps

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`icebergBucket` and `icebergHash` floor `DateTime64(9)` to whole microseconds, including for negative timestamps with a sub-microsecond fraction. This aligns Iceberg bucket writes and partition pruning with other engines.

### Iceberg maintenance path matching

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`ALTER TABLE ... EXECUTE remove_orphan_files` matches referenced files on local and HDFS tables across relative paths, `//`, and `./`. `ALTER TABLE ... EXECUTE expire_snapshots` also treats equivalent storage paths as the same file, including `s3a://` and `s3://` aliases and paths with a `file://` prefix.

### Iceberg manifest decoding settings

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

**Iceberg manifest decoding setting.** `iceberg_manifest_decode_concurrency` defaults to `4` and limits concurrent decoding of both data and delete manifests. `iceberg_delete_manifest_decode_concurrency` remains an alias.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Obsolete Iceberg manifest decoder settings.** `iceberg_manifest_decode_concurrency` (alias `iceberg_delete_manifest_decode_concurrency`), `iceberg_file_entries_queue_size`, `max_iceberg_manifest_decode_thread_pool_size`, `max_iceberg_manifest_decode_thread_pool_free_size`, and `iceberg_manifest_decode_thread_pool_queue_size` are obsolete and ignored.

### Iceberg manifest schema tolerance and compatibility

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

**Conflicting Iceberg manifest schemas.** `iceberg_tolerate_conflicting_manifest_schemas` defaults to `1` and uses the schema in `metadata.json` when a manifest header provides a different schema with the same ID. Set it to `0` or use `compatibility` below `26.9` to reject these tables with `ICEBERG_SPECIFICATION_VIOLATION`.

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

**Iceberg schema tolerance with compatibility settings.** Starting in 26.8.20.9-lts and 26.9.13.15-stable, `compatibility = '26.8'` or `'26.9'` preserves the enabled default for `iceberg_tolerate_conflicting_manifest_schemas`. Set `iceberg_tolerate_conflicting_manifest_schemas = 0` explicitly if conflicting manifest schemas should be rejected.

### Iceberg metadata beneath the configured path

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

An Iceberg reader using `iceberg_metadata_file_path` can read from an ancestor path of the actual table. Data and manifest paths resolve relative to the table, and writes and maintenance require the actual table path.

### Iceberg metadata filename filtering

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Enable `iceberg_list_only_v_prefixed_metadata_files` for path-based S3 or Azure tables whose metadata files all start with `v<N>`. This excludes other names such as `<N>-<uuid>.metadata.json` from discovery, so leave it off for mixed naming schemes.

### Iceberg metadata history

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Query `system.iceberg_metadata_log_entries` to see Iceberg metadata files and the latest snapshot ID, schema ID, and sequence number recorded at each file.

### Iceberg metadata statistics for planning

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**Iceberg manifest statistics.** Enable `use_statistics = 1` and `use_iceberg_manifest_statistics = 1` to let join reordering and the Cascades optimizer estimate Iceberg reads from manifest row counts and column metrics. Estimates account for pruning, deletion vectors, and position deletes that apply to a single file.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Iceberg metadata statistics.** Replace `use_iceberg_manifest_statistics` with `use_datalake_metadata_statistics`. With `use_statistics = 1` and metadata statistics enabled, `use_iceberg_table_statistics_ndv = 1` lets the planner read distinct counts from `apache-datasketches-theta-v1` blobs for the selected snapshot when the manifests lack them.

### Iceberg metadata validation

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Invalid metadata and schema fields now raise `ICEBERG_SPECIFICATION_VIOLATION`, including missing collection field IDs and identifier fields that are optional or nonprimitive. `ALTER` rejects dropping an identifier column or making it `Nullable`.

### Iceberg orphan cleanup with version hints

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`ALTER TABLE ... EXECUTE remove_orphan_files` uses the current committed metadata even with `iceberg_use_version_hint = 1` and a stale version hint. It refuses cleanup if the available metadata versions cannot be ordered unambiguously.

### Iceberg runtime filter pruning

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`use_join_runtime_filters_for_iceberg_pruning` defaults to enabled. Join runtime filters can prune Iceberg data files, Parquet row groups, and pages with a usable page index.

### Iceberg sort fields

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Iceberg `ORDER BY` can use a primitive field inside a tuple, including with a transform such as `ORDER BY icebergTruncate(1, t.u.s)`. Creation rejects other subcolumns such as `arr.size0` with `BAD_ARGUMENTS`, existing tables with such a sort order are treated as unsorted, and new ascending sort fields declare `nulls-last`.

### Iceberg time from Parquet

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Iceberg `time` columns read from Parquet now return microseconds since midnight, matching manifest statistics and partition values. Update callers that interpreted the previous results as whole seconds.

### Iceberg timestamp time zone

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Set the table setting `iceberg_timezone_for_timestamptz` to select the time zone used for Iceberg `timestamptz` and `timestamptz_ns` columns.

### Iceberg v2 manifest inheritance

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Iceberg v2 manifests without sequence numbers.** Iceberg v2 tables remain readable when their manifests omit `sequence_number`, as can happen with files written by other engines.

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

**Iceberg v2 manifest inheritance.** Iceberg v2 manifests may omit `snapshot_id`. The reader inherits a missing `snapshot_id` or `sequence_number` from the manifest list.

### Iceberg v3 column reads

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Avro-backed Iceberg v3 `variant` columns can be read as `Dynamic` or `JSON`. The `iceberg*` table functions read v3 `unknown` fields as `Nullable(Nothing)`, including after field promotion, and reject required `unknown` fields.

### Iceberg v3 lineage after an external upgrade

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

The first ClickHouse `INSERT` after another engine upgrades an Iceberg table to format version 3 assigns row IDs to pre-upgrade manifests and advances `next-row-id`. Pre-upgrade rows then expose `_row_id` and `_last_updated_sequence_number`.

### Iceberg v3 manifest fields

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Iceberg v3 readers expose the manifest fields `first_row_id` and `last_seq_num` as virtual columns.

### Iceberg variant writes

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Iceberg writes support columns of the Iceberg `variant` type.

### Iceberg writes and schema changes

(25.8; batch `25.1-25.12`; 2026-01-14)

**Iceberg writes and schema changes.** Iceberg engines support experimental writes with `allow_experimental_insert_into_iceberg = 1`, and REST and Glue catalogs support Iceberg writes and `DROP TABLE`. Dropping an `IcebergLocal` table leaves its underlying files in place.

```sql
SET allow_experimental_insert_into_iceberg = 1;
CREATE TABLE lake_events (id Int32) ENGINE = IcebergLocal('/path/to/iceberg');
INSERT INTO lake_events VALUES (1), (2);
DELETE FROM lake_events WHERE id = 2;
ALTER TABLE lake_events ADD COLUMN note Nullable(String);
ALTER TABLE lake_events (UPDATE note = 'reviewed' WHERE id = 1);
```

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Concurrent local Iceberg writes.** `IcebergLocal` supports concurrent `INSERT`s without one writer overwriting another's snapshot update when Iceberg writes are enabled.

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Iceberg Decimal writes.** Iceberg writes accept `Decimal` columns, including decimal partition keys and decimal min/max statistics.

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

**Iceberg Decimal widening and key-column renames.** Use `ALTER TABLE lake_events MODIFY COLUMN total Decimal(18, 2)` to widen an existing `Decimal(12, 2)` column. Iceberg also supports `ALTER TABLE ... RENAME COLUMN` for columns used in `PARTITION BY` or `ORDER BY`.

### Initial defaults in Iceberg reads

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Files written before a column was added with an Iceberg `initial-default` return that default, including in filters and for fields added inside structs. This also applies to newly added required columns with a default.

### Missing optional Iceberg fields

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

Files written before an optional `variant`, `geometry`, or `geography` field was added return `NULL` for that field.

### Snapshot consistency for Iceberg parallel reads

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

For path-based reads through the `iceberg*Cluster` functions, followers use the snapshot metadata chosen by the initiator. The same applies to `icebergS3` with `parallel_replicas_for_cluster_engines` enabled.

### Time column definitions in Iceberg

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

Iceberg `CREATE TABLE` and `ALTER TABLE` reject `Time` columns, including `Nullable(Time)`.

### Unmapped Parquet fields in Iceberg reads

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Iceberg reads skip Parquet columns whose field IDs are absent from the table schema. This allows reads of BigQuery-managed Iceberg tables whose files carry the hidden `_CHANGE_TIMESTAMP` column.

### icebergTruncate on wide values

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`icebergTruncate` now returns `UInt64` for `UInt64` input. Check existing tables whose partition key, sorting key, or skip index applies it to `UInt64` before upgrading, since their parts can detach or produce incorrect results. The function also stops being treated as monotonic for `Int64` input.

## Delta Lake, Paimon, and Hudi

### Delta Kernel readers and path support

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Delta Kernel setting name.** Use `SET allow_delta_kernel_rs = 1` to enable Delta Kernel. The previous setting name remains an alias.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Delta Lake reader removal.** Delta Lake reads always use Delta Kernel and `allow_delta_kernel_rs` and `allow_experimental_delta_kernel_rs` are obsolete. Reads of GCS tables that rely on `http_client = 'gcp_oauth'` and of Azure blobs with leading `/` in their names are no longer supported.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Relative local Delta Lake paths.** `deltaLakeLocal` and `DeltaLakeLocal` accept relative paths with the Delta Kernel reader. In `clickhouse-local` they resolve from the current working directory.

### Delta Lake shallow clones

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

**Delta Lake shallow clones.** `deltaLake`, `deltaLakeLocal`, and the `DeltaLake` engine can read shallow clones that reference source files by absolute path on local storage. S3 and GCS shallow clones can read those references when the clone and source table are in the same bucket.

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

**Delta Lake shallow clones on Azure.** Azure-backed Delta Lake engines and table functions can read shallow clones whose source files are referenced by absolute `abfss://` or `wasbs://` URIs.

### Delta Lake writes, table creation, and casts

(25.8; batch `25.1-25.12`; 2026-01-14)

**Delta Lake writes and time travel.** Delta Lake tables support writes and time travel.

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Experimental Delta Lake partition values.** With `allow_experimental_delta_lake_writes = 1`, a partition value such as `a/b` is encoded as one path segment and stored intact in `partitionValues`. Both `NULL` and the empty string are written under `__HIVE_DEFAULT_PARTITION__` with a null `partitionValues` entry.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Experimental Delta Lake table creation.** Enable `allow_delta_lake_create_table` for `CREATE TABLE ... ENGINE = DeltaLake(...)` to initialize a Delta log, attach an existing `_delta_log`, or register an existing table in Unity. Creating a partitioned table is currently unsupported.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Delta Lake writes.** Azure-backed Delta Lake tables now accept writes. Delta writes now throw on out-of-range values when casting to the Delta schema, with `delta_lake_accurate_write_cast = 0` or `compatibility` below 26.9 restoring truncation.

### Hudi timeline support

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`hudi` and the `Hudi` engine read the live Copy-on-Write file groups after overwrite or clustering and skip timeline and partition metadata files. Reads raise `NOT_IMPLEMENTED` for a layout 2 table with a custom `hoodie.timeline.path` or a Merge-on-Read table with pending changes in log files. Compact the latter in Hudi before reading it.

### Nullable Paimon arrays and maps

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

Paimon nullable `ARRAY` and `MAP` columns map to plain `Array` and `Map` columns. A source `NULL` is read as an empty collection.

### Paimon incremental snapshots and cursors

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**Paimon incremental cursor validation.** With `paimon_incremental_read = 1`, a read fails with `INVALID_STATE` if a rewound warehouse has reused the snapshot ID stored in the Keeper cursor.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Paimon incremental snapshots.** After the initial poll, `paimon_incremental_read = 1` delivers only `APPEND` snapshots by default. Enable `paimon_incremental_read_append_overwrite` to also receive `OVERWRITE` snapshots, or use `paimon_target_snapshot_id` to read the delta of a specific snapshot regardless of its kind.

### Paimon primary keys and deletion vectors

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Paimon primary-key reads.** A primary-key bucket can be read when its files are above level 0, are known to contain no retract rows, and are in one level. Tables using `deletion-vectors.enabled` or `'merge-engine' = 'first-row'` can read across levels and skip level-0 files until compaction, while other buckets that require merge-on-read need full compaction first.

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Paimon snapshots with deletion vectors.** Reads fail with `NOT_IMPLEMENTED` if the snapshot's index manifest contains deletion vectors. Disabling `deletion-vectors.enabled` leaves this restriction in place for snapshots that already contain them.

### Paimon schema mapping

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Paimon `DATE` reads as `Date32`, and `ROW` reads as a named `Tuple`, using field defaults for a null row. The reader matches stored columns to the current schema by field ID, so column renames and reusing a dropped column's name work across old files.

## External table engines and databases

### BigQuery tables

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Use the `bigquery` table function or the `BigQuery` table engine for reads and writes with schema inference from the remote table. Authentication accepts an OAuth access token, a service account JSON key, or an OAuth client with a refresh token.

### Experimental Elasticsearch reads

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Run `SET enable_elasticsearch = 1` to enable the experimental `Elasticsearch` engine and `elasticsearch` table function. They read documents from an index as a `JSON` column and expose document IDs and index names as virtual columns.

### MaterializedPostgreSQL index INCLUDE columns

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`MaterializedPostgreSQL` excludes PostgreSQL primary-key and replica-identity index `INCLUDE` columns from the replicated sorting key. A nullable `INCLUDE` column can be replicated, and changes to included columns preserve row identity for updates and deletes.

### MaterializedPostgreSQL replication slot configuration

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Creation of `MaterializedPostgreSQL` tables and databases rejects combining a user-managed `materialized_postgresql_replication_slot` with `materialized_postgresql_use_unique_replication_consumer_identifier`.

### MaterializedPostgreSQL sorting key order

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`MaterializedPostgreSQL` builds the sorting key in the order of the PostgreSQL primary key or replica identity index columns.

### Nullable MySQL spatial columns

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Nullable MySQL spatial types such as `LINESTRING`, `POLYGON`, and `GEOMETRY` map to `Nullable(String)` containing a four-byte SRID prefix followed by WKB. Nullable `POINT` still maps to `Nullable(Point)`.

### Passing SQL to external databases

(batch `26.7`; 2026-07-22)

The MySQL, PostgreSQL, and SQLite table functions and engines accept `(SELECT ...)` or `query('SELECT ...')` in the table-name position. The external database runs the SQL as supplied, and the result defines a read-only table's schema.

```sql
SELECT * FROM sqlite('warehouse.db', query('SELECT 1 AS n'));
```

### PostgreSQL connection pool settings

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

A `PostgreSQL` table persists the connection pool settings inherited from its creation session, such as `SET postgresql_connection_pool_size = 3`, in its definition and uses them after restart.

### PostgreSQL read cancellation

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

In 26.8.43.13 LTS, `KILL QUERY` and `max_execution_time` interrupt PostgreSQL reads even when the remote host stops sending data. Dropping a refreshable materialized view can also stop a refresh blocked on such a read.

### Remote database engines

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`Remote` and `RemoteSecure` provide live access to the tables in a remote database and forward `SELECT` and `INSERT` to that server.

## Object storage, paths, and partitioned files

### Azure Blob Storage HTTP client default

(25.8; batch `25.1-25.12`; 2026-01-14)

The Azure Blob Storage integration uses the server's HTTP client by default. Set `azure_sdk_use_native_client = false` to select the previous Azure SDK HTTP client.

### AzureBlobStorage partition arguments

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

The `AzureBlobStorage` engine and `azureBlobStorage` table function accept `partition_strategy` and `partition_columns_in_data_file` as key-value arguments. The engine can also reattach wildcard-partitioned tables whose stored definition uses `partition_strategy = 'none'`.

### Concurrent object-storage inserts

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

With `s3_create_new_file_on_insert = 1` or `azure_create_new_file_on_insert = 1`, concurrent inserts targeting the same generated name use conditional writes. The losing insert fails with a precondition error and can be retried.

### Hidden files in Hive partitions

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Reads with `partition_strategy = 'hive'` skip paths containing a segment that starts with `_` or `.` below the table root. For ordinary globs, opt in with `s3_skip_hidden_files`, `azure_skip_hidden_files`, or `hdfs_skip_hidden_files`.

### Hive partition type inference for special values

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

If the sampled Hive partition value is empty or is the text `NULL`, `null`, `[]`, or `{}`, the partition column is inferred as `LowCardinality(String)`.

### Hive partitions in mixed glob results

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

A `file`, `url`, `s3`, `azureBlobStorage`, or `hdfs` glob can match paths with different Hive partition keys. Filter on `_path` or `_file` to narrow the files first. Reading or filtering on a partition column missing from a matched path raises `INCORRECT_DATA` and identifies the path. A table created with `use_hive_partitioning = 1` still reads its partition columns when the query sets it to `0`.

### Hive-partitioned S3 writes

(25.8; batch `25.1-25.12`; 2026-01-14)

Use `partition_strategy = 'hive'` with `PARTITION BY` on an S3 table to write files under directories such as `pickup=199/dropoff=79/`.

```sql
CREATE TABLE taxi_export (pickup UInt32, dropoff UInt32, fare Float64)
ENGINE = S3('http://127.0.0.1:9000/taxis', '<access key>', '<secret key>',
            format = 'Parquet', partition_strategy = 'hive')
PARTITION BY (pickup, dropoff);
INSERT INTO taxi_export VALUES (199, 79, 45.7);
```

### Hive-partitioned table startup

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Object storage tables resolve the Hive partitioning sample path on first use. A temporarily unreachable endpoint can therefore be tolerated during `CREATE` or `ATTACH`.

### Numbered files on object-storage and HDFS inserts

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

With `s3_create_new_file_on_insert`, `azure_create_new_file_on_insert`, or `hdfs_create_new_file_on_insert`, the sequence number goes before the first dot in the basename. A path such as `team.v1/data.tsv` keeps new files inside `team.v1/`.

### Partition expressions on file writes

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

For `file`, `url`, and object-storage writes, `PARTITION BY` keeps state across blocks in the same insert. For example, `PARTITION BY intDiv(rowNumberInAllBlocks(), 1000)` counts rows across the whole insert, and `PARTITION BY now64()` uses one timestamp for the insert.

### Partition strings in lake tables

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Delta Lake and Iceberg reject inserts with invalid UTF-8 in a `String` partition value with `INCORRECT_DATA`. Iceberg also rejects a partition-column update or `OPTIMIZE TABLE` that would write such a value.

### Recursive globs include the base directory

(batch `26.7`; 2026-07-22)

`**/` now matches zero or more directory levels, so `data/**/file.txt` also matches `data/file.txt`.

### S3 delete checksums

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

S3-compatible `DeleteObjects` retries with SHA256 when MD5 fails. Set `delete_checksum_algorithm` to select the algorithm explicitly.

### S3 server-side copy timeout

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

S3 `CopyObject` and `UploadPartCopy`, including copies performed by `BACKUP` and `RESTORE`, use `request_timeout_ms` for the response even when `s3_use_adaptive_timeouts` is enabled.

### S3 settings on configured endpoints

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

Query-level `s3_*` overrides are scoped to their query even when the endpoint is defined in the server's `<s3>` section. Later queries and backups use their own settings.

### S3 tables with legacy partition paths

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

S3 tables created before 26.6 with both a globbed path and `PARTITION BY` can load after upgrading to this release.

### S3 upload checksums and validation

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**S3 upload checksums.** With `s3_disable_checksum` removed, use `s3_upload_checksum_algorithm` to select `MD5`, `CRC32`, or `SHA256`, with an empty value keeping the previous default selection. FIPS builds need `CRC32` or `SHA256` for Object Lock uploads.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**S3 multipart upload validation.** An S3 disk or query rejects `s3_strict_upload_part_size` greater than `s3_max_upload_part_size` with `INVALID_SETTING_VALUE`. With strict sizing enabled, S3 disks, queries, and backups also require `0 < s3_min_upload_part_size <= s3_max_upload_part_size`.

### S3 upload idempotency metadata

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Set `s3_use_idempotency_id = 0` for S3-compatible storage that rejects user-defined object metadata. This omits the upload idempotency ID, which can trigger `S3TablesUnsupportedHeader` on an insert into an S3 Tables catalog.

### S3 web identity endpoints

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

S3 web identity authentication honors `AWS_ENDPOINT_URL_STS`. Regions matching `eusc-*` use the `.amazonaws.eu` STS endpoint by default.

### URL scheme dispatch

(batch `26.7`; 2026-07-22)

The `URL` engine and `url()` function apply `url_base` before routing `file://` to `File`, `s3://`, `gs://`, `gcs://`, and `oss://` to `S3`, `az://`, `azure://`, `abfss://`, and `abfs://` to `AzureBlobStorage`, and `hdfs://` to `HDFS`. HTTP(S) uses `URL`, and schemes outside the default S3 `url_scheme_mappers`, such as `cos://` and `obs://`, require the `S3` engine or `s3()` directly.

### Wildcard partition paths

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

A path containing `{_partition_id}` in a file-like engine such as `S3` or `URL` implies `partition_strategy = 'wildcard'` when the strategy is omitted. This takes precedence over `file_like_engine_default_partition_strategy`.

## Columnar formats and schemas

### ALP encoding in Parquet

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Parquet input supports ALP-encoded floating-point columns. Set `output_format_parquet_use_alp_encoding = 1` to write that encoding.

### Arrow IPC input and output

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The native Arrow IPC reader accepts big-endian files and streams, and schema inference maps Arrow's `null` type to `Nullable(Nothing)`. `Arrow`, `ArrowStream`, and Arrow Flight output split blocks with more than 2 GiB of `String` data into multiple record batches.

### Arrow UUID and Variant export

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

For `Arrow` and `ArrowStream`, set `output_format_arrow_uuid_as_fixed_byte_array = 1` to export UUIDs as plain `FixedSizeBinary(16)`. Set `output_format_arrow_variant_as_json_string = 1` to export variants as JSON text in `Utf8` columns for readers without dense union support.

### Arrow input types and schema inference

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`Arrow` and `ArrowStream` infer unnamed `Tuple` for structs with empty or duplicate field names and add numeric suffixes such as `_1` to repeated top-level column names. They read `ListView` and `LargeListView` as arrays, support `RunEndEncoded`, and map `YEAR_MONTH` to `IntervalMonth` and `DAY_TIME` and `MONTH_DAY_NANO` to tuples of intervals.

### Arrow record batch sizing

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Set `output_format_arrow_record_batch_size` or `output_format_arrow_record_batch_size_bytes` to combine consecutive small blocks into a target-sized record batch in `Arrow` or `ArrowStream`. Both default to `0` for one record batch per block.

### Arrow time-of-day export limits

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Exporting `Time` or `Time64` to `Arrow` rejects negative values and values at or above 24 hours. An elapsed duration outside that range needs a different representation for export.

### Avro compression

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The `Avro` format can read `bzip2` and `xz` blocks. For output, set `output_format_avro_codec` to `'bzip2'` or `'xz'`.

### Native Arrow formats

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`Arrow` and `ArrowStream` always use the native reader and writer. The obsolete `input_format_arrow_use_native_reader` and `output_format_arrow_use_native_writer` settings are accepted and ignored.

### Native ORC reader

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

ORC input always uses the native decoder. `input_format_orc_use_fast_decoder` is obsolete and has no effect.

### Native Parquet reader

(25.8; batch `25.1-25.12`; 2026-01-14)

Enable the experimental reader with `SET input_format_parquet_use_native_reader_v3 = 1` to use `PREWHERE` and page-level minmax filtering on Parquet input.

### Null values in non-nullable Arrow fields

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`Arrow` and `ArrowStream` accept nulls even if the source declares the field non-nullable. With `input_format_null_as_default` enabled, as it is by default, these nulls can be read into non-nullable destination columns as their defaults.

### ORC union values

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

The native ORC reader maps `uniontype` to `Variant`, and native ORC output maps `Variant` back to `uniontype`.

### Parquet INT96 outside the nanosecond range

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

Parquet `INT96` timestamps outside `1677-09-21` through `2262-04-11` can be read as `Date32` or `DateTime64` with scale below 9 when the target type can represent the value.

### Parquet VARIANT members with a shared encoding

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

A `Variant` can be written as Parquet `VARIANT` when members sharing a Parquet encoding have one member that can represent the others, as with `Variant(UInt32, Int64)`.

### Parquet page row limit

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`output_format_parquet_data_page_row_limit` defaults to 20000 rows per page. Set it to `0` to split pages by size alone.

### Type annotations on Parquet VARIANT fields

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

The Parquet reader raises `INCORRECT_DATA` when either the `metadata` or `value` field of a `VARIANT` column has a logical or converted type annotation.

### Vortex input and output

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Use `Vortex` as a format for reading and writing columnar files, for example `SELECT * FROM file('events.vortex', Vortex)`.

### Vortex string output

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Vortex writes `String` as `Utf8` by default and rejects invalid UTF-8. Set `output_format_vortex_string_as_string = 0` to write those columns as `Binary`.

## Text, binary, image, and archive formats

### Aggregate states in RawBLOB

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`FORMAT RawBLOB` writes an `AggregateFunction` value as its serialized state, using the same bytes as conversion to `String`.

### Appending to Brotli files

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

The file reader accepts concatenated Brotli streams. A `.br` file or a file opened with `compression_method = 'br'` stays readable after a second insert appends to it through `File` or `file()`.

### BSON field names

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`BSONEachRow` writes column names, tuple element names, and map keys verbatim, with a zero byte still written as an escape sequence.

### CSV nulls in bare tuples

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

A bare `Tuple` now consumes one CSV field per element even when the first field is `\N`. The null marker belongs to that element, where `input_format_null_as_default` applies.

### Compression inside file archives

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`file()` detects or applies compression to the selected archive entry, so `file('a.tar :: data.json.gz')` decompresses that entry. Omit an explicit compression argument that describes only the outer archive, such as `'gzip'` for an uncompressed CSV entry in a `.tar.gz` archive.

### Duplicate archive entries and format detection

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

Object-storage table functions read each matching entry in an archive separately, even if several entries have the same name. The row-count and schema caches also distinguish those entries for these functions and `file`, and object-storage table functions can detect non-Parquet archive entry formats from their content.

### Error tolerance when counting files

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`count()` over `file`, `url`, and object-storage sources honors `input_format_allow_errors_num` and `input_format_allow_errors_ratio`, including when the count can be obtained without returning rows.

### File append restrictions and alternatives

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**File append format checks.** Inserts into the `File` engine or `file()` raise `CANNOT_APPEND_TO_FILE` when appending to a nonempty file in a format such as Avro that forbids appends. The check also applies to file descriptors and partitioned paths.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**File append format restrictions.** Appending to a nonempty file now fails for `JSONCompact`, `JSONCompactStrings`, `ProtobufList`, `ProtobufSingle`, and `JSONEachRow` variants with `output_format_json_array_of_rows = 1`. `Template` also rejects appends with a nonempty `format_template_rows_between_delimiter` or a result template with content after `${data}`, and `CustomSeparated` rejects them with a nonempty `format_custom_row_between_delimiter`. Use `engine_file_truncate_on_insert = 1` to replace the file or `engine_file_allow_create_multiple_files = 1` to write a new file. To append with `Template`, set `format_template_rows_between_delimiter = ''`, end the row format with `\n`, and end the result template at `${data}`.

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Appending query output to files.** In `clickhouse-client` and `clickhouse-local`, `SELECT ... INTO OUTFILE ... APPEND` raises `CANNOT_APPEND_TO_FILE` for a nonempty file when the output format forbids appending, such as JSON or Parquet. Appending with a format such as `CSVWithNames` writes the header only for the first output.

### File format detection

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The `.pq` extension selects Parquet, including for `INTO OUTFILE 'x.pq'`, and a zero byte rules out automatic CSV and TSV detection. Automatic header detection skips a leading UTF-8 BOM in `CSV`, `TSV`, and `CustomSeparated`.

### Format settings on external tables

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Persistent `S3`, `AzureBlobStorage`, `HDFS`, and data lake tables take format settings from the server and the table definition. Put overrides such as `SETTINGS format_csv_delimiter = '|'` in the table DDL to retain them across sessions and restarts.

### HiveText output

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`SELECT 1 AS id, 'abc' AS name FORMAT HiveText` emits Hive `LazySimpleSerDe` text with `\x01` between fields, Hive's separator rules for nested values, and newline-delimited rows by default. Change the row separator with `format_hive_text_rows_delimiter` and use Hive's matching reader for nested fields or custom row separators.

### Inline groups and unions in CapnProto

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

The `CapnProto` format handles inline groups and named unions within a struct in 26.10.12.13. These declarations use `g :group { ... }` and `u :union { ... }`.

### JSON schema inference for mixed numeric strings

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

With `input_format_json_try_infer_numbers_from_strings = 1` and `input_format_json_read_numbers_as_strings = 0`, JSON schema inference chooses `String` for JSON strings that mix `Int64` values, larger integers, and nonnumeric text.

### Leading NULL in CSV-escaped tuples

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

With the `CSV` escaping rule in `CustomSeparated`, `Regexp`, or `Template`, a bare `Tuple` spans one field per element. A leading `\N` is read as the first element's `NULL` when that element is nullable.

### MsgPack map schema inference

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

When the first map key is `nil`, an empty array, or an empty map, MsgPack cannot infer the column type. Supply the type with `schema_inference_hints`.

### MySQLDump INSERT column lists

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`MySQLDump` maps values by the `INSERT` column list, so it can import dumps that omit generated columns. It accepts multi-line lists and double-quoted identifiers from `mysqldump --compatible=ansi`.

### MySQLDump SET columns

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`MySQLDump` schema inference maps MySQL `SET` columns to `String`, matching the MySQL table engine.

### MySQLDump schema inference from INSERT data

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`MySQLDump` infers column structure from `INSERT` data when a `CREATE TABLE ... LIKE` or a `CREATE TABLE` without column definitions supplies no schema.

### Nullable tuples in CSV

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`Nullable(Tuple(...))` occupies one CSV field even when the tuple is non-null, so its field count matches the header and null rows. This changes the layout of exported rows that previously flattened the non-null tuple into separate fields.

### NumPy string arrays

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`Npy` reads NumPy Unicode arrays (`<U<n>`) as UTF-8. For byte string arrays (`|S<n>`), it strips trailing zero padding and preserves embedded zero bytes.

### Numeric JSON input for Date and Date32

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Unquoted JSON integers read into `Date` or `Date32` use the day-number or Unix-timestamp conversion rules of `toDate` or `toDate32`, including `date_time_overflow_behavior`.

### Numeric timestamps in JSON input

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Unquoted numbers for `DateTime` and `DateTime64` in `JSONEachRow` and similar formats are Unix seconds and can include a fractional part, for example `{"ts":1703363853.035}` for `DateTime64(3)`. Convert producers that send bare `DateTime64` integers as scaled ticks to send seconds or a supported timestamp string.

### PNG pixels and animation

(26.6; batch `26.3-26.6`; 2026-07-03)

**PNG output.** `FORMAT PNG` renders one row per pixel using `r`, `g`, and `b` channels or a grayscale `v` channel. Pixel coordinates can be implicit or supplied as `x` and `y`.

```sql
SELECT (number * 85)::UInt8 AS r, 0::UInt8 AS g, 0::UInt8 AS b
FROM numbers(4) FORMAT PNG;
```

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Animated PNG output.** Add a `t` column to the pixel rows in `FORMAT PNG` to produce an animation, with the time scale set by `output_format_image_time_multiplier_seconds` and `output_format_image_time_divisor_seconds`. Enable `output_format_image_streaming_animation` to write frames as the query produces them.

### Regexp input field parsing

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`Regexp` input rejects malformed captured fields under the `Escaped`, `CSV`, and `JSON` escaping rules, including a date followed by junk. With the `Raw` rule, tabs inside a captured field are preserved.

### TSV number inference

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

TSV schema inference treats values such as `0.5` and `0e5` as `Float64`, so a first row of those numeric values is no longer mistaken for a header. Zero-padded integers such as `007` still infer as `String`.

### Time-limited File inserts

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

With `max_execution_time` set and `timeout_overflow_mode = 'break'`, a time-limited insert into the `File` engine or `file()` finalizes the output with the rows written before the limit.

### Zero-padded integers and explicit plus signs

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`TSV`, `TSVRaw`, `TSKV`, and `CustomSeparated` accept integer fields like `007` and `+7` when the column type is numeric. The same applies to integer query parameters and conversions such as `SELECT CAST('[007]' AS Array(Int64))`. Declare the integer column type explicitly when importing padded values because schema inference reads `007` as `String`.
