# Data sources, catalogs, and file formats

Guidance is grouped by task. Each attribution identifies the source batch for that behavior.

## Contents

- [JDBC databases, mappings, and providers](#jdbc-databases-mappings-and-providers)
- [Parquet schemas, encodings, and filtering](#parquet-schemas-encodings-and-filtering)
- [ORC schemas, encodings, and filtering](#orc-schemas-encodings-and-filtering)
- [Avro and Protobuf schemas and conversion](#avro-and-protobuf-schemas-and-conversion)
- [JSON, CSV, XML, and text data](#json-csv-xml-and-text-data)
- [Hive metastores, Thrift, and interoperability](#hive-metastores-thrift-and-interoperability)
- [Data Source V2 connectors, writes, and catalogs](#data-source-v2-connectors-writes-and-catalogs)
- [Catalogs, tables, partitions, and write behavior](#catalogs-tables-partitions-and-write-behavior)
- [File readers, paths, archives, and source options](#file-readers-paths-archives-and-source-options)

## JDBC databases, mappings, and providers

### Boolean expressions in SQL Server JDBC conditionals

*Attribution: `3.5.4`.*

The SQL Server JDBC dialect handles boolean expressions in pushed-down `CASE WHEN` expressions. [SPARK-50087](https://issues.apache.org/jira/browse/SPARK-50087)

### Character lengths in JDBC catalogs

*Attribution: `3.5.0`.*

A JDBC-backed V2 catalog can create fixed- and variable-length character columns. With a catalog named `pg`, use `CREATE TABLE pg.public.events (code CHAR(4), label VARCHAR(100))`. [SPARK-42904](https://issues.apache.org/jira/browse/SPARK-42904)

### Date and timestamp JDBC partitions

*Attribution: `2.4.0`.*

JDBC reads accept date and timestamp columns as `partitionColumn`. For a date column, use `.options(partitionColumn='event_date', lowerBound='2026-07-01', upperBound='2026-08-01', numPartitions='4')` on the JDBC reader. [SPARK-22814](https://issues.apache.org/jira/browse/SPARK-22814)

### DB2 JDBC mappings

*Attribution: `4.0-migration`.*

JDBC reads DB2 `SMALLINT` as `ShortType` and writes Spark `BooleanType` as `BOOLEAN`. Set `spark.sql.legacy.db2.numericMapping.enabled=true` to read `SMALLINT` as `IntegerType` or `spark.sql.legacy.db2.booleanMapping.enabled=true` to write `BooleanType` as `CHAR(1)`.

### Derby JDBC data source

*Attribution: `4.2-migration`.*

Spark deprecates support for the Derby JDBC data source.

### JDBC authentication providers

*Attribution: `3.1.1`.*

JDBC supports Kerberos authentication with the `principal` and `keytab` options and exposes `JdbcConnectionProvider` for custom authentication. Set `spark.sql.sources.disabledJdbcConnProviderList` to a comma-separated list of provider names to disable them. [SPARK-12312](https://issues.apache.org/jira/browse/SPARK-12312), [SPARK-32001](https://issues.apache.org/jira/browse/SPARK-32001), [SPARK-32047](https://issues.apache.org/jira/browse/SPARK-32047)

### JDBC data source

*Attribution: `1.3.0`.*

Spark SQL can read from and write to external relational databases through its JDBC data source. [SPARK-5472](https://issues.apache.org/jira/browse/SPARK-5472)

### JDBC time-of-day values

*Attribution: `3.2.0`.*

Spark still reads JDBC `TIME` as `TimestampType`, with the time portion now preserved across time zones. [SPARK-34357](https://issues.apache.org/jira/browse/SPARK-34357)

### JDBC-backed catalogs

*Attribution: `3.1.1`.*

Register a named JDBC catalog to address remote tables by SQL identifier. For example, set `spark.sql.catalog.pg=org.apache.spark.sql.execution.datasources.v2.jdbc.JDBCTableCatalog` and `spark.sql.catalog.pg.url=jdbc:postgresql://db/app`, then query `SELECT * FROM pg.public.events`. [SPARK-32375](https://issues.apache.org/jira/browse/SPARK-32375)

### MySQL indexes through a JDBC V2 catalog

*Attribution: `3.3.0`.*

On a MySQL-backed JDBC V2 catalog, run `CREATE INDEX events_id_idx ON mysql.app.events (id)` and `DROP INDEX events_id_idx ON mysql.app.events`. [SPARK-36526](https://issues.apache.org/jira/browse/SPARK-36526), [SPARK-36895](https://issues.apache.org/jira/browse/SPARK-36895), [SPARK-36913](https://issues.apache.org/jira/browse/SPARK-36913), [SPARK-36914](https://issues.apache.org/jira/browse/SPARK-36914)

### MySQL JDBC numeric and bit mappings

*Attribution: `4.0-migration`.*

JDBC reads MySQL `SMALLINT`, `MEDIUMINT UNSIGNED`, and `FLOAT` as `ShortType`, `IntegerType`, and `FloatType` respectively, and writes `ShortType` as `SMALLINT`. Cast explicitly to recover the earlier numeric types (`IntegerType`, `LongType`, and `DoubleType` on reads, and `IntegerType` before writes of short columns), or set `spark.sql.legacy.mysql.bitArrayMapping.enabled=true` to read `BIT(n)` for `n > 1` as `LongType` in place of the new `BinaryType`.

### MySQL JDBC timestamp mapping

*Attribution: `4.0-migration`.*

JDBC reads MySQL `TIMESTAMP` as Spark `TimestampType` regardless of `preferTimestampNTZ`, and writes Spark `TimestampNTZType` as MySQL `DATETIME`. Set `spark.sql.legacy.mysql.timestampNTZMapping.enabled=true` to restore the earlier mappings.

### MySQL unsigned `TINYINT` reads

*Attribution: `3.5.2`.*

JDBC reads preserve MySQL `TINYINT UNSIGNED` values above `127`, up to the type's maximum of `255`. [SPARK-47435](https://issues.apache.org/jira/browse/SPARK-47435)

### Null MySQL bit arrays read as longs

*Attribution: `3.4.3`.*

A nullable MySQL `BIT(n)` column mapped to `LongType` through JDBC preserves SQL nulls. [SPARK-47666](https://issues.apache.org/jira/browse/SPARK-47666)

### Oracle JDBC timestamp writes

*Attribution: `4.0-migration`.*

JDBC writes Spark `TimestampType` as Oracle `TIMESTAMP WITH LOCAL TIME ZONE`. Set `spark.sql.legacy.oracle.timestampMapping.enabled=true` to write `TIMESTAMP`.

### PostgreSQL JDBC bitwise XOR

*Attribution: `3.5.4`.*

Pushed-down bitwise XOR expressions use PostgreSQL's XOR semantics. [SPARK-49695](https://issues.apache.org/jira/browse/SPARK-49695)

### PostgreSQL JDBC fetch size

*Attribution: `4.2.0`.*

PostgreSQL JDBC reads now have a default fetch size so a driver can retrieve results in batches. Set the JDBC reader option `fetchsize` to choose a specific batch size.

### PostgreSQL JDBC timestamp mapping

*Attribution: `4.0-migration`.*

JDBC reads PostgreSQL `TIMESTAMP WITH TIME ZONE` as Spark `TimestampType` regardless of `preferTimestampNTZ`, and writes `TimestampType` as `TIMESTAMP WITH TIME ZONE`. Set `spark.sql.legacy.postgres.datetimeMapping.enabled=true` to restore the earlier mappings.

### Selecting a JDBC connection provider

*Attribution: `3.3.0`.*

Set `.option("connectionProvider", provider_name)` on a JDBC reader to select a registered connection provider by name. [SPARK-36163](https://issues.apache.org/jira/browse/SPARK-36163)

### Shared cached tables through JDBC and ODBC

*Attribution: `1.1.0`.*

Run the Spark SQL Thrift server to accept JDBC and ODBC clients. Clients connected to the same server can share cached tables. [Spark SQL 1.1 Thrift server guide](http://spark.apache.org/docs/1.1.0/sql-programming-guide.html#running-the-thrift-jdbc-server)

### SQL Server JDBC read mappings

*Attribution: `4.0-migration`.*

JDBC reads SQL Server `TINYINT` as `ShortType` and `DATETIMEOFFSET` as `TimestampType`. Set `spark.sql.legacy.mssqlserver.numericMapping.enabled=true` for the previous `IntegerType` mapping or `spark.sql.legacy.mssqlserver.datetimeoffsetMapping.enabled=true` for the previous `StringType` mapping.


## Parquet schemas, encodings, and filtering

### Calendar rebasing of Parquet timestamps without time zones

*Attribution: `3.4.3`.*

The vectorized Parquet reader preserves `TIMESTAMP_NTZ` values without calendar rebasing, even when the file is read in legacy datetime rebase mode. [SPARK-46466](https://issues.apache.org/jira/browse/SPARK-46466)

### Case sensitivity when merging Parquet schemas

*Attribution: `3.5.1`.*

Parquet schema inference honors `spark.sql.caseSensitive` when merging file schemas. When reading with `mergeSchema=true`, set `spark.sql.caseSensitive=true` to keep fields such as `id` and `ID` distinct. [SPARK-45346](https://issues.apache.org/jira/browse/SPARK-45346)

### Column names in Parquet and ORC

*Attribution: `3.3.0`.*

Parquet reads and writes accept field names with spaces, such as a column named `order total`. ORC also accepts names made entirely of digits, such as `2026`. Quote these identifiers with backticks in SQL. [SPARK-27442](https://issues.apache.org/jira/browse/SPARK-27442), [SPARK-36663](https://issues.apache.org/jira/browse/SPARK-36663)

### Compatibility with Parquet `UNKNOWN` annotations

*Attribution: `4.2.0-update-2`.*

A Parquet compatibility flag lets the reader ignore the `UNKNOWN` logical type annotation and recover its previous type interpretation. [SPARK-56045](https://issues.apache.org/jira/browse/SPARK-56045)

### Complex Parquet map keys

*Attribution: `3.1.1`.*

Parquet tables can store maps with complex key types such as `MAP<STRUCT<id: INT>, STRING>`. [SPARK-32639](https://issues.apache.org/jira/browse/SPARK-32639)

### Hadoop filesystem selection for Parquet

*Attribution: `1.3.1`.*

Spark SQL fixes Hadoop filesystem selection for Parquet paths so reads use the intended filesystem. [SPARK-6330](http://issues.apache.org/jira/browse/SPARK-6330)

### Hive metastore and Parquet schema casing

*Attribution: `2.3.2`.*

Spark 2.3.2 can return incorrect rows when column names in the Hive metastore schema differ in letter case from those in the Parquet schema (SPARK-25206). Check that column-name casing matches in both schemas before relying on query results.

### LIKE on external Parquet tables

*Attribution: `2.4.6`.*

Spark 2.4.6 fixes incorrect results from `LIKE` predicates on external tables backed by Parquet. [SPARK-30826](https://issues.apache.org/jira/browse/SPARK-30826)

### Memory limits for dynamic Parquet writes

*Attribution: `1.6.0`.*

If a dynamically partitioned Parquet write runs out of memory, try `--conf spark.memory.fraction=0.4` and set `parquet.memory.pool.ratio` to `0.3` in Hadoop's `core-site.xml`. [SPARK-12546](https://issues.apache.org/jira/browse/SPARK-12546)

### Merging Parquet schemas

*Attribution: `1.3.0`.*

Spark SQL can merge compatible Parquet schemas when reading a dataset, so files written before and after a column was added can be queried together. [SPARK-3851](https://issues.apache.org/jira/browse/SPARK-3851)

### Nested Parquet records and arrays

*Attribution: `1.0.1`.*

Spark SQL can read and write Parquet data containing nested records and arrays. [SPARK-1293](https://issues.apache.org/jira/browse/SPARK-1293), [SPARK-2195](https://issues.apache.org/jira/browse/SPARK-2195), [SPARK-1913](https://issues.apache.org/jira/browse/SPARK-1913), [SPARK-1487](https://issues.apache.org/jira/browse/SPARK-1487)

### Overflow in Parquet row-group filters

*Attribution: `3.3.4`.*

Spark leaves a predicate out of Parquet row-group pruning when converting it to a Parquet filter would overflow. The predicate still applies to the rows Spark reads. [SPARK-46092](https://issues.apache.org/jira/browse/SPARK-46092)

### Parquet arrays with null elements

*Attribution: `1.5.0`.*

Earlier Spark versions cannot read 1.5.0 Parquet output containing null array elements. [SPARK-10434](https://issues.apache.org/jira/browse/SPARK-10434)

### Parquet decimal writes

*Attribution: `1.5.0`.*

Parquet can now store decimal values with precision greater than 18. [SPARK-4176](https://issues.apache.org/jira/browse/SPARK-4176)

### Parquet decimals after Hive schema changes

*Attribution: `2.4.8`.*

Spark 2.4.8 fixes incorrect decimal values read from Parquet after the decimal precision and scale are changed in the Hive table definition. [SPARK-34212](https://issues.apache.org/jira/browse/SPARK-34212)

### Parquet field-ID matching

*Attribution: `4.0.1`.*

Parquet-to-Spark schema conversion uses Parquet field IDs when field-ID matching is enabled, allowing renamed fields to match by ID.

### Parquet inequalities with a literal on the left

*Attribution: `1.1.1`.*

Parquet filter pushdown preserves the comparison direction when a literal is on the left of an inequality. For example, `5 < amount` selects the same rows as `amount > 5`. [SPARK-4468](https://issues.apache.org/jira/browse/SPARK-4468)

### Parquet INT96 calendar handling

*Attribution: `3.1.1`.*

Set `spark.sql.legacy.parquet.int96RebaseModeInRead=CORRECTED` to read INT96 timestamps without calendar rebasing, or `spark.sql.legacy.parquet.int96RebaseModeInWrite=CORRECTED` to write them without rebasing. [SPARK-33160](https://issues.apache.org/jira/browse/SPARK-33160)

### Parquet metadata caching

*Attribution: `1.3.1`.*

Spark SQL's Parquet data source no longer caches Parquet metadata. [SPARK-6575](http://issues.apache.org/jira/browse/SPARK-6575)

### Parquet nanosecond timestamps as integers

*Attribution: `3.2.4`.*

Spark supports reading Parquet `INT64` columns annotated with `TIMESTAMP(NANOS,true)` as `LongType`, exposing the stored nanosecond integers. [SPARK-40819](https://issues.apache.org/jira/browse/SPARK-40819)

### Parquet output committer under speculation

*Attribution: `1.5.0`.*

Enabling speculative execution prevents Parquet from using `DirectOutputCommitter`, even when the committer is explicitly configured.

### Parquet read defaults

*Attribution: `1.5.0`.*

Predicate pushdown is enabled by default, and schema merging is disabled. Set `spark.sql.parquet.mergeSchema=true` to opt in, but avoid relying on merged nested structs across differing schemas in 1.5.0 because the results can be incorrect. [SPARK-5463](https://issues.apache.org/jira/browse/SPARK-5463), [SPARK-10301](https://issues.apache.org/jira/browse/SPARK-10301)

### Parquet reads on big-endian systems

*Attribution: `2.4.7`.*

Spark 2.4.7 restores correct Parquet reads on big-endian systems such as AIX and big-endian Linux on PowerPC64. (SPARK-31703)

### Parquet struct nullness with missing projected fields

*Attribution: `4.1-migration`.*

When all requested fields of a Parquet struct are missing from the file, the reader uses an additional field present in the file to determine whether the struct is null. Set `spark.sql.legacy.parquet.returnNullStructIfAllFieldsMissing=true` to return a null struct in this case.

### Parquet summary files

*Attribution: `2.0.0`.*

Parquet writes omit summary files by default. Set `parquet.enable.summary-metadata=true` in the Hadoop configuration to write them again.

### Parquet timestamp annotations

*Attribution: `3.4.2`.*

The vectorized Parquet reader checks the logical type annotation before interpreting a physical `INT64` column as a timestamp. [SPARK-45604](https://issues.apache.org/jira/browse/SPARK-45604)

### Parquet timestamp inference and explicit schemas

*Attribution: `3.4.3`.*

`spark.sql.parquet.inferTimestampNTZ.enabled` controls inference from Parquet annotations. The row reader honors an explicit `TIMESTAMP_NTZ` column in the requested schema even when inference is disabled. [SPARK-47368](https://issues.apache.org/jira/browse/SPARK-47368), [SPARK-47370](https://issues.apache.org/jira/browse/SPARK-47370)

### Parquet V1 column-index filtering

*Attribution: `3.3.1`.*

The V1 Parquet reader disables column-index filtering to preserve correct results when a column appears in both the file and partition schemas. [SPARK-39833](https://issues.apache.org/jira/browse/SPARK-39833)

### Parquet VOID columns

*Attribution: `4.1.0`.*

Parquet supports Spark's `NullType` (`VOID` in SQL). A DataFrame with an untyped null column can round-trip through Parquet without casting the column to another type.

### Raw LZ4 compression for Parquet

*Attribution: `3.5.0`.*

Select the raw LZ4 codec with `df.write.option("compression", "lz4_raw").parquet(path)`. [SPARK-43273](https://issues.apache.org/jira/browse/SPARK-43273)

### Reading Parquet written by earlier Spark releases

*Attribution: `1.3.0`.*

Spark SQL 1.3.0 cannot read Parquet data generated by Spark 1.1. [SPARK-6315](https://issues.apache.org/jira/browse/SPARK-6315)

*Attribution: `1.3.1`.*

Spark SQL can again read Parquet files written by Spark 1.1.1. [SPARK-6315](http://issues.apache.org/jira/browse/SPARK-6315)

### Row indexes in Parquet metadata

*Attribution: `3.4.0`.*

Project `spark.read.parquet(path).select("_metadata.file_path", "_metadata.row_index")` to identify a row by its zero-based position within its Parquet file. [SPARK-37980](https://issues.apache.org/jira/browse/SPARK-37980)

### Session time zone for Parquet rebasing

*Attribution: `3.2.1`.*

Spark records the write session's time zone in Parquet file metadata for datetime rebasing. This lets a reader rebase values using the writer's session time zone when it differs from the JVM time zone. [SPARK-37705](https://issues.apache.org/jira/browse/SPARK-37705)

### Spark SQL Parquet defaults

*Attribution: `1.2.0`.*

Spark SQL now caches Parquet metadata and uses its native Parquet implementation for Hive metastore Parquet tables by default. Parquet writes default to Gzip, replacing Snappy.

```properties
spark.sql.parquet.cacheMetadata=true
spark.sql.parquet.compression.codec=gzip
spark.sql.hive.convertMetastoreParquet=true
```

### Unsigned Parquet integers

*Attribution: `3.2.0`.*

A Parquet unsigned 32-bit integer maps to Spark `BIGINT`. An unsigned 64-bit integer maps to `DECIMAL(20,0)` so values above the signed 64-bit maximum can be read. [SPARK-34817](https://issues.apache.org/jira/browse/SPARK-34817), [SPARK-34786](https://issues.apache.org/jira/browse/SPARK-34786)

### UTF-8 prefixes in Parquet filters

*Attribution: `3.3.3`.*

Parquet filter pushdown encodes `startsWith` prefixes as UTF-8, so filters such as `col("name").startsWith("é")` can match non-ASCII prefixes correctly. [SPARK-41741](https://issues.apache.org/jira/browse/SPARK-41741)

### Vectorized Parquet reads of delta-length byte arrays

*Attribution: `3.5.7`.*

The vectorized Parquet reader handles affected `DELTA_LENGTH_BYTE_ARRAY` pages that previously raised `ParquetDecodingException` with a `Failed to read X bytes` message.


## ORC schemas, encodings, and filtering

### ANSI intervals in ORC

*Attribution: `3.3.0`.*

The ORC data source can read and write ANSI interval columns, including `INTERVAL YEAR TO MONTH` and `INTERVAL DAY TO SECOND`. [SPARK-36931](https://issues.apache.org/jira/browse/SPARK-36931)

### Case-insensitive ORC filters

*Attribution: `3.0.1`.*

With case-insensitive SQL analysis, ORC can push down a predicate whose column name differs in case from the stored column name. [SPARK-32646](https://issues.apache.org/jira/browse/SPARK-32646)

### Corrupt files with Hive ORC

*Attribution: `3.4.4`.*

The Hive ORC reader honors `ignoreCorruptFiles=true` when schema merging is disabled. [SPARK-49094](https://issues.apache.org/jira/browse/SPARK-49094)

### Hadoop filesystem options for ORC and LibSVM

*Attribution: `2.4.8`.*

ORC and LibSVM now forward Hadoop settings supplied as data source options to the underlying filesystem. [SPARK-33094](https://issues.apache.org/jira/browse/SPARK-33094), [SPARK-33101](https://issues.apache.org/jira/browse/SPARK-33101)

### Native ORC defaults

*Attribution: `2.4.0`.*

Spark now uses the native ORC reader by default, including for Hive ORC SerDe tables. Set `spark.sql.hive.convertMetastoreOrc=false` to read Hive ORC tables through the Hive SerDe. [SPARK-23456](https://issues.apache.org/jira/browse/SPARK-23456), [SPARK-22279](https://issues.apache.org/jira/browse/SPARK-22279)

### Native ORC reader

*Attribution: `2.3.0`.*

Set `spark.sql.orc.impl=native` to use the vectorized ORC reader in Spark 2.3.

### Null-safe equality in ORC filters

*Attribution: `3.5.7`.*

ORC filter pushdown preserves the results of null-safe equality (`<=>` in SQL and `eqNullSafe` in the DataFrame API).

### ORC filter pushdown

*Attribution: `2.4.0`.*

ORC filter pushdown is enabled by default. Set `spark.sql.orc.filterPushdown=false` to disable it. [SPARK-21783](https://issues.apache.org/jira/browse/SPARK-21783)

### ORC positional schema evolution

*Attribution: `3.2.0`.*

Set the Hadoop property `orc.force.positional.evolution=true` to match ORC fields by position when applying a read schema. This lets a read schema rename fields while retaining their positions. [SPARK-32864](https://issues.apache.org/jira/browse/SPARK-32864)

### ORC write compression

*Attribution: `4.0-migration`.*

`spark.sql.orc.compression.codec` defaults to `zstd`. Set it to `snappy` to keep the previous default for writes.


## Avro and Protobuf schemas and conversion

### Avro conversion in SQL

*Attribution: `4.0.0-update-2`.*

Use `to_avro` and `from_avro` as SQL functions to convert a value to or from Avro binary. For example, `SELECT from_avro(to_avro('ok'), '"string"')` round-trips a string. [SPARK-48545](https://issues.apache.org/jira/browse/SPARK-48545)

### Avro decimal decoding

*Attribution: `2.4.8`.*

The Avro reader uses the file schema to decode decimal values. [SPARK-34229](https://issues.apache.org/jira/browse/SPARK-34229)

### Avro positional schema matching

*Attribution: `3.2.0`.*

When supplying an Avro schema, set `.option("positionalFieldMatching", "true")` to match Spark and Avro fields by position. The default matches by name. [SPARK-34365](https://issues.apache.org/jira/browse/SPARK-34365)

### Avro schema URL schemes

*Attribution: `2026-10-apache-spark-release-notes`.*

The Avro `schemaUrl` option is subject to a URI-scheme allowlist. [Avro schema URL schemes](https://issues.apache.org/jira/browse/SPARK-59329)

### Avro specific types

*Attribution: `1.0.0`.*

Spark upgrades to Avro 1.7.6 and supports Avro's specific types.

### Avro union field prefixes

*Attribution: `4.0.0`.*

Set the Avro reader options `enableStableIdentifiersForUnionType=true` and `stableIdentifierPrefixForUnionType=union_` to give the fields representing union branches stable, type-derived names with a custom prefix.

### Case preservation in Avro union fields

*Attribution: `3.5.2`.*

With `enableStableIdentifiersForUnionType=true`, the Avro reader preserves the case of union branch names in the resulting Spark schema. This affects field references when `spark.sql.caseSensitive=true`. [SPARK-47904](https://issues.apache.org/jira/browse/SPARK-47904)

### Default values in Avro schema parsing

*Attribution: `3.3.1`.*

Spark parses Avro schemas with field-default validation disabled. Schemas with defaults that previously failed validation can pass schema parsing. [SPARK-39775](https://issues.apache.org/jira/browse/SPARK-39775)

### Empty structs in Protobuf serialization

*Attribution: `3.4.2`.*

`to_protobuf` can serialize an empty Spark struct to a Protobuf message with no fields. [SPARK-44479](https://issues.apache.org/jira/browse/SPARK-44479)

### Null results from permissive Protobuf decoding

*Attribution: `3.4.3`.*

With `mode=PERMISSIVE`, `from_protobuf` returns a null result when deserialization fails. For example, use `from_protobuf("value", "Event", "events.desc", {"mode": "PERMISSIVE"})` to decode a binary column with an existing descriptor. [SPARK-46275](https://issues.apache.org/jira/browse/SPARK-46275)

### Protobuf descriptor bytes in PySpark

*Attribution: `3.5.0`.*

Pass a serialized descriptor set directly to `from_protobuf` or `to_protobuf` through `binaryDescriptorSet`. For example, use `from_protobuf("payload", "Event", binaryDescriptorSet=descriptor_bytes)`. [SPARK-43799](https://issues.apache.org/jira/browse/SPARK-43799)

### Recursive Protobuf schemas

*Attribution: `3.4.0`.*

When decoding Protobuf messages with recursive fields, bound the expansion in the Spark schema with `recursive.fields.max.depth`. With the Spark Protobuf module available, use `from_protobuf("value", "Event", "events.desc", {"recursive.fields.max.depth": "2"})` from `pyspark.sql.protobuf.functions` to allow one level of recursion. [SPARK-40654](https://issues.apache.org/jira/browse/SPARK-40654), [SPARK-41396](https://issues.apache.org/jira/browse/SPARK-41396)

### Writing complex Avro unions

*Attribution: `3.5.0`.*

Supply the target Avro schema with `df.write.format("avro").option("avroSchema", schema_json).save(path)`. For a complex union such as `["string", "int"]`, supply a Spark struct whose `member0` and `member1` fields correspond to the branches, and populate one field per non-null value. [SPARK-25050](https://issues.apache.org/jira/browse/SPARK-25050)


## JSON, CSV, XML, and text data

### Binary columns in CSV

*Attribution: `3.5.0`.*

CSV rejects `BINARY` columns in the schema. Encode binary payloads as text before writing, for example with `df.withColumn("payload", F.base64("payload")).write.csv(path)`, where `F` is `pyspark.sql.functions`. [SPARK-42237](https://issues.apache.org/jira/browse/SPARK-42237)

### Binary columns in CSV writes

*Attribution: `4.0.0-update-2`.*

CSV writes accept binary columns directly. Set `spark.sql.binaryOutputStyle` to choose their text representation, for example `SET spark.sql.binaryOutputStyle=BASE64`. [SPARK-48807](https://issues.apache.org/jira/browse/SPARK-48807), [SPARK-48602](https://issues.apache.org/jira/browse/SPARK-48602)

### Binary XML output

*Attribution: `4.0.1`.*

The XML writer accepts `BinaryType` values.

### Binary XML reads

*Attribution: `4.1.0`.*

The XML reader can read fields as `BinaryType`, completing the round trip for binary fields written as XML.

### Column pruning in multiline CSV

*Attribution: `3.4.3`.*

With `spark.read.option("multiLine", True).csv(path)`, Spark parses all columns even if the query projects only a subset. The CSV parser's column pruning setting applies to single-line reads. [SPARK-46862](https://issues.apache.org/jira/browse/SPARK-46862)

### Counting CSV rows in `DROPMALFORMED` mode

*Attribution: `2.4.5`.*

Calling `.count()` on a CSV DataFrame read with `.option("mode", "DROPMALFORMED")` excludes malformed records. [SPARK-29101](https://issues.apache.org/jira/browse/SPARK-29101)

### CSV and JSON date and timestamp formats

*Attribution: `2.1.0`.*

CSV and JSON writes now emit ISO 8601 strings for dates and timestamps by default. Set `dateFormat` or `timestampFormat` to control the corresponding representation, for example `df.write.option("dateFormat", "yyyy/MM/dd").json("/data/events")`.

### CSV column pruning and malformed records

*Attribution: `2.4.0`.*

The CSV reader parses only the columns required by the query, so projecting fewer columns can change which records are treated as malformed. Set `spark.sql.csv.parser.columnPruning.enabled=false` to parse all columns. [SPARK-24244](https://issues.apache.org/jira/browse/SPARK-24244)

### CSV header validation

*Attribution: `2.4.0`.*

Use `spark.read.schema(schema).option('header', 'true').option('enforceSchema', 'false').csv(path)` to check header names against schema fields in column order. The default `enforceSchema=true` applies the schema by position and skips header-name validation. [SPARK-23786](https://issues.apache.org/jira/browse/SPARK-23786)

### CSV null output

*Attribution: `3.3.0`.*

CSV writes emit null values as unquoted empty fields by default. Set `.option("nullValue", "NULL")` on the writer and reader to use an explicit null marker. [SPARK-37575](https://issues.apache.org/jira/browse/SPARK-37575)

### CSV output file extensions

*Attribution: `4.0.0`.*

Set the CSV writer’s `extension` option to change the output filename suffix. For tab-separated files, use `df.write.option("sep", "\t").option("extension", "tsv").csv(path)`.

### CSV projections with corrupt records

*Attribution: `3.3.1`.*

CSV reads support selecting the corrupt-record column alongside data columns with column pruning enabled. For a table whose schema declares `_corrupt_record`, use a projection such as `SELECT id, _corrupt_record FROM events_csv`. [SPARK-40468](https://issues.apache.org/jira/browse/SPARK-40468)

### CSV reader limit for explicit CRLF separators

*Attribution: `3.0.3`.*

Setting `lineSep` to the two-character Windows separator `\r\n` can fail with `lineSep can contain only 1 character`. [SPARK-34529](https://issues.apache.org/jira/browse/SPARK-34529)

### Date inference in CSV reads

*Attribution: `3.4.0`.*

CSV schema inference can infer `DateType` for date strings. Set `spark.read.option("inferSchema", True).option("preferDate", False).csv(path)` to retain the previous inference behavior. [SPARK-39469](https://issues.apache.org/jira/browse/SPARK-39469)

### Default datetime parsing in CSV and JSON

*Attribution: `3.3.0`.*

When a read supplies no explicit datetime format, CSV and JSON use SQL cast rules to parse dates and timestamps. [SPARK-36418](https://issues.apache.org/jira/browse/SPARK-36418), [SPARK-36536](https://issues.apache.org/jira/browse/SPARK-36536)

### Embedded arrays in JSON scans

*Attribution: `2026-10-apache-spark-release-notes`.*

Pass `.option("explodeEmbeddedArray", "true")` to a JSON reader to emit elements from embedded arrays during the scan.

### Escaping non-ASCII JSON output

*Attribution: `3.2.0`.*

Use `df.write.option("writeNonAsciiCharacterAsCodePoint", "true").json(path)` to emit non-ASCII characters as Unicode escapes. [SPARK-35047](https://issues.apache.org/jira/browse/SPARK-35047)

### Externally added JSON files

*Attribution: `1.5.0`.*

For a persistent JSON table, run `REFRESH TABLE events` or call `hiveContext.refreshTable("events")` after another application adds files. Recreate a DataFrame that reads the JSON dataset directly so it includes the new files.

### JSON arrays in permissive struct reads

*Attribution: `3.4.2`.*

In `PERMISSIVE` mode, a JSON array encountered where the schema expects a struct can be captured in the corrupt-record column. [SPARK-44079](https://issues.apache.org/jira/browse/SPARK-44079)

### JSON catalog command output

*Attribution: `2026-10-apache-spark-release-notes`.*

`SHOW TABLES`, `SHOW TABLE EXTENDED`, and `SHOW PARTITIONS` accept `AS JSON` for machine-readable output, as in `SHOW TABLES AS JSON;`.

### JSON date and timestamp writes

*Attribution: `1.5.0`.*

Spark 1.5.0 cannot write timestamp columns to JSON. It writes date values as strings containing a count of days since 1970-01-01. [SPARK-10441](https://issues.apache.org/jira/browse/SPARK-10441), [SPARK-10495](https://issues.apache.org/jira/browse/SPARK-10495)

### JSON input size

*Attribution: `4.0.1`.*

Spark restores support for reading JSON without a JSON size limit.

### JSON primitive type inference

*Attribution: `1.6.0`.*

Set `primitivesAsString` to `true` to infer JSON primitive values as strings. The option defaults to `false`. [SPARK-10947](https://issues.apache.org/jira/browse/SPARK-10947)

```python
events = sqlContext.read.option("primitivesAsString", "true").json("events.json")
```

### JSON schema inference

*Attribution: `1.4.0`.*

Spark 1.4.0 changes JSON schema inference unintentionally. An explicit schema bypasses inference. [SPARK-8093](https://issues.apache.org/jira/browse/SPARK-8093)

### Line separators in CSV functions

*Attribution: `3.2.2`.*

`from_csv` and `schema_of_csv` ignore `lineSep`. Remove it from the options map when parsing a CSV string or inferring its schema with these functions. [SPARK-38955](https://issues.apache.org/jira/browse/SPARK-38955)

### Negative decimal scales in CSV inference

*Attribution: `2.4.8`.*

Spark 2.4.8 fixes a CSV schema inference case that produced a negative-scale decimal such as `DECIMAL(9,-1)`. [SPARK-26645](https://issues.apache.org/jira/browse/SPARK-26645)

### Querying JSON datasets

*Attribution: `1.0.1`.*

Spark SQL can query JSON datasets alongside its existing structured inputs. [SPARK-2060](https://issues.apache.org/jira/browse/SPARK-2060)

### Quoted non-finite numbers in JSON

*Attribution: `3.3.0`.*

The JSON reader's `allowNonNumericNumbers=false` option also rejects quoted values such as `"NaN"` and `"Infinity"` when parsing numeric fields. [SPARK-38060](https://issues.apache.org/jira/browse/SPARK-38060)

### Schema nullability when reading text datasets

*Attribution: `3.3.0`.*

With `spark.read.schema(schema).csv(lines)` or `.json(lines)` on a Scala `Dataset[String]`, Spark makes the supplied schema nullable by default. Set `spark.sql.legacy.respectNullabilityInTextDatasetConversion=true` to preserve the supplied nullability. [SPARK-35912](https://issues.apache.org/jira/browse/SPARK-35912)

### Spark SQL queries over HDFS CSV data

*Attribution: `1.0.2`.*

Workers can execute Spark SQL queries over CSV data in HDFS without the `$line11.$read$` class-loading failure. [SPARK-2576](https://issues.apache.org/jira/browse/SPARK-2576)

### Table descriptions as JSON

*Attribution: `4.0.0`.*

Use `DESCRIBE TABLE EXTENDED db.events AS JSON` to return table metadata as a JSON string for programmatic parsing.


## Hive metastores, Thrift, and interoperability

### Concurrent Hive metadata queries

*Attribution: `1.2.1`.*

Spark SQL builds for Hive 0.13 can run concurrent metadata queries. [SPARK-4908](https://issues.apache.org/jira/browse/SPARK-4908)

### Data Source V2 metadata in the Thrift Server

*Attribution: `2026-10-apache-spark-release-notes`.*

Set `spark.sql.thriftServer.catalogMetadata.enabled=true` to make JDBC metadata operations on the Thrift Server aware of Data Source V2 catalogs.

### External Hive table creation workaround

*Attribution: `1.2.0`.*

If creating an `EXTERNAL` Hive table raises `FileNotFoundException` in 1.2.0, set `hive.stats.autogather=false` before creating the table. [SPARK-4892](https://issues.apache.org/jira/browse/SPARK-4892)

### Geospatial results through Hive and Thrift

*Attribution: `4.2.0-update-2`.*

Spark's Hive integration and Thrift Server can return result sets with `GEOMETRY` and `GEOGRAPHY` columns.

### Hive 0.13 compatibility

*Attribution: `1.2.0`.*

Spark SQL supports Hive 0.13. [SPARK-2706](https://issues.apache.org/jira/browse/SPARK-2706)

### Hive 2.0 and 2.1 metastores

*Attribution: `2.2.0`.*

Spark SQL can read from Hive 2.0 and 2.1 metastores. For example, set `spark.sql.hive.metastore.version=2.1.0` and `spark.sql.hive.metastore.jars=maven` to use Hive 2.1.0 client libraries.

### Hive 3 deadlock in Spark 3.0.1

*Attribution: `3.0.1`.*

Spark 3.0.1 can deadlock when interacting with Hive 3. The release notes target 3.0.2 for the fix. [SPARK-32779](https://issues.apache.org/jira/browse/SPARK-32779)

### Hive 4.0 metastore compatibility

*Attribution: `4.0.0`.*

Spark supports a Hive 4.0 metastore. The metastore client now honors `hive.thrift.client.maxmessage.size` when communicating with the service.

### Hive Metastore 4.1

*Attribution: `4.1.0`.*

Spark can connect to a Hive Metastore 4.1 service.

### Hive metastore compatibility

*Attribution: `1.5.0`.*

The bundled Hive dependency moves to 1.2. Spark SQL can connect to metastores running Hive 0.13, 0.14, 1.0/0.14.1, 1.1, or 1.2. [SPARK-6906](https://issues.apache.org/jira/browse/SPARK-6906)

### Hive metastore partition pruning

*Attribution: `1.5.0`.*

Set `spark.sql.hive.metastorePartitionPruning=true` to push partition pruning down to the metastore. The setting is off by default. [SPARK-6906](https://issues.apache.org/jira/browse/SPARK-6906)

### Hive output compression

*Attribution: `3.4.3`.*

Hive table writes through the Hive writer honor `hive.exec.compress.output=true`. [SPARK-47187](https://issues.apache.org/jira/browse/SPARK-47187)

### Hive partition listing with dotted values

*Attribution: `3.2.2`.*

Hive-backed tables can list partitions whose values contain a dot even when the partition column name is uppercase. [SPARK-38120](https://issues.apache.org/jira/browse/SPARK-38120)

### Hive script transforms with `ORDER BY` and `LIMIT`

*Attribution: `3.1.3`.*

Hive script transform queries that use both `ORDER BY` and `LIMIT` now return rows from the script output without introducing spurious rows. [SPARK-38075](https://issues.apache.org/jira/browse/SPARK-38075)

### Hive settings in the Spark SQL CLI

*Attribution: `2.4.6`.*

The Spark SQL CLI can ignore settings in `hive-site.xml` and `spark.sql.warehouse.dir` in Spark 2.4.6. [SPARK-31170](https://issues.apache.org/jira/browse/SPARK-31170)

### Hive simple UDFs loaded from JARs

*Attribution: `2.4.6`.*

Spark 2.4.6 fixes a `ClassNotFoundException` that could occur when evaluating a JAR-backed Hive simple UDF after rewriting its expression. [SPARK-31312](https://issues.apache.org/jira/browse/SPARK-31312)

### Hive storage formats for tables created from views

*Attribution: `3.2.3`.*

`CREATE TABLE ... LIKE` honors `STORED AS` when the source is a view, as in `CREATE TABLE target LIKE source_view STORED AS PARQUET`. [SPARK-40829](https://issues.apache.org/jira/browse/SPARK-40829)

### Hive table creation

*Attribution: `2.2.0`.*

With Hive support enabled, `CREATE TABLE events (id BIGINT) USING hive` creates a Hive SerDe table using the data source syntax. To create and populate a Hive table from a DataFrame, use `df.write.format("hive").saveAsTable("events_copy")`.

### Hive table creation after a Thrift error

*Attribution: `4.0.1`.*

A Thrift exception during Hive-compatible table creation now fails the command, preventing creation of a table that Hive cannot read.

### Hive tables backed by HBase

*Attribution: `3.2.3`.*

Spark SQL can query Hive tables whose data is stored in HBase. [SPARK-32380](https://issues.apache.org/jira/browse/SPARK-32380)

### Hive-compatible result value types

*Attribution: `1.1.1`.*

Spark SQL returns Hive-compatible `ColumnValue` types for Spark rows. [SPARK-3704](https://github.com/apache/spark/pull/3704)

### Native I/O for Hive SerDe tables

*Attribution: `3.0.0`.*

When Spark converts a Hive SerDe table to a native data source for a read, it uses the metastore schema without inferring the file schema. Convertible Hive tables can also use native writers for `CREATE TABLE AS SELECT` and inserts into partitioned tables. [SPARK-27119](https://issues.apache.org/jira/browse/SPARK-27119), [SPARK-25271](https://issues.apache.org/jira/browse/SPARK-25271), [SPARK-28573](https://issues.apache.org/jira/browse/SPARK-28573)

### RCFile SerDe

*Attribution: `2.1.0`.*

Spark uses `LazyBinaryColumnarSerDe` for RCFile tables.

### Thrift Server column ordinals

*Attribution: `4.1-migration`.*

The Spark Thrift Server's `GetColumns` operation returns one-based `ORDINAL_POSITION` values. Set `spark.sql.legacy.hive.thriftServer.useZeroBasedColumnOrdinalPosition=true` for clients that expect zero-based ordinals.

### Writing Hive bucketed tables

*Attribution: `3.3.0`.*

Spark can insert into existing Hive bucketed tables using Hive's bucket hash, including Parquet, ORC, and Hive SerDe tables. [SPARK-32709](https://issues.apache.org/jira/browse/SPARK-32709), [SPARK-32712](https://issues.apache.org/jira/browse/SPARK-32712)


## Data Source V2 connectors, writes, and catalogs

### Boolean expressions in Data Source V2 predicates

*Attribution: `4.1.0-update-2`.*

A V2 connector's filter translator can recognize the `BOOLEAN_EXPRESSION` predicate when deciding which filters to push down. [SPARK-52551](https://issues.apache.org/jira/browse/SPARK-52551)

### Built-in providers in Data Source V2 catalogs

*Attribution: `3.5.3`.*

Data Source V2 catalogs can support Spark's built-in data sources as table providers. [SPARK-49211](https://issues.apache.org/jira/browse/SPARK-49211)

### Cache invalidation for V2 table alterations

*Attribution: `4.2.0-update-2`.*

`ALTER TABLE` now invalidates cached data for Data Source V2 tables.

### Cascade for V2 namespace drops

*Attribution: `3.3.0`.*

V2 catalogs receive the cascade flag in `dropNamespace`. For example, `DROP NAMESPACE catalog.staging CASCADE` asks the catalog to remove the namespace and its contents. JDBC V2 supports cascade mode. [SPARK-37929](https://issues.apache.org/jira/browse/SPARK-37929)

### Change data capture reads

*Attribution: `4.2.0`.*

Read row-level changes from a CDC-capable Data Source V2 table in batch or streaming through the SQL `CHANGES` clause, the DataFrame API, or PySpark’s `changes()` API, including over Spark Connect. Streaming CDC reads also support `netChanges`.

### Conditional overwrites in PySpark V2 writes

*Attribution: `3.2.3`.*

PySpark forwards the `Column` predicate in `DataFrameWriterV2.overwrite(condition)` to the JVM, enabling conditional overwrite on tables that support it. [SPARK-40117](https://issues.apache.org/jira/browse/SPARK-40117)

### Current timestamps in Data Source V2 relations

*Attribution: `3.5.5`.*

Spark resolves casts introduced when it materializes `current_timestamp()` in Data Source V2 relations, so affected queries can complete analysis.

### Data source task metric merging

*Attribution: `4.2-migration`.*

`CustomTaskMetric.mergeWith` sums the two metric values by default. Connector authors must override it for metrics such as maxima, averages, ratios, or gauges that need a different merge rule.

### Data Source V2 catalog DDL and inspection

*Attribution: `4.2.0`.*

Compatible V2 catalogs support persistent view DDL, `CREATE TABLE ... LIKE`, partition descriptions with `DESCRIBE TABLE ... PARTITION`, and parameter details in `DESCRIBE PROCEDURE`. Text output from `DESCRIBE TABLE EXTENDED` for V2 tables and views now uses structured `Catalog`, `Namespace`, and `Table` rows.

### Data Source V2 function catalogs

*Attribution: `3.2.0`.*

A catalog can implement `FunctionCatalog` and return an `UnboundFunction` from `loadFunction(Identifier)`. SQL can invoke the function by catalog-qualified name, for example `SELECT cat.ns.normalize(value) FROM events`. [SPARK-27658](https://issues.apache.org/jira/browse/SPARK-27658), [SPARK-35260](https://issues.apache.org/jira/browse/SPARK-35260)

### Data Source V2 join pushdown

*Attribution: `4.1.0`.*

Data Source V2 connectors can push joins into the source. The Oracle Database, PostgreSQL, MySQL, and SQL Server JDBC connectors support this capability.

### Data Source V2 metadata columns

*Attribution: `3.1.1`.*

A V2 connector can implement `SupportsMetadataColumns` and return its queryable metadata columns from `metadataColumns()`, separately from its table schema. [SPARK-31255](https://issues.apache.org/jira/browse/SPARK-31255)

### Data Source V2 partition management

*Attribution: `3.1.1`.*

A V2 table implementing `SupportsPartitionManagement` can handle SQL commands such as `ALTER TABLE events ADD PARTITION (region = 'us')` and `ALTER TABLE events DROP PARTITION (region = 'us')`. [SPARK-31694](https://issues.apache.org/jira/browse/SPARK-31694), [SPARK-32512](https://issues.apache.org/jira/browse/SPARK-32512)

### Data Source V2 partition transforms

*Attribution: `4.0.0`.*

Partition transforms for V2 table creation live in `functions.partitioning`. In PySpark, import `partitioning` from `pyspark.sql.functions` and pass `partitioning.months("event_time")` to `DataFrameWriterV2.partitionedBy`.

### Data Source V2 predicate pushdown

*Attribution: `3.3.0`.*

A V2 scan builder can implement `SupportsPushDownV2Filters` to receive connector `Predicate` expressions. Return predicates the connector cannot enforce from `pushPredicates` so Spark applies them. [SPARK-36760](https://issues.apache.org/jira/browse/SPARK-36760), [SPARK-37960](https://issues.apache.org/jira/browse/SPARK-37960)

### Data Source V2 runtime filtering

*Attribution: `3.2.0`.*

A scan can implement `SupportsRuntimeFiltering` to declare filterable attributes and receive predicates Spark computes during execution. [SPARK-35779](https://issues.apache.org/jira/browse/SPARK-35779)

### Data Source V2 table constraints

*Attribution: `4.1.0`.*

The Data Source V2 catalog API supports table constraints, allowing catalogs to expose constraints as part of their table interface.

### Data Source V2 transactions

*Attribution: `4.2.0`.*

Data Source V2 connectors can use transaction management to commit multiple operations atomically.

### Data Source V2 write defaults and metrics

*Attribution: `4.2.0`.*

V2 writes honor column `DEFAULT` values. Operation metrics include `numUpdatedRows` and `numCopiedRows` for `UPDATE` and `numDeletedRows` and `numCopiedRows` for `DELETE`, with metrics also available for `INSERT` and insert-only `MERGE`.

### Data Source V2 write requirements

*Attribution: `3.2.0`.*

A connector's `Write` can implement `RequiresDistributionAndOrdering` to declare how input rows must be grouped and sorted before writing. Implement `requiredNumPartitions()` to request a specific number of partitions. [SPARK-33779](https://issues.apache.org/jira/browse/SPARK-33779), [SPARK-23889](https://issues.apache.org/jira/browse/SPARK-23889), [SPARK-34255](https://issues.apache.org/jira/browse/SPARK-34255)

### DataFrame access to V2 metadata columns

*Attribution: `3.1.2`.*

A DataFrame can resolve a named column exposed as metadata by its V2 source. A regular output column with the same name takes precedence. [SPARK-34547](https://issues.apache.org/jira/browse/SPARK-34547), [SPARK-34555](https://issues.apache.org/jira/browse/SPARK-34555)

### Delta-based updates and merges for V2 connectors

*Attribution: `3.5.0`.*

A row-level operation that implements `SupportsDelta` can handle `UPDATE` and `MERGE` with row deltas. Override `representUpdateAsDeleteAndInsert()` to return `true` when the connector needs each update expressed as delete and insert records. [SPARK-43324](https://issues.apache.org/jira/browse/SPARK-43324), [SPARK-43885](https://issues.apache.org/jira/browse/SPARK-43885), [SPARK-43775](https://issues.apache.org/jira/browse/SPARK-43775)

### Determinism of Data Source V2 functions

*Attribution: `3.2.1`.*

Spark honors the determinism flag declared by a Data Source V2 function, so query planning treats a function declared nondeterministic accordingly. [SPARK-37957](https://issues.apache.org/jira/browse/SPARK-37957)

### Direct binding for V2 routines

*Attribution: `4.2.0-update-2`.*

Data Source V2 adds `SimpleProcedure` and `SimpleFunction` for routines that can supply their bound implementation directly. A procedure using this interface can supply a `BoundProcedure` without custom binding code.

### Dots in V2 partition column names

*Attribution: `3.1.2`.*

V2 `INSERT OVERWRITE` supports partition columns with literal dots. Quote the whole name in the partition specification, as in ``INSERT OVERWRITE TABLE cat.db.events PARTITION (`event.day` = '2026-07-16') SELECT event_id FROM incoming``. [SPARK-34599](https://issues.apache.org/jira/browse/SPARK-34599)

### Generated columns on Data Source V2 writes

*Attribution: `2026-10-apache-spark-release-notes`.*

Data Source V2 writes support generated column values, and Spark passes generated column expressions to V2 connectors.

### Group-based row changes in Data Source V2

*Attribution: `3.3.0`.*

A table can implement `SupportsRowLevelOperations` to handle `DELETE`, `UPDATE`, and `MERGE` by rewriting affected groups of rows, such as the contents of a file. [SPARK-38625](https://issues.apache.org/jira/browse/SPARK-38625)

### Inner joins on multi-bucketed V2 tables

*Attribution: `3.5.3`.*

Inner joins on multi-bucketed Data Source V2 tables can run in cases that previously failed with an `AssertionError`. [SPARK-49179](https://issues.apache.org/jira/browse/SPARK-49179)

### Literal punctuation in Data Source V2 string filters

*Attribution: `3.3.4`.*

String filters pushed down to Data Source V2 escape single quotes and literal `_` and `%` characters in the generated predicate. For example, `df.filter(df["code"].contains("a'b_%"))` searches for that literal substring when the connector pushes down the filter. [SPARK-46029](https://issues.apache.org/jira/browse/SPARK-46029)

### Managed locations in the V2 session catalog

*Attribution: `3.5.3`.*

`V2SessionCatalog.createTable` honors `TableCatalog.PROP_IS_MANAGED_LOCATION`, so a supplied storage location can be marked as managed by the catalog. [SPARK-49183](https://issues.apache.org/jira/browse/SPARK-49183)

### Partitioning arguments in PySpark V2 writes

*Attribution: `3.1.3`.*

PySpark’s `DataFrameWriterV2.partitionedBy(...)` correctly forwards the partitioning arguments to the JVM when specifying how to partition a new V2 table. [SPARK-37079](https://issues.apache.org/jira/browse/SPARK-37079)

### Purging V2 tables

*Attribution: `3.1.1`.*

A V2 catalog can implement `TableCatalog.purgeTable` to handle `DROP TABLE catalog.db.events PURGE`, which requests immediate deletion of the table’s data. [SPARK-33364](https://issues.apache.org/jira/browse/SPARK-33364)

### Removing properties from V2 namespaces

*Attribution: `4.0.0-update-2`.*

Use `ALTER NAMESPACE catalog_name.analytics UNSET PROPERTIES ('owner_team')` to remove a property from a namespace in a V2 catalog. [SPARK-48668](https://issues.apache.org/jira/browse/SPARK-48668)

### Reporting scan ordering in Data Source V2

*Attribution: `3.4.0`.*

A V2 scan can implement `SupportsReportOrdering` and return a `SortOrder[]` from `outputOrdering()` to describe the ordering of rows within its output partitions. [SPARK-38647](https://issues.apache.org/jira/browse/SPARK-38647)

### Storage partition keys for V2 joins

*Attribution: `3.3.0`.*

V2 connectors can implement `HasPartitionKey` on input partitions to report the partition key. Storage-partitioned joins can use compatible partitioning on both sides to avoid repartitioning. [SPARK-37375](https://issues.apache.org/jira/browse/SPARK-37375), [SPARK-37376](https://issues.apache.org/jira/browse/SPARK-37376)

### Table location in `DataFrameWriterV2`

*Attribution: `3.5.6`.*

`DataFrameWriterV2` honors the `path` option when creating a table at a specified storage location.

```python
spark.range(3).writeTo("events").using("parquet").option("path", "/warehouse/events").create()
```

### Table summaries in Data Source V2

*Attribution: `4.1.0-update-2`.*

V2 catalogs can expose table summaries through `TableCatalog.listTableSummaries`, giving clients a way to enumerate tables with summary metadata. [SPARK-52109](https://issues.apache.org/jira/browse/SPARK-52109)

### Task IDs in Data Source V2 batch writes

*Attribution: `3.5.2`.*

`DataWriterFactory.createWriter` receives a distinct task ID for each attempt, so a custom writer can use the ID to keep retry staging paths separate. [SPARK-48484](https://issues.apache.org/jira/browse/SPARK-48484)

### Transforming V2 `DESCRIBE` results

*Attribution: `3.1.2`.*

The DataFrames returned by V2 `DESCRIBE TABLE` and `DESCRIBE NAMESPACE` support adding and dropping columns with `withColumn` and `drop`. [SPARK-34561](https://issues.apache.org/jira/browse/SPARK-34561), [SPARK-34577](https://issues.apache.org/jira/browse/SPARK-34577)

### V1 and V2 functions in a session catalog extension

*Attribution: `4.2.0-update-2`.*

A `DelegatingCatalogExtension` configured as the session catalog can resolve both V1 and V2 functions.

### V2 partition statistics predicates

*Attribution: `4.2.0`.*

`PartitionPredicate` supports nested partition columns and can be used in runtime filters and metadata-only deletes.

### V2 tables in views created from plans

*Attribution: `4.1.0-update-2`.*

Spark reloads the underlying Data Source V2 tables each time it accesses a view created from a plan. [SPARK-53924](https://issues.apache.org/jira/browse/SPARK-53924)


## Catalogs, tables, partitions, and write behavior

### Absolute table locations

*Attribution: `3.2.2`.*

`CREATE TABLE` and `ALTER TABLE` preserve absolute file paths in table locations. For example, `ALTER TABLE events SET LOCATION '/data/events'` uses the absolute path `/data/events`. [SPARK-38236](https://issues.apache.org/jira/browse/SPARK-38236)

### Altering multiple columns

*Attribution: `4.0.0`.*

Combine column changes in a single `ALTER COLUMN` command on a compatible catalog. For example, `ALTER TABLE events ALTER COLUMN event_id COMMENT 'Event ID', source COMMENT 'Origin'` updates both comments.

### Binary partition values in vectorized reads

*Attribution: `2.4.8`.*

Vectorized reads return the correct values for binary partition columns. [SPARK-33593](https://issues.apache.org/jira/browse/SPARK-33593)

### Built-in session catalog selection

*Attribution: `4.0.0`.*

Set `--conf spark.sql.catalog.spark_catalog=builtin` to select Spark’s built-in session catalog when launch configuration would otherwise provide a catalog implementation.

### Cache invalidation with `REFRESH TABLE`

*Attribution: `3.0.2`.*

`REFRESH TABLE` invalidates cached queries that depend on the target table even when the table itself is uncached. This applies to Data Source V2 tables as well. [SPARK-33290](https://issues.apache.org/jira/browse/SPARK-33290), [SPARK-33435](https://issues.apache.org/jira/browse/SPARK-33435)

### Cache refresh after partition changes

*Attribution: `3.0.2`.*

`ALTER TABLE` refreshes affected caches after adding, dropping, renaming, or recovering partitions. [SPARK-33950](https://issues.apache.org/jira/browse/SPARK-33950), [SPARK-34011](https://issues.apache.org/jira/browse/SPARK-34011), [SPARK-34027](https://issues.apache.org/jira/browse/SPARK-34027), [SPARK-34055](https://issues.apache.org/jira/browse/SPARK-34055)

### Case sensitivity in partition specifications

*Attribution: `2.4.8`.*

`SHOW TABLE EXTENDED` resolves partition column names according to `spark.sql.caseSensitive`. With case-insensitive resolution, `PARTITION (REGION = 'west')` can match a partition column named `region`. [SPARK-33588](https://issues.apache.org/jira/browse/SPARK-33588)

### Case sensitivity when setting V1 partition locations

*Attribution: `3.1.2`.*

`ALTER TABLE ... PARTITION (...) SET LOCATION` resolves V1 partition column names using `spark.sql.caseSensitive`. With case-insensitive analysis, `PARTITION (REGION = 'west')` can match a column named `region`. [SPARK-34543](https://issues.apache.org/jira/browse/SPARK-34543)

### Case-insensitive reader and writer options

*Attribution: `2.4.7`.*

`DataFrameReader` and `DataFrameWriter` treat option keys case-insensitively. In chained calls such as `.option("mergeSchema", "false").option("MERGESCHEMA", "true")`, the later value takes effect. (SPARK-32364, SPARK-32377)

### Catalog stored procedures

*Attribution: `4.1.0`.*

Catalog implementations can expose stored procedures through Spark's catalog API. SQL callers invoke procedures supplied by a compatible catalog with `CALL`.

### Column lists in replacement inserts

*Attribution: `2026-10-apache-spark-release-notes`.*

`INSERT ... REPLACE WHERE` accepts an explicit target column list. For inserts with a column list, fields of structs nested in arrays or maps are matched by position.

### Columns shared by file and partition schemas

*Attribution: `2.3.0`.*

When a data source table has a column in both schemas, Spark infers the file schema at read time and excludes the overlapping column from it. Queries return the value from the partition for that column.

### Constant expressions in table options

*Attribution: `3.5.0`.*

Values in `CREATE TABLE` and `REPLACE TABLE` options can be constant expressions. For example, `CREATE TABLE events (id BIGINT) USING parquet OPTIONS (path = concat('/data/', 'events'))` computes the option value when Spark analyzes the statement. [SPARK-43529](https://issues.apache.org/jira/browse/SPARK-43529)

### Decoded catalog storage locations

*Attribution: `3.5.6`.*

`CatalogStorageFormat.locationUri` exposes the decoded storage location URI. Use the decoded form when comparing locations retrieved from catalog metadata.

### Duplicate static partition columns

*Attribution: `3.0.3`.*

Duplicate checks for static partition columns follow `spark.sql.caseSensitive`. With case-insensitive analysis, `region` and `REGION` count as the same partition column. [SPARK-34556](https://issues.apache.org/jira/browse/SPARK-34556)

### Dynamic options for row-level SQL writes

*Attribution: `2026-10-apache-spark-release-notes`.*

`UPDATE`, `MERGE`, and `DELETE` accept dynamic table options on the target table.

### Explicit schemas for SparkR data sources

*Attribution: `1.4.1`.*

Pass a schema to `read.df` to read data with specified field names and types. [SPARK-8085](https://issues.apache.org/jira/browse/SPARK-8085)

```r
schema <- structType(structField("name", "string"))
people <- read.df(sqlContext, "people.json", "json", schema = schema)
```

### External sources as SQL temporary tables

*Attribution: `1.2.0`.*

The new Spark SQL data-source API lets providers expose external data as temporary tables and push query predicates down to the source. [SPARK-3247](https://issues.apache.org/jira/browse/SPARK-3247)

### File block metadata

*Attribution: `3.5.0`.*

Project `_metadata.file_block_start` and `_metadata.file_block_length` to identify the block of a file that a row came from. For example, use `spark.read.parquet(path).select("_metadata.file_block_start", "_metadata.file_block_length")`. [SPARK-42423](https://issues.apache.org/jira/browse/SPARK-42423)

### File metadata on partitioned tables

*Attribution: `3.3.1`.*

Queries can select file metadata from partitioned file tables, as in `SELECT _metadata.file_path FROM events`. [SPARK-39806](https://issues.apache.org/jira/browse/SPARK-39806)

### File size estimates for data source tables

*Attribution: `3.0.0`.*

With `spark.sql.statistics.fallBackToHdfs=true`, Spark can use filesystem sizes to estimate the size of a data source table when catalog statistics are missing. [SPARK-25474](https://issues.apache.org/jira/browse/SPARK-25474)

### File source write behavior

*Attribution: `4.2.0`.*

Write-level options take precedence over session settings, and V1 file-source table inserts can enforce `NOT NULL` constraints. Dynamic partition overwrite with `PathOutputCommitProtocol` replaces the affected partitions on `INSERT OVERWRITE`.

### Global aggregates on single-bucket tables

*Attribution: `3.1.3`.*

A global aggregate such as `SELECT count(*) FROM t` returns a single row when `t` is a table with exactly one bucket. [SPARK-36489](https://issues.apache.org/jira/browse/SPARK-36489)

### Idempotent DDL

*Attribution: `1.0.1`.*

Spark SQL supports idempotent DDL operations, which you can rerun when the requested catalog state already holds. [SPARK-2191](https://issues.apache.org/jira/browse/SPARK-2191)

### Invalid column defaults in ALTER TABLE

*Attribution: `3.4.2`.*

`ALTER TABLE … ALTER COLUMN … SET DEFAULT` reports an error when the new default is invalid for the target column. [SPARK-45075](https://issues.apache.org/jira/browse/SPARK-45075)

### Job setup for file writes

*Attribution: `3.3.4`.*

Spark calls the file commit protocol's `setupJob` before executing the query plan for a file write. Custom committers can initialize job state before the query runs. [SPARK-43327](https://issues.apache.org/jira/browse/SPARK-43327)

### Managed table paths in the default database

*Attribution: `2.1.0`.*

New managed tables in the `default` database use that database's location when no table location is specified.

### Metastore partitions for native file tables

*Attribution: `2.1.0`.*

Spark now stores partition metadata in the Hive metastore by default for tables in native Spark file formats as well as Hive formats. This enables partition DDL on native file tables. Register existing partitions after upgrading with `MSCK REPAIR TABLE events`. [Spark 2.1 upgrade guide](https://spark.apache.org/docs/2.1.0/sql-programming-guide.html#upgrading-from-spark-sql-20-to-21)

### Missing metadata for split table properties

*Attribution: `3.5.8-update-2`.*

Spark reads a large table property stored in parts only when its `numParts` marker is present. [SPARK-53598](https://issues.apache.org/jira/browse/SPARK-53598)

### Non-atomic fallback for staged table writes

*Attribution: `3.5.3`.*

A catalog that supports staged table writes can fall back to a non-atomic write when it cannot stage an operation. [SPARK-49359](https://issues.apache.org/jira/browse/SPARK-49359)

### Null partition specifications

*Attribution: `3.0.2`.*

An unquoted `NULL` in a partition specification, as in `PARTITION (region = NULL)`, denotes a null partition value. [SPARK-33591](https://issues.apache.org/jira/browse/SPARK-33591)

### Occupied managed table locations

*Attribution: `2.4.0`.*

Creating a managed table fails if its default warehouse location already contains data. To use the files in place, register an external table with `LOCATION`. [SPARK-19724](https://issues.apache.org/jira/browse/SPARK-19724)

### Partition discovery at a leaf path

*Attribution: `1.6.0`.*

Spark discovers partition columns from directories below the read path. Set `basePath` to the table root to retain `x` as a partition column when reading only `x=1`. [SPARK-11678](https://issues.apache.org/jira/browse/SPARK-11678)

```python
rows = sqlContext.read.option("basePath", "/my/data").parquet("/my/data/x=1")
```

### Partition statistics

*Attribution: `2.2.0`.*

`ANALYZE TABLE` can collect statistics for a named partition of a partitioned table.

```sql
ANALYZE TABLE events PARTITION (dt = '2017-07-01') COMPUTE STATISTICS;
```

### Partitioned data sources

*Attribution: `1.4.0`.*

Spark SQL's data-source API supports partitioned datasets. [SPARK-5947](https://issues.apache.org/jira/browse/SPARK-5947)

### Per-reference table options in SQL

*Attribution: `4.0.0`.*

Use `WITH OPTIONS` on the table reference to supply source options in SQL, as in `SELECT * FROM csv_events WITH OPTIONS (delimiter = '|')`.

### Permissions after `TRUNCATE TABLE`

*Attribution: `2.4.5`.*

`TRUNCATE TABLE` preserves the permissions and access control lists on the affected storage paths. [SPARK-30312](https://issues.apache.org/jira/browse/SPARK-30312)

### Persisted inferred table schemas

*Attribution: `2.1.0`.*

When a registered table omits its schema, Spark saves the inferred schema in the metastore. Later queries reuse that schema, even if the underlying files change.

### Planned writes with constant sort keys

*Attribution: `3.5.8-update-2`.*

Spark can plan a write when the input query's output ordering includes a foldable sort expression, such as a constant. [SPARK-53738](https://issues.apache.org/jira/browse/SPARK-53738)

### Predicate and key-based replacement inserts

*Attribution: `4.2.0`.*

SQL supports `INSERT INTO ... REPLACE ON` and `INSERT INTO ... REPLACE USING` for matching target rows to replace. `INSERT INTO ... REPLACE WHERE` also accepts `BY NAME` to match input columns by name.

### Query options on file-source tables

*Attribution: `4.0-migration`.*

File-source table reads honor per-query options such as delimiters. Set `spark.sql.legacy.readFileSourceTableCacheIgnoreOptions=true` to reuse the first cached plan regardless of later option changes.

### Repeated write partition columns

*Attribution: `2.4.7`.*

Pass each column once to `DataFrameWriter.partitionBy`. Spark 2.4.7 fixes the behavior where repeating a column could create extra nested partition directories for that column. (SPARK-31968)

### Replace-table writes overwrite data

*Attribution: `3.5.6`.*

Data Source V2 `REPLACE TABLE ... AS SELECT` writes the query output to the replacement table in overwrite mode.

### Reserved words in DDL

*Attribution: `1.3.1`.*

Spark SQL can use reserved words as identifiers in DDL statements. [SPARK-6250](http://issues.apache.org/jira/browse/SPARK-6250)

### Schema-evolving inserts

*Attribution: `4.2.0`.*

Use `INSERT INTO ... WITH SCHEMA EVOLUTION` on a supporting V2 table to evolve its schema during the write. The source can omit target columns or nested fields, and schema evolution covers append, overwrite by expression, and dynamic partition overwrite.

### Session catalog's default database

*Attribution: `3.4.0`.*

Set `spark.sql.catalog.spark_catalog.defaultDatabase=analytics` before starting a session to use `analytics` as the session catalog's initial database. [SPARK-35242](https://issues.apache.org/jira/browse/SPARK-35242)

### Skipping invalid partition paths

*Attribution: `4.0.0-update-2`.*

Set the file reader option `ignoreInvalidPartitionPaths=true` to skip paths with invalid partition layouts. For example, use `spark.read.option("ignoreInvalidPartitionPaths", True).parquet(path)`. [SPARK-48649](https://issues.apache.org/jira/browse/SPARK-48649)

### SparkR catalog table creation

*Attribution: `2.2.0`.*

SparkR deprecates `createExternalTable`. Use `createTable()` with `path` and `source` for an external table.

### SQL partition configuration

*Attribution: `1.0.1`.*

Spark SQL has its own configuration settings, including one for the number of partitions used by SQL operations. [SPARK-1508](https://issues.apache.org/jira/browse/SPARK-1508)

### Static warehouse directory

*Attribution: `2.1.0`.*

Set `spark.sql.warehouse.dir` before the first `SparkSession` starts, for example with `spark-submit --conf spark.sql.warehouse.dir=/data/warehouse app.py`. All sessions in the application share this value.

### Storage-partitioned join defaults

*Attribution: `4.0-migration`.*

Storage-partitioned joins push partition values by default through `spark.sql.sources.v2.bucketing.pushPartValues.enabled=true`. Set the flag to `false` to restore the previous default.

### Switching the current catalog in SQL

*Attribution: `3.3.0`.*

Run `SET CATALOG analytics` before issuing queries that should resolve unqualified names in that catalog. [SPARK-36841](https://issues.apache.org/jira/browse/SPARK-36841)

### Table commands

*Attribution: `1.0.1`.*

Spark SQL improves support for caching tables with `CACHE TABLE`, inspecting them with `DESCRIBE`, and listing them with `SHOW TABLES`. [SPARK-1968](https://issues.apache.org/jira/browse/SPARK-1968), [SPARK-2128](https://issues.apache.org/jira/browse/SPARK-2128), [SPARK-1704](https://issues.apache.org/jira/browse/SPARK-1704)

### Table existence checks for missing databases

*Attribution: `3.1.2`.*

With the in-memory catalog, checking for a table in a missing database returns `false`. [SPARK-34770](https://issues.apache.org/jira/browse/SPARK-34770)

### Table time travel in SQL

*Attribution: `3.3.0`.*

Request a specific table version with `SELECT * FROM catalog.db.events VERSION AS OF 42` when the catalog and table support time travel. [SPARK-37219](https://issues.apache.org/jira/browse/SPARK-37219)

### Table writes through the data-source API

*Attribution: `1.3.0`.*

Spark SQL can write tables through the data-source API when the provider supports writes. [SPARK-5658](https://issues.apache.org/jira/browse/SPARK-5658)

### Temporary tables in `Catalog.listTables`

*Attribution: `3.5.5`.*

`Catalog.listTables` handles temporary tables when the active catalog uses an implementation other than `V2SessionCatalog`.

### Typed partition values

*Attribution: `3.3.2`.*

Spark SQL correctly converts partition values declared as `TINYINT`, `SMALLINT`, or `FLOAT`. [SPARK-40212](https://issues.apache.org/jira/browse/SPARK-40212)

### Write intent in `TableCatalog.loadTable`

*Attribution: `3.5.3`.*

Spark can indicate to a Data Source V2 catalog that a `loadTable` call is part of a write. [SPARK-49246](https://issues.apache.org/jira/browse/SPARK-49246)

### Write options in SQL `INSERT`

*Attribution: `4.0.0-update-2`.*

Put write options after the destination in an `INSERT`, as in `INSERT INTO csv_events OPTIONS ('compression' = 'gzip') SELECT * FROM staged_events`. The options apply to that write. [SPARK-49098](https://issues.apache.org/jira/browse/SPARK-49098)

### Writer options on V1 fallback

*Attribution: `3.2.2`.*

When `DataFrameWriterV2` falls back to V1 to create a table, Spark persists options set with `.option(...)` as table storage properties. [SPARK-39543](https://issues.apache.org/jira/browse/SPARK-39543)


## File readers, paths, archives, and source options

### Block sampling

*Attribution: `4.2.0`.*

`TABLESAMPLE SYSTEM` requests block sampling. Data Source V2 can push it into a supporting source, including JDBC where the database supports it.

### Cache refresh after loading data or changing location

*Attribution: `3.0.2`.*

`LOAD DATA` and `ALTER TABLE ... SET LOCATION` refresh the table cache for V1 tables. [SPARK-34213](https://issues.apache.org/jira/browse/SPARK-34213), [SPARK-34262](https://issues.apache.org/jira/browse/SPARK-34262)

### Corrupt-file handling for InternalError

*Attribution: `4.1-migration`.*

Corrupt-file handling now covers `java.lang.InternalError` during file reads when `spark.sql.files.ignoreCorruptFiles=true` or the data source option `ignoreCorruptFiles=true` is set.

### Custom data sources compiled against DataFrame

*Attribution: `2.0.0`.*

Rebuild Java and Scala data sources that reference the former `DataFrame` class. Use `Dataset<Row>` in Java signatures. In Scala, `DataFrame` is an alias for `Dataset[Row]`.

### Custom timestamp formats in schema inference

*Attribution: `3.4.2`.*

CSV and JSON readers check the supplied `timestampFormat` when inferring timestamp columns. Set the format to match the input values when relying on timestamp inference. [SPARK-45433](https://issues.apache.org/jira/browse/SPARK-45433)

### Data source short names

*Attribution: `1.5.0`.*

External data sources can implement `DataSourceRegister` to expose a short provider name for use in place of a fully qualified class name. [SPARK-9486](https://issues.apache.org/jira/browse/SPARK-9486)

### Epoch seconds for DataFrame time travel

*Attribution: `3.3.1`.*

For a table that supports time travel, `spark.read.option("timestampAsOf", "1656633600").table("catalog.db.events")` selects the snapshot as of the given Unix timestamp in seconds. [SPARK-39633](https://issues.apache.org/jira/browse/SPARK-39633)

### Filtering file paths by segment

*Attribution: `2026-10-apache-spark-release-notes`.*

Use the `ignoredPathSegmentRegex` data source option to exclude paths based on a matching segment.

### Glob metacharacters in LibSVM paths

*Attribution: `2.4.8`.*

LibSVM can load files whose resolved paths contain glob metacharacters. [SPARK-32815](https://issues.apache.org/jira/browse/SPARK-32815)

### Hadoop filesystem settings in data source options

*Attribution: `2.4.7`.*

Spark applies Hadoop filesystem settings passed as data source options. For example, `spark.read.option("fs.s3a.endpoint", "s3.example.com").parquet("s3a://bucket/events")` supplies the endpoint for that read. (SPARK-31935)

### Hadoop input formats for non-filesystem stores

*Attribution: `0.3`.*

Use `SparkContext.hadoopRDD` with a Hadoop input format to read from stores such as HBase and Hypertable.

### Hadoop output formats that implement `Configurable`

*Attribution: `0.9.1`.*

Spark can write through Hadoop `OutputFormat` implementations that implement `Configurable`, including HBase’s `TableOutputFormat`.

### Legacy datetime rebasing keys

*Attribution: `4.0-migration`.*

Drop `legacy.` from the configuration names for Parquet `int96RebaseModeInRead`, `int96RebaseModeInWrite`, and `datetimeRebaseModeInWrite`, and for Avro `datetimeRebaseModeInRead` and `datetimeRebaseModeInWrite`. For example, use `spark.sql.parquet.int96RebaseModeInRead` in place of `spark.sql.legacy.parquet.int96RebaseModeInRead`.

### Native Scala types in SequenceFiles

*Attribution: `0.3`.*

Use Scala types for supported Hadoop `Writable` keys and values when reading and writing SequenceFiles. For example, `Int` corresponds to `IntWritable` and `String` corresponds to `Text`.

```scala
val entries = spark.sequenceFile[Int, String]("hdfs://namenode:8020/input")
val squares = spark.parallelize(1 to 100).map(n => (n, n * n))
squares.saveAsSequenceFile("hdfs://namenode:8020/squares")
```

### New Hadoop MapReduce formats

*Attribution: `0.5.0`.*

Spark can read and write storage formats that use the newer Hadoop MapReduce API.

### Per-read datetime rebasing

*Attribution: `3.2.0`.*

Set `.option("datetimeRebaseMode", "LEGACY")` on a Parquet or Avro reader to rebase dates and timestamps written with the legacy calendar. For Parquet INT96 timestamps, use `.option("int96RebaseMode", "LEGACY")`. [SPARK-34377](https://issues.apache.org/jira/browse/SPARK-34377), [SPARK-34404](https://issues.apache.org/jira/browse/SPARK-34404)

### Public SQL types for custom inputs

*Attribution: `1.1.0`.*

Use the public Spark SQL types API to construct an explicit schema for records from a custom source and create a `SchemaRDD`. [Spark SQL 1.1 schema guide](http://spark.apache.org/docs/1.1.0/sql-programming-guide.html#programmatically-specifying-the-schema)

### Python data source registration scope

*Attribution: `4.0.0-update-2`.*

`spark.dataSource.register(MySource)` registers the provider for that Spark session. Register the source in each session that uses it and choose a name distinct from built-in provider names. [SPARK-45600](https://issues.apache.org/jira/browse/SPARK-45600), [SPARK-46522](https://issues.apache.org/jira/browse/SPARK-46522)

### Python data-source filter pushdown

*Attribution: `4.1.0`.*

Python data sources can accept filters for evaluation in the reader, before rows reach Spark.

### Reading files inside archives

*Attribution: `2026-10-apache-spark-release-notes`.*

Opt-in archive reads cover CSV, JSON, XML, text, and Avro in tar, CSV, JSON, text, and XML in ZIP, and also support 7z plus Parquet and ORC archive reads. Use `archivePathFilter` to select entries inside the archive, and use `wholeFile` to control archive handling in the `binaryFile` source. [Archive reads](https://spark.apache.org/releases/spark-release-4-3-0.html#reading-from-archives-opt-in)

### Reading Hadoop archives

*Attribution: `3.5.1`.*

`DataFrameReader` accepts paths to files inside Hadoop archives. For example, `spark.read.parquet("har:///data/events.har/part-00000.parquet")` reads a Parquet file in an archive on the default Hadoop filesystem. [SPARK-39910](https://issues.apache.org/jira/browse/SPARK-39910)

### Relation lookup for time travel

*Attribution: `3.3.2`.*

Spark's relation cache distinguishes requests for different snapshots of the same table. A `VERSION AS OF` reference resolves to the requested snapshot even when Spark has already resolved another version of that table. [SPARK-41154](https://issues.apache.org/jira/browse/SPARK-41154)

### Replacing a statically registered Python data source

*Attribution: `4.1.0-update-2`.*

Call `spark.dataSource.register(MySource)` with a provider that advertises the same name as a statically registered Python data source to override it in the session. [SPARK-51919](https://issues.apache.org/jira/browse/SPARK-51919)

### S3A Magic Committer

*Attribution: `4.1-migration`.*

Spark uses Hadoop's Magic Committer for all S3A buckets by default. Set `spark.hadoop.fs.s3a.committer.magic.enabled=false` to disable it.

### Saving distributed datasets through Hadoop

*Attribution: `0.3`.*

Spark can save distributed datasets to Hadoop-supported destinations including HDFS, S3, and Hypertable. For text output to HDFS, use `spark.parallelize(1 to 100).saveAsTextFile("hdfs://namenode:8020/results/numbers")`.

### Scalar subqueries in time travel

*Attribution: `3.4.0`.*

For a table that supports time travel, a scalar subquery can supply the timestamp. For example, `SELECT * FROM events TIMESTAMP AS OF (SELECT max(snapshot_ts) FROM checkpoints)` reads the snapshot as of the timestamp in the checkpoint table. [SPARK-39306](https://issues.apache.org/jira/browse/SPARK-39306)

### Spark SQL alpha inputs

*Attribution: `1.0.0`.*

The Spark SQL alpha can load structured data from Hive or Parquet or attach a schema to an existing RDD. You can use SQL queries and RDD operations in the same application.

### SQL file-read settings and hard failures

*Attribution: `4.0-migration`.*

SQL table reads use `spark.sql.files.ignoreCorruptFiles` and `spark.sql.files.ignoreMissingFiles` in place of the corresponding `spark.files.*` settings. `org.apache.hadoop.security.AccessControlException` and `org.apache.hadoop.hdfs.BlockMissingException` fail the task even when `ignoreCorruptFiles` is enabled.

### Underscores in data-source option names

*Attribution: `1.4.1`.*

Spark SQL again accepts underscores in option names in a data-source `OPTIONS` clause, such as `OPTIONS (option_name 'value')`. [SPARK-8329](https://issues.apache.org/jira/browse/SPARK-8329)

### Zstandard-compressed file inputs

*Attribution: `4.1.0-update-2`.*

Spark's file-source reader supports Zstandard-compressed input files. [SPARK-52482](https://issues.apache.org/jira/browse/SPARK-52482)
