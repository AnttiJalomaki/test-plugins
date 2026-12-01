# Migration and deprecations

## Python support and dependencies

### Python version support (2026-10-pola-rs-polars-release-notes)

Polars 2.1 drops support for Python 3.10. Use Python 3.11 or later when upgrading.

### Free-threaded Python wheels (2026-11-pola-rs-polars-release-notes)

Free-threaded wheels use the stable ABI. This release has no Python 3.15t wheels.

### Nanook package rename (2026-11-pola-rs-polars-release-notes)

The remote execution package is now `polars-nanook`. Update dependency specifications that use the deprecated `polars-cloud` package.

### Python version requirement (1.10.0)

Python 3.9 is the minimum version for installing Polars 1.10.0.

### Python 3.13 support (1.20.0)

Polars 1.20.0 officially supports Python 3.13.

### Installation extras (1.0)

Update dependency specifications from `fastexcel`, `gevent`, and `matplotlib` to `calamine`, `async`, and `graph`, respectively.

```sh
pip install 'polars[calamine,async,graph]'
```

## Deprecated APIs and import paths

### Dataframe interchange protocol (1.40.0)

Polars deprecates its `__dataframe__` interchange integration. For Arrow table exchange, export with `df.to_arrow()` and import with `pl.from_arrow(table)`.

### String cache deprecation (1.41.0)

`pl.StringCache` is deprecated.

### Categorical casts and namespace (py-1.43.2-rs-0.55.1-0.55.2)

Casts from `Categorical` to integer dtypes and from numeric dtypes to `Categorical` are deprecated. Use `pl.col("label").cat.physical()` to retrieve category codes and `cat.to` to convert to a different category set. Calls to `cat.get_categories()` and `cat.to_local()` are also deprecated.

### String-to-temporal casts (py-1.43.2-rs-0.55.1-0.55.2)

Direct casts from strings to temporal dtypes are deprecated. Parse explicitly with `str.to_date`, `str.to_datetime`, or `str.to_time`, as in `pl.col("day").str.to_date("%Y-%m-%d")`.

### List construction (py-1.43.2-rs-0.55.1-0.55.2)

Casting a non-nested column to `List` is deprecated. Use `pl.list("value")` to pack each value into a singleton list, or `pl.list("a", "b")` to pack both values into a list per row. List-valued inputs are kept as nested elements.

### Mixed Boolean and integer bitwise operations (py-1.43.2-rs-0.55.1-0.55.2)

Bitwise operations between Boolean and integer operands are deprecated. For an integer bitmask, cast the Boolean operand to the integer operand's dtype before applying the operator.

### Struct field renaming (py-1.43.2-rs-0.55.1-0.55.2)

`struct.rename_fields()` now deprecates passing a different number of names than the struct has fields. Supply one name per field in field order.

### Binning deprecations (2026-10-pola-rs-polars-release-notes)

The `cut` and `qcut` APIs are deprecated in 2.0, which introduces new binning functions.

### Type alias import paths (1.0)

The top-level and `polars.datatypes` re-exports of type aliases were removed. Define application aliases locally or import them from the internal `polars.type_aliases` module, as in `from polars.type_aliases import PolarsDataType`.

### Static detection of deprecated APIs (1.30.0)

Polars supports PEP 702 deprecation annotations. Type checkers that support PEP 702 can flag calls to annotated APIs.

## Signatures, defaults, and explicit arguments

### Replacement that changes dtype (1.0-upgrade)

`replace` preserves the input dtype and deprecates its `default` and `return_dtype` parameters. Use `replace_strict` for mappings that change dtype. Unmapped non-null values raise unless you supply a default.

```python
s = pl.Series([1, 2, 3])
s.replace_strict(1, "a", default=s)  # ["a", "2", "3"]
```

### Scalar arguments at planning time (2026-11-pola-rs-polars-release-notes)

Arguments that a function requires to be scalar must resolve to a single value at planning time. Supply a literal for those arguments when migrating calls that used row-dependent expressions. The `element` argument to `list.count_matches` and `arr.count_matches` must also be scalar.

### Explicit graph plan stage (py-1.43.2-rs-0.55.1-0.55.2)

Omitting `plan_stage` in `LazyFrame.show_graph()` is deprecated. For example, `lf.show_graph(plan_stage="physical", engine="streaming", raw_output=True)` returns the physical streaming plan as DOT.

### Explicit handling of empty lists in `explode` (py-1.43.2-rs-0.55.1-0.55.2)

Pass `empty_as_null` explicitly. Use `df.explode("items", empty_as_null=True)` to emit a null row for an empty list, or pass `False` to emit zero rows for it.

### IPC scan cache arguments (1.40.0)

The cache arguments to `pl.scan_ipc` are deprecated. Omit them from IPC scan calls.

### Deprecated rolling correlation argument (1.40.0)

`pl.rolling_corr` ignores its deprecated `ddof` argument. Drop the argument from existing calls.

### Keyword-only decimal inference (1.20.0)

Pass the inference length by name when converting strings to decimals, as in `pl.col("amount").str.to_decimal(inference_length=200)`.

### Positional inputs to `nth` (1.0)

Each positional argument to `pl.nth` is a column index. To retrieve a row value from a named column, use `df.select(pl.col("a").get(1))` in place of `df.select(pl.nth(1, "a"))`.

### Run-length encoding fields (1.0)

The struct returned by `rle()` has fields `len` and `value`, replacing `lengths` and `values`. The length now uses the Polars index type, typically `UInt32`.

### Out-of-bounds indexing defaults (1.0)

`get` and `gather` operations now raise by default on out-of-bounds indices. Use `null_on_oob=True` where null results are desired, as in `pl.Series([[0, 1], [0]]).list.get(1, null_on_oob=True)`.

## Validation, arithmetic, and assignment

### Exceptions from strict casts (1.0)

A strict cast such as `pl.Series([100, 200, 300]).cast(pl.UInt8)` now raises `pl.exceptions.InvalidOperationError` on overflow. Update handlers that caught `ComputeError` for this failure.

### Strict casts check nested values (1.30.0)

Strict casts check values inside nested columns. For example, `pl.Series([[256]]).cast(pl.List(pl.UInt8), strict=True)` raises because the inner value exceeds the target type's range.

### Numeric input for integer ranges (1.40.0)

`pl.int_ranges` raises on non-numeric inputs. Cast text columns that contain range bounds to integers before passing them to the expression.

### Temporal Series arithmetic (py-1.43.2-rs-0.55.1-0.55.2)

Adding or subtracting a non-temporal Series to or from a temporal Series now raises. Use a typed duration for an offset, as in `pl.col("ts") + pl.duration(days=1)`.

### Mixed string and numeric arithmetic (2026-10-pola-rs-polars-release-notes)

Eager arithmetic between strings and numbers raises in 2.1. Cast numeric strings to a numeric dtype before applying arithmetic.

### Series scatter validation and coercion (2026-11-pola-rs-polars-release-notes)

When `Series.scatter` receives a sequence of replacement values, its length must match the number of indices. Both `scatter` and Series index assignment cast replacement values to the target column's dtype.

### Extra dictionary keys (2026-11-pola-rs-polars-release-notes)

Extra keys in records passed to `pl.from_dicts` can now raise. Normalize the record keys before construction when you need to discard extra fields.
