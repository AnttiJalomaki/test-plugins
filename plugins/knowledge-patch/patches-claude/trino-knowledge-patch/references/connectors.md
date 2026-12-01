# Other Connectors

Load the sections relevant to the task. Batch attributions identify when each change applies; related migrations keep their earlier and later behavior together.

## Shared relational connector behavior

### Updating columns to `NULL` (469-update-2)

`UPDATE` can assign `NULL` to nullable columns in ClickHouse, Ignite, MariaDB, MySQL, Oracle, Phoenix, PostgreSQL, Redshift, SingleStore, Snowflake, SQL Server, and Vertica.

### Join pushdown property rename (479)

Replace `join-pushdown.with-expressions` with `deprecated.join-pushdown.with-expressions` in ClickHouse, Druid, DuckDB, Exasol, Ignite, MariaDB, MySQL, Oracle, PostgreSQL, Redshift, SingleStore, Snowflake, SQL Server, and Vertica catalog configurations. The replacement is scheduled for removal.

### Database numeric reads (480)

MariaDB and MySQL can read `DECIMAL(p, s)` columns with `p > 38`. Oracle can read every `NUMBER` column, and PostgreSQL can read every `NUMERIC` and `DECIMAL` column.

### MySQL and SingleStore multi-bit columns (480)

The MySQL and SingleStore connectors drop read support for `BIT(n)` columns with `n > 1`.

### Table creation after a failed `CREATE TABLE AS SELECT` (480-update-2)

A failed `CREATE TABLE ... AS SELECT` no longer blocks a later table creation using the same name. This applies to ClickHouse, DuckDB, Ignite, MariaDB, MySQL, Oracle, PostgreSQL, Redshift, SingleStore, Snowflake, and SQL Server. [#27702](https://github.com/trinodb/trino/issues/27702)

### Character predicates in MySQL and SQL Server (482)

Equality and `IN` filters on character columns now handle values that differ only by trailing spaces. The connectors stop pushing down character inequalities and ranges, so SQL Server `DELETE` and `UPDATE` fail when they require that pushdown.

## BigQuery

### BigQuery gRPC channel pool (469)

The BigQuery connector supports configuring its gRPC channel pool.

### BigQuery connector initialization (473)

The BigQuery connector can initialize on machines with more than 32 CPU cores.

### BigQuery parallelism limit (475)

Set `bigquery.max-parallelism` in the BigQuery catalog to cap parallelism.

```properties
bigquery.max-parallelism=16
```

### Large BigQuery table reads (475-update-2)

Release 475 fixes a BigQuery connector issue that could leave queries against large tables stuck. [#25423](https://github.com/trinodb/trino/issues/25423)

### Reusing BigQuery `query()` results (479-update-2)

A query can now reuse the result of the BigQuery connector's `query()` table function. [#27573](https://github.com/trinodb/trino/issues/27573)

### BigQuery dataset location (2026-10-trino-release-notes)

Specify a dataset's location with the `location` schema property. [#30366](https://github.com/trinodb/trino/issues/30366)

```sql
CREATE SCHEMA bigquery.analytics WITH (location = 'US');
```

### BigQuery write retries (2026-10-trino-release-notes)

Configure retries for writes that exceed BigQuery quotas with `bigquery.write-retry-max-attempts`, `bigquery.write-retry-initial-delay`, and `bigquery.write-retry-max-delay`. [#30927](https://github.com/trinodb/trino/issues/30927)

## Cassandra

### Cassandra predicates that leave an empty filter (482-update-2)

Cassandra queries can run when a predicate leaves the connector with an empty `WHERE` clause. [#30027](https://github.com/trinodb/trino/issues/30027)

### Cassandra minimum version (2026-10-trino-release-notes)

The Cassandra connector requires Cassandra 4.0 or later. [#28687](https://github.com/trinodb/trino/issues/28687)

## ClickHouse

### ClickHouse minimum server versions (469)

The ClickHouse connector requires ClickHouse 24.3 or later, or Altinity 22.3 or later.

### ClickHouse boolean columns (475)

The ClickHouse connector supports columns of ClickHouse type `bool`.

### ClickHouse decimal reads (481)

The ClickHouse connector can read every ClickHouse `DECIMAL` column, including high-precision columns.

### ClickHouse cluster DDL (2026-10-trino-release-notes)

Set `clickhouse.cluster-name` to run table and schema creation, alteration, and drops on all nodes in the named cluster. [#17307](https://github.com/trinodb/trino/issues/17307)

## Druid

### Druid query timeout (483)

Set `druid.execution-timeout` in the catalog to cancel Druid queries that exceed the configured duration.

## DuckDB

### DuckDB catalog and Docker initialization

**470 — DuckDB connector.**

Create a DuckDB catalog to query DuckDB databases.

**472 — DuckDB in the Docker image.**

The DuckDB connector initializes successfully in the server Docker image.

## Exasol

### Exasol hash columns (477)

The Exasol connector supports columns of Exasol type `hashtype`.

### Exasol timestamps (482)

The Exasol connector supports `timestamp` columns.

## Faker

### Faker generation constraints

**469 — Faker generation constraints.**

Declare generation bounds on the column with `min` and `max`, or restrict generated values to a list with `options`. `WHERE` clauses no longer set generation constraints.

```sql
CREATE TABLE faker.default.events (
    status varchar WITH (options = ARRAY['open', 'closed'])
);
```

**470 — Faker constraints from source data.**

When creating a Faker table with `CREATE TABLE ... AS SELECT`, the connector derives generation constraints from the source data.

### Faker sequences (469)

Faker supports generating sequences of values.

### Faker views (469)

You can create views in a Faker catalog.

### Complex types in Faker tables (472)

Faker supports `row` columns and generates empty values for `array`, `map`, and `json` columns.

## Google Sheets

### Google Sheets delegated credentials

**476 — Google Sheets delegated credentials.**

Set `gsheets.delegated-user-email` in the Google Sheets catalog configuration to authenticate with delegated credentials for that user.

```properties
gsheets.delegated-user-email=reader@example.com
```

**478-update-2 — Google Sheets queries with delegated credentials.**

Release 478 fixes a query failure that could occur when `gsheets.delegated-user-email` is configured. [#26501](https://github.com/trinodb/trino/issues/26501)

## Ignite

### Ignite `MERGE` (469)

An Ignite table can be the target of a `MERGE` statement.

## Kafka

### Kafka partition filters by timestamp offset (478-update-2)

Release 478 fixes a failure when the Kafka connector filters partitions by timestamp offset. [#26787](https://github.com/trinodb/trino/issues/26787)

## Loki

### Loki catalog and server compatibility

**470 — Loki connector.**

Create a Loki catalog to query logs stored in Loki.

**472 — Loki version compatibility.**

The Loki connector can connect to Loki versions newer than 3.2.0.

## Memory

### Memory connector accounting after truncation (475-update-2)

The Memory connector correctly accounts for memory usage after `TRUNCATE TABLE`. [#25564](https://github.com/trinodb/trino/issues/25564)

### Row deletion in the Memory connector (476-update-2)

Release 476 fixes failures that could occur when running `DELETE` against Memory tables. [#25670](https://github.com/trinodb/trino/issues/25670)

### Renaming Memory schemas with multiple tables (479-update-2)

`ALTER SCHEMA ... RENAME TO` now works for Memory schemas containing more than one table. [#27205](https://github.com/trinodb/trino/issues/27205)

## MongoDB

### MongoDB table-name case conflicts (471-update-2)

The MongoDB connector avoids the previous failures caused by table names that differ only in case.

### MongoDB mixed-type arrays (477)

Release 477 fixes a read failure on MongoDB arrays with mixed element types.

## MySQL

### MySQL `MERGE` (470)

A MySQL table can be the target of a `MERGE` statement.

### MySQL negative date writes (470-update-2)

The MySQL connector prevents invalid negative date values from being written.

### MySQL primary keys at table creation (475)

The MySQL connector can create tables with a primary key.

## Oracle

### Oracle connection pool wait timeout (480)

Set the Oracle catalog property `oracle.connection-pool.wait-timeout` to control how long a request waits for a pooled connection.

### Oracle `FLOAT` in pass-through queries (480-update-2)

Oracle's `query` table function can return `FLOAT` columns. [#27880](https://github.com/trinodb/trino/issues/27880)

### Oracle pushdown of character casts (482-update-2)

A pushed-down cast from `char` to `varchar` now trims trailing blank padding in the Oracle connector. [#29939](https://github.com/trinodb/trino/issues/29939)

## PostgreSQL and PostGIS

### PostgreSQL minimum version (470)

The PostgreSQL connector requires PostgreSQL 12 or later.

### PostgreSQL `MERGE` with task retries (475)

The PostgreSQL connector supports `MERGE` when `retry_policy` is set to `TASK`.

### PostgreSQL UUID arrays (475)

The PostgreSQL connector supports `array(uuid)` columns.

### PostGIS schema discovery (477)

The PostgreSQL connector supports PostGIS `geometry` columns when the extension is installed outside the `public` schema.

### PostgreSQL `point` mapping (482)

Read and write PostgreSQL `point` columns through the Trino `geometry` type.

### PostgreSQL reads of PostGIS geometry (482-update-2)

Release 482 fixes a failure when reading PostgreSQL tables with PostGIS `geometry` columns. [#29505](https://github.com/trinodb/trino/issues/29505)

## Redis

### Redis TLS (482)

Configure TLS connections to Redis with the `redis.tls.*` catalog properties.

## Redshift

### Redshift `character varying` reads (479-update-2)

Release 479 fixes a failure when reading Redshift columns of type `character varying`. [#27224](https://github.com/trinodb/trino/issues/27224)

## SQL Server

### SQL Server `LIKE` with case-insensitive collations (475)

Release 475 fixes incorrect `LIKE` results on SQL Server columns with case-insensitive collations.

### SQL Server JSON columns (481)

The SQL Server connector supports the native `json` type.

### SQL Server table reads (481-update-2)

Release 481 fixes a permission-denied error that could occur when reading tables through the SQL Server connector. [#29244](https://github.com/trinodb/trino/issues/29244)

### SQL Server limits with hidden columns (483-update-2)

The SQL Server connector can read tables with hidden columns when the query includes `LIMIT`. [#30084](https://github.com/trinodb/trino/issues/30084)

## TPC-DS

### TPC-DS generated data (482)

TPC-DS uses data generator version 1.7. Some generated data and table statistics change, so account for the generator version when comparing benchmark runs.

### TPC-DS identifier column types (2026-10-trino-release-notes)

At scale factors up to 3,000, TPC-DS exposes identifier columns such as surrogate keys and ticket numbers as `integer`. [#31589](https://github.com/trinodb/trino/issues/31589)

## Removed connectors

### Kinesis connector removed (470)

Remove any catalogs configured to use the Kinesis connector before upgrading.

### Kudu support and removal

**469 — Unpartitioned Kudu tables.**

Kudu `CREATE TABLE` statements can omit partitioning properties.

**473 — Kudu connector removal.**

Release 473 removes the Kudu connector. Remove or migrate Kudu catalog configurations before upgrading.

### Phoenix configuration and removal

**469 — Phoenix scan page timeout.**

Set `phoenix.server-scan-page-timeout` in the Phoenix catalog to configure the server scan page timeout.

**473 — Phoenix connector removal.**

Release 473 removes the Phoenix connector. Remove or migrate Phoenix catalog configurations before upgrading.

### Vertica connector removed (480)

Remove Vertica catalogs before upgrading. The Vertica connector has been removed.
