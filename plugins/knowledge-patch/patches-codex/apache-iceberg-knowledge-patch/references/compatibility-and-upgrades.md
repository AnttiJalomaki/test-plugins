# Compatibility and upgrades

## Runtime and build compatibility

### Java, Spark, Flink, Hive, and Hadoop compatibility

(official-releases) Iceberg 1.7.0 moves the Java baseline from Java 8 to Java 11 and ends Pig support. Its build also supports JDK 21. [Release notes](https://iceberg.apache.org/releases/#170-release) [#10849](https://github.com/apache/iceberg/pull/10849) [#10474](https://github.com/apache/iceberg/pull/10474)

(1.8.0) Spark 3.3 is deprecated, and the Hive runtime artifact has been removed.

(1.9.0) Iceberg drops Spark 3.3 support and removes Hadoop 2 from the build.

(1.10.0) Iceberg 1.10.0 adds support for Spark 4.0 and Flink 2.0 and drops support for Flink 1.18. [#12494](https://github.com/apache/iceberg/pull/12494) [#12527](https://github.com/apache/iceberg/pull/12527)

(1.11.0) Java 11 support is removed and Spark 3.4 support is deprecated. Iceberg adds Spark 4.1 and Flink 2.1 integrations and removes the Flink 1.19 integration. [#14400](https://github.com/apache/iceberg/pull/14400) [#14099](https://github.com/apache/iceberg/pull/14099) [#14155](https://github.com/apache/iceberg/pull/14155) [#13714](https://github.com/apache/iceberg/pull/13714)

(apache-iceberg-1.11.0-release-blog) Iceberg 1.11.0 requires Java 17 or later. [#14400](https://github.com/apache/iceberg/pull/14400)

(apache-iceberg-1.11.0-release-blog) Use Flink 1.20 if you need to stay on the Flink 1.x series when upgrading to Iceberg 1.11.0. [#13714](https://github.com/apache/iceberg/pull/13714)

(2026-09-apache-iceberg-release-notes) Iceberg 1.12.0 adds Spark 4.2 support and removes Spark 3.4 support. The Flink integration adds 2.2 and 2.3 and retains 2.1. [#14984](https://github.com/apache/iceberg/pull/14984) [#14122](https://github.com/apache/iceberg/pull/14122) [#17849](https://github.com/apache/iceberg/pull/17849)

### JDK for building the Spark 4.0 integration

(apache-iceberg-1.10.0-github-releases) Use JDK 17 or 21 when building Iceberg with Spark 4.0 support. [#13381](https://github.com/apache/iceberg/pull/13381)

### Spark runtime artifacts in 1.5.x

(official-releases) Use Iceberg 1.5.2 in place of 1.5.1 for Spark deployments. Some of the 1.5.1 runtime artifacts were built with the wrong Scala version. [Release notes](https://iceberg.apache.org/releases/#152-release)

### OpenAPI runtime JAR removal

(apache-iceberg-1.10.2-github-releases) The 1.10.2 release stops building and publishing the OpenAPI runtime JAR. Update any build or deployment that requests that artifact. [#16188](https://github.com/apache/iceberg/pull/16188)

### Version reported by the API

(1.9.0) The version API returns `unknown` in 1.9.0. The reported version is fixed in 1.9.1.

### AWS bundle logging dependencies

(apache-iceberg-1.10.1-github-releases) The Iceberg AWS bundle excludes logging dependencies. Applications that relied on the bundle for those dependencies must supply them on the runtime classpath. [#14225](https://github.com/apache/iceberg/pull/14225)

### C++: Meson builds

(cpp-0.2.0) The C++ library supports building from source with Meson. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#miscellaneous)

### Rust toolchain, async runtime, and integration dependencies

(rust-0.8.0) Build with Rust 1.88 or later and run asynchronous operations on Tokio. The `smol` runtime is no longer supported. [#1902](https://github.com/apache/iceberg-rust/pull/1902) [#1900](https://github.com/apache/iceberg-rust/pull/1900)

(rust-0.8.0) The Rust release uses DataFusion 51, Arrow 57, `apache-avro` 0.21.0, and OpenDAL 0.55. Align direct dependencies when passing types across these APIs. [#1899](https://github.com/apache/iceberg-rust/pull/1899) [#1881](https://github.com/apache/iceberg-rust/pull/1881) [#1895](https://github.com/apache/iceberg-rust/pull/1895)

(rust-0.9.0) Build with Rust 1.92.0 or later. [#2224](https://github.com/apache/iceberg-rust/pull/2224)

(rust-0.9.0) The integration uses DataFusion 52.2. Align direct DataFusion dependencies when passing types across the integration API. [#1997](https://github.com/apache/iceberg-rust/pull/1997)

(rust-0.10.0) Build with Rust 1.94 or later. The release uses DataFusion 53 and Arrow 58, so align direct dependencies when passing types across the integration APIs. [#2652](https://github.com/apache/iceberg-rust/pull/2652) [Dependency updates](https://iceberg.apache.org/blog/apache-iceberg-rust-0.10.0-release/#dependency-updates)

### Rust: Python stable ABI

(rust-0.8.0) `pyiceberg-core` uses `abi3-py310`, so a wheel can serve CPython 3.10 and later versions on the same supported platform. [#1843](https://github.com/apache/iceberg-rust/pull/1843)

### PyIceberg: Python compatibility

(python-0.11.0) Upgrade Python 3.9 environments to Python 3.10 or later before installing PyIceberg 0.11.0. This release adds Python 3.13 support and ARM64 (`aarch64`) wheel builds. [#2554](https://github.com/apache/iceberg-python/pull/2554) [#2863](https://github.com/apache/iceberg-python/pull/2863) [#2973](https://github.com/apache/iceberg-python/pull/2973)

### Rust: pyiceberg-core installation

(rust-0.10.0) Install `pyiceberg-core==0.10.1` for the 0.10 release series. The 0.10.0 PyPI package was yanked after it was built from the wrong repository ref. [Patch releases](https://iceberg.apache.org/blog/apache-iceberg-rust-0.10.0-release/#patch-releases) [PyPI package](https://pypi.org/project/pyiceberg-core/0.10.1/)

## Java API and property migrations

### Rejected storage-path properties

(apache-iceberg-1.9.0-github-releases) Iceberg 1.9.0 rejects the legacy table properties `write.folder-storage.path` and `write.object-storage.path`. [#12315](https://github.com/apache/iceberg/pull/12315)

### Removed Java APIs

(apache-iceberg-1.9.0-github-releases) Core removes `Util.blockLocations` and `StructCopy`. Parquet removes `VectorizedReader.setRowGroupInfo` and `ParquetValueReader.setPageSource`. [#12320](https://github.com/apache/iceberg/pull/12320) [#12321](https://github.com/apache/iceberg/pull/12321)

### Nested field factory deprecation

(apache-iceberg-1.9.0-github-releases) Use the builder to construct nested schema fields. The older `of(...)` factory is deprecated. [#12227](https://github.com/apache/iceberg/pull/12227)

### Reflection helper visibility

(1.10.0) The methods in `DynConstructors` and `DynMethods` deprecated since 1.7.0 lose public visibility. Callers need to migrate to public APIs before upgrading. [#13053](https://github.com/apache/iceberg/pull/13053)

### CredentialSupplier deprecation

(apache-iceberg-1.9.0-github-releases) The Java `CredentialSupplier` API is deprecated. [#12763](https://github.com/apache/iceberg/pull/12763)

### FileIO constructor deprecation

(apache-iceberg-1.10.0-github-releases) The constructors that take a properties map on `S3FileIO` and `GCSFileIO` are deprecated. Construct the FileIO with its no-argument constructor and pass the map to `initialize(properties)`. [#12972](https://github.com/apache/iceberg/pull/12972)

### Table metadata parser overload

(apache-iceberg-1.10.0-github-releases) Use `TableMetadataParser.read(inputFile)` in place of the deprecated `TableMetadataParser.read(fileIO, inputFile)`. [#13871](https://github.com/apache/iceberg/pull/13871)

### Generic writers and Java I/O migration

(apache-iceberg-1.11.0-github-releases) `GenericAppenderFactory` is deprecated. Use `GenericFileWriterFactory` for generic record writers. [#14353](https://github.com/apache/iceberg/pull/14353) [#14328](https://github.com/apache/iceberg/pull/14328)

(2026-09-apache-iceberg-release-notes) Migrate from `DataReader` to `PlannedDataReader`. The deprecated `GenericAppenderFactory`, `BaseFileWriterFactory`, and `HadoopFileIO(SerializableSupplier)` constructor have been removed. [#17699](https://github.com/apache/iceberg/pull/17699) [#17696](https://github.com/apache/iceberg/pull/17696) [#17704](https://github.com/apache/iceberg/pull/17704)

### Snapshot file changes

(apache-iceberg-1.11.0-github-releases) The direct `Snapshot` methods for accessing added and removed data and delete files are deprecated. Use the Snapshot Changes API to read those file changes. [#15241](https://github.com/apache/iceberg/pull/15241) [#15656](https://github.com/apache/iceberg/pull/15656)

### Non-vectorized reader batch size

(apache-iceberg-1.11.0-github-releases) Setting `recordsPerBatch` on a non-vectorized file reader now raises an exception. [#15701](https://github.com/apache/iceberg/pull/15701)

### Spark read and write configuration constructors

(apache-iceberg-1.11.0-github-releases) The `SparkReadConf` and `SparkWriteConf` constructors that take a branch argument are deprecated. [#15591](https://github.com/apache/iceberg/pull/15591)

### Spark and Flink Java API removals

(2026-09-apache-iceberg-release-notes) Replace `SparkFilters` with `SparkV2Filters` and check for removals in `SparkReadConf`, `SparkWriteConf`, `SparkSchemaUtil`, and the Spark 4.0 and 4.1 `SparkTableUtil` APIs. Flink removes the deprecated `RewriteDataFiles.Builder.filter(Expression)` method. [#17624](https://github.com/apache/iceberg/pull/17624) [#16616](https://github.com/apache/iceberg/pull/16616) [#17702](https://github.com/apache/iceberg/pull/17702) [#17703](https://github.com/apache/iceberg/pull/17703) [#17626](https://github.com/apache/iceberg/pull/17626)

## Rust, Go, and Python API migrations

### Rust: Removed FileIO method

(rust-0.8.0) `FileIO::remove_all` has been removed. [#1863](https://github.com/apache/iceberg-rust/pull/1863)

### Rust: Snapshot validation signatures

(rust-0.8.0) `SnapshotProducer` validation methods take fewer parameters in 0.8.0. [#1853](https://github.com/apache/iceberg-rust/pull/1853)

### Go: Custom table metadata implementations

(go-0.5.0) Types that implement `table.Metadata` must now implement `PartitionSpecByID` and `NextRowID`. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.5.0-release/#breaking-changes)

### Go: Manifest entry iteration

(go-0.6.0) Migrate callers of `FetchEntries` to the new iterator-based API. [#985](https://github.com/apache/iceberg-go/pull/985)

### Go: Multi-argument transforms

(go-0.6.0) Partition and sort fields now support multi-argument transforms. Update Go code that constructs or consumes these fields for the changed field signatures. [#824](https://github.com/apache/iceberg-go/pull/824)

### PyIceberg: Deprecated method removals

(python-0.11.0) Replace calls to methods marked for removal in 0.11.0 before upgrading. [#2983](https://github.com/apache/iceberg-python/pull/2983)

### Rust: Compression codec variants

(rust-0.10.0) Update code that constructs or matches compression codec variants. The enum adds Snappy, and the Zstd and Gzip variants now carry compression levels. [#2288](https://github.com/apache/iceberg-rust/pull/2288)

### Rust: Location generator constructor

(rust-0.10.0) `DefaultLocationGenerator::new` takes a borrowed `TableMetadata`, so the caller retains ownership. [#2604](https://github.com/apache/iceberg-rust/pull/2604)

```rust
let location_generator = DefaultLocationGenerator::new(&table_metadata);
```
