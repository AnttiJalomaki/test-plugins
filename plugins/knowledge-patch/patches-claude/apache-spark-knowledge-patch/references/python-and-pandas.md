# PySpark, Arrow, and pandas API on Spark

Guidance is grouped by task. Each attribution identifies the source batch for that behavior.

## Contents

- [Pandas API on Spark](#pandas-api-on-spark)
- [Arrow, pandas conversion, UDFs, and batch execution](#arrow-pandas-conversion-udfs-and-batch-execution)
- [Schema inference, types, and DataFrame operations](#schema-inference-types-and-dataframe-operations)
- [Sessions, APIs, RDDs, and diagnostics](#sessions-apis-rdds-and-diagnostics)

## Pandas API on Spark

### ANSI mode in pandas API on Spark

*Attribution: `4.1-migration`.*

Pandas API on Spark supports ANSI mode by default with `compute.ansi_mode_support=True`. The `compute.fail_on_ansi_mode` safeguard takes effect only when `compute.ansi_mode_support` is `False`.

### Column order in pandas-on-Spark stack

*Attribution: `4.0-migration`.*

`DataFrame.stack()` in pandas API on Spark preserves the input column order. Code that relied on lexicographic order needs to sort explicitly.

### Default pandas API on Spark index

*Attribution: `3.3.0`.*

The default generated index is `distributed-sequence`. Set `compute.default_index_type` explicitly when code depends on another index type. [SPARK-37649](https://issues.apache.org/jira/browse/SPARK-37649), [SPARK-36709](https://issues.apache.org/jira/browse/SPARK-36709)

### Dropping missing labels in pandas API on Spark

*Attribution: `4.2-migration`.*

`DataFrame.drop` and `Series.drop` now raise `KeyError` if any requested label is missing. Pass `errors="ignore"` to drop the labels that exist.

### Inclusive boundaries in pandas API on Spark

*Attribution: `4.0.0-update-2`.*

`pyspark.pandas.date_range` replaces `closed` with `inclusive`, as in `pyspark.pandas.date_range("2025-01-01", "2025-01-03", inclusive="left")`. `Series.between` now takes strings such as `"both"` or `"neither"` for `inclusive` and rejects booleans. [SPARK-43709](https://issues.apache.org/jira/browse/SPARK-43709), [SPARK-45180](https://issues.apache.org/jira/browse/SPARK-45180)

### List aggregation with pandas-on-Spark groupby

*Attribution: `4.0-migration`.*

`DataFrameGroupBy.agg()` with a list of aggregations honors `as_index=False`. In that case the grouping keys appear as columns.

### Missing decimal values cast to boolean

*Attribution: `4.0-migration`.*

In pandas API on Spark, casting decimal data to boolean with `astype` converts missing values to `True`. The previous conversion yielded `False`.

### pandas-on-Spark ANSI guard

*Attribution: `4.0-migration`.*

Pandas API on Spark raises an exception when the underlying session uses ANSI mode. Set `spark.sql.ansi.enabled=false` for pandas-on-Spark workloads, or set the pandas-on-Spark option `compute.fail_on_ansi_mode` to `False` to bypass the guard while keeping ANSI mode enabled.

### pandas-on-Spark cross-frame operations

*Attribution: `4.0-migration`.*

Operations across different frames are enabled by default. Set `compute.ops_on_diff_frames` to `False` to restore the earlier restriction.

### pandas-on-Spark equality assertions

*Attribution: `4.0-migration`.*

Replace `pyspark.testing.assertPandasOnSparkEqual` with `pyspark.pandas.testing.assert_frame_equal` when comparing pandas-on-Spark DataFrames.

### pandas-on-Spark MultiIndex append

*Attribution: `4.0-migration`.*

The result of `MultiIndex.append()` drops the index names. Reapply names explicitly if downstream operations depend on them.

### Row-wise pandas API on Spark operations

*Attribution: `4.2.0`.*

`DataFrame.all`, `any`, `rank`, `idxmax`, `idxmin`, and `nunique` support `axis=1`. `DataFrame.update` accepts `filter_func` and `errors`.

### Unlimited rows in pandas-on-Spark styling

*Attribution: `3.2.3`.*

`DataFrame.style` accepts `compute.max_rows=None`. With `pyspark.pandas` imported as `ps`, use `ps.set_option("compute.max_rows", None)` to style all rows. [SPARK-40270](https://issues.apache.org/jira/browse/SPARK-40270)


## Arrow, pandas conversion, UDFs, and batch execution

### Arrow conversion from a pandas DataFrame

*Attribution: `2.4.7`.*

When `spark.createDataFrame(pdf)` uses Arrow, Spark slices the pandas rows by position so that custom index labels do not affect slicing. (SPARK-32098)

### Arrow data exchange in SparkR

*Attribution: `3.0.0`.*

Set `spark.sql.execution.arrow.sparkr.enabled=true` to enable Arrow transfers for SparkR's `createDataFrame()`, `collect()`, `dapply()`, and `gapply()`. [SPARK-26759](https://issues.apache.org/jira/browse/SPARK-26759)

### Arrow for PySpark data exchange

*Attribution: `4.2-migration`.*

PySpark uses Arrow by default for columnar data exchange with the JVM. Set `spark.sql.execution.arrow.pyspark.enabled=false` to use the previous row-based exchange.

### Arrow optimization for regular Python UDFs and UDTFs

*Attribution: `4.2-migration`.*

Regular Python UDFs and UDTFs are Arrow-optimized by default. Set `spark.sql.execution.pythonUDF.arrow.enabled=false` for UDFs or `spark.sql.execution.pythonUDTF.arrow.enabled=false` for UDTFs to restore the previous execution defaults independently.

### Arrow-native Python UDFs and UDTFs

*Attribution: `4.1.0`.*

PySpark provides Arrow-native UDF and UDTF decorators for functions that operate on PyArrow data. The standard `@udf` decorator also supports vectorized UDFs.

### Arrow-optimized Python UDTF types

*Attribution: `4.1.0-update-2`.*

Arrow-optimized Python UDTFs support user-defined types. A UDTF with one output field can yield a scalar directly, such as `yield 7` for an integer field. [SPARK-52959](https://issues.apache.org/jira/browse/SPARK-52959), [SPARK-52934](https://issues.apache.org/jira/browse/SPARK-52934)

### Barrier execution for Python batch mapping

*Attribution: `3.5.0`.*

Set `barrier=True` in `df.mapInPandas(fn, schema, barrier=True)` or `df.mapInArrow(fn, schema, barrier=True)` to launch all Python workers for the mapping stage together. [SPARK-42896](https://issues.apache.org/jira/browse/SPARK-42896)

### Broadcast variables in Python UDFs with I/O encryption

*Attribution: `3.3.2`.*

Python UDFs can use broadcast variables when `spark.io.encryption.enabled=true`. [SPARK-40874](https://issues.apache.org/jira/browse/SPARK-40874)

### Collated strings in Python UDFs

*Attribution: `4.0.1`.*

Python UDFs accept collated string columns directly as inputs.

### Grouped Arrow functions

*Attribution: `4.0.0`.*

PySpark supports `applyInArrow` on grouped and cogrouped DataFrames. A grouped function can receive and return a PyArrow table, as in `spark.range(3).groupBy("id").applyInArrow(lambda group: group, "id long")`.

### Grouped-map pandas UDF output labels

*Attribution: `2.4.0`.*

Spark matches string column labels in the returned pandas DataFrame to field names in the declared Spark schema. Return columns with the declared names, or use integer labels for positional matching. [SPARK-24324](https://issues.apache.org/jira/browse/SPARK-24324)

### Grouping columns in pandas UDFs

*Attribution: `3.0.1`.*

Grouping column names for grouped and cogrouped pandas UDFs follow `spark.sql.caseSensitive`. With case-insensitive analysis, grouping by `key` can resolve an input column named `Key`. [SPARK-31915](https://issues.apache.org/jira/browse/SPARK-31915)

### Integer returns from decimal Python UDFs

*Attribution: `4.1.0-update-2`.*

A PySpark UDF with a declared `DecimalType` return can return a Python `int`, which Spark coerces to the declared decimal type. [SPARK-52821](https://issues.apache.org/jira/browse/SPARK-52821)

### Iterator returns from mapInPandas

*Attribution: `2026-10-apache-spark-release-notes`.*

A `mapInPandas` callback must return an iterator of pandas DataFrames. If the callback builds a list of output batches, return `iter(output_batches)` or yield the batches.

### Large Arrow string and binary values

*Attribution: `4.0.0`.*

Set `spark.sql.execution.arrow.useLargeVarTypes=true` to use Arrow’s large variable-width string and binary types in pandas UDFs and Arrow conversions in `createDataFrame` and `toPandas`.

### Legacy PySpark UDF registration

*Attribution: `2.3.0`.*

The UDF `register*` methods on PySpark `SQLContext` and `Catalog` are deprecated. Register Python UDFs through the Spark session with `spark.udf.register("my_udf", func)`.

### Memory profiling for iterator pandas UDFs

*Attribution: `3.5.1`.*

PySpark skips iterator-based pandas UDFs when memory profiling is enabled. [SPARK-46663](https://issues.apache.org/jira/browse/SPARK-46663)

### Multiple Arrow record batches per stream

*Attribution: `4.0.1`.*

Spark's Arrow converter can read multiple record batches from one IPC stream.

### Nullable integers in pandas UDF batches

*Attribution: `4.2-migration`.*

A pandas UDF receives a nullable integer column as pandas `Int8`, `Int16`, `Int32`, or `Int64` when the batch contains nulls. Update UDF code that expected `float64` for those batches.

### Output coercion for Arrow-optimized Python UDFs and UDTFs

*Attribution: `4.1-migration`.*

Arrow-optimized Python UDFs and UDTFs skip the pandas conversion step, which changes coercion when the actual output schema differs from the declared schema. Set `spark.sql.legacy.execution.pythonUDF.pandas.conversion.enabled=true` for UDFs or `spark.sql.legacy.execution.pythonUDTF.pandas.conversion.enabled=true` for UDTFs to restore the previous behavior.

### Pandas conversion with zero partitions

*Attribution: `2.4.7`.*

Calling `toPandas()` on a Spark DataFrame with zero partitions returns an empty pandas DataFrame. (SPARK-32300)

### PyArrow time-zone warning and logging

*Attribution: `3.2.4`.*

Spark can emit the `PYARROW_IGNORE_TIMEZONE` warning without disrupting the application's logging setup. [SPARK-41989](https://issues.apache.org/jira/browse/SPARK-41989)

### PySpark Arrow interoperability

*Attribution: `4.2.0`.*

PySpark supports interchange through the Arrow C data interface via PyCapsule. Grouped aggregate UDFs can receive iterators of Arrow or pandas batches and can be registered for SQL use.

### PySpark maps in Arrow transfers

*Attribution: `3.1.1`.*

PySpark can transfer `MapType` columns through Arrow when converting between Spark and pandas DataFrames. [SPARK-24554](https://issues.apache.org/jira/browse/SPARK-24554)

### Python aggregate UDFs in grouping analytics

*Attribution: `3.2.4`.*

Spark resolves Python aggregate UDFs in queries that use `GROUPING SETS`, `ROLLUP`, or `CUBE`. [SPARK-42259](https://issues.apache.org/jira/browse/SPARK-42259)

### Python data source Arrow schema validation

*Attribution: `4.2-migration`.*

Python data sources must return Arrow column types that match their declared schema. A column type mismatch raises `DATA_SOURCE_RETURN_SCHEMA_MISMATCH`.

### Python UDFs after off-heap reads

*Attribution: `2.4.8`.*

Spark 2.4.8 fixes an executor crash that could occur when a Python or pandas UDF ran directly after an off-heap vectorized read. [SPARK-33277](https://issues.apache.org/jira/browse/SPARK-33277)

### Python UDFs in subqueries

*Attribution: `2.4.6`.*

Spark 2.4.6 fixes a cast exception when a subquery calls a Python UDF. [SPARK-26293](https://issues.apache.org/jira/browse/SPARK-26293)

### Query metrics for Arrow conversion to pandas

*Attribution: `2.4.7`.*

The SQL query UI shows metrics for `toPandas()` calls that use Arrow. (SPARK-31903)

### Regular and pandas UDFs in one projection

*Attribution: `2.4.0`.*

A projection can contain both a regular Python UDF and a scalar pandas UDF. [SPARK-24624](https://issues.apache.org/jira/browse/SPARK-24624)

### Resource profiles for Python batch mapping

*Attribution: `4.0.0`.*

Supply a `ResourceProfile` through `profile=profile` when calling `mapInPandas` or `mapInArrow` to specify resource requirements for the mapping stage.

### Safe Arrow conversion by default

*Attribution: `4.1-migration`.*

PyArrow now raises errors on unsafe conversions such as integer overflow, floating-point truncation, and loss of precision during PySpark DataFrame creation and return-value serialization for Arrow-enabled UDFs and pandas UDFs. Set `spark.sql.execution.pandas.convertToArrowArraySafely=false` to restore the previous behavior.

### Session-level PySpark UDF profiling

*Attribution: `4.0.0`.*

Set `spark.sql.pyspark.udf.profiler=perf` for performance profiling or `memory` for memory profiling. After an action executes the UDFs, use `spark.profile.show()` to inspect the collected profiles.

### User-defined types in Arrow-optimized Python UDFs

*Attribution: `4.1-migration`.*

Arrow-optimized Python UDFs support user-defined types as inputs and outputs. Set `spark.sql.execution.pythonUDF.arrow.legacy.fallbackOnUDT=true` to use regular UDF execution for these types.


## Schema inference, types, and DataFrame operations

### Built-in list type hints on Python 3.11+

*Attribution: `3.4.4`.*

PySpark's type-hint handling recognizes built-in generic list annotations such as `list[int]` on Python 3.11 and later. [SPARK-45988](https://issues.apache.org/jira/browse/SPARK-45988)

### DataFrame creation from NumPy arrays

*Attribution: `4.2-migration`.*

`SparkSession.createDataFrame` converts a NumPy `ndarray` directly to Arrow and requires PyArrow for this input. Check inferred schemas that previously relied on NumPy dtype mapping with Arrow disabled, since inference now follows Arrow's type mapping.

### Dotted column names in PySpark

*Attribution: `1.5.0`.*

String column references now interpret dots as qualifiers or nested-field separators, as in `df["payload.score"]`. Quote an identifier containing literal dots with backticks, as in ``df["`payload.score`"]``.

### Explicit values in PySpark `replace`

*Attribution: `2.3.0`.*

Pass `value` explicitly when `to_replace` is a scalar or list. To replace a string with null, use `df.replace("?", None)` or `df.replace({"?": None})`.

### Inferred PySpark map schemas

*Attribution: `4.0-migration`.*

PySpark infers a map column's schema by merging types across all pairs in the map. Set `spark.sql.pyspark.legacy.inferMapTypeFromFirstPair.enabled=true` to infer from the first non-null pair only.

### Invalid operators on PySpark columns

*Attribution: `1.4.1`.*

PySpark raises an exception for unsupported operators on DataFrame columns. Combine column predicates with `&`, `|`, and `~`. [SPARK-8573](https://issues.apache.org/jira/browse/SPARK-8573)

```python
df.filter((df.score > 0) & (df.score < 10))
```

### Non-ASCII characters in PySpark columns

*Attribution: `1.4.1`.*

PySpark adds support for non-ASCII characters in DataFrame columns. [SPARK-8766](https://issues.apache.org/jira/browse/SPARK-8766)

### PySpark literals with cached DataFrames

*Attribution: `2.4.8`.*

Spark 2.4.8 fixes incorrect results that could occur when `pyspark.sql.functions.lit()` was used with DataFrame caching. [SPARK-32635](https://issues.apache.org/jira/browse/SPARK-32635)

### PySpark `TimestampNTZType` export

*Attribution: `3.4.1`.*

The public exports of `pyspark.sql.types` include `TimestampNTZType`. Use `TimestampNTZType()` in a schema for timestamp values without a time zone. [SPARK-43759](https://issues.apache.org/jira/browse/SPARK-43759)

### Python bytes for binary values

*Attribution: `4.1-migration`.*

PySpark consistently maps `BinaryType` to Python `bytes` by default. Set `spark.sql.execution.pyspark.binaryAsBytes=false` to restore `bytearray` for DataFrame APIs, data sources, and UDFs and UDTFs without Arrow optimization.

### Year-month intervals in PySpark collect

*Attribution: `4.0-migration`.*

Spark 4.0 changes collection of `YearMonthIntervalType` values. Set `PYSPARK_YM_INTERVAL_LEGACY=1` to make `DataFrame.collect()` return their underlying integers.


## Sessions, APIs, RDDs, and diagnostics

### Cancelling PySpark session operations

*Attribution: `4.0.0`.*

Spark Classic exposes the session interruption APIs in PySpark. Use `spark.interruptOperation(operation_id)` for a single operation, `spark.interruptTag(tag)` for operations marked with `spark.addTag(tag)`, or `spark.interruptAll()` for all running operations in the session.

### Complex metrics in PySpark observations

*Attribution: `4.1.0-update-2`.*

PySpark observations support complex results, so an observed metric can return a value such as an array from `collect_list`. [SPARK-53544](https://issues.apache.org/jira/browse/SPARK-53544)

### Hangs with large PySpark broadcasts

*Attribution: `1.2.2`.*

Spark 1.2.2 fixes a hang when PySpark applications use large broadcast variables. [SPARK-5363](http://issues.apache.org/jira/browse/SPARK-5363)

### Inferring nested Python dictionaries as structs

*Attribution: `3.2.0`.*

Set `spark.sql.pyspark.inferNestedDictAsStruct.enabled=true` before calling `createDataFrame` to infer nested dictionaries as `StructType`. The default infers them as `MapType`. [SPARK-35929](https://issues.apache.org/jira/browse/SPARK-35929)

### Initial PySpark support

*Attribution: `0.7.0`.*

PySpark runs standalone programs and interactive shells on CPython, so Python code can call native libraries such as NumPy and SciPy. The initial API supports RDDs, accumulators, broadcast variables, and HDFS input and output. [Python programming guide](https://spark.apache.org/docs/0.7.0/python-programming-guide.html)

### Iterators in grouped Python execution

*Attribution: `4.1.0`.*

Grouped `applyInArrow` accepts functions over iterators of PyArrow record batches. Grouped `applyInPandas` accepts functions over iterators of pandas DataFrames.

### Large PySpark broadcasts

*Attribution: `1.2.0`.*

PySpark can broadcast values larger than 2 GB. [SPARK-3721](https://issues.apache.org/jira/browse/SPARK-3721)

### Legacy inference for nested arrays

*Attribution: `3.4.4`.*

PySpark schema inference honors the legacy `inferArrayTypeFromFirstElement` setting at nested array levels, where the first element determines the inferred element type when the setting is enabled. [SPARK-48248](https://issues.apache.org/jira/browse/SPARK-48248)

### Nested lambdas in PySpark and SparkR

*Attribution: `3.1.2`.*

Lambdas in nested higher-order DataFrame functions resolve their own arguments in PySpark and SparkR. For an array-of-arrays column in PySpark, use `df.select(F.transform("groups", lambda group: F.transform(group, lambda n: n + 1)))` with `pyspark.sql.functions` imported as `F`. [SPARK-35381](https://issues.apache.org/jira/browse/SPARK-35381), [SPARK-35382](https://issues.apache.org/jira/browse/SPARK-35382)

### `None` keys in PySpark `partitionBy`

*Attribution: `0.9.2`.*

The default hash used by `partitionBy` now handles `None` keys. [SPARK-1468](https://issues.apache.org/jira/browse/SPARK-1468)

### PySpark aggregation spills to disk

*Attribution: `1.1.0`.*

PySpark can now spill aggregation data to disk by default. Set `spark.shuffle.spill=false` to restore the previous behavior. [SPARK-2538](https://issues.apache.org/jira/browse/SPARK-2538)

### PySpark `CapturedException` import

*Attribution: `3.4.1`.*

`pyspark.sql.utils` exports `CapturedException`, so exception handlers can use `from pyspark.sql.utils import CapturedException`. [SPARK-42078](https://issues.apache.org/jira/browse/SPARK-42078)

### PySpark environments and RDD support

*Attribution: `0.8.0`.*

PySpark can run on Windows and in IPython, including the IPython Notebook. Python RDDs also support sampling and selecting a storage level.

### PySpark exception identifiers

*Attribution: `4.0.0-update-2`.*

Use `PySparkException.getCondition()` to retrieve the structured error identifier. `getErrorClass()` is deprecated. [SPARK-50915](https://issues.apache.org/jira/browse/SPARK-50915)

### PySpark Hadoop input and output

*Attribution: `1.1.0`.*

PySpark can use arbitrary Hadoop formats for input and output, including SequenceFiles and formats for HBase, Cassandra, and Avro. [SPARK-1416](https://issues.apache.org/jira/browse/SPARK-1416), [SPARK-2024](https://issues.apache.org/jira/browse/SPARK-2024)

### PySpark partition random seeds

*Attribution: `1.1.1`.*

PySpark varies the random seed by partition, so partitions can start from different random sequences. [SPARK-4148](https://issues.apache.org/jira/browse/SPARK-4148)

### PySpark pinned threads

*Attribution: `3.2.0`.*

Pinned-thread mode is enabled by default. Use `pyspark.inheritable_thread_target(fn)` when passing a target to a Python thread that needs the parent thread's Spark local properties. [SPARK-35303](https://issues.apache.org/jira/browse/SPARK-35303), [SPARK-35498](https://issues.apache.org/jira/browse/SPARK-35498)

### PySpark RDD operations

*Attribution: `0.9.1`.*

PySpark RDDs gain `top`, `zip`, `foldByKey`, `repartition`, `coalesce`, `getStorageLevel`, `setName`, and `toDebugString`.

### PySpark serialization batch size

*Attribution: `1.2.0`.*

`SparkContext` now defaults to `batchSize=0`, which picks the batch size based on serialized object size. Pass `batchSize=1024` to `SparkContext` to retain the previous fixed batch size.

### PySpark shuffle parallelism

*Attribution: `1.1.0`.*

PySpark changes how it chooses shuffle parallelism when the application leaves it unspecified. Set `spark.default.parallelism` to the number of cores in the cluster to preserve the Spark 1.0 behavior, for example `spark.default.parallelism=64` on a 64-core cluster.

### PySpark wildcard imports

*Attribution: `4.0-migration`.*

`from pyspark.sql.functions import *` now exports only functions. Import DataFrame, Column, and schema types from their defining modules.

```python
from pyspark.sql import Column, DataFrame
from pyspark.sql.types import StructType
```

### Python formatting in SQL calls

*Attribution: `3.3.0`.*

`spark.sql("SELECT * FROM {events}", events=df)` uses Python string formatting to refer to a DataFrame from the query. `pyspark.pandas.sql` also supports Python formatter placeholders. [SPARK-37516](https://issues.apache.org/jira/browse/SPARK-37516), [SPARK-37436](https://issues.apache.org/jira/browse/SPARK-37436)

### Serializer errors in PySpark `RDD.zip`

*Attribution: `1.2.2`.*

PySpark can zip RDDs that previously failed with a serializer error. [SPARK-5973](http://issues.apache.org/jira/browse/SPARK-5973)

### Session creation in PySpark Classic

*Attribution: `4.2.0-update-2`.*

PySpark Classic supports the builder's `create()` method. For a local session, use `SparkSession.builder.master("local[2]").create()`.

### Sorting an empty PySpark RDD

*Attribution: `1.1.1`.*

Calling `RDD.sortByKey()` on an empty pair RDD returns an empty RDD. [SPARK-4304](https://issues.apache.org/jira/browse/SPARK-4304)

### Sorting large PySpark partitions

*Attribution: `1.4.0`.*

PySpark's `sortBy` and `sortByKey` can hang if a single partition is larger than a worker's available memory. [SPARK-8202](https://issues.apache.org/jira/browse/SPARK-8202)

### Spark configuration from PySpark

*Attribution: `0.8.1`.*

You can set Spark configuration properties directly from Python.

### SQLSTATE for PySpark exceptions

*Attribution: `4.2.0-update-2`.*

`PySparkException.getSqlState()` can now return the SQLSTATE associated with a Python-side error when a code is available.

### Stable hashes for `None` in PySpark

*Attribution: `1.0.2`.*

PySpark hashes `None` consistently across machines, so the same key can be routed to the same partition by different workers. [SPARK-2494](https://issues.apache.org/jira/browse/SPARK-2494)

### Taking elements across empty PySpark partitions

*Attribution: `1.1.1`.*

PySpark fixes a memory-exhaustion case in `RDD.take(n)` when the action encounters empty partitions. [SPARK-3211](https://issues.apache.org/jira/browse/SPARK-3211)
