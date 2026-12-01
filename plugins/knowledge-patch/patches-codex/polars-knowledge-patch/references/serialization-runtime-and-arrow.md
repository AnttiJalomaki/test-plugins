# Serialization, Runtime, and Arrow

## Serialization formats, credentials, and compatibility

### Binary serialization by default

`serialize()` and `deserialize()` on `DataFrame`, `LazyFrame`, and `Expr` now default to binary. Wrap in-memory binary output in `io.BytesIO` for deserialization, or pass `format="json"` on both calls to use JSON.

_Attribution: `1.0`._

### Python versions for serialized UDFs

Deserializing a Python UDF now checks the Python version. Use the same Python version when serializing and deserializing a plan containing a UDF.

_Attribution: `1.10.0`._

### Pickle payloads across Python versions

Polars now attempts to load pickle payloads created with a different Python version.

_Attribution: `1.20.0`._

### Credentials in serialized plans

Polars omits credential-provider objects when serializing a lazy plan. Configure credentials in the environment that will execute the deserialized plan.

_Attribution: `1.20.0`._

### Incompatible serialized query plans

Deserialization rejects incompatible serialized DSL representations. For upgrades, retain the query-building code so you can regenerate a lazy plan in the target version.

_Attribution: `1.30.0`._

### Serialization of byte-backed scans

Lazy frames backed by in-memory bytes can be serialized. For example, `pl.scan_csv(b"id\n1\n").serialize()` serializes a lazy CSV scan created from bytes.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

## Arrow interchange and conversion

### Dataframe interchange protocol

Polars deprecates its `__dataframe__` interchange integration. For Arrow table exchange, export with `df.to_arrow()` and import with `pl.from_arrow(table)`.

_Attribution: `1.40.0`._

### Arrow stream import warning

Passing an `ArrowStreamExportable` object to `pl.from_arrow` emits a `FutureWarning`.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Arrow decimal conversion

`pl.from_arrow` now imports Arrow decimals as Polars `Decimal` values and `pl.Config.activate_decimals` has been removed. Cast the result explicitly if downstream code expects `Float64`.

_Attribution: `1.0-upgrade`._

### Chunked Arrow structs

Constructing a Series from a chunked Arrow struct preserves rows from every chunk.

_Attribution: `1.10.0`._

### Duplicate Arrow column names

Converting a PyArrow table with duplicate column names raises `pl.exceptions.DuplicateError`. Give the Arrow columns unique names before calling `pl.from_arrow`.

_Attribution: `1.20.0`._

### Ordered Arrow dictionaries for Enum export

Exporting `Enum` data to Arrow produces an ordered dictionary, exposing the category ordering to Arrow consumers.

_Attribution: `1.41.0`._

### Null Arrow maps

Importing Arrow map arrays preserves null map entries and keeps them distinct from empty maps.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Arrow C stream decimal input

Arrow C stream imports support Decimal32, Decimal64, and Decimal256 inputs.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## NumPy interoperability

### NumPy array conversion signature

`DataFrame.__array__` and `Series.__array__` now match NumPy's `__array__(dtype=None, copy=None)` signature.

_Attribution: `1.41.0`._

### NumPy masked arrays

NumPy conversion accepts `numpy.ma.MaskedArray` inputs, and `to_numpy` can return a masked array. This preserves missingness in a separate mask for NumPy consumers.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

## Python runtime and package dependencies

### Python version requirement

Python 3.9 is the minimum version for installing Polars 1.10.0.

_Attribution: `1.10.0`._

### Python 3.13 support

Polars 1.20.0 officially supports Python 3.13.

_Attribution: `1.20.0`._

### Python version support

Polars 2.1 drops support for Python 3.10. Use Python 3.11 or later when upgrading.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Free-threaded Python wheels

Free-threaded wheels use the stable ABI. This release has no Python 3.15t wheels.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Installation extras

Update dependency specifications from `fastexcel`, `gevent`, and `matplotlib` to `calamine`, `async`, and `graph`, respectively.

```sh
pip install 'polars[calamine,async,graph]'
```

_Attribution: `1.0`._

### Nanook package rename

The remote execution package is now `polars-nanook`. Update dependency specifications that use the deprecated `polars-cloud` package.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## Python exceptions and Rust expression plugins

### Python exception propagation

Polars preserves the original type and traceback when propagating a Python exception. Code that calls a query with a Python callback can catch the exception type raised by that callback.

_Attribution: `1.30.0`._

### Deterministic expression plugins

Deterministic expression plugins can opt into common-subexpression and common-subplan elimination. Opt in when repeated calls can be reused without changing results or side effects.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Rust expression plugin inputs

Rust expression plugins can take a slice of columns (`&[Column]`) as their input signature.

_Attribution: `2026-11-pola-rs-polars-release-notes`._
