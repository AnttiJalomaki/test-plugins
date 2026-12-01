# SQL and DataFrames

- [Aggregates, windows, and sketches](#aggregates-windows-and-sketches)
- [Catalogs, views, namespaces, and DDL](#catalogs-views-namespaces-and-ddl)
- [DataFrames, Datasets, encoders, and query execution](#dataframes-datasets-encoders-and-query-execution)
- [Joins, subqueries, CTEs, and relation operators](#joins-subqueries-ctes-and-relation-operators)
- [SQL routines, scripts, and parameter binding](#sql-routines-scripts-and-parameter-binding)
- [Types, expressions, functions, and null semantics](#types-expressions-functions-and-null-semantics)
- [Writing tables and modifying rows](#writing-tables-and-modifying-rows)

## Aggregates, windows, and sketches

### Aggregation with duplicate field names (3.0.2)

Spark fixes incorrect aggregate results that could occur when the input contained duplicate field names. [SPARK-33726](https://issues.apache.org/jira/browse/SPARK-33726)

### Approximate top-k aggregation (4.1.0)

`approx_top_k` counts nulls among the candidate values. To aggregate in stages, use `approx_top_k_accumulate`, merge the intermediate states with `approx_top_k_combine`, and read the result with `approx_top_k_estimate`.

### Bloom filters and count-min sketches (2.0.0)

Spark SQL can build Bloom filters for approximate membership tests and count-min sketches for approximate frequency estimates.

### Casts in HAVING aggregates (2.4.6)

Spark 2.4.6 corrects results when a `HAVING` aggregate expression contains a cast. [SPARK-31519](https://issues.apache.org/jira/browse/SPARK-31519)

### Continuous percentiles over a window (3.4.0)

`PERCENTILE_CONT` works as a window function. For example, `SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY score) OVER (PARTITION BY team) FROM results` returns the team median on each result row. [SPARK-38219](https://issues.apache.org/jira/browse/SPARK-38219)

### Cumulative counter deltas (2026-10-apache-spark-release-notes)

Use the `counter_diff` window function to convert cumulative counter readings to deltas.

### Deduplication of binary values in collect_set (2.4.6)

`collect_set(binary_col)` collapses values with identical bytes into one array element. [SPARK-31500](https://issues.apache.org/jira/browse/SPARK-31500)

### Empty grouping sets on empty input (4.2-migration)

`GROUP BY GROUPING SETS (())`, `GROUP BY CUBE()`, and `GROUP BY ROLLUP()` now produce one grand-total row on empty input. Set `spark.sql.analyzer.lowerEmptyGroupingSetToGlobalAggregate.enabled=false` to restore the previous zero-row result.

```sql
SELECT COUNT(*) FROM range(0) GROUP BY GROUPING SETS (());
```

### Filtering window results with `QUALIFY` (4.2.0)

Use `QUALIFY` to filter rows by a window function in the same query, as in `SELECT id FROM range(3) QUALIFY row_number() OVER (ORDER BY id) = 1`.

### Filters on window aggregates (4.2.0)

Place the filter before `OVER`, as in `SELECT count(*) FILTER (WHERE id > 0) OVER () FROM range(3)`.

### FIRST and LAST in queries with distinct aggregates (2.4.7)

Spark fixes an evaluation error involving the `ignoreNulls` argument to `FIRST` and `LAST` in queries with distinct aggregates. (SPARK-32344)

### Global aggregates on single-bucket tables (3.1.3)

A global aggregate such as `SELECT count(*) FROM t` returns a single row when `t` is a table with exactly one bucket. [SPARK-36489](https://issues.apache.org/jira/browse/SPARK-36489)

### Grouped collection of empty structs (3.1.2)

`collect_list(struct())` works with `GROUP BY`, as in `SELECT k, collect_list(struct()) FROM events GROUP BY k`. [SPARK-34714](https://issues.apache.org/jira/browse/SPARK-34714)

### Grouping by a selected expression (1.2.1)

Spark SQL accepts a selected expression when that same expression appears in `GROUP BY`. [SPARK-4296](https://issues.apache.org/jira/browse/SPARK-4296)

```sql
SELECT amount + 1, COUNT(*) FROM sales GROUP BY amount + 1
```

### Grouping by maps (4.0.0)

`GROUP BY` accepts map columns and complex types that contain maps. For example, `SELECT attributes, count(*) FROM events GROUP BY attributes` groups rows by their attribute maps.

### Grouping IDs with explicit grouping columns (3.2.3)

Spark preserves explicit grouping columns in queries that combine `GROUP BY` expressions with `GROUPING SETS`, which can change `grouping_id()` values on upgrade. Set `spark.sql.legacy.groupingIdWithAppendedUserGroupBy=true` to restore the earlier calculation. [SPARK-40218](https://issues.apache.org/jira/browse/SPARK-40218), [SPARK-40562](https://issues.apache.org/jira/browse/SPARK-40562)

### Grouping sets syntax (3.2.0)

The form `GROUP BY a, b GROUPING SETS ((a), (b), ())` is deprecated. Use `GROUP BY GROUPING SETS ((a), (b), ())`. [SPARK-34932](https://issues.apache.org/jira/browse/SPARK-34932)

### `HAVING` on `CUBE` aggregates (4.0.1-update-2)

Spark fixes aggregation queries that combine `GROUP BY CUBE(...)` with a `HAVING` filter. [SPARK-53094](https://issues.apache.org/jira/browse/SPARK-53094)

### HAVING with GROUPING SETS (2.4.6)

Spark 2.4.6 corrects results from queries that combine `GROUPING SETS` with a `HAVING` filter. [SPARK-31663](https://issues.apache.org/jira/browse/SPARK-31663)

### HAVING without GROUP BY (2.4.0)

`HAVING` without `GROUP BY` treats all input rows as one group. For example, `SELECT count(*) FROM events HAVING count(*) > 5` emits a count only when the condition holds. [SPARK-25708](https://issues.apache.org/jira/browse/SPARK-25708)

### Input and output types of `percentile_approx` (2.3.0)

`percentile_approx` now accepts dates and timestamps in addition to numeric inputs. The result uses the input type, so code that expects numeric percentiles as doubles should cast the result explicitly.

### KLL and Theta sketches (4.1.0)

Spark SQL supports KLL sketches for approximate quantiles and Theta sketches for approximate distinct counts and set operations.

### LEAD and LAG behavior (2.0.0)

In 2.0.0, `LEAD` and `LAG` skip null inputs. With a constant input expression, they can fail to return the supplied default when the offset row falls outside the partition.

### Literal arguments in aggregates (3.5.4)

An aggregate retains its literal arguments when a matching expression also appears in the `GROUP BY` clause. [SPARK-49261](https://issues.apache.org/jira/browse/SPARK-49261)

### Null handling in collection aggregates (4.2.0)

`array_agg`, `collect_list`, and `collect_set` accept `IGNORE NULLS` or `RESPECT NULLS`, as in `SELECT collect_list(v) RESPECT NULLS FROM VALUES (1), (NULL) AS t(v)`.

### Null handling in first and last aggregates (1.6.0)

`first` and `last` include nulls by default. Pass `true` as the second argument to skip them, as in `first(value, true)` or `last(value, true)`. [SPARK-9740](https://issues.apache.org/jira/browse/SPARK-9740)

### Nulls in frequent-item arrays (2.4.7)

The array columns returned by `df.stat.freqItems(...)` have a schema that can represent null items when the input contains nulls. (SPARK-28818)

### Ordered mode aggregate (4.0.0)

Order `MODE()` to control how it breaks ties. `SELECT MODE() WITHIN GROUP (ORDER BY score DESC) FROM ratings` returns the largest score when several scores tie for most frequent.

### Rank filters with different window frames (3.5.1)

When a query filters on a rank-like window result, Spark accounts for other window functions with different frames before limiting the rows in each partition. This preserves results for windows that need rows beyond the rank limit. [SPARK-45543](https://issues.apache.org/jira/browse/SPARK-45543)

### Ranked aggregates, vectors, and sketches (4.2.0)

Pass a third argument to `min_by` or `max_by` to request K values, as in `SELECT max_by(id, id, 2) FROM range(3)`. SQL also provides vector distance, similarity, normalization, norm, sum, and average, plus Tuple sketches and Tuple/Theta set operations.

### Repeated grouping sets (2.4.5)

Repeating a grouping set in `GROUPING SETS` now yields the correct aggregate values for that grouping. [SPARK-29708](https://issues.apache.org/jira/browse/SPARK-29708)

### Single distinct aggregate planning (1.6.0)

Spark uses a new plan for queries with a single distinct aggregate. Set `spark.sql.specializeSingleDistinctAggPlanning=true` to restore the Spark 1.5 plan. [SPARK-9241](https://issues.apache.org/jira/browse/SPARK-9241), [SPARK-12077](https://issues.apache.org/jira/browse/SPARK-12077)

### Sum of all-null inputs (1.5.0)

`SUM` over all-null inputs returns `NULL` again. Spark 1.4 returned zero for those inputs. [SPARK-8828](https://issues.apache.org/jira/browse/SPARK-8828)

### Top-k filters with partition-size-dependent window functions (3.5.7-update-2)

Spark keeps the full window partition for functions such as `ntile` when a rank filter selects only the top rows from the same window. This preserves results that depend on the partition size. [SPARK-46941](https://issues.apache.org/jira/browse/SPARK-46941)

### Variance defaults to sample variance (1.6.0)

`variance(x)` is now an alias of `var_samp(x)`. Call `var_pop(x)` explicitly for population variance. [SPARK-11490](https://issues.apache.org/jira/browse/SPARK-11490)

### Window offsets larger than the partition (3.3.4)

With `IGNORE NULLS`, `LEAD` and `LAG` use the specified default when the offset exceeds the partition size. For example, `LEAD(v, 3, -1) IGNORE NULLS OVER (ORDER BY id)` returns `-1` for both rows of a two-row partition. [SPARK-45430](https://issues.apache.org/jira/browse/SPARK-45430)

### Windows over existing time windows (3.5.4)

A `window` result can serve as the time input to another `window` or to `session_window`. [SPARK-49836](https://issues.apache.org/jira/browse/SPARK-49836)

## Catalogs, views, namespaces, and DDL

### Absolute table locations (3.2.2)

`CREATE TABLE` and `ALTER TABLE` preserve absolute file paths in table locations. For example, `ALTER TABLE events SET LOCATION '/data/events'` uses the absolute path `/data/events`. [SPARK-38236](https://issues.apache.org/jira/browse/SPARK-38236)

### Altering multiple columns (4.0.0)

Combine column changes in a single `ALTER COLUMN` command on a compatible catalog. For example, `ALTER TABLE events ALTER COLUMN event_id COMMENT 'Event ID', source COMMENT 'Origin'` updates both comments.

### ANSI mode stored with views (4.0.1)

Spark saves the value of `spark.sql.ansi.enabled` when it creates a view. When querying a view with no stored value, Spark assumes ANSI mode is enabled.

### Built-in and session namespaces (4.2-migration)

The virtual `system` catalog exposes built-in and `SparkSessionExtensions` functions through `system.builtin`, and temporary views, temporary functions, and session variables through `system.session`. Two-part references such as `builtin.f()` and `session.f()` now search the corresponding system namespace before the current catalog.

Use an explicit catalog prefix such as `spark_catalog.session.x` to reach a persistent object, or set `spark.sql.legacy.persistentCatalogFirst=true` to restore current-catalog precedence.

### Built-in session catalog selection (4.0.0)

Set `--conf spark.sql.catalog.spark_catalog=builtin` to select Spark’s built-in session catalog when launch configuration would otherwise provide a catalog implementation.

### Cache invalidation with `REFRESH TABLE` (3.0.2)

`REFRESH TABLE` invalidates cached queries that depend on the target table even when the table itself is uncached. This applies to Data Source V2 tables as well. [SPARK-33290](https://issues.apache.org/jira/browse/SPARK-33290), [SPARK-33435](https://issues.apache.org/jira/browse/SPARK-33435)

### Cache refresh after loading data or changing location (3.0.2)

`LOAD DATA` and `ALTER TABLE ... SET LOCATION` refresh the table cache for V1 tables. [SPARK-34213](https://issues.apache.org/jira/browse/SPARK-34213), [SPARK-34262](https://issues.apache.org/jira/browse/SPARK-34262)

### Cache refresh after partition changes (3.0.2)

`ALTER TABLE` refreshes affected caches after adding, dropping, renaming, or recovering partitions. [SPARK-33950](https://issues.apache.org/jira/browse/SPARK-33950), [SPARK-34011](https://issues.apache.org/jira/browse/SPARK-34011), [SPARK-34027](https://issues.apache.org/jira/browse/SPARK-34027), [SPARK-34055](https://issues.apache.org/jira/browse/SPARK-34055)

### Case sensitivity in partition specifications (2.4.8)

`SHOW TABLE EXTENDED` resolves partition column names according to `spark.sql.caseSensitive`. With case-insensitive resolution, `PARTITION (REGION = 'west')` can match a partition column named `region`. [SPARK-33588](https://issues.apache.org/jira/browse/SPARK-33588)

### Case sensitivity when setting V1 partition locations (3.1.2)

`ALTER TABLE ... PARTITION (...) SET LOCATION` resolves V1 partition column names using `spark.sql.caseSensitive`. With case-insensitive analysis, `PARTITION (REGION = 'west')` can match a column named `region`. [SPARK-34543](https://issues.apache.org/jira/browse/SPARK-34543)

### Catalog selection with session variables (4.2-migration)

`SET CATALOG name` uses the value of a matching session variable or falls back to the bare name if no such variable exists. Use a string literal such as `SET CATALOG 'spark_catalog'` to select a catalog by name regardless of session variables.

### Catalog-registered functions in temporary views (3.2.1)

A temporary view can call a temporary function registered through the catalog API. Spark records the function reference with the view. [SPARK-37202](https://issues.apache.org/jira/browse/SPARK-37202)

### Collation when altering string columns (4.0.1)

Altering an existing string column to bare `STRING` preserves its collation. For example, `ALTER TABLE events ALTER COLUMN source TYPE STRING` keeps the column's current collation.

### Column defaults with qualified table names (3.4.1)

Column `DEFAULT` assignments can resolve the target column's default when the table name has multiple parts, such as `analytics.events`. [SPARK-43085](https://issues.apache.org/jira/browse/SPARK-43085)

### Comments on `CHAR` and `VARCHAR` columns (3.4.4)

`ALTER TABLE t ALTER COLUMN c COMMENT 'New comment'` can update the comment on a `CHAR` or `VARCHAR` column. [SPARK-49843](https://issues.apache.org/jira/browse/SPARK-49843)

### Current-value functions in column defaults (3.5.2)

Column defaults can use `current_*` functions. For example, `CREATE TABLE events (id BIGINT, created_at TIMESTAMP DEFAULT current_timestamp()) USING parquet` defines a default timestamp for inserts that omit `created_at`. [SPARK-49054](https://issues.apache.org/jira/browse/SPARK-49054)

### Custom functions in temporary views with CTEs (3.0.3)

A temporary view can call a custom function when its defining query uses a common table expression. [SPARK-34421](https://issues.apache.org/jira/browse/SPARK-34421)

### Dropping views (4.2.0)

`DROP TABLE` can now drop a view. Check the object type before issuing it if the operation should only remove tables.

### Duplicate output names in views (3.0.3)

Spark rejects view definitions whose queries produce duplicate output column names. Give repeated names distinct aliases in the select list. [SPARK-34719](https://issues.apache.org/jira/browse/SPARK-34719)

### Hint settings saved with views (3.1.2)

Views capture `spark.sql.optimizer.disableHints` at creation. Hints in the view definition follow that saved setting when the view is queried. [SPARK-34613](https://issues.apache.org/jira/browse/SPARK-34613)

### Idempotent DDL (1.0.1)

Spark SQL supports idempotent DDL operations, which you can rerun when the requested catalog state already holds. [SPARK-2191](https://issues.apache.org/jira/browse/SPARK-2191)

### Invalid column defaults in ALTER TABLE (3.4.2)

`ALTER TABLE … ALTER COLUMN … SET DEFAULT` reports an error when the new default is invalid for the target column. [SPARK-45075](https://issues.apache.org/jira/browse/SPARK-45075)

### JSON catalog command output (2026-10-apache-spark-release-notes)

`SHOW TABLES`, `SHOW TABLE EXTENDED`, and `SHOW PARTITIONS` accept `AS JSON` for machine-readable output, as in `SHOW TABLES AS JSON;`.

### Managed table paths in the default database (2.1.0)

New managed tables in the `default` database use that database's location when no table location is specified.

### Metric views (4.2.0)

Use `CREATE VIEW ... WITH METRICS` to define reusable metrics declaratively in YAML and query the resulting metric view with `SELECT`.

### Missing metadata for split table properties (3.5.8-update-2)

Spark reads a large table property stored in parts only when its `numParts` marker is present. [SPARK-53598](https://issues.apache.org/jira/browse/SPARK-53598)

### Null partition specifications (3.0.2)

An unquoted `NULL` in a partition specification, as in `PARTITION (region = NULL)`, denotes a null partition value. [SPARK-33591](https://issues.apache.org/jira/browse/SPARK-33591)

### Occupied managed table locations (2.4.0)

Creating a managed table fails if its default warehouse location already contains data. To use the files in place, register an external table with `LOCATION`. [SPARK-19724](https://issues.apache.org/jira/browse/SPARK-19724)

### Partition statistics (2.2.0)

`ANALYZE TABLE` can collect statistics for a named partition of a partitioned table.

```sql
ANALYZE TABLE events PARTITION (dt = '2017-07-01') COMPUTE STATISTICS;
```

### Persisted inferred table schemas (2.1.0)

When a registered table omits its schema, Spark saves the inferred schema in the metastore. Later queries reuse that schema, even if the underlying files change.

### Qualifiers on temporary objects (4.2-migration)

`CREATE TEMPORARY VIEW`, `CREATE TEMPORARY FUNCTION`, and their corresponding `DROP` statements accept unqualified names and the `session` and `system.session` qualifiers. Spark rejects other qualifiers with `INVALID_TEMP_OBJ_QUALIFIER`.

```sql
CREATE TEMPORARY VIEW system.session.v AS SELECT 1 AS id;
DROP VIEW session.v;
```

### References in views with a default collation (4.0.1-update-2)

Spark resolves reference data types in the context of the view's default collation. [SPARK-52313](https://issues.apache.org/jira/browse/SPARK-52313)

### Reserved words in DDL (1.3.1)

Spark SQL can use reserved words as identifiers in DDL statements. [SPARK-6250](http://issues.apache.org/jira/browse/SPARK-6250)

### Schema defaults for collation (4.1.0)

Tables and views can inherit the schema's default collation. Set it when creating a schema with `CREATE SCHEMA events DEFAULT COLLATION UTF8_LCASE`.

### Session catalog's default database (3.4.0)

Set `spark.sql.catalog.spark_catalog.defaultDatabase=analytics` before starting a session to use `analytics` as the session catalog's initial database. [SPARK-35242](https://issues.apache.org/jira/browse/SPARK-35242)

### SQL name-resolution path (4.2-migration)

Set `spark.sql.path.enabled=true` to enable `SET PATH` and path-based resolution of unqualified routines, tables, views, and session variables. Configure the default with `spark.sql.defaultPath` and inspect the active path with `SELECT current_path()`.

With the flag at its default of `false`, Spark uses a fixed path and rejects `SET PATH` with `UNSUPPORTED_FEATURE.SET_PATH_WHEN_DISABLED`.

### Static warehouse directory (2.1.0)

Set `spark.sql.warehouse.dir` before the first `SparkSession` starts, for example with `spark-submit --conf spark.sql.warehouse.dir=/data/warehouse app.py`. All sessions in the application share this value.

### Switching the current catalog in SQL (3.3.0)

Run `SET CATALOG analytics` before issuing queries that should resolve unqualified names in that catalog. [SPARK-36841](https://issues.apache.org/jira/browse/SPARK-36841)

### Table commands (1.0.1)

Spark SQL improves support for caching tables with `CACHE TABLE`, inspecting them with `DESCRIBE`, and listing them with `SHOW TABLES`. [SPARK-1968](https://issues.apache.org/jira/browse/SPARK-1968), [SPARK-2128](https://issues.apache.org/jira/browse/SPARK-2128), [SPARK-1704](https://issues.apache.org/jira/browse/SPARK-1704)

### Table descriptions as JSON (4.0.0)

Use `DESCRIBE TABLE EXTENDED db.events AS JSON` to return table metadata as a JSON string for programmatic parsing.

### Table existence checks for missing databases (3.1.2)

With the in-memory catalog, checking for a table in a missing database returns `false`. [SPARK-34770](https://issues.apache.org/jira/browse/SPARK-34770)

### Table location in `DataFrameWriterV2` (3.5.6)

`DataFrameWriterV2` honors the `path` option when creating a table at a specified storage location.

```python
spark.range(3).writeTo("events").using("parquet").option("path", "/warehouse/events").create()
```

### Temporary tables in `Catalog.listTables` (3.5.5)

`Catalog.listTables` handles temporary tables when the active catalog uses an implementation other than `V2SessionCatalog`.

### User-defined type catalog strings (3.5.7)

Spark preserves the full `catalogString` representation of a user-defined type.

### View schema compensation (4.0-migration)

Views compensate for underlying column type changes with casts by default. Set `spark.sql.legacy.viewSchemaCompensation=false` to allow only upcasts by default, or `spark.sql.legacy.viewSchemaBindingMode=false` to disable schema binding modes and omit the mode clause from `DESCRIBE EXTENDED` and `SHOW CREATE TABLE`.

## DataFrames, Datasets, encoders, and query execution

### Atomic `CACHE TABLE` (4.0.1)

Spark rolls back cache registration if a `CACHE TABLE` command fails during execution.

### Bulk getters on dictionary-encoded column vectors (3.3.4)

Bulk numeric getters such as `vector.getInts(0, 3)` return decoded values when the column vector uses a dictionary. [SPARK-44805](https://issues.apache.org/jira/browse/SPARK-44805)

### Cached compressed Boolean columns (2.4.7)

Spark 2.4.7 fixes data corruption that could affect cached compressed Boolean columns. (SPARK-32672)

### Collecting again after an adaptive query failure (3.5.4)

A second `collect()` on a failed Adaptive Query Execution plan can fail promptly. [SPARK-49979](https://issues.apache.org/jira/browse/SPARK-49979)

### Columnar cache partition pruning (1.5.0)

Partition pruning for in-memory columnar storage is enabled by default. Set `spark.sql.inMemoryColumnarStorage.partitionPruning=false` to disable it.

### Combining DataFrame projections (2026-10-apache-spark-release-notes)

Use `df.select("id").zip(df.select("value"))` to combine column projections. `DataFrame.zip` also works over Spark Connect.

### Concurrent creation of Scala Datasets (2.4.6)

Multiple threads can create Datasets from Scala sequences using `Seq(...).toDS()` or `spark.createDataset(Seq(...))`. Spark 2.4.6 fixes a thread-safety issue in these calls. [SPARK-29419](https://issues.apache.org/jira/browse/SPARK-29419)

### DataFrame alternatives to RDD APIs (4.2.0)

Scala `Dataset` and PySpark `DataFrame` provide `zipWithIndex`, and the Spark Connect Python client supports `DataFrame.toJSON`. The JSON, XML, and CSV readers also accept a DataFrame as input.

### Dataset encoders for user-defined types (4.1.0-update-2)

Use Scala's `Encoders.udt` API to construct a Dataset encoder for a Spark SQL user-defined type. [SPARK-52694](https://issues.apache.org/jira/browse/SPARK-52694)

### Decimal values in Scala `Dataset.toJSON` (3.5.3)

`toJSON` preserves decimal values when converting a Dataset with `as[T]` for a Scala product type loses `DecimalType` information. [SPARK-48965](https://issues.apache.org/jira/browse/SPARK-48965)

### Deduplication with adaptive repartitioning (3.0.2)

Spark fixes duplicate output rows that could occur with adaptive query execution when a query deduplicated and repartitioned on the same column. [SPARK-32753](https://issues.apache.org/jira/browse/SPARK-32753)

### Direct Dataset partition assignment (4.1.0-update-2)

The Dataset API supports pass-through partitioning, letting a supplied partition ID determine the destination partition directly. [SPARK-53402](https://issues.apache.org/jira/browse/SPARK-53402)

### Dropping missing values with duplicate column names (2.4.5)

`df.na.drop()` can check all columns for missing values when the DataFrame contains duplicate column names. [SPARK-30065](https://issues.apache.org/jira/browse/SPARK-30065)

### Dropping rows with null struct values (2.4.6)

`df.dropna(subset=["payload"])` can drop rows whose `payload` struct column is null. [SPARK-31256](https://issues.apache.org/jira/browse/SPARK-31256)

### Empty DataFrames with a schema (4.2.0-update-2)

Use `spark.emptyDataFrame(schema)` to create a zero-row DataFrame with the declared schema.

### Explicit repartition counts (3.3.1)

`df.repartition(8)` preserves the requested eight output partitions with or without adaptive query execution. [SPARK-39915](https://issues.apache.org/jira/browse/SPARK-39915)

### Filling missing values in columns with dots in their names (3.1.2)

The per-column form of `na.fill` accepts backtick-quoted names with literal dots, as in ``df.na.fill({"`event.count`": 0})``. [SPARK-34417](https://issues.apache.org/jira/browse/SPARK-34417)

### Filling missing values with duplicate column names (2.4.5)

An all-column call such as `df.na.fill(0)` works on a DataFrame with duplicate column names. [SPARK-29890](https://issues.apache.org/jira/browse/SPARK-29890)

### Filters over nondeterministic projections (3.1.3)

During scan planning, Spark keeps a filter above a projection that computes nondeterministic expressions such as `rand()`. This preserves the evaluation order of the projection and filter. [SPARK-36783](https://issues.apache.org/jira/browse/SPARK-36783)

### Generic and read-only Java bean properties (3.4.2)

`Encoders.bean` supports nested beans with type arguments and bean classes that extend parameterized superclasses. It can also encode getter-only properties. [SPARK-44634](https://issues.apache.org/jira/browse/SPARK-44634), [SPARK-44910](https://issues.apache.org/jira/browse/SPARK-44910), [SPARK-45081](https://issues.apache.org/jira/browse/SPARK-45081)

### Ignoring SQL hints (3.1.1)

Set `spark.sql.optimizer.disableHints=true` to ignore user-supplied SQL hints. [SPARK-31875](https://issues.apache.org/jira/browse/SPARK-31875)

### Initial partition count for adaptive repartitioning (3.0.1)

With adaptive execution enabled, a repartition without an explicit count uses `spark.sql.adaptive.coalescePartitions.initialPartitionNum` as its starting count. For example, set `spark.sql.adaptive.enabled=true` and `spark.sql.adaptive.coalescePartitions.initialPartitionNum=64` before calling `df.repartition("key")`. [SPARK-31220](https://issues.apache.org/jira/browse/SPARK-31220)

### Initial partitions for `REBALANCE` (3.3.0)

With adaptive query execution enabled, `SELECT /*+ REBALANCE(8) */ * FROM events` requests eight initial partitions for the rebalance. [SPARK-38410](https://issues.apache.org/jira/browse/SPARK-38410)

### Legacy reducer count setting (3.0.3)

`mapred.reduce.tasks` maps to the SQL shuffle partition count. Set it directly with `SET spark.sql.shuffle.partitions=64`. [SPARK-35168](https://issues.apache.org/jira/browse/SPARK-35168)

### Maximum size for a single SQL partition (4.0-migration)

`spark.sql.maxSinglePartitionBytes` defaults to `128m`. Set it to `9223372036854775807` to restore the previous `Long.MaxValue` limit.

### Migrating SchemaRDDs to DataFrames (1.3.0)

Update Spark SQL code that refers to `SchemaRDD` to use `DataFrame`. The 1.3 ML pipeline API also takes DataFrames as input. [Spark 1.3 migration guide](http://spark.apache.org/docs/1.3.0/sql-programming-guide.html#migration-guide)

### Nested higher-order functions in the Dataset API (3.0.3)

The Dataset column DSL supports nested higher-order functions, such as calling one `transform` from the lambda passed to another. [SPARK-34794](https://issues.apache.org/jira/browse/SPARK-34794)

### Null checks for primitive Dataset values (2.2.1)

Spark 2.2.1 checks top-level primitive Dataset values for nulls, which could previously yield unexpected results during transformations (SPARK-22472). Filter nulls out of a nullable Parquet integer column before converting it to `Dataset[Int]`, or keep the column in a DataFrame to preserve them.

### Output column order under adaptive execution (3.5.4)

Adaptive Query Execution preserves the query's output column order. [SPARK-50258](https://issues.apache.org/jira/browse/SPARK-50258)

### Partition-pruning queries (3.5.6)

Spark can execute affected partition-pruning queries that previously raised `Expected only partition pruning predicates`.

### Query plans and generated code in a file (3.0.0)

In Scala, call `df.queryExecution.debug.toFile("/tmp/spark-plan.txt")` to save a query plan and its generated code together. [SPARK-26023](https://issues.apache.org/jira/browse/SPARK-26023)

### Replacing NaN values (2.4.5)

Replacing `NaN` values in a DataFrame leaves existing zero values intact. [SPARK-30082](https://issues.apache.org/jira/browse/SPARK-30082)

### Scala tuple encoders with optional fields (3.4.3)

Scala Dataset tuple encoders handle `Option` values in tuple components, including `None`. [SPARK-47385](https://issues.apache.org/jira/browse/SPARK-47385)

### Schema nullability when reading text datasets (3.3.0)

With `spark.read.schema(schema).csv(lines)` or `.json(lines)` on a Scala `Dataset[String]`, Spark makes the supplied schema nullable by default. Set `spark.sql.legacy.respectNullabilityInTextDatasetConversion=true` to preserve the supplied nullability. [SPARK-35912](https://issues.apache.org/jira/browse/SPARK-35912)

### Spark SQL columnar cache defaults (1.2.0)

The in-memory columnar cache is now compressed by default (`spark.sql.inMemoryColumnarStorage.compressed=true`). The cache batch size rises from 1,000 to 10,000 rows (`spark.sql.inMemoryColumnarStorage.batchSize=10000`).

### SQL partition configuration (1.0.1)

Spark SQL has its own configuration settings, including one for the number of partitions used by SQL operations. [SPARK-1508](https://issues.apache.org/jira/browse/SPARK-1508)

### SQL settings in `QueryExecution.toRdd` (2.4.5)

The query's SQL configuration is propagated to plans executed through `QueryExecution.toRdd`. [SPARK-28939](https://issues.apache.org/jira/browse/SPARK-28939)

### Timestamp without time zone in columnar rows (3.5.5)

`ColumnarRow` and `MutableColumnarRow` now support `TimestampNTZType`, so they can handle rows containing `TIMESTAMP_NTZ` values.

### Tungsten and expression code generation (1.5.0)

Both are enabled by default. Set `spark.sql.tungsten.enabled=false` to disable them together, including when using the incompatible `tungsten-sort` shuffle manager in 1.5.0. [SPARK-10403](https://issues.apache.org/jira/browse/SPARK-10403)

## Joins, subqueries, CTEs, and relation operators

### Aggregate expressions on the left of `IN` subqueries (3.5.5)

An aggregate expression can serve as the left operand of `IN (SELECT ...)` in a `HAVING` clause. This query returns `3`.

```sql
SELECT SUM(id) AS total
FROM range(3)
HAVING SUM(id) IN (SELECT id FROM range(3, 4));
```

### Aggregates in SQL pipes (4.2.0)

A pipe `SELECT` stage accepts aggregates and `GROUP BY`, as in `FROM range(3) |> SELECT id % 2 AS bucket, count(*) GROUP BY id % 2`. The `|` token is accepted in place of `|>`.

### Aliasing `PIVOT` results (4.2.0-update-2)

A SQL `PIVOT` clause accepts a relation alias after its closing parenthesis. Use that alias to qualify the pivoted columns.

```sql
SELECT p.k1, p.k2
FROM VALUES (1, 10), (2, 20) AS t(k, v)
PIVOT (max(v) FOR k IN (1 AS k1, 2 AS k2)) AS p
```

### Ambiguous self-joins (2.4.6)

Spark 2.4.6 can accept self-joins with ambiguous column references. Give each side a distinct alias and qualify column references with those aliases. [SPARK-28344](https://issues.apache.org/jira/browse/SPARK-28344)

### BIN BY relation operator (2026-10-apache-spark-release-notes)

Set `spark.sql.binByRelationOperator.enabled=true` to use `BIN BY` to align range-typed rows to fixed bin boundaries. The flag defaults to `false`. [BIN BY](https://issues.apache.org/jira/browse/SPARK-57133)

### Block sampling (4.2.0)

`TABLESAMPLE SYSTEM` requests block sampling. Data Source V2 can push it into a supporting source, including JDBC where the database supports it.

### Bloom filters produced by scalar subqueries (3.5.8-update-2)

The `BloomFilterMightContain` membership check accepts an eligible scalar-subquery reference as its Bloom-filter input during type validation. [SPARK-54336](https://issues.apache.org/jira/browse/SPARK-54336)

### Case sensitivity in natural joins (4.2-migration)

`NATURAL JOIN` now uses `spark.sql.caseSensitive` to determine common columns, so columns with names differing only in case can become join keys when case sensitivity is off.

### Correlated references inside subquery aggregates (4.0.1-update-2)

Spark preserves the outer-column binding of a correlated reference inside a subquery aggregate when the outer query also aggregates. [SPARK-52531](https://issues.apache.org/jira/browse/SPARK-52531)

### Correlated subquery predicates and set operations (3.4.0)

Scalar subqueries can reference an outer column in a non-equality predicate, as in `SELECT a.id, (SELECT count(*) FROM b WHERE b.score < a.score) AS lower_count FROM a`. Correlation can also pass through `UNION`, `INTERSECT`, and `EXCEPT` inside a subquery. [SPARK-36114](https://issues.apache.org/jira/browse/SPARK-36114), [SPARK-36124](https://issues.apache.org/jira/browse/SPARK-36124)

### Counting a qualified star (3.2.0)

Spark rejects `COUNT(t.*)` in SQL. Use `COUNT(*)` to count all result rows, or `COUNT(t.id)` to count rows with a non-null `t.id`. [SPARK-34199](https://issues.apache.org/jira/browse/SPARK-34199)

### DataFrame IN subqueries (4.1.0)

Pass a single-column DataFrame to `Column.isin` to use it as an `IN` subquery. For example, `df.where(df.id.isin(other.select("id")))` filters `df` to IDs found in `other`.

### Duplicate CTE names (4.2-migration)

Within one `WITH` clause, CTE names differing only in case now fail at parse time with `DUPLICATED_CTE_NAMES`, regardless of `spark.sql.caseSensitive`. Rename the conflicting CTEs.

### Epoch seconds for DataFrame time travel (3.3.1)

For a table that supports time travel, `spark.read.option("timestampAsOf", "1656633600").table("catalog.db.events")` selects the snapshot as of the given Unix timestamp in seconds. [SPARK-39633](https://issues.apache.org/jira/browse/SPARK-39633)

### Equality in floating-point set operations (4.2.0)

`array_distinct`, `array_union`, `array_intersect`, `array_except`, `arrays_overlap`, and `collect_set` treat signed zeros as equal and match NaNs under Spark’s equality semantics.

### Equality predicates in correlated subqueries (2.4.8)

Spark 2.4.8 fixes incorrect results that could occur in correlated subqueries with equality predicates. [SPARK-35080](https://issues.apache.org/jira/browse/SPARK-35080)

### Grouped counts in scalar subqueries (3.4.1)

A scalar subquery that groups matching rows before computing `COUNT(*)` returns `NULL` when no group exists. Its result is nullable even though `COUNT(*)` itself is non-nullable. [SPARK-43098](https://issues.apache.org/jira/browse/SPARK-43098), [SPARK-43760](https://issues.apache.org/jira/browse/SPARK-43760)

```sql
SELECT a.id, (SELECT count(*) FROM b WHERE b.id = a.id GROUP BY b.id) AS n
FROM a;
```

### Keys in full outer `USING` joins (3.3.3)

In `SELECT id, l.id AS left_id, r.id AS right_id FROM l FULL OUTER JOIN r USING (id)`, `id` is the merged key and the qualified columns expose each side's key. The side-specific outputs are nullable even when the input keys are declared non-nullable, and null input keys produce unmatched rows. [SPARK-43541](https://issues.apache.org/jira/browse/SPARK-43541), [SPARK-43718](https://issues.apache.org/jira/browse/SPARK-43718), [SPARK-44251](https://issues.apache.org/jira/browse/SPARK-44251)

### Left outer shuffled hash joins (3.5.3)

Left outer shuffled hash joins return correct results when Spark builds the hash table from the left input. [SPARK-46037](https://issues.apache.org/jira/browse/SPARK-46037)

### Missing rows in outer `joinWith` results (3.3.3)

An outer `joinWith` represents an unmatched side as a `null` tuple element. For example, `left.joinWith(right, left("id") === right("id"), "left_outer")` yields a null `_2` for an unmatched left row. [SPARK-37829](https://issues.apache.org/jira/browse/SPARK-37829)

### Name-based unions of arrays of structs (3.3.0)

`left.unionByName(right, allowMissingColumns=True)` aligns the fields inside arrays of structs by name and fills missing fields with nulls. [SPARK-36546](https://issues.apache.org/jira/browse/SPARK-36546)

### Nearest-neighbor joins (4.2.0)

Use `NEAREST BY` in SQL or the DataFrame ranking join API to match each input row to its top K neighbors according to a ranking expression.

### Nested field order in unions (3.2.0)

When `unionByName(..., allowMissingColumns = true)` fills missing fields in nested structs, it preserves the left struct's field order and appends fields found only on the right. [SPARK-35290](https://issues.apache.org/jira/browse/SPARK-35290)

### Nondeterministic values across coalesce and union (2.1.0)

Values already generated by nondeterministic expressions such as `rand()` stay the same through a subsequent `coalesce` or `union`.

### `NOT IN` subqueries inside disjunctions (3.1.1)

A `NOT IN` subquery can appear inside a nested `OR` condition, as in `WHERE active OR (kind = 'audit' AND id NOT IN (SELECT id FROM blocked))`. [SPARK-25154](https://issues.apache.org/jira/browse/SPARK-25154)

### Outer references in nested CTEs (3.3.1)

An inner `WITH` clause can reference a CTE defined by an enclosing query. For example, `WITH base AS (SELECT 1 AS id), derived AS (WITH nested AS (SELECT id FROM base) SELECT id FROM nested) SELECT id FROM derived` resolves `base` from inside `nested`. [SPARK-38404](https://issues.apache.org/jira/browse/SPARK-38404), [SPARK-40297](https://issues.apache.org/jira/browse/SPARK-40297)

### Predicate subqueries in HAVING (2.0.0)

Spark SQL supports `IN`, `NOT IN`, `EXISTS`, and `NOT EXISTS` subqueries in `HAVING` as well as `WHERE`.

### Projected keys from USING joins (3.3.2)

Once a subquery explicitly selects a side-specific `USING` join key, its enclosing query can refer to that output by its simple name. For example, `SELECT id FROM (SELECT r.id FROM l LEFT JOIN r USING (id)) AS joined` resolves the projected right-side key. [SPARK-41350](https://issues.apache.org/jira/browse/SPARK-41350), [SPARK-42084](https://issues.apache.org/jira/browse/SPARK-42084)

### Qualified stars after outer joins (3.2.3)

Each side's qualified star includes its join key after a `USING` outer join. For example, `SELECT l.*, r.* FROM l LEFT JOIN r USING (id)` includes both input `id` columns. [SPARK-40149](https://issues.apache.org/jira/browse/SPARK-40149)

### Recursive CTEs (4.1.0)

Use `WITH RECURSIVE` for a CTE that references itself. This query generates the integers 1 through 3.

```sql
WITH RECURSIVE n(x) AS (
  SELECT 1
  UNION ALL
  SELECT x + 1 FROM n WHERE x < 3
)
SELECT x FROM n;
```

### Relation lookup for time travel (3.3.2)

Spark's relation cache distinguishes requests for different snapshots of the same table. A `VERSION AS OF` reference resolves to the requested snapshot even when Spark has already resolved another version of that table. [SPARK-41154](https://issues.apache.org/jira/browse/SPARK-41154)

### Runtime Bloom filters for joins (3.4.0)

Spark enables runtime Bloom filters for eligible joins by default. Set `spark.sql.optimizer.runtime.bloomFilter.enabled=false` to disable their injection. [SPARK-38841](https://issues.apache.org/jira/browse/SPARK-38841)

### Scalar subqueries in time travel (3.4.0)

For a table that supports time travel, a scalar subquery can supply the timestamp. For example, `SELECT * FROM events TIMESTAMP AS OF (SELECT max(snapshot_ts) FROM checkpoints)` reads the snapshot as of the timestamp in the checkpoint table. [SPARK-39306](https://issues.apache.org/jira/browse/SPARK-39306)

### Semi-join results with join hints (3.5.7-update-2)

Spark 3.5.7 fixes a case where adding a join hint changed the rows returned by a semi join. [SPARK-52873](https://issues.apache.org/jira/browse/SPARK-52873)

### Spark SQL automatic broadcast join threshold (1.2.0)

`spark.sql.autoBroadcastJoinThreshold` rises from 10,000 to 10,485,760 bytes (10 MiB), so larger relations qualify for automatic broadcast joins.

### SQL ASOF joins (2026-10-apache-spark-release-notes)

Set `spark.sql.join.asofJoin.enabled=true` to use `ASOF JOIN ... MATCH_CONDITION` for point-in-time matches, such as joining each event to the latest observation available at its time. The flag defaults to `false`. [ASOF join syntax](https://issues.apache.org/jira/browse/SPARK-58122)

### SQL broadcast hint aliases (2.2.0)

Spark SQL accepts `BROADCAST`, `BROADCASTJOIN`, and `MAPJOIN` as equivalent hints. Pass the relation name or alias to the hint.

```sql
SELECT /*+ BROADCASTJOIN(d) */ f.id
FROM facts f JOIN dim d ON f.id = d.id;
```

### SQL broadcast table size limit (4.1.0-update-2)

Spark SQL lets operators configure the maximum size of a table broadcast for a join. [SPARK-51559](https://issues.apache.org/jira/browse/SPARK-51559)

### SQL set-operation precedence (2.4.0)

`INTERSECT` binds more tightly than `UNION` and `EXCEPT`. Use parentheses to preserve the intended evaluation order in a mixed set expression. [SPARK-24966](https://issues.apache.org/jira/browse/SPARK-24966)

### Star expansion in `WHERE` (4.0.0-update-2)

A star can expand into columns inside a filter expression. For example, `SELECT * FROM readings AS r WHERE coalesce(r.*) IS NOT NULL` works when the expanded columns have a common type. [SPARK-46908](https://issues.apache.org/jira/browse/SPARK-46908)

### Star expansion on an aliased join (3.2.2)

A qualified star on an aliased `NATURAL` or `USING` join includes each shared join column once. For example, `SELECT j.* FROM (a JOIN b USING (id)) AS j` returns one `id` column. [SPARK-39376](https://issues.apache.org/jira/browse/SPARK-39376)

### Storage-partitioned join defaults (4.0-migration)

Storage-partitioned joins push partition values by default through `spark.sql.sources.v2.bucketing.pushPartValues.enabled=true`. Set the flag to `false` to restore the previous default.

### Subqueries in higher-order functions (4.0.0)

Spark rejects subqueries inside lambdas passed to higher-order functions. Compute the subquery result in an outer query or join and reference the resulting column from the lambda.

### Table time travel in SQL (3.3.0)

Request a specific table version with `SELECT * FROM catalog.db.events VERSION AS OF 42` when the catalog and table support time travel. [SPARK-37219](https://issues.apache.org/jira/browse/SPARK-37219)

### Table-name time travel (2026-10-apache-spark-release-notes)

For tables that support time travel, SQL accepts table-name `@` syntax for both version-based and timestamp-based snapshot selection. [Version syntax](https://issues.apache.org/jira/browse/SPARK-57421) · [Timestamp syntax](https://issues.apache.org/jira/browse/SPARK-58012)

### Type coercion for `INSERT OVERWRITE` with `UNION ALL` (3.3.3)

An `INSERT OVERWRITE` over a `UNION ALL` query can use implicit casts when Spark's assignment rules allow conversion to the target column types. [SPARK-42473](https://issues.apache.org/jira/browse/SPARK-42473)

### Unrecognized hints in subqueries (3.0.3)

An unrecognized hint inside a subquery no longer causes the query to fail. [SPARK-35673](https://issues.apache.org/jira/browse/SPARK-35673)

### Widening casts in correlated equality predicates (3.2.2)

A correlated subquery can use a safe widening cast in an equality predicate. For example, use `WHERE CAST(i.id AS BIGINT) = o.id` when the inner column is `INT` and the outer column is `BIGINT`. [SPARK-38180](https://issues.apache.org/jira/browse/SPARK-38180)

## SQL routines, scripts, and parameter binding

### Catalog stored procedures (4.1.0)

Catalog implementations can expose stored procedures through Spark's catalog API. SQL callers invoke procedures supplied by a compatible catalog with `CALL`.

### Dynamic SQL function names (3.5.1)

Use `IDENTIFIER` in the function name position to resolve a SQL function from a constant string expression. For example, `SELECT IDENTIFIER('abs')(-1)` calls `abs` and returns `1`. [SPARK-45132](https://issues.apache.org/jira/browse/SPARK-45132)

### Function registration for Spark SQL (1.1.0)

Register functions written in Python or Scala, or Java lambdas, as UDFs and call them directly from SQL.

### Named arguments for SQL functions (3.5.0)

Use `parameter => expression` with built-ins that declare named parameters. For example, `SELECT * FROM explode(collection => array(10, 20))` binds the array to `collection`. [SPARK-43922](https://issues.apache.org/jira/browse/SPARK-43922), [SPARK-44059](https://issues.apache.org/jira/browse/SPARK-44059)

### Null conditions in SQL scripts (4.0.1-update-2)

SQL scripting treats a condition that evaluates to `NULL` as false. An `IF` with a null condition proceeds to its `ELSE` branch when one is present. [SPARK-52345](https://issues.apache.org/jira/browse/SPARK-52345)

### Null inputs to primitive UDF arguments (1.6.0)

A UDF returns `NULL` for a row when any of its primitive input arguments receives a null value. [SPARK-11725](https://issues.apache.org/jira/browse/SPARK-11725)

### Optional product results in Scala UDAFs (4.0.1)

A Scala UDAF can safely return an optional product, such as `Option[Result]` for a case class `Result`.

### Parameter markers in literal positions (4.1.0)

Parameter markers work in SQL positions that accept literals, including DDL clauses. For example, `spark.sql("CREATE TABLE events (id BIGINT) USING parquet LOCATION :path", args={"path": "/tmp/events"})` binds the table location through the argument map.

### Partitioning and ordering TVF table arguments (3.5.0)

A table-valued function that accepts a table argument can receive partitioned and ordered input. Place the clauses immediately after the argument, as in `SELECT * FROM process_events(TABLE(events) PARTITION BY (user_id) ORDER BY (event_time))`. [SPARK-44200](https://issues.apache.org/jira/browse/SPARK-44200), [SPARK-44503](https://issues.apache.org/jira/browse/SPARK-44503)

### Positional SQL parameters in Scala and Java (3.5.0)

Pass an array to `SparkSession.sql` to bind `?` markers in order. In Scala, use `spark.sql("SELECT ? + ? AS total", Array(2, 3))`. In Java, pass `new Object[] {2, 3}`. [SPARK-44066](https://issues.apache.org/jira/browse/SPARK-44066)

### SQL cursors and object metadata (4.2.0)

SQL scripts support cursors for query results, and `DESCRIBE FUNCTION` supports SQL-defined UDFs. Views and SQL functions persist their SQL path and expose it in their description.

### SQL `FOR` iterator names (4.0.1)

A `FOR` iterator variable must have a different name from every enclosing label. Use backticks to delimit iterator names that require quoting.

### SQL scripting defaults and declarations (4.1.0)

SQL scripting is enabled by default. A script block can declare a `CONTINUE` handler to resume after a handled condition and can declare multiple variables together with `DECLARE low, high INT`.

### SQL scripting handlers (4.0.1)

A SQL script block can declare at most one handler for `SQLEXCEPTION` and at most one for `NOT FOUND`.

### SQL table function replacement and resolution (4.0.1)

`CREATE OR REPLACE FUNCTION` works for SQL table functions, as in `CREATE OR REPLACE FUNCTION one_row() RETURNS TABLE (n INT) RETURN SELECT 1`. SQL user-defined table function resolution follows the same configuration rules as view resolution.

### SQL UDF parameter name collisions (4.2-migration)

A bare reference in a SQL UDF body resolves to the parameterless built-in when a parameter shares its name with `current_user`, `current_date`, `current_time`, `current_timestamp`, `user`, `session_user`, or `grouping__id`. Rename the parameter or set `spark.sql.legacy.allowUdfParameterToShadowParameterlessFunction=true` to restore parameter precedence.

### SQL UDF validation (4.0.1)

Spark detects cycles in SQL function references. Persistent SQL UDFs must reference persistent objects when their bodies refer to database objects.

### String concatenation operator in function metadata (3.0.3)

`SHOW FUNCTIONS` lists the `||` string concatenation operator. Use `DESCRIBE FUNCTION '||'` to see its documentation. [SPARK-34697](https://issues.apache.org/jira/browse/SPARK-34697)

## Types, expressions, functions, and null semantics

### Aliases in inline table rows (3.2.2)

SQL `VALUES` accepts aliased expressions within a row, as in `SELECT * FROM VALUES (1 AS id, 'open' AS status) AS t(id, status)`. [SPARK-39570](https://issues.apache.org/jira/browse/SPARK-39570)

### ANSI reserved keywords (3.3.0)

ANSI mode leaves reserved-keyword enforcement off by default. Set `spark.sql.ansi.enforceReservedKeywords=true` alongside `spark.sql.ansi.enabled=true` to require quoting identifiers that are ANSI reserved words. [SPARK-37133](https://issues.apache.org/jira/browse/SPARK-37133), [SPARK-37724](https://issues.apache.org/jira/browse/SPARK-37724)

### ANSI SQL keyword classification (3.0.1)

Spark 3.0.1 changes which words count as reserved under ANSI SQL keyword rules. Wrap affected identifiers in backticks when updating queries. [SPARK-26905](https://issues.apache.org/jira/browse/SPARK-26905)

### ANSI UNNEST (2026-10-apache-spark-release-notes)

Use `UNNEST` in `FROM` to expand a collection into rows, as in `SELECT n FROM UNNEST(array(1, 2)) AS t(n);`.

### Backslashes in SQL LIKE patterns (2.1.0)

In 2.1.0, `LIKE` always treats `%` and `_` immediately after a backslash as literal characters. This affects patterns intended to match a literal backslash followed by a wildcard.

### Backtick-quoted SQL aliases (1.1.1)

Spark SQL accepts backticks around an alias, including aliases that contain spaces. [SPARK-3708](https://issues.apache.org/jira/browse/SPARK-3708), [SPARK-3834](https://issues.apache.org/jira/browse/SPARK-3834)

```sql
SELECT 1 AS `total count`
```

### Binary results from `elt` and `concat` (2.3.0)

SQL `elt` returns binary when all its candidate values are binary. `functions.concat` likewise returns binary for all-binary inputs. Mixed string and binary inputs still produce strings.

### Boolean inputs to `bit_count` (3.4.4)

SQL `bit_count` accepts booleans. `SELECT bit_count(TRUE), bit_count(FALSE)` returns `1` and `0`. [SPARK-48128](https://issues.apache.org/jira/browse/SPARK-48128)

### Case-insensitive matching against multiple patterns (3.3.0)

`ILIKE` supports `ALL`, `ANY`, and `SOME`. For example, `SELECT 'Spark' ILIKE ANY ('s%', 'db%')` returns `true`. [SPARK-36674](https://issues.apache.org/jira/browse/SPARK-36674), [SPARK-36736](https://issues.apache.org/jira/browse/SPARK-36736), [SPARK-36778](https://issues.apache.org/jira/browse/SPARK-36778)

### Case-insensitive projection from arrays of structs (2.4.8)

With case-insensitive resolution, nested column pruning handles field names that differ in case from the schema when projecting fields from arrays of structs. [SPARK-34963](https://issues.apache.org/jira/browse/SPARK-34963)

### Case-insensitive references to projected columns (1.2.1)

A `SELECT` over a projection now resolves projected column names case-insensitively when the SQL context uses case-insensitive resolution. [SPARK-4959](https://issues.apache.org/jira/browse/SPARK-4959)

### Casting abbreviated date strings (2.4.4)

When casting a year (`yyyy`) or year and month (`yyyy-[m]m`) to `DATE`, Spark validates the entire input. Strings with trailing junk now fail to parse. [SPARK-28015](https://issues.apache.org/jira/browse/SPARK-28015)

### Character sets and coding errors (4.0-migration)

SQL `encode` and `decode` accept `US-ASCII`, `ISO-8859-1`, `UTF-8`, `UTF-16BE`, `UTF-16LE`, `UTF-16`, and `UTF-32`, and raise `MALFORMED_CHARACTER_CODING` on unmappable input. Set `spark.sql.legacy.javaCharsets=true` to accept the JVM's character sets or `spark.sql.legacy.codingErrorAction=true` to restore character replacement.

### Collation coverage (4.2.0)

Collations extend to `CHAR`, `VARCHAR`, CTAS, RTAS, and defaults for SQL UDFs. Run `SHOW COLLATIONS` to list the available collations.

### Converting floating-point epoch seconds to timestamps (3.1.2)

For finite `FLOAT` inputs in range, `CAST(x AS TIMESTAMP)` and `timestamp_seconds(x)` agree on the conversion from epoch seconds, including the fractional part. [SPARK-34727](https://issues.apache.org/jira/browse/SPARK-34727), [SPARK-34737](https://issues.apache.org/jira/browse/SPARK-34737)

### Converting large decimal values to integers (2.4.4)

Spark SQL `Decimal.toScalaBigInt` and `Decimal.toJavaBigInteger` can convert values whose integer part exceeds the signed 64-bit range. [SPARK-26038](https://issues.apache.org/jira/browse/SPARK-26038)

### Date and number formatting locale (2.1.0)

Spark uses `Locale.US` as the default locale for `DateFormat` and `NumberFormat`.

### Date and timestamp comparisons (2.4.0)

A date is promoted to a timestamp at midnight in the session time zone when compared with a timestamp. To compare calendar dates, use `CAST(event_ts AS DATE) = event_date`. [SPARK-23549](https://issues.apache.org/jira/browse/SPARK-23549)

### Date parsing that returns null (4.1.0-update-2)

Use `try_to_date` to parse a date with a format and return `NULL` for invalid input. For example, `SELECT try_to_date('bad-date', 'yyyy-MM-dd')` returns `NULL`. [SPARK-52866](https://issues.apache.org/jira/browse/SPARK-52866)

### Date sequences with equal bounds (2.4.7)

`sequence(DATE '2020-01-01', DATE '2020-01-01')` returns a one-element date array. (SPARK-31980)

### Day-of-year parsing without a year (3.0.0)

In Spark 3.0.0, a datetime format containing `D` can parse the wrong date if the format omits the year. Include the year when available, as in `to_timestamp('2020-060', 'yyyy-DDD')`. [SPARK-31939](https://issues.apache.org/jira/browse/SPARK-31939)

### Decimal arithmetic rounds inexact results (2.3.0)

Decimal arithmetic now rounds by default when it cannot represent the exact result at the available precision and scale. In earlier releases, inexact results returned `NULL`.

### Decimal precision and literals (1.5.0)

Decimal columns now have a maximum precision of 38. Schema inference from `BigDecimal` uses `DECIMAL(38,18)`, bare `DECIMAL` in DDL still uses `DECIMAL(10,0)`, and fractional literals such as `1.25` now parse as decimals in the `sql` dialect while HiveQL keeps its prior parsing rules.

### Decimal rounding (3.5.8)

SQL `ROUND` returns the rounded value for `DECIMAL` inputs whose low runtime precision previously caused it to return `NULL`.

### Decimal upcasts to integral types (3.3.1)

A decimal-to-integer conversion fails safe upcast checks if the decimal type can overflow the target. For example, `DECIMAL(4,0)` cannot be safely upcast to `TINYINT`. [SPARK-40389](https://issues.apache.org/jira/browse/SPARK-40389)

### Duplicate static partition columns (3.0.3)

Duplicate checks for static partition columns follow `spark.sql.caseSensitive`. With case-insensitive analysis, `region` and `REGION` count as the same partition column. [SPARK-34556](https://issues.apache.org/jira/browse/SPARK-34556)

### Field names returned by arrays_zip (3.2.3)

`arrays_zip` corrects the generated struct field names for arrays selected through map lookups or array-of-struct field access. For example, `arrays_zip(items.price)` uses `price` as the field name when `items` is an array of structs. [SPARK-40292](https://issues.apache.org/jira/browse/SPARK-40292), [SPARK-40470](https://issues.apache.org/jira/browse/SPARK-40470)

### Floating-point comparison of signed zero (3.0.2)

For floating-point values, `-0.0 < 0.0` now evaluates to false. [SPARK-32764](https://issues.apache.org/jira/browse/SPARK-32764)

### Floating-point signed zero (2.4.6)

Spark 2.4.6 treats `-0.0` and `0.0` inconsistently across operations, so results involving signed zeros can differ from Hive. [SPARK-26021](https://issues.apache.org/jira/browse/SPARK-26021)

### Formatting binary values with `to_char` (4.0.0-update-2)

`to_char` accepts `BINARY` with the format `hex`, `base64`, or `utf-8`. For example, `SELECT to_char(unhex('CAFE'), 'base64')` returns `yv4=`. [SPARK-44983](https://issues.apache.org/jira/browse/SPARK-44983)

### Fractional seconds in intervals (2.4.4)

Spark pads fractional seconds on the right when parsing a `CalendarInterval`, so a fractional part of `.1` represents one tenth of a second. [SPARK-28308](https://issues.apache.org/jira/browse/SPARK-28308)

### Hashing collated strings (4.0.1-update-2)

Spark uses collation-agnostic hashing for collated strings. [SPARK-52828](https://issues.apache.org/jira/browse/SPARK-52828)

### Integral casts to timestamp (1.6.0)

Casting an integral value to `TIMESTAMP` now interprets it as seconds since the Unix epoch. Convert millisecond values to seconds before casting. [SPARK-11724](https://issues.apache.org/jira/browse/SPARK-11724)

### Interpreted ordering of `NullType` (3.5.3)

Spark can sort `NullType` keys when it uses interpreted ordering. [SPARK-49200](https://issues.apache.org/jira/browse/SPARK-49200)

### JSON_TABLE (2026-10-apache-spark-release-notes)

Use the `JSON_TABLE` table-valued function to turn JSON into relational rows and columns. [JSON_TABLE](https://issues.apache.org/jira/browse/SPARK-58366)

### Language-only sentence tokenization (4.0-migration)

When `sentences` receives a non-null language and a null country, it uses the requested language's locale. Earlier versions used `Locale.US` in this case.

### Latin-1 input to `ascii` (3.3.1)

`ascii` returns the Latin-1 code of a Latin-1 character. For example, `SELECT ascii('é')` returns `233`. [SPARK-40213](https://issues.apache.org/jira/browse/SPARK-40213)

### Missing map keys in ANSI mode (3.4.0)

Looking up an absent map key returns `NULL` even with ANSI mode enabled. For example, `SELECT element_at(map('a', 1), 'b')` returns `NULL`. [SPARK-40066](https://issues.apache.org/jira/browse/SPARK-40066)

### Nanosecond TIME values (2026-10-apache-spark-release-notes)

`TIME(p)` accepts precision up to 9 and supports casts to and from `TIMESTAMP_NTZ(q)` and `TIMESTAMP_LTZ(q)`. Spark adds `LOCALTIME`, infers `TIME` in CSV, JSON, and XML, and supports it through JDBC and Protobuf.

### Nanosecond timestamp types (preview) (2026-10-apache-spark-release-notes)

Set `spark.sql.timestampNanosTypes.enabled=true` to use `TIMESTAMP_NTZ(p)` and `TIMESTAMP_LTZ(p)` with precision 7 through 9. The preview includes `timestamp_nanos`, `unix_nanos`, `current_timestamp(p)`, and support in Parquet, ORC, JSON, CSV, XML, Avro, JDBC, Arrow, and Spark Connect.

```sql
SET spark.sql.timestampNanosTypes.enabled=true;
SELECT CAST('2026-10-30 12:34:56.123456789' AS TIMESTAMP_NTZ(9));
```

### Native geospatial types (4.2.0)

`GEOMETRY` and `GEOGRAPHY` are enabled by default, with `ST_*` functions, Parquet reads and writes, WKB support, WKT output, and a spatial reference registry. `ST_GeomFromWKB` accepts an optional SRID, as in `SELECT ST_GeomFromWKB(unhex('0101000000000000000000F03F0000000000000040'), 4326)`, `ST_AsBinary` accepts optional byte order, and a geography value can be cast to geometry.

### Negative positions in `array_insert` (3.4.2)

Negative positions are one-based from the end. Use `-1` to append or `-2` to insert before the last element. Spark also applies implicit input casts to `array_insert`. [SPARK-44840](https://issues.apache.org/jira/browse/SPARK-44840), [SPARK-45078](https://issues.apache.org/jira/browse/SPARK-45078)

```sql
SELECT array_insert(array(10, 20), -1, 30) AS appended,
       array_insert(array(10, 20), -2, 30) AS before_last;
```

### Nested SQL block comments (3.0.0)

Spark SQL accepts nested block comments, as in `SELECT /* outer /* inner */ outer */ 1`. [SPARK-28880](https://issues.apache.org/jira/browse/SPARK-28880)

### Newlines in column names and qualifiers (2.4.8)

`Dataset.colRegex` supports newline characters in both column names and qualifiers. [SPARK-34318](https://issues.apache.org/jira/browse/SPARK-34318)

### Null number formats (3.3.2)

`to_number` and `try_to_number` return `NULL` for a null format. For example, `SELECT to_number('123', CAST(NULL AS STRING))` returns `NULL`. [SPARK-41118](https://issues.apache.org/jira/browse/SPARK-41118)

### Null results from array sort comparators (3.2.2)

`array_sort` raises an error if its comparator returns `NULL`. Return a negative integer, zero, or a positive integer for every pair it compares, including pairs with null elements. [SPARK-39419](https://issues.apache.org/jira/browse/SPARK-39419)

### Nullability of fields projected from arrays of structs (2.4.7)

When a projection such as `items.price` selects a field from an array of structs, the result schema accounts for null array elements and nullable fields. (SPARK-32167)

### Nulls in primitive Row getters (1.6.0)

`Row.getBoolean`, `getByte`, `getShort`, `getInt`, `getLong`, `getFloat`, and `getDouble` throw `NullPointerException` on null fields. Check `row.isNullAt(i)` before calling a primitive getter on a nullable field. [SPARK-11553](https://issues.apache.org/jira/browse/SPARK-11553)

### Numeric casts for ANSI intervals (3.4.0)

Numeric casts to and from ANSI intervals use the interval's smallest unit. For example, `CAST(90 AS INTERVAL MINUTE TO SECOND)` represents one minute and 30 seconds, and `CAST(INTERVAL '1:30' MINUTE TO SECOND AS DECIMAL(6,2))` returns `90.00`. [SPARK-40008](https://issues.apache.org/jira/browse/SPARK-40008), [SPARK-40014](https://issues.apache.org/jira/browse/SPARK-40014), [SPARK-39470](https://issues.apache.org/jira/browse/SPARK-39470), [SPARK-39451](https://issues.apache.org/jira/browse/SPARK-39451)

### Odd-length hexadecimal input (3.3.2)

`unhex` accepts an odd number of hexadecimal digits. The leading digit fills the low half of the first byte, so `SELECT hex(unhex('ABC'))` returns `0ABC`. [SPARK-40924](https://issues.apache.org/jira/browse/SPARK-40924)

### Ordering strings with non-ASCII characters (1.4.1)

Spark SQL corrects the sort order of strings containing non-ASCII characters. Queries that sort these strings can return rows in a different order after the upgrade. [SPARK-8804](https://issues.apache.org/jira/browse/SPARK-8804)

### Overflow in ANSI rounding (2026-10-apache-spark-release-notes)

With ANSI mode enabled, `ceil` and `floor` raise an overflow error when the result exceeds the output type’s range.

### Per-row split patterns (4.0.0-update-2)

PySpark's `split` accepts a column as its regex pattern or limit. For example, `F.split("text", F.col("pattern"), F.col("max_parts"))` reads both arguments from the row, where `F` is `pyspark.sql.functions`. [SPARK-47845](https://issues.apache.org/jira/browse/SPARK-47845)

### Positive numbers with the `PR` format (3.3.1)

`to_number` and `try_to_number` accept an unbracketed positive number when the format ends in `PR`. For example, `SELECT to_number('123', '999PR'), try_to_number('123', '999PR')` returns `123` in both columns. [SPARK-38796](https://issues.apache.org/jira/browse/SPARK-38796)

### Preserving characters with `mask` (3.4.0)

Pass SQL `NULL` as the replacement for a character class to preserve those characters. For example, `SELECT mask('Ab9!', NULL, 'x', 'n', NULL)` returns `Axn!`. [SPARK-40687](https://issues.apache.org/jira/browse/SPARK-40687), [SPARK-42070](https://issues.apache.org/jira/browse/SPARK-42070)

### Reserved words in column names (1.3.0)

Quote column identifiers such as `string` and `table` with backticks when using them in SQL expressions.

```sql
SELECT `string`, `table` FROM events
```

### Reversing binary values (4.2.0-update-2)

`reverse` accepts `BINARY` and reverses the order of its bytes. `SELECT hex(reverse(unhex('010203')))` returns `030201`.

### Scalar time bucketing (4.2.0-update-2)

Spark SQL provides the scalar function `time_bucket` for assigning temporal values to buckets. [SPARK-56594](https://issues.apache.org/jira/browse/SPARK-56594)

### Seeded UUID generation (4.1.0-update-2)

Pass a seed to the SQL UUID generator, as in `SELECT uuid(42)`. [SPARK-53654](https://issues.apache.org/jira/browse/SPARK-53654)

### Selecting all columns alongside an aliased `explode` (1.4.1)

A DataFrame projection can keep all input columns and add the aliased result of exploding an array column. [SPARK-8358](https://issues.apache.org/jira/browse/SPARK-8358)

```scala
import org.apache.spark.sql.functions.{col, explode}

df.select(col("*"), explode(col("items")).as("item"))
```

### Signed zero in map keys (4.0-migration)

`create_map`, `map_from_arrays`, `map_from_entries`, and `map_concat` normalize floating-point `-0.0` keys to `0.0` on insertion. Set `spark.sql.legacy.disableMapKeyNormalization=true` to preserve the previous key handling.

### SQL time types (4.2.0)

`TIME` works with JSON, XML, CSV, ORC, and Avro and accepts implicit casts from strings. The parser also accepts `TIMESTAMP WITH LOCAL TIME ZONE` as a type name.

### String-to-Boolean casts (1.6.0)

Casting to `BOOLEAN` recognizes `t`, `true`, `y`, `yes`, and `1` as true and `f`, `false`, `n`, `no`, and `0` as false. Other strings produce `NULL`. [SPARK-10442](https://issues.apache.org/jira/browse/SPARK-10442)

### Substring lengths that overflow the end position (2.4.7)

`substring('abc', 3, 2147483647)` returns `c`. Spark handles lengths that would overflow a 32-bit end position. (SPARK-32115)

### Timestamp casts in non-ANSI mode (4.0-migration)

A timestamp cast to `TINYINT`, `SMALLINT`, or `INT` that overflows now returns `NULL` in non-ANSI mode. Code that consumed wrapped values must handle nulls.

### Timestamp parsing overflow (3.0.1)

Spark 3.0.1 fixes a timestamp parsing overflow that could silently return a different timestamp. [SPARK-32424](https://issues.apache.org/jira/browse/SPARK-32424)

### Timestamp precision (1.5.0)

Spark SQL processes timestamps at one-microsecond precision, down from 100 nanoseconds. [SPARK-8866](https://issues.apache.org/jira/browse/SPARK-8866)

### Timestamp truncation before the Unix epoch (2.4.6)

Truncating a pre-epoch timestamp to an hour or day now returns the correct hour or day boundary. [SPARK-30857](https://issues.apache.org/jira/browse/SPARK-30857)

### Unsigned conversion of negative values (3.0.3)

Spark corrects unsigned conversion of negative inputs with `conv`, as in `conv('-1', 10, 16)`. [SPARK-34909](https://issues.apache.org/jira/browse/SPARK-34909)

### User-defined type inference with a leading null (3.5.7)

Spark can infer a user-defined type from subsequent values when the first element is null.

### VARIANT transformations (2026-10-apache-spark-release-notes)

SQL adds `variant_set`, `variant_insert`, `variant_delete`, `variant_array_append`, and `variant_strip_nulls` for transforming nested `VARIANT` values. The set, insert, and array-append operations also have `try_variant_*` forms.

## Writing tables and modifying rows

### Casts in `CASE WHEN` during inserts (3.3.3)

Table inserts accept valid `CASE WHEN` expressions with `CAST` that previously raised an internal error. [SPARK-42286](https://issues.apache.org/jira/browse/SPARK-42286)

### Column lists in replacement inserts (2026-10-apache-spark-release-notes)

`INSERT ... REPLACE WHERE` accepts an explicit target column list. For inserts with a column list, fields of structs nested in arrays or maps are matched by position.

### `DEFAULT` in ordered and limited insert queries (3.4.1)

An `INSERT ... SELECT` can project a target column's `DEFAULT` when the source query uses `ORDER BY`, `LIMIT`, or `OFFSET`. Here `events.status` supplies the default. [SPARK-43071](https://issues.apache.org/jira/browse/SPARK-43071)

```sql
INSERT INTO events (id, status)
SELECT id, DEFAULT FROM incoming ORDER BY id LIMIT 10 OFFSET 1;
```

### Defaults for omitted columns in `MERGE` inserts (3.4.1)

On a table that supports `MERGE`, a `WHEN NOT MATCHED` insert fills omitted target columns from their declared defaults. For example, omit `status` from the insert list to use its target table default. [SPARK-43313](https://issues.apache.org/jira/browse/SPARK-43313)

```sql
MERGE INTO events AS t USING incoming AS s ON t.id = s.id
WHEN NOT MATCHED THEN INSERT (id) VALUES (s.id);
```

### Dynamic options for row-level SQL writes (2026-10-apache-spark-release-notes)

`UPDATE`, `MERGE`, and `DELETE` accept dynamic table options on the target table.

### Length limits on `CHAR` and `VARCHAR` inserts (3.1.2)

Inserts enforce the declared `CHAR(n)` and `VARCHAR(n)` length limits. For example, inserting `'abcd'` into a `VARCHAR(3)` column fails. [SPARK-35359](https://issues.apache.org/jira/browse/SPARK-35359)

### Planned writes with constant sort keys (3.5.8-update-2)

Spark can plan a write when the input query's output ordering includes a foldable sort expression, such as a constant. [SPARK-53738](https://issues.apache.org/jira/browse/SPARK-53738)

### Predicate and key-based replacement inserts (4.2.0)

SQL supports `INSERT INTO ... REPLACE ON` and `INSERT INTO ... REPLACE USING` for matching target rows to replace. `INSERT INTO ... REPLACE WHERE` also accepts `BY NAME` to match input columns by name.

### Replace-table writes overwrite data (3.5.6)

Data Source V2 `REPLACE TABLE ... AS SELECT` writes the query output to the replacement table in overwrite mode.

### Schema evolution in SQL `MERGE` (4.0.0-update-2)

On a table that supports schema evolution, use `MERGE WITH SCHEMA EVOLUTION INTO` to let a merge add columns from its source.

```sql
MERGE WITH SCHEMA EVOLUTION INTO events AS t
USING staged_events AS s ON t.id = s.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

[SPARK-47627](https://issues.apache.org/jira/browse/SPARK-47627)

### Schema-evolving inserts (4.2.0)

Use `INSERT INTO ... WITH SCHEMA EVOLUTION` on a supporting V2 table to evolve its schema during the write. The source can omit target columns or nested fields, and schema evolution covers append, overwrite by expression, and dynamic partition overwrite.

### Write options in SQL `INSERT` (4.0.0-update-2)

Put write options after the destination in an `INSERT`, as in `INSERT INTO csv_events OPTIONS ('compression' = 'gzip') SELECT * FROM staged_events`. The options apply to that write. [SPARK-49098](https://issues.apache.org/jira/browse/SPARK-49098)
