# I/O and serialization

## CSV, line readers, JSON, and NDJSON

### CSV schema override validation (1.20.0)

`read_csv` validates the length of positional `schema_overrides`. To target an individual column by name, use a mapping such as `pl.read_csv("data.csv", schema_overrides={"id": pl.Int64})`.

### Multi-file CSV schema inference (py-1.43.2-rs-0.55.1-0.55.2)

`pl.scan_csv("parts/*.csv", infer_schema_files=3)` lets schema inference sample across three input files. This is separate from the row sampling limit set by `infer_schema_length`.

### Positional CSV schema overrides (py-1.43.2-rs-0.55.1-0.55.2)

`scan_csv` accepts a sequence of dtypes in input column order. For a two-column CSV, use `pl.scan_csv("data.csv", schema_overrides=[pl.UInt32, pl.String])`.

### Missing columns in CSV scans (1.40.0)

With `pl.scan_csv(..., missing_columns="insert")`, a column missing from one input is filled with nulls for that input. Values in the other columns are preserved.

### Default line-reader column name (1.40.0)

`pl.scan_lines` and `pl.read_lines` now name their output column `line` by default. Update column expressions that refer to `lines`.

### Row-oriented JSON I/O (1.0)

`DataFrame.write_json()` writes records by row and drops the `row_oriented` and `pretty` arguments. Use `pl.DataFrame.deserialize("frame.json", format="json")` for a serialized frame, since `pl.read_json` interprets the serialized object as row data.

### Schema preservation for empty JSON (1.30.0)

Constructing a frame from empty JSON preserves the schema, so its columns and dtypes remain available when there are zero rows.

### Map data in JSON and SQL (2026-10-pola-rs-polars-release-notes)

JSON and NDJSON readers and writers support `Map` columns. In 2.1, SQL also recognizes `MAP` and `STRUCT` type names.

### Small integers in NDJSON (2026-11-pola-rs-polars-release-notes)

NDJSON supports small integer dtypes, so a read schema can request a dtype such as `pl.Int8` directly.

## Parquet paths, schemas, and decoding

### Hive partitioning for Parquet paths (1.0)

`read_parquet` and `scan_parquet` infer Hive partition columns by default for directory inputs. For file paths, lists of files, and globs, opt in explicitly with `pl.scan_parquet("dataset/*/*.parquet", hive_partitioning=True)`.

### Time-valued Hive partitions (2026-11-pola-rs-polars-release-notes)

Hive partition values can be read as `Time`. Paths written for `Time` partition keys now retain fractional seconds.

### Explicit Parquet schemas (1.10.0)

A schema supplied to `scan_parquet` now reaches query planning. For example, `pl.scan_parquet("part.parquet", schema={"id": pl.Int64})` passes the declared column type to the scan.

### Parquet dtype validation with projections (1.10.0)

Parquet scans validate dtypes only for projected columns. A dtype mismatch confined to an unused column no longer prevents a projected read.

### Parquet scan cast options (1.30.0)

`scan_parquet` accepts `cast_options` for reconciling column types across files. For example, `pl.scan_parquet("parts/*.parquet", cast_options=pl.ScanCastOptions(integer_cast="upcast"))` permits widening integer columns to the scan schema.

### Parquet half-precision decoding (1.10.0)

The Parquet reader can decode columns stored as `Float16`, so files with those columns can be read directly.

### Parquet MAP compatibility (1.41.0)

The Parquet reader accepts MAP columns that lack a `LogicalType` annotation.

### Duplicate Parquet column names (1.41.0)

Reading a Parquet file with duplicate column names raises `pl.exceptions.DuplicateError`.

### Parquet ENUM input (2026-10-pola-rs-polars-release-notes)

The Parquet `ENUM` logical type reads as `pl.String` in 2.0. Cast the column to an explicit `pl.Enum` when downstream code needs a fixed set of categories.

### Parquet IEEE 754 ordering (py-1.43.2-rs-0.55.1-0.55.2)

The Parquet reader accepts column-order metadata declaring IEEE 754 total ordering for floating-point columns.

### Column indices in PyArrow reads (1.41.0)

Integer column projections work with the PyArrow reader for Parquet and CSV. For example, `pl.read_parquet("data.parquet", columns=[0, 2], use_pyarrow=True)` selects the first and third columns.

## Parquet writes, metadata, encryption, and geometry

### Partitioned Parquet writes to cloud storage (1.20.0)

Pass a cloud directory to `write_parquet` with `partition_by` to write a partitioned dataset directly, as in `df.write_parquet("s3://bucket/events/", partition_by="day")`.

### Parquet field metadata (1.30.0)

Parquet writers can attach metadata to individual fields, so annotations can travel with the schema fields they describe.

### Custom Parquet file metadata (1.30.0)

Polars can write and read custom key-value metadata at the file level. For example, `df.write_parquet("data.parquet", metadata={"dataset": "events"})` stores a tag that `pl.read_parquet_metadata("data.parquet")` can retrieve.

### Parquet field IDs in lazy sinks (1.40.0)

`LazyFrame.sink_parquet` now writes configured field IDs into the output Parquet schema.

### Encrypted Parquet (2026-10-pola-rs-polars-release-notes)

Polars 2.1 can read and write encrypted Parquet files.

### Parquet encryption keys (2026-11-pola-rs-polars-release-notes)

Parquet encryption can use a key management service (KMS). Parquet encryption and decryption properties also support serialization.

### Experimental GeoParquet I/O (2026-10-pola-rs-polars-release-notes)

Polars 2.1 adds experimental support for reading and writing GeoParquet.

### GeoParquet bounding boxes (2026-11-pola-rs-polars-release-notes)

GeoParquet supports geometry bounding-box metadata and bounding-box coverings that identify per-row bounds.

## Arrow and NumPy exchange

### Arrow decimal conversion (1.0-upgrade)

`pl.from_arrow` now imports Arrow decimals as Polars `Decimal` values and `pl.Config.activate_decimals` has been removed. Cast the result explicitly if downstream code expects `Float64`.

### Chunked Arrow structs (1.10.0)

Constructing a Series from a chunked Arrow struct preserves rows from every chunk.

### Duplicate Arrow column names (1.20.0)

Converting a PyArrow table with duplicate column names raises `pl.exceptions.DuplicateError`. Give the Arrow columns unique names before calling `pl.from_arrow`.

### Ordered Arrow dictionaries for Enum export (1.41.0)

Exporting `Enum` data to Arrow produces an ordered dictionary, exposing the category ordering to Arrow consumers.

### Null Arrow maps (py-1.43.2-rs-0.55.1-0.55.2)

Importing Arrow map arrays preserves null map entries and keeps them distinct from empty maps.

### Arrow C stream decimal input (2026-11-pola-rs-polars-release-notes)

Arrow C stream imports support Decimal32, Decimal64, and Decimal256 inputs.

### Arrow stream import warning (py-1.43.2-rs-0.55.1-0.55.2)

Passing an `ArrowStreamExportable` object to `pl.from_arrow` emits a `FutureWarning`.

### NumPy array conversion signature (1.41.0)

`DataFrame.__array__` and `Series.__array__` now match NumPy's `__array__(dtype=None, copy=None)` signature.

### NumPy masked arrays (2026-10-pola-rs-polars-release-notes)

NumPy conversion accepts `numpy.ma.MaskedArray` inputs, and `to_numpy` can return a masked array. This preserves missingness in a separate mask for NumPy consumers.

## Excel and ODS

### Excel engine options (1.0)

The default `calamine` engine rejects `engine_options`. To keep using options intended for the former default, call `pl.read_excel("data.xlsx", engine="xlsx2csv", engine_options={"skip_empty_lines": True})`.

### Empty spreadsheet rows (1.10.0)

Use `drop_empty_rows=False` on `read_excel` or `read_ods` when blank rows need to be retained. For example, `pl.read_excel("data.xlsx", drop_empty_rows=False)` keeps empty rows.

### Named Excel tables (1.20.0)

Pass `table_name` to read an Excel Table by name. For example, `pl.read_excel("report.xlsx", table_name="Sales")` reads the table named Sales.

### In-memory spreadsheet I/O (1.20.0)

`write_excel` accepts a file-like workbook target. `read_excel` and `read_ods` accept raw bytes with every supported engine.

```python
from io import BytesIO

workbook = BytesIO()
pl.DataFrame({"id": [1]}).write_excel(workbook=workbook)
pl.read_excel(workbook.getvalue())
```

## Cloud credentials, storage, and URIs

### Cloud credentials for Parquet scans (1.10.0)

`scan_parquet` accepts the experimental `credential_provider` argument. Use the AWS or GCP provider for the corresponding cloud, as in `pl.scan_parquet("s3://bucket/data.parquet", credential_provider=pl.CredentialProviderAWS())` or `pl.scan_parquet("gs://bucket/data.parquet", credential_provider=pl.CredentialProviderGCP())`.

### AWS endpoint discovery through boto3 (1.30.0)

Polars can load `endpoint_url` from boto3. An endpoint configured for boto3 can therefore carry over to Polars when it uses boto3 for AWS access.

### Azure storage-account keys (1.20.0)

Automatic use of an Azure storage-account key now requires opting in.

### Azure tenant selection (1.20.0)

Polars now forwards the configured `tenant_id` to `CredentialProviderAzure`, so an Azure connection can use the specified tenant.

### Storage certificate option (1.20.0)

Cloud storage I/O honors `allow_invalid_certificates`. Pass `storage_options={"allow_invalid_certificates": "true"}` to allow a connection with an invalid certificate.

### Cloud connection timeout (2026-11-pola-rs-polars-release-notes)

The default cloud connection timeout is now 10 seconds.

### External object stores (py-1.43.2-rs-0.55.1-0.55.2)

Rust callers can provide an external `object_store` implementation to handle a URI scheme that Polars does not support natively.

### Encoded paths in file URIs (py-1.43.2-rs-0.55.1-0.55.2)

Scans accept percent-encoded paths in `file://` URIs, as in `pl.scan_parquet("file:///data/july%20sales.parquet")`.

## Serialization and portability

### Binary serialization by default (1.0)

`serialize()` and `deserialize()` on `DataFrame`, `LazyFrame`, and `Expr` now default to binary. Wrap in-memory binary output in `io.BytesIO` for deserialization, or pass `format="json"` on both calls to use JSON.

### Python versions for serialized UDFs (1.10.0)

Deserializing a Python UDF now checks the Python version. Use the same Python version when serializing and deserializing a plan containing a UDF.

### Pickle payloads across Python versions (1.20.0)

Polars now attempts to load pickle payloads created with a different Python version.

### Incompatible serialized query plans (1.30.0)

Deserialization rejects incompatible serialized DSL representations. For upgrades, retain the query-building code so you can regenerate a lazy plan in the target version.

### Credentials in serialized plans (1.20.0)

Polars omits credential-provider objects when serializing a lazy plan. Configure credentials in the environment that will execute the deserialized plan.

### Serialization of byte-backed scans (py-1.43.2-rs-0.55.1-0.55.2)

Lazy frames backed by in-memory bytes can be serialized. For example, `pl.scan_csv(b"id\n1\n").serialize()` serializes a lazy CSV scan created from bytes.

## Database reads and writes

### Lazy database reads (2026-11-pola-rs-polars-release-notes)

Use `pl.scan_database` to build a lazy query over a database source. The scan can push supported filters to the database.

### DuckDB Arrow results through SQLAlchemy (1.10.0)

`pl.read_database(query=select(table), connection=conn)` can use DuckDB's Arrow output when `select(table)` is a SQLAlchemy selectable and `conn` is a DuckDB SQLAlchemy connection.

### Database inference of 128-bit integers (1.30.0)

`read_database` can infer `pl.Int128` when the database exposes the 128-bit integer type.

### Appending to missing database tables with ADBC (1.41.0)

`df.write_database("events", connection=adbc_conn, if_table_exists="append", engine="adbc")` creates the table if it is missing, then writes the rows.

### Trino row values (2026-11-pola-rs-polars-release-notes)

`pl.read_database` supports Trino `ROW` values.

## Delta, Iceberg, and Lance

### Existing Delta tables (1.10.0)

Pass an existing `deltalake.DeltaTable` to `pl.scan_delta(table)` for a lazy scan or `pl.read_delta(table)` for an eager read.

### Delta column mapping (2026-10-pola-rs-polars-release-notes)

Delta reads now raise for tables with column mapping enabled.

### Delta partition values (2026-11-pola-rs-polars-release-notes)

`pl.scan_delta` reads partition values from the Delta transaction log.

### Unordered Delta sinks (1.40.0)

Delta writes now accept `maintain_order=False`. Use `lf.sink_delta("events", maintain_order=False)` when the write can proceed without preserving input order.

### Native Iceberg writes (2026-10-pola-rs-polars-release-notes)

Native Iceberg sinks honor the table sort order and make commits idempotent across re-executions. In 2.1, `sink_iceberg` supports bucket-partitioned tables, `overwrite_filter`, dynamic partition overwrite, and the `create_if_not_exists` and `create_namespace_if_not_exists` options.

### Iceberg Map columns (2026-11-pola-rs-polars-release-notes)

Polars can create Iceberg tables with `Map` columns.

### Lance scans (2026-10-pola-rs-polars-release-notes)

`scan_lance` opens Lance data as a lazy frame. The 2.0 API is unstable.
