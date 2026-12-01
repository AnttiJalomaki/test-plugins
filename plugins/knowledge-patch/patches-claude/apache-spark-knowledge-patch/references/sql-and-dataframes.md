# SQL and DataFrame behavior

Guidance is grouped by task. Each attribution identifies the source batch for that behavior.

## Contents

- [Name resolution, views, catalogs, and parameters](#name-resolution-views-catalogs-and-parameters)
- [SQL scripting, functions, and higher-order expressions](#sql-scripting-functions-and-higher-order-expressions)
- [Joins, subqueries, and predicates](#joins-subqueries-and-predicates)
- [Aggregates, windows, sampling, and sketches](#aggregates-windows-sampling-and-sketches)
- [Dates, times, intervals, and parsing](#dates-times-intervals-and-parsing)
- [Strings, binary values, collations, and collections](#strings-binary-values-collations-and-collections)
- [Numeric types, casts, nulls, and equality](#numeric-types-casts-nulls-and-equality)
- [DataFrames, Datasets, encoders, and query execution](#dataframes-datasets-encoders-and-query-execution)

## Name resolution, views, catalogs, and parameters

### Aliases in inline table rows

*Attribution: `3.2.2`.*

SQL `VALUES` accepts aliased expressions within a row, as in `SELECT * FROM VALUES (1 AS id, 'open' AS status) AS t(id, status)`. [SPARK-39570](https://issues.apache.org/jira/browse/SPARK-39570)

### Aliasing `PIVOT` results

*Attribution: `4.2.0-update-2`.*

A SQL `PIVOT` clause accepts a relation alias after its closing parenthesis. Use that alias to qualify the pivoted columns.

```sql
SELECT p.k1, p.k2
FROM VALUES (1, 10), (2, 20) AS t(k, v)
PIVOT (max(v) FOR k IN (1 AS k1, 2 AS k2)) AS p
```

### ANSI mode stored with views

*Attribution: `4.0.1`.*

Spark saves the value of `spark.sql.ansi.enabled` when it creates a view. When querying a view with no stored value, Spark assumes ANSI mode is enabled.

### Backtick-quoted SQL aliases

*Attribution: `1.1.1`.*

Spark SQL accepts backticks around an alias, including aliases that contain spaces. [SPARK-3708](https://issues.apache.org/jira/browse/SPARK-3708), [SPARK-3834](https://issues.apache.org/jira/browse/SPARK-3834)

```sql
SELECT 1 AS `total count`
```

### Built-in and session namespaces

*Attribution: `4.2-migration`.*

The virtual `system` catalog exposes built-in and `SparkSessionExtensions` functions through `system.builtin`, and temporary views, temporary functions, and session variables through `system.session`. Two-part references such as `builtin.f()` and `session.f()` now search the corresponding system namespace before the current catalog.

Use an explicit catalog prefix such as `spark_catalog.session.x` to reach a persistent object, or set `spark.sql.legacy.persistentCatalogFirst=true` to restore current-catalog precedence.

### Case-insensitive references to projected columns

*Attribution: `1.2.1`.*

A `SELECT` over a projection now resolves projected column names case-insensitively when the SQL context uses case-insensitive resolution. [SPARK-4959](https://issues.apache.org/jira/browse/SPARK-4959)

### Catalog selection with session variables

*Attribution: `4.2-migration`.*

`SET CATALOG name` uses the value of a matching session variable or falls back to the bare name if no such variable exists. Use a string literal such as `SET CATALOG 'spark_catalog'` to select a catalog by name regardless of session variables.

### Catalog-registered functions in temporary views

*Attribution: `3.2.1`.*

A temporary view can call a temporary function registered through the catalog API. Spark records the function reference with the view. [SPARK-37202](https://issues.apache.org/jira/browse/SPARK-37202)

### Character sets and coding errors

*Attribution: `4.0-migration`.*

SQL `encode` and `decode` accept `US-ASCII`, `ISO-8859-1`, `UTF-8`, `UTF-16BE`, `UTF-16LE`, `UTF-16`, and `UTF-32`, and raise `MALFORMED_CHARACTER_CODING` on unmappable input. Set `spark.sql.legacy.javaCharsets=true` to accept the JVM's character sets or `spark.sql.legacy.codingErrorAction=true` to restore character replacement.

### Column defaults with qualified table names

*Attribution: `3.4.1`.*

Column `DEFAULT` assignments can resolve the target column's default when the table name has multiple parts, such as `analytics.events`. [SPARK-43085](https://issues.apache.org/jira/browse/SPARK-43085)

### Counting a qualified star

*Attribution: `3.2.0`.*

Spark rejects `COUNT(t.*)` in SQL. Use `COUNT(*)` to count all result rows, or `COUNT(t.id)` to count rows with a non-null `t.id`. [SPARK-34199](https://issues.apache.org/jira/browse/SPARK-34199)

### Custom functions in temporary views with CTEs

*Attribution: `3.0.3`.*

A temporary view can call a custom function when its defining query uses a common table expression. [SPARK-34421](https://issues.apache.org/jira/browse/SPARK-34421)

### Dropping missing values with duplicate column names

*Attribution: `2.4.5`.*

`df.na.drop()` can check all columns for missing values when the DataFrame contains duplicate column names. [SPARK-30065](https://issues.apache.org/jira/browse/SPARK-30065)

### Dropping views

*Attribution: `4.2.0`.*

`DROP TABLE` can now drop a view. Check the object type before issuing it if the operation should only remove tables.

### Duplicate CTE names

*Attribution: `4.2-migration`.*

Within one `WITH` clause, CTE names differing only in case now fail at parse time with `DUPLICATED_CTE_NAMES`, regardless of `spark.sql.caseSensitive`. Rename the conflicting CTEs.

### Duplicate output names in views

*Attribution: `3.0.3`.*

Spark rejects view definitions whose queries produce duplicate output column names. Give repeated names distinct aliases in the select list. [SPARK-34719](https://issues.apache.org/jira/browse/SPARK-34719)

### Filling missing values with duplicate column names

*Attribution: `2.4.5`.*

An all-column call such as `df.na.fill(0)` works on a DataFrame with duplicate column names. [SPARK-29890](https://issues.apache.org/jira/browse/SPARK-29890)

### Filtering window results with `QUALIFY`

*Attribution: `4.2.0`.*

Use `QUALIFY` to filter rows by a window function in the same query, as in `SELECT id FROM range(3) QUALIFY row_number() OVER (ORDER BY id) = 1`.

### Grouping by a selected expression

*Attribution: `1.2.1`.*

Spark SQL accepts a selected expression when that same expression appears in `GROUP BY`. [SPARK-4296](https://issues.apache.org/jira/browse/SPARK-4296)

```sql
SELECT amount + 1, COUNT(*) FROM sales GROUP BY amount + 1
```

### Hint settings saved with views

*Attribution: `3.1.2`.*

Views capture `spark.sql.optimizer.disableHints` at creation. Hints in the view definition follow that saved setting when the view is queried. [SPARK-34613](https://issues.apache.org/jira/browse/SPARK-34613)

### Metric views

*Attribution: `4.2.0`.*

Use `CREATE VIEW ... WITH METRICS` to define reusable metrics declaratively in YAML and query the resulting metric view with `SELECT`.

### Nanosecond timestamp types (preview)

*Attribution: `2026-10-apache-spark-release-notes`.*

Set `spark.sql.timestampNanosTypes.enabled=true` to use `TIMESTAMP_NTZ(p)` and `TIMESTAMP_LTZ(p)` with precision 7 through 9. The preview includes `timestamp_nanos`, `unix_nanos`, `current_timestamp(p)`, and support in Parquet, ORC, JSON, CSV, XML, Avro, JDBC, Arrow, and Spark Connect.

```sql
SET spark.sql.timestampNanosTypes.enabled=true;
SELECT CAST('2026-10-30 12:34:56.123456789' AS TIMESTAMP_NTZ(9));
```

### Newlines in column names and qualifiers

*Attribution: `2.4.8`.*

`Dataset.colRegex` supports newline characters in both column names and qualifiers. [SPARK-34318](https://issues.apache.org/jira/browse/SPARK-34318)

### Nullability of fields projected from arrays of structs

*Attribution: `2.4.7`.*

When a projection such as `items.price` selects a field from an array of structs, the result schema accounts for null array elements and nullable fields. (SPARK-32167)

### Ordering strings with non-ASCII characters

*Attribution: `1.4.1`.*

Spark SQL corrects the sort order of strings containing non-ASCII characters. Queries that sort these strings can return rows in a different order after the upgrade. [SPARK-8804](https://issues.apache.org/jira/browse/SPARK-8804)

### Outer references in nested CTEs

*Attribution: `3.3.1`.*

An inner `WITH` clause can reference a CTE defined by an enclosing query. For example, `WITH base AS (SELECT 1 AS id), derived AS (WITH nested AS (SELECT id FROM base) SELECT id FROM nested) SELECT id FROM derived` resolves `base` from inside `nested`. [SPARK-38404](https://issues.apache.org/jira/browse/SPARK-38404), [SPARK-40297](https://issues.apache.org/jira/browse/SPARK-40297)

### Parameter markers in literal positions

*Attribution: `4.1.0`.*

Parameter markers work in SQL positions that accept literals, including DDL clauses. For example, `spark.sql("CREATE TABLE events (id BIGINT) USING parquet LOCATION :path", args={"path": "/tmp/events"})` binds the table location through the argument map.

### Positional SQL parameters in Scala and Java

*Attribution: `3.5.0`.*

Pass an array to `SparkSession.sql` to bind `?` markers in order. In Scala, use `spark.sql("SELECT ? + ? AS total", Array(2, 3))`. In Java, pass `new Object[] {2, 3}`. [SPARK-44066](https://issues.apache.org/jira/browse/SPARK-44066)

### Preserving characters with `mask`

*Attribution: `3.4.0`.*

Pass SQL `NULL` as the replacement for a character class to preserve those characters. For example, `SELECT mask('Ab9!', NULL, 'x', 'n', NULL)` returns `Axn!`. [SPARK-40687](https://issues.apache.org/jira/browse/SPARK-40687), [SPARK-42070](https://issues.apache.org/jira/browse/SPARK-42070)

### Projected keys from USING joins

*Attribution: `3.3.2`.*

Once a subquery explicitly selects a side-specific `USING` join key, its enclosing query can refer to that output by its simple name. For example, `SELECT id FROM (SELECT r.id FROM l LEFT JOIN r USING (id)) AS joined` resolves the projected right-side key. [SPARK-41350](https://issues.apache.org/jira/browse/SPARK-41350), [SPARK-42084](https://issues.apache.org/jira/browse/SPARK-42084)

### Qualified stars after outer joins

*Attribution: `3.2.3`.*

Each side's qualified star includes its join key after a `USING` outer join. For example, `SELECT l.*, r.* FROM l LEFT JOIN r USING (id)` includes both input `id` columns. [SPARK-40149](https://issues.apache.org/jira/browse/SPARK-40149)

### Qualifiers on temporary objects

*Attribution: `4.2-migration`.*

`CREATE TEMPORARY VIEW`, `CREATE TEMPORARY FUNCTION`, and their corresponding `DROP` statements accept unqualified names and the `session` and `system.session` qualifiers. Spark rejects other qualifiers with `INVALID_TEMP_OBJ_QUALIFIER`.

```sql
CREATE TEMPORARY VIEW system.session.v AS SELECT 1 AS id;
DROP VIEW session.v;
```

### Recursive CTEs

*Attribution: `4.1.0`.*

Use `WITH RECURSIVE` for a CTE that references itself. This query generates the integers 1 through 3.

```sql
WITH RECURSIVE n(x) AS (
  SELECT 1
  UNION ALL
  SELECT x + 1 FROM n WHERE x < 3
)
SELECT x FROM n;
```

### References in views with a default collation

*Attribution: `4.0.1-update-2`.*

Spark resolves reference data types in the context of the view's default collation. [SPARK-52313](https://issues.apache.org/jira/browse/SPARK-52313)

### Reserved words in column names

*Attribution: `1.3.0`.*

Quote column identifiers such as `string` and `table` with backticks when using them in SQL expressions.

```sql
SELECT `string`, `table` FROM events
```

### Selecting all columns alongside an aliased `explode`

*Attribution: `1.4.1`.*

A DataFrame projection can keep all input columns and add the aliased result of exploding an array column. [SPARK-8358](https://issues.apache.org/jira/browse/SPARK-8358)

```scala
import org.apache.spark.sql.functions.{col, explode}

df.select(col("*"), explode(col("items")).as("item"))
```

### SQL broadcast hint aliases

*Attribution: `2.2.0`.*

Spark SQL accepts `BROADCAST`, `BROADCASTJOIN`, and `MAPJOIN` as equivalent hints. Pass the relation name or alias to the hint.

```sql
SELECT /*+ BROADCASTJOIN(d) */ f.id
FROM facts f JOIN dim d ON f.id = d.id;
```

### SQL name-resolution path

*Attribution: `4.2-migration`.*

Set `spark.sql.path.enabled=true` to enable `SET PATH` and path-based resolution of unqualified routines, tables, views, and session variables. Configure the default with `spark.sql.defaultPath` and inspect the active path with `SELECT current_path()`.

With the flag at its default of `false`, Spark uses a fixed path and rejects `SET PATH` with `UNSUPPORTED_FEATURE.SET_PATH_WHEN_DISABLED`.

### SQL UDF parameter name collisions

*Attribution: `4.2-migration`.*

A bare reference in a SQL UDF body resolves to the parameterless built-in when a parameter shares its name with `current_user`, `current_date`, `current_time`, `current_timestamp`, `user`, `session_user`, or `grouping__id`. Rename the parameter or set `spark.sql.legacy.allowUdfParameterToShadowParameterlessFunction=true` to restore parameter precedence.

### Star expansion on an aliased join

*Attribution: `3.2.2`.*

A qualified star on an aliased `NATURAL` or `USING` join includes each shared join column once. For example, `SELECT j.* FROM (a JOIN b USING (id)) AS j` returns one `id` column. [SPARK-39376](https://issues.apache.org/jira/browse/SPARK-39376)

### View schema compensation

*Attribution: `4.0-migration`.*

Views compensate for underlying column type changes with casts by default. Set `spark.sql.legacy.viewSchemaCompensation=false` to allow only upcasts by default, or `spark.sql.legacy.viewSchemaBindingMode=false` to disable schema binding modes and omit the mode clause from `DESCRIBE EXTENDED` and `SHOW CREATE TABLE`.


## SQL scripting, functions, and higher-order expressions

### Dynamic SQL function names

*Attribution: `3.5.1`.*

Use `IDENTIFIER` in the function name position to resolve a SQL function from a constant string expression. For example, `SELECT IDENTIFIER('abs')(-1)` calls `abs` and returns `1`. [SPARK-45132](https://issues.apache.org/jira/browse/SPARK-45132)

### Function registration for Spark SQL

*Attribution: `1.1.0`.*

Register functions written in Python or Scala, or Java lambdas, as UDFs and call them directly from SQL.

### Nested higher-order functions in the Dataset API

*Attribution: `3.0.3`.*

The Dataset column DSL supports nested higher-order functions, such as calling one `transform` from the lambda passed to another. [SPARK-34794](https://issues.apache.org/jira/browse/SPARK-34794)

### Null conditions in SQL scripts

*Attribution: `4.0.1-update-2`.*

SQL scripting treats a condition that evaluates to `NULL` as false. An `IF` with a null condition proceeds to its `ELSE` branch when one is present. [SPARK-52345](https://issues.apache.org/jira/browse/SPARK-52345)

### Optional product results in Scala UDAFs

*Attribution: `4.0.1`.*

A Scala UDAF can safely return an optional product, such as `Option[Result]` for a case class `Result`.

### SQL cursors and object metadata

*Attribution: `4.2.0`.*

SQL scripts support cursors for query results, and `DESCRIBE FUNCTION` supports SQL-defined UDFs. Views and SQL functions persist their SQL path and expose it in their description.

### SQL `FOR` iterator names

*Attribution: `4.0.1`.*

A `FOR` iterator variable must have a different name from every enclosing label. Use backticks to delimit iterator names that require quoting.

### SQL scripting defaults and declarations

*Attribution: `4.1.0`.*

SQL scripting is enabled by default. A script block can declare a `CONTINUE` handler to resume after a handled condition and can declare multiple variables together with `DECLARE low, high INT`.

### SQL scripting handlers

*Attribution: `4.0.1`.*

A SQL script block can declare at most one handler for `SQLEXCEPTION` and at most one for `NOT FOUND`.

### SQL table function replacement and resolution

*Attribution: `4.0.1`.*

`CREATE OR REPLACE FUNCTION` works for SQL table functions, as in `CREATE OR REPLACE FUNCTION one_row() RETURNS TABLE (n INT) RETURN SELECT 1`. SQL user-defined table function resolution follows the same configuration rules as view resolution.

### SQL UDF validation

*Attribution: `4.0.1`.*

Spark detects cycles in SQL function references. Persistent SQL UDFs must reference persistent objects when their bodies refer to database objects.

### String concatenation operator in function metadata

*Attribution: `3.0.3`.*

`SHOW FUNCTIONS` lists the `||` string concatenation operator. Use `DESCRIBE FUNCTION '||'` to see its documentation. [SPARK-34697](https://issues.apache.org/jira/browse/SPARK-34697)

### Subqueries in higher-order functions

*Attribution: `4.0.0`.*

Spark rejects subqueries inside lambdas passed to higher-order functions. Compute the subquery result in an outer query or join and reference the resulting column from the lambda.


## Joins, subqueries, and predicates

### Aggregate expressions on the left of `IN` subqueries

*Attribution: `3.5.5`.*

An aggregate expression can serve as the left operand of `IN (SELECT ...)` in a `HAVING` clause. This query returns `3`.

```sql
SELECT SUM(id) AS total
FROM range(3)
HAVING SUM(id) IN (SELECT id FROM range(3, 4));
```

### Ambiguous self-joins

*Attribution: `2.4.6`.*

Spark 2.4.6 can accept self-joins with ambiguous column references. Give each side a distinct alias and qualify column references with those aliases. [SPARK-28344](https://issues.apache.org/jira/browse/SPARK-28344)

### Bloom filters produced by scalar subqueries

*Attribution: `3.5.8-update-2`.*

The `BloomFilterMightContain` membership check accepts an eligible scalar-subquery reference as its Bloom-filter input during type validation. [SPARK-54336](https://issues.apache.org/jira/browse/SPARK-54336)

### Case sensitivity in natural joins

*Attribution: `4.2-migration`.*

`NATURAL JOIN` now uses `spark.sql.caseSensitive` to determine common columns, so columns with names differing only in case can become join keys when case sensitivity is off.

### Casts in `CASE WHEN` during inserts

*Attribution: `3.3.3`.*

Table inserts accept valid `CASE WHEN` expressions with `CAST` that previously raised an internal error. [SPARK-42286](https://issues.apache.org/jira/browse/SPARK-42286)

### Correlated references inside subquery aggregates

*Attribution: `4.0.1-update-2`.*

Spark preserves the outer-column binding of a correlated reference inside a subquery aggregate when the outer query also aggregates. [SPARK-52531](https://issues.apache.org/jira/browse/SPARK-52531)

### Correlated subquery predicates and set operations

*Attribution: `3.4.0`.*

Scalar subqueries can reference an outer column in a non-equality predicate, as in `SELECT a.id, (SELECT count(*) FROM b WHERE b.score < a.score) AS lower_count FROM a`. Correlation can also pass through `UNION`, `INTERSECT`, and `EXCEPT` inside a subquery. [SPARK-36114](https://issues.apache.org/jira/browse/SPARK-36114), [SPARK-36124](https://issues.apache.org/jira/browse/SPARK-36124)

### DataFrame IN subqueries

*Attribution: `4.1.0`.*

Pass a single-column DataFrame to `Column.isin` to use it as an `IN` subquery. For example, `df.where(df.id.isin(other.select("id")))` filters `df` to IDs found in `other`.

### Equality predicates in correlated subqueries

*Attribution: `2.4.8`.*

Spark 2.4.8 fixes incorrect results that could occur in correlated subqueries with equality predicates. [SPARK-35080](https://issues.apache.org/jira/browse/SPARK-35080)

### Grouped counts in scalar subqueries

*Attribution: `3.4.1`.*

A scalar subquery that groups matching rows before computing `COUNT(*)` returns `NULL` when no group exists. Its result is nullable even though `COUNT(*)` itself is non-nullable. [SPARK-43098](https://issues.apache.org/jira/browse/SPARK-43098), [SPARK-43760](https://issues.apache.org/jira/browse/SPARK-43760)

```sql
SELECT a.id, (SELECT count(*) FROM b WHERE b.id = a.id GROUP BY b.id) AS n
FROM a;
```

### Keys in full outer `USING` joins

*Attribution: `3.3.3`.*

In `SELECT id, l.id AS left_id, r.id AS right_id FROM l FULL OUTER JOIN r USING (id)`, `id` is the merged key and the qualified columns expose each side's key. The side-specific outputs are nullable even when the input keys are declared non-nullable, and null input keys produce unmatched rows. [SPARK-43541](https://issues.apache.org/jira/browse/SPARK-43541), [SPARK-43718](https://issues.apache.org/jira/browse/SPARK-43718), [SPARK-44251](https://issues.apache.org/jira/browse/SPARK-44251)

### Left outer shuffled hash joins

*Attribution: `3.5.3`.*

Left outer shuffled hash joins return correct results when Spark builds the hash table from the left input. [SPARK-46037](https://issues.apache.org/jira/browse/SPARK-46037)

### Missing rows in outer `joinWith` results

*Attribution: `3.3.3`.*

An outer `joinWith` represents an unmatched side as a `null` tuple element. For example, `left.joinWith(right, left("id") === right("id"), "left_outer")` yields a null `_2` for an unmatched left row. [SPARK-37829](https://issues.apache.org/jira/browse/SPARK-37829)

### Nearest-neighbor joins

*Attribution: `4.2.0`.*

Use `NEAREST BY` in SQL or the DataFrame ranking join API to match each input row to its top K neighbors according to a ranking expression.

### `NOT IN` subqueries inside disjunctions

*Attribution: `3.1.1`.*

A `NOT IN` subquery can appear inside a nested `OR` condition, as in `WHERE active OR (kind = 'audit' AND id NOT IN (SELECT id FROM blocked))`. [SPARK-25154](https://issues.apache.org/jira/browse/SPARK-25154)

### Predicate subqueries in HAVING

*Attribution: `2.0.0`.*

Spark SQL supports `IN`, `NOT IN`, `EXISTS`, and `NOT EXISTS` subqueries in `HAVING` as well as `WHERE`.

### Runtime Bloom filters for joins

*Attribution: `3.4.0`.*

Spark enables runtime Bloom filters for eligible joins by default. Set `spark.sql.optimizer.runtime.bloomFilter.enabled=false` to disable their injection. [SPARK-38841](https://issues.apache.org/jira/browse/SPARK-38841)

### Semi-join results with join hints

*Attribution: `3.5.7-update-2`.*

Spark 3.5.7 fixes a case where adding a join hint changed the rows returned by a semi join. [SPARK-52873](https://issues.apache.org/jira/browse/SPARK-52873)

### SQL ASOF joins

*Attribution: `2026-10-apache-spark-release-notes`.*

Set `spark.sql.join.asofJoin.enabled=true` to use `ASOF JOIN ... MATCH_CONDITION` for point-in-time matches, such as joining each event to the latest observation available at its time. The flag defaults to `false`. [ASOF join syntax](https://issues.apache.org/jira/browse/SPARK-58122)

### Unrecognized hints in subqueries

*Attribution: `3.0.3`.*

An unrecognized hint inside a subquery no longer causes the query to fail. [SPARK-35673](https://issues.apache.org/jira/browse/SPARK-35673)

### Widening casts in correlated equality predicates

*Attribution: `3.2.2`.*

A correlated subquery can use a safe widening cast in an equality predicate. For example, use `WHERE CAST(i.id AS BIGINT) = o.id` when the inner column is `INT` and the outer column is `BIGINT`. [SPARK-38180](https://issues.apache.org/jira/browse/SPARK-38180)


## Aggregates, windows, sampling, and sketches

### Aggregates in SQL pipes

*Attribution: `4.2.0`.*

A pipe `SELECT` stage accepts aggregates and `GROUP BY`, as in `FROM range(3) |> SELECT id % 2 AS bucket, count(*) GROUP BY id % 2`. The `|` token is accepted in place of `|>`.

### Aggregation with duplicate field names

*Attribution: `3.0.2`.*

Spark fixes incorrect aggregate results that could occur when the input contained duplicate field names. [SPARK-33726](https://issues.apache.org/jira/browse/SPARK-33726)

### Approximate top-k aggregation

*Attribution: `4.1.0`.*

`approx_top_k` counts nulls among the candidate values. To aggregate in stages, use `approx_top_k_accumulate`, merge the intermediate states with `approx_top_k_combine`, and read the result with `approx_top_k_estimate`.

### Bloom filters and count-min sketches

*Attribution: `2.0.0`.*

Spark SQL can build Bloom filters for approximate membership tests and count-min sketches for approximate frequency estimates.

### Casts in HAVING aggregates

*Attribution: `2.4.6`.*

Spark 2.4.6 corrects results when a `HAVING` aggregate expression contains a cast. [SPARK-31519](https://issues.apache.org/jira/browse/SPARK-31519)

### Continuous percentiles over a window

*Attribution: `3.4.0`.*

`PERCENTILE_CONT` works as a window function. For example, `SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY score) OVER (PARTITION BY team) FROM results` returns the team median on each result row. [SPARK-38219](https://issues.apache.org/jira/browse/SPARK-38219)

### Cumulative counter deltas

*Attribution: `2026-10-apache-spark-release-notes`.*

Use the `counter_diff` window function to convert cumulative counter readings to deltas.

### Deduplication of binary values in collect_set

*Attribution: `2.4.6`.*

`collect_set(binary_col)` collapses values with identical bytes into one array element. [SPARK-31500](https://issues.apache.org/jira/browse/SPARK-31500)

### Empty grouping sets on empty input

*Attribution: `4.2-migration`.*

`GROUP BY GROUPING SETS (())`, `GROUP BY CUBE()`, and `GROUP BY ROLLUP()` now produce one grand-total row on empty input. Set `spark.sql.analyzer.lowerEmptyGroupingSetToGlobalAggregate.enabled=false` to restore the previous zero-row result.

```sql
SELECT COUNT(*) FROM range(0) GROUP BY GROUPING SETS (());
```

### Filters on window aggregates

*Attribution: `4.2.0`.*

Place the filter before `OVER`, as in `SELECT count(*) FILTER (WHERE id > 0) OVER () FROM range(3)`.

### FIRST and LAST in queries with distinct aggregates

*Attribution: `2.4.7`.*

Spark fixes an evaluation error involving the `ignoreNulls` argument to `FIRST` and `LAST` in queries with distinct aggregates. (SPARK-32344)

### Grouped collection of empty structs

*Attribution: `3.1.2`.*

`collect_list(struct())` works with `GROUP BY`, as in `SELECT k, collect_list(struct()) FROM events GROUP BY k`. [SPARK-34714](https://issues.apache.org/jira/browse/SPARK-34714)

### Grouping by maps

*Attribution: `4.0.0`.*

`GROUP BY` accepts map columns and complex types that contain maps. For example, `SELECT attributes, count(*) FROM events GROUP BY attributes` groups rows by their attribute maps.

### Grouping IDs with explicit grouping columns

*Attribution: `3.2.3`.*

Spark preserves explicit grouping columns in queries that combine `GROUP BY` expressions with `GROUPING SETS`, which can change `grouping_id()` values on upgrade. Set `spark.sql.legacy.groupingIdWithAppendedUserGroupBy=true` to restore the earlier calculation. [SPARK-40218](https://issues.apache.org/jira/browse/SPARK-40218), [SPARK-40562](https://issues.apache.org/jira/browse/SPARK-40562)

### Grouping sets syntax

*Attribution: `3.2.0`.*

The form `GROUP BY a, b GROUPING SETS ((a), (b), ())` is deprecated. Use `GROUP BY GROUPING SETS ((a), (b), ())`. [SPARK-34932](https://issues.apache.org/jira/browse/SPARK-34932)

### `HAVING` on `CUBE` aggregates

*Attribution: `4.0.1-update-2`.*

Spark fixes aggregation queries that combine `GROUP BY CUBE(...)` with a `HAVING` filter. [SPARK-53094](https://issues.apache.org/jira/browse/SPARK-53094)

### HAVING with GROUPING SETS

*Attribution: `2.4.6`.*

Spark 2.4.6 corrects results from queries that combine `GROUPING SETS` with a `HAVING` filter. [SPARK-31663](https://issues.apache.org/jira/browse/SPARK-31663)

### HAVING without GROUP BY

*Attribution: `2.4.0`.*

`HAVING` without `GROUP BY` treats all input rows as one group. For example, `SELECT count(*) FROM events HAVING count(*) > 5` emits a count only when the condition holds. [SPARK-25708](https://issues.apache.org/jira/browse/SPARK-25708)

### Hive aggregates on empty input

*Attribution: `2.4.4`.*

Hive user-defined aggregates return `NULL` on empty input, restoring the behavior Spark 2.4.3 regressed with a `NullPointerException`. [SPARK-27907](https://issues.apache.org/jira/browse/SPARK-27907)

### Input and output types of `percentile_approx`

*Attribution: `2.3.0`.*

`percentile_approx` now accepts dates and timestamps in addition to numeric inputs. The result uses the input type, so code that expects numeric percentiles as doubles should cast the result explicitly.

### KLL and Theta sketches

*Attribution: `4.1.0`.*

Spark SQL supports KLL sketches for approximate quantiles and Theta sketches for approximate distinct counts and set operations.

### LEAD and LAG behavior

*Attribution: `2.0.0`.*

In 2.0.0, `LEAD` and `LAG` skip null inputs. With a constant input expression, they can fail to return the supplied default when the offset row falls outside the partition.

### Literal arguments in aggregates

*Attribution: `3.5.4`.*

An aggregate retains its literal arguments when a matching expression also appears in the `GROUP BY` clause. [SPARK-49261](https://issues.apache.org/jira/browse/SPARK-49261)

### Null handling in collection aggregates

*Attribution: `4.2.0`.*

`array_agg`, `collect_list`, and `collect_set` accept `IGNORE NULLS` or `RESPECT NULLS`, as in `SELECT collect_list(v) RESPECT NULLS FROM VALUES (1), (NULL) AS t(v)`.

### Null handling in first and last aggregates

*Attribution: `1.6.0`.*

`first` and `last` include nulls by default. Pass `true` as the second argument to skip them, as in `first(value, true)` or `last(value, true)`. [SPARK-9740](https://issues.apache.org/jira/browse/SPARK-9740)

### Ordered mode aggregate

*Attribution: `4.0.0`.*

Order `MODE()` to control how it breaks ties. `SELECT MODE() WITHIN GROUP (ORDER BY score DESC) FROM ratings` returns the largest score when several scores tie for most frequent.

### Rank filters with different window frames

*Attribution: `3.5.1`.*

When a query filters on a rank-like window result, Spark accounts for other window functions with different frames before limiting the rows in each partition. This preserves results for windows that need rows beyond the rank limit. [SPARK-45543](https://issues.apache.org/jira/browse/SPARK-45543)

### Ranked aggregates, vectors, and sketches

*Attribution: `4.2.0`.*

Pass a third argument to `min_by` or `max_by` to request K values, as in `SELECT max_by(id, id, 2) FROM range(3)`. SQL also provides vector distance, similarity, normalization, norm, sum, and average, plus Tuple sketches and Tuple/Theta set operations.

### Repeated grouping sets

*Attribution: `2.4.5`.*

Repeating a grouping set in `GROUPING SETS` now yields the correct aggregate values for that grouping. [SPARK-29708](https://issues.apache.org/jira/browse/SPARK-29708)

### Single distinct aggregate planning

*Attribution: `1.6.0`.*

Spark uses a new plan for queries with a single distinct aggregate. Set `spark.sql.specializeSingleDistinctAggPlanning=true` to restore the Spark 1.5 plan. [SPARK-9241](https://issues.apache.org/jira/browse/SPARK-9241), [SPARK-12077](https://issues.apache.org/jira/browse/SPARK-12077)

### Top-k filters with partition-size-dependent window functions

*Attribution: `3.5.7-update-2`.*

Spark keeps the full window partition for functions such as `ntile` when a rank filter selects only the top rows from the same window. This preserves results that depend on the partition size. [SPARK-46941](https://issues.apache.org/jira/browse/SPARK-46941)

### Variance defaults to sample variance

*Attribution: `1.6.0`.*

`variance(x)` is now an alias of `var_samp(x)`. Call `var_pop(x)` explicitly for population variance. [SPARK-11490](https://issues.apache.org/jira/browse/SPARK-11490)

### Window offsets larger than the partition

*Attribution: `3.3.4`.*

With `IGNORE NULLS`, `LEAD` and `LAG` use the specified default when the offset exceeds the partition size. For example, `LEAD(v, 3, -1) IGNORE NULLS OVER (ORDER BY id)` returns `-1` for both rows of a two-row partition. [SPARK-45430](https://issues.apache.org/jira/browse/SPARK-45430)


## Dates, times, intervals, and parsing

### Casting abbreviated date strings

*Attribution: `2.4.4`.*

When casting a year (`yyyy`) or year and month (`yyyy-[m]m`) to `DATE`, Spark validates the entire input. Strings with trailing junk now fail to parse. [SPARK-28015](https://issues.apache.org/jira/browse/SPARK-28015)

### Converting floating-point epoch seconds to timestamps

*Attribution: `3.1.2`.*

For finite `FLOAT` inputs in range, `CAST(x AS TIMESTAMP)` and `timestamp_seconds(x)` agree on the conversion from epoch seconds, including the fractional part. [SPARK-34727](https://issues.apache.org/jira/browse/SPARK-34727), [SPARK-34737](https://issues.apache.org/jira/browse/SPARK-34737)

### Date and number formatting locale

*Attribution: `2.1.0`.*

Spark uses `Locale.US` as the default locale for `DateFormat` and `NumberFormat`.

### Date and timestamp comparisons

*Attribution: `2.4.0`.*

A date is promoted to a timestamp at midnight in the session time zone when compared with a timestamp. To compare calendar dates, use `CAST(event_ts AS DATE) = event_date`. [SPARK-23549](https://issues.apache.org/jira/browse/SPARK-23549)

### Date parsing that returns null

*Attribution: `4.1.0-update-2`.*

Use `try_to_date` to parse a date with a format and return `NULL` for invalid input. For example, `SELECT try_to_date('bad-date', 'yyyy-MM-dd')` returns `NULL`. [SPARK-52866](https://issues.apache.org/jira/browse/SPARK-52866)

### Date sequences with equal bounds

*Attribution: `2.4.7`.*

`sequence(DATE '2020-01-01', DATE '2020-01-01')` returns a one-element date array. (SPARK-31980)

### Day-of-year parsing without a year

*Attribution: `3.0.0`.*

In Spark 3.0.0, a datetime format containing `D` can parse the wrong date if the format omits the year. Include the year when available, as in `to_timestamp('2020-060', 'yyyy-DDD')`. [SPARK-31939](https://issues.apache.org/jira/browse/SPARK-31939)

### Fractional seconds in intervals

*Attribution: `2.4.4`.*

Spark pads fractional seconds on the right when parsing a `CalendarInterval`, so a fractional part of `.1` represents one tenth of a second. [SPARK-28308](https://issues.apache.org/jira/browse/SPARK-28308)

### Integral casts to timestamp

*Attribution: `1.6.0`.*

Casting an integral value to `TIMESTAMP` now interprets it as seconds since the Unix epoch. Convert millisecond values to seconds before casting. [SPARK-11724](https://issues.apache.org/jira/browse/SPARK-11724)

### Nanosecond TIME values

*Attribution: `2026-10-apache-spark-release-notes`.*

`TIME(p)` accepts precision up to 9 and supports casts to and from `TIMESTAMP_NTZ(q)` and `TIMESTAMP_LTZ(q)`. Spark adds `LOCALTIME`, infers `TIME` in CSV, JSON, and XML, and supports it through JDBC and Protobuf.

### Numeric casts for ANSI intervals

*Attribution: `3.4.0`.*

Numeric casts to and from ANSI intervals use the interval's smallest unit. For example, `CAST(90 AS INTERVAL MINUTE TO SECOND)` represents one minute and 30 seconds, and `CAST(INTERVAL '1:30' MINUTE TO SECOND AS DECIMAL(6,2))` returns `90.00`. [SPARK-40008](https://issues.apache.org/jira/browse/SPARK-40008), [SPARK-40014](https://issues.apache.org/jira/browse/SPARK-40014), [SPARK-39470](https://issues.apache.org/jira/browse/SPARK-39470), [SPARK-39451](https://issues.apache.org/jira/browse/SPARK-39451)

### Scalar time bucketing

*Attribution: `4.2.0-update-2`.*

Spark SQL provides the scalar function `time_bucket` for assigning temporal values to buckets. [SPARK-56594](https://issues.apache.org/jira/browse/SPARK-56594)

### Seeded UUID generation

*Attribution: `4.1.0-update-2`.*

Pass a seed to the SQL UUID generator, as in `SELECT uuid(42)`. [SPARK-53654](https://issues.apache.org/jira/browse/SPARK-53654)

### SQL time types

*Attribution: `4.2.0`.*

`TIME` works with JSON, XML, CSV, ORC, and Avro and accepts implicit casts from strings. The parser also accepts `TIMESTAMP WITH LOCAL TIME ZONE` as a type name.

### Table-name time travel

*Attribution: `2026-10-apache-spark-release-notes`.*

For tables that support time travel, SQL accepts table-name `@` syntax for both version-based and timestamp-based snapshot selection. [Version syntax](https://issues.apache.org/jira/browse/SPARK-57421) · [Timestamp syntax](https://issues.apache.org/jira/browse/SPARK-58012)

### Timestamp casts in non-ANSI mode

*Attribution: `4.0-migration`.*

A timestamp cast to `TINYINT`, `SMALLINT`, or `INT` that overflows now returns `NULL` in non-ANSI mode. Code that consumed wrapped values must handle nulls.

### Timestamp parsing overflow

*Attribution: `3.0.1`.*

Spark 3.0.1 fixes a timestamp parsing overflow that could silently return a different timestamp. [SPARK-32424](https://issues.apache.org/jira/browse/SPARK-32424)

### Timestamp precision

*Attribution: `1.5.0`.*

Spark SQL processes timestamps at one-microsecond precision, down from 100 nanoseconds. [SPARK-8866](https://issues.apache.org/jira/browse/SPARK-8866)

### Timestamp truncation before the Unix epoch

*Attribution: `2.4.6`.*

Truncating a pre-epoch timestamp to an hour or day now returns the correct hour or day boundary. [SPARK-30857](https://issues.apache.org/jira/browse/SPARK-30857)

### Timestamp without time zone in columnar rows

*Attribution: `3.5.5`.*

`ColumnarRow` and `MutableColumnarRow` now support `TimestampNTZType`, so they can handle rows containing `TIMESTAMP_NTZ` values.


## Strings, binary values, collations, and collections

### ANSI UNNEST

*Attribution: `2026-10-apache-spark-release-notes`.*

Use `UNNEST` in `FROM` to expand a collection into rows, as in `SELECT n FROM UNNEST(array(1, 2)) AS t(n);`.

### Binary results from `elt` and `concat`

*Attribution: `2.3.0`.*

SQL `elt` returns binary when all its candidate values are binary. `functions.concat` likewise returns binary for all-binary inputs. Mixed string and binary inputs still produce strings.

### Case-insensitive projection from arrays of structs

*Attribution: `2.4.8`.*

With case-insensitive resolution, nested column pruning handles field names that differ in case from the schema when projecting fields from arrays of structs. [SPARK-34963](https://issues.apache.org/jira/browse/SPARK-34963)

### Collation coverage

*Attribution: `4.2.0`.*

Collations extend to `CHAR`, `VARCHAR`, CTAS, RTAS, and defaults for SQL UDFs. Run `SHOW COLLATIONS` to list the available collations.

### Collation when altering string columns

*Attribution: `4.0.1`.*

Altering an existing string column to bare `STRING` preserves its collation. For example, `ALTER TABLE events ALTER COLUMN source TYPE STRING` keeps the column's current collation.

### Decimal values in Scala `Dataset.toJSON`

*Attribution: `3.5.3`.*

`toJSON` preserves decimal values when converting a Dataset with `as[T]` for a Scala product type loses `DecimalType` information. [SPARK-48965](https://issues.apache.org/jira/browse/SPARK-48965)

### Field names returned by arrays_zip

*Attribution: `3.2.3`.*

`arrays_zip` corrects the generated struct field names for arrays selected through map lookups or array-of-struct field access. For example, `arrays_zip(items.price)` uses `price` as the field name when `items` is an array of structs. [SPARK-40292](https://issues.apache.org/jira/browse/SPARK-40292), [SPARK-40470](https://issues.apache.org/jira/browse/SPARK-40470)

### Field projection from JSON arrays of structs

*Attribution: `3.5.4`.*

Selecting a field from an array of structs parsed with `from_json` preserves the field's schema when Spark prunes the other fields. [SPARK-49743](https://issues.apache.org/jira/browse/SPARK-49743)

### Formatting binary values with `to_char`

*Attribution: `4.0.0-update-2`.*

`to_char` accepts `BINARY` with the format `hex`, `base64`, or `utf-8`. For example, `SELECT to_char(unhex('CAFE'), 'base64')` returns `yv4=`. [SPARK-44983](https://issues.apache.org/jira/browse/SPARK-44983)

### Hashing collated strings

*Attribution: `4.0.1-update-2`.*

Spark uses collation-agnostic hashing for collated strings. [SPARK-52828](https://issues.apache.org/jira/browse/SPARK-52828)

### JSON conversion with `VARIANT`

*Attribution: `4.0.1`.*

The `from_json` and `to_json` fixes cover conversions involving `VARIANT` values.

### JSON_TABLE

*Attribution: `2026-10-apache-spark-release-notes`.*

Use the `JSON_TABLE` table-valued function to turn JSON into relational rows and columns. [JSON_TABLE](https://issues.apache.org/jira/browse/SPARK-58366)

### Latin-1 input to `ascii`

*Attribution: `3.3.1`.*

`ascii` returns the Latin-1 code of a Latin-1 character. For example, `SELECT ascii('é')` returns `233`. [SPARK-40213](https://issues.apache.org/jira/browse/SPARK-40213)

### Missing map keys in ANSI mode

*Attribution: `3.4.0`.*

Looking up an absent map key returns `NULL` even with ANSI mode enabled. For example, `SELECT element_at(map('a', 1), 'b')` returns `NULL`. [SPARK-40066](https://issues.apache.org/jira/browse/SPARK-40066)

### Name-based unions of arrays of structs

*Attribution: `3.3.0`.*

`left.unionByName(right, allowMissingColumns=True)` aligns the fields inside arrays of structs by name and fills missing fields with nulls. [SPARK-36546](https://issues.apache.org/jira/browse/SPARK-36546)

### Native geospatial types

*Attribution: `4.2.0`.*

`GEOMETRY` and `GEOGRAPHY` are enabled by default, with `ST_*` functions, Parquet reads and writes, WKB support, WKT output, and a spatial reference registry. `ST_GeomFromWKB` accepts an optional SRID, as in `SELECT ST_GeomFromWKB(unhex('0101000000000000000000F03F0000000000000040'), 4326)`, `ST_AsBinary` accepts optional byte order, and a geography value can be cast to geometry.

### Negative positions in `array_insert`

*Attribution: `3.4.2`.*

Negative positions are one-based from the end. Use `-1` to append or `-2` to insert before the last element. Spark also applies implicit input casts to `array_insert`. [SPARK-44840](https://issues.apache.org/jira/browse/SPARK-44840), [SPARK-45078](https://issues.apache.org/jira/browse/SPARK-45078)

```sql
SELECT array_insert(array(10, 20), -1, 30) AS appended,
       array_insert(array(10, 20), -2, 30) AS before_last;
```

### Null results from array sort comparators

*Attribution: `3.2.2`.*

`array_sort` raises an error if its comparator returns `NULL`. Return a negative integer, zero, or a positive integer for every pair it compares, including pairs with null elements. [SPARK-39419](https://issues.apache.org/jira/browse/SPARK-39419)

### Nullability of `from_json` fields

*Attribution: `2.3.1`.*

`from_json()` now makes every field in the supplied schema nullable, including fields declared non-nullable. Set the following session option to restore the previous behavior.

```sql
SET spark.sql.fromJsonForceNullableSchema=false;
```

### Nulls in frequent-item arrays

*Attribution: `2.4.7`.*

The array columns returned by `df.stat.freqItems(...)` have a schema that can represent null items when the input contains nulls. (SPARK-28818)

### Observed metric collection failures

*Attribution: `4.2-migration`.*

`Observation.get` now raises the underlying exception if metric collection fails. Handle the exception where your code previously expected an empty result.

### Odd-length hexadecimal input

*Attribution: `3.3.2`.*

`unhex` accepts an odd number of hexadecimal digits. The leading digit fills the low half of the first byte, so `SELECT hex(unhex('ABC'))` returns `0ABC`. [SPARK-40924](https://issues.apache.org/jira/browse/SPARK-40924)

### Reversing binary values

*Attribution: `4.2.0-update-2`.*

`reverse` accepts `BINARY` and reverses the order of its bytes. `SELECT hex(reverse(unhex('010203')))` returns `030201`.

### Schema defaults for collation

*Attribution: `4.1.0`.*

Tables and views can inherit the schema's default collation. Set it when creating a schema with `CREATE SCHEMA events DEFAULT COLLATION UTF8_LCASE`.

### Signed zero in map keys

*Attribution: `4.0-migration`.*

`create_map`, `map_from_arrays`, `map_from_entries`, and `map_concat` normalize floating-point `-0.0` keys to `0.0` on insertion. Set `spark.sql.legacy.disableMapKeyNormalization=true` to preserve the previous key handling.

### String-to-Boolean casts

*Attribution: `1.6.0`.*

Casting to `BOOLEAN` recognizes `t`, `true`, `y`, `yes`, and `1` as true and `f`, `false`, `n`, `no`, and `0` as false. Other strings produce `NULL`. [SPARK-10442](https://issues.apache.org/jira/browse/SPARK-10442)

### Substring lengths that overflow the end position

*Attribution: `2.4.7`.*

`substring('abc', 3, 2147483647)` returns `c`. Spark handles lengths that would overflow a 32-bit end position. (SPARK-32115)

### User-defined type catalog strings

*Attribution: `3.5.7`.*

Spark preserves the full `catalogString` representation of a user-defined type.

### VARIANT defaults and file formats

*Attribution: `4.1.0`.*

`VARIANT` is enabled by default, and the colon operator selects a field, as in `SELECT parse_json('{"id":7}'):id`. CSV and XML scans accept `VARIANT`, and the Parquet reader recognizes the Parquet Variant logical type while the writer can infer a shredding schema.

### VARIANT transformations

*Attribution: `2026-10-apache-spark-release-notes`.*

SQL adds `variant_set`, `variant_insert`, `variant_delete`, `variant_array_append`, and `variant_strip_nulls` for transforming nested `VARIANT` values. The set, insert, and array-append operations also have `try_variant_*` forms.


## Numeric types, casts, nulls, and equality

### Boolean inputs to `bit_count`

*Attribution: `3.4.4`.*

SQL `bit_count` accepts booleans. `SELECT bit_count(TRUE), bit_count(FALSE)` returns `1` and `0`. [SPARK-48128](https://issues.apache.org/jira/browse/SPARK-48128)

### Cached compressed Boolean columns

*Attribution: `2.4.7`.*

Spark 2.4.7 fixes data corruption that could affect cached compressed Boolean columns. (SPARK-32672)

### Converting large decimal values to integers

*Attribution: `2.4.4`.*

Spark SQL `Decimal.toScalaBigInt` and `Decimal.toJavaBigInteger` can convert values whose integer part exceeds the signed 64-bit range. [SPARK-26038](https://issues.apache.org/jira/browse/SPARK-26038)

### Decimal arithmetic rounds inexact results

*Attribution: `2.3.0`.*

Decimal arithmetic now rounds by default when it cannot represent the exact result at the available precision and scale. In earlier releases, inexact results returned `NULL`.

### Decimal precision and literals

*Attribution: `1.5.0`.*

Decimal columns now have a maximum precision of 38. Schema inference from `BigDecimal` uses `DECIMAL(38,18)`, bare `DECIMAL` in DDL still uses `DECIMAL(10,0)`, and fractional literals such as `1.25` now parse as decimals in the `sql` dialect while HiveQL keeps its prior parsing rules.

### Decimal rounding

*Attribution: `3.5.8`.*

SQL `ROUND` returns the rounded value for `DECIMAL` inputs whose low runtime precision previously caused it to return `NULL`.

### Decimal upcasts to integral types

*Attribution: `3.3.1`.*

A decimal-to-integer conversion fails safe upcast checks if the decimal type can overflow the target. For example, `DECIMAL(4,0)` cannot be safely upcast to `TINYINT`. [SPARK-40389](https://issues.apache.org/jira/browse/SPARK-40389)

### Dropping rows with null struct values

*Attribution: `2.4.6`.*

`df.dropna(subset=["payload"])` can drop rows whose `payload` struct column is null. [SPARK-31256](https://issues.apache.org/jira/browse/SPARK-31256)

### Equality in floating-point set operations

*Attribution: `4.2.0`.*

`array_distinct`, `array_union`, `array_intersect`, `array_except`, `arrays_overlap`, and `collect_set` treat signed zeros as equal and match NaNs under Spark’s equality semantics.

### Floating-point comparison of signed zero

*Attribution: `3.0.2`.*

For floating-point values, `-0.0 < 0.0` now evaluates to false. [SPARK-32764](https://issues.apache.org/jira/browse/SPARK-32764)

### Floating-point signed zero

*Attribution: `2.4.6`.*

Spark 2.4.6 treats `-0.0` and `0.0` inconsistently across operations, so results involving signed zeros can differ from Hive. [SPARK-26021](https://issues.apache.org/jira/browse/SPARK-26021)

### Interpreted ordering of `NullType`

*Attribution: `3.5.3`.*

Spark can sort `NullType` keys when it uses interpreted ordering. [SPARK-49200](https://issues.apache.org/jira/browse/SPARK-49200)

### Null checks for primitive Dataset values

*Attribution: `2.2.1`.*

Spark 2.2.1 checks top-level primitive Dataset values for nulls, which could previously yield unexpected results during transformations (SPARK-22472). Filter nulls out of a nullable Parquet integer column before converting it to `Dataset[Int]`, or keep the column in a DataFrame to preserve them.

### Null inputs to primitive UDF arguments

*Attribution: `1.6.0`.*

A UDF returns `NULL` for a row when any of its primitive input arguments receives a null value. [SPARK-11725](https://issues.apache.org/jira/browse/SPARK-11725)

### Null number formats

*Attribution: `3.3.2`.*

`to_number` and `try_to_number` return `NULL` for a null format. For example, `SELECT to_number('123', CAST(NULL AS STRING))` returns `NULL`. [SPARK-41118](https://issues.apache.org/jira/browse/SPARK-41118)

### Nulls in primitive Row getters

*Attribution: `1.6.0`.*

`Row.getBoolean`, `getByte`, `getShort`, `getInt`, `getLong`, `getFloat`, and `getDouble` throw `NullPointerException` on null fields. Check `row.isNullAt(i)` before calling a primitive getter on a nullable field. [SPARK-11553](https://issues.apache.org/jira/browse/SPARK-11553)

### Overflow in ANSI rounding

*Attribution: `2026-10-apache-spark-release-notes`.*

With ANSI mode enabled, `ceil` and `floor` raise an overflow error when the result exceeds the output type’s range.

### Replacing NaN values

*Attribution: `2.4.5`.*

Replacing `NaN` values in a DataFrame leaves existing zero values intact. [SPARK-30082](https://issues.apache.org/jira/browse/SPARK-30082)

### SQL broadcast table size limit

*Attribution: `4.1.0-update-2`.*

Spark SQL lets operators configure the maximum size of a table broadcast for a join. [SPARK-51559](https://issues.apache.org/jira/browse/SPARK-51559)

### Sum of all-null inputs

*Attribution: `1.5.0`.*

`SUM` over all-null inputs returns `NULL` again. Spark 1.4 returned zero for those inputs. [SPARK-8828](https://issues.apache.org/jira/browse/SPARK-8828)

### Unsigned conversion of negative values

*Attribution: `3.0.3`.*

Spark corrects unsigned conversion of negative inputs with `conv`, as in `conv('-1', 10, 16)`. [SPARK-34909](https://issues.apache.org/jira/browse/SPARK-34909)

### User-defined type inference with a leading null

*Attribution: `3.5.7`.*

Spark can infer a user-defined type from subsequent values when the first element is null.


## DataFrames, Datasets, encoders, and query execution

### Adaptive query optimizer extensions

*Attribution: `3.2.3`.*

`SparkSessionExtensions` can register optimizer rules for Adaptive Query Execution. These rules can work on plans after runtime statistics become available. [SPARK-38697](https://issues.apache.org/jira/browse/SPARK-38697)

### ANSI reserved keywords

*Attribution: `3.3.0`.*

ANSI mode leaves reserved-keyword enforcement off by default. Set `spark.sql.ansi.enforceReservedKeywords=true` alongside `spark.sql.ansi.enabled=true` to require quoting identifiers that are ANSI reserved words. [SPARK-37133](https://issues.apache.org/jira/browse/SPARK-37133), [SPARK-37724](https://issues.apache.org/jira/browse/SPARK-37724)

### ANSI SQL keyword classification

*Attribution: `3.0.1`.*

Spark 3.0.1 changes which words count as reserved under ANSI SQL keyword rules. Wrap affected identifiers in backticks when updating queries. [SPARK-26905](https://issues.apache.org/jira/browse/SPARK-26905)

### Atomic `CACHE TABLE`

*Attribution: `4.0.1`.*

Spark rolls back cache registration if a `CACHE TABLE` command fails during execution.

### Backslashes in SQL LIKE patterns

*Attribution: `2.1.0`.*

In 2.1.0, `LIKE` always treats `%` and `_` immediately after a backslash as literal characters. This affects patterns intended to match a literal backslash followed by a wildcard.

### BIN BY relation operator

*Attribution: `2026-10-apache-spark-release-notes`.*

Set `spark.sql.binByRelationOperator.enabled=true` to use `BIN BY` to align range-typed rows to fixed bin boundaries. The flag defaults to `false`. [BIN BY](https://issues.apache.org/jira/browse/SPARK-57133)

### Bulk getters on dictionary-encoded column vectors

*Attribution: `3.3.4`.*

Bulk numeric getters such as `vector.getInts(0, 3)` return decoded values when the column vector uses a dictionary. [SPARK-44805](https://issues.apache.org/jira/browse/SPARK-44805)

### Caching queries that call Hive UDFs

*Attribution: `1.2.1`.*

`CACHE TABLE ... AS SELECT` can cache the results of a query that calls Hive UDFs. [SPARK-5187](https://issues.apache.org/jira/browse/SPARK-5187)

### Case-insensitive matching against multiple patterns

*Attribution: `3.3.0`.*

`ILIKE` supports `ALL`, `ANY`, and `SOME`. For example, `SELECT 'Spark' ILIKE ANY ('s%', 'db%')` returns `true`. [SPARK-36674](https://issues.apache.org/jira/browse/SPARK-36674), [SPARK-36736](https://issues.apache.org/jira/browse/SPARK-36736), [SPARK-36778](https://issues.apache.org/jira/browse/SPARK-36778)

### Collecting again after an adaptive query failure

*Attribution: `3.5.4`.*

A second `collect()` on a failed Adaptive Query Execution plan can fail promptly. [SPARK-49979](https://issues.apache.org/jira/browse/SPARK-49979)

### Columnar cache partition pruning

*Attribution: `1.5.0`.*

Partition pruning for in-memory columnar storage is enabled by default. Set `spark.sql.inMemoryColumnarStorage.partitionPruning=false` to disable it.

### Combining DataFrame projections

*Attribution: `2026-10-apache-spark-release-notes`.*

Use `df.select("id").zip(df.select("value"))` to combine column projections. `DataFrame.zip` also works over Spark Connect.

### Comments on `CHAR` and `VARCHAR` columns

*Attribution: `3.4.4`.*

`ALTER TABLE t ALTER COLUMN c COMMENT 'New comment'` can update the comment on a `CHAR` or `VARCHAR` column. [SPARK-49843](https://issues.apache.org/jira/browse/SPARK-49843)

### Concurrent creation of Scala Datasets

*Attribution: `2.4.6`.*

Multiple threads can create Datasets from Scala sequences using `Seq(...).toDS()` or `spark.createDataset(Seq(...))`. Spark 2.4.6 fixes a thread-safety issue in these calls. [SPARK-29419](https://issues.apache.org/jira/browse/SPARK-29419)

### Current-value functions in column defaults

*Attribution: `3.5.2`.*

Column defaults can use `current_*` functions. For example, `CREATE TABLE events (id BIGINT, created_at TIMESTAMP DEFAULT current_timestamp()) USING parquet` defines a default timestamp for inserts that omit `created_at`. [SPARK-49054](https://issues.apache.org/jira/browse/SPARK-49054)

### Custom adaptive query cost evaluator

*Attribution: `3.2.0`.*

Set `spark.sql.adaptive.customCostEvaluatorClass` to the fully qualified name of a `CostEvaluator` implementation to control how Adaptive Query Execution scores candidate plans. [SPARK-35794](https://issues.apache.org/jira/browse/SPARK-35794)

### DataFrame alternatives to RDD APIs

*Attribution: `4.2.0`.*

Scala `Dataset` and PySpark `DataFrame` provide `zipWithIndex`, and the Spark Connect Python client supports `DataFrame.toJSON`. The JSON, XML, and CSV readers also accept a DataFrame as input.

### Dataset encoders for user-defined types

*Attribution: `4.1.0-update-2`.*

Use Scala's `Encoders.udt` API to construct a Dataset encoder for a Spark SQL user-defined type. [SPARK-52694](https://issues.apache.org/jira/browse/SPARK-52694)

### `DEFAULT` in ordered and limited insert queries

*Attribution: `3.4.1`.*

An `INSERT ... SELECT` can project a target column's `DEFAULT` when the source query uses `ORDER BY`, `LIMIT`, or `OFFSET`. Here `events.status` supplies the default. [SPARK-43071](https://issues.apache.org/jira/browse/SPARK-43071)

```sql
INSERT INTO events (id, status)
SELECT id, DEFAULT FROM incoming ORDER BY id LIMIT 10 OFFSET 1;
```

### Defaults for omitted columns in `MERGE` inserts

*Attribution: `3.4.1`.*

On a table that supports `MERGE`, a `WHEN NOT MATCHED` insert fills omitted target columns from their declared defaults. For example, omit `status` from the insert list to use its target table default. [SPARK-43313](https://issues.apache.org/jira/browse/SPARK-43313)

```sql
MERGE INTO events AS t USING incoming AS s ON t.id = s.id
WHEN NOT MATCHED THEN INSERT (id) VALUES (s.id);
```

### Direct Dataset partition assignment

*Attribution: `4.1.0-update-2`.*

The Dataset API supports pass-through partitioning, letting a supplied partition ID determine the destination partition directly. [SPARK-53402](https://issues.apache.org/jira/browse/SPARK-53402)

### Distributed R functions

*Attribution: `2.0.0`.*

Use `dapply` to run an R function per SparkDataFrame partition and `gapply` to run it per group. Use `spark.lapply` to run an R function over a local collection in parallel, for example to fit models with different hyperparameters.

### Empty DataFrames with a schema

*Attribution: `4.2.0-update-2`.*

Use `spark.emptyDataFrame(schema)` to create a zero-row DataFrame with the declared schema.

### Explicit repartition counts

*Attribution: `3.3.1`.*

`df.repartition(8)` preserves the requested eight output partitions with or without adaptive query execution. [SPARK-39915](https://issues.apache.org/jira/browse/SPARK-39915)

### Failed commands in the Spark SQL CLI

*Attribution: `3.0.2`.*

A failing command can now stop the Spark SQL CLI's command-processing loop before subsequent commands run. [SPARK-33358](https://issues.apache.org/jira/browse/SPARK-33358)

### Filling missing values in columns with dots in their names

*Attribution: `3.1.2`.*

The per-column form of `na.fill` accepts backtick-quoted names with literal dots, as in ``df.na.fill({"`event.count`": 0})``. [SPARK-34417](https://issues.apache.org/jira/browse/SPARK-34417)

### Filters over nondeterministic projections

*Attribution: `3.1.3`.*

During scan planning, Spark keeps a filter above a projection that computes nondeterministic expressions such as `rand()`. This preserves the evaluation order of the projection and filter. [SPARK-36783](https://issues.apache.org/jira/browse/SPARK-36783)

### Fractional literals in queries migrated from HiveQL

*Attribution: `2.0.0`.*

Under the unified SQL parser, literals such as `1.25` have decimal type. Queries that relied on HiveQL's double literals can use `CAST(1.25 AS DOUBLE)`.

### Generic and read-only Java bean properties

*Attribution: `3.4.2`.*

`Encoders.bean` supports nested beans with type arguments and bean classes that extend parameterized superclasses. It can also encode getter-only properties. [SPARK-44634](https://issues.apache.org/jira/browse/SPARK-44634), [SPARK-44910](https://issues.apache.org/jira/browse/SPARK-44910), [SPARK-45081](https://issues.apache.org/jira/browse/SPARK-45081)

### Ignoring SQL hints

*Attribution: `3.1.1`.*

Set `spark.sql.optimizer.disableHints=true` to ignore user-supplied SQL hints. [SPARK-31875](https://issues.apache.org/jira/browse/SPARK-31875)

### Initial partition count for adaptive repartitioning

*Attribution: `3.0.1`.*

With adaptive execution enabled, a repartition without an explicit count uses `spark.sql.adaptive.coalescePartitions.initialPartitionNum` as its starting count. For example, set `spark.sql.adaptive.enabled=true` and `spark.sql.adaptive.coalescePartitions.initialPartitionNum=64` before calling `df.repartition("key")`. [SPARK-31220](https://issues.apache.org/jira/browse/SPARK-31220)

### Initial partitions for `REBALANCE`

*Attribution: `3.3.0`.*

With adaptive query execution enabled, `SELECT /*+ REBALANCE(8) */ * FROM events` requests eight initial partitions for the rebalance. [SPARK-38410](https://issues.apache.org/jira/browse/SPARK-38410)

### Language-only sentence tokenization

*Attribution: `4.0-migration`.*

When `sentences` receives a non-null language and a null country, it uses the requested language's locale. Earlier versions used `Locale.US` in this case.

### Length limits on `CHAR` and `VARCHAR` inserts

*Attribution: `3.1.2`.*

Inserts enforce the declared `CHAR(n)` and `VARCHAR(n)` length limits. For example, inserting `'abcd'` into a `VARCHAR(3)` column fails. [SPARK-35359](https://issues.apache.org/jira/browse/SPARK-35359)

### Migrating SchemaRDDs to DataFrames

*Attribution: `1.3.0`.*

Update Spark SQL code that refers to `SchemaRDD` to use `DataFrame`. The 1.3 ML pipeline API also takes DataFrames as input. [Spark 1.3 migration guide](http://spark.apache.org/docs/1.3.0/sql-programming-guide.html#migration-guide)

### Named arguments for SQL functions

*Attribution: `3.5.0`.*

Use `parameter => expression` with built-ins that declare named parameters. For example, `SELECT * FROM explode(collection => array(10, 20))` binds the array to `collection`. [SPARK-43922](https://issues.apache.org/jira/browse/SPARK-43922), [SPARK-44059](https://issues.apache.org/jira/browse/SPARK-44059)

### Nested field order in unions

*Attribution: `3.2.0`.*

When `unionByName(..., allowMissingColumns = true)` fills missing fields in nested structs, it preserves the left struct's field order and appends fields found only on the right. [SPARK-35290](https://issues.apache.org/jira/browse/SPARK-35290)

### Nested SQL block comments

*Attribution: `3.0.0`.*

Spark SQL accepts nested block comments, as in `SELECT /* outer /* inner */ outer */ 1`. [SPARK-28880](https://issues.apache.org/jira/browse/SPARK-28880)

### Observation blocking

*Attribution: `3.5.8`.*

Spark fixes a deadlock in `Observation` and adds a guard against unexpected blocking when collecting observed metrics.

### Optimizer rule exclusions

*Attribution: `2.4.0`.*

Set `spark.sql.optimizer.excludedRules` to a comma-separated list of optimizer rule names to disable selected rules for a session, for example `SET spark.sql.optimizer.excludedRules=org.apache.spark.sql.catalyst.optimizer.ConstantFolding`. Rules required for correctness can still run. [SPARK-24802](https://issues.apache.org/jira/browse/SPARK-24802)

### Output column order under adaptive execution

*Attribution: `3.5.4`.*

Adaptive Query Execution preserves the query's output column order. [SPARK-50258](https://issues.apache.org/jira/browse/SPARK-50258)

### Partition-pruning queries

*Attribution: `3.5.6`.*

Spark can execute affected partition-pruning queries that previously raised `Expected only partition pruning predicates`.

### Partitioning and ordering TVF table arguments

*Attribution: `3.5.0`.*

A table-valued function that accepts a table argument can receive partitioned and ordered input. Place the clauses immediately after the argument, as in `SELECT * FROM process_events(TABLE(events) PARTITION BY (user_id) ORDER BY (event_time))`. [SPARK-44200](https://issues.apache.org/jira/browse/SPARK-44200), [SPARK-44503](https://issues.apache.org/jira/browse/SPARK-44503)

### Per-row split patterns

*Attribution: `4.0.0-update-2`.*

PySpark's `split` accepts a column as its regex pattern or limit. For example, `F.split("text", F.col("pattern"), F.col("max_parts"))` reads both arguments from the row, where `F` is `pyspark.sql.functions`. [SPARK-47845](https://issues.apache.org/jira/browse/SPARK-47845)

### Plan normalization for cache lookup

*Attribution: `3.4.0`.*

A Spark SQL extension can register an `injectPlanNormalizationRule` with `SparkSessionExtensions` so equivalent logical plans can match the same cache entry. The rule must preserve the query result. [SPARK-41183](https://issues.apache.org/jira/browse/SPARK-41183)

### Positive numbers with the `PR` format

*Attribution: `3.3.1`.*

`to_number` and `try_to_number` accept an unbracketed positive number when the format ends in `PR`. For example, `SELECT to_number('123', '999PR'), try_to_number('123', '999PR')` returns `123` in both columns. [SPARK-38796](https://issues.apache.org/jira/browse/SPARK-38796)

### Post-planner rules for adaptive queries

*Attribution: `3.5.1`.*

Register a physical-plan rule with `extensions.injectQueryPostPlannerStrategyRule(_ => myRule)`, where `extensions` is a `SparkSessionExtensions` instance and `myRule` is a `Rule[SparkPlan]`. Adaptive Query Execution applies the rule after physical planning and before creating query stages. [SPARK-46170](https://issues.apache.org/jira/browse/SPARK-46170)

### Scala tuple encoders with optional fields

*Attribution: `3.4.3`.*

Scala Dataset tuple encoders handle `Option` values in tuple components, including `None`. [SPARK-47385](https://issues.apache.org/jira/browse/SPARK-47385)

### Schema evolution in SQL `MERGE`

*Attribution: `4.0.0-update-2`.*

On a table that supports schema evolution, use `MERGE WITH SCHEMA EVOLUTION INTO` to let a merge add columns from its source.

```sql
MERGE WITH SCHEMA EVOLUTION INTO events AS t
USING staged_events AS s ON t.id = s.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

[SPARK-47627](https://issues.apache.org/jira/browse/SPARK-47627)

### SparkR quantiles across columns

*Attribution: `2.2.0`.*

Pass a vector of column names to compute the same probabilities for several columns in one `approxQuantile` call.

```r
approxQuantile(df, c("price", "quantity"), c(0.25, 0.5), 0.01)
```

### SparkR UDF schemas in DDL form

*Attribution: `2.3.0`.*

A SparkR UDF can declare its output schema with a DDL string such as `id BIGINT, label STRING`.

### SQL set-operation precedence

*Attribution: `2.4.0`.*

`INTERSECT` binds more tightly than `UNION` and `EXCEPT`. Use parentheses to preserve the intended evaluation order in a mixed set expression. [SPARK-24966](https://issues.apache.org/jira/browse/SPARK-24966)

### SQL settings in `QueryExecution.toRdd`

*Attribution: `2.4.5`.*

The query's SQL configuration is propagated to plans executed through `QueryExecution.toRdd`. [SPARK-28939](https://issues.apache.org/jira/browse/SPARK-28939)

### Star expansion in `WHERE`

*Attribution: `4.0.0-update-2`.*

A star can expand into columns inside a filter expression. For example, `SELECT * FROM readings AS r WHERE coalesce(r.*) IS NOT NULL` works when the expanded columns have a common type. [SPARK-46908](https://issues.apache.org/jira/browse/SPARK-46908)

### Tungsten and expression code generation

*Attribution: `1.5.0`.*

Both are enabled by default. Set `spark.sql.tungsten.enabled=false` to disable them together, including when using the incompatible `tungsten-sort` shuffle manager in 1.5.0. [SPARK-10403](https://issues.apache.org/jira/browse/SPARK-10403)

### Tungsten setting removed

*Attribution: `1.6.0`.*

Remove `spark.sql.tungsten.enabled` from Spark SQL configuration. Tungsten and expression code generation are always enabled in 1.6. [SPARK-11644](https://issues.apache.org/jira/browse/SPARK-11644)

### Type coercion for `INSERT OVERWRITE` with `UNION ALL`

*Attribution: `3.3.3`.*

An `INSERT OVERWRITE` over a `UNION ALL` query can use implicit casts when Spark's assignment rules allow conversion to the target column types. [SPARK-42473](https://issues.apache.org/jira/browse/SPARK-42473)
