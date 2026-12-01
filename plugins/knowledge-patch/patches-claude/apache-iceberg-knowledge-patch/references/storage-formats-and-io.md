# Storage Formats and File I/O

## File I/O interfaces, storage paths, and recovery

### ADLSFileIO WASB path compatibility

(1.8.0) `ADLSFileIO` accepts `wasb://` paths.

(apache-iceberg-1.7.2-github-releases) Iceberg 1.7.2 reverts support for `wasb://` paths in `ADLSFileIO`.

### File discovery executor

(apache-iceberg-1.10.0-github-releases) Use `FindFiles.in(table).planWith(executor)` to supply an executor for file discovery. [#13836](https://github.com/apache/iceberg/pull/13836)

### Custom location providers in actions

(apache-iceberg-1.10.1-github-releases) `SerializableTable` and Iceberg actions honor a table's custom location provider when resolving storage paths. [#14280](https://github.com/apache/iceberg/pull/14280)

### File Format API and model registration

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

### Non-vectorized reader batch size

(apache-iceberg-1.11.0-github-releases) Setting `recordsPerBatch` on a non-vectorized file reader now raises an exception. [#15701](https://github.com/apache/iceberg/pull/15701)

### Missing cloud input files

(apache-iceberg-1.11.0-github-releases) `GCSFileIO` and `ADLSFileIO` report missing input files as Iceberg `NotFoundException`. [#15734](https://github.com/apache/iceberg/pull/15734) [#15806](https://github.com/apache/iceberg/pull/15806)

### Trailing slashes in absolute paths

(1.8.1) Iceberg preserves a trailing slash in an absolute path. [#12390](https://github.com/apache/iceberg/pull/12390)

### C++: Partition paths

(cpp-0.2.0) C++ provides a location provider and partition-path generation for deriving storage paths from partition values. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#catalog-and-metadata)

### C++: S3 FileIO

(cpp-0.3.0) C++ applications can use the Arrow filesystem integration to access Iceberg files on S3 through `FileIO`. [#548](https://github.com/apache/iceberg-cpp/pull/548)

### C++: FileIO interfaces

(cpp-0.3.0) C++ `FileIO` exposes `InputFile` and `OutputFile` interfaces and supports deleting multiple files in a bulk operation. [#641](https://github.com/apache/iceberg-cpp/pull/641) [#659](https://github.com/apache/iceberg-cpp/pull/659)

### Go: Cloud FileIO registration

(go-0.5.0) Only local filesystem I/O is registered by default. To use S3, GCS, Azure Blob Storage, or in-memory blobs, add the blank import below. Call `gocloud.ParseAWSConfig` in place of `io.ParseAWSConfig`. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.5.0-release/#breaking-changes)

```go
import _ "github.com/apache/iceberg-go/io/gocloud"
```

### Go: FileIO listing and bulk removal

(go-0.6.0) Custom FileIO implementations can expose directory listing through `ListableIO`, which replaces reflection-based directory walking. Implement `BulkRemovableIO` to expose bulk deletion. [#917](https://github.com/apache/iceberg-go/pull/917) [#916](https://github.com/apache/iceberg-go/pull/916)

### Go: In-memory and object storage I/O

(go-0.6.0) Go adds a native in-memory filesystem and registers `oss://` for S3-compatible Object Storage Service locations. [#1025](https://github.com/apache/iceberg-go/pull/1025) [#1074](https://github.com/apache/iceberg-go/pull/1074)

### Go: S3 Table Bucket redirects

(go-0.6.0) Go resolves `PermanentRedirect` responses for S3 Table Buckets. [#975](https://github.com/apache/iceberg-go/pull/975)

### Go: Manifest entry iteration

(go-0.6.0) Migrate callers of `FetchEntries` to the new iterator-based API. [#985](https://github.com/apache/iceberg-go/pull/985)

### File recovery in Java

(official-releases) For file recovery in Iceberg 1.7.0, check whether the table's `FileIO` implements `SupportsRecoveryOperations`. `S3FileIO` implements this optional interface. [#10711](https://github.com/apache/iceberg/pull/10711) [#10721](https://github.com/apache/iceberg/pull/10721)

### S3 directory bucket listing

(official-releases) Iceberg 1.7.0 supports listing files in S3 directory buckets. [#11021](https://github.com/apache/iceberg/pull/11021)

### Rust: Storage backends through FileIO

(rust-0.9.0) Implement the `Storage` trait to add a backend to `FileIO`, or use the built-in `LocalFsStorage` and `MemoryStorage` for local files and in-memory storage. To keep using OpenDAL, add the separate `iceberg-storage-opendal` crate. [#2061](https://github.com/apache/iceberg-rust/pull/2061) [#2116](https://github.com/apache/iceberg-rust/pull/2116) [#2094](https://github.com/apache/iceberg-rust/pull/2094) [#2097](https://github.com/apache/iceberg-rust/pull/2097) [#2207](https://github.com/apache/iceberg-rust/pull/2207)

### Rust: Hugging Face Hub storage

(rust-0.10.0) Use the Hugging Face Hub storage backend to access Iceberg tables hosted on Hugging Face datasets. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-rust-0.10.0-release/#new-storage-backend-huggingface-hub)

### Rust: Batch deletes in storage

(rust-0.10.0) `Storage::delete_stream` supports deleting batches of paths through a storage backend. [#2216](https://github.com/apache/iceberg-rust/pull/2216)

### Rust: OpenDAL backend resolution

(rust-0.10.0) OpenDAL's resolving storage selects the backend from each file path's scheme. [#2231](https://github.com/apache/iceberg-rust/pull/2231)

### Rust: OpenDAL request timeouts

(rust-0.10.0) OpenDAL applies a timeout to each attempt, so a stalled request can time out and be retried. [#2455](https://github.com/apache/iceberg-rust/pull/2455)

### Rust: S3 addressing default

(rust-0.10.0) The OpenDAL S3 backend now defaults to virtual-hosted-style addressing. [#2330](https://github.com/apache/iceberg-rust/pull/2330)

## Columnar and Avro types, encoding, and compression

### Default values in readers

(1.8.0) Iceberg's Parquet and Avro readers support field defaults when reading files that omit a column. Spark and Flink also support Parquet read defaults.

### Nanosecond timestamps and unknown fields

(1.9.0) The Parquet and ORC generic models support nanosecond timestamps and unknown fields. Flink supports `TIMESTAMP(9)` and unknown fields in Avro and Parquet, and field defaults in Avro.

### Arrow and Parquet compatibility

(1.10.0) The Arrow Parquet reader gains support for v2 pages, `DELTA_BINARY_PACKED` encoding, and nanosecond timestamps. Parquet uses the Variant logical annotation introduced in Parquet 1.16.0. [#13290](https://github.com/apache/iceberg/pull/13290) [#13391](https://github.com/apache/iceberg/pull/13391) [#13562](https://github.com/apache/iceberg/pull/13562) [#13941](https://github.com/apache/iceberg/pull/13941)

### Avro millisecond timestamps

(1.11.0) The Avro reader supports files that declare the `timestamp-millis` logical type. [#14401](https://github.com/apache/iceberg/pull/14401)

### Vectorized Parquet encodings

(1.11.0) The vectorized reader handles Parquet columns encoded with `DELTA_LENGTH_BYTE_ARRAY`, `DELTA_BYTE_ARRAY`, or `BYTE_STREAM_SPLIT`. [#15362](https://github.com/apache/iceberg/pull/15362) [#15373](https://github.com/apache/iceberg/pull/15373)

### Variant shredding and Spark Variant I/O

(1.11.0) Java writers can supply a Variant shredding function through `Parquet.DataWriteBuilder.variantShreddingFunc()`. [#14153](https://github.com/apache/iceberg/pull/14153) [#14297](https://github.com/apache/iceberg/pull/14297)

(1.11.0-guides; 1.11.0) The Spark integration can write shredded Variant values, including Spark 4.0. Spark's row-based Parquet readers support Variant access through `ArrayData.getVariant`. [#16241](https://github.com/apache/iceberg/pull/16241) [#14349](https://github.com/apache/iceberg/pull/14349)

### Parquet page version

(1.11.0) Use the `write.parquet.page-version` table property to select the Parquet data page version for new writes. [#15700](https://github.com/apache/iceberg/pull/15700)

### ORC row-lineage reads

(1.11.0) The ORC reader supports projecting the `_row_id` and `_last_updated_sequence_number` metadata columns. [#15776](https://github.com/apache/iceberg/pull/15776)

### Parquet bloom filter cardinality

(apache-iceberg-1.11.0-github-releases) A Parquet table property lets writers supply the expected number of distinct values for bloom filter sizing. [#14244](https://github.com/apache/iceberg/pull/14244)

### Avro manifest compression

(apache-iceberg-1.11.0-github-releases) Avro compression settings also apply to manifest files written for the table. [#15652](https://github.com/apache/iceberg/pull/15652)

### Default Parquet compression

(official-releases) Iceberg 1.4.0 defaults to `zstd` for Parquet in newly created tables. [#8593](https://github.com/apache/iceberg/pull/8593)

### Batch size for vectorized ORC reads

(official-releases) Starting in Iceberg 0.13.0, set the ORC vectorized reader's batch size with `read.orc.vectorization.batch-size`. [#3133](https://github.com/apache/iceberg/pull/3133)

### Geospatial file I/O

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Parquet reads and writes Iceberg geometry and geography as WKB with the corresponding Parquet logical types. Java also supports Avro reads and writes for both types. [#16765](https://github.com/apache/iceberg/pull/16765) [#16982](https://github.com/apache/iceberg/pull/16982) [#17119](https://github.com/apache/iceberg/pull/17119)

### Parquet dictionary encoding and bloom filters

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Parquet dictionary encoding can be configured per column. Parquet bloom filters also support adaptive sizing. [#16713](https://github.com/apache/iceberg/pull/16713) [#16363](https://github.com/apache/iceberg/pull/16363)

### C++: Avro and Parquet file I/O

(cpp-0.2.0) Both formats have configurable C++ readers and writers. The Avro reader and writer support files with multiple blocks. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#performance-and-io)

### C++: Puffin file I/O

(cpp-0.3.0) C++ applications can read and write Puffin files. [#624](https://github.com/apache/iceberg-cpp/pull/624)

### Go: Gzip table metadata

(go-0.5.0) The Go library can read and write gzip-compressed table metadata JSON. [#610](https://github.com/apache/iceberg-go/pull/610) [#612](https://github.com/apache/iceberg-go/pull/612)

### Go: Integer-backed Parquet decimals

(go-0.5.0) The Go Parquet reader supports decimal columns stored with the `INT32` or `INT64` physical type. [#686](https://github.com/apache/iceberg-go/pull/686)

### Go: Nanosecond timestamps in Parquet and Arrow

(go-0.6.0) Go supports format-v3 nanosecond timestamps in Parquet. Arrow nanosecond timestamps map to `TimestampNs` or `TimestampTzNs` according to whether the Arrow type has a time zone. [#819](https://github.com/apache/iceberg-go/pull/819) [#1081](https://github.com/apache/iceberg-go/pull/1081)

### Go: Parquet bloom filters

(go-0.6.0) The Go Parquet writer honors bloom-filter table properties, and scans can use those filters to prune Parquet row groups. [#878](https://github.com/apache/iceberg-go/pull/878) [#891](https://github.com/apache/iceberg-go/pull/891)

### Go: Zstandard metadata compression

(go-0.6.0) Go supports `zstd` as a table metadata compression codec. [#1020](https://github.com/apache/iceberg-go/pull/1020)

### Rust: Compressed table metadata reads

(rust-0.8.0) Rust clients can load tables with compressed table metadata. [#1802](https://github.com/apache/iceberg-rust/pull/1802)

### Rust: Content-defined Parquet chunking

(rust-0.10.0) The Rust Parquet writer now honors the table's content-defined chunking properties. [#2375](https://github.com/apache/iceberg-rust/pull/2375) [#2561](https://github.com/apache/iceberg-rust/pull/2561)

### Rust: Fixed-length binary reads

(rust-0.10.0) The Rust reader supports fixed-length binary columns (`FixedBinary(N)`). [#2348](https://github.com/apache/iceberg-rust/pull/2348)

### Rust: Snappy-compressed Avro reads

(rust-0.10.0) The Rust library can read Avro files compressed with Snappy. [#2573](https://github.com/apache/iceberg-rust/pull/2573)

### PyIceberg: ORC table scans

(python-0.11.0) PyIceberg's PyArrow I/O layer can read ORC data files in Iceberg tables. [#2432](https://github.com/apache/iceberg-python/pull/2432)

## Projection, filtering, deletes, and file registration

### Per-column Parquet statistics

(1.10.0) A table-property prefix enables Parquet statistics for individual columns. [#12770](https://github.com/apache/iceberg/pull/12770)

### Name mapping in Parquet footer metrics

(apache-iceberg-1.10.1-github-releases) `ParquetUtil.footerMetrics` preserves the supplied `NameMapping` when collecting metrics for Parquet files that need name-to-field-ID resolution. [#14617](https://github.com/apache/iceberg/pull/14617)

### Variant traversal in Parquet schemas

(apache-iceberg-1.10.1-github-releases) `ParquetTypeVisitor` supports traversing Parquet schemas containing Variant columns. [#14588](https://github.com/apache/iceberg/pull/14588)

### Metadata scans after dropping a partition source column

(apache-iceberg-1.11.0-github-releases) Metadata table scans work when the source column of a partition field has been dropped from the table schema. [#14089](https://github.com/apache/iceberg/pull/14089)

### Rust: Mixed deletes in Rust scans

(rust-0.8.0) A `FileScanTask` can apply both position and equality deletes to the same data file. Equality-delete processing supports binary keys and case-sensitive matching. [#1778](https://github.com/apache/iceberg-rust/pull/1778) [#1848](https://github.com/apache/iceberg-rust/pull/1848) [#1930](https://github.com/apache/iceberg-rust/pull/1930)

### Rust Parquet projection and name mapping

(rust-0.8.0) The Rust reader can project columns by position when Parquet files lack Iceberg field IDs, which lets it read those files in migrated tables. [#1777](https://github.com/apache/iceberg-rust/pull/1777)

(rust-0.10.0) For Parquet files without embedded field IDs, projection and predicate pushdown now use field IDs resolved through the table's name mapping. [#2612](https://github.com/apache/iceberg-rust/pull/2612)

### Rust: Partition specs in scan tasks and batch transforms

(rust-0.8.0) `FileScanTask` and `RecordBatchTransformer` support `PartitionSpec`, so callers building a read pipeline can carry the file’s partition spec through to batch transformation. [#1821](https://github.com/apache/iceberg-rust/pull/1821)

### Rust: Source file metadata column

(rust-0.8.0) Project the `_file` metadata column in a Rust scan to identify the source file for each row. [#1824](https://github.com/apache/iceberg-rust/pull/1824)

### C++: V2 deletes and metadata columns

(cpp-0.2.0) C++ table scans can apply Iceberg format-v2 deletes and read metadata columns. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-scan-and-data-access)

### C++: Manifest projection and filtering

(cpp-0.2.0) Use `ManifestReader` with a projection to read selected fields and a filter to narrow the manifest entries returned. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-scan-and-data-access)

### C++: Arrow C Stream for file scan tasks

(cpp-0.2.0) The C++ file scan task reader exposes batches through the Arrow C Stream interface, so a consumer can read task output through that interface. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-scan-and-data-access)

### C++: Predicate evaluation and projection

(cpp-0.2.0) C++ provides inclusive and strict metrics evaluators for identifying files that may match a predicate or whose rows all match it. It also provides manifest, residual, and projection evaluators for scan planning. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#expression-system)

### C++: Incremental scans

(cpp-0.3.0) Use an incremental append scan to plan newly appended data between snapshots. Use an incremental changelog scan to plan table changes over that range. [#559](https://github.com/apache/iceberg-cpp/pull/559) [#590](https://github.com/apache/iceberg-cpp/pull/590) [#611](https://github.com/apache/iceberg-cpp/pull/611)

### C++: Merge-on-read file scan tasks

(cpp-0.3.0) Use the merge-on-read file scan task reader to apply delete filters when reading a task. `DeleteLoader` loads both format-v2 position and equality delete files. [#657](https://github.com/apache/iceberg-cpp/pull/657) [#650](https://github.com/apache/iceberg-cpp/pull/650) [#610](https://github.com/apache/iceberg-cpp/pull/610)

### C++: Scan column selection

(cpp-0.3.0) Select the required columns when planning a C++ table scan to limit the scan's projection. [#550](https://github.com/apache/iceberg-cpp/pull/550)

### C++: Manifest-group file filtering

(cpp-0.3.0) Apply a file filter to `ManifestGroup` to narrow the files included in a C++ scan plan. [#664](https://github.com/apache/iceberg-cpp/pull/664)

### Go: Equality-delete scans and partitioned tables

(go-0.6.0) The Go scanner now applies equality deletes. Equality-delete reads and writes also support partitioned tables. [#809](https://github.com/apache/iceberg-go/pull/809) [#818](https://github.com/apache/iceberg-go/pull/818) [#823](https://github.com/apache/iceberg-go/pull/823)

### PyIceberg: Registering files with field IDs

(python-0.11.0) PyIceberg relaxes the field-ID check in `add_files`, so it can register some existing Parquet files with embedded field IDs. [#2662](https://github.com/apache/iceberg-python/pull/2662)

### Go: CLI schema flags

(go-0.6.0) Use `--schema-from-file` to infer a schema from Parquet files and `--show-defaults` to display column defaults. [#927](https://github.com/apache/iceberg-go/pull/927) [#1067](https://github.com/apache/iceberg-go/pull/1067)

## Partitioned writers and DataFusion operations

### Rust: Clustered and fanout writers

(rust-0.8.0) Rust adds clustered writers for inputs grouped by partition and `FanoutWriter` for inputs that can revisit partitions. [#1735](https://github.com/apache/iceberg-rust/pull/1735)

### Go: Clustered partitioned writes

(go-0.6.0) Go has a clustered write path for partitioned tables. [#948](https://github.com/apache/iceberg-go/pull/948)

### Rust: DataFusion inserts into partitioned tables

(rust-0.8.0) DataFusion can execute `INSERT INTO` against a partitioned Iceberg table. Supply rows in the target schema and let the integration project the partition values and repartition the input. [#1827](https://github.com/apache/iceberg-rust/pull/1827) [#1602](https://github.com/apache/iceberg-rust/pull/1602) [#1620](https://github.com/apache/iceberg-rust/pull/1620)

```sql
INSERT INTO partitioned_events SELECT * FROM incoming_events;
```

### Rust: DataFusion table creation and deletion

(rust-0.9.0) With an Iceberg catalog registered as `iceberg` and an existing `db` namespace, DataFusion SQL can create and drop Iceberg tables. Table creation validates the schema used for partition projection. [#1972](https://github.com/apache/iceberg-rust/pull/1972) [#2008](https://github.com/apache/iceberg-rust/pull/2008) [#2033](https://github.com/apache/iceberg-rust/pull/2033)

```sql
CREATE TABLE iceberg.db.events (id BIGINT);
DROP TABLE iceberg.db.events;
```

### Rust: DataFusion limit pushdown in EXPLAIN

(rust-0.10.0) Check the `IcebergTableScan` node in DataFusion's `EXPLAIN` output to see whether a row limit was pushed into the scan. [#2360](https://github.com/apache/iceberg-rust/pull/2360)

### Rust: DataFusion IsNaN pushdown

(rust-0.10.0) DataFusion can push `IsNaN` predicates into Iceberg table scans. [#2592](https://github.com/apache/iceberg-rust/pull/2592)

### Rust: Empty DataFusion inserts

(rust-0.10.0) An `INSERT` that produces zero rows now returns a single result row with an inserted-row count of `0`. [#2712](https://github.com/apache/iceberg-rust/pull/2712)

### Rust: DataFusion overwrite and replace inserts

(rust-0.10.0) DataFusion rejects overwrite and replace inserts against Iceberg tables. Earlier versions silently treated them as appends. [#2714](https://github.com/apache/iceberg-rust/pull/2714)
