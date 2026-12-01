# Python and pandas API on Spark

- [Arrow exchange and Python functions](#arrow-exchange-and-python-functions)
- [PySpark DataFrames, types, and sessions](#pyspark-dataframes-types-and-sessions)
- [PySpark RDDs and serialization](#pyspark-rdds-and-serialization)
- [Python data sources](#python-data-sources)
- [Runtime requirements and installation](#runtime-requirements-and-installation)
- [pandas API on Spark behavior](#pandas-api-on-spark-behavior)

## Arrow exchange and Python functions

### Arrow conversion from a pandas DataFrame (2.4.7)

When `spark.createDataFrame(pdf)` uses Arrow, Spark slices the pandas rows by position so that custom index labels do not affect slicing. (SPARK-32098)

### Arrow for PySpark data exchange (4.2-migration)

PySpark uses Arrow by default for columnar data exchange with the JVM. Set `spark.sql.execution.arrow.pyspark.enabled=false` to use the previous row-based exchange.

### Arrow JVM option on JDK 9 or later (3.0.0)

Supply `-Dio.netty.tryReflectionSetAccessible=true` to JVMs that use Arrow on JDK 9 or later. [SPARK-29923](https://issues.apache.org/jira/browse/SPARK-29923)

### Arrow optimization for regular Python UDFs and UDTFs (4.2-migration)

Regular Python UDFs and UDTFs are Arrow-optimized by default. Set `spark.sql.execution.pythonUDF.arrow.enabled=false` for UDFs or `spark.sql.execution.pythonUDTF.arrow.enabled=false` for UDTFs to restore the previous execution defaults independently.

### Arrow-native Python UDFs and UDTFs (4.1.0)

PySpark provides Arrow-native UDF and UDTF decorators for functions that operate on PyArrow data. The standard `@udf` decorator also supports vectorized UDFs.

### Arrow-optimized Python UDTF types (4.1.0-update-2)

Arrow-optimized Python UDTFs support user-defined types. A UDTF with one output field can yield a scalar directly, such as `yield 7` for an integer field. [SPARK-52959](https://issues.apache.org/jira/browse/SPARK-52959), [SPARK-52934](https://issues.apache.org/jira/browse/SPARK-52934)

### Barrier execution for Python batch mapping (3.5.0)

Set `barrier=True` in `df.mapInPandas(fn, schema, barrier=True)` or `df.mapInArrow(fn, schema, barrier=True)` to launch all Python workers for the mapping stage together. [SPARK-42896](https://issues.apache.org/jira/browse/SPARK-42896)

### Barrier tasks and Python worker reuse (2.4.0)

With Python worker reuse enabled, a barrier task can run without `BarrierTaskContext`. Set `spark.python.worker.reuse=false` for PySpark jobs that rely on the barrier task context. [SPARK-25921](https://issues.apache.org/jira/browse/SPARK-25921)

### Broadcast variables in Python UDFs with I/O encryption (3.3.2)

Python UDFs can use broadcast variables when `spark.io.encryption.enabled=true`. [SPARK-40874](https://issues.apache.org/jira/browse/SPARK-40874)

### Collated strings in Python UDFs (4.0.1)

Python UDFs accept collated string columns directly as inputs.

### Grouped Arrow functions (4.0.0)

PySpark supports `applyInArrow` on grouped and cogrouped DataFrames. A grouped function can receive and return a PyArrow table, as in `spark.range(3).groupBy("id").applyInArrow(lambda group: group, "id long")`.

### Grouped-map pandas UDF output labels (2.4.0)

Spark matches string column labels in the returned pandas DataFrame to field names in the declared Spark schema. Return columns with the declared names, or use integer labels for positional matching. [SPARK-24324](https://issues.apache.org/jira/browse/SPARK-24324)

### Grouping columns in pandas UDFs (3.0.1)

Grouping column names for grouped and cogrouped pandas UDFs follow `spark.sql.caseSensitive`. With case-insensitive analysis, grouping by `key` can resolve an input column named `Key`. [SPARK-31915](https://issues.apache.org/jira/browse/SPARK-31915)

### Integer returns from decimal Python UDFs (4.1.0-update-2)

A PySpark UDF with a declared `DecimalType` return can return a Python `int`, which Spark coerces to the declared decimal type. [SPARK-52821](https://issues.apache.org/jira/browse/SPARK-52821)

### Iterator returns from mapInPandas (2026-10-apache-spark-release-notes)

A `mapInPandas` callback must return an iterator of pandas DataFrames. If the callback builds a list of output batches, return `iter(output_batches)` or yield the batches.

### Iterators in grouped Python execution (4.1.0)

Grouped `applyInArrow` accepts functions over iterators of PyArrow record batches. Grouped `applyInPandas` accepts functions over iterators of pandas DataFrames.

### Large Arrow string and binary values (4.0.0)

Set `spark.sql.execution.arrow.useLargeVarTypes=true` to use Arrow’s large variable-width string and binary types in pandas UDFs and Arrow conversions in `createDataFrame` and `toPandas`.

### Legacy PySpark UDF registration (2.3.0)

The UDF `register*` methods on PySpark `SQLContext` and `Catalog` are deprecated. Register Python UDFs through the Spark session with `spark.udf.register("my_udf", func)`.

### Memory profiling for iterator pandas UDFs (3.5.1)

PySpark skips iterator-based pandas UDFs when memory profiling is enabled. [SPARK-46663](https://issues.apache.org/jira/browse/SPARK-46663)

### Multiple Arrow record batches per stream (4.0.1)

Spark's Arrow converter can read multiple record batches from one IPC stream.

### Nullable integers in pandas UDF batches (4.2-migration)

A pandas UDF receives a nullable integer column as pandas `Int8`, `Int16`, `Int32`, or `Int64` when the batch contains nulls. Update UDF code that expected `float64` for those batches.

### Output coercion for Arrow-optimized Python UDFs and UDTFs (4.1-migration)

Arrow-optimized Python UDFs and UDTFs skip the pandas conversion step, which changes coercion when the actual output schema differs from the declared schema. Set `spark.sql.legacy.execution.pythonUDF.pandas.conversion.enabled=true` for UDFs or `spark.sql.legacy.execution.pythonUDTF.pandas.conversion.enabled=true` for UDTFs to restore the previous behavior.

### Pandas conversion with zero partitions (2.4.7)

Calling `toPandas()` on a Spark DataFrame with zero partitions returns an empty pandas DataFrame. (SPARK-32300)

### Periodic Python worker tracebacks (4.1.0-update-2)

Python workers can dump tracebacks periodically to help diagnose calls that stall. [SPARK-52579](https://issues.apache.org/jira/browse/SPARK-52579)

### PyArrow time-zone warning and logging (3.2.4)

Spark can emit the `PYARROW_IGNORE_TIMEZONE` warning without disrupting the application's logging setup. [SPARK-41989](https://issues.apache.org/jira/browse/SPARK-41989)

### PySpark Arrow interoperability (4.2.0)

PySpark supports interchange through the Arrow C data interface via PyCapsule. Grouped aggregate UDFs can receive iterators of Arrow or pandas batches and can be registered for SQL use.

### PySpark maps in Arrow transfers (3.1.1)

PySpark can transfer `MapType` columns through Arrow when converting between Spark and pandas DataFrames. [SPARK-24554](https://issues.apache.org/jira/browse/SPARK-24554)

### Python aggregate UDFs in grouping analytics (3.2.4)

Spark resolves Python aggregate UDFs in queries that use `GROUPING SETS`, `ROLLUP`, or `CUBE`. [SPARK-42259](https://issues.apache.org/jira/browse/SPARK-42259)

### Python UDFs after off-heap reads (2.4.8)

Spark 2.4.8 fixes an executor crash that could occur when a Python or pandas UDF ran directly after an off-heap vectorized read. [SPARK-33277](https://issues.apache.org/jira/browse/SPARK-33277)

### Python UDFs in subqueries (2.4.6)

Spark 2.4.6 fixes a cast exception when a subquery calls a Python UDF. [SPARK-26293](https://issues.apache.org/jira/browse/SPARK-26293)

### Python worker logging (4.1.0-update-2)

Spark can capture Python worker logs from pandas and Arrow UDFs, UDTFs, and driver-side workers. [SPARK-53975](https://issues.apache.org/jira/browse/SPARK-53975), [SPARK-53976](https://issues.apache.org/jira/browse/SPARK-53976), [SPARK-53977](https://issues.apache.org/jira/browse/SPARK-53977), [SPARK-53978](https://issues.apache.org/jira/browse/SPARK-53978)

### Query metrics for Arrow conversion to pandas (2.4.7)

The SQL query UI shows metrics for `toPandas()` calls that use Arrow. (SPARK-31903)

### Regular and pandas UDFs in one projection (2.4.0)

A projection can contain both a regular Python UDF and a scalar pandas UDF. [SPARK-24624](https://issues.apache.org/jira/browse/SPARK-24624)

### Resource profiles for Python batch mapping (4.0.0)

Supply a `ResourceProfile` through `profile=profile` when calling `mapInPandas` or `mapInArrow` to specify resource requirements for the mapping stage.

### Safe Arrow conversion by default (4.1-migration)

PyArrow now raises errors on unsafe conversions such as integer overflow, floating-point truncation, and loss of precision during PySpark DataFrame creation and return-value serialization for Arrow-enabled UDFs and pandas UDFs. Set `spark.sql.execution.pandas.convertToArrowArraySafely=false` to restore the previous behavior.

### Session-level PySpark UDF profiling (4.0.0)

Set `spark.sql.pyspark.udf.profiler=perf` for performance profiling or `memory` for memory profiling. After an action executes the UDFs, use `spark.profile.show()` to inspect the collected profiles.

### User-defined types in Arrow-optimized Python UDFs (4.1-migration)

Arrow-optimized Python UDFs support user-defined types as inputs and outputs. Set `spark.sql.execution.pythonUDF.arrow.legacy.fallbackOnUDT=true` to use regular UDF execution for these types.

## PySpark DataFrames, types, and sessions

### Built-in list type hints on Python 3.11+ (3.4.4)

PySpark's type-hint handling recognizes built-in generic list annotations such as `list[int]` on Python 3.11 and later. [SPARK-45988](https://issues.apache.org/jira/browse/SPARK-45988)

### Cancelling PySpark session operations (4.0.0)

Spark Classic exposes the session interruption APIs in PySpark. Use `spark.interruptOperation(operation_id)` for a single operation, `spark.interruptTag(tag)` for operations marked with `spark.addTag(tag)`, or `spark.interruptAll()` for all running operations in the session.

### Complex metrics in PySpark observations (4.1.0-update-2)

PySpark observations support complex results, so an observed metric can return a value such as an array from `collect_list`. [SPARK-53544](https://issues.apache.org/jira/browse/SPARK-53544)

### Conditional overwrites in PySpark V2 writes (3.2.3)

PySpark forwards the `Column` predicate in `DataFrameWriterV2.overwrite(condition)` to the JVM, enabling conditional overwrite on tables that support it. [SPARK-40117](https://issues.apache.org/jira/browse/SPARK-40117)

### DataFrame creation from NumPy arrays (4.2-migration)

`SparkSession.createDataFrame` converts a NumPy `ndarray` directly to Arrow and requires PyArrow for this input. Check inferred schemas that previously relied on NumPy dtype mapping with Arrow disabled, since inference now follows Arrow's type mapping.

### Dotted column names in PySpark (1.5.0)

String column references now interpret dots as qualifiers or nested-field separators, as in `df["payload.score"]`. Quote an identifier containing literal dots with backticks, as in ``df["`payload.score`"]``.

### Explicit values in PySpark `replace` (2.3.0)

Pass `value` explicitly when `to_replace` is a scalar or list. To replace a string with null, use `df.replace("?", None)` or `df.replace({"?": None})`.

### Inferred PySpark map schemas (4.0-migration)

PySpark infers a map column's schema by merging types across all pairs in the map. Set `spark.sql.pyspark.legacy.inferMapTypeFromFirstPair.enabled=true` to infer from the first non-null pair only.

### Inferring nested Python dictionaries as structs (3.2.0)

Set `spark.sql.pyspark.inferNestedDictAsStruct.enabled=true` before calling `createDataFrame` to infer nested dictionaries as `StructType`. The default infers them as `MapType`. [SPARK-35929](https://issues.apache.org/jira/browse/SPARK-35929)

### Invalid operators on PySpark columns (1.4.1)

PySpark raises an exception for unsupported operators on DataFrame columns. Combine column predicates with `&`, `|`, and `~`. [SPARK-8573](https://issues.apache.org/jira/browse/SPARK-8573)

```python
df.filter((df.score > 0) & (df.score < 10))
```

### Legacy inference for nested arrays (3.4.4)

PySpark schema inference honors the legacy `inferArrayTypeFromFirstElement` setting at nested array levels, where the first element determines the inferred element type when the setting is enabled. [SPARK-48248](https://issues.apache.org/jira/browse/SPARK-48248)

### Non-ASCII characters in PySpark columns (1.4.1)

PySpark adds support for non-ASCII characters in DataFrame columns. [SPARK-8766](https://issues.apache.org/jira/browse/SPARK-8766)

### Partitioning arguments in PySpark V2 writes (3.1.3)

PySpark’s `DataFrameWriterV2.partitionedBy(...)` correctly forwards the partitioning arguments to the JVM when specifying how to partition a new V2 table. [SPARK-37079](https://issues.apache.org/jira/browse/SPARK-37079)

### Protobuf descriptor bytes in PySpark (3.5.0)

Pass a serialized descriptor set directly to `from_protobuf` or `to_protobuf` through `binaryDescriptorSet`. For example, use `from_protobuf("payload", "Event", binaryDescriptorSet=descriptor_bytes)`. [SPARK-43799](https://issues.apache.org/jira/browse/SPARK-43799)

### PySpark call sites in the application UI (0.9.0)

The application UI shows the Python call site for each running PySpark job, so you can trace it back to the code that launched it.

### PySpark `CapturedException` import (3.4.1)

`pyspark.sql.utils` exports `CapturedException`, so exception handlers can use `from pyspark.sql.utils import CapturedException`. [SPARK-42078](https://issues.apache.org/jira/browse/SPARK-42078)

### PySpark context logging (4.0.1)

The PySpark context logger stops propagating its records to stdout.

### PySpark exception identifiers (4.0.0-update-2)

Use `PySparkException.getCondition()` to retrieve the structured error identifier. `getErrorClass()` is deprecated. [SPARK-50915](https://issues.apache.org/jira/browse/SPARK-50915)

### PySpark literals with cached DataFrames (2.4.8)

Spark 2.4.8 fixes incorrect results that could occur when `pyspark.sql.functions.lit()` was used with DataFrame caching. [SPARK-32635](https://issues.apache.org/jira/browse/SPARK-32635)

### PySpark on YARN (1.0.0)

PySpark applications can now run on YARN.

### PySpark pinned threads (3.2.0)

Pinned-thread mode is enabled by default. Use `pyspark.inheritable_thread_target(fn)` when passing a target to a Python thread that needs the parent thread's Spark local properties. [SPARK-35303](https://issues.apache.org/jira/browse/SPARK-35303), [SPARK-35498](https://issues.apache.org/jira/browse/SPARK-35498)

### PySpark `TimestampNTZType` export (3.4.1)

The public exports of `pyspark.sql.types` include `TimestampNTZType`. Use `TimestampNTZType()` in a schema for timestamp values without a time zone. [SPARK-43759](https://issues.apache.org/jira/browse/SPARK-43759)

### PySpark wildcard imports (4.0-migration)

`from pyspark.sql.functions import *` now exports only functions. Import DataFrame, Column, and schema types from their defining modules.

```python
from pyspark.sql import Column, DataFrame
from pyspark.sql.types import StructType
```

### Python bytes for binary values (4.1-migration)

PySpark consistently maps `BinaryType` to Python `bytes` by default. Set `spark.sql.execution.pyspark.binaryAsBytes=false` to restore `bytearray` for DataFrame APIs, data sources, and UDFs and UDTFs without Arrow optimization.

### Python formatting in SQL calls (3.3.0)

`spark.sql("SELECT * FROM {events}", events=df)` uses Python string formatting to refer to a DataFrame from the query. `pyspark.pandas.sql` also supports Python formatter placeholders. [SPARK-37516](https://issues.apache.org/jira/browse/SPARK-37516), [SPARK-37436](https://issues.apache.org/jira/browse/SPARK-37436)

### Session creation in PySpark Classic (4.2.0-update-2)

PySpark Classic supports the builder's `create()` method. For a local session, use `SparkSession.builder.master("local[2]").create()`.

### Spark configuration from PySpark (0.8.1)

You can set Spark configuration properties directly from Python.

### SQLSTATE for PySpark exceptions (4.2.0-update-2)

`PySparkException.getSqlState()` can now return the SQLSTATE associated with a Python-side error when a code is available.

### Standalone PySpark scripts under IPython (0.9.2)

You can now run standalone PySpark scripts under IPython. [SPARK-1134](https://issues.apache.org/jira/browse/SPARK-1134)

### Year-month intervals in PySpark collect (4.0-migration)

Spark 4.0 changes collection of `YearMonthIntervalType` values. Set `PYSPARK_YM_INTERVAL_LEGACY=1` to make `DataFrame.collect()` return their underlying integers.

## PySpark RDDs and serialization

### Hangs with large PySpark broadcasts (1.2.2)

Spark 1.2.2 fixes a hang when PySpark applications use large broadcast variables. [SPARK-5363](http://issues.apache.org/jira/browse/SPARK-5363)

### Large PySpark broadcasts (1.2.0)

PySpark can broadcast values larger than 2 GB. [SPARK-3721](https://issues.apache.org/jira/browse/SPARK-3721)

### `None` keys in PySpark `partitionBy` (0.9.2)

The default hash used by `partitionBy` now handles `None` keys. [SPARK-1468](https://issues.apache.org/jira/browse/SPARK-1468)

### PySpark aggregation spills to disk (1.1.0)

PySpark can now spill aggregation data to disk by default. Set `spark.shuffle.spill=false` to restore the previous behavior. [SPARK-2538](https://issues.apache.org/jira/browse/SPARK-2538)

### PySpark environments and RDD support (0.8.0)

PySpark can run on Windows and in IPython, including the IPython Notebook. Python RDDs also support sampling and selecting a storage level.

### PySpark Hadoop input and output (1.1.0)

PySpark can use arbitrary Hadoop formats for input and output, including SequenceFiles and formats for HBase, Cassandra, and Avro. [SPARK-1416](https://issues.apache.org/jira/browse/SPARK-1416), [SPARK-2024](https://issues.apache.org/jira/browse/SPARK-2024)

### PySpark partition random seeds (1.1.1)

PySpark varies the random seed by partition, so partitions can start from different random sequences. [SPARK-4148](https://issues.apache.org/jira/browse/SPARK-4148)

### PySpark RDD operations (0.9.1)

PySpark RDDs gain `top`, `zip`, `foldByKey`, `repartition`, `coalesce`, `getStorageLevel`, `setName`, and `toDebugString`.

### PySpark serialization batch size (1.2.0)

`SparkContext` now defaults to `batchSize=0`, which picks the batch size based on serialized object size. Pass `batchSize=1024` to `SparkContext` to retain the previous fixed batch size.

### PySpark shuffle parallelism (1.1.0)

PySpark changes how it chooses shuffle parallelism when the application leaves it unspecified. Set `spark.default.parallelism` to the number of cores in the cluster to preserve the Spark 1.0 behavior, for example `spark.default.parallelism=64` on a 64-core cluster.

### Serializer errors in PySpark `RDD.zip` (1.2.2)

PySpark can zip RDDs that previously failed with a serializer error. [SPARK-5973](http://issues.apache.org/jira/browse/SPARK-5973)

### Sorting an empty PySpark RDD (1.1.1)

Calling `RDD.sortByKey()` on an empty pair RDD returns an empty RDD. [SPARK-4304](https://issues.apache.org/jira/browse/SPARK-4304)

### Sorting large PySpark partitions (1.4.0)

PySpark's `sortBy` and `sortByKey` can hang if a single partition is larger than a worker's available memory. [SPARK-8202](https://issues.apache.org/jira/browse/SPARK-8202)

### Stable hashes for `None` in PySpark (1.0.2)

PySpark hashes `None` consistently across machines, so the same key can be routed to the same partition by different workers. [SPARK-2494](https://issues.apache.org/jira/browse/SPARK-2494)

### Taking elements across empty PySpark partitions (1.1.1)

PySpark fixes a memory-exhaustion case in `RDD.take(n)` when the action encounters empty partitions. [SPARK-3211](https://issues.apache.org/jira/browse/SPARK-3211)

## Python data sources

### Python data source Arrow schema validation (4.2-migration)

Python data sources must return Arrow column types that match their declared schema. A column type mismatch raises `DATA_SOURCE_RETURN_SCHEMA_MISMATCH`.

### Python data source registration scope (4.0.0-update-2)

`spark.dataSource.register(MySource)` registers the provider for that Spark session. Register the source in each session that uses it and choose a name distinct from built-in provider names. [SPARK-45600](https://issues.apache.org/jira/browse/SPARK-45600), [SPARK-46522](https://issues.apache.org/jira/browse/SPARK-46522)

### Python data-source filter pushdown (4.1.0)

Python data sources can accept filters for evaluation in the reader, before rows reach Spark.

### Replacing a statically registered Python data source (4.1.0-update-2)

Call `spark.dataSource.register(MySource)` with a provider that advertises the same name as a statically registered Python data source to override it in the session. [SPARK-51919](https://issues.apache.org/jira/browse/SPARK-51919)

## Runtime requirements and installation

### Initial PySpark support (0.7.0)

PySpark runs standalone programs and interactive shells on CPython, so Python code can call native libraries such as NumPy and SciPy. The initial API supports RDDs, accumulators, broadcast variables, and HDFS input and output. [Python programming guide](https://spark.apache.org/docs/0.7.0/python-programming-guide.html)

### NumPy compatibility (3.4.4)

PySpark workloads that use NumPy require `numpy>=1.15,<2`. Install a compatible version with `python -m pip install "numpy>=1.15,<2"`. [SPARK-48710](https://issues.apache.org/jira/browse/SPARK-48710)

### NumPy minimum version

**1.0.0.** The PySpark NumPy minimum drops from 1.7 to 1.4.

**4.1.0-update-2.** PySpark's minimum NumPy version is `1.22`. [SPARK-52844](https://issues.apache.org/jira/browse/SPARK-52844)

### pandas conversion requirements (2.3.0)

PySpark requires pandas 0.19.2 or newer for conversions such as `toPandas()` and `createDataFrame()` from a pandas DataFrame. Timestamp conversions now honor the Spark SQL session time zone.

### Py4J compatibility (3.5.8)

PySpark accepts the dependency requirement `py4j>=0.10.9.7,<0.10.9.10`.

### PyArrow and pandas minimum versions

**4.1-migration.** The minimum supported versions for PySpark are pandas `2.2.0` and PyArrow `15.0.0`.

**4.2-migration.** The minimum supported PyArrow version for PySpark is now `18.0.0`.

### PyArrow version cap (3.5.2)

PySpark 3.5.2 requires `pyarrow<13.0.0` for workloads that use PyArrow. To install a compatible version, run `python -m pip install "pyarrow<13.0.0"`. [SPARK-47432](https://issues.apache.org/jira/browse/SPARK-47432)

### PyPI preview versions (4.0.1)

Use the `X.Y.Z.dev1` version form when pinning the first PySpark preview on PyPI. The `pyspark-client` package also supports preview uploads.

### PyPy support (4.2-migration)

Spark 4.2 drops official PyPy support. Run PySpark on CPython.

### PySpark installation from PyPI (2.2.0)

Spark 2.2 is available as a Python package. To install this release, run `pip install pyspark==2.2.0`.

### PySpark runtime requirements (3.3.0)

PySpark drops Python 3.6 support and raises the minimum supported pandas version to 1.0.5. [SPARK-36977](https://issues.apache.org/jira/browse/SPARK-36977), [SPARK-37465](https://issues.apache.org/jira/browse/SPARK-37465)

### Python 3 support in Spark 1.4 (news)

Spark 1.4 is the first release to support running PySpark on both Python 2 and Python 3. [Spark news archive](https://spark.apache.org/news/index.html)

### Python runtime compatibility

**2026-10-apache-spark-release-notes.** Spark 4.3 drops Python 3.10 support and raises the minimum NumPy version to `1.23.2`.

**4.1.0.** PySpark requires Python 3.10 or later. Python 3.14 is supported in Spark Classic, `pyspark-client`, and `pyspark-connect`.

## pandas API on Spark behavior

### Column order in pandas-on-Spark stack (4.0-migration)

`DataFrame.stack()` in pandas API on Spark preserves the input column order. Code that relied on lexicographic order needs to sort explicitly.

### Default pandas API on Spark index (3.3.0)

The default generated index is `distributed-sequence`. Set `compute.default_index_type` explicitly when code depends on another index type. [SPARK-37649](https://issues.apache.org/jira/browse/SPARK-37649), [SPARK-36709](https://issues.apache.org/jira/browse/SPARK-36709)

### Dropping missing labels in pandas API on Spark (4.2-migration)

`DataFrame.drop` and `Series.drop` now raise `KeyError` if any requested label is missing. Pass `errors="ignore"` to drop the labels that exist.

### Inclusive boundaries in pandas API on Spark (4.0.0-update-2)

`pyspark.pandas.date_range` replaces `closed` with `inclusive`, as in `pyspark.pandas.date_range("2025-01-01", "2025-01-03", inclusive="left")`. `Series.between` now takes strings such as `"both"` or `"neither"` for `inclusive` and rejects booleans. [SPARK-43709](https://issues.apache.org/jira/browse/SPARK-43709), [SPARK-45180](https://issues.apache.org/jira/browse/SPARK-45180)

### List aggregation with pandas-on-Spark groupby (4.0-migration)

`DataFrameGroupBy.agg()` with a list of aggregations honors `as_index=False`. In that case the grouping keys appear as columns.

### Missing decimal values cast to boolean (4.0-migration)

In pandas API on Spark, casting decimal data to boolean with `astype` converts missing values to `True`. The previous conversion yielded `False`.

### pandas API on Spark and ANSI mode

**4.0-migration.** Pandas API on Spark raises an exception when the underlying session uses ANSI mode. Set `spark.sql.ansi.enabled=false` for pandas-on-Spark workloads, or set the pandas-on-Spark option `compute.fail_on_ansi_mode` to `False` to bypass the guard while keeping ANSI mode enabled.

**4.1-migration.** Pandas API on Spark supports ANSI mode by default with `compute.ansi_mode_support=True`. The `compute.fail_on_ansi_mode` safeguard takes effect only when `compute.ansi_mode_support` is `False`.

### pandas-on-Spark cross-frame operations (4.0-migration)

Operations across different frames are enabled by default. Set `compute.ops_on_diff_frames` to `False` to restore the earlier restriction.

### pandas-on-Spark equality assertions (4.0-migration)

Replace `pyspark.testing.assertPandasOnSparkEqual` with `pyspark.pandas.testing.assert_frame_equal` when comparing pandas-on-Spark DataFrames.

### pandas-on-Spark MultiIndex append (4.0-migration)

The result of `MultiIndex.append()` drops the index names. Reapply names explicitly if downstream operations depend on them.

### Row-wise pandas API on Spark operations (4.2.0)

`DataFrame.all`, `any`, `rank`, `idxmax`, `idxmin`, and `nunique` support `axis=1`. `DataFrame.update` accepts `filter_func` and `errors`.

### Unlimited rows in pandas-on-Spark styling (3.2.3)

`DataFrame.style` accepts `compute.max_rows=None`. With `pyspark.pandas` imported as `ps`, use `ps.set_option("compute.max_rows", None)` to style all rows. [SPARK-40270](https://issues.apache.org/jira/browse/SPARK-40270)
