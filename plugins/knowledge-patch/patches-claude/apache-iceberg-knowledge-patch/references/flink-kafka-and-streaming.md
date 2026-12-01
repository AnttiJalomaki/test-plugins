# Flink, Kafka Connect, and Streaming Ingestion

## Flink SQL, catalogs, and source planning

### Default Flink SQL source

(official-releases) Iceberg 1.7.0 makes the FLIP-27 source the default for Flink SQL and deprecates the older `FlinkSource` API. [#11345](https://github.com/apache/iceberg/pull/11345)

### Flink streaming source end bounds

(official-releases) Starting in Iceberg 1.6.0, a Flink streaming source rejects `endTag` and `endSnapshotId`. Use a bounded scan to read through a specified end tag or snapshot. [#10207](https://github.com/apache/iceberg/pull/10207)

### Flink incremental start after the latest snapshot

(apache-iceberg-1.9.0-github-releases) Use `StreamingStartingStrategy.INCREMENTAL_FROM_LATEST_SNAPSHOT_EXCLUSIVE` to stream changes after the snapshot that is current when the scan starts. [#12839](https://github.com/apache/iceberg/pull/12839)

### Flink planning failure limit

(apache-iceberg-1.9.0-github-releases) Flink sources honor `connector.iceberg.max-allowed-planning-failures` when deciding how many planning failures to tolerate. The fix also applies to the Flink 1.18 and 1.19 integrations. [#12585](https://github.com/apache/iceberg/pull/12585) [#12589](https://github.com/apache/iceberg/pull/12589)

### Flink source watermarks and boundary

(1.9.0) Flink SQL windows can use watermarks emitted by an Iceberg source.

(apache-iceberg-1.11.0-github-releases) The Iceberg integration emits a watermark one less than the minimum timestamp used to compute it. A record at that minimum timestamp remains ahead of the watermark. [#15884](https://github.com/apache/iceberg/pull/15884)

### Flink schema API

(1.10.0) Iceberg's Flink integration migrates from the deprecated `TableSchema` to `ResolvedSchema`. [#13072](https://github.com/apache/iceberg/pull/13072)

### Flink SQL table copying and catalog properties

(1.9.0) Use `CREATE TABLE ... LIKE` in the Flink Iceberg catalog to create a table from an existing table definition.

```sql
CREATE TABLE events_copy LIKE events;
```

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) When creating a table with SQL `LIKE`, Flink passes through only allow-listed catalog properties. [#16728](https://github.com/apache/iceberg/pull/16728) [#16966](https://github.com/apache/iceberg/pull/16966)

### Flink SQL views

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Flink SQL can query Iceberg views and supports `CREATE VIEW`, `DROP VIEW`, and `ALTER VIEW ... RENAME TO ...` through `FlinkCatalog` when the backing catalog supports views. This is also available on Flink 1.20, 2.1, and 2.2. [#17859](https://github.com/apache/iceberg/pull/17859) [#17873](https://github.com/apache/iceberg/pull/17873) [#18104](https://github.com/apache/iceberg/pull/18104) [#18139](https://github.com/apache/iceberg/pull/18139)

### Flink default database provisioning

(official-releases) Starting in Iceberg 1.3.1, creating a `FlinkCatalog` no longer creates its default database. Provision the database explicitly before using it. [#8039](https://github.com/apache/iceberg/pull/8039)

### Flink catalog configuration validation

(official-releases) Set just one of `catalog-type` and `catalog-impl` when configuring a Flink catalog. Iceberg 0.13.0 raises `ValidationException` when both are set. [#3308](https://github.com/apache/iceberg/issues/3308)

### Flink upserts on Flink 1.12

(official-releases) Iceberg 0.13.2 logs a warning for a known correctness issue in Flink 1.12 upsert mode. Iceberg 0.14.0 drops Flink 1.12 support. [#4754](https://github.com/apache/iceberg/pull/4754) [#4551](https://github.com/apache/iceberg/pull/4551)

## Flink sinks and dynamic routing

### Flink dynamic sink

(1.10.0) The dynamic sink can route one input stream to multiple Iceberg tables, create destination tables, and evolve their schemas and partition specs. [#12424](https://github.com/apache/iceberg/pull/12424)

### Flink dynamic-sink field nullability

(apache-iceberg-1.10.0-github-releases) The dynamic sink can relax an existing destination column from required to optional during schema evolution. [#13659](https://github.com/apache/iceberg/pull/13659)

### Flink dynamic sink commit recovery

(apache-iceberg-1.10.1-github-releases) Flink's dynamic Iceberg sink can retry a commit after a failure without applying the commit twice. [#14182](https://github.com/apache/iceberg/pull/14182) [#14213](https://github.com/apache/iceberg/pull/14213)

### Flink dynamic sink operator UIDs

(apache-iceberg-1.10.2-github-releases) `DynamicIcebergSink` assigns deterministic operator UIDs. Flink uses these UIDs to map operator state when restoring a checkpoint or savepoint. [#15738](https://github.com/apache/iceberg/pull/15738)

### Flink sink UID suffix

(1.11.0) Set a distinct `uid-suffix` write option for each Iceberg sink that would otherwise collide on operator UIDs in the same Flink job. [#14063](https://github.com/apache/iceberg/pull/14063)

### Flink dynamic-sink schema evolution

(1.11.0) The dynamic sink can drop destination columns during schema evolution and match fields case-insensitively. [#14728](https://github.com/apache/iceberg/pull/14728) [#14729](https://github.com/apache/iceberg/pull/14729)

### Flink dynamic sink in SQL

(1.11.0) Flink SQL can use the dynamic Iceberg sink and configure its sink options in SQL. [#15279](https://github.com/apache/iceberg/pull/15279) [#15780](https://github.com/apache/iceberg/pull/15780)

### Flink dynamic-sink table creation

(apache-iceberg-1.11.0-github-releases) Supply a `TableCreator` to customize table properties and the storage location when `DynamicIcebergSink` creates a destination table. [#14578](https://github.com/apache/iceberg/pull/14578)

### Flink dynamic-sink append mode

(apache-iceberg-1.11.0-github-releases) `DynamicIcebergSink` can commit in append mode for streams that only add rows. [#14559](https://github.com/apache/iceberg/pull/14559)

### Flink dynamic-sink parallelism

(apache-iceberg-1.11.0-github-releases) `DynamicIcebergSink` rejects an invalid `writeParallelism` setting. Its record generator runs at the input stream's parallelism. [#14191](https://github.com/apache/iceberg/pull/14191) [#15849](https://github.com/apache/iceberg/pull/15849)

### Flink dynamic-sink routing and row kinds

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The dynamic sink routes records using schema identifier fields and preserves `RowKind` during data conversion. [#16243](https://github.com/apache/iceberg/pull/16243) [#18101](https://github.com/apache/iceberg/pull/18101)

### Flink dynamic-sink slot sharing

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Set a slot sharing group on the dynamic sink to control how Flink allocates task slots. [#16065](https://github.com/apache/iceberg/pull/16065)

### Flink v2 sink behavior

(1.10.0) The `IcebergSink` v2 writer defaults to the input stream's parallelism. The v2 sink supports compaction, data-file rewrites, and range distribution. [#13260](https://github.com/apache/iceberg/pull/13260) [#12979](https://github.com/apache/iceberg/pull/12979) [#11497](https://github.com/apache/iceberg/pull/11497) [#12071](https://github.com/apache/iceberg/pull/12071)

### Speculative execution for the Flink sink

(apache-iceberg-1.10.0-github-releases) `IcebergSink` supports speculative execution in Flink batch jobs. [#13642](https://github.com/apache/iceberg/pull/13642) [#13663](https://github.com/apache/iceberg/pull/13663)

### Flink delete granularity

(official-releases) Starting in Iceberg 1.6.0, Flink Iceberg writes apply the configured `DeleteGranularity` when producing delete files. [#10200](https://github.com/apache/iceberg/pull/10200)

### Default Flink partitioner for bucket columns

(official-releases) Iceberg 1.4.0 adds a custom Flink partitioner for bucket partitions. Iceberg 1.4.1 stops selecting it by default. [#7161](https://github.com/apache/iceberg/pull/7161) [#8848](https://github.com/apache/iceberg/pull/8848)

## Flink types, lineage, and table maintenance

### Flink snapshot expiration

(1.8.0) The Flink integration supports snapshot expiration as a table maintenance operation.

### Flink table maintenance

(1.10.0) Flink table maintenance supports ZooKeeper locks and orphan-file deletion. Its `RewriteDataFiles` operation accepts a filter. [#12810](https://github.com/apache/iceberg/pull/12810) [#13302](https://github.com/apache/iceberg/pull/13302) [#13669](https://github.com/apache/iceberg/pull/13669)

### Flink format-v3 rewrites and row lineage

(apache-iceberg-1.10.0-github-releases) Flink rejects file rewrites, including compaction, on format-v3 tables because its rewrite path lacks row-lineage support. [#13646](https://github.com/apache/iceberg/pull/13646) [#13652](https://github.com/apache/iceberg/pull/13652)

(1.11.0) Flink can read `_row_id` and `_last_updated_sequence_number`, and its `RewriteDataFiles` maintenance task preserves row lineage. [#14148](https://github.com/apache/iceberg/pull/14148) [#14149](https://github.com/apache/iceberg/pull/14149)

### Flink deletion-vector writes

(1.11.0) Both `IcebergSink` and the dynamic sink can write deletion vectors. [#14197](https://github.com/apache/iceberg/pull/14197) [#14414](https://github.com/apache/iceberg/pull/14414)

### Flink maintenance coordinator lock

(1.11.0) Flink table maintenance supports a coordinator lock. The lock is also configurable from Flink SQL. [#15151](https://github.com/apache/iceberg/pull/15151) [#15459](https://github.com/apache/iceberg/pull/15459)

### Flink post-commit maintenance

(1.11.0) The `IcebergSink` builder accepts custom maintenance tasks to run after a commit. [#15566](https://github.com/apache/iceberg/pull/15566)

### Flink maintenance rewrite targeting

(1.11.0) The `RewriteDataFiles` maintenance task can target a branch and accept a dynamic filter. [#15672](https://github.com/apache/iceberg/pull/15672) [#15865](https://github.com/apache/iceberg/pull/15865)

### Flink UUID reads and writes

(1.11.0) Flink's Avro and Parquet readers and writers support the Iceberg UUID type. [#16097](https://github.com/apache/iceberg/pull/16097)

### Variant in Flink and Kafka Connect

(1.11.0) The Flink 2.1 integration supports Variant, and the Kafka Connect sink supports converting records to Iceberg Variant values. [#15265](https://github.com/apache/iceberg/pull/15265) [#15283](https://github.com/apache/iceberg/pull/15283)

### Flink ZooKeeper lock retry policy

(apache-iceberg-1.11.0-github-releases) `ZkLockFactory` accepts `retryPolicyName` to select the retry policy and `maxSleepTimeMs` to cap the sleep when the policy supports a cap. [#14243](https://github.com/apache/iceberg/pull/14243) [#14389](https://github.com/apache/iceberg/pull/14389)

### Flink rewrite file-group limit

(apache-iceberg-1.11.0-github-releases) The Flink `RewriteDataFiles` maintenance task can limit the number of file groups per rewrite, independently of the size limit for an individual group. [#14837](https://github.com/apache/iceberg/pull/14837) [#14861](https://github.com/apache/iceberg/pull/14861)

### Sequence numbers in Flink data-file rewrites

(official-releases) Flink data-file rewrites use the starting sequence number by default in Iceberg 1.3.0. [#7218](https://github.com/apache/iceberg/pull/7218)

### Shredded Variant writes in Flink and Kafka Connect

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Flink, Kafka Connect, and generic Java `Record` writers can write shredded Variant values to Parquet. [#15596](https://github.com/apache/iceberg/pull/15596) [#17520](https://github.com/apache/iceberg/pull/17520)

### Flink Avro Variant I/O

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Flink's Avro readers and writers support Variant, including an Avro record generator for Flink SQL's dynamic sink. [#17737](https://github.com/apache/iceberg/pull/17737) [#16450](https://github.com/apache/iceberg/pull/16450)

### Flink equality-delete conversion

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Use the `ConvertEqualityDeletes` maintenance task to convert equality deletes to deletion vectors. It resolves unpartitioned equality deletes across all partitions and removes converted equality deletes during same-branch conversion. [#16948](https://github.com/apache/iceberg/pull/16948) [#17113](https://github.com/apache/iceberg/pull/17113) [#17142](https://github.com/apache/iceberg/pull/17142) [#17018](https://github.com/apache/iceberg/pull/17018) [#17189](https://github.com/apache/iceberg/pull/17189)

### Flink maintenance job savepoints

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Flink table-maintenance operators keep stable UIDs so a job can restore a savepoint. [#17210](https://github.com/apache/iceberg/pull/17210) [#17283](https://github.com/apache/iceberg/pull/17283)

## Kafka Connect records, coordination, and commits

### Kafka Connect control consumer groups

(1.8.0) The Kafka Connect sink lets deployments configure the prefix used for control consumer group IDs.

### Kafka Connect CDC transforms

(1.9.0) Kafka Connect provides single-message transforms for Debezium and Amazon DMS change records.

### Kafka Connect transactional IDs

(1.9.0) The Iceberg sink supports a configurable prefix for transactional IDs.

### BigQuery metastore in Kafka Connect

(apache-iceberg-1.10.0-github-releases) The Kafka Connect sink can use BigQuery metastore as its catalog. The Iceberg GCP bundle includes the BigQuery dependencies. [#13041](https://github.com/apache/iceberg/pull/13041) [#13111](https://github.com/apache/iceberg/pull/13111)

### Kafka Connect offset recovery

(apache-iceberg-1.10.1-github-releases) The Iceberg sink merges offsets from the control topic with the last persisted offsets when resuming consumption. [#14525](https://github.com/apache/iceberg/pull/14525)

### Kafka Connect table identity on commit

(1.11.0) The Kafka Connect sink validates the target table UUID at commit. A drop and recreation under the same name can invalidate a pending write. [#14979](https://github.com/apache/iceberg/pull/14979) [#15011](https://github.com/apache/iceberg/pull/15011)

### Kafka Connect topic-changing transforms

(1.11.0-guides) The Iceberg sink tracks offsets correctly when a single-message transform changes a record's topic, preventing duplicate records caused by the offset mismatch. [#15880](https://github.com/apache/iceberg/pull/15880)

### Kafka Connect commit handling

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The sink surfaces commit failures, retries transient commit exceptions a bounded number of times, and reports a partial-commit failure metric. The coordinator commits offsets only when they advance. [#16237](https://github.com/apache/iceberg/pull/16237) [#16434](https://github.com/apache/iceberg/pull/16434) [#16433](https://github.com/apache/iceberg/pull/16433) [#17552](https://github.com/apache/iceberg/pull/17552)

### Kafka Connect schema evolution on null records

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) A record with an updated schema can evolve the destination table even when its value is null. [#16826](https://github.com/apache/iceberg/pull/16826)
