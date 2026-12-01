# Cypher and Query Behavior

## Language selection and query composition

### Database language defaults

**2025.06:** Cypher 5 is the default for existing and new databases in 2025.06. Set the language per database with `CREATE DATABASE` or `ALTER DATABASE`, change the fallback for new databases with `db.query.default_language`, or select a version for an individual query with a prefix such as `CYPHER 25 RETURN 1`.

Starting in 2026.02, the distributed `neo4j.conf` explicitly sets `db.query.default_language=CYPHER_25`. Newly created databases default to Cypher 25 in deployments that use this configuration.

### Sequential queries with `NEXT` (2025.06)

In Cypher 25, `NEXT` passes the rows returned by one query to the following query, as in `UNWIND [1, 2] AS n RETURN n NEXT RETURN n * 2 AS doubled`.

### Reads after writes (2025.06)

Cypher 25 makes the intervening `WITH` optional when a read follows a write. For example, `CREATE (:Example) MATCH (n:Example) RETURN n` can run as one query.

### Explicit duplicate preservation (2025.06)

Cypher 25 accepts `WITH ALL` and `RETURN ALL` to explicitly preserve duplicates. For example, `UNWIND [1, 1] AS n WITH ALL n RETURN ALL n` returns both rows.

### Return-item order in unions (2025.06)

Branches of `UNION` and `UNION ALL` can return the same column names in different orders in Cypher 25. For example, `RETURN 1 AS a, 2 AS b UNION ALL RETURN 3 AS b, 4 AS a` is supported.

### Braces around queries (2025.06)

Cypher 25 accepts braces around top-level queries and branches of a composite query, as in `{ RETURN 1 AS n } UNION ALL { RETURN 2 AS n }`.

### GQL label predicates (2026.04.0)

Cypher 25 accepts `IS LABELED` and `IS NOT LABELED` as GQL spellings of the existing label tests.

```cypher
CYPHER 25 MATCH (n) WHERE n IS LABELED Person AND n IS NOT LABELED Employee RETURN n
```

### GQL `FOR` clause (2026.04.0)

Cypher 25 supports `FOR` as the GQL equivalent of `UNWIND` for expanding a list into rows.

```cypher
CYPHER 25 FOR item IN [1, 2, 3] RETURN item
```

### Composable Cypher commands (2026.05.0)

Cypher 25 can combine `SHOW INDEXES`, `SHOW CONSTRAINTS`, `SHOW CURRENT GRAPH TYPE`, `SHOW FUNCTIONS`, `SHOW PROCEDURES`, `SHOW SETTINGS`, `SHOW TRANSACTIONS`, `SHOW DATABASES`, and `TERMINATE TRANSACTIONS` with each other and with other Cypher clauses.

```cypher
CYPHER 25
SHOW INDEXES YIELD name AS indexName, owningConstraint
SHOW CONSTRAINTS YIELD name AS constraintName
WITH indexName, owningConstraint, constraintName
WHERE owningConstraint = constraintName
RETURN indexName, constraintName
```

### Filtering system procedure results (2026.07.0)

In Cypher 25, a procedure call on the `system` database can filter its yielded rows with `WHERE`.

```cypher
CYPHER 25 CALL dbms.components() YIELD name, edition WHERE edition = 'enterprise'
```

## Aggregations and projection subclauses

### Imported variables in subquery aggregations (2025.06)

Cypher 25 treats imported variables as constants in aggregations inside `COLLECT`, `COUNT`, and `EXISTS` subquery expressions. An imported variable alone no longer creates a grouping key, so an otherwise ungrouped aggregation can return a row even when the subquery matches zero rows.

### Explicit aggregation grouping (2026.07.0)

In Cypher 25, add `GROUP BY` to `WITH` or `RETURN` to specify the grouping keys for an aggregation.

```cypher
CYPHER 25
UNWIND [1, 1, 2] AS n
RETURN n, count(*) AS occurrences GROUP BY n
```

### References to projected expressions (2026.07.0)

In Cypher 25, using different expression text to refer to a computed `WITH` or `RETURN` projection in a subclause such as `ORDER BY` is deprecated. Repeat the projected expression exactly or use its alias.

```cypher
CYPHER 25
MATCH (a:Item)
RETURN a.p + 0 AS calculation, count(*) AS c ORDER BY calculation
```

### Ambiguous aliases in projection subclauses (2026.07.0)

In Cypher 25, a reference in a `WITH` or `RETURN` subclause is deprecated when it could refer to either an incoming variable or a projection alias. Use a distinct alias for the new value.

```cypher
CYPHER 25
MATCH (a:Item)-[:LINK]->(b:Item)
RETURN a.p AS originalP, {p: b.p} AS new_a, count(*) AS c ORDER BY new_a.p
```

### Standard deviation of empty input (2026.05.0)

`stDev()` now returns `null` for empty input.

## Paths, properties, strings, and identifiers

### Parameters in path selectors (2025.06)

In Cypher 25, `SHORTEST` and `ANY` accept a parameter for the path count. With `k` bound to an integer, use `MATCH p = SHORTEST $k (a)-[:LINK]->+(b) RETURN p`.

### Acyclic path selection (2026.05.0)

Cypher 25 now accepts `ACYCLIC` with the `ANY` and `SHORTEST` path selectors. Each selected path visits any given node at most once.

```cypher
CYPHER 25 MATCH p = SHORTEST 1 ACYCLIC (a:A)-[:LINK]->+(b:B) RETURN p
```

### Copying properties with `SET` (2025.06)

In Cypher 25, convert the source node or relationship to a map when copying properties. For example, `SET target = properties(source)` replaces the target’s properties with the source’s properties.

### Limit string replacements (2025.06)

Cypher 25 adds an optional fourth argument to `replace()` that caps how many occurrences are replaced. For example, `RETURN replace('aaa', 'a', 'b', 2)` returns `'bba'`.

### Native string functions (2026.05.0)

Cypher 25 adds `string.indexOf`, `string.join`, and `string.regexReplace`. The corresponding `apoc.text.*` functions are deprecated.

```cypher
CYPHER 25 RETURN string.indexOf('neo4j', '4j'),
                 string.join(['a', 'b'], ','),
                 string.regexReplace('id42', '[0-9]+', 'X')
```

### Cardinality of maps, lists, and paths (2026.07.0)

Cypher 25 adds `cardinality()`. It counts keys in a map, elements in a list, and nodes plus relationships in a path.

```cypher
CYPHER 25 RETURN cardinality({a: 1, b: 2}) AS keyCount, cardinality([1, 1, 2]) AS elementCount
```

### Identifier characters (2025.06)

Cypher 25 treats U+0085 (NEXT LINE) as whitespace and rejects it in identifiers. It also rejects the identifier characters previously marked deprecated.

## Concurrency, runtime behavior, and plans

### Disjoint concurrent transactions (2026.06.0)

Use `DISJOINT BY` with `CALL { … } IN CONCURRENT TRANSACTIONS` in Cypher 25 to identify writes that may contend for the same locks. The scheduler uses this information to keep conflicting batches from running concurrently.

### Parallel runtime repeat heuristic (2026.05.0)

The parallel runtime now defaults `parallelRepeatHeuristic` to `disabled`. Set it to `enabled` on an individual query to restore the prior preference for the Repeat operator on variable-length patterns with a single input row.

```cypher
CYPHER parallelRepeatHeuristic=enabled
MATCH (a:A {prop: 123}) ((n)-[r:R]->(m))+ (b)
RETURN a, b
```

### Distinct counts in the pipelined runtime (5.26.26)

Version 5.26.26 fixes cases where the pipelined runtime returned too high a count for `count(DISTINCT ...)`.

### Ordered OR EXISTS results (2026.06.0)

The pipelined runtime now preserves qualifying rows for `OR EXISTS` predicates whose subquery contains `ORDER BY`.

### Undirected relationship scan results (2026.06.0)

Undirected scans of multiple relationship types now include sibling relationships that the record-format scan could omit.

### Point-release reporting in query plans (2026.04.0)

In both Cypher versions, `EXPLAIN` and `PROFILE` now consistently report the DBMS version down to the point release.
