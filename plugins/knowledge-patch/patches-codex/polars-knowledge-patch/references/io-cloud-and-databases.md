# I/O, Cloud Storage, and Databases

## Parquet schemas, decoding, and projections

### Parquet dtype validation with projections

Parquet scans validate dtypes only for projected columns. A dtype mismatch confined to an unused column no longer prevents a projected read.

_Attribution: `1.10.0`._

### Explicit Parquet schemas

A schema supplied to `scan_parquet` now reaches query planning. For example, `pl.scan_parquet("part.parquet", schema={"id": pl.Int64})` passes the declared column type to the scan.

_Attribution: `1.10.0`._

### Parquet scan cast options

`scan_parquet` accepts `cast_options` for reconciling column types across files. For example, `pl.scan_parquet("parts/*.parquet", cast_options=pl.ScanCastOptions(integer_cast="upcast"))` permits widening integer columns to the scan schema.

_Attribution: `1.30.0`._

### Parquet half-precision decoding

The Parquet reader can decode columns stored as `Float16`, so files with those columns can be read directly.

_Attribution: `1.10.0`._

### Parquet MAP compatibility

The Parquet reader accepts MAP columns that lack a `LogicalType` annotation.

_Attribution: `1.41.0`._

### Parquet IEEE 754 ordering

The Parquet reader accepts column-order metadata declaring IEEE 754 total ordering for floating-point columns.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Parquet ENUM input

The Parquet `ENUM` logical type reads as `pl.String` in 2.0. Cast the column to an explicit `pl.Enum` when downstream code needs a fixed set of categories.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Duplicate Parquet column names

Reading a Parquet file with duplicate column names raises `pl.exceptions.DuplicateError`.

_Attribution: `1.41.0`._

### Column indices in PyArrow reads

Integer column projections work with the PyArrow reader for Parquet and CSV. For example, `pl.read_parquet("data.parquet", columns=[0, 2], use_pyarrow=True)` selects the first and third columns.

_Attribution: `1.41.0`._

## Parquet partitions, metadata, encryption, and geometry

### Hive partitioning for Parquet paths

`read_parquet` and `scan_parquet` infer Hive partition columns by default for directory inputs. For file paths, lists of files, and globs, opt in explicitly with `pl.scan_parquet("dataset/*/*.parquet", hive_partitioning=True)`.

_Attribution: `1.0`._

### Partitioned Parquet writes to cloud storage

Pass a cloud directory to `write_parquet` with `partition_by` to write a partitioned dataset directly, as in `df.write_parquet("s3://bucket/events/", partition_by="day")`.

_Attribution: `1.20.0`._

### Time-valued Hive partitions

Hive partition values can be read as `Time`. Paths written for `Time` partition keys now retain fractional seconds.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Parquet field metadata

Parquet writers can attach metadata to individual fields, so annotations can travel with the schema fields they describe.

_Attribution: `1.30.0`._

### Custom Parquet file metadata

Polars can write and read custom key-value metadata at the file level. For example, `df.write_parquet("data.parquet", metadata={"dataset": "events"})` stores a tag that `pl.read_parquet_metadata("data.parquet")` can retrieve.

_Attribution: `1.30.0`._

### Parquet field IDs in lazy sinks

`LazyFrame.sink_parquet` now writes configured field IDs into the output Parquet schema.

_Attribution: `1.40.0`._

### Encrypted Parquet

Polars 2.1 can read and write encrypted Parquet files.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Parquet encryption keys

Parquet encryption can use a key management service (KMS). Parquet encryption and decryption properties also support serialization.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Experimental GeoParquet I/O

Polars 2.1 adds experimental support for reading and writing GeoParquet.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### GeoParquet bounding boxes

GeoParquet supports geometry bounding-box metadata and bounding-box coverings that identify per-row bounds.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## CSV, line, and IPC readers

### CSV schema override validation

`read_csv` validates the length of positional `schema_overrides`. To target an individual column by name, use a mapping such as `pl.read_csv("data.csv", schema_overrides={"id": pl.Int64})`.

_Attribution: `1.20.0`._

### Positional CSV schema overrides

`scan_csv` accepts a sequence of dtypes in input column order. For a two-column CSV, use `pl.scan_csv("data.csv", schema_overrides=[pl.UInt32, pl.String])`.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Multi-file CSV schema inference

`pl.scan_csv("parts/*.csv", infer_schema_files=3)` lets schema inference sample across three input files. This is separate from the row sampling limit set by `infer_schema_length`.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Missing columns in CSV scans

With `pl.scan_csv(..., missing_columns="insert")`, a column missing from one input is filled with nulls for that input. Values in the other columns are preserved.

_Attribution: `1.40.0`._

### Default line-reader column name

`pl.scan_lines` and `pl.read_lines` now name their output column `line` by default. Update column expressions that refer to `lines`.

_Attribution: `1.40.0`._

### IPC scan cache arguments

The cache arguments to `pl.scan_ipc` are deprecated. Omit them from IPC scan calls.

_Attribution: `1.40.0`._

## JSON and NDJSON data

### Row-oriented JSON I/O

`DataFrame.write_json()` writes records by row and drops the `row_oriented` and `pretty` arguments. Use `pl.DataFrame.deserialize("frame.json", format="json")` for a serialized frame, since `pl.read_json` interprets the serialized object as row data.

_Attribution: `1.0`._

### Schema preservation for empty JSON

Constructing a frame from empty JSON preserves the schema, so its columns and dtypes remain available when there are zero rows.

_Attribution: `1.30.0`._

### Map data in JSON and SQL

JSON and NDJSON readers and writers support `Map` columns. In 2.1, SQL also recognizes `MAP` and `STRUCT` type names.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Small integers in NDJSON

NDJSON supports small integer dtypes, so a read schema can request a dtype such as `pl.Int8` directly.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## Spreadsheets

### Excel engine options

The default `calamine` engine rejects `engine_options`. To keep using options intended for the former default, call `pl.read_excel("data.xlsx", engine="xlsx2csv", engine_options={"skip_empty_lines": True})`.

_Attribution: `1.0`._

### Empty spreadsheet rows

Use `drop_empty_rows=False` on `read_excel` or `read_ods` when blank rows need to be retained. For example, `pl.read_excel("data.xlsx", drop_empty_rows=False)` keeps empty rows.

_Attribution: `1.10.0`._

### Named Excel tables

Pass `table_name` to read an Excel Table by name. For example, `pl.read_excel("report.xlsx", table_name="Sales")` reads the table named Sales.

_Attribution: `1.20.0`._

### In-memory spreadsheet I/O

`write_excel` accepts a file-like workbook target. `read_excel` and `read_ods` accept raw bytes with every supported engine.

```python
from io import BytesIO

workbook = BytesIO()
pl.DataFrame({"id": [1]}).write_excel(workbook=workbook)
pl.read_excel(workbook.getvalue())
```

_Attribution: `1.20.0`._

## Cloud credentials and connection settings

### Cloud credentials for Parquet scans

`scan_parquet` accepts the experimental `credential_provider` argument. Use the AWS or GCP provider for the corresponding cloud, as in `pl.scan_parquet("s3://bucket/data.parquet", credential_provider=pl.CredentialProviderAWS())` or `pl.scan_parquet("gs://bucket/data.parquet", credential_provider=pl.CredentialProviderGCP())`.

_Attribution: `1.10.0`._

### Azure storage-account keys

Automatic use of an Azure storage-account key now requires opting in.

_Attribution: `1.20.0`._

### Azure tenant selection

Polars now forwards the configured `tenant_id` to `CredentialProviderAzure`, so an Azure connection can use the specified tenant.

_Attribution: `1.20.0`._

### AWS endpoint discovery through boto3

Polars can load `endpoint_url` from boto3. An endpoint configured for boto3 can therefore carry over to Polars when it uses boto3 for AWS access.

_Attribution: `1.30.0`._

### Storage certificate option

Cloud storage I/O honors `allow_invalid_certificates`. Pass `storage_options={"allow_invalid_certificates": "true"}` to allow a connection with an invalid certificate.

_Attribution: `1.20.0`._

### Cloud connection timeout

The default cloud connection timeout is now 10 seconds.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### External object stores

Rust callers can provide an external `object_store` implementation to handle a URI scheme that Polars does not support natively.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Encoded paths in file URIs

Scans accept percent-encoded paths in `file://` URIs, as in `pl.scan_parquet("file:///data/july%20sales.parquet")`.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

## Database access

### DuckDB Arrow results through SQLAlchemy

`pl.read_database(query=select(table), connection=conn)` can use DuckDB's Arrow output when `select(table)` is a SQLAlchemy selectable and `conn` is a DuckDB SQLAlchemy connection.

_Attribution: `1.10.0`._

### Database inference of 128-bit integers

`read_database` can infer `pl.Int128` when the database exposes the 128-bit integer type.

_Attribution: `1.30.0`._

### Appending to missing database tables with ADBC

`df.write_database("events", connection=adbc_conn, if_table_exists="append", engine="adbc")` creates the table if it is missing, then writes the rows.

_Attribution: `1.41.0`._

### Lazy database reads

Use `pl.scan_database` to build a lazy query over a database source. The scan can push supported filters to the database.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Trino row values

`pl.read_database` supports Trino `ROW` values.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## Delta and Lance tables

### Existing Delta tables

Pass an existing `deltalake.DeltaTable` to `pl.scan_delta(table)` for a lazy scan or `pl.read_delta(table)` for an eager read.

_Attribution: `1.10.0`._

### Unordered Delta sinks

Delta writes now accept `maintain_order=False`. Use `lf.sink_delta("events", maintain_order=False)` when the write can proceed without preserving input order.

_Attribution: `1.40.0`._

### Delta column mapping

Delta reads now raise for tables with column mapping enabled.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Delta partition values

`pl.scan_delta` reads partition values from the Delta transaction log.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Lance scans

`scan_lance` opens Lance data as a lazy frame. The 2.0 API is unstable.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

## Iceberg sinks, SQL catalogs, and maintenance

### Native Iceberg writes

Native Iceberg sinks honor the table sort order and make commits idempotent across re-executions. In 2.1, `sink_iceberg` supports bucket-partitioned tables, `overwrite_filter`, dynamic partition overwrite, and the `create_if_not_exists` and `create_namespace_if_not_exists` options.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Iceberg catalogs in SQL

Attach an Iceberg catalog with `SQLContext.register_catalog` and refer to its tables by qualified name. The attached catalog supports `CREATE TABLE` with column definitions and `DROP TABLE` with optional `PURGE`.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Iceberg catalog DDL

Attached Iceberg catalogs support SQL `CREATE SCHEMA`, `DROP SCHEMA`, `ALTER TABLE`, and creation from a query, as in `CREATE TABLE lake.ns.daily AS SELECT * FROM daily`. Use `PARTITION BY` when creating a table or `SET PARTITIONED BY` to change its partition spec. Both accept struct fields as partition sources, and the sort order can also be changed through SQL.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Iceberg catalog writes

Attached Iceberg tables support SQL `INSERT INTO`, `INSERT OVERWRITE`, `UPDATE`, `DELETE`, `MERGE INTO`, and `TRUNCATE`. A SQL `DELETE` on an Iceberg table commits one copy-on-write snapshot.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Iceberg catalog maintenance

SQL procedures on attached Iceberg tables include `CALL add_files`, `CALL rewrite_data_files` for compaction, and `CALL rewrite_manifests`. `add_files` rejects files that a scan of the table cannot read.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Iceberg snapshots, tags, and branches

SQL supports time travel, tags, and branches on attached Iceberg tables. Query a table's snapshot metadata with `SELECT * FROM lake.ns.t$snapshots`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Iceberg Map columns

Polars can create Iceberg tables with `Map` columns.

_Attribution: `2026-11-pola-rs-polars-release-notes`._
