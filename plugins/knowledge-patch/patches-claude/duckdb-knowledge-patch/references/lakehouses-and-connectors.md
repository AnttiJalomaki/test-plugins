# Lakehouses and connectors

## Iceberg catalogs and table maintenance

### Writing to Iceberg catalogs (1.2-1.4)

The `iceberg` extension supports creating and populating tables with `CREATE TABLE AS SELECT` in an attached Iceberg REST catalog. For database-wide copies between Iceberg and DuckDB or DuckLake, precreate the destination schemas when copying into Iceberg.

```sql
CREATE SCHEMA lake.main;
COPY FROM DATABASE local_db TO lake;
```

### Iceberg table properties (1.5.0)

In an attached Iceberg catalog, use `CREATE TABLE ... WITH (...)` to specify table properties. The catalog handles `format-version` and `location` as dedicated creation fields.

```sql
CREATE TABLE example (a INTEGER)
WITH ('format-version' = '2', 'location' = 's3://bucket/example', 'property1' = 'value1');
```

### Iceberg catalog headers (1.5.0)

Supply `EXTRA_HTTP_HEADERS` when attaching an Iceberg catalog that requires additional HTTP headers, such as BigLake.

### Iceberg REST catalog attachment (2026-10-duckdb-release-notes)

Iceberg REST catalog `ATTACH` options can derive table locations from the namespace or load metadata from the file identified by the catalog's `metadata-location`. They also control the URL prefix and namespace separator. [Iceberg attach options](https://duckdb.org/docs/2.0/core_extensions/iceberg/iceberg_options.html#attach-options)

### Iceberg rewrite result columns (2026-11-duckdb-release-notes)

`iceberg_rewrite_data_files` now uses Spark's column names in its result. Update callers that refer to the previous names.

## DuckLake tables and macros

### DuckLake specification v0.4 (1.5.0)

DuckLake moves to specification v0.4, which adds support for macros and sorted tables.

## Delta tables

### Delta table creation and time travel (2026-10-duckdb-release-notes)

The `delta` extension supports `CREATE TABLE` for Delta tables, including partitioning and table properties, and supports time travel. [Delta extension](https://duckdb.org/docs/2.0/core_extensions/delta.html)

## Glue catalogs

### Glue Data Catalog attachment (2026-11-duckdb-release-notes)

The experimental `glue` extension attaches a Glue Data Catalog as a DuckDB database. It can read and write Hive tables backed by Parquet, CSV, JSON, or Avro files on S3. [Glue extension](https://duckdb.org/docs/2.0/core_extensions/glue.html)

## PostgreSQL and ODBC

### PostgreSQL query pushdown (2026-11-duckdb-release-notes)

Queries that touch only one attached PostgreSQL database now run entirely in PostgreSQL. To disable this behavior, run `SET pg_enable_remote_pushdown = false;` before attaching the database.

### `pg_duckdb` binaries (2026-11-duckdb-release-notes)

`pg_duckdb` now publishes binaries for every supported PostgreSQL version. [pg_duckdb releases](https://github.com/duckdb/pg_duckdb/releases)

### Querying ODBC data sources (1.5.0)

Use `odbc_connect` to open a connection through an installed ODBC driver and pass its handle to `odbc_query` to run SQL on the remote database.

```sql
LOAD odbc_scanner;
SET VARIABLE conn = odbc_connect('Driver={Oracle Driver};DBQ=//127.0.0.1:1521/XE;UID=scott;PWD=tiger;');
FROM odbc_query(getvariable('conn'), 'SELECT SYSTIMESTAMP FROM dual;');
```

## Azure exports

### Writing to Azure storage (1.5.0)

Use `COPY` with `az://` for Azure Blob Storage or `abfss://` for Azure Data Lake Storage Gen2.

```sql
COPY my_table TO 'az://my_container/path/output.parquet';
COPY my_table TO 'abfss://my_container/path/output.csv';
```

## Vortex platform availability

### Vortex on Windows (2026-11-duckdb-release-notes)

The `vortex` extension is now available on Windows.
