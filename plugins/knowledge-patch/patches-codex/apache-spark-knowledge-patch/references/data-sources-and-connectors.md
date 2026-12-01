# Data Sources and Connectors

- [CSV, JSON, XML, Avro, and Protobuf](#csv-json-xml-avro-and-protobuf)
- [Data Source V2 and connector interfaces](#data-source-v2-and-connector-interfaces)
- [Datetime rebasing across file formats](#datetime-rebasing-across-file-formats)
- [Files, paths, partitions, and write options](#files-paths-partitions-and-write-options)
- [JDBC mappings, catalogs, and connectivity](#jdbc-mappings-catalogs-and-connectivity)
- [Kafka ingestion and offsets](#kafka-ingestion-and-offsets)
- [ORC schemas, filters, and writes](#orc-schemas-filters-and-writes)
- [Parquet schemas, encoding, and reads](#parquet-schemas-encoding-and-reads)
- [Thrift Server and Hive integration](#thrift-server-and-hive-integration)

## CSV, JSON, XML, Avro, and Protobuf

### Avro conversion in SQL (4.0.0-update-2)

Use `to_avro` and `from_avro` as SQL functions to convert a value to or from Avro binary. For example, `SELECT from_avro(to_avro('ok'), '"string"')` round-trips a string. [SPARK-48545](https://issues.apache.org/jira/browse/SPARK-48545)

### Avro decimal decoding (2.4.8)

The Avro reader uses the file schema to decode decimal values. [SPARK-34229](https://issues.apache.org/jira/browse/SPARK-34229)

### Avro positional schema matching (3.2.0)

When supplying an Avro schema, set `.option("positionalFieldMatching", "true")` to match Spark and Avro fields by position. The default matches by name. [SPARK-34365](https://issues.apache.org/jira/browse/SPARK-34365)

### Avro schema URL schemes (2026-10-apache-spark-release-notes)

The Avro `schemaUrl` option is subject to a URI-scheme allowlist. [Avro schema URL schemes](https://issues.apache.org/jira/browse/SPARK-59329)

### Avro specific types (1.0.0)

Spark upgrades to Avro 1.7.6 and supports Avro's specific types.

### Avro union field prefixes (4.0.0)

Set the Avro reader options `enableStableIdentifiersForUnionType=true` and `stableIdentifierPrefixForUnionType=union_` to give the fields representing union branches stable, type-derived names with a custom prefix.

### Binary columns in CSV (3.5.0)

CSV rejects `BINARY` columns in the schema. Encode binary payloads as text before writing, for example with `df.withColumn("payload", F.base64("payload")).write.csv(path)`, where `F` is `pyspark.sql.functions`. [SPARK-42237](https://issues.apache.org/jira/browse/SPARK-42237)

### Binary columns in CSV writes (4.0.0-update-2)

CSV writes accept binary columns directly. Set `spark.sql.binaryOutputStyle` to choose their text representation, for example `SET spark.sql.binaryOutputStyle=BASE64`. [SPARK-48807](https://issues.apache.org/jira/browse/SPARK-48807), [SPARK-48602](https://issues.apache.org/jira/browse/SPARK-48602)

### Binary XML output (4.0.1)

The XML writer accepts `BinaryType` values.

### Binary XML reads (4.1.0)

The XML reader can read fields as `BinaryType`, completing the round trip for binary fields written as XML.

### Case preservation in Avro union fields (3.5.2)

With `enableStableIdentifiersForUnionType=true`, the Avro reader preserves the case of union branch names in the resulting Spark schema. This affects field references when `spark.sql.caseSensitive=true`. [SPARK-47904](https://issues.apache.org/jira/browse/SPARK-47904)

### Column pruning in multiline CSV (3.4.3)

With `spark.read.option("multiLine", True).csv(path)`, Spark parses all columns even if the query projects only a subset. The CSV parser's column pruning setting applies to single-line reads. [SPARK-46862](https://issues.apache.org/jira/browse/SPARK-46862)

### Counting CSV rows in `DROPMALFORMED` mode (2.4.5)

Calling `.count()` on a CSV DataFrame read with `.option("mode", "DROPMALFORMED")` excludes malformed records. [SPARK-29101](https://issues.apache.org/jira/browse/SPARK-29101)

### CSV and JSON date and timestamp formats (2.1.0)

CSV and JSON writes now emit ISO 8601 strings for dates and timestamps by default. Set `dateFormat` or `timestampFormat` to control the corresponding representation, for example `df.write.option("dateFormat", "yyyy/MM/dd").json("/data/events")`.

### CSV column pruning and malformed records (2.4.0)

The CSV reader parses only the columns required by the query, so projecting fewer columns can change which records are treated as malformed. Set `spark.sql.csv.parser.columnPruning.enabled=false` to parse all columns. [SPARK-24244](https://issues.apache.org/jira/browse/SPARK-24244)

### CSV header validation (2.4.0)

Use `spark.read.schema(schema).option('header', 'true').option('enforceSchema', 'false').csv(path)` to check header names against schema fields in column order. The default `enforceSchema=true` applies the schema by position and skips header-name validation. [SPARK-23786](https://issues.apache.org/jira/browse/SPARK-23786)

### CSV null output (3.3.0)

CSV writes emit null values as unquoted empty fields by default. Set `.option("nullValue", "NULL")` on the writer and reader to use an explicit null marker. [SPARK-37575](https://issues.apache.org/jira/browse/SPARK-37575)

### CSV output file extensions (4.0.0)

Set the CSV writer’s `extension` option to change the output filename suffix. For tab-separated files, use `df.write.option("sep", "\t").option("extension", "tsv").csv(path)`.

### CSV projections with corrupt records (3.3.1)

CSV reads support selecting the corrupt-record column alongside data columns with column pruning enabled. For a table whose schema declares `_corrupt_record`, use a projection such as `SELECT id, _corrupt_record FROM events_csv`. [SPARK-40468](https://issues.apache.org/jira/browse/SPARK-40468)

### CSV reader limit for explicit CRLF separators (3.0.3)

Setting `lineSep` to the two-character Windows separator `\r\n` can fail with `lineSep can contain only 1 character`. [SPARK-34529](https://issues.apache.org/jira/browse/SPARK-34529)

### Custom timestamp formats in schema inference (3.4.2)

CSV and JSON readers check the supplied `timestampFormat` when inferring timestamp columns. Set the format to match the input values when relying on timestamp inference. [SPARK-45433](https://issues.apache.org/jira/browse/SPARK-45433)

### Date inference in CSV reads (3.4.0)

CSV schema inference can infer `DateType` for date strings. Set `spark.read.option("inferSchema", True).option("preferDate", False).csv(path)` to retain the previous inference behavior. [SPARK-39469](https://issues.apache.org/jira/browse/SPARK-39469)

### Default datetime parsing in CSV and JSON (3.3.0)

When a read supplies no explicit datetime format, CSV and JSON use SQL cast rules to parse dates and timestamps. [SPARK-36418](https://issues.apache.org/jira/browse/SPARK-36418), [SPARK-36536](https://issues.apache.org/jira/browse/SPARK-36536)

### Default values in Avro schema parsing (3.3.1)

Spark parses Avro schemas with field-default validation disabled. Schemas with defaults that previously failed validation can pass schema parsing. [SPARK-39775](https://issues.apache.org/jira/browse/SPARK-39775)

### Embedded arrays in JSON scans (2026-10-apache-spark-release-notes)

Pass `.option("explodeEmbeddedArray", "true")` to a JSON reader to emit elements from embedded arrays during the scan.

### Empty structs in Protobuf serialization (3.4.2)

`to_protobuf` can serialize an empty Spark struct to a Protobuf message with no fields. [SPARK-44479](https://issues.apache.org/jira/browse/SPARK-44479)

### Escaping non-ASCII JSON output (3.2.0)

Use `df.write.option("writeNonAsciiCharacterAsCodePoint", "true").json(path)` to emit non-ASCII characters as Unicode escapes. [SPARK-35047](https://issues.apache.org/jira/browse/SPARK-35047)

### Externally added JSON files (1.5.0)

For a persistent JSON table, run `REFRESH TABLE events` or call `hiveContext.refreshTable("events")` after another application adds files. Recreate a DataFrame that reads the JSON dataset directly so it includes the new files.

### Field projection from JSON arrays of structs (3.5.4)

Selecting a field from an array of structs parsed with `from_json` preserves the field's schema when Spark prunes the other fields. [SPARK-49743](https://issues.apache.org/jira/browse/SPARK-49743)

### JSON arrays in permissive struct reads (3.4.2)

In `PERMISSIVE` mode, a JSON array encountered where the schema expects a struct can be captured in the corrupt-record column. [SPARK-44079](https://issues.apache.org/jira/browse/SPARK-44079)

### JSON conversion with `VARIANT` (4.0.1)

The `from_json` and `to_json` fixes cover conversions involving `VARIANT` values.

### JSON date and timestamp writes (1.5.0)

Spark 1.5.0 cannot write timestamp columns to JSON. It writes date values as strings containing a count of days since 1970-01-01. [SPARK-10441](https://issues.apache.org/jira/browse/SPARK-10441), [SPARK-10495](https://issues.apache.org/jira/browse/SPARK-10495)

### JSON input size (4.0.1)

Spark restores support for reading JSON without a JSON size limit.

### JSON primitive type inference (1.6.0)

Set `primitivesAsString` to `true` to infer JSON primitive values as strings. The option defaults to `false`. [SPARK-10947](https://issues.apache.org/jira/browse/SPARK-10947)

```python
events = sqlContext.read.option("primitivesAsString", "true").json("events.json")
```

### JSON schema inference (1.4.0)

Spark 1.4.0 changes JSON schema inference unintentionally. An explicit schema bypasses inference. [SPARK-8093](https://issues.apache.org/jira/browse/SPARK-8093)

### Line separators in CSV functions (3.2.2)

`from_csv` and `schema_of_csv` ignore `lineSep`. Remove it from the options map when parsing a CSV string or inferring its schema with these functions. [SPARK-38955](https://issues.apache.org/jira/browse/SPARK-38955)

### Native Scala types in SequenceFiles (0.3)

Use Scala types for supported Hadoop `Writable` keys and values when reading and writing SequenceFiles. For example, `Int` corresponds to `IntWritable` and `String` corresponds to `Text`.

```scala
val entries = spark.sequenceFile[Int, String]("hdfs://namenode:8020/input")
val squares = spark.parallelize(1 to 100).map(n => (n, n * n))
squares.saveAsSequenceFile("hdfs://namenode:8020/squares")
```

### Negative decimal scales in CSV inference (2.4.8)

Spark 2.4.8 fixes a CSV schema inference case that produced a negative-scale decimal such as `DECIMAL(9,-1)`. [SPARK-26645](https://issues.apache.org/jira/browse/SPARK-26645)

### Null results from permissive Protobuf decoding (3.4.3)

With `mode=PERMISSIVE`, `from_protobuf` returns a null result when deserialization fails. For example, use `from_protobuf("value", "Event", "events.desc", {"mode": "PERMISSIVE"})` to decode a binary column with an existing descriptor. [SPARK-46275](https://issues.apache.org/jira/browse/SPARK-46275)

### Nullability of `from_json` fields (2.3.1)

`from_json()` now makes every field in the supplied schema nullable, including fields declared non-nullable. Set the following session option to restore the previous behavior.

```sql
SET spark.sql.fromJsonForceNullableSchema=false;
```

### Querying JSON datasets (1.0.1)

Spark SQL can query JSON datasets alongside its existing structured inputs. [SPARK-2060](https://issues.apache.org/jira/browse/SPARK-2060)

### Quoted non-finite numbers in JSON (3.3.0)

The JSON reader's `allowNonNumericNumbers=false` option also rejects quoted values such as `"NaN"` and `"Infinity"` when parsing numeric fields. [SPARK-38060](https://issues.apache.org/jira/browse/SPARK-38060)

### Recursive Protobuf schemas (3.4.0)

When decoding Protobuf messages with recursive fields, bound the expansion in the Spark schema with `recursive.fields.max.depth`. With the Spark Protobuf module available, use `from_protobuf("value", "Event", "events.desc", {"recursive.fields.max.depth": "2"})` from `pyspark.sql.protobuf.functions` to allow one level of recursion. [SPARK-40654](https://issues.apache.org/jira/browse/SPARK-40654), [SPARK-41396](https://issues.apache.org/jira/browse/SPARK-41396)

### Spark SQL queries over HDFS CSV data (1.0.2)

Workers can execute Spark SQL queries over CSV data in HDFS without the `$line11.$read$` class-loading failure. [SPARK-2576](https://issues.apache.org/jira/browse/SPARK-2576)

### Writing complex Avro unions (3.5.0)

Supply the target Avro schema with `df.write.format("avro").option("avroSchema", schema_json).save(path)`. For a complex union such as `["string", "int"]`, supply a Spark struct whose `member0` and `member1` fields correspond to the branches, and populate one field per non-null value. [SPARK-25050](https://issues.apache.org/jira/browse/SPARK-25050)

## Data Source V2 and connector interfaces

### Boolean expressions in Data Source V2 predicates (4.1.0-update-2)

A V2 connector's filter translator can recognize the `BOOLEAN_EXPRESSION` predicate when deciding which filters to push down. [SPARK-52551](https://issues.apache.org/jira/browse/SPARK-52551)

### Built-in providers in Data Source V2 catalogs (3.5.3)

Data Source V2 catalogs can support Spark's built-in data sources as table providers. [SPARK-49211](https://issues.apache.org/jira/browse/SPARK-49211)

### Cache invalidation for V2 table alterations (4.2.0-update-2)

`ALTER TABLE` now invalidates cached data for Data Source V2 tables.

### Cascade for V2 namespace drops (3.3.0)

V2 catalogs receive the cascade flag in `dropNamespace`. For example, `DROP NAMESPACE catalog.staging CASCADE` asks the catalog to remove the namespace and its contents. JDBC V2 supports cascade mode. [SPARK-37929](https://issues.apache.org/jira/browse/SPARK-37929)

### Current timestamps in Data Source V2 relations (3.5.5)

Spark resolves casts introduced when it materializes `current_timestamp()` in Data Source V2 relations, so affected queries can complete analysis.

### Data source task metric merging (4.2-migration)

`CustomTaskMetric.mergeWith` sums the two metric values by default. Connector authors must override it for metrics such as maxima, averages, ratios, or gauges that need a different merge rule.

### Data Source V2 catalog DDL and inspection (4.2.0)

Compatible V2 catalogs support persistent view DDL, `CREATE TABLE ... LIKE`, partition descriptions with `DESCRIBE TABLE ... PARTITION`, and parameter details in `DESCRIBE PROCEDURE`. Text output from `DESCRIBE TABLE EXTENDED` for V2 tables and views now uses structured `Catalog`, `Namespace`, and `Table` rows.

### Data Source V2 function catalogs (3.2.0)

A catalog can implement `FunctionCatalog` and return an `UnboundFunction` from `loadFunction(Identifier)`. SQL can invoke the function by catalog-qualified name, for example `SELECT cat.ns.normalize(value) FROM events`. [SPARK-27658](https://issues.apache.org/jira/browse/SPARK-27658), [SPARK-35260](https://issues.apache.org/jira/browse/SPARK-35260)

### Data Source V2 join pushdown (4.1.0)

Data Source V2 connectors can push joins into the source. The Oracle Database, PostgreSQL, MySQL, and SQL Server JDBC connectors support this capability.

### Data Source V2 metadata columns (3.1.1)

A V2 connector can implement `SupportsMetadataColumns` and return its queryable metadata columns from `metadataColumns()`, separately from its table schema. [SPARK-31255](https://issues.apache.org/jira/browse/SPARK-31255)

### Data Source V2 partition management (3.1.1)

A V2 table implementing `SupportsPartitionManagement` can handle SQL commands such as `ALTER TABLE events ADD PARTITION (region = 'us')` and `ALTER TABLE events DROP PARTITION (region = 'us')`. [SPARK-31694](https://issues.apache.org/jira/browse/SPARK-31694), [SPARK-32512](https://issues.apache.org/jira/browse/SPARK-32512)

### Data Source V2 partition transforms (4.0.0)

Partition transforms for V2 table creation live in `functions.partitioning`. In PySpark, import `partitioning` from `pyspark.sql.functions` and pass `partitioning.months("event_time")` to `DataFrameWriterV2.partitionedBy`.

### Data Source V2 predicate pushdown (3.3.0)

A V2 scan builder can implement `SupportsPushDownV2Filters` to receive connector `Predicate` expressions. Return predicates the connector cannot enforce from `pushPredicates` so Spark applies them. [SPARK-36760](https://issues.apache.org/jira/browse/SPARK-36760), [SPARK-37960](https://issues.apache.org/jira/browse/SPARK-37960)

### Data Source V2 runtime filtering (3.2.0)

A scan can implement `SupportsRuntimeFiltering` to declare filterable attributes and receive predicates Spark computes during execution. [SPARK-35779](https://issues.apache.org/jira/browse/SPARK-35779)

### Data Source V2 table constraints (4.1.0)

The Data Source V2 catalog API supports table constraints, allowing catalogs to expose constraints as part of their table interface.

### Data Source V2 transactions (4.2.0)

Data Source V2 connectors can use transaction management to commit multiple operations atomically.

### Data Source V2 write defaults and metrics (4.2.0)

V2 writes honor column `DEFAULT` values. Operation metrics include `numUpdatedRows` and `numCopiedRows` for `UPDATE` and `numDeletedRows` and `numCopiedRows` for `DELETE`, with metrics also available for `INSERT` and insert-only `MERGE`.

### Data Source V2 write requirements (3.2.0)

A connector's `Write` can implement `RequiresDistributionAndOrdering` to declare how input rows must be grouped and sorted before writing. Implement `requiredNumPartitions()` to request a specific number of partitions. [SPARK-33779](https://issues.apache.org/jira/browse/SPARK-33779), [SPARK-23889](https://issues.apache.org/jira/browse/SPARK-23889), [SPARK-34255](https://issues.apache.org/jira/browse/SPARK-34255)

### DataFrame access to V2 metadata columns (3.1.2)

A DataFrame can resolve a named column exposed as metadata by its V2 source. A regular output column with the same name takes precedence. [SPARK-34547](https://issues.apache.org/jira/browse/SPARK-34547), [SPARK-34555](https://issues.apache.org/jira/browse/SPARK-34555)

### Delta-based updates and merges for V2 connectors (3.5.0)

A row-level operation that implements `SupportsDelta` can handle `UPDATE` and `MERGE` with row deltas. Override `representUpdateAsDeleteAndInsert()` to return `true` when the connector needs each update expressed as delete and insert records. [SPARK-43324](https://issues.apache.org/jira/browse/SPARK-43324), [SPARK-43885](https://issues.apache.org/jira/browse/SPARK-43885), [SPARK-43775](https://issues.apache.org/jira/browse/SPARK-43775)

### Determinism of Data Source V2 functions (3.2.1)

Spark honors the determinism flag declared by a Data Source V2 function, so query planning treats a function declared nondeterministic accordingly. [SPARK-37957](https://issues.apache.org/jira/browse/SPARK-37957)

### Direct binding for V2 routines (4.2.0-update-2)

Data Source V2 adds `SimpleProcedure` and `SimpleFunction` for routines that can supply their bound implementation directly. A procedure using this interface can supply a `BoundProcedure` without custom binding code.

### Dots in V2 partition column names (3.1.2)

V2 `INSERT OVERWRITE` supports partition columns with literal dots. Quote the whole name in the partition specification, as in ``INSERT OVERWRITE TABLE cat.db.events PARTITION (`event.day` = '2026-07-16') SELECT event_id FROM incoming``. [SPARK-34599](https://issues.apache.org/jira/browse/SPARK-34599)

### Generated columns on Data Source V2 writes (2026-10-apache-spark-release-notes)

Data Source V2 writes support generated column values, and Spark passes generated column expressions to V2 connectors.

### Group-based row changes in Data Source V2 (3.3.0)

A table can implement `SupportsRowLevelOperations` to handle `DELETE`, `UPDATE`, and `MERGE` by rewriting affected groups of rows, such as the contents of a file. [SPARK-38625](https://issues.apache.org/jira/browse/SPARK-38625)

### Inner joins on multi-bucketed V2 tables (3.5.3)

Inner joins on multi-bucketed Data Source V2 tables can run in cases that previously failed with an `AssertionError`. [SPARK-49179](https://issues.apache.org/jira/browse/SPARK-49179)

### Literal punctuation in Data Source V2 string filters (3.3.4)

String filters pushed down to Data Source V2 escape single quotes and literal `_` and `%` characters in the generated predicate. For example, `df.filter(df["code"].contains("a'b_%"))` searches for that literal substring when the connector pushes down the filter. [SPARK-46029](https://issues.apache.org/jira/browse/SPARK-46029)

### Managed locations in the V2 session catalog (3.5.3)

`V2SessionCatalog.createTable` honors `TableCatalog.PROP_IS_MANAGED_LOCATION`, so a supplied storage location can be marked as managed by the catalog. [SPARK-49183](https://issues.apache.org/jira/browse/SPARK-49183)

### Non-atomic fallback for staged table writes (3.5.3)

A catalog that supports staged table writes can fall back to a non-atomic write when it cannot stage an operation. [SPARK-49359](https://issues.apache.org/jira/browse/SPARK-49359)

### Purging V2 tables (3.1.1)

A V2 catalog can implement `TableCatalog.purgeTable` to handle `DROP TABLE catalog.db.events PURGE`, which requests immediate deletion of the table’s data. [SPARK-33364](https://issues.apache.org/jira/browse/SPARK-33364)

### Removing properties from V2 namespaces (4.0.0-update-2)

Use `ALTER NAMESPACE catalog_name.analytics UNSET PROPERTIES ('owner_team')` to remove a property from a namespace in a V2 catalog. [SPARK-48668](https://issues.apache.org/jira/browse/SPARK-48668)

### Reporting scan ordering in Data Source V2 (3.4.0)

A V2 scan can implement `SupportsReportOrdering` and return a `SortOrder[]` from `outputOrdering()` to describe the ordering of rows within its output partitions. [SPARK-38647](https://issues.apache.org/jira/browse/SPARK-38647)

### Storage partition keys for V2 joins (3.3.0)

V2 connectors can implement `HasPartitionKey` on input partitions to report the partition key. Storage-partitioned joins can use compatible partitioning on both sides to avoid repartitioning. [SPARK-37375](https://issues.apache.org/jira/browse/SPARK-37375), [SPARK-37376](https://issues.apache.org/jira/browse/SPARK-37376)

### Table summaries in Data Source V2 (4.1.0-update-2)

V2 catalogs can expose table summaries through `TableCatalog.listTableSummaries`, giving clients a way to enumerate tables with summary metadata. [SPARK-52109](https://issues.apache.org/jira/browse/SPARK-52109)

### Task IDs in Data Source V2 batch writes (3.5.2)

`DataWriterFactory.createWriter` receives a distinct task ID for each attempt, so a custom writer can use the ID to keep retry staging paths separate. [SPARK-48484](https://issues.apache.org/jira/browse/SPARK-48484)

### Transforming V2 `DESCRIBE` results (3.1.2)

The DataFrames returned by V2 `DESCRIBE TABLE` and `DESCRIBE NAMESPACE` support adding and dropping columns with `withColumn` and `drop`. [SPARK-34561](https://issues.apache.org/jira/browse/SPARK-34561), [SPARK-34577](https://issues.apache.org/jira/browse/SPARK-34577)

### V1 and V2 functions in a session catalog extension (4.2.0-update-2)

A `DelegatingCatalogExtension` configured as the session catalog can resolve both V1 and V2 functions.

### V2 partition statistics predicates (4.2.0)

`PartitionPredicate` supports nested partition columns and can be used in runtime filters and metadata-only deletes.

### V2 tables in views created from plans (4.1.0-update-2)

Spark reloads the underlying Data Source V2 tables each time it accesses a view created from a plan. [SPARK-53924](https://issues.apache.org/jira/browse/SPARK-53924)

### Write intent in `TableCatalog.loadTable` (3.5.3)

Spark can indicate to a Data Source V2 catalog that a `loadTable` call is part of a write. [SPARK-49246](https://issues.apache.org/jira/browse/SPARK-49246)

## Datetime rebasing across file formats

### Legacy datetime rebasing keys (4.0-migration)

Drop `legacy.` from the configuration names for Parquet `int96RebaseModeInRead`, `int96RebaseModeInWrite`, and `datetimeRebaseModeInWrite`, and for Avro `datetimeRebaseModeInRead` and `datetimeRebaseModeInWrite`. For example, use `spark.sql.parquet.int96RebaseModeInRead` in place of `spark.sql.legacy.parquet.int96RebaseModeInRead`.

### Per-read datetime rebasing (3.2.0)

Set `.option("datetimeRebaseMode", "LEGACY")` on a Parquet or Avro reader to rebase dates and timestamps written with the legacy calendar. For Parquet INT96 timestamps, use `.option("int96RebaseMode", "LEGACY")`. [SPARK-34377](https://issues.apache.org/jira/browse/SPARK-34377), [SPARK-34404](https://issues.apache.org/jira/browse/SPARK-34404)

## Files, paths, partitions, and write options

### Binary partition values in vectorized reads (2.4.8)

Vectorized reads return the correct values for binary partition columns. [SPARK-33593](https://issues.apache.org/jira/browse/SPARK-33593)

### Case-insensitive reader and writer options (2.4.7)

`DataFrameReader` and `DataFrameWriter` treat option keys case-insensitively. In chained calls such as `.option("mergeSchema", "false").option("MERGESCHEMA", "true")`, the later value takes effect. (SPARK-32364, SPARK-32377)

### Columns shared by file and partition schemas (2.3.0)

When a data source table has a column in both schemas, Spark infers the file schema at read time and excludes the overlapping column from it. Queries return the value from the partition for that column.

### Constant expressions in table options (3.5.0)

Values in `CREATE TABLE` and `REPLACE TABLE` options can be constant expressions. For example, `CREATE TABLE events (id BIGINT) USING parquet OPTIONS (path = concat('/data/', 'events'))` computes the option value when Spark analyzes the statement. [SPARK-43529](https://issues.apache.org/jira/browse/SPARK-43529)

### Corrupt-file handling for InternalError (4.1-migration)

Corrupt-file handling now covers `java.lang.InternalError` during file reads when `spark.sql.files.ignoreCorruptFiles=true` or the data source option `ignoreCorruptFiles=true` is set.

### Data source short names (1.5.0)

External data sources can implement `DataSourceRegister` to expose a short provider name for use in place of a fully qualified class name. [SPARK-9486](https://issues.apache.org/jira/browse/SPARK-9486)

### Decoded catalog storage locations (3.5.6)

`CatalogStorageFormat.locationUri` exposes the decoded storage location URI. Use the decoded form when comparing locations retrieved from catalog metadata.

### Default Hadoop file output committer algorithm (3.0.2)

Spark defaults to `spark.hadoop.mapreduce.fileoutputcommitter.algorithm.version=1`. To keep using algorithm 2, submit with `--conf spark.hadoop.mapreduce.fileoutputcommitter.algorithm.version=2`. [SPARK-33019](https://issues.apache.org/jira/browse/SPARK-33019)

### External sources as SQL temporary tables (1.2.0)

The new Spark SQL data-source API lets providers expose external data as temporary tables and push query predicates down to the source. [SPARK-3247](https://issues.apache.org/jira/browse/SPARK-3247)

### File block metadata (3.5.0)

Project `_metadata.file_block_start` and `_metadata.file_block_length` to identify the block of a file that a row came from. For example, use `spark.read.parquet(path).select("_metadata.file_block_start", "_metadata.file_block_length")`. [SPARK-42423](https://issues.apache.org/jira/browse/SPARK-42423)

### File metadata on partitioned tables (3.3.1)

Queries can select file metadata from partitioned file tables, as in `SELECT _metadata.file_path FROM events`. [SPARK-39806](https://issues.apache.org/jira/browse/SPARK-39806)

### File size estimates for data source tables (3.0.0)

With `spark.sql.statistics.fallBackToHdfs=true`, Spark can use filesystem sizes to estimate the size of a data source table when catalog statistics are missing. [SPARK-25474](https://issues.apache.org/jira/browse/SPARK-25474)

### File source write behavior (4.2.0)

Write-level options take precedence over session settings, and V1 file-source table inserts can enforce `NOT NULL` constraints. Dynamic partition overwrite with `PathOutputCommitProtocol` replaces the affected partitions on `INSERT OVERWRITE`.

### Filtering file paths by segment (2026-10-apache-spark-release-notes)

Use the `ignoredPathSegmentRegex` data source option to exclude paths based on a matching segment.

### Glob metacharacters in LibSVM paths (2.4.8)

LibSVM can load files whose resolved paths contain glob metacharacters. [SPARK-32815](https://issues.apache.org/jira/browse/SPARK-32815)

### Hadoop filesystem settings in data source options (2.4.7)

Spark applies Hadoop filesystem settings passed as data source options. For example, `spark.read.option("fs.s3a.endpoint", "s3.example.com").parquet("s3a://bucket/events")` supplies the endpoint for that read. (SPARK-31935)

### Hadoop input formats for non-filesystem stores (0.3)

Use `SparkContext.hadoopRDD` with a Hadoop input format to read from stores such as HBase and Hypertable.

### Hadoop output formats that implement `Configurable` (0.9.1)

Spark can write through Hadoop `OutputFormat` implementations that implement `Configurable`, including HBase’s `TableOutputFormat`.

### Job setup for file writes (3.3.4)

Spark calls the file commit protocol's `setupJob` before executing the query plan for a file write. Custom committers can initialize job state before the query runs. [SPARK-43327](https://issues.apache.org/jira/browse/SPARK-43327)

### New Hadoop MapReduce formats (0.5.0)

Spark can read and write storage formats that use the newer Hadoop MapReduce API.

### Partition discovery at a leaf path (1.6.0)

Spark discovers partition columns from directories below the read path. Set `basePath` to the table root to retain `x` as a partition column when reading only `x=1`. [SPARK-11678](https://issues.apache.org/jira/browse/SPARK-11678)

```python
rows = sqlContext.read.option("basePath", "/my/data").parquet("/my/data/x=1")
```

### Partitioned data sources (1.4.0)

Spark SQL's data-source API supports partitioned datasets. [SPARK-5947](https://issues.apache.org/jira/browse/SPARK-5947)

### Per-reference table options in SQL (4.0.0)

Use `WITH OPTIONS` on the table reference to supply source options in SQL, as in `SELECT * FROM csv_events WITH OPTIONS (delimiter = '|')`.

### Public SQL types for custom inputs (1.1.0)

Use the public Spark SQL types API to construct an explicit schema for records from a custom source and create a `SchemaRDD`. [Spark SQL 1.1 schema guide](http://spark.apache.org/docs/1.1.0/sql-programming-guide.html#programmatically-specifying-the-schema)

### Query options on file-source tables (4.0-migration)

File-source table reads honor per-query options such as delimiters. Set `spark.sql.legacy.readFileSourceTableCacheIgnoreOptions=true` to reuse the first cached plan regardless of later option changes.

### Reading files inside archives (2026-10-apache-spark-release-notes)

Opt-in archive reads cover CSV, JSON, XML, text, and Avro in tar, CSV, JSON, text, and XML in ZIP, and also support 7z plus Parquet and ORC archive reads. Use `archivePathFilter` to select entries inside the archive, and use `wholeFile` to control archive handling in the `binaryFile` source. [Archive reads](https://spark.apache.org/releases/spark-release-4-3-0.html#reading-from-archives-opt-in)

### Reading Hadoop archives (3.5.1)

`DataFrameReader` accepts paths to files inside Hadoop archives. For example, `spark.read.parquet("har:///data/events.har/part-00000.parquet")` reads a Parquet file in an archive on the default Hadoop filesystem. [SPARK-39910](https://issues.apache.org/jira/browse/SPARK-39910)

### Repeated write partition columns (2.4.7)

Pass each column once to `DataFrameWriter.partitionBy`. Spark 2.4.7 fixes the behavior where repeating a column could create extra nested partition directories for that column. (SPARK-31968)

### S3A Magic Committer (4.1-migration)

Spark uses Hadoop's Magic Committer for all S3A buckets by default. Set `spark.hadoop.fs.s3a.committer.magic.enabled=false` to disable it.

### S3N signing after the SDK upgrade (3.0.0)

On Hadoop 2.7.3, the SDK upgrade to 1.11.655 can cause HTTP 403 responses for S3N paths containing `+` or for requests signed with Signature V2. Configure Signature V4 and the bucket endpoint, or switch the path to `s3a://`. [SPARK-30968](https://issues.apache.org/jira/browse/SPARK-30968)

### Saving distributed datasets through Hadoop (0.3)

Spark can save distributed datasets to Hadoop-supported destinations including HDFS, S3, and Hypertable. For text output to HDFS, use `spark.parallelize(1 to 100).saveAsTextFile("hdfs://namenode:8020/results/numbers")`.

### Skipping invalid partition paths (4.0.0-update-2)

Set the file reader option `ignoreInvalidPartitionPaths=true` to skip paths with invalid partition layouts. For example, use `spark.read.option("ignoreInvalidPartitionPaths", True).parquet(path)`. [SPARK-48649](https://issues.apache.org/jira/browse/SPARK-48649)

### Spark SQL alpha inputs (1.0.0)

The Spark SQL alpha can load structured data from Hive or Parquet or attach a schema to an existing RDD. You can use SQL queries and RDD operations in the same application.

### SQL file-read settings and hard failures (4.0-migration)

SQL table reads use `spark.sql.files.ignoreCorruptFiles` and `spark.sql.files.ignoreMissingFiles` in place of the corresponding `spark.files.*` settings. `org.apache.hadoop.security.AccessControlException` and `org.apache.hadoop.hdfs.BlockMissingException` fail the task even when `ignoreCorruptFiles` is enabled.

### Table writes through the data-source API (1.3.0)

Spark SQL can write tables through the data-source API when the provider supports writes. [SPARK-5658](https://issues.apache.org/jira/browse/SPARK-5658)

### Typed partition values (3.3.2)

Spark SQL correctly converts partition values declared as `TINYINT`, `SMALLINT`, or `FLOAT`. [SPARK-40212](https://issues.apache.org/jira/browse/SPARK-40212)

### Underscores in data-source option names (1.4.1)

Spark SQL again accepts underscores in option names in a data-source `OPTIONS` clause, such as `OPTIONS (option_name 'value')`. [SPARK-8329](https://issues.apache.org/jira/browse/SPARK-8329)

### VARIANT defaults and file formats (4.1.0)

`VARIANT` is enabled by default, and the colon operator selects a field, as in `SELECT parse_json('{"id":7}'):id`. CSV and XML scans accept `VARIANT`, and the Parquet reader recognizes the Parquet Variant logical type while the writer can infer a shredding schema.

### Writer options on V1 fallback (3.2.2)

When `DataFrameWriterV2` falls back to V1 to create a table, Spark persists options set with `.option(...)` as table storage properties. [SPARK-39543](https://issues.apache.org/jira/browse/SPARK-39543)

### Zstandard-compressed file inputs (4.1.0-update-2)

Spark's file-source reader supports Zstandard-compressed input files. [SPARK-52482](https://issues.apache.org/jira/browse/SPARK-52482)

## JDBC mappings, catalogs, and connectivity

### Boolean expressions in SQL Server JDBC conditionals (3.5.4)

The SQL Server JDBC dialect handles boolean expressions in pushed-down `CASE WHEN` expressions. [SPARK-50087](https://issues.apache.org/jira/browse/SPARK-50087)

### Character lengths in JDBC catalogs (3.5.0)

A JDBC-backed V2 catalog can create fixed- and variable-length character columns. With a catalog named `pg`, use `CREATE TABLE pg.public.events (code CHAR(4), label VARCHAR(100))`. [SPARK-42904](https://issues.apache.org/jira/browse/SPARK-42904)

### Date and timestamp JDBC partitions (2.4.0)

JDBC reads accept date and timestamp columns as `partitionColumn`. For a date column, use `.options(partitionColumn='event_date', lowerBound='2026-07-01', upperBound='2026-08-01', numPartitions='4')` on the JDBC reader. [SPARK-22814](https://issues.apache.org/jira/browse/SPARK-22814)

### DB2 JDBC mappings (4.0-migration)

JDBC reads DB2 `SMALLINT` as `ShortType` and writes Spark `BooleanType` as `BOOLEAN`. Set `spark.sql.legacy.db2.numericMapping.enabled=true` to read `SMALLINT` as `IntegerType` or `spark.sql.legacy.db2.booleanMapping.enabled=true` to write `BooleanType` as `CHAR(1)`.

### Derby JDBC data source (4.2-migration)

Spark deprecates support for the Derby JDBC data source.

### JDBC authentication providers (3.1.1)

JDBC supports Kerberos authentication with the `principal` and `keytab` options and exposes `JdbcConnectionProvider` for custom authentication. Set `spark.sql.sources.disabledJdbcConnProviderList` to a comma-separated list of provider names to disable them. [SPARK-12312](https://issues.apache.org/jira/browse/SPARK-12312), [SPARK-32001](https://issues.apache.org/jira/browse/SPARK-32001), [SPARK-32047](https://issues.apache.org/jira/browse/SPARK-32047)

### JDBC data source (1.3.0)

Spark SQL can read from and write to external relational databases through its JDBC data source. [SPARK-5472](https://issues.apache.org/jira/browse/SPARK-5472)

### JDBC time-of-day values (3.2.0)

Spark still reads JDBC `TIME` as `TimestampType`, with the time portion now preserved across time zones. [SPARK-34357](https://issues.apache.org/jira/browse/SPARK-34357)

### JDBC-backed catalogs (3.1.1)

Register a named JDBC catalog to address remote tables by SQL identifier. For example, set `spark.sql.catalog.pg=org.apache.spark.sql.execution.datasources.v2.jdbc.JDBCTableCatalog` and `spark.sql.catalog.pg.url=jdbc:postgresql://db/app`, then query `SELECT * FROM pg.public.events`. [SPARK-32375](https://issues.apache.org/jira/browse/SPARK-32375)

### MySQL indexes through a JDBC V2 catalog (3.3.0)

On a MySQL-backed JDBC V2 catalog, run `CREATE INDEX events_id_idx ON mysql.app.events (id)` and `DROP INDEX events_id_idx ON mysql.app.events`. [SPARK-36526](https://issues.apache.org/jira/browse/SPARK-36526), [SPARK-36895](https://issues.apache.org/jira/browse/SPARK-36895), [SPARK-36913](https://issues.apache.org/jira/browse/SPARK-36913), [SPARK-36914](https://issues.apache.org/jira/browse/SPARK-36914)

### MySQL JDBC driver (3.5.2)

Spark's MySQL integration switches to MySQL Connector/J. [SPARK-47537](https://issues.apache.org/jira/browse/SPARK-47537)

### MySQL JDBC numeric and bit mappings (4.0-migration)

JDBC reads MySQL `SMALLINT`, `MEDIUMINT UNSIGNED`, and `FLOAT` as `ShortType`, `IntegerType`, and `FloatType` respectively, and writes `ShortType` as `SMALLINT`. Cast explicitly to recover the earlier numeric types (`IntegerType`, `LongType`, and `DoubleType` on reads, and `IntegerType` before writes of short columns), or set `spark.sql.legacy.mysql.bitArrayMapping.enabled=true` to read `BIT(n)` for `n > 1` as `LongType` in place of the new `BinaryType`.

### MySQL JDBC timestamp mapping (4.0-migration)

JDBC reads MySQL `TIMESTAMP` as Spark `TimestampType` regardless of `preferTimestampNTZ`, and writes Spark `TimestampNTZType` as MySQL `DATETIME`. Set `spark.sql.legacy.mysql.timestampNTZMapping.enabled=true` to restore the earlier mappings.

### MySQL unsigned `TINYINT` reads (3.5.2)

JDBC reads preserve MySQL `TINYINT UNSIGNED` values above `127`, up to the type's maximum of `255`. [SPARK-47435](https://issues.apache.org/jira/browse/SPARK-47435)

### Null MySQL bit arrays read as longs (3.4.3)

A nullable MySQL `BIT(n)` column mapped to `LongType` through JDBC preserves SQL nulls. [SPARK-47666](https://issues.apache.org/jira/browse/SPARK-47666)

### Oracle JDBC timestamp writes (4.0-migration)

JDBC writes Spark `TimestampType` as Oracle `TIMESTAMP WITH LOCAL TIME ZONE`. Set `spark.sql.legacy.oracle.timestampMapping.enabled=true` to write `TIMESTAMP`.

### PostgreSQL JDBC bitwise XOR (3.5.4)

Pushed-down bitwise XOR expressions use PostgreSQL's XOR semantics. [SPARK-49695](https://issues.apache.org/jira/browse/SPARK-49695)

### PostgreSQL JDBC fetch size (4.2.0)

PostgreSQL JDBC reads now have a default fetch size so a driver can retrieve results in batches. Set the JDBC reader option `fetchsize` to choose a specific batch size.

### PostgreSQL JDBC timestamp mapping (4.0-migration)

JDBC reads PostgreSQL `TIMESTAMP WITH TIME ZONE` as Spark `TimestampType` regardless of `preferTimestampNTZ`, and writes `TimestampType` as `TIMESTAMP WITH TIME ZONE`. Set `spark.sql.legacy.postgres.datetimeMapping.enabled=true` to restore the earlier mappings.

### Refreshing Kerberos configuration for JDBC (3.1.2)

Add `.option("refreshKrb5Config", "true")` to a Kerberos JDBC read or write to refresh the Kerberos configuration before connecting. [SPARK-35226](https://issues.apache.org/jira/browse/SPARK-35226)

### Selecting a JDBC connection provider (3.3.0)

Set `.option("connectionProvider", provider_name)` on a JDBC reader to select a registered connection provider by name. [SPARK-36163](https://issues.apache.org/jira/browse/SPARK-36163)

### Shared cached tables through JDBC and ODBC (1.1.0)

Run the Spark SQL Thrift server to accept JDBC and ODBC clients. Clients connected to the same server can share cached tables. [Spark SQL 1.1 Thrift server guide](http://spark.apache.org/docs/1.1.0/sql-programming-guide.html#running-the-thrift-jdbc-server)

### SQL Server JDBC read mappings (4.0-migration)

JDBC reads SQL Server `TINYINT` as `ShortType` and `DATETIMEOFFSET` as `TimestampType`. Set `spark.sql.legacy.mssqlserver.numericMapping.enabled=true` for the previous `IntegerType` mapping or `spark.sql.legacy.mssqlserver.datetimeoffsetMapping.enabled=true` for the previous `StringType` mapping.

## Kafka ingestion and offsets

### Committed Kafka records in streaming queries (2.4.0)

For a Kafka streaming source, use `.option('kafka.isolation.level', 'read_committed')` to read only committed records from transactional producers. [SPARK-25005](https://issues.apache.org/jira/browse/SPARK-25005)

### Direct Kafka ingestion (1.3.0)

The direct Kafka API can provide exactly-once ingestion without a receiver write-ahead log. [Spark 1.3 Kafka integration guide](http://spark.apache.org/docs/1.3.0/streaming-kafka-integration.html)

### Direct Kafka ingestion in PySpark (1.4.0)

PySpark streaming applications can use the receiverless Kafka direct API. [SPARK-5946](https://issues.apache.org/jira/browse/SPARK-5946)

### Kafka 0.10 support in Structured Streaming (2.0.2)

In Spark 2.0.2, experimental Structured Streaming can use Kafka 0.10.

### Kafka AvailableNow restart recovery (3.5.7)

A Kafka streaming query using `Trigger.AvailableNow` can resume from its checkpoint and retry an uncommitted batch after a restart.

### Kafka batch reads and writes (2.2.0)

The Kafka connector supports batch reads and can write from both batch DataFrames and streaming queries. Kafka writes take a `value` column of strings or binary values.

```scala
messages.write.format("kafka")
  .option("kafka.bootstrap.servers", "broker:9092")
  .option("topic", "events")
  .save()
```

### Kafka ingestion in Spark Streaming (0.8.1)

This release fixes a concurrency edge case that could cause data loss during Kafka ingestion.

### Kafka offset fetching default (3.4.0)

`spark.sql.streaming.kafka.useDeprecatedOffsetFetching` now defaults to `false`, so the streaming query driver fetches offsets through Kafka's AdminClient. Set it to `true` to use the previous KafkaConsumer-based mechanism. [SPARK-40844](https://issues.apache.org/jira/browse/SPARK-40844)

### Kafka offsets by timestamp (3.0.0)

Set `startingOffsetsByTimestamp` on a Kafka batch or streaming reader and `endingOffsetsByTimestamp` on a batch reader. Both accept epoch milliseconds keyed by topic and partition, as in `.option("startingOffsetsByTimestamp", '{"events":{"0":1594857600000}}')`. [SPARK-26848](https://issues.apache.org/jira/browse/SPARK-26848)

### Kafka read parallelism in batch and V1 streaming (3.0.0)

Kafka batch reads and the V1 streaming source accept `.option("minPartitions", "16")` as a hint to split the read into roughly 16 Spark partitions when there are fewer Kafka topic partitions. [SPARK-30656](https://issues.apache.org/jira/browse/SPARK-30656)

### Kafka starting timestamps with no matching offset (3.2.0)

When a starting timestamp has no matching offset for a Kafka partition, Spark fails by default. Set `.option("startingOffsetsByTimestampStrategy", "latest")` to start that partition at its latest offset. [SPARK-35611](https://issues.apache.org/jira/browse/SPARK-35611)

### Kafka streaming input API (0.7.3)

The Kafka input API for Spark Streaming now supports non-string messages. This is a breaking change for callers of the previous Kafka input API.

### Kafka streams in PySpark (1.3.0)

PySpark applications can now use Kafka as a Spark Streaming input. [SPARK-5047](https://issues.apache.org/jira/browse/SPARK-5047)

### Kafka version and Scala compatibility (1.4.0)

The Spark Streaming Kafka integration supports Kafka `0.8.2.1` and Scala `2.11` builds. [SPARK-2808](https://issues.apache.org/jira/browse/SPARK-2808)

### Minimum Kafka records per streaming trigger (3.2.0)

Set `.option("minOffsetsPerTrigger", "1000")` to let the Kafka source wait for at least 1,000 offsets before triggering a batch. `maxTriggerDelay` bounds the wait when data is arriving slowly. [SPARK-35312](https://issues.apache.org/jira/browse/SPARK-35312)

### Null keys in Kafka Data Source V2 (2.4.3)

The Kafka Data Source V2 reader now handles records with a `NULL` key correctly. [SPARK-27494](https://issues.apache.org/jira/browse/SPARK-27494)

## ORC schemas, filters, and writes

### ANSI intervals in ORC (3.3.0)

The ORC data source can read and write ANSI interval columns, including `INTERVAL YEAR TO MONTH` and `INTERVAL DAY TO SECOND`. [SPARK-36931](https://issues.apache.org/jira/browse/SPARK-36931)

### Case-insensitive ORC filters (3.0.1)

With case-insensitive SQL analysis, ORC can push down a predicate whose column name differs in case from the stored column name. [SPARK-32646](https://issues.apache.org/jira/browse/SPARK-32646)

### Hadoop filesystem options for ORC and LibSVM (2.4.8)

ORC and LibSVM now forward Hadoop settings supplied as data source options to the underlying filesystem. [SPARK-33094](https://issues.apache.org/jira/browse/SPARK-33094), [SPARK-33101](https://issues.apache.org/jira/browse/SPARK-33101)

### Native ORC defaults (2.4.0)

Spark now uses the native ORC reader by default, including for Hive ORC SerDe tables. Set `spark.sql.hive.convertMetastoreOrc=false` to read Hive ORC tables through the Hive SerDe. [SPARK-23456](https://issues.apache.org/jira/browse/SPARK-23456), [SPARK-22279](https://issues.apache.org/jira/browse/SPARK-22279)

### Native ORC reader (2.3.0)

Set `spark.sql.orc.impl=native` to use the vectorized ORC reader in Spark 2.3.

### Null-safe equality in ORC filters (3.5.7)

ORC filter pushdown preserves the results of null-safe equality (`<=>` in SQL and `eqNullSafe` in the DataFrame API).

### ORC filter pushdown (2.4.0)

ORC filter pushdown is enabled by default. Set `spark.sql.orc.filterPushdown=false` to disable it. [SPARK-21783](https://issues.apache.org/jira/browse/SPARK-21783)

### ORC positional schema evolution (3.2.0)

Set the Hadoop property `orc.force.positional.evolution=true` to match ORC fields by position when applying a read schema. This lets a read schema rename fields while retaining their positions. [SPARK-32864](https://issues.apache.org/jira/browse/SPARK-32864)

### ORC write compression (4.0-migration)

`spark.sql.orc.compression.codec` defaults to `zstd`. Set it to `snappy` to keep the previous default for writes.

## Parquet schemas, encoding, and reads

### Calendar rebasing of Parquet timestamps without time zones (3.4.3)

The vectorized Parquet reader preserves `TIMESTAMP_NTZ` values without calendar rebasing, even when the file is read in legacy datetime rebase mode. [SPARK-46466](https://issues.apache.org/jira/browse/SPARK-46466)

### Case sensitivity when merging Parquet schemas (3.5.1)

Parquet schema inference honors `spark.sql.caseSensitive` when merging file schemas. When reading with `mergeSchema=true`, set `spark.sql.caseSensitive=true` to keep fields such as `id` and `ID` distinct. [SPARK-45346](https://issues.apache.org/jira/browse/SPARK-45346)

### Column names in Parquet and ORC (3.3.0)

Parquet reads and writes accept field names with spaces, such as a column named `order total`. ORC also accepts names made entirely of digits, such as `2026`. Quote these identifiers with backticks in SQL. [SPARK-27442](https://issues.apache.org/jira/browse/SPARK-27442), [SPARK-36663](https://issues.apache.org/jira/browse/SPARK-36663)

### Compatibility with Parquet `UNKNOWN` annotations (4.2.0-update-2)

A Parquet compatibility flag lets the reader ignore the `UNKNOWN` logical type annotation and recover its previous type interpretation. [SPARK-56045](https://issues.apache.org/jira/browse/SPARK-56045)

### Complex Parquet map keys (3.1.1)

Parquet tables can store maps with complex key types such as `MAP<STRUCT<id: INT>, STRING>`. [SPARK-32639](https://issues.apache.org/jira/browse/SPARK-32639)

### Hadoop filesystem selection for Parquet (1.3.1)

Spark SQL fixes Hadoop filesystem selection for Parquet paths so reads use the intended filesystem. [SPARK-6330](http://issues.apache.org/jira/browse/SPARK-6330)

### LIKE on external Parquet tables (2.4.6)

Spark 2.4.6 fixes incorrect results from `LIKE` predicates on external tables backed by Parquet. [SPARK-30826](https://issues.apache.org/jira/browse/SPARK-30826)

### Memory limits for dynamic Parquet writes (1.6.0)

If a dynamically partitioned Parquet write runs out of memory, try `--conf spark.memory.fraction=0.4` and set `parquet.memory.pool.ratio` to `0.3` in Hadoop's `core-site.xml`. [SPARK-12546](https://issues.apache.org/jira/browse/SPARK-12546)

### Merging Parquet schemas (1.3.0)

Spark SQL can merge compatible Parquet schemas when reading a dataset, so files written before and after a column was added can be queried together. [SPARK-3851](https://issues.apache.org/jira/browse/SPARK-3851)

### Nested Parquet records and arrays (1.0.1)

Spark SQL can read and write Parquet data containing nested records and arrays. [SPARK-1293](https://issues.apache.org/jira/browse/SPARK-1293), [SPARK-2195](https://issues.apache.org/jira/browse/SPARK-2195), [SPARK-1913](https://issues.apache.org/jira/browse/SPARK-1913), [SPARK-1487](https://issues.apache.org/jira/browse/SPARK-1487)

### Overflow in Parquet row-group filters (3.3.4)

Spark leaves a predicate out of Parquet row-group pruning when converting it to a Parquet filter would overflow. The predicate still applies to the rows Spark reads. [SPARK-46092](https://issues.apache.org/jira/browse/SPARK-46092)

### Parquet arrays with null elements (1.5.0)

Earlier Spark versions cannot read 1.5.0 Parquet output containing null array elements. [SPARK-10434](https://issues.apache.org/jira/browse/SPARK-10434)

### Parquet decimal writes (1.5.0)

Parquet can now store decimal values with precision greater than 18. [SPARK-4176](https://issues.apache.org/jira/browse/SPARK-4176)

### Parquet field-ID matching (4.0.1)

Parquet-to-Spark schema conversion uses Parquet field IDs when field-ID matching is enabled, allowing renamed fields to match by ID.

### Parquet inequalities with a literal on the left (1.1.1)

Parquet filter pushdown preserves the comparison direction when a literal is on the left of an inequality. For example, `5 < amount` selects the same rows as `amount > 5`. [SPARK-4468](https://issues.apache.org/jira/browse/SPARK-4468)

### Parquet INT96 calendar handling (3.1.1)

Set `spark.sql.legacy.parquet.int96RebaseModeInRead=CORRECTED` to read INT96 timestamps without calendar rebasing, or `spark.sql.legacy.parquet.int96RebaseModeInWrite=CORRECTED` to write them without rebasing. [SPARK-33160](https://issues.apache.org/jira/browse/SPARK-33160)

### Parquet metadata caching (1.3.1)

Spark SQL's Parquet data source no longer caches Parquet metadata. [SPARK-6575](http://issues.apache.org/jira/browse/SPARK-6575)

### Parquet nanosecond timestamps as integers (3.2.4)

Spark supports reading Parquet `INT64` columns annotated with `TIMESTAMP(NANOS,true)` as `LongType`, exposing the stored nanosecond integers. [SPARK-40819](https://issues.apache.org/jira/browse/SPARK-40819)

### Parquet output committer under speculation (1.5.0)

Enabling speculative execution prevents Parquet from using `DirectOutputCommitter`, even when the committer is explicitly configured.

### Parquet read defaults (1.5.0)

Predicate pushdown is enabled by default, and schema merging is disabled. Set `spark.sql.parquet.mergeSchema=true` to opt in, but avoid relying on merged nested structs across differing schemas in 1.5.0 because the results can be incorrect. [SPARK-5463](https://issues.apache.org/jira/browse/SPARK-5463), [SPARK-10301](https://issues.apache.org/jira/browse/SPARK-10301)

### Parquet reads on big-endian systems (2.4.7)

Spark 2.4.7 restores correct Parquet reads on big-endian systems such as AIX and big-endian Linux on PowerPC64. (SPARK-31703)

### Parquet struct nullness with missing projected fields (4.1-migration)

When all requested fields of a Parquet struct are missing from the file, the reader uses an additional field present in the file to determine whether the struct is null. Set `spark.sql.legacy.parquet.returnNullStructIfAllFieldsMissing=true` to return a null struct in this case.

### Parquet summary files (2.0.0)

Parquet writes omit summary files by default. Set `parquet.enable.summary-metadata=true` in the Hadoop configuration to write them again.

### Parquet timestamp annotations (3.4.2)

The vectorized Parquet reader checks the logical type annotation before interpreting a physical `INT64` column as a timestamp. [SPARK-45604](https://issues.apache.org/jira/browse/SPARK-45604)

### Parquet timestamp inference and explicit schemas (3.4.3)

`spark.sql.parquet.inferTimestampNTZ.enabled` controls inference from Parquet annotations. The row reader honors an explicit `TIMESTAMP_NTZ` column in the requested schema even when inference is disabled. [SPARK-47368](https://issues.apache.org/jira/browse/SPARK-47368), [SPARK-47370](https://issues.apache.org/jira/browse/SPARK-47370)

### Parquet V1 column-index filtering (3.3.1)

The V1 Parquet reader disables column-index filtering to preserve correct results when a column appears in both the file and partition schemas. [SPARK-39833](https://issues.apache.org/jira/browse/SPARK-39833)

### Parquet VOID columns (4.1.0)

Parquet supports Spark's `NullType` (`VOID` in SQL). A DataFrame with an untyped null column can round-trip through Parquet without casting the column to another type.

### Raw LZ4 compression for Parquet (3.5.0)

Select the raw LZ4 codec with `df.write.option("compression", "lz4_raw").parquet(path)`. [SPARK-43273](https://issues.apache.org/jira/browse/SPARK-43273)

### Reading Parquet written by earlier Spark applications

**1.3.0.** Spark SQL 1.3.0 cannot read Parquet data generated by Spark 1.1. [SPARK-6315](https://issues.apache.org/jira/browse/SPARK-6315)

**1.3.1.** Spark SQL can again read Parquet files written by Spark 1.1.1. [SPARK-6315](http://issues.apache.org/jira/browse/SPARK-6315)

### Row indexes in Parquet metadata (3.4.0)

Project `spark.read.parquet(path).select("_metadata.file_path", "_metadata.row_index")` to identify a row by its zero-based position within its Parquet file. [SPARK-37980](https://issues.apache.org/jira/browse/SPARK-37980)

### Session time zone for Parquet rebasing (3.2.1)

Spark records the write session's time zone in Parquet file metadata for datetime rebasing. This lets a reader rebase values using the writer's session time zone when it differs from the JVM time zone. [SPARK-37705](https://issues.apache.org/jira/browse/SPARK-37705)

### Spark SQL Parquet defaults (1.2.0)

Spark SQL now caches Parquet metadata and uses its native Parquet implementation for Hive metastore Parquet tables by default. Parquet writes default to Gzip, replacing Snappy.

```properties
spark.sql.parquet.cacheMetadata=true
spark.sql.parquet.compression.codec=gzip
spark.sql.hive.convertMetastoreParquet=true
```

### Unsigned Parquet integers (3.2.0)

A Parquet unsigned 32-bit integer maps to Spark `BIGINT`. An unsigned 64-bit integer maps to `DECIMAL(20,0)` so values above the signed 64-bit maximum can be read. [SPARK-34817](https://issues.apache.org/jira/browse/SPARK-34817), [SPARK-34786](https://issues.apache.org/jira/browse/SPARK-34786)

### UTF-8 prefixes in Parquet filters (3.3.3)

Parquet filter pushdown encodes `startsWith` prefixes as UTF-8, so filters such as `col("name").startsWith("é")` can match non-ASCII prefixes correctly. [SPARK-41741](https://issues.apache.org/jira/browse/SPARK-41741)

### Vectorized Parquet reads of delta-length byte arrays (3.5.7)

The vectorized Parquet reader handles affected `DELTA_LENGTH_BYTE_ARRAY` pages that previously raised `ParquetDecodingException` with a `Failed to read X bytes` message.

## Thrift Server and Hive integration

### Beeline commands in background jobs (3.2.3)

Beeline accepts `-e` to execute inline SQL when started as a background job. [SPARK-8731](https://issues.apache.org/jira/browse/SPARK-8731)

### Caching queries that call Hive UDFs (1.2.1)

`CACHE TABLE ... AS SELECT` can cache the results of a query that calls Hive UDFs. [SPARK-5187](https://issues.apache.org/jira/browse/SPARK-5187)

### Concurrent Hive metadata queries (1.2.1)

Spark SQL builds for Hive 0.13 can run concurrent metadata queries. [SPARK-4908](https://issues.apache.org/jira/browse/SPARK-4908)

### Corrupt files with Hive ORC (3.4.4)

The Hive ORC reader honors `ignoreCorruptFiles=true` when schema merging is disabled. [SPARK-49094](https://issues.apache.org/jira/browse/SPARK-49094)

### Data Source V2 metadata in the Thrift Server (2026-10-apache-spark-release-notes)

Set `spark.sql.thriftServer.catalogMetadata.enabled=true` to make JDBC metadata operations on the Thrift Server aware of Data Source V2 catalogs.

### External Hive table creation workaround (1.2.0)

If creating an `EXTERNAL` Hive table raises `FileNotFoundException` in 1.2.0, set `hive.stats.autogather=false` before creating the table. [SPARK-4892](https://issues.apache.org/jira/browse/SPARK-4892)

### Fractional literals in queries migrated from HiveQL (2.0.0)

Under the unified SQL parser, literals such as `1.25` have decimal type. Queries that relied on HiveQL's double literals can use `CAST(1.25 AS DOUBLE)`.

### Geospatial results through Hive and Thrift (4.2.0-update-2)

Spark's Hive integration and Thrift Server can return result sets with `GEOMETRY` and `GEOGRAPHY` columns.

### Hive 0.13 compatibility (1.2.0)

Spark SQL supports Hive 0.13. [SPARK-2706](https://issues.apache.org/jira/browse/SPARK-2706)

### Hive 2.0 and 2.1 metastores (2.2.0)

Spark SQL can read from Hive 2.0 and 2.1 metastores. For example, set `spark.sql.hive.metastore.version=2.1.0` and `spark.sql.hive.metastore.jars=maven` to use Hive 2.1.0 client libraries.

### Hive 3 deadlock in Spark 3.0.1 (3.0.1)

Spark 3.0.1 can deadlock when interacting with Hive 3. The release notes target 3.0.2 for the fix. [SPARK-32779](https://issues.apache.org/jira/browse/SPARK-32779)

### Hive 4.0 metastore compatibility (4.0.0)

Spark supports a Hive 4.0 metastore. The metastore client now honors `hive.thrift.client.maxmessage.size` when communicating with the service.

### Hive aggregates on empty input (2.4.4)

Hive user-defined aggregates return `NULL` on empty input, restoring the behavior Spark 2.4.3 regressed with a `NullPointerException`. [SPARK-27907](https://issues.apache.org/jira/browse/SPARK-27907)

### Hive execution and metastore versions (3.0.0)

Spark's bundled Hive execution libraries move to 2.3.7. Spark SQL can also connect to external Hive 3.0 and 3.1 metastores. [SPARK-31381](https://issues.apache.org/jira/browse/SPARK-31381), [SPARK-27970](https://issues.apache.org/jira/browse/SPARK-27970), [SPARK-24360](https://issues.apache.org/jira/browse/SPARK-24360)

### Hive Metastore 4.1 (4.1.0)

Spark can connect to a Hive Metastore 4.1 service.

### Hive metastore and LLAP dependency (4.0-migration)

Spark requires Hive metastore 2.0.0 or later and removes its bundled `hive-llap-common` dependency. Add the `hive-llap-common` JAR to the classpath if your application relies on it.

### Hive metastore and Parquet schema casing (2.3.2)

Spark 2.3.2 can return incorrect rows when column names in the Hive metastore schema differ in letter case from those in the Parquet schema (SPARK-25206). Check that column-name casing matches in both schemas before relying on query results.

### Hive metastore compatibility (1.5.0)

The bundled Hive dependency moves to 1.2. Spark SQL can connect to metastores running Hive 0.13, 0.14, 1.0/0.14.1, 1.1, or 1.2. [SPARK-6906](https://issues.apache.org/jira/browse/SPARK-6906)

### Hive metastore JARs on HDFS (3.1.1)

Spark can load Hive metastore client JARs from HDFS. Set `spark.sql.hive.metastore.jars=path` and `spark.sql.hive.metastore.jars.path=hdfs:///apps/hive/lib/*.jar`. [SPARK-32852](https://issues.apache.org/jira/browse/SPARK-32852)

### Hive metastore partition pruning (1.5.0)

Set `spark.sql.hive.metastorePartitionPruning=true` to push partition pruning down to the metastore. The setting is off by default. [SPARK-6906](https://issues.apache.org/jira/browse/SPARK-6906)

### Hive output compression (3.4.3)

Hive table writes through the Hive writer honor `hive.exec.compress.output=true`. [SPARK-47187](https://issues.apache.org/jira/browse/SPARK-47187)

### Hive partition listing with dotted values (3.2.2)

Hive-backed tables can list partitions whose values contain a dot even when the partition column name is uppercase. [SPARK-38120](https://issues.apache.org/jira/browse/SPARK-38120)

### Hive script transforms with `ORDER BY` and `LIMIT` (3.1.3)

Hive script transform queries that use both `ORDER BY` and `LIMIT` now return rows from the script output without introducing spurious rows. [SPARK-38075](https://issues.apache.org/jira/browse/SPARK-38075)

### Hive settings in the Spark SQL CLI (2.4.6)

The Spark SQL CLI can ignore settings in `hive-site.xml` and `spark.sql.warehouse.dir` in Spark 2.4.6. [SPARK-31170](https://issues.apache.org/jira/browse/SPARK-31170)

### Hive simple UDFs loaded from JARs (2.4.6)

Spark 2.4.6 fixes a `ClassNotFoundException` that could occur when evaluating a JAR-backed Hive simple UDF after rewriting its expression. [SPARK-31312](https://issues.apache.org/jira/browse/SPARK-31312)

### Hive storage formats for tables created from views (3.2.3)

`CREATE TABLE ... LIKE` honors `STORED AS` when the source is a view, as in `CREATE TABLE target LIKE source_view STORED AS PARQUET`. [SPARK-40829](https://issues.apache.org/jira/browse/SPARK-40829)

### Hive table creation (2.2.0)

With Hive support enabled, `CREATE TABLE events (id BIGINT) USING hive` creates a Hive SerDe table using the data source syntax. To create and populate a Hive table from a DataFrame, use `df.write.format("hive").saveAsTable("events_copy")`.

### Hive table creation after a Thrift error (4.0.1)

A Thrift exception during Hive-compatible table creation now fails the command, preventing creation of a table that Hive cannot read.

### Hive tables backed by HBase (3.2.3)

Spark SQL can query Hive tables whose data is stored in HBase. [SPARK-32380](https://issues.apache.org/jira/browse/SPARK-32380)

### Hive-compatible result value types (1.1.1)

Spark SQL returns Hive-compatible `ColumnValue` types for Spark rows. [SPARK-3704](https://github.com/apache/spark/pull/3704)

### Metastore partitions for native file tables (2.1.0)

Spark now stores partition metadata in the Hive metastore by default for tables in native Spark file formats as well as Hive formats. This enables partition DDL on native file tables. Register existing partitions after upgrading with `MSCK REPAIR TABLE events`. [Spark 2.1 upgrade guide](https://spark.apache.org/docs/2.1.0/sql-programming-guide.html#upgrading-from-spark-sql-20-to-21)

### Native I/O for Hive SerDe tables (3.0.0)

When Spark converts a Hive SerDe table to a native data source for a read, it uses the metastore schema without inferring the file schema. Convertible Hive tables can also use native writers for `CREATE TABLE AS SELECT` and inserts into partitioned tables. [SPARK-27119](https://issues.apache.org/jira/browse/SPARK-27119), [SPARK-25271](https://issues.apache.org/jira/browse/SPARK-25271), [SPARK-28573](https://issues.apache.org/jira/browse/SPARK-28573)

### Parquet decimals after Hive schema changes (2.4.8)

Spark 2.4.8 fixes incorrect decimal values read from Parquet after the decimal precision and scale are changed in the Hive table definition. [SPARK-34212](https://issues.apache.org/jira/browse/SPARK-34212)

### RCFile SerDe (2.1.0)

Spark uses `LazyBinaryColumnarSerDe` for RCFile tables.

### SQL session archives (3.2.0)

Run `ADD ARCHIVE '/tmp/env.zip' '/tmp/config.zip'` to register archives in a SQL session and `LIST ARCHIVES` to list them. `ADD FILE` and `ADD JAR` also accept multiple space-separated paths. [SPARK-34603](https://issues.apache.org/jira/browse/SPARK-34603), [SPARK-35105](https://issues.apache.org/jira/browse/SPARK-35105)

### Thrift Server activity in the History Server (3.0.0)

The History Server's JDBC/ODBC tab can display session and statement activity from SQL Thrift Server event logs. [SPARK-29724](https://issues.apache.org/jira/browse/SPARK-29724), [SPARK-29726](https://issues.apache.org/jira/browse/SPARK-29726)

### Thrift Server column ordinals (4.1-migration)

The Spark Thrift Server's `GetColumns` operation returns one-based `ORDINAL_POSITION` values. Set `spark.sql.legacy.hive.thriftServer.useZeroBasedColumnOrdinalPosition=true` for clients that expect zero-based ordinals.

### Thrift Server metadata authorization (4.2.0-update-2)

With AuthV2 enabled, the Thrift Server applies metadata authorization to `GetPrimaryKeys` and `GetCrossReference` requests.

### Thrift Server session restrictions (2026-10-apache-spark-release-notes)

Thrift Server sessions reject attempts to set JVM system properties, including through `set:hiveconf`.

### Thrift Server string redaction (3.3.0)

Configure `spark.sql.redaction.string.regex` to redact matching strings in the Thrift Server. [SPARK-36400](https://issues.apache.org/jira/browse/SPARK-36400)

### Writing Hive bucketed tables (3.3.0)

Spark can insert into existing Hive bucketed tables using Hive's bucket hash, including Parquet, ORC, and Hive SerDe tables. [SPARK-32709](https://issues.apache.org/jira/browse/SPARK-32709), [SPARK-32712](https://issues.apache.org/jira/browse/SPARK-32712)
