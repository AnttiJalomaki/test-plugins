# SQL, Schema, and Optimizer

## Identifiers and schema operations

### Stored-program label restriction

Attribution: `9.2-9.3`.

In 9.2, quote `BINLOG` with backticks or rename it if it is used as a stored-program label.

### SETS as an identifier

Attribution: `9.7.0`.

`SETS` can now be used as an unquoted identifier, for example `CREATE TABLE sets (id INT);`.

### SQL keyword classifications

Attribution: `9.7.2`.

`CUBE`, `EXTERNAL`, `QUALIFY`, and `TABLESAMPLE` are reserved keywords, so quote them when using them as identifiers. `MANUAL` and `PARALLEL` are nonreserved keywords.

```sql
CREATE TABLE `qualify` (id INT);
```

### Primary key equivalents for table DDL

Attribution: `9.7.0`.

A `UNIQUE` key whose columns are all `NOT NULL` counts as a primary key equivalent for `CREATE TABLE` and `ALTER TABLE`. It satisfies `sql_require_primary_key=ON` at creation and suppresses generated invisible primary keys when `sql_generate_invisible_primary_key=ON`.

```sql
CREATE TABLE inventory (sku BIGINT NOT NULL UNIQUE) ENGINE=InnoDB;
```

### Dropping a database with a missing directory

Attribution: `9.7.0`.

`DROP DATABASE` can now remove a database even when its directory is missing from the filesystem.

### Partition exchange validation

Attribution: `2026-10-mysql-release-notes`.

`ALTER TABLE ... EXCHANGE PARTITION` enforces destination `CHECK` constraints in both directions and rejects mismatched generated-column expressions. `WITHOUT VALIDATION` skips partition-bound checks only.

## Expression types, collations, and input validation

### Collation resolution for `IFNULL()`

Attribution: `9.4-9.6`.

In 9.4, collation derivation `NONE` has the weakest coercibility, so in `LIKE` the other operand supplies the comparison collation when `IFNULL()` produces `NONE`. Collation aggregation considers only the collations tied at the strongest derivation.

### YEAR preservation in NULLIF

Attribution: `9.7.2`.

`NULLIF()` now preserves the `YEAR` type of its first argument when that argument is a `YEAR` expression. Aggregates over the result can consequently return `DECIMAL` where they previously returned `DOUBLE`.

### Collation of temporal function results

Attribution: `9.7.2`.

Temporal results from `GREATEST()`, `LEAST()`, and `COALESCE()` now report binary collation through both `COLLATION()` and the client protocol.

### Temporal input validation

Attribution: `9.4-9.6`.

In 9.5, invalid temporal values sent over the binary protocol raise an error even in non-strict SQL modes. In 9.6, negative years in datetime input consistently raise errors.

### DATE assignment to integer columns

Attribution: `9.7.0`.

Assigning a single `DATE` value or column to a `BIGINT` stores its numeric date, such as `20260421` for `DATE '2026-04-21'`.

### GeoJSON coordinate reference systems

Attribution: `9.4-9.6`.

In 9.5, implicit geometry-to-JSON conversions include a `crs` member with the CRS URN. `ST_AsGeoJSON()` with option `2` or `4` always emits a CRS URN.

## Window and grouping expressions

### Window expression outer references

Attribution: `9.2-9.3`.

In 9.2, window `PARTITION BY` and `ORDER BY` expressions reject references to outer query blocks.

### Window RANGE restrictions

Attribution: `9.4-9.6`.

9.4 rejects nondeterministic `ORDER BY` expressions such as `RAND()` in `RANGE` window frames. It also errors if computing a frame bound for `RANGE BETWEEN CURRENT ROW AND n FOLLOWING` would underflow an unsigned value.

### GROUPING without ROLLUP

Attribution: `9.4-9.6`.

9.6 allows `GROUPING()` in queries without `ROLLUP`, for example `SELECT dept, GROUPING(dept) FROM employees GROUP BY dept;`.

## Optimizer controls and evaluation

### Quantified subquery rewrites

Attribution: `9.2-9.3`.

In 9.3, `SET SESSION optimizer_switch = 'subquery_to_derived=on';` allows rewriting quantified subqueries in both `SELECT` and `WHERE`. In addition to `= ANY` and `<> ALL`, it covers `<`, `<=`, `>`, and `>=` with either quantifier.

### Hypergraph Optimizer in Community Edition

Attribution: `9.7.0`.

Community Edition can now enable the Hypergraph Optimizer through `optimizer_switch`. In addition to the session setting below, use `SET GLOBAL`, `SET PERSIST`, the startup option `--optimizer-switch='hypergraph_optimizer=on'`, or the statement hint `/*+ SET_VAR(optimizer_switch='hypergraph_optimizer=on') */`.

```sql
SET SESSION optimizer_switch = 'hypergraph_optimizer=on';
```

### Hypergraph ORDER BY evaluation

Attribution: `9.7.2`.

The Hypergraph Optimizer now evaluates affected `ORDER BY` expressions that call side-effecting stored functions or nondeterministic functions such as `RAND()` once per row before sorting. The change applies to queries optimized for the primary engine, except top-level `UPDATE` and `DELETE`.

### Exact optimizer flag values

Attribution: `2026-10-mysql-release-notes`.

Use complete flag values, as in `SET SESSION optimizer_trace = 'enabled=on';`. Abbreviations such as `o` or `of` now raise `ER_WRONG_VALUE_FOR_VAR` for `optimizer_trace` and `optimizer_switch`, leaving the previous setting in effect.

### Resource group hints in prepared statements

Attribution: `2026-10-mysql-release-notes`.

On Linux, a `RESOURCE_GROUP` hint in a prepared statement applies on each `EXECUTE` and is scoped to that execution.

## Plans and optimizer traces

### EXPLAIN defaults

Attribution: `9.4-9.6`.

In 9.5, `EXPLAIN` defaults to `TREE` and `EXPLAIN FORMAT=JSON` defaults to version 2. Consumers of the older formats can request `EXPLAIN FORMAT=TRADITIONAL` or set `SET SESSION explain_json_format_version = 1;` before requesting JSON.

### JSON EXPLAIN v2 structure

Attribution: `9.2-9.3`.

After `SET SESSION explain_json_format_version = 2;`, 9.2 `EXPLAIN FORMAT=JSON` reports schema version `2.0` and puts only query attributes at the root. Index lookups expose `lookup_references`, the counterpart to v1's `ref`.

### Partitions in iterator-based EXPLAIN

Attribution: `2026-10-mysql-release-notes`.

For supported InnoDB and NDB base-table accesses, TREE and supported `EXPLAIN ANALYZE` plans show partition names in operation text, and JSON v2 exposes a `partitions` array. The list is the plan-time candidate read set after explicit `PARTITION(...)` restrictions and optimizer pruning.

### Transformed queries in TREE EXPLAIN

Attribution: `2026-10-mysql-release-notes`.

Run `SHOW WARNINGS;` after `EXPLAIN FORMAT=TREE` to see the rewritten query in Note 1003, including for `INSERT` and `REPLACE` with `VALUES`.

### Access path fields in JSON EXPLAIN

Attribution: `2026-10-mysql-release-notes`.

JSON v2 reports `access_type` for `WEEDOUT` access paths. JSON EXPLAIN also collects `used_key_parts` from child scans of index-merge, row-ID intersection, and row-ID union paths.

### Index ordering decisions in optimizer trace

Attribution: `2026-10-mysql-release-notes`.

The `test_if_cheaper_ordering` object shows how the optimizer evaluated candidate indexes for `ORDER BY` and `GROUP BY`, including per-index values such as `is_covering`, `select_limit`, `index_scan_cost`, `rows`, `chosen`, and the rejection cause.
