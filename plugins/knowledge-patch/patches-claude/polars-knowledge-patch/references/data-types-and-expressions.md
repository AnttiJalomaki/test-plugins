# Data types and expressions

## Constructing frames and typed columns

### DataFrame row orientation (1.0-upgrade)

The constructor now infers orientation from the dimensions of the input and schema. Inferred row orientation emits a warning. Pass `orient="row"` for row data, especially when both dimensions are the same.

```python
pl.DataFrame([[1, "a"], [2, "b"]], schema=["id", "label"], orient="row")
```

### Explicit dtype with non-strict Series construction (1.0)

With `strict=False`, the constructor infers a common type for mixed values when `dtype` is omitted and casts to the requested type when it is supplied. For example, `pl.Series([1, 2, 3.5], dtype=pl.Int8, strict=False)` contains `[1, 2, 3]`.

### Time-zone conversion in constructors (1.0)

Column-wise construction now converts to the time zone in the declared dtype, matching row-wise construction. In this example the naive input is treated as UTC and the result is 01:00 CET.

```python
from datetime import datetime

pl.Series([datetime(2020, 1, 1)], dtype=pl.Datetime("us", "Europe/Amsterdam"))
```

### Parameterized dtype attributes (1.0)

Parameters such as `time_unit` and `time_zone` are available on `Datetime` instances. If code also accepts the bare class `pl.Datetime`, use `getattr(dtype, "time_unit", None)` to handle both forms.

### Fixed-size output from `reshape` (1.0-upgrade)

Reshaping a Series into two dimensions now produces a fixed-size `Array` column. Call `.arr.to_list()` if downstream code requires a `List` column.

```python
pl.Series([1, 2, 3, 4, 5, 6]).reshape((2, 3)).arr.to_list()
```

### Series construction from 2D NumPy arrays (1.0-upgrade)

A two-dimensional NumPy input now becomes a Series of fixed-size arrays. Each row becomes one element, with its width set by the second dimension.

```python
import numpy as np

pl.Series(np.array([[1, 2], [3, 4]])).dtype  # Array with width 2
```

### Byte scalars in frame construction (1.41.0)

The DataFrame constructor broadcasts `bytes` values across rows. `pl.DataFrame({"id": [1, 2], "payload": b"x"})` creates two rows with the same binary payload.

### Stable half-precision floats (1.41.0)

`pl.Float16` is now a stable dtype.

## Indexing, missing values, and sampling

### Integer Series as assignment indices (1.40.0)

Series index assignment accepts index Series of any integer dtype. For example, `s[pl.Series([0, 2], dtype=pl.UInt8)] = 0` updates positions 0 and 2.

### First occurrence index (1.20.0)

`index_of` returns the position of the first match and is available on both Series and expressions. For example, `pl.Series([8, 3, 8]).index_of(8)` returns `0`.

### Tied extrema indices (py-1.43.2-rs-0.55.1-0.55.2)

`arg_min` and `arg_max` may return any index tied for the extremum. Code that needs the first occurrence must select it explicitly.

### Empty subsets for null and NaN dropping (1.30.0)

`df.drop_nulls(subset=[])` and `df.drop_nans(subset=[])` now retain every row because no columns are selected for checking.

### Filling Null-typed columns (1.40.0)

`DataFrame.fill_null` can fill a column whose dtype is `Null`. For example, `pl.DataFrame({"value": [None]}).fill_null(0)` fills the missing value with zero.

### Null clipping bounds (1.0)

A null lower or upper bound leaves that side unbounded for the row. For example, `pl.col("x").clip(lower_bound=pl.col("min"))` leaves `x` as-is where `min` is null.

### Unique dummy-column names (1.10.0)

`Series.to_dummies()` now yields unique output column names even when dummy labels would collide.

### Global random seed for sampling (1.40.0)

`sample()` respects the global random seed. Set it with `pl.set_random_seed(42)` before sampling when leaving the call's `seed` unspecified.

## Lists, arrays, structs, and membership

### Missing-aware List and Array comparisons (1.10.0)

`eq_missing` and `ne_missing` now handle List and Array data correctly. Use them when nulls should compare equal to nulls, as in `pl.col("left").eq_missing(pl.col("right"))`.

### Null-aware List and Array membership (1.30.0)

`list.contains` and `arr.contains` accept `nulls_equal`. For example, `pl.col("items").list.contains(None, nulls_equal=True)` tests whether each list contains a null element.

### Null handling in nested Boolean reductions (1.40.0)

List and Array `any` and `all` accept `ignore_nulls`. For example, `pl.col("flags").list.any(ignore_nulls=False)` can return null when the null elements leave the result undetermined.

### Uniqueness within lists and arrays (1.40.0)

Use `pl.col("items").list.is_unique()` to check uniqueness among the elements of each list. Use `arr.is_unique()` for a fixed-size Array column.

### Broadcasting a single list in `list.slice` (1.41.0)

`list.slice` can apply row-specific offsets to a single list value. This example returns `[10, 20]` and `[20, 30]`.

```python
df = pl.DataFrame({"start": [0, 1]})
df.select(pl.lit([10, 20, 30]).list.slice(pl.col("start"), 2).alias("part"))
```

### Unnesting without column arguments (1.40.0)

`df.unnest()` now selects every column, so a frame containing only Struct columns can expand all of them in one call. Pass column names to expand a subset, as in `df.unnest("payload")`.

### Row columns in evaluation expressions (2026-11-pola-rs-polars-release-notes)

`list.eval`, `arr.eval`, and `cumulative_eval` can reference other input columns. For example, `pl.col("items").list.eval(pl.element() + pl.col("offset"))` adds the row's offset to each list element. SQL lambdas can also reference columns from their enclosing row.

### Exact membership and map lookups (2026-10-pola-rs-polars-release-notes)

`is_in` and Map lookups resolve coercion from the operand dtypes and cast the lookup value only when the conversion is exact. A Decimal lookup value no longer forces `is_in` to cast the data column to Decimal.

## Temporal parsing and conversion

### Fractional datetime precision (1.0-upgrade)

With `%f` or `%.f` in the format, `str.to_datetime` now defaults to microseconds. For example, `pl.Series(["2022-08-31 00:00:00.123456789"]).str.to_datetime("%Y-%m-%d %H:%M:%S%.f")` yields `00:00:00.123456` on that date.

### All-null time parsing (1.41.0)

`str.to_time()` handles all-null string input and yields a `Time` result with null values. For example, `pl.Series([None], dtype=pl.String).str.to_time()` returns one null.

### Datetime truncation origin (1.30.0)

`dt.truncate` aligns buckets to the Unix epoch. Weekly buckets such as `"1w"` still start on Monday.

### Temporal totals on overflow (2026-11-pola-rs-polars-release-notes)

Temporal `total_*` functions return null when a conversion overflows.

## Numbers, reductions, and quantiles

### Cumulative Boolean extrema (1.10.0)

`cum_min()` and `cum_max()` now accept Boolean data. A cumulative maximum on a Boolean flag tracks whether it has been true so far.

### Nulls in bitwise aggregations (1.10.0)

Bitwise AND, OR, and XOR aggregations skip null inputs. For example, `pl.col("flags").bitwise_and()` combines the non-null flags.

### Precision of decimal sums (1.41.0)

Decimal `sum()` widens precision. Account for the resulting dtype when writing the aggregate to a fixed schema.

### Decimal sum overflow (py-1.43.2-rs-0.55.1-0.55.2)

Decimal `sum()` raises on overflow. A result that exceeds the representable range can now fail the aggregation.

### Truncation in Python expressions (2026-10-pola-rs-polars-release-notes)

`Expr.truncdiv` divides with rounding toward zero, as in `pl.col("n").truncdiv(3)` for a signed integer column. Casting a Decimal to an integer also truncates toward zero in 2.1.

### Covariance with a constant input (1.40.0)

Covariance returns zero when one input is constant and there are enough valid observations.

### Group-specific quantile fractions (2026-11-pola-rs-polars-release-notes)

`quantile` can evaluate its fraction separately for each group in `group_by`. A null fraction yields a null result.

### Approximate quantiles (2026-10-pola-rs-polars-release-notes)

`approx_quantile` works in both the in-memory and streaming engines and is available in SQL as `SELECT APPROX_QUANTILE(score, 0.95) AS p95 FROM scores`. Sketch states can be merged across processes, and 2.1 adds deterministic merging of finalized sketches.

## Windows and exponentially weighted expressions

### Dynamic window offset (1.0-upgrade)

`group_by_dynamic` now defaults to a zero offset. This can drop the preceding partial window when `period` exceeds `every`. For daily windows, use `df.group_by_dynamic("ts", every="1d", period="2d", offset="-1d").agg("value")` to restore the prior offset.

### Index-count rolling windows (1.10.0)

The `rolling_*_by` methods accept index-count windows over an integer index. For example, `pl.col("value").rolling_mean_by("index", window_size="3i")` uses a window of three index units.

### Null rolling-window keys (py-1.43.2-rs-0.55.1-0.55.2)

`rolling_*_by` returns null for rows whose `by` value is null. For example, `pl.col("value").rolling_sum_by("ts", window_size="7d")` yields null where `ts` is null.

### Window expressions over the whole frame (1.30.0)

`over()` accepts `order_by` without a partition key. For example, `pl.col("value").cum_sum().over(order_by="ts")` computes a cumulative sum across the whole frame in timestamp order.

### Null rows in exponentially weighted results (1.0)

`ewm_mean`, `ewm_std`, and `ewm_var` return null at null input rows. To restore the previously filled output, call `forward_fill()` on the result, as in `pl.col("x").ewm_mean(alpha=0.9).forward_fill()`.

### First unbiased exponentially weighted statistic (py-1.43.2-rs-0.55.1-0.55.2)

With `bias=False`, the first observation yields null in `ewm_var` and `ewm_std`. Code that consumes the result must account for the missing initial value.

### Exponentially weighted sums (py-1.43.2-rs-0.55.1-0.55.2)

Use `pl.col("value").ewm_sum(alpha=0.5)` for a decaying sum over rows or `pl.col("value").ewm_sum_by("ts", half_life="1h")` for decay based on elapsed time.

## Grouping and pivoting

### Fixed-size Array group keys (1.30.0)

`group_by` accepts fixed-size `Array` columns as keys. For example, `df.group_by("coords").len()` counts rows for each distinct array in `coords`.

### Grouping without keys (1.40.0)

`group_by()` accepts zero key expressions and aggregates the input as one group. For example, `df.group_by().agg(pl.len())` produces a single row count for a nonempty frame.

### Column names in multi-value pivots (1.0)

With multiple value columns, pivoted names combine the value column name and the pivot key's value. The `on` column's name is dropped from the generated names.

```python
df = pl.DataFrame({"name": ["Cady"], "subject": ["math"], "test_1": [98], "test_2": [100]})
df.pivot(on="subject", index="name")  # name, test_1_math, test_2_math
```

### Time-valued pivot keys (1.30.0)

`DataFrame.pivot` accepts a `Time` column as the pivot key. For example, `df.pivot(on="time", index="day", values="value")` makes a column for each distinct time.

### Null pivot keys (1.40.0)

`DataFrame.pivot` preserves data from rows where the `on` value is null.

## Categorical and Enum data

### Enum categories during append (1.30.0)

Appending Enum data no longer merges category sets. Cast both inputs to the same `pl.Enum` before appending when they have different category definitions.

### Lexical categorical ordering (py-1.43.2-rs-0.55.1-0.55.2)

On `Categorical` data, `top_k`, `bottom_k`, and `fill_null(strategy="min")` or `strategy="max"` compare the category labels lexically.

## Strings, formatting, and JSON expressions

### Character and byte offsets (2026-11-pola-rs-polars-release-notes)

`Expr.str.find` and `Expr.str.find_many` now report offsets in characters. For example, `pl.lit("éx").str.find("x")` returns `1`. Use the new `Expr.bin.find` and `Expr.bin.find_many` on binary data when you need byte offsets.

### Per-row replacement patterns (2026-11-pola-rs-polars-release-notes)

`str.replace` and `str.replace_all` accept an expression for the pattern. For example, `pl.col("text").str.replace_all(pl.col("pattern"), "_")` uses each row's own pattern.

### Format specifications (2026-11-pola-rs-polars-release-notes)

`pl.format` accepts format specifications, as in `pl.format("{:.2f}", pl.col("amount"))`. SQL `PRINTF` and `FORMAT` support format specifications too.

### Unicode code points (2026-11-pola-rs-polars-release-notes)

Use `str.from_code_point` to turn code points into strings in expressions. The SQL equivalent is `CHR`, as in `SELECT CHR(65)` for `A`.

### Date and Time in JSON decoding (1.41.0)

`str.json_decode` can decode JSON strings into `Date` and `Time` values when the target schema requests those types.

```python
s = pl.Series(['{"day":"2026-05-22","start":"08:30:00"}'])
s.str.json_decode(pl.Struct({"day": pl.Date, "start": pl.Time}))
```

## Callbacks, metadata, and plugins

### Null Struct values in element UDFs (1.20.0)

`map_elements(..., skip_nulls=True)` now skips the callback on null Struct values and leaves nulls in the result.

### Python exception propagation (1.30.0)

Polars preserves the original type and traceback when propagating a Python exception. Code that calls a query with a Python callback can catch the exception type raised by that callback.

### Dtype-aware expression callbacks (2026-10-pola-rs-polars-release-notes)

Use `pipe_with_dtype` to build an expression based on the resolved dtypes of its inputs. It supports both single and multiple input expressions.

### Schema-aware expression metadata (2026-11-pola-rs-polars-release-notes)

`Expr.meta` properties can accept a `schema` argument for checks that depend on the input column types.

### Rust expression plugin inputs (2026-11-pola-rs-polars-release-notes)

Rust expression plugins can take a slice of columns (`&[Column]`) as their input signature.

### Deterministic expression plugins (2026-10-pola-rs-polars-release-notes)

Deterministic expression plugins can opt into common-subexpression and common-subplan elimination. Opt in when repeated calls can be reused without changing results or side effects.
