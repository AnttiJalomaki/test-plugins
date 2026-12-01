# Maintenance, statistics, and I/O

## Snapshot maintenance and commit cleanup

### Snapshot expiration and metadata cleanup

(1.8.0) Snapshot expiration can remove unused partition specs from table metadata.

(1.10.0) The public Java `ExpireSnapshots` API exposes `cleanExpiredMetadata` so callers can control cleanup of unused metadata during snapshot expiration. [#13509](https://github.com/apache/iceberg/pull/13509)

(apache-iceberg-1.10.0-github-releases) Spark's `expire_snapshots` procedure accepts `clean_expired_metadata` and inherits the Java default when omitted. Flink snapshot expiration exposes the same control, and Iceberg can clean unused metadata even when no snapshot expires. [#13516](https://github.com/apache/iceberg/pull/13516) [#13553](https://github.com/apache/iceberg/pull/13553) [#13731](https://github.com/apache/iceberg/pull/13731) [#13569](https://github.com/apache/iceberg/pull/13569) [#13729](https://github.com/apache/iceberg/pull/13729) [#13322](https://github.com/apache/iceberg/pull/13322)

```sql
CALL prod.system.expire_snapshots(table => 'db.events', clean_expired_metadata => true);
```

(1.11.0) Java callers can select a `cleanupMode` when expiring snapshots. Spark snapshot expiration supports setting the cleanup level to `None`. [#14287](https://github.com/apache/iceberg/pull/14287) [#14695](https://github.com/apache/iceberg/pull/14695)

### Go: Snapshot expiration

(go-0.5.0) `ExpireSnapshots` handles missing parent snapshots and adds `AssertRefSnapshotID` commit requirements to guard against concurrent changes to snapshot references. [#671](https://github.com/apache/iceberg-go/pull/671) [#672](https://github.com/apache/iceberg-go/pull/672)

### Rust: Snapshot expiration

(rust-0.10.0) `ExpireSnapshotsAction` expires snapshots according to the table's `history.expire.*` properties and removes the associated statistics-file metadata. [#2591](https://github.com/apache/iceberg-rust/pull/2591) [#2664](https://github.com/apache/iceberg-rust/pull/2664) [#2667](https://github.com/apache/iceberg-rust/pull/2667)

### C++: Snapshot expiration cleanup

(cpp-0.3.0) C++ snapshot expiration supports both reachability-based and incremental file cleanup. [#592](https://github.com/apache/iceberg-cpp/pull/592) [#648](https://github.com/apache/iceberg-cpp/pull/648)

### C++: Snapshot management

(cpp-0.3.0) C++ applications can use the `SnapshotManager` API to manage table snapshots. [#542](https://github.com/apache/iceberg-cpp/pull/542)

### PyIceberg: Snapshot rollback and selection

(python-0.11.0) PyIceberg can roll a table back to a snapshot by ID or to a point in time. It can also set the current snapshot directly. [#2878](https://github.com/apache/iceberg-python/pull/2878) [#2879](https://github.com/apache/iceberg-python/pull/2879) [#2871](https://github.com/apache/iceberg-python/pull/2871)

### Go: CLI table management

(go-0.6.0) Use `branch create` or `tag create` to create snapshot references, `upgrade` to change the table format version, and `rollback` to restore a snapshot. Use `snapshots`, `refs`, and `info` to inspect table state. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#expanded-cli)

### Commit validation, retries, and file cleanup

(1.11.0) A sequence-number conflict from a concurrent commit is eligible for commit retry. [#15126](https://github.com/apache/iceberg/pull/15126)

(apache-iceberg-1.10.2-github-releases) Iceberg loads the snapshot after the commit completes, keeping already-committed files out of failed-commit cleanup if snapshot loading fails. [#15650](https://github.com/apache/iceberg/pull/15650)

(official-releases) Iceberg 1.4.0 enables strict metadata cleanup by default. In 1.6.0, Spark writes and actions clean up files after failures only when the failure is classified as safe to clean up. [#8397](https://github.com/apache/iceberg/pull/8397) [#8599](https://github.com/apache/iceberg/pull/8599) [#10373](https://github.com/apache/iceberg/pull/10373)

(cpp-0.3.0) The C++ transaction API supports retrying commits. [#626](https://github.com/apache/iceberg-cpp/pull/626)

(go-0.6.0) Go can retry commit conflicts by refreshing table state and replaying the commit. Concurrent-write errors wrap `ErrCommitFailed`, so callers can identify them with `errors.Is`. [#912](https://github.com/apache/iceberg-go/pull/912) [#945](https://github.com/apache/iceberg-go/pull/945) [#944](https://github.com/apache/iceberg-go/pull/944)

### Orphan-file count in Java action results

(apache-iceberg-1.11.0-github-releases) Read `orphanFilesCount` from `DeleteOrphanFiles.Result` when the caller needs the count without enumerating the returned paths. [#14886](https://github.com/apache/iceberg/pull/14886)

### File recovery in Java

(official-releases) For file recovery in Iceberg 1.7.0, check whether the table's `FileIO` implements `SupportsRecoveryOperations`. `S3FileIO` implements this optional interface. [#10711](https://github.com/apache/iceberg/pull/10711) [#10721](https://github.com/apache/iceberg/pull/10721)

## Rewrite planning and data-file maintenance

### File-rewrite planning interfaces

(1.9.0) The file-rewrite interfaces separate planning from execution and provide `FileRewritePlanner` as a planner implementation.

### Deletion vectors during rewrites

(1.10.0) Format-v3 writers must account for deletion vectors when removing the data files they reference. Iceberg's data-file rewrites carry forward the vectors that are still needed and remove dangling vectors. [#13042](https://github.com/apache/iceberg/pull/13042) [#13245](https://github.com/apache/iceberg/pull/13245/)

### File and manifest rewrite controls

(1.10.0) Data-file rewrites can cap the number of files selected. Spark's manifest rewrite accepts a custom partition order. [#12824](https://github.com/apache/iceberg/pull/12824) [#12840](https://github.com/apache/iceberg/pull/12840)

### Go: Data-file compaction

(go-0.6.0) Use `Analyze` to plan a dry run and `RewriteDataFiles` to compact data files with the bin-pack strategy. The rewrite drops dangling equality deletes. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#table-maintenance-and-compaction)

### Go: Snapshot rewrite builder

(go-0.6.0) Use `RewriteFiles` to build a snapshot operation that replaces existing files. [#1033](https://github.com/apache/iceberg-go/pull/1033)

### Go: CLI maintenance

(go-0.6.0) Use `expire-snapshots`, `clean-orphan-files`, and `partition-stats` for table maintenance. Use `compact analyze` to preview a compaction plan and `compact run` to execute compaction. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#expanded-cli)

### PyIceberg: Registering files with field IDs

(python-0.11.0) PyIceberg relaxes the field-ID check in `add_files`, so it can register some existing Parquet files with embedded field IDs. [#2662](https://github.com/apache/iceberg-python/pull/2662)

## Partition, content, and writer statistics

### Partition statistics I/O, maintenance, and scans

(1.9.0) Iceberg core provides a reader and writer for partition-statistics files.

(apache-iceberg-1.9.0-github-releases) Pass a snapshot ID when computing partition statistics. Consumers of `PartitionStats` must allow `totalRecordCount` to be absent. [#12464](https://github.com/apache/iceberg/pull/12464) [#12226](https://github.com/apache/iceberg/pull/12226)

(1.10.0) Core can refresh partition statistics incrementally, includes deletion vectors in the calculation, and writes spec-compliant field IDs. Spark adds an action and stored procedure for computing partition statistics. [#12629](https://github.com/apache/iceberg/pull/12629) [#13425](https://github.com/apache/iceberg/pull/13425) [#13329](https://github.com/apache/iceberg/pull/13329) [#12450](https://github.com/apache/iceberg/pull/12450) [#13480](https://github.com/apache/iceberg/pull/13480)

(1.11.0) Java applications can read partition statistics through a scan API. [#14640](https://github.com/apache/iceberg/pull/14640)

(2026-09-apache-iceberg-release-notes) Java partition-statistics scans support `project()` to select columns and `filter()` to restrict the statistics returned. Core and ORC remove their deprecated partition-statistics read functionality. [#16569](https://github.com/apache/iceberg/pull/16569) [#16582](https://github.com/apache/iceberg/pull/16582) [#14998](https://github.com/apache/iceberg/pull/14998)

### Content statistics representation and visibility

(1.11.0-guides) The Java Content Stats API represents file-level statistics such as minimum and maximum values and null counts for query planning. [#13933](https://github.com/apache/iceberg/pull/13933)

(apache-iceberg-1.11.0-github-releases) The content-statistics classes are package-private in `iceberg-core`. [#15971](https://github.com/apache/iceberg/pull/15971)

(2026-09-apache-iceberg-release-notes) Format-v4 manifests store content statistics, which Java also exposes through the older statistics maps. Geospatial statistics can carry `avg_value_size_in_bytes`, and REST JSON preserves the average value sizes. [#14234](https://github.com/apache/iceberg/pull/14234) [#18109](https://github.com/apache/iceberg/pull/18109) [#17322](https://github.com/apache/iceberg/pull/17322) [#17313](https://github.com/apache/iceberg/pull/17313) [#17855](https://github.com/apache/iceberg/pull/17855)

### Distinct-count metadata deprecation

(apache-iceberg-1.9.0-github-releases) The `data_file.distinct_counts` field is deprecated in format v3. [#12182](https://github.com/apache/iceberg/pull/12182)

### Original types in metrics bounds

(1.10.0) Lower and upper metrics bounds preserve their original types. Consumers of the metrics should account for those types when interpreting bounds across schema changes. [#13695](https://github.com/apache/iceberg/pull/13695)

### Per-column Parquet statistics

(1.10.0) A table-property prefix enables Parquet statistics for individual columns. [#12770](https://github.com/apache/iceberg/pull/12770)

### Name mapping in Parquet footer metrics

(apache-iceberg-1.10.1-github-releases) `ParquetUtil.footerMetrics` preserves the supplied `NameMapping` when collecting metrics for Parquet files that need name-to-field-ID resolution. [#14617](https://github.com/apache/iceberg/pull/14617)

### Default column-metrics limit

(official-releases) Iceberg 0.14.0 limits default metrics collection to the first 32 columns. Iceberg 1.0.0 raises the limit to 100. [#3959](https://github.com/apache/iceberg/pull/3959) [#5215](https://github.com/apache/iceberg/pull/5215) [#5933](https://github.com/apache/iceberg/pull/5933)

### C++: Partition statistics updates

(cpp-0.3.0) C++ table updates can commit partition statistics. [#538](https://github.com/apache/iceberg-cpp/pull/538)

### Go: Statistics metadata updates

(go-0.6.0) Use `SetStatistics` and `RemoveStatistics` to update table statistics metadata. Use `SetPartitionStatisticsUpdate` and `RemovePartitionStatisticsUpdate` for partition statistics. [#902](https://github.com/apache/iceberg-go/pull/902) [#1018](https://github.com/apache/iceberg-go/pull/1018)

### Go: Puffin statistics files

(go-0.5.0) Go applications can read and write Puffin files for table statistics such as distinct-value sketches. [#676](https://github.com/apache/iceberg-go/pull/676)

### C++: Puffin file I/O

(cpp-0.3.0) C++ applications can read and write Puffin files. [#624](https://github.com/apache/iceberg-cpp/pull/624)

### C++: Avro and Parquet writer metrics

(cpp-0.3.0) C++ Avro and Parquet writers expose metrics for the files they write. [#604](https://github.com/apache/iceberg-cpp/pull/604) [#651](https://github.com/apache/iceberg-cpp/pull/651)

### Manifest-rewrite and snapshot reporting

(1.9.0) Manifest rewrites publish an update event and commit metrics. `SnapshotManager` supports a `MetricsReporter`.

### C++: Metrics reporting

(cpp-0.3.0) C++ applications can load metrics reporters and serialize reports as JSON. [#589](https://github.com/apache/iceberg-cpp/pull/589)

### Rust: Scan I/O metrics

(rust-0.10.0) `ArrowReader` exposes the number of bytes read during scans. [#2349](https://github.com/apache/iceberg-rust/pull/2349)

### Rust: Snapshot summary metrics

(rust-0.10.0) Computed metrics take precedence over user-supplied snapshot properties. When a previous total is missing or unparsable, the new snapshot summary omits that total. [#2589](https://github.com/apache/iceberg-rust/pull/2589) [#2726](https://github.com/apache/iceberg-rust/pull/2726)

## Java file-format models and scan I/O

### File Format API models and builders

(1.11.0) The Java File Format API defines file-format interfaces and includes `ArrowFormatModel`, `ParquetFormatModel`, and `ORCFormatModel` implementations. [#12774](https://github.com/apache/iceberg/pull/12774) [#15258](https://github.com/apache/iceberg/pull/15258) [#15253](https://github.com/apache/iceberg/pull/15253) [#15255](https://github.com/apache/iceberg/pull/15255)

(1.11.0-guides) Register a custom `FormatModel` with `FormatModelRegistry`. Engines request builders using the file format, the engine's data class, and an Iceberg input or output file.

```java
FormatModelRegistry.register(model);
FormatModelRegistry.readBuilder(fileFormat, recordClass, inputFile);
FormatModelRegistry.dataWriteBuilder(fileFormat, recordClass, outputFile);
FormatModelRegistry.equalityDeleteWriteBuilder(fileFormat, recordClass, outputFile);
FormatModelRegistry.positionDeleteWriteBuilder(fileFormat, recordClass, outputFile);
```

### FileIO on Java scans

(1.11.0-guides) The Java `Scan` API exposes its `FileIO`, so code consuming scan tasks can use the scan's I/O configuration to open their files. [#15561](https://github.com/apache/iceberg/pull/15561)

### File discovery executor

(apache-iceberg-1.10.0-github-releases) Use `FindFiles.in(table).planWith(executor)` to supply an executor for file discovery. [#13836](https://github.com/apache/iceberg/pull/13836)

### Metadata scans after dropping a partition source column

(apache-iceberg-1.11.0-github-releases) Metadata table scans work when the source column of a partition field has been dropped from the table schema. [#14089](https://github.com/apache/iceberg/pull/14089)

### Custom location providers in actions

(apache-iceberg-1.10.1-github-releases) `SerializableTable` and Iceberg actions honor a table's custom location provider when resolving storage paths. [#14280](https://github.com/apache/iceberg/pull/14280)

### Trailing slashes in absolute paths

(1.8.1) Iceberg preserves a trailing slash in an absolute path. [#12390](https://github.com/apache/iceberg/pull/12390)

## Parquet, Avro, ORC, and metadata codecs

### Arrow and Parquet compatibility

(1.10.0) The Arrow Parquet reader gains support for v2 pages, `DELTA_BINARY_PACKED` encoding, and nanosecond timestamps. Parquet uses the Variant logical annotation introduced in Parquet 1.16.0. [#13290](https://github.com/apache/iceberg/pull/13290) [#13391](https://github.com/apache/iceberg/pull/13391) [#13562](https://github.com/apache/iceberg/pull/13562) [#13941](https://github.com/apache/iceberg/pull/13941)

### Avro millisecond timestamps

(1.11.0) The Avro reader supports files that declare the `timestamp-millis` logical type. [#14401](https://github.com/apache/iceberg/pull/14401)

### Vectorized Parquet encodings

(1.11.0) The vectorized reader handles Parquet columns encoded with `DELTA_LENGTH_BYTE_ARRAY`, `DELTA_BYTE_ARRAY`, or `BYTE_STREAM_SPLIT`. [#15362](https://github.com/apache/iceberg/pull/15362) [#15373](https://github.com/apache/iceberg/pull/15373)

### Parquet page version

(1.11.0) Use the `write.parquet.page-version` table property to select the Parquet data page version for new writes. [#15700](https://github.com/apache/iceberg/pull/15700)

### ORC row-lineage reads

(1.11.0) The ORC reader supports projecting the `_row_id` and `_last_updated_sequence_number` metadata columns. [#15776](https://github.com/apache/iceberg/pull/15776)

### Parquet bloom filter cardinality

(apache-iceberg-1.11.0-github-releases) A Parquet table property lets writers supply the expected number of distinct values for bloom filter sizing. [#14244](https://github.com/apache/iceberg/pull/14244)

### Parquet dictionary encoding and bloom filters

(2026-09-apache-iceberg-release-notes) Parquet dictionary encoding can be configured per column. Parquet bloom filters also support adaptive sizing. [#16713](https://github.com/apache/iceberg/pull/16713) [#16363](https://github.com/apache/iceberg/pull/16363)

### Avro manifest compression

(apache-iceberg-1.11.0-github-releases) Avro compression settings also apply to manifest files written for the table. [#15652](https://github.com/apache/iceberg/pull/15652)

### Default Parquet compression

(official-releases) Iceberg 1.4.0 defaults to `zstd` for Parquet in newly created tables. [#8593](https://github.com/apache/iceberg/pull/8593)

### Batch size for vectorized ORC reads

(official-releases) Starting in Iceberg 0.13.0, set the ORC vectorized reader's batch size with `read.orc.vectorization.batch-size`. [#3133](https://github.com/apache/iceberg/pull/3133)

### C++: Avro and Parquet file I/O

(cpp-0.2.0) Both formats have configurable C++ readers and writers. The Avro reader and writer support files with multiple blocks. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#performance-and-io)

### Go: Integer-backed Parquet decimals

(go-0.5.0) The Go Parquet reader supports decimal columns stored with the `INT32` or `INT64` physical type. [#686](https://github.com/apache/iceberg-go/pull/686)

### Go: Parquet bloom filters

(go-0.6.0) The Go Parquet writer honors bloom-filter table properties, and scans can use those filters to prune Parquet row groups. [#878](https://github.com/apache/iceberg-go/pull/878) [#891](https://github.com/apache/iceberg-go/pull/891)

### PyIceberg: ORC table scans

(python-0.11.0) PyIceberg's PyArrow I/O layer can read ORC data files in Iceberg tables. [#2432](https://github.com/apache/iceberg-python/pull/2432)

### Rust: Fixed-length binary reads

(rust-0.10.0) The Rust reader supports fixed-length binary columns (`FixedBinary(N)`). [#2348](https://github.com/apache/iceberg-rust/pull/2348)

### Rust: Snappy-compressed Avro reads

(rust-0.10.0) The Rust library can read Avro files compressed with Snappy. [#2573](https://github.com/apache/iceberg-rust/pull/2573)

### Rust: Content-defined Parquet chunking

(rust-0.10.0) The Rust Parquet writer now honors the table's content-defined chunking properties. [#2375](https://github.com/apache/iceberg-rust/pull/2375) [#2561](https://github.com/apache/iceberg-rust/pull/2561)

### Rust: Compressed table metadata reads

(rust-0.8.0) Rust clients can load tables with compressed table metadata. [#1802](https://github.com/apache/iceberg-rust/pull/1802)

### Go: Gzip table metadata

(go-0.5.0) The Go library can read and write gzip-compressed table metadata JSON. [#610](https://github.com/apache/iceberg-go/pull/610) [#612](https://github.com/apache/iceberg-go/pull/612)

### Go: Zstandard metadata compression

(go-0.6.0) Go supports `zstd` as a table metadata compression codec. [#1020](https://github.com/apache/iceberg-go/pull/1020)

## Rust and DataFusion reads and writes

### Rust: DataFusion inserts into partitioned tables

(rust-0.8.0) DataFusion can execute `INSERT INTO` against a partitioned Iceberg table. Supply rows in the target schema and let the integration project the partition values and repartition the input. [#1827](https://github.com/apache/iceberg-rust/pull/1827) [#1602](https://github.com/apache/iceberg-rust/pull/1602) [#1620](https://github.com/apache/iceberg-rust/pull/1620)

```sql
INSERT INTO partitioned_events SELECT * FROM incoming_events;
```

### Rust: DataFusion overwrite and replace inserts

(rust-0.10.0) DataFusion rejects overwrite and replace inserts against Iceberg tables. Earlier versions silently treated them as appends. [#2714](https://github.com/apache/iceberg-rust/pull/2714)

### Rust: Empty DataFusion inserts

(rust-0.10.0) An `INSERT` that produces zero rows now returns a single result row with an inserted-row count of `0`. [#2712](https://github.com/apache/iceberg-rust/pull/2712)

### Rust: DataFusion limit pushdown in EXPLAIN

(rust-0.10.0) Check the `IcebergTableScan` node in DataFusion's `EXPLAIN` output to see whether a row limit was pushed into the scan. [#2360](https://github.com/apache/iceberg-rust/pull/2360)

### Rust: DataFusion IsNaN pushdown

(rust-0.10.0) DataFusion can push `IsNaN` predicates into Iceberg table scans. [#2592](https://github.com/apache/iceberg-rust/pull/2592)

### Rust: Mixed deletes in Rust scans

(rust-0.8.0) A `FileScanTask` can apply both position and equality deletes to the same data file. Equality-delete processing supports binary keys and case-sensitive matching. [#1778](https://github.com/apache/iceberg-rust/pull/1778) [#1848](https://github.com/apache/iceberg-rust/pull/1848) [#1930](https://github.com/apache/iceberg-rust/pull/1930)

### Rust Parquet field-ID resolution

(rust-0.8.0) The Rust reader can project columns by position when Parquet files lack Iceberg field IDs, which lets it read those files in migrated tables. [#1777](https://github.com/apache/iceberg-rust/pull/1777)

(rust-0.10.0) For Parquet files without embedded field IDs, projection and predicate pushdown now use field IDs resolved through the table's name mapping. [#2612](https://github.com/apache/iceberg-rust/pull/2612)

### Rust: Partition specs in scan tasks and batch transforms

(rust-0.8.0) `FileScanTask` and `RecordBatchTransformer` support `PartitionSpec`, so callers building a read pipeline can carry the file’s partition spec through to batch transformation. [#1821](https://github.com/apache/iceberg-rust/pull/1821)

### Rust: Source file metadata column

(rust-0.8.0) Project the `_file` metadata column in a Rust scan to identify the source file for each row. [#1824](https://github.com/apache/iceberg-rust/pull/1824)

### Rust: Clustered and fanout writers

(rust-0.8.0) Rust adds clustered writers for inputs grouped by partition and `FanoutWriter` for inputs that can revisit partitions. [#1735](https://github.com/apache/iceberg-rust/pull/1735)

### Rust: Reusable writer builders

(rust-0.8.0) Writer builds borrow the builder, so the same builder can create multiple writers. [#1889](https://github.com/apache/iceberg-rust/pull/1889)

## C++ scans, projections, and delete readers

### C++ delete-aware file scan tasks

(cpp-0.2.0) C++ table scans can apply Iceberg format-v2 deletes and read metadata columns. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-scan-and-data-access)

(cpp-0.3.0) Use the merge-on-read file scan task reader to apply delete filters when reading a task. `DeleteLoader` loads both format-v2 position and equality delete files. [#657](https://github.com/apache/iceberg-cpp/pull/657) [#650](https://github.com/apache/iceberg-cpp/pull/650) [#610](https://github.com/apache/iceberg-cpp/pull/610)

### C++: Manifest projection and filtering

(cpp-0.2.0) Use `ManifestReader` with a projection to read selected fields and a filter to narrow the manifest entries returned. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-scan-and-data-access)

### C++: Arrow C Stream for file scan tasks

(cpp-0.2.0) The C++ file scan task reader exposes batches through the Arrow C Stream interface, so a consumer can read task output through that interface. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-scan-and-data-access)

### C++: Predicate evaluation and projection

(cpp-0.2.0) C++ provides inclusive and strict metrics evaluators for identifying files that may match a predicate or whose rows all match it. It also provides manifest, residual, and projection evaluators for scan planning. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#expression-system)

### C++: Incremental scans

(cpp-0.3.0) Use an incremental append scan to plan newly appended data between snapshots. Use an incremental changelog scan to plan table changes over that range. [#559](https://github.com/apache/iceberg-cpp/pull/559) [#590](https://github.com/apache/iceberg-cpp/pull/590) [#611](https://github.com/apache/iceberg-cpp/pull/611)

### C++: Scan column selection

(cpp-0.3.0) Select the required columns when planning a C++ table scan to limit the scan's projection. [#550](https://github.com/apache/iceberg-cpp/pull/550)

### C++: Manifest-group file filtering

(cpp-0.3.0) Apply a file filter to `ManifestGroup` to narrow the files included in a C++ scan plan. [#664](https://github.com/apache/iceberg-cpp/pull/664)

## Go scans and cross-language FileIO interfaces

### Go: Equality-delete scans and partitioned tables

(go-0.6.0) The Go scanner now applies equality deletes. Equality-delete reads and writes also support partitioned tables. [#809](https://github.com/apache/iceberg-go/pull/809) [#818](https://github.com/apache/iceberg-go/pull/818) [#823](https://github.com/apache/iceberg-go/pull/823)

### Go: FileIO listing and bulk removal

(go-0.6.0) Custom FileIO implementations can expose directory listing through `ListableIO`, which replaces reflection-based directory walking. Implement `BulkRemovableIO` to expose bulk deletion. [#917](https://github.com/apache/iceberg-go/pull/917) [#916](https://github.com/apache/iceberg-go/pull/916)

### C++: FileIO interfaces

(cpp-0.3.0) C++ `FileIO` exposes `InputFile` and `OutputFile` interfaces and supports deleting multiple files in a bulk operation. [#641](https://github.com/apache/iceberg-cpp/pull/641) [#659](https://github.com/apache/iceberg-cpp/pull/659)

### Rust: Batch deletes in storage

(rust-0.10.0) `Storage::delete_stream` supports deleting batches of paths through a storage backend. [#2216](https://github.com/apache/iceberg-rust/pull/2216)

### C++: Partition paths

(cpp-0.2.0) C++ provides a location provider and partition-path generation for deriving storage paths from partition values. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#catalog-and-metadata)
