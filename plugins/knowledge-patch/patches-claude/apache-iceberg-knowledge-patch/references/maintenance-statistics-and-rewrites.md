# Maintenance, Statistics, and Rewrites

## Snapshot expiration, cleanup, and recovery

### Partition-spec cleanup during snapshot expiration

(1.8.0) Snapshot expiration can remove unused partition specs from table metadata.

### Schema cleanup during snapshot expiration

(apache-iceberg-1.9.0-github-releases) Expiring snapshots can remove unused schema definitions from table metadata. The REST update model adds `RemoveSchemas` to represent schema removal. [#12089](https://github.com/apache/iceberg/pull/12089) [#12022](https://github.com/apache/iceberg/pull/12022)

### Snapshot expiration metadata cleanup

(1.10.0) The public Java `ExpireSnapshots` API exposes `cleanExpiredMetadata` so callers can control cleanup of unused metadata during snapshot expiration. [#13509](https://github.com/apache/iceberg/pull/13509)

### Snapshot expiration cleanup in Spark and Flink

(apache-iceberg-1.10.0-github-releases) Spark's `expire_snapshots` procedure accepts `clean_expired_metadata` and inherits the Java default when omitted. Flink snapshot expiration exposes the same control, and Iceberg can clean unused metadata even when no snapshot expires. [#13516](https://github.com/apache/iceberg/pull/13516) [#13553](https://github.com/apache/iceberg/pull/13553) [#13731](https://github.com/apache/iceberg/pull/13731) [#13569](https://github.com/apache/iceberg/pull/13569) [#13729](https://github.com/apache/iceberg/pull/13729) [#13322](https://github.com/apache/iceberg/pull/13322)

```sql
CALL prod.system.expire_snapshots(table => 'db.events', clean_expired_metadata => true);
```

### Snapshot expiration cleanup modes

(1.11.0) Java callers can select a `cleanupMode` when expiring snapshots. Spark snapshot expiration supports setting the cleanup level to `None`. [#14287](https://github.com/apache/iceberg/pull/14287) [#14695](https://github.com/apache/iceberg/pull/14695)

### Snapshot loading after commit

(apache-iceberg-1.10.2-github-releases) Iceberg loads the snapshot after the commit completes, keeping already-committed files out of failed-commit cleanup if snapshot loading fails. [#15650](https://github.com/apache/iceberg/pull/15650)

### Strict cleanup after commit failures

(official-releases) Iceberg 1.4.0 enables strict metadata cleanup by default. In 1.6.0, Spark writes and actions clean up files after failures only when the failure is classified as safe to clean up. [#8397](https://github.com/apache/iceberg/pull/8397) [#8599](https://github.com/apache/iceberg/pull/8599) [#10373](https://github.com/apache/iceberg/pull/10373)

### Orphan-file count in Java action results

(apache-iceberg-1.11.0-github-releases) Read `orphanFilesCount` from `DeleteOrphanFiles.Result` when the caller needs the count without enumerating the returned paths. [#14886](https://github.com/apache/iceberg/pull/14886)

### REST partition-spec removal

(official-releases) Iceberg 1.7.0 adds `RemovePartitionSpecsUpdate` to the REST update model so a table commit can express removal of partition specs. [#10846](https://github.com/apache/iceberg/pull/10846)

### C++: Snapshot management

(cpp-0.3.0) C++ applications can use the `SnapshotManager` API to manage table snapshots. [#542](https://github.com/apache/iceberg-cpp/pull/542)

### C++: Snapshot expiration cleanup

(cpp-0.3.0) C++ snapshot expiration supports both reachability-based and incremental file cleanup. [#592](https://github.com/apache/iceberg-cpp/pull/592) [#648](https://github.com/apache/iceberg-cpp/pull/648)

### Go: Snapshot expiration

(go-0.5.0) `ExpireSnapshots` handles missing parent snapshots and adds `AssertRefSnapshotID` commit requirements to guard against concurrent changes to snapshot references. [#671](https://github.com/apache/iceberg-go/pull/671) [#672](https://github.com/apache/iceberg-go/pull/672)

### PyIceberg: Snapshot rollback and selection

(python-0.11.0) PyIceberg can roll a table back to a snapshot by ID or to a point in time. It can also set the current snapshot directly. [#2878](https://github.com/apache/iceberg-python/pull/2878) [#2879](https://github.com/apache/iceberg-python/pull/2879) [#2871](https://github.com/apache/iceberg-python/pull/2871)

### Rust: Snapshot expiration

(rust-0.10.0) `ExpireSnapshotsAction` expires snapshots according to the table's `history.expire.*` properties and removes the associated statistics-file metadata. [#2591](https://github.com/apache/iceberg-rust/pull/2591) [#2664](https://github.com/apache/iceberg-rust/pull/2664) [#2667](https://github.com/apache/iceberg-rust/pull/2667)

## Partition statistics and rewrite planning

### Partition-statistics I/O

(1.9.0) Iceberg core provides a reader and writer for partition-statistics files.

### Partition-statistics API changes

(apache-iceberg-1.9.0-github-releases) Pass a snapshot ID when computing partition statistics. Consumers of `PartitionStats` must allow `totalRecordCount` to be absent. [#12464](https://github.com/apache/iceberg/pull/12464) [#12226](https://github.com/apache/iceberg/pull/12226)

### Partition-statistics maintenance

(1.10.0) Core can refresh partition statistics incrementally, includes deletion vectors in the calculation, and writes spec-compliant field IDs. Spark adds an action and stored procedure for computing partition statistics. [#12629](https://github.com/apache/iceberg/pull/12629) [#13425](https://github.com/apache/iceberg/pull/13425) [#13329](https://github.com/apache/iceberg/pull/13329) [#12450](https://github.com/apache/iceberg/pull/12450) [#13480](https://github.com/apache/iceberg/pull/13480)

### Partition-statistics scans, projection, and filtering

(1.11.0) Java applications can read partition statistics through a scan API. [#14640](https://github.com/apache/iceberg/pull/14640)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Java partition-statistics scans support `project()` to select columns and `filter()` to restrict the statistics returned. Core and ORC remove their deprecated partition-statistics read functionality. [#16569](https://github.com/apache/iceberg/pull/16569) [#16582](https://github.com/apache/iceberg/pull/16582) [#14998](https://github.com/apache/iceberg/pull/14998)

### Partition statistics in REST commits

(1.11.0-guides) Use `SetPartitionStatisticsUpdate` and `RemovePartitionStatisticsUpdate` as members of the `TableUpdate` union to manage partition statistics through normal REST commits. [#14957](https://github.com/apache/iceberg/pull/14957)

### File-rewrite planning interfaces

(1.9.0) The file-rewrite interfaces separate planning from execution and provide `FileRewritePlanner` as a planner implementation.

### Deletion vectors during rewrites

(1.10.0) Format-v3 writers must account for deletion vectors when removing the data files they reference. Iceberg's data-file rewrites carry forward the vectors that are still needed and remove dangling vectors. [#13042](https://github.com/apache/iceberg/pull/13042) [#13245](https://github.com/apache/iceberg/pull/13245/)

### File and manifest rewrite controls

(1.10.0) Data-file rewrites can cap the number of files selected. Spark's manifest rewrite accepts a custom partition order. [#12824](https://github.com/apache/iceberg/pull/12824) [#12840](https://github.com/apache/iceberg/pull/12840)

### C++: Partition statistics updates

(cpp-0.3.0) C++ table updates can commit partition statistics. [#538](https://github.com/apache/iceberg-cpp/pull/538)

### Go: Data-file compaction

(go-0.6.0) Use `Analyze` to plan a dry run and `RewriteDataFiles` to compact data files with the bin-pack strategy. The rewrite drops dangling equality deletes. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#table-maintenance-and-compaction)

### Go: CLI maintenance

(go-0.6.0) Use `expire-snapshots`, `clean-orphan-files`, and `partition-stats` for table maintenance. Use `compact analyze` to preview a compaction plan and `compact run` to execute compaction. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#expanded-cli)

### Go: CLI table management

(go-0.6.0) Use `branch create` or `tag create` to create snapshot references, `upgrade` to change the table format version, and `rollback` to restore a snapshot. Use `snapshots`, `refs`, and `info` to inspect table state. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#expanded-cli)

## Metrics, content statistics, and reporting

### Distinct-count metadata deprecation

(apache-iceberg-1.9.0-github-releases) The `data_file.distinct_counts` field is deprecated in format v3. [#12182](https://github.com/apache/iceberg/pull/12182)

### Original types in metrics bounds

(1.10.0) Lower and upper metrics bounds preserve their original types. Consumers of the metrics should account for those types when interpreting bounds across schema changes. [#13695](https://github.com/apache/iceberg/pull/13695)

### Manifest-rewrite and snapshot reporting

(1.9.0) Manifest rewrites publish an update event and commit metrics. `SnapshotManager` supports a `MetricsReporter`.

### Content statistics, visibility, and format-v4 representation

(1.11.0-guides) The Java Content Stats API represents file-level statistics such as minimum and maximum values and null counts for query planning. [#13933](https://github.com/apache/iceberg/pull/13933)

(apache-iceberg-1.11.0-github-releases) The content-statistics classes are package-private in `iceberg-core`. [#15971](https://github.com/apache/iceberg/pull/15971)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Format-v4 manifests store content statistics, which Java also exposes through the older statistics maps. Geospatial statistics can carry `avg_value_size_in_bytes`, and REST JSON preserves the average value sizes. [#14234](https://github.com/apache/iceberg/pull/14234) [#18109](https://github.com/apache/iceberg/pull/18109) [#17322](https://github.com/apache/iceberg/pull/17322) [#17313](https://github.com/apache/iceberg/pull/17313) [#17855](https://github.com/apache/iceberg/pull/17855)

### C++: Metrics reporting

(cpp-0.3.0) C++ applications can load metrics reporters and serialize reports as JSON. [#589](https://github.com/apache/iceberg-cpp/pull/589)

### C++: Avro and Parquet writer metrics

(cpp-0.3.0) C++ Avro and Parquet writers expose metrics for the files they write. [#604](https://github.com/apache/iceberg-cpp/pull/604) [#651](https://github.com/apache/iceberg-cpp/pull/651)

### Go: Puffin statistics files

(go-0.5.0) Go applications can read and write Puffin files for table statistics such as distinct-value sketches. [#676](https://github.com/apache/iceberg-go/pull/676)

### Go: Statistics metadata updates

(go-0.6.0) Use `SetStatistics` and `RemoveStatistics` to update table statistics metadata. Use `SetPartitionStatisticsUpdate` and `RemovePartitionStatisticsUpdate` for partition statistics. [#902](https://github.com/apache/iceberg-go/pull/902) [#1018](https://github.com/apache/iceberg-go/pull/1018)

### Hive statistics gathering

(official-releases) In Iceberg 1.6.0, setting `iceberg.hive.keep.stats=false` also turns off Hive statistics gathering. [#10148](https://github.com/apache/iceberg/pull/10148)

### Default column-metrics limit

(official-releases) Iceberg 0.14.0 limits default metrics collection to the first 32 columns. Iceberg 1.0.0 raises the limit to 100. [#3959](https://github.com/apache/iceberg/pull/3959) [#5215](https://github.com/apache/iceberg/pull/5215) [#5933](https://github.com/apache/iceberg/pull/5933)

### Rust: Scan I/O metrics

(rust-0.10.0) `ArrowReader` exposes the number of bytes read during scans. [#2349](https://github.com/apache/iceberg-rust/pull/2349)

### Rust: Snapshot summary metrics

(rust-0.10.0) Computed metrics take precedence over user-supplied snapshot properties. When a previous total is missing or unparsable, the new snapshot summary omits that total. [#2589](https://github.com/apache/iceberg-rust/pull/2589) [#2726](https://github.com/apache/iceberg-rust/pull/2726)
