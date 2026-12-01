# Table Format, Types, and Schema

## Table formats, metadata, and manifests

### Default table format

(official-releases) Starting in Iceberg 1.4.0, newly created tables default to format v2. [#8381](https://github.com/apache/iceberg/pull/8381)

### Current snapshot serialization and format-v3 metadata

(1.9.0) Format v3 and later write `"current-snapshot-id": null` for tables without a current snapshot. Format v3 permits `source-id` in metadata.

(1.8.1) For a table with no current snapshot, Iceberg 1.8.1 restores the pre-1.8.0 representation of `current-snapshot-id`, reversing 1.8.0's switch to JSON `null`. [#12313](https://github.com/apache/iceberg/pull/12313)

### Large table metadata JSON

(1.8.1) Iceberg can parse large table metadata JSON that previously exceeded Jackson's parsing limits. [#12330](https://github.com/apache/iceberg/pull/12330)

### Rust: Format-v3 metadata and manifests

(rust-0.8.0) The Rust library supports format-v3 table metadata, including v3 manifests that carry delete-file content. [#1682](https://github.com/apache/iceberg-rust/pull/1682)

### Format-v4 manifests and tracked files

(1.11.0) Java integrations have format-v4 manifest types, builders, and implementations of the tracked-file interfaces. A `TrackedFile` can carry its partition. [#15049](https://github.com/apache/iceberg/pull/15049) [#16092](https://github.com/apache/iceberg/pull/16092) [#16253](https://github.com/apache/iceberg/pull/16253) [#15854](https://github.com/apache/iceberg/pull/15854)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Java can write format-v4 manifests in Avro or Parquet and read them through `ManifestFile`. Format v4 allows relative paths, which the v4 manifest reader resolves using the table location. [#15634](https://github.com/apache/iceberg/pull/15634) [#18021](https://github.com/apache/iceberg/pull/18021) [#15630](https://github.com/apache/iceberg/pull/15630) [#17434](https://github.com/apache/iceberg/pull/17434)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The partition field in a v4 `TrackedFile` is optional, and the file's format version is stored as `format_version`. Java's `DataFile` API exposes a data file's co-located deletion vector. [#17000](https://github.com/apache/iceberg/pull/17000) [#16952](https://github.com/apache/iceberg/pull/16952) [#17928](https://github.com/apache/iceberg/pull/17928)

### Go: Format-v3 metadata and types

(go-0.5.0) The Go library supports format-v3 table metadata, including `source-ids`, tracks row lineage when producing snapshots, and supports `Unknown`, `TimestampNano`, and `TimestampNanoTz` in schemas. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.5.0-release/#iceberg-v3-table-spec-support)

### Go: Format-version upgrades and reads

(go-0.6.0) Use `Transaction.UpgradeFormatVersion` to upgrade a Go table transaction. Metadata reads gate format-v3 fields on v3 and format-v2 fields on v2 or later. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#iceberg-v3-table-spec-support)

### Rust: Upgrading format-v2 tables

(rust-0.9.0) The Rust library can now upgrade existing format-v2 tables to format v3. [#2010](https://github.com/apache/iceberg-rust/pull/2010)

### Go: Custom table metadata implementations

(go-0.5.0) Types that implement `table.Metadata` must now implement `PartitionSpecByID` and `NextRowID`. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.5.0-release/#breaking-changes)

### C++: Table metadata builder

(cpp-0.2.0) C++ provides a builder for constructing table metadata programmatically. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#catalog-and-metadata)

### Go: Manifest compatibility

(go-0.6.0) Go decodes legacy manifest-list field names written by Java Iceberg before 1.4. Go-written Avro manifests use `int` elements for `equality_ids` and an Avro `fixed` schema for `FixedType` partition fields. [#890](https://github.com/apache/iceberg-go/pull/890) [#880](https://github.com/apache/iceberg-go/pull/880) [#881](https://github.com/apache/iceberg-go/pull/881)

## Row lineage and positional deletes

### Row-lineage enablement and snapshot row counts

(1.8.0) The `EnableRowLineage` metadata update enables row lineage, and snapshots can record the `added-rows` field. The reserved field IDs for row lineage changed in this release.

(1.9.0) Row lineage is required for all format-v3 tables, including tables upgraded from earlier format versions. Format v3 permits equality deletes on tables with row lineage.

(1.10.0) REST adds row-lineage fields and removes the separate update that enabled row lineage. Producers of format-v3 REST commits should rely on the format version to enable lineage. [#13010](https://github.com/apache/iceberg/pull/13010) [#12986](https://github.com/apache/iceberg/pull/12986)

(apache-iceberg-1.11.0-release-blog) Iceberg 1.11.0 restores the `added-rows` snapshot metadata field. Readers can use it to get the snapshot's added-row count without scanning data files. [#14048](https://github.com/apache/iceberg/pull/14048)

### Deletion vectors in core and Spark

(1.8.0) Iceberg core can read and write deletion vectors. Spark can write them for format-v3 tables and exposes them in the `position_deletes` metadata table.

### Position-delete row payloads and partition validation

(1.11.0) Position delete files that store deleted row values are deprecated. Writers that produce position deletes should omit the optional row payload. [#14045](https://github.com/apache/iceberg/pull/14045)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Iceberg removes support for position delete files that contain deleted row values. Scans also fail when a position delete or deletion vector has a different partition from its referenced data file. [#17706](https://github.com/apache/iceberg/pull/17706) [#16957](https://github.com/apache/iceberg/pull/16957)

### Position-delete builder format restriction

(apache-iceberg-1.11.0-github-releases) Use `positionDeleteWriteBuilder` only for format-v2 tables. Writers targeting format v3 must use deletion vectors for positional deletes. [#15980](https://github.com/apache/iceberg/pull/15980)

### Concurrent format upgrades and position deletes

(apache-iceberg-1.10.2-github-releases) A write of v2 position deletes can fail validation if the table is upgraded to format v3 before the write commits. Refresh the table and rebuild the delete write for the current format before retrying. [#16161](https://github.com/apache/iceberg/pull/16161)

### Deletion-vector merging at commit

(apache-iceberg-1.10.2-github-releases) Iceberg merges deletion vectors for the same data file at commit time, combining new delete positions with those in the existing vector. [#15654](https://github.com/apache/iceberg/pull/15654)

### Row IDs during manifest merges

(apache-iceberg-1.10.2-github-releases) Manifest merges correctly assign row IDs for existing data-file entries, preserving row lineage when those entries are carried into a merged manifest. [#16304](https://github.com/apache/iceberg/pull/16304)

### Go: Deletion vectors

(go-0.6.0) Go can read format-v3 deletion vectors and author them with `SerializeDV` and `DVWriter`. The reader validates blob headers, `ReadDV` validates cardinality, and the writer requires the deletion-vector blob properties. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#iceberg-v3-table-spec-support)

### Go: Row-lineage reads

(go-0.6.0) When a file lacks the reserved row-lineage fields, Go projects those fields as null. [#1045](https://github.com/apache/iceberg-go/pull/1045)

## Schema evolution, defaults, and field IDs

### UnknownType and optional fields

(1.8.0) The Java type API adds `UnknownType` for schema fields whose type is unknown.

(apache-iceberg-1.9.0-github-releases) Declare fields of type `UnknownType` as optional. The Java schema API rejects required fields of this type. [#12302](https://github.com/apache/iceberg/pull/12302)

### Defaults in schema updates

(1.9.0) The Java `UpdateSchema` API supports setting column defaults as part of a schema update.

### Nullability below optional structs

(apache-iceberg-1.10.1-github-releases) Iceberg can detect when a required nested field can return null because an enclosing struct is optional. Schema consumers should account for the enclosing structs when deciding whether a field can produce null. [#13804](https://github.com/apache/iceberg/pull/13804) [#14270](https://github.com/apache/iceberg/pull/14270)

### Case-insensitive schema updates

(apache-iceberg-1.11.0-github-releases) The Java `SchemaUpdate` implementation supports case-insensitive field lookup when applying schema updates. [#14734](https://github.com/apache/iceberg/pull/14734)

### C++: Schema evolution

(cpp-0.2.0) The C++ table API supports adding, deleting, updating, and moving columns in an existing table schema. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-operations)

### C++: Schema projection

(cpp-0.2.0) The C++ schema API supports selecting and projecting a subset of a schema's fields. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#catalog-and-metadata)

### Go: Schema evolution

(go-0.5.0) Use `AddColumn`, `RenameColumn`, and `UpdateColumnType` to evolve a table schema in Go. [#596](https://github.com/apache/iceberg-go/pull/596)

### Go: List element IDs in `HighestFieldID`

(go-0.5.0) `HighestFieldID` now counts list element IDs. Code that allocates field IDs using this result may see a higher maximum for schemas containing lists. [#609](https://github.com/apache/iceberg-go/pull/609) [#611](https://github.com/apache/iceberg-go/pull/611)

### Go: Column defaults

(go-0.6.0) Go implements format-v3 `initial-default` for pre-existing rows and `write-default` for new writes, and enforces the default-value rules for required fields. [#779](https://github.com/apache/iceberg-go/pull/779) [#820](https://github.com/apache/iceberg-go/pull/820)

### Go: Duplicate schema field IDs

(go-0.6.0) Schema construction now rejects duplicate field IDs. [#879](https://github.com/apache/iceberg-go/pull/879)

### Rust: Arrow schema conversion with assigned field IDs

(rust-0.8.0) The Rust Arrow-to-Iceberg schema conversion can assign Iceberg field IDs automatically, allowing conversion of Arrow schemas without preassigned field IDs. [#1928](https://github.com/apache/iceberg-rust/pull/1928)

### Rust: Schema evolution

(rust-0.10.0) Use the Rust `update_schema` action to add or remove columns on an existing table. [#2120](https://github.com/apache/iceberg-rust/pull/2120)

## Types, expressions, and partition transforms

### Variant values, expressions, serialization, and file formats

(1.8.0) Iceberg adds a Variant data type and can read and construct buffers in the Variant serialization format.

(1.9.0) The Java API exposes Variant and adds an extract expression for selecting values within it. Parquet supports Variant reads and writes, Avro has a Variant logical type, and ORC supports Variant in its generic model.

(apache-iceberg-1.9.0-github-releases) Use normalized JSON paths to identify Variant fields in the Java API. [#12835](https://github.com/apache/iceberg/pull/12835)

(apache-iceberg-1.9.0-github-releases) The Java Avro integration adds readers and writers for Variant values. [#12457](https://github.com/apache/iceberg/pull/12457)

(apache-iceberg-1.10.0-github-releases) Variant supports nanosecond timestamps, time, and UUID values. The Parquet Variant reader and writer also support arrays. [#12682](https://github.com/apache/iceberg/pull/12682) [#12512](https://github.com/apache/iceberg/pull/12512) [#12847](https://github.com/apache/iceberg/pull/12847)

### Geometry and geography types

(1.9.0) The Iceberg specification and Java core now support the `geometry` and `geography` types.

### Geospatial bounding boxes

(1.11.0) The Java API adds geospatial bounding box types and can test them for intersection. Use these types when implementing spatial bounds checks. [#12667](https://github.com/apache/iceberg/pull/12667)

### Timestamp literals and identity partitions

(1.10.0) The expression API adds factory methods for timestamp literals. Identity partitioning and single-value parsing support nanosecond timestamps. [#13747](https://github.com/apache/iceberg/pull/13747) [#13746](https://github.com/apache/iceberg/pull/13746) [#13487](https://github.com/apache/iceberg/pull/13487)

### Fixed and binary literal conversions

(1.11.0) The Java expression API supports converting a `StringLiteral` to an Iceberg fixed or binary literal. [#14882](https://github.com/apache/iceberg/pull/14882)

### Rust: 38-digit decimal precision

(rust-0.9.0) The Rust library supports Iceberg decimals up to 38 digits of precision. The decimal implementation uses `fastnum` in place of `rust_decimal`. [#2063](https://github.com/apache/iceberg-rust/pull/2063)

### C++: Format-v3 types

(cpp-0.3.0) The C++ type system supports the format-v3 unknown type and nanosecond timestamp types. [#662](https://github.com/apache/iceberg-cpp/pull/662) [#653](https://github.com/apache/iceberg-cpp/pull/653)

### Go: Variant columns

(go-0.6.0) Iceberg Go supports the format-v3 `variant` type in its non-shredded representation. [#932](https://github.com/apache/iceberg-go/pull/932)

### C++ expressions

(cpp-0.2.0) The expression framework supports literal values, type casts, and binary serialization. It also provides aggregate expressions. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#expression-system)

### C++: Expression JSON

(cpp-0.3.0) C++ can serialize expressions and their operations as JSON. Typed literals support binding after serialization. [#532](https://github.com/apache/iceberg-cpp/pull/532) [#553](https://github.com/apache/iceberg-cpp/pull/553) [#562](https://github.com/apache/iceberg-cpp/pull/562)

### Go: Partition transforms

(go-0.6.0) `HourTransform` rounds pre-epoch values down to the hour. For example, `1969-12-31T23:59:59Z` maps to hour `-1`. Partition transforms also accept `LargeString` columns. [#926](https://github.com/apache/iceberg-go/pull/926) [#780](https://github.com/apache/iceberg-go/pull/780)

### Go: Multi-argument transforms

(go-0.6.0) Partition and sort fields now support multi-argument transforms. Update Go code that constructs or consumes these fields for the changed field signatures. [#824](https://github.com/apache/iceberg-go/pull/824)

## Table updates, transactions, and snapshot operations

### Fast appends across partition specs

(1.8.0) A single fast append can add files written under different partition specs. Files from before and after a partition evolution can be committed together.

### RowDelta file removal

(1.10.0) Java callers can remove files in the same `RowDelta` commit that adds files. [#12861](https://github.com/apache/iceberg/pull/12861)

(apache-iceberg-1.10.0-github-releases) The released method is `RowDelta.removeRows(DataFile)`. `BaseRowDelta` is now public for Java extensions. [#13184](https://github.com/apache/iceberg/pull/13184) [#13643](https://github.com/apache/iceberg/pull/13643)

### Individual snapshot changes in commit updates

(apache-iceberg-1.9.1-github-releases) Iceberg 1.9.1 temporarily restores sending snapshot changes individually in table metadata updates. A commit that adds multiple snapshots can carry a separate change for each snapshot. [#13100](https://github.com/apache/iceberg/pull/13100)

### Append classification for data-only row deltas

(apache-iceberg-1.11.0-github-releases) A `RowDelta` that only adds data files now produces an `append` snapshot, making the new files visible to incremental readers that select append snapshots. [#14581](https://github.com/apache/iceberg/pull/14581)

### Retryable sequence-number conflicts

(1.11.0) A sequence-number conflict from a concurrent commit is eligible for commit retry. [#15126](https://github.com/apache/iceberg/pull/15126)

### C++: Table metadata updates

(cpp-0.2.0) C++ table operations can update table properties, sort order, partition spec, table location, and statistics. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-operations)

### C++: Fast append transactions

(cpp-0.2.0) Use the C++ transaction API to commit a fast append and record the added files in a new snapshot. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#table-operations)

### C++: Transaction commit retries

(cpp-0.3.0) The C++ transaction API supports retrying commits. [#626](https://github.com/apache/iceberg-cpp/pull/626)

### Go: Row delete modes

(go-0.5.0) Go supports `copy-on-write` deletes, which rewrite data files, and `merge-on-read` deletes, which write position and equality delete files. [#718](https://github.com/apache/iceberg-go/pull/718) [#721](https://github.com/apache/iceberg-go/pull/721)

### Go: Table overwrite

(go-0.5.0) Go supports general table overwrite through an options-based API. [#674](https://github.com/apache/iceberg-go/pull/674) [#717](https://github.com/apache/iceberg-go/pull/717)

### Go: Direct data file updates

(go-0.5.0) Use the data-file APIs to add or replace `DataFile` entries directly in a table. [#723](https://github.com/apache/iceberg-go/pull/723)

### Go: Atomic row mutations

(go-0.6.0) Use `RowDelta` to commit row-level changes atomically. Its conflict check is scoped to the affected partitions. [#789](https://github.com/apache/iceberg-go/pull/789) [#983](https://github.com/apache/iceberg-go/pull/983)

### Go: Delete files in overwrite commits

(go-0.6.0) Go overwrite commits can remove delete files along with data files. [#851](https://github.com/apache/iceberg-go/pull/851)

### Go: Snapshot rewrite builder

(go-0.6.0) Use `RewriteFiles` to build a snapshot operation that replaces existing files. [#1033](https://github.com/apache/iceberg-go/pull/1033)

### Go: Commit conflict retries

(go-0.6.0) Go can retry commit conflicts by refreshing table state and replaying the commit. Concurrent-write errors wrap `ErrCommitFailed`, so callers can identify them with `errors.Is`. [#912](https://github.com/apache/iceberg-go/pull/912) [#945](https://github.com/apache/iceberg-go/pull/945) [#944](https://github.com/apache/iceberg-go/pull/944)

### Go: Optional duplicate checking for data files

(go-0.6.0) `AddDataFiles` can skip its duplicate check when the caller can guarantee that the files are unique. [#901](https://github.com/apache/iceberg-go/pull/901)

### Registering a partition spec without making it current

(official-releases) Iceberg 1.7.0 adds `UpdatePartitionSpec.addNonDefaultSpec`. Use it to register a partition spec while keeping the existing default spec for writes. [#10736](https://github.com/apache/iceberg/pull/10736)

### PyIceberg: Sort order evolution

(python-0.11.0) Use PyIceberg to update the sort order of an existing table in place. [#2552](https://github.com/apache/iceberg-python/pull/2552)
