# Lazy Execution, Streaming, and SQL

## Lazy schemas, row gathering, and optimization

### LazyFrame schema access

Accessing `schema`, `dtypes`, `columns`, or `width` on a `LazyFrame` now emits `PerformanceWarning`. Use `lf.collect_schema()` to resolve the schema explicitly and get a `Schema` object.

_Attribution: `1.0-upgrade`._

### Matching a lazy frame to a schema

`LazyFrame.match_to_schema` aligns a lazy frame to a target schema. For example, `lf.match_to_schema({"id": pl.Int64, "label": pl.String})` places `id` before `label` in a frame with those column types.

_Attribution: `1.30.0`._

### Lazy row gathering

Use `LazyFrame.gather` to select rows by position while keeping the result lazy. For example, `lf.gather([2, 0])` selects the third row followed by the first.

_Attribution: `1.41.0`._

### Lazy query optimization flags

Configure lazy query optimizations with `QueryOptFlags`. For example, `lf.collect(optimizations=pl.QueryOptFlags(predicate_pushdown=False))` disables predicate pushdown for that collection.

_Attribution: `1.30.0`._

### Optimization defaults for batch UDFs

`LazyFrame.map_batches` disables optimizations by default. When opting into a pushdown, ensure the callback yields equivalent results if filtering, column selection, or slicing happens before it runs.

_Attribution: `1.40.0`._

### Explicit graph plan stage

Omitting `plan_stage` in `LazyFrame.show_graph()` is deprecated. For example, `lf.show_graph(plan_stage="physical", engine="streaming", raw_output=True)` returns the physical streaming plan as DOT.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

## Streaming, sinks, and remote execution

### Stable streaming engine

The streaming engine is stable. Select it with `lf.collect(engine="streaming")`.

_Attribution: `1.41.0`._

### Aggregations and Parquet sinks in the new streaming engine

The new streaming engine supports grouped `first()` and `last()` aggregations and can write query results through a Parquet sink.

_Attribution: `1.20.0`._

### Streaming query coverage

The streaming engine now supports grouped as-of joins, interpolation, `str.strptime` with `format=None`, covariance and correlation, and sources opened with `pl.scan_pyarrow_dataset`.

_Attribution: `1.40.0`._

### Stable lazy sinks

The `LazyFrame.sink_*` methods are now stable APIs for writing query results.

_Attribution: `1.30.0`._

### Remote collection

Pass a `RemoteEngine` as `engine` to `LazyFrame.collect` or `LazyFrame.collect_batches` to execute the lazy query remotely.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

## Out-of-core processing and memory settings

### Out-of-core defaults

Polars 2.0 enables out-of-core processing by default with a threshold of 80% of available RAM and a 64 GB disk budget. Set `POLARS_OOMKILL_THRESHOLD_MB` to configure the out-of-memory kill threshold in MB. In 2.1 the kill threshold can also be expressed as a fraction, the default prefetch fraction is 0.5, and the default spill compression level is 1.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Out-of-core disk budget

Set `POLARS_OOC_DISK_BUDGET_MB=4096` to give out-of-core spilling a disk budget of 4096 MB.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Out-of-core joins

Streaming equi-joins can spill their build side to disk when memory is tight.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Out-of-core dirty-page limit

The default dirty-page limit for out-of-core processing is now 80% of total memory.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## SQL scope, registered tables, and file access

### SQL queries over Python variables

`DataFrame.sql` and `LazyFrame.sql` are scoped to the frame. Use top-level `pl.sql("SELECT * FROM df1 CROSS JOIN df2", eager=True)` to resolve DataFrames named `df1` and `df2` from the surrounding Python scope and return an eager result.

_Attribution: `1.0`._

### SQL temporary tables

Use `CREATE OR REPLACE TEMP TABLE recent AS SELECT * FROM sales` to create or replace a temporary table in the SQL context.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL writes to registered tables

`DELETE` now mutates the table registered in the `SQLContext`. For example, `ctx.execute("DELETE FROM events WHERE expired", eager=True)` removes rows from `events` for subsequent queries. Registered tables also support `INSERT` and `UPDATE`, and an `INSERT` or `DELETE` that reads its target table evaluates that read when it runs.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL query parameters

Polars SQL supports binding values as query parameters, so a query can be reused with different values.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL macros

SQL macros let you name reusable SQL logic within a context.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL file readers

The SQL `read_csv`, `read_ipc`, `read_parquet`, and `read_ndjson` table functions accept named options and lists of paths. SQL `read_csv` also supports experimental column and schema options.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL file paths

SQL accepts quoted file paths directly in `FROM` and `DESCRIBE`, as in `SELECT * FROM 'events.parquet'`. File reads can be disabled on the `SQLContext`, and the SQL `read_csv` function accepts the `empty_string_is_null` option.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL COPY

Use `COPY events FROM 'events.csv'` to load a file into a registered table. Use `COPY events TO 'events.parquet'` to export it.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL views and introspection

Use `CREATE VIEW name AS SELECT ...` and `DROP VIEW name` to manage views. Inspect relations with `DESCRIBE`, column metadata with `information_schema.columns`, and available functions with `SHOW FUNCTIONS`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## SQL aggregation and grouping

### Discrete SQL quantiles

`QUANTILE_DISC` returns a quantile drawn from the input values. For example, `SELECT QUANTILE_DISC(score, 0.5) FROM scores` computes a discrete median.

_Attribution: `1.10.0`._

### SQL aggregate filters

Use `FILTER (WHERE ...)` to restrict the rows that contribute to an individual aggregate. For example, `SELECT SUM(amount) FILTER (WHERE paid) AS paid_total FROM orders` sums amounts from paid orders.

_Attribution: `1.41.0`._

### SQL string aggregation

Use `STRING_AGG` to join values with a separator. For example, `SELECT STRING_AGG(name, ', ') AS names FROM people` creates a comma-separated string.

_Attribution: `1.41.0`._

### Computed SQL grouping keys

A computed grouping key can also appear in the projection, as in `SELECT qty + 1 AS bucket, COUNT(*) FROM sales GROUP BY qty + 1`.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### SQL grouping sets

SQL supports `GROUPING SETS`, `ROLLUP`, and `CUBE`, plus `GROUPING()` to identify subtotal rows. For example, `SELECT region, GROUPING(region) AS is_total, SUM(amount) AS total FROM sales GROUP BY ROLLUP (region)` produces totals by region and a grand total.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL HAVING with and without GROUP BY

In 1.10.0, a `HAVING` clause outside `GROUP BY` raises
`pl.exceptions.SQLSyntaxError`.

In 2.1, `HAVING` can filter a single aggregate group without an explicit `GROUP BY`. For example, `SELECT COUNT(*) AS n FROM sales HAVING COUNT(*) > 0` returns the count only when the table contains rows.

_Attribution: `1.10.0`; `2026-10-pola-rs-polars-release-notes`._

### SQL aggregates over all-null inputs

SQL `SUM` and `CORR` return `NULL` for all-null inputs. Use `TOTAL(amount)` when the sum of all-null input should be zero.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### SQL aggregate functions

SQL supports `PERCENTILE_CONT` and `PERCENTILE_DISC` with `WITHIN GROUP`, as in `SELECT PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY amount) FROM sales`. New aggregate names include `BOOL_AND`, `BOOL_OR`, `ANY_VALUE`, `COUNT_IF`, `MAX_BY`, `MIN_BY`, and `APPROX_COUNT_DISTINCT`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## SQL windows and ranking

### Partitioned row counts in SQL

`COUNT(*)` works with SQL window partitions. For example, `COUNT(*) OVER (PARTITION BY account_id)` gives each row the size of its account's partition.

_Attribution: `1.30.0`._

### SQL window evaluation

In grouped queries, SQL window functions operate on the aggregated rows. `QUALIFY` runs before the final projection, and tied ordering keys share the same running aggregate in ordered windows.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL window values and ranking

`FIRST_VALUE` and `LAST_VALUE` accept window frames, and SQL adds `NTH_VALUE`, `PERCENT_RANK`, `CUME_DIST`, and `NTILE`. Pass a fallback as the third argument to `LAG` or `LEAD`, as in `LAG(amount, 1, 0) OVER (ORDER BY ts)`.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL window frame bounds

SQL window frames can end before the current row, as in `SUM(amount) OVER (ORDER BY ts ROWS BETWEEN 3 PRECEDING AND 1 PRECEDING)`. `RANGE` frames also support offsets, such as `ORDER BY id RANGE BETWEEN 10 PRECEDING AND CURRENT ROW`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## SQL joins, subqueries, and nested row expansion

### Implicit SQL joins

Polars SQL accepts comma-separated tables with the join predicate in `WHERE`. For example, `SELECT a.id FROM a, b WHERE a.id = b.id` joins the tables on their IDs.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### SQL as-of joins

SQL accepts `ASOF JOIN`, as in `SELECT * FROM trades AS t ASOF JOIN quotes AS q ON t.ts >= q.ts` to match each trade with a quote at or before its timestamp.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL join keys

Use `ON l.key IS NOT DISTINCT FROM r.key` to match null keys in a SQL join. When numeric join keys differ in dtype, Polars compares them in a common numeric type, and date and timestamp keys are coerced to a common temporal type.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL subqueries in joins and scalar expressions

A SQL `JOIN ... ON` condition can use uncorrelated subqueries and correlated subqueries, including `IN` and `EXISTS` that reference both join inputs. Correlated scalar subqueries support queries without an aggregate and queries with `LIMIT 1`.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL lateral joins

A `LATERAL` derived table can reference relations that precede it in `FROM`. For example, `SELECT u.id, x.n FROM users AS u, LATERAL (SELECT COUNT(*) AS n FROM events AS e WHERE e.user_id = u.id) AS x` returns an event count per user.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL correlated subqueries

A `WHERE` comparison with `ANY` or `ALL` can use a correlated subquery. Correlated subqueries can use `GROUP BY`, `LIMIT`, and outer columns in `ORDER BY`, and correlated `EXISTS` can use `HAVING`. Row-valued membership is also supported, as in `WHERE (region, id) IN (SELECT region, id FROM allowed)`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL `NOT IN` with nulls

When an ID has no match and a `NOT IN` subquery returns a `NULL`, the predicate evaluates to unknown. A `WHERE id NOT IN (...)` filter therefore drops that row.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Recursive SQL CTEs

SQL supports recursive common table expressions, as in `WITH RECURSIVE seq AS (SELECT 1 AS n UNION ALL SELECT n + 1 AS n FROM seq WHERE n < 3) SELECT n FROM seq`. `WITH RECURSIVE` also accepts CTEs without a reference to themselves.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL unnesting with ordinality

`UNNEST ... WITH ORDINALITY` adds a one-based position to the expanded rows. For example, `SELECT * FROM UNNEST(ARRAY[10, 20]) WITH ORDINALITY` pairs the values with positions `1` and `2`. Unnesting a null or empty list produces zero rows.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL pivoting and positional joins

SQL supports `PIVOT` and `UNPIVOT`, as in `SELECT * FROM sales PIVOT (SUM(amount) FOR region IN ('east', 'west'))`. Use `SELECT * FROM left_rows POSITIONAL JOIN right_rows` to join rows by position.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## SQL expression syntax and result types

### True division in SQL

SQL `/` uses true division, including for integer operands. `SELECT 3 / 2 AS quotient` returns `1.5`.

_Attribution: `1.41.0`._

### Exact SQL decimals and truncated division

A SQL literal such as `1.25` has dtype `Decimal`. SQL `DIV` truncates toward zero and `%` uses the corresponding remainder, so `SELECT -7 DIV 3 AS q, -7 % 3 AS r` yields `-2` and `-1`.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL bit operations

SQL supports `bit_count` and the bitwise operators `&`, `|`, and `XOR` on integers. For example, `SELECT bit_count(flags) AS nbits, flags & 3 AS masked, flags | 4 AS set_bits, flags XOR 1 AS toggled FROM data` counts, masks, sets, and toggles bits.

_Attribution: `1.10.0`._

### Unicode normalization in SQL

Use `SELECT NORMALIZE(label) FROM data` to normalize Unicode strings before comparing them.

_Attribution: `1.20.0`._

### Multiline SQL pattern matching

`LIKE` and `ILIKE` match across line breaks. For example, `body LIKE 'a%b'` matches a string with `a` and `b` on separate lines.

_Attribution: `1.20.0`._

### SQL pattern and string syntax

`LIKE` accepts row-dependent patterns, as in `WHERE label LIKE '%' || keyword || '%'`. SQL supports escape string literals such as `E'\n'` and adds `REGEXP_SUBSTR`, `REGEXP_MATCHES`, and `REGEXP_EXTRACT`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL expression inputs

`VALUES` rows can contain expressions, as in `VALUES (1 + 2)`. `LIMIT`, `OFFSET`, and `FETCH` accept expressions such as scalar subqueries, as in `SELECT * FROM events LIMIT (SELECT max_rows FROM settings)`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL projection aliases

A `SELECT` expression can refer to an earlier alias in the same projection. For example, `SELECT amount * 2 AS doubled, doubled + 1 AS adjusted FROM sales` reuses `doubled`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL string and date-part result types

SQL string length, position, and date part functions now return `Int64`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL JSON and nested values

SQL supports Struct and Map literals and JSON operators after a cast to `JSON`, as in `CAST(payload AS JSON) ->> 'name'`. `JSON_EXTRACT_PATH` and `JSON_EXTRACT_PATH_TEXT` are also available.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### SQL temporal values

SQL supports time-zone-aware timestamps and the expressions `CURRENT_DATE`, `CURRENT_TIME`, and `CURRENT_TIMESTAMP`.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### SQL casting and temporal functions

SQL casts support Categorical, Enum, and named time zones. `TRY_STRPTIME` returns null for unparseable input, `MAKE_DATE` constructs a date from its components, and `TO_TIMESTAMP` accepts numeric input.

_Attribution: `2026-11-pola-rs-polars-release-notes`._
