# SQL Language and Functions

Load the sections relevant to the task. Batch attributions identify when each change applies; related migrations keep their earlier and later behavior together.

## Query structure, grouping, and joins

### Name matching in set operations (475)

Use `CORRESPONDING` to align columns by name in a set operation.

```sql
SELECT 1 AS id, 'open' AS status
UNION ALL CORRESPONDING
SELECT 'closed' AS status, 2 AS id;
```

### Automatic grouping

**475 — Automatic grouping.**

Use `GROUP BY AUTO` to group by the non-aggregated columns in the `SELECT` list.

```sql
SELECT status, count(*)
FROM (VALUES ('open'), ('closed'), ('open')) AS events(status)
GROUP BY AUTO;
```

**477 — Aggregation expressions in automatic grouping.**

`GROUP BY AUTO` supports aggregations nested in other expressions, such as `sum(amount) + 1`.

### Approximate matches in joins (481)

Use the `NEAREST` clause to join rows by approximate matches.

### `PIVOT` queries (483)

Use the `PIVOT` clause to turn distinct row values into output columns.

### Window frame exclusion (2026-10-trino-release-notes)

Add `EXCLUDE` to a window frame to remove rows from the frame used by the window function. Plugins that implement `WindowFunction` must update `processRow` for the additional frame exclusion parameters. [#30226](https://github.com/trinodb/trino/issues/30226)

```sql
SELECT x, sum(x) OVER (
    ORDER BY x ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    EXCLUDE CURRENT ROW
)
FROM (VALUES (1), (2), (3)) AS t(x);
```

## Predicates

### `MATCH` predicate (482)

Use `MATCH` to test a row against the rows returned by a subquery.

```sql
SELECT ROW(1, 2) MATCH (VALUES (1, 2));
```

### `UNIQUE` predicate (482)

Use `UNIQUE` to test a subquery for duplicate rows.

```sql
SELECT UNIQUE (VALUES (1), (2));
```

### `BETWEEN` bound ordering (482)

`BETWEEN SYMMETRIC` accepts bounds in either order. `BETWEEN ASYMMETRIC` explicitly uses the specified order.

```sql
SELECT 3 BETWEEN SYMMETRIC 5 AND 1;
```

### Predicates in simple `CASE` (482)

A simple `CASE` can apply predicates directly to its operand in the `WHEN` clauses.

```sql
SELECT CASE x WHEN < 0 THEN 'negative' WHEN BETWEEN 0 AND 9 THEN 'digit'
              WHEN IS NULL THEN 'missing' ELSE 'other' END
FROM (VALUES (5)) AS t(x);
```

### Boolean truth tests (482)

`IS TRUE`, `IS FALSE`, and `IS UNKNOWN` test a Boolean expression for a specific truth value. Each also has an `IS NOT` form.

```sql
SELECT CAST(NULL AS boolean) IS UNKNOWN;
```

### Comparing arrays and rows containing nulls (482)

Arrays and rows containing null elements can participate in range comparisons, `ORDER BY`, `DISTINCT`, `min`, and `max`.

## Session properties, parameters, and result descriptions

### Per-query session properties and validation

**470 — Per-query session properties.**

Use `WITH SESSION` before a `SELECT` to apply session properties to that query.

```sql
WITH SESSION query_max_execution_time = '10m'
SELECT 1;
```

**472-update-2 — `WITH SESSION` validation.**

Release 472 rejects `WITH SESSION` on non-`SELECT` statements.

### Parameter binding in session statements and calls (481)

Bind values with `?` in `WITH SESSION`, `SET SESSION`, and `CALL`.

```sql
EXECUTE IMMEDIATE 'WITH SESSION query_max_execution_time = ? SELECT 1' USING '10m';
```

### Parameters in time travel (480)

Bind a query parameter in either `FOR VERSION AS OF` or `FOR TIMESTAMP AS OF`.

```sql
PREPARE events_at FROM
    SELECT * FROM iceberg.analytics.events FOR VERSION AS OF ?;
EXECUTE events_at USING 1234567890123456789;
```

### Describing query output and client type support

**481 — Inline `DESCRIBE OUTPUT`.**

Pass a parenthesized query to `DESCRIBE OUTPUT` to inspect its result columns directly.

```sql
DESCRIBE OUTPUT (SELECT * FROM nation);
```

**481-update-2 — `DESCRIBE OUTPUT` for time-travel queries.**

`DESCRIBE OUTPUT` can now report the result columns of queries that use `FOR VERSION AS OF` or `FOR TIMESTAMP AS OF`. [#29077](https://github.com/trinodb/trino/issues/29077)

**482-update-2 — `DESCRIBE OUTPUT` with older client type support.**

`DESCRIBE OUTPUT` now respects the client's support for the `number` type when reporting result-column types. [#29671](https://github.com/trinodb/trino/issues/29671)

## Columns, defaults, views, and table procedures

### Column position in `ADD COLUMN` (469)

Iceberg, MariaDB, and MySQL accept `FIRST`, `AFTER existing_column`, and `LAST` on `ALTER TABLE ... ADD COLUMN`.

```sql
ALTER TABLE iceberg.analytics.events ADD COLUMN updated_at timestamp AFTER created_at;
```

### Column comments on uppercase names (473)

`COMMENT ON COLUMN` can set comments on columns with uppercase letters in their names.

### Column defaults and changes to existing defaults

**477 — Default column values.**

Declare `DEFAULT` in `CREATE TABLE` or `ALTER TABLE ... ADD COLUMN` to supply a value when an insert omits the column. The Memory connector supports both forms.

```sql
CREATE TABLE memory.default.jobs (job_id bigint, state varchar DEFAULT 'pending');
ALTER TABLE memory.default.jobs ADD COLUMN attempts integer DEFAULT 0;
```

**479 — Changing existing column defaults.**

Use `ALTER TABLE ... ALTER COLUMN` to set or drop a column default on an existing Memory table.

```sql
ALTER TABLE memory.default.jobs ALTER COLUMN state SET DEFAULT 'queued';
ALTER TABLE memory.default.jobs ALTER COLUMN state DROP DEFAULT;
```

### Materialized view ownership (477)

Use `ALTER MATERIALIZED VIEW ... SET AUTHORIZATION` to change the owner of an existing materialized view.

```sql
ALTER MATERIALIZED VIEW daily_totals SET AUTHORIZATION USER analyst;
```

### Refreshing view metadata (477)

Use `ALTER VIEW ... REFRESH` to update an existing view's stored metadata from its definition. The Memory connector supports the statement.

```sql
ALTER VIEW memory.default.current_jobs REFRESH;
```

### Table branches (477)

Table branches can be managed and queried through SQL.

### Materialized view grace periods in DDL (479)

`SHOW CREATE MATERIALIZED VIEW` includes the `GRACE PERIOD` clause so the generated DDL preserves the view's grace period.

### Table procedures with uppercase column names (481-update-2)

Table procedures can now run on tables whose column names contain uppercase letters. [#28970](https://github.com/trinodb/trino/issues/28970)

### `OPTIMIZE` with disjunctive timestamp predicates (481-update-2)

`ALTER TABLE ... EXECUTE OPTIMIZE` can now run with `OR` predicates on partition columns of type `timestamp with time zone`. [#27136](https://github.com/trinodb/trino/issues/27136)

### Materialized view freshness with nondeterministic functions (481-update-2)

Freshness checks now handle materialized view definitions that use nondeterministic functions. [#28682](https://github.com/trinodb/trino/issues/28682)

### View creation and save modes (2026-10-trino-release-notes)

`CREATE VIEW IF NOT EXISTS` supports idempotent view creation. Connector plugins can implement the `ConnectorMetadata.createView` overload that accepts `SaveMode`, and the boolean `replace` overload is deprecated. [#28076](https://github.com/trinodb/trino/issues/28076)

```sql
CREATE VIEW IF NOT EXISTS example_view AS SELECT 1 AS id;
```

## Numeric, character, row, and array values

### Negative non-decimal literals (469-update-2)

The SQL parser accepts negative hexadecimal, octal, and binary literals.

```sql
SELECT -0x2a, -0o52, -0b101010;
```

### Array literals (473)

Release 473 adds support for array literals. [#25301](https://github.com/trinodb/trino/issues/25301)

### Named fields in row literals (479)

Declare field names with `AS` inside a `ROW` literal.

```sql
SELECT ROW(1 AS a, 2 AS b);
```

### The number type, casts, and Python UDFs

**480 — The `number` type.**

Use `number` for numeric values beyond the precision of `decimal`. Iceberg materialized views can expose `number` columns.

```sql
SELECT CAST('123456789012345678901234567890123456789' AS number);
```

**481 — `number` casts and Python UDFs.**

Cast `boolean` to `number`, or cast between `number` and `json`. Python UDFs can also use `number`.

```sql
SELECT CAST(true AS number),
       CAST(CAST('1.25' AS number) AS json),
       CAST(JSON '1.25' AS number);
```

### Decimal arithmetic inference (477)

Decimal arithmetic uses revised result precision and scale inference. Set `deprecated.legacy-arithmetic-decimal-operators=true` in server configuration to restore the previous behavior.

### Character casts (482)

`CAST` accepts `char` inputs for numeric, `boolean`, `varbinary`, and temporal target types.

### Character coercion and compatibility settings

**482 — Implicit `char` coercion.**

Mixed `char` and `varchar` expressions now coerce `char` to `varchar` and trim its trailing spaces. Comparisons then use `varchar` semantics, where trailing spaces are significant. To restore the old coercion direction, set `deprecated.legacy-varchar-to-char-coercion=true`.

**2026-10-trino-release-notes — Legacy character coercion per session.**

Use `SET SESSION legacy_varchar_to_char_coercion = true` to restore implicit `varchar`-to-`char` coercion for the current session. [#30708](https://github.com/trinodb/trino/issues/30708)

### Assigning nested character values (482)

`INSERT`, `UPDATE`, and `MERGE` accept assignable values for `array`, `map`, and `row` columns with nested character types.

### `number` NaN grouping (482)

`DISTINCT` and `GROUP BY` now treat two `NaN` values of type `number` as belonging to the same group.

### Row field names (482)

Use `ROW::fields` to retrieve field names from a `row` value.

```sql
SELECT ROW::fields(CAST(ROW(1, 'a') AS ROW(id bigint, label varchar)));
```

### Null row fields in lambdas (482-update-2)

Lambda expressions can dereference a field of a null `row` value without failing the query. [#29504](https://github.com/trinodb/trino/issues/29504)

### Null elements in array histograms (470-update-2)

`array_histogram()` accepts arrays containing null elements and counts the non-null elements.

### Predicate-based `array_first` (480)

Pass a lambda as the second argument to return the first element that satisfies it.

```sql
SELECT array_first(ARRAY[3, 5, 8], n -> n % 2 = 0);
```

### Array n-gram limit (2026-10-trino-release-notes)

`ngrams()` can return at most 1,000,000 elements. [#30806](https://github.com/trinodb/trino/issues/30806)

## JSON construction, access, conversion, and validation

### Native JSON construction and SQL/JSON input (2026-10-trino-release-notes)

`JSON(...)` constructs a `json` value from JSON text, `json_scalar()` constructs one from a SQL scalar, and `JSON_SERIALIZE` serializes it. `JSON_EXISTS`, `JSON_VALUE`, `JSON_QUERY`, and `JSON_TABLE` accept native `json` input, including datetime values that can be cast to `date` or `time`, and numeric values can be used in `JSON_VALUE ... RETURNING`, path arithmetic, and path array subscripts. [#30341](https://github.com/trinodb/trino/issues/30341)

```sql
SELECT JSON_VALUE(JSON('{"price":12.30}'), 'lax $.price' RETURNING decimal(4,2));
SELECT JSON_SERIALIZE(JSON('[1,2]') RETURNING varchar);
SELECT CAST(json_scalar(DATE '2026-10-15') AS date);
```

### Accessing JSON column values (483)

Use dotted field access and subscripts on `json` columns. An accessor can convert a value to a scalar type, and `j.*` returns the top-level members of `j` as one JSON array.

```sql
SELECT j.customer.name, j.items[0].price.decimal(18,2), j.*
FROM orders;
```

### JSON types in constructors and casts (2026-10-trino-release-notes)

`JSON_ARRAY`, `JSON_OBJECT`, and SQL/JSON `PASSING` clauses embed `json` arguments directly without `FORMAT JSON` and preserve numeric arguments as JSON numbers. Casting arrays, maps, or rows to `json` preserves numeric types and decimal scale, and casting a decimal-form JSON number to `varchar` preserves decimal notation. [#30341](https://github.com/trinodb/trino/issues/30341)

### JSON parsing and key uniqueness (2026-10-trino-release-notes)

`json_parse()` and JSON literals preserve object member order and duplicate keys, and `JSON_OBJECT ... WITH UNIQUE KEYS` now accepts `FORMAT JSON` arguments and checks nested objects for duplicate keys. JSON input rejects overflowing exponent-form numbers and unpaired Unicode surrogate escapes, and JSON values can nest arrays and objects up to 1,024 levels. [#30341](https://github.com/trinodb/trino/issues/30341)

### JSON identifier and output compatibility (2026-10-trino-release-notes)

Quote identifiers named `"JSON_SERIALIZE"` and qualify user-defined functions named `json` to distinguish calls from the constructor. SQL/JSON output pads `char` values, casts from decimal-form JSON numbers to numeric types preserve precision, and `json_array_get()` now produces valid JSON when extracting a string. [#30341](https://github.com/trinodb/trino/issues/30341) [#28861](https://github.com/trinodb/trino/issues/28861)

### `JSON_QUERY` quote handling (482)

Remove `OMIT QUOTES` from `JSON_QUERY` calls with `RETURNING json`. Use a character return type if scalar string results need their quotes omitted.

### JSON numeric precision (481)

`json_parse` and `JSON` literals correctly handle numbers with more than 16 significant digits in the decimal portion. The same correction applies to JSON column reads in MongoDB, MySQL, Pinot, PostgreSQL, and SingleStore.

### Lazy SQL/JSON fallback evaluation (481-update-2)

`json_value` and `json_table` evaluate expressions in `ON EMPTY` and `ON ERROR` only when the corresponding fallback is needed. [#28969](https://github.com/trinodb/trino/issues/28969)

### Regular expressions in SQL/JSON paths (482)

Use `like_regex` in SQL/JSON path filters.

```sql
SELECT json_exists('"hello"', 'lax $?(@ like_regex "^he")');
```

### SQL/JSON datetime conversion (483)

Use `datetime()` in a SQL/JSON path to interpret a JSON string as a datetime value.

```sql
SELECT json_value('"2026-07-17"', 'lax $.datetime()' RETURNING date);
```

## Datetime and intervals

### Temporal function input ranges (480)

`localtimestamp(7)` and `localtimestamp(8)` now work, and `localtimestamp(3)` returns corrected results. The value argument to `date_add` can exceed `Integer.MAX_VALUE`.

### `AT LOCAL` (482)

Use `AT LOCAL` to convert a zoned datetime to the session time zone.

```sql
SELECT TIMESTAMP '2026-06-25 12:00:00 UTC' AT LOCAL;
```

### Temporal `OVERLAPS` predicate (483)

Use `OVERLAPS` to test whether two time periods share an instant.

```sql
SELECT (DATE '2026-07-01', DATE '2026-07-18')
       OVERLAPS (DATE '2026-07-17', DATE '2026-07-20');
```

### Qualified intervals (2026-10-trino-release-notes)

Interval types accept explicit leading-field precision and up to 12 fractional-second digits, and datetime subtraction can specify the result's field range and precision. JDBC reads the extended fractional precision and reports the interval's field range and precision. [#6754](https://github.com/trinodb/trino/issues/6754)

```sql
SELECT INTERVAL '1 02:03:04.123456789012' DAY(3) TO SECOND(12);
```

### Interval extraction and arithmetic (2026-10-trino-release-notes)

Extraction requires a field present in the qualifier and returns the full leading field, so `hour(INTERVAL '36' HOUR)` returns `36`. Multiplication and division truncate to the qualifier's field range, and timestamp differences exceeding roughly 292,000 years overflow the day-time interval range. [#6754](https://github.com/trinodb/trino/issues/6754)

### Time zone offsets for time values (2026-10-trino-release-notes)

`AT TIME ZONE` on `time` values rejects interval offsets outside `-14:00` through `+14:00`. The same bounds apply to SPI calls to `DateTimeEncoding.packTimeWithTimeZone` and the `LongTimeWithTimeZone` constructor. [#9288](https://github.com/trinodb/trino/issues/9288)

## Geometry and vectors

### Geometry from KML (469-update-2)

Use `ST_GeomFromKML()` to construct a geometry from KML text.

```sql
SELECT ST_GeomFromKML('<Point><coordinates>-122.4,37.8</coordinates></Point>');
```

### Geometry comparisons (476)

SQL comparison now supports values of type `geometry`.

```sql
SELECT ST_Point(1, 2) = ST_Point(1, 2);
```

### GeoJSON from planar geometry (477)

`to_geojson_geometry` accepts a `Geometry` value directly.

```sql
SELECT to_geojson_geometry(ST_Point(1, 2));
```

### Geometry compatibility (481)

Geometry input now requires OGC-conforming WKT. `ST_Union` returns an empty geometry collection for empty inputs and leaves the line unchanged at the intersection in point-on-line unions.

### Legacy repair of invalid geometries (2026-10-trino-release-notes)

Set `-Dtrino.geospatial.legacy-lenient-overlay=true` to restore repair of topologically invalid inputs in `ST_Intersection`, `ST_Difference`, `ST_SymDifference`, `ST_Union`, `geometry_union`, and `geometry_union_agg`. [#30584](https://github.com/trinodb/trino/issues/30584)

### Geometry coordinate transforms (483)

Use `ST_Transform` and `ST_TransformXY` to transform geometries between coordinate reference systems.

### Three-dimensional geometries (483)

Construct 3D points with the three- and four-argument `ST_Point` overloads, read Z with `ST_Z`, and change dimensionality with `ST_Force2D` or `ST_Force3D`. Serialization, format conversions, and supported geospatial operations preserve SRID and Z coordinates.

```sql
SELECT ST_Z(ST_Point(1.0, 2.0, 3.0));
```

### Extended well-known text (483)

Use `ST_GeomFromEWKT` to parse extended well-known text into a geometry.

### Geometry construction and processing (483)

Create or derive geometries with `ST_PointOnSurface`, `ST_MakePolygon`, `ST_Multi`, `ST_LineMerge`, `ST_VoronoiPolygons`, `ST_MinimumBoundingCircle`, and `ST_OrientedEnvelope`. Use `ST_Normalize` for normalization and `ST_ReducePrecision` to reduce coordinate precision.

### Combining geometries (483)

Use `ST_Collect`, `ST_MakeLine`, or `ST_Polygonize` to combine geometry values. Use `geometry_collect_agg` to collect geometries across rows.

### Bing tile coverage (477)

`geometry_to_bing_tiles` returns tiles that cover the full input geometry in cases that previously omitted tiles.

### Null elements in cosine functions (472)

`cosine_distance` and `cosine_similarity` return corrected results when an input array contains null elements.

### Sparse-vector cosine distance (477)

`cosine_distance` accepts sparse vectors represented by maps from feature names to double values.

```sql
SELECT cosine_distance(
    MAP(ARRAY['a', 'b'], ARRAY[DOUBLE '1', DOUBLE '2']),
    MAP(ARRAY['b', 'c'], ARRAY[DOUBLE '3', DOUBLE '4'])
);
```

## Functions, methods, sketches, and UDFs

### AI functions (471)

Use Trino's AI SQL functions for text tasks on query data. The functions support hosted and self-hosted language-model backends.

### Additional Python libraries for UDFs (471-update-2)

Python user-defined functions can use additional Python libraries in release 471.

### Upper-case SQL UDF variables (470)

SQL user-defined functions can use upper-case variable names without triggering the prior failure.

### Structural defaults in SQL UDFs (482-update-2)

SQL user-defined functions can declare local variables with structural default values such as arrays. [#29533](https://github.com/trinodb/trino/issues/29533)

### Named function arguments (482)

Pass named function parameters with `name => value`, as in `f(amount => 10)` for a function with an `amount` parameter. Java function implementations declare parameter names with `@Name`.

### `OVERLAY` string replacement (482)

Use `OVERLAY` to replace part of a string starting at a specified position.

```sql
SELECT OVERLAY('abcdef' PLACING 'XY' FROM 3 FOR 2);
```

### String methods (482)

Invoke supported string functions as instance methods on `varchar` or `char` values and call static methods through the type name.

```sql
SELECT s.length(), varchar::chr(65) FROM (VALUES 'abc') AS t(s);
```

### `title_case()` (483-update-2)

Use the built-in `title_case()` function to convert a string to title case. [#2942](https://github.com/trinodb/trino/issues/2942)

```sql
SELECT title_case('hello world');
```

### DataSketches functions (480)

SQL queries can use DataSketches functions to work with probabilistic sketches. [Function reference](https://trino.io/docs/current/functions/datasketches.html)

### Theta sketch union parameters (483)

`theta_sketch_union` accepts explicit nominal entries and seed arguments without the query failure in earlier releases.
