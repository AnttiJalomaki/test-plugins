# Upgrade and Correctness

Load the sections relevant to the task. Batch attributions identify when each change applies; related migrations keep their earlier and later behavior together.

## Upgrade review

### Breaking-change markers in release notes (release-index)

Starting with Trino 432, release notes flag potentially breaking changes with ⚠️. During upgrades, review flagged configuration removals or renames that can prevent startup, defaults that can significantly change behavior, changes to external system requirements such as supported connector data source versions, incompatible SPI changes that may require plugin updates, and other changes that require deployment attention. [Release notes](https://trino.io/docs/current/release.html#breaking-changes)

## Runtime, packaging, and deployment

### Java 11 required for clients (470)

Run the JDBC driver and CLI on Java 11 or later.

### Server JDK requirements and container JDKs

**473-474 — JDK 24 in the Docker image.**

The release 474 Docker image runs Trino on JDK 24.

**476 — JDK 24 required for the server.**

Run the Trino server on JDK 24 when upgrading to release 476.

**478 — JDK 25 in the Docker image.**

The release 478 Docker image runs Trino on JDK 25.0.0, build 36.

**479 — JDK 25 requirement.**

Use JDK 25 to build Trino and run the server.

**479-update-2 — Docker image JDK patch level.**

The release 479 Docker image bundles JDK 25.0.1. [#27117](https://github.com/trinodb/trino/issues/27117)

### Server RPM removal (471)

The server RPM package was removed. Use the server tarball or container image, or build an RPM using the packaging repository. [trino-packages](https://github.com/trinodb/trino-packages)

### Example HTTP connector removed from distribution (476)

The server tarball and Docker image have dropped the example HTTP connector.

### HTTP server event listener packaging (477)

Deploy the HTTP server event listener plugin separately if your configuration uses it. The server binary distribution and Docker image omit it.

### Catalog deployment (477)

Deploy each catalog on every node. The server now enforces this requirement.

### JVM option for BigQuery and Snowflake (476)

When running the BigQuery or Snowflake connector, add this option to the server's JVM configuration.

```text
--sun-misc-unsafe-memory-access=allow
```

### Ignite JVM access (483)

Add `--add-opens=java.base/java.util=ALL-UNNAMED` to the server JVM options when using the Ignite connector.

### Container upgrade (2026-10-trino-release-notes)

The Docker image switches to a hardened core runtime without `grep`, `dnf`, or `useradd`, and the `ppc64le` image is removed. With the removal of `run-trino`, set `node.id=${ENV:HOSTNAME}` in custom `node.properties` files to derive the node ID from the container hostname. [#30397](https://github.com/trinodb/trino/issues/30397) [#30422](https://github.com/trinodb/trino/issues/30422)

## Server configuration removals and renames

### Hash generation settings removed (470)

Remove `optimizer.optimize-hash-generation` from server configuration and stop setting the `optimize_hash_generation` session property.

### HTTP client property prefixes (472)

In server configuration, replace the HTTP client property prefixes `workerInfo` and `memoryManager` with `worker-info` and `memory-manager`, respectively.

### Task CPU timer configuration removed (479)

Remove `task.statistics-cpu-timer-enabled` from the server configuration before upgrading.

### Streaming operator preference removed (479)

Remove the `prefer_streaming_operators` session property from queries and client configuration.

### Dynamic-filter settings removed (480)

Remove `enable-large-dynamic-filters` and the `dynamic-filtering.small*` and `dynamic-filtering.large-broadcast*` configuration properties. Remove `enable_large_dynamic_filters` from session settings.

### OAuth groups setting removed (480)

Remove `deprecated.http-server.authentication.oauth2.groups-field` from the server configuration.

## Aggregation, joins, and memory correctness

### Large-group result corruption and its fix

**473 — Incorrect results in release 473.**

Avoid release 473. Queries using `GROUP BY` or `DISTINCT` can return incorrect results when they contain more than 33 million unique groups.

**473-474 — Large-group aggregation correctness.**

Release 474 fixes the `GROUP BY` and `DISTINCT` result corruption reported for release 473.

### Spurious local memory limit failures and their fix

**473-474 — Release 474 memory tracking.**

A memory-tracking bug in release 474 can cause spurious `EXCEEDED_LOCAL_MEMORY_LIMIT` query failures.

**475 — Release 474 memory tracking fix.**

Release 475 fixes the memory accounting error that could cause spurious `EXCEEDED_LOCAL_MEMORY_LIMIT` failures in 474.

### Window functions with `DISTINCT` (475)

Release 475 fixes incorrect results for queries that combine window functions with `DISTINCT`.

### Correctness with spilling (477)

Release 477 fixes incorrect `GROUP BY` results when spilling is enabled and cleans up spill files from grouping queries.

### Spatial join correctness (477)

Release 477 corrects results for joins that use `ST_Contains`, `ST_Intersects`, or `ST_Distance` in the join condition.

### Ordered aggregations in grouped queries (477-update-2)

Release 477 fixes a worker crash caused by JVM heap exhaustion during `GROUP BY` queries with an `ORDER BY` clause inside an aggregate function. [#26276](https://github.com/trinodb/trino/issues/26276)

### Memory accounting for arrays of rows (477-update-2)

Release 477 corrects overreported memory usage when aggregations process `ROW` values nested inside an `ARRAY`. [#26405](https://github.com/trinodb/trino/issues/26405)

### Query results with the `ROW` type (478-update-2)

Release 478 fixes a case where queries using the `ROW` type could return incorrect results. [#26806](https://github.com/trinodb/trino/issues/26806)

### `FIRST` in row pattern recognition (478-update-2)

Release 478 fixes incorrect results when row pattern recognition uses the logical navigation function `FIRST`. [#26981](https://github.com/trinodb/trino/issues/26981)

### `IS NOT DISTINCT FROM` query results (479)

Release 479 corrects query results involving `IS NOT DISTINCT FROM` in Delta Lake, Iceberg, MySQL, and PostgreSQL.

### `number` comparisons beyond supported precision (482-update-2)

Release 482 corrects `=`, `DISTINCT`, and `GROUP BY` results for `number` values whose magnitude exceeds the supported precision. [#29962](https://github.com/trinodb/trino/issues/29962)

### Short decimal casts to `double` (482-update-2)

Release 482 corrects results when casting `decimal` values with precision below 19 to `double`. [#29831](https://github.com/trinodb/trino/issues/29831)

### Floating-point rounding underflow (482-update-2)

Release 482 fixes a case where `round()` returned `NaN` for `double` and `real` inputs when the requested number of decimal places caused underflow. [#29808](https://github.com/trinodb/trino/issues/29808)

### Rows with more than 64 fields (482-update-2)

Release 482 corrects ordering, grouping, and aggregation of `row` values with more than 64 fields. [#30013](https://github.com/trinodb/trino/issues/30013)

### `NOT BETWEEN` on cast expressions (483-update-2)

Release 483 corrects results when `NOT BETWEEN` compares a cast expression with literal bounds. [#30073](https://github.com/trinodb/trino/issues/30073)

### Date comparisons on nondeterministic expressions (483-update-2)

Release 483 corrects comparisons such as `CAST(f() AS date) = DATE '2020-01-01'` when `f()` is nondeterministic. [#30286](https://github.com/trinodb/trino/issues/30286)

### Right and full outer joins (483-update-2)

Release 483 corrects query results and fixes `MERGE` failures involving `RIGHT OUTER JOIN` or `FULL OUTER JOIN`. [#30278](https://github.com/trinodb/trino/issues/30278)

## Planning, execution, and shutdown fixes

### Wide SELECT lists (472)

Queries with many expressions in the `SELECT` list can run in cases that previously failed.

### Adaptive planning query failures (475-update-2)

Release 475 fixes intermittent query failures when adaptive planning is enabled. [#25411](https://github.com/trinodb/trino/issues/25411)

### Graceful shutdown restored (476)

Graceful shutdown works again after the regression introduced in release 474.

### Fault-tolerant execution with runtime adaptive partitioning (476-update-2)

Release 476 fixes a query failure that could occur when `fault_tolerant_execution_runtime_adaptive_partitioning_enabled` was set to `true`. [#25870](https://github.com/trinodb/trino/issues/25870)

### Casts involving `row` types (476-update-2)

Release 476 fixes a failure affecting some queries that use casts involving `row` types. [#25864](https://github.com/trinodb/trino/issues/25864)

### Client spooling and memory failures (477-update-2)

Release 477 fixes an out-of-memory failure that could occur when the client spooling protocol was enabled. [#25999](https://github.com/trinodb/trino/issues/25999)

### `UNION` with a provably empty branch (479-update-2)

A `UNION` can now run when the planner determines that one branch produces zero rows. [#21506](https://github.com/trinodb/trino/issues/21506)

### Bounded `varchar` casts (480-update-2)

Release 480 corrects casts from `json`, `time`, `boolean`, and `interval` to `varchar(n)` when the result exceeds the target width. Review results produced on older releases if those casts could exceed `n` characters. [#552](https://github.com/trinodb/trino/issues/552)

### Large table function pass-through columns (482-update-2)

Table functions can return large pass-through columns in cases that previously failed. [#29561](https://github.com/trinodb/trino/issues/29561)

### Wide row constructors in filters (483-update-2)

Filters can use row constructors with more than 64 fields that reference input columns in cases that previously failed. [#30279](https://github.com/trinodb/trino/issues/30279)

### Small pages in fault-tolerant execution (483-update-2)

Release 483 fixes a query failure that could occur when fault-tolerant execution processed small data pages. [#23531](https://github.com/trinodb/trino/issues/23531)

### Planning comparisons with literals (483-update-2)

Release 483 fixes an optimizer timeout that could cause queries to fail when comparing a cast expression or a date and time function with a literal. [#30347](https://github.com/trinodb/trino/issues/30347)
