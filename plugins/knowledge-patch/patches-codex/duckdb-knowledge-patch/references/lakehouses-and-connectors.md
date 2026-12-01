# Lakehouses and connectors

## Iceberg catalogs and writes

### Writing to Iceberg catalogs

_1.2-1.4_

The `iceberg` extension supports creating and populating tables with `CREATE TABLE AS SELECT` in an attached Iceberg REST catalog. For database-wide copies between Iceberg and DuckDB or DuckLake, precreate the destination schemas when copying into Iceberg.

```sql
CREATE SCHEMA lake.main;
COPY FROM DATABASE local_db TO lake;
```

### Iceberg table properties

_1.5.0_

In an attached Iceberg catalog, use `CREATE TABLE ... WITH (...)` to specify table properties. The catalog handles `format-version` and `location` as dedicated creation fields.

```sql
CREATE TABLE example (a INTEGER)
WITH ('format-version' = '2', 'location' = 's3://bucket/example', 'property1' = 'value1');
```

### Iceberg catalog headers

_1.5.0_

Supply `EXTRA_HTTP_HEADERS` when attaching an Iceberg catalog that requires additional HTTP headers, such as BigLake.

### Iceberg REST catalog attachment

_2026-10-duckdb-release-notes_

Iceberg REST catalog `ATTACH` options can derive table locations from the namespace or load metadata from the file identified by the catalog's `metadata-location`. They also control the URL prefix and namespace separator. [Iceberg attach options](https://duckdb.org/docs/2.0/core_extensions/iceberg/iceberg_options.html#attach-options)

### Iceberg rewrite result columns

_2026-11-duckdb-release-notes_

`iceberg_rewrite_data_files` now uses Spark's column names in its result. Update callers that refer to the previous names.

## Delta, DuckLake, and Glue

### Delta table creation and time travel

_2026-10-duckdb-release-notes_

The `delta` extension supports `CREATE TABLE` for Delta tables, including partitioning and table properties, and supports time travel. [Delta extension](https://duckdb.org/docs/2.0/core_extensions/delta.html)

### DuckLake specification v0.4

_1.5.0_

DuckLake moves to specification v0.4, which adds support for macros and sorted tables.

### Glue Data Catalog attachment

_2026-11-duckdb-release-notes_

The experimental `glue` extension attaches a Glue Data Catalog as a DuckDB database. It can read and write Hive tables backed by Parquet, CSV, JSON, or Avro files on S3. [Glue extension](https://duckdb.org/docs/2.0/core_extensions/glue.html)

## ODBC and PostgreSQL

### Querying ODBC data sources

_1.5.0_

Use `odbc_connect` to open a connection through an installed ODBC driver and pass its handle to `odbc_query` to run SQL on the remote database.

```sql
LOAD odbc_scanner;
SET VARIABLE conn = odbc_connect('Driver={Oracle Driver};DBQ=//127.0.0.1:1521/XE;UID=scott;PWD=tiger;');
FROM odbc_query(getvariable('conn'), 'SELECT SYSTIMESTAMP FROM dual;');
```

### PostgreSQL query pushdown

_2026-11-duckdb-release-notes_

Queries that touch only one attached PostgreSQL database now run entirely in PostgreSQL. To disable this behavior, run `SET pg_enable_remote_pushdown = false;` before attaching the database.

### `pg_duckdb` binaries

_2026-11-duckdb-release-notes_

`pg_duckdb` now publishes binaries for every supported PostgreSQL version. [pg_duckdb releases](https://github.com/duckdb/pg_duckdb/releases)

## GPU execution

### Sirius GPU execution

_2026-11-duckdb-release-notes_

The `sirius` core extension runs queries on Linux x86-64 or arm64 with a GPU and a CUDA 12 or 13 driver. The first load downloads the matching backend, about 1 GB, and queries that Sirius cannot run fall back to CPU execution. [Sirius extension](https://duckdb.org/docs/2.0/core_extensions/sirius.html)

```sql
INSTALL AND LOAD httpfs;
SET http_timeout = 900;
INSTALL AND LOAD sirius;
FROM sirius_status();
```
