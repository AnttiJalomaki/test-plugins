# SQL, Table API, and Models

## SQL type constraints, casts, and values

### Nested row types honor `NOT NULL` (Flink 2.2-migration)

SQL now honors field nullability in nested `ROW` types, including in casts. Update queries that relied on discarded constraints, or set `table.legacy-nested-row-nullability` to `true` to restore the previous behavior.

```sql
SELECT CAST(ROW(1) AS ROW<i INT NOT NULL>);
```

### `TIME` casts respect precision and reject invalid strings (Flink 2.2-migration)

Casts to `TIME(p)` honor precision from 0 to 3. Invalid strings such as `'25:00:00'` now raise a runtime exception when cast to `TIME`.

```sql
SELECT CAST('12:34:56.789' AS TIME(3));
```

### Binary casts honor the target length (Flink 2.2-migration)

Casts between `BINARY(n)` and `VARBINARY(n)` now use the target type's declared length, as in `CAST(binary_col AS VARBINARY(8))`.

### `DOUBLE` can be cast to `BOOLEAN` (Flink 1.20.1)

Flink SQL accepts an explicit `DOUBLE`-to-`BOOLEAN` cast. The 1.20.1 documentation corrects the listed cast support.

```sql
SELECT CAST(CAST(1 AS DOUBLE) AS BOOLEAN);
```

### Semi-structured values with `VARIANT` (Flink 2.1-migration)

`VARIANT` preserves the types of nested arrays, maps with string keys, and scalar values. Use `PARSE_JSON` or `TRY_PARSE_JSON` to convert JSON text in a `VARCHAR` to `VARIANT`. [FLINK-37922](https://issues.apache.org/jira/browse/FLINK-37922)

```sql
SELECT TRY_PARSE_JSON('{"reading":42}');
```

### Structured types in table DDL (Flink 2.1-migration)

Declare user-defined structured column types directly in `CREATE TABLE`. [FLINK-37861](https://issues.apache.org/jira/browse/FLINK-37861)

### `JSON_QUERY` preserves nested JSON in `ARRAY<STRING>` results (Flink 1.20.2)

For an `ARRAY<STRING>` result, `JSON_QUERY` formats nested objects and arrays as JSON within the string elements. [FLINK-35687](https://issues.apache.org/jira/browse/FLINK-35687)

### LocalTime literals serialize to valid SQL (Flink 1.20.2)

Flink correctly renders a `LocalTime` value literal when its Java text representation omits the seconds component. [FLINK-37803](https://issues.apache.org/jira/browse/FLINK-37803)

### Duplicate-key maps are deterministic (Flink 2.0.1)

Flink SQL returns a deterministic result from `MAP` when the same key appears more than once. [FLINK-38286](https://issues.apache.org/jira/browse/FLINK-38286)

### SQL planning with nested nullability (Flink 2.2.1)

Flink fixes a planner failure involving nested nullability that reported a `ClassCastException` when casting `RexCall` to `RexFieldAccess`. [FLINK-38720](https://issues.apache.org/jira/browse/FLINK-38720)

## Sink keys, conflict policies, and reuse

### Sink conflict policy and clause placement

*Flink 2.3-migration.*

Planning fails by default if the query's upsert key differs from the sink's primary key. Select `ON CONFLICT DO NOTHING`, `ON CONFLICT DO ERROR`, or `ON CONFLICT DO DEDUPLICATE` explicitly. [FLINK-38926](https://issues.apache.org/jira/browse/FLINK-38926)

*Flink 2.3.0.*

To materialize and deduplicate updates, put `ON CONFLICT DO DEDUPLICATE` after the query in `INSERT INTO`. `DO ERROR` makes a conflict fail the running job. [FLIP-558](https://cwiki.apache.org/confluence/x/NoTMFw)

```sql
INSERT INTO target_table
SELECT * FROM source
ON CONFLICT DO DEDUPLICATE;
```

### Sink reuse for inserts into identical columns (Flink 2.1-migration)

Within one Flink job, the planner can merge sink nodes for multiple `INSERT INTO` statements that write to identical columns of the same target table. [FLINK-37227](https://issues.apache.org/jira/browse/FLINK-37227)

## Join planning and correctness

### Multi-join state migration and execution

*Flink 2.2-migration.*

`StreamingMultiJoinOperator` changes its state management from upsert keys to unique keys, a breaking change for upgrades of jobs that use the experimental 2.1 operator. [FLINK-38209](https://issues.apache.org/jira/browse/FLINK-38209)

*Flink 2.1-migration.*

Enable the multi-join operator for cascaded streaming `INNER` and `LEFT` joins that share at least one join key. The operator stores the input records without materializing intermediate join results in state. [FLINK-37859](https://issues.apache.org/jira/browse/FLINK-37859)

```sql
SET 'table.optimizer.multi-join.enabled' = 'true';
```

*Flink 2.1.1.*

The planner can now form a multi-join across a wider mix of source types. Multi-join also corrects how it updates join state for changelog rows. [FLINK-38220](https://issues.apache.org/jira/browse/FLINK-38220) [FLINK-38219](https://issues.apache.org/jira/browse/FLINK-38219)

*Flink 2.1.2.*

Multi-join returns correct results for `OR` join predicates when the operator runs at parallelism greater than one. [FLINK-38916](https://issues.apache.org/jira/browse/FLINK-38916)

*Flink 2.1.2.*

Flink fixes `RowData` handling in multi-joins that use the heap state backend. [FLINK-39015](https://issues.apache.org/jira/browse/FLINK-39015)

### Delta joins are enabled by default: eligibility, sources, and caching

*Flink 2.1-migration.*

Flink can plan eligible streaming joins as delta joins, which reduce the amount of state the job needs to retain. [FLINK-37836](https://issues.apache.org/jira/browse/FLINK-37836)

*Flink 2.1.2.*

An otherwise eligible join can be planned as a delta join when its join key includes all columns of at least one source index. The join key may include additional columns. [FLINK-38399](https://issues.apache.org/jira/browse/FLINK-38399)

*Flink 2.2-migration.*

Delta joins now support CDC sources without `DELETE` operations and allow projections and filters after the source. They also support caching lookups. [Delta joins](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/table/tuning/#delta-joins)

*Flink 2.2.0.*

Fluss tables can serve as source tables for Flink delta joins. [Fluss table definitions and example query](https://fluss.apache.org/docs/engine-flink/delta-joins/)

*Flink 2.1.2.*

Flink 2.1.2 fixes a `ClassCastException` that could occur when a delta join used a lookup cache. [FLINK-38586](https://issues.apache.org/jira/browse/FLINK-38586)

### Async lookup joins preserve per-key order (Flink 2.1-migration)

For changelog inputs, an asynchronous lookup join can preserve record order within each planner-derived upsert key while processing different keys concurrently. [FLINK-37874](https://issues.apache.org/jira/browse/FLINK-37874)

### `LEFT JOIN UNNEST` accepts arrays with non-null elements (Flink 2.2.1)

Flink SQL can left join to `UNNEST` when the array's element type is declared `NOT NULL`. [FLINK-33217](https://issues.apache.org/jira/browse/FLINK-33217)

### Joins with custom types and serializers (Flink 2.2.1)

Flink fixes a join operator crash that could occur in jobs using custom types or custom type serializers. [FLINK-39150](https://issues.apache.org/jira/browse/FLINK-39150)

## Materialized Tables and Paimon maintenance

### Materialized Table catalog, schema, query, and refresh deployment

*Flink 2.0.0.*

Paimon is the only supported catalog for Materialized Tables in Flink 2.0. Create the Materialized Table in a Paimon catalog.

*Flink 2.0-migration.*

Materialized Tables support schema and query updates, and their refresh jobs can run on Kubernetes and YARN. Materialized Tables integrate with Paimon storage.

### Explicit Materialized Table schemas and new ALTER operations (Flink 2.3-migration)

Put a column list with optional watermarks and primary keys before the defining `AS` query in `CREATE MATERIALIZED TABLE`. Use `ALTER MATERIALIZED TABLE` to `ADD`, `MODIFY`, or `DROP` metadata and computed columns, or to rename the table. [FLINK-38673](https://issues.apache.org/jira/browse/FLINK-38673)

```sql
ALTER MATERIALIZED TABLE daily_sales RENAME TO daily_sales_v2;
```

### Materialized Table refresh start modes (Flink 2.3-migration)

Use `START_MODE` on `CREATE MATERIALIZED TABLE`, `CREATE OR ALTER MATERIALIZED TABLE`, or `ALTER MATERIALIZED TABLE` to control where refresh processing starts, with `FROM_BEGINNING` as the default. Choose `FROM_NOW` with an optional interval or `FROM_TIMESTAMP(timestamp)` to start later, or choose `RESUME_OR_FROM_BEGINNING`, `RESUME_OR_FROM_NOW`, or `RESUME_OR_FROM_TIMESTAMP` to reuse previous offsets when available and fall back to the selected position otherwise. [FLINK-39301](https://issues.apache.org/jira/browse/FLINK-39301)

### Full reprocessing for Materialized Table plan changes (Flink 2.3.0)

A change to the defining query can require full reprocessing if the optimizer produces an entirely new physical plan. Compatible changes, such as adding a nullable column, can avoid replaying historical data. [FLIP-557](https://cwiki.apache.org/confluence/x/9oPMFw)

### Optional Materialized Table freshness (Flink 2.2-migration)

`FRESHNESS` is optional in both `CREATE MATERIALIZED TABLE` and `CREATE OR ALTER MATERIALIZED TABLE`. Implement `MaterializedTableEnricher` to supply custom defaults such as freshness inferred from upstream tables. [Materialized Tables](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/sql/materialized-table/overview/)

### Materialized Table bucketing and listing (Flink 2.2-migration)

Use `DISTRIBUTED BY` or `DISTRIBUTED INTO` to bucket Materialized Tables and `SHOW MATERIALIZED TABLES;` to list them. [Materialized Tables](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/sql/materialized-table/overview/)

### Paimon maintenance procedures accept named arguments (Flink 2.0.0)

Run Paimon compaction and manage snapshots, branches, and tags with Flink SQL `CALL` procedures. Named arguments let you supply any subset of the optional parameters.

## Process Table Functions and changelog conversion

### Process Table Functions (Flink 2.1.0)

A `ProcessTableFunction<T>` can emit rows from zero or more table inputs and access managed state, event time, timers, and table changelogs. In this example, `@StateHint` declares a managed counter, and `SET_SEMANTIC_TABLE` lets the caller partition the input so each name has its own counter. [Process Table Functions](https://nightlies.apache.org/flink/flink-docs-release-2.1/docs/dev/table/functions/ptfs/)

```java
public static class GreetingWithMemory extends ProcessTableFunction<String> {
    public static class CountState {
        public long counter = 0L;
    }

    public void eval(@StateHint CountState state, @ArgumentHint(SET_SEMANTIC_TABLE) Row input) {
        state.counter++;
        collect("Hello " + input.getFieldAs("name") + ", visit " + state.counter);
    }
}
```

With a `TableEnvironment env`, call the function with `partitionBy(...).process(...)`.

```java
env.fromValues("Bob", "Alice", "Bob")
   .as("name")
   .partitionBy($("name"))
   .process(GreetingWithMemory.class)
   .execute()
   .print();
```

With the function registered as `GreetingWithMemory` and a table named `Names`, pass the partitioned table directly in SQL.

```sql
SELECT * FROM GreetingWithMemory(TABLE Names PARTITION BY name);
```

### Late records and ordered inputs for Process Table Functions (Flink 2.3-migration)

Process Table Functions can handle late records that were previously dropped. Add `ORDER BY` to a partitioned table argument to deliver rows in temporal order within each partition. [FLINK-39254](https://issues.apache.org/jira/browse/FLINK-39254)

```sql
SELECT * FROM MyPtf(input => TABLE t PARTITION BY k ORDER BY ts);
```

### Process Table Function state features (Flink 2.3.0)

The state-access improvements and broadcast state proposed for Process Table Functions in FLIP-565 are planned for a later release. [FLIP-565](https://cwiki.apache.org/confluence/x/qIo8G)

### SQL conversion between dynamic tables and append-only changelogs (Flink 2.3-migration)

`FROM_CHANGELOG` converts append-only rows carrying an operation column into a dynamic table, with `op_mapping` for custom CDC operation codes. `TO_CHANGELOG` converts a dynamic table, including an upsert or retract stream, into append-only change records for sinks and audit pipelines. [FLINK-39258](https://issues.apache.org/jira/browse/FLINK-39258)

The 2.3 release covers basic conversions. `PARTITION BY`, `invalid_op_handling`, and `produces_full_deletes` are planned for later releases. [FLIP-564](https://cwiki.apache.org/confluence/display/FLINK/FLIP-564%3A+Support+FROM_CHANGELOG+and+TO_CHANGELOG+built-in+PTFs)

## Model definition, inference, and vector search

### Model DDLs in the Table API (Flink 2.1-migration)

Java and Python Table API programs can define and manage catalog models programmatically. [FLINK-37548](https://issues.apache.org/jira/browse/FLINK-37548)

### Streaming model inference with `ML_PREDICT` (Flink 2.1-migration)

Use the `ML_PREDICT` table-valued function to apply a declared model to a stream in a SQL query. Flink supports both built-in and custom model providers. [Model inference](https://nightlies.apache.org/flink/flink-docs-release-2.1/docs/sql/reference/queries/model-inference/)

### Model inference in the Table API

*Flink 2.2-migration.*

Table API pipelines can now apply machine learning models directly to their input tables. [Table API model inference](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/dev/table/tableapi/#model-inference)

*Flink 2.2.0.*

Resolve a catalog model with `fromModel(...)` and select the input columns with `ColumnList.of(...)`. Pass `"async" = "true"` in the options map to request asynchronous prediction. [FLINK-38104](https://issues.apache.org/jira/browse/FLINK-38104)

```java
Table predictions = tEnv.fromModel("my_model")
    .predict(inputTable, ColumnList.of("text"), Map.of("async", "true"));
```

### Streaming vector similarity search and arguments

*Flink 2.2-migration.*

Use `VECTOR_SEARCH` in Flink SQL to run vector similarity searches on streaming inputs and retrieve matching context as records arrive. [Vector search](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/sql/reference/queries/vector-search/)

*Flink 2.2.0.*

Use a lateral call to pass the vector from each input row, with `DESCRIPTOR` selecting the indexed column and `TOP_K` setting the result limit per search. For a constant query vector, call `VECTOR_SEARCH` directly in `FROM` and pass an array to `COLUMN_TO_QUERY`. [FLINK-38422](https://issues.apache.org/jira/browse/FLINK-38422)

```sql
SELECT *
FROM input_table, LATERAL VECTOR_SEARCH(
  SEARCH_TABLE => TABLE vector_table,
  COLUMN_TO_QUERY => input_table.vector_column,
  COLUMN_TO_SEARCH => DESCRIPTOR(index_column),
  TOP_K => 10,
  CONFIG => MAP['async', 'true', 'timeout', '100s']
);
```

## Functions, compiled plans, and catalog explanation

### `CREATE FUNCTION` accepts `USING ARTIFACT` (Flink 2.3-migration)

`CREATE FUNCTION` can reference JARs with `USING ARTIFACT`, and a single `USING` clause can mix `JAR` and `ARTIFACT` references. [FLINK-39081](https://issues.apache.org/jira/browse/FLINK-39081)

```sql
CREATE FUNCTION my_func AS 'com.example.MyUdf'
  USING ARTIFACT 's3://bucket/path/my-udf.jar';
```

### Table functions can be called directly in `FROM` (Flink 2.0.0)

The outer `TABLE(...)` wrapper is optional for table function calls. A windowing table function still takes a `TABLE` argument for its input relation. Given a `bids` table with a `bidtime` time attribute, the query can use this form.

```sql
SELECT *
FROM TUMBLE(TABLE bids, DESCRIPTOR(bidtime), INTERVAL '5' MINUTE);
```

### Binary Smile serialization for compiled plans (Flink 2.1-migration)

JSON remains the default. Call `CompiledPlan.asSmileBytes()` to serialize in Smile format and `PlanReference.fromSmileBytes(...)` to reference the resulting bytes. [FLINK-37341](https://issues.apache.org/jira/browse/FLINK-37341)

```java
PlanReference reference = PlanReference.fromSmileBytes(compiledPlan.asSmileBytes());
```

### Compiled plans load asynchronous scalar functions (Flink 1.20.2)

A `CompiledPlan` can load UDFs implemented as `AsyncScalarFunction`. [FLINK-37820](https://issues.apache.org/jira/browse/FLINK-37820)

### Compiled plans load process table functions (Flink 2.2.1)

A `CompiledPlan` can load UDFs implemented as `ProcessTableFunction`. [FLINK-38957](https://issues.apache.org/jira/browse/FLINK-38957)

### Compiled plans preserve sink option hints (Flink 2.0.1)

A compiled SQL plan retains sink option hints so they still apply when the plan is executed. [FLINK-37856](https://issues.apache.org/jira/browse/FLINK-37856)

### SQL explanation works with custom catalogs (Flink 2.0.1)

`explainSql(...)` works with `Catalog` implementations outside the `AbstractCatalog` class hierarchy. [FLINK-38030](https://issues.apache.org/jira/browse/FLINK-38030)

### SQL hints survive source reuse (Flink 1.20.4)

Flink preserves SQL hints when it combines multiple `SELECT` queries into a single source. [FLINK-37971](https://issues.apache.org/jira/browse/FLINK-37971)

### Invalid function calls in `SELECT` report validation errors (Flink 1.20.4)

Flink fixes a stack overflow during validation of queries that call a function incorrectly in `SELECT`. [FLINK-38750](https://issues.apache.org/jira/browse/FLINK-38750)

### Table programs using `JSON_OBJECT` compile (Flink 1.20.4)

Flink can compile Table programs that use `JSON_OBJECT`. [FLINK-39355](https://issues.apache.org/jira/browse/FLINK-39355)

### Table planner with a user-provided Scala library (Flink 2.2.1)

Flink fixes a failure when the table planner runs with a user-provided Scala library. [FLINK-39547](https://issues.apache.org/jira/browse/FLINK-39547)

## Queries, views, windows, and aggregations

### SQL escape strings and window filters (Flink 2.0-migration)

Flink SQL accepts C-style escape strings and supports `QUALIFY` to filter window-function results directly, including Top-N and deduplication. [SQL string syntax](https://nightlies.apache.org/flink/flink-docs-release-2.0/docs/sql/reference/queries/overview/#syntax)

```sql
SELECT n
FROM (VALUES (1), (2)) AS t(n)
QUALIFY ROW_NUMBER() OVER (ORDER BY n DESC) = 1;
```

### `CREATE TABLE AS` accepts a query with `LIMIT` (Flink 1.20.1)

Flink can create and populate a table from a `SELECT` with `LIMIT` in a `CREATE TABLE AS` statement.

### Views preserve time attributes (Flink 1.20.1)

A view retains the time attributes of its defining query, and queries can select those attributes from the view.

### `STATE_TTL` works with watermark assignment (Flink 1.20.1)

Flink honors the `STATE_TTL` hint in the presence of a watermark assigner.

### Restoring queries with `LAG` from Flink 1.18 (Flink 1.20.1)

Flink 1.20.1 fixes a state restoration failure when upgrading from Flink 1.18 with a query that uses `LAG`.

### COUNT(*) honors FILTER (Flink 1.20.2)

In Flink SQL, `COUNT(*) FILTER (WHERE ...)` counts only the rows that pass the filter. [FLINK-30687](https://issues.apache.org/jira/browse/FLINK-30687)

### Unbounded `RANGE` windows with non-time ordering (Flink 2.1.1)

Flink fixes a `NullPointerException` that could occur when evaluating an unbounded-preceding `RANGE` window with a non-time sort key. [FLINK-38020](https://issues.apache.org/jira/browse/FLINK-38020)

### Filtered standard deviation and variance return correct results (Flink 2.1.1)

Standard deviation and variance aggregates now compute their results over the rows selected by `FILTER (WHERE ...)`. [FLINK-38400](https://issues.apache.org/jira/browse/FLINK-38400)

### Rowtime in streaming `OVER` aggregations (Flink 2.0.2)

Flink fixes a planning failure in streaming `OVER` aggregations that reported a mismatch between `TIMESTAMP(3)` and `TIMESTAMP(3) ROWTIME`. [FLINK-38624](https://issues.apache.org/jira/browse/FLINK-38624)

### Restoring SQL jobs with `CURRENT_TIMESTAMP` (Flink 2.0.2)

Flink fixes a `CodeGenException` that could prevent restoring a SQL job that uses `CURRENT_TIMESTAMP`. [FLINK-38938](https://issues.apache.org/jira/browse/FLINK-38938)

### SQL `LIKE` pattern matching (Flink 2.0.2)

Flink fixes matching for affected `LIKE` patterns, including cases involving default escape characters. [FLINK-39360](https://issues.apache.org/jira/browse/FLINK-39360) [FLINK-39424](https://issues.apache.org/jira/browse/FLINK-39424)

### Views with window table functions and `ORDER BY` (Flink 2.2.1)

Flink generates valid view SQL when the definition combines a window table-valued function with `ORDER BY`. Previously the generated SQL could contain duplicate `ORDER BY` clauses. [FLINK-38950](https://issues.apache.org/jira/browse/FLINK-38950)

### Queries against views with `MATCH_RECOGNIZE` (Flink 2.2.1)

Flink can select from a view defined with `MATCH_RECOGNIZE` in cases that previously raised `SqlParserException`. [FLINK-39293](https://issues.apache.org/jira/browse/FLINK-39293)

### Correlated `EXISTS` with aggregate `HAVING` (Flink 1.20.5)

Flink 1.20.5 fixes incorrect SQL plans for correlated `EXISTS` subqueries whose `HAVING` clause filters on aggregate results. [FLINK-39720](https://issues.apache.org/jira/browse/FLINK-39720)

### Mini-batch group aggregation preserves input records (Flink 2.1.3)

Flink fixes a case where mini-batch group aggregation could silently drop input records. [FLINK-35661](https://issues.apache.org/jira/browse/FLINK-35661)

### `limit()` without ordering generates valid SQL (Flink 2.1.3)

Flink generates valid SQL for `limit()` calls that have no explicit sort order. [FLINK-39897](https://issues.apache.org/jira/browse/FLINK-39897)

## Flink Agents models, prompts, and vector stores

### Vector stores accept precomputed embeddings and unified filters (Flink Agents 0.3.0)

The `embedding_model` argument is optional. If you omit it, pass precomputed embeddings, and use the unified `filters` DSL to filter queries.

### Model and vector store integrations (Flink Agents 0.3.0)

Bedrock supports chat and embeddings, and chat integrations now include Azure and the Responses API. New vector-store integrations include managed OpenSearch, S3 Vectors, Milvus, and Mem0. [Integration list](https://flink.apache.org/2026/06/19/apache-flink-agents-0.3.0-release-announcement/#expanded-ecosystem-integrations)

### Prompt substitution preserves replacement values (Flink Agents 0.3.1)

Placeholder-like text inside a replacement value remains literal. The rendered prompt is independent of the order of substitutions. [#907](https://github.com/apache/flink-agents/issues/907)

### Tool-use responses can omit text (Flink Agents 0.3.1)

The chat integration accepts `tool_use` responses that contain no text block. [Affected integration](https://github.com/apache/flink-agents/issues/914)
