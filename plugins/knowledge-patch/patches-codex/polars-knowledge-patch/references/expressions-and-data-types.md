# Expressions and Data Types

## Casting, replacement, and dtype contracts

### Exceptions from strict casts

A strict cast such as `pl.Series([100, 200, 300]).cast(pl.UInt8)` now raises `pl.exceptions.InvalidOperationError` on overflow. Update handlers that caught `ComputeError` for this failure.

_Attribution: `1.0`._

### Strict casts check nested values

Strict casts check values inside nested columns. For example, `pl.Series([[256]]).cast(pl.List(pl.UInt8), strict=True)` raises because the inner value exceeds the target type's range.

_Attribution: `1.30.0`._

### Parameterized dtype attributes

Parameters such as `time_unit` and `time_zone` are available on `Datetime` instances. If code also accepts the bare class `pl.Datetime`, use `getattr(dtype, "time_unit", None)` to handle both forms.

_Attribution: `1.0`._

### Replacement that changes dtype

`replace` preserves the input dtype and deprecates its `default` and `return_dtype` parameters. Use `replace_strict` for mappings that change dtype. Unmapped non-null values raise unless you supply a default.

```python
s = pl.Series([1, 2, 3])
s.replace_strict(1, "a", default=s)  # ["a", "2", "3"]
```

_Attribution: `1.0-upgrade`._

### Stable half-precision floats

`pl.Float16` is now a stable dtype.

_Attribution: `1.41.0`._

### Mixed string and numeric arithmetic

Eager arithmetic between strings and numbers raises in 2.1. Cast numeric strings to a numeric dtype before applying arithmetic.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Truncation in Python expressions

`Expr.truncdiv` divides with rounding toward zero, as in `pl.col("n").truncdiv(3)` for a signed integer column. Casting a Decimal to an integer also truncates toward zero in 2.1.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Scalar arguments at planning time

Arguments that a function requires to be scalar must resolve to a single value at planning time. Supply a literal for those arguments when migrating calls that used row-dependent expressions. The `element` argument to `list.count_matches` and `arr.count_matches` must also be scalar.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Numeric input for integer ranges

`pl.int_ranges` raises on non-numeric inputs. Cast text columns that contain range bounds to integers before passing them to the expression.

_Attribution: `1.40.0`._

## Categorical and Enum data

### String cache deprecation

`pl.StringCache` is deprecated.

_Attribution: `1.41.0`._

### Categorical casts and namespace

Casts from `Categorical` to integer dtypes and from numeric dtypes to `Categorical` are deprecated. Use `pl.col("label").cat.physical()` to retrieve category codes and `cat.to` to convert to a different category set. Calls to `cat.get_categories()` and `cat.to_local()` are also deprecated.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Enum categories during append

Appending Enum data no longer merges category sets. Cast both inputs to the same `pl.Enum` before appending when they have different category definitions.

_Attribution: `1.30.0`._

### Lexical categorical ordering

On `Categorical` data, `top_k`, `bottom_k`, and `fill_null(strategy="min")` or `strategy="max"` compare the category labels lexically.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

## Lists, arrays, structs, and membership

### List construction

Casting a non-nested column to `List` is deprecated. Use `pl.list("value")` to pack each value into a singleton list, or `pl.list("a", "b")` to pack both values into a list per row. List-valued inputs are kept as nested elements.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Struct field renaming

`struct.rename_fields()` now deprecates passing a different number of names than the struct has fields. Supply one name per field in field order.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Missing-aware List and Array comparisons

`eq_missing` and `ne_missing` now handle List and Array data correctly. Use them when nulls should compare equal to nulls, as in `pl.col("left").eq_missing(pl.col("right"))`.

_Attribution: `1.10.0`._

### Null-aware List and Array membership

`list.contains` and `arr.contains` accept `nulls_equal`. For example, `pl.col("items").list.contains(None, nulls_equal=True)` tests whether each list contains a null element.

_Attribution: `1.30.0`._

### Exact membership and map lookups

`is_in` and Map lookups resolve coercion from the operand dtypes and cast the lookup value only when the conversion is exact. A Decimal lookup value no longer forces `is_in` to cast the data column to Decimal.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Null handling in nested Boolean reductions

List and Array `any` and `all` accept `ignore_nulls`. For example, `pl.col("flags").list.any(ignore_nulls=False)` can return null when the null elements leave the result undetermined.

_Attribution: `1.40.0`._

### Uniqueness within lists and arrays

Use `pl.col("items").list.is_unique()` to check uniqueness among the elements of each list. Use `arr.is_unique()` for a fixed-size Array column.

_Attribution: `1.40.0`._

### Broadcasting a single list in `list.slice`

`list.slice` can apply row-specific offsets to a single list value. This example returns `[10, 20]` and `[20, 30]`.

```python
df = pl.DataFrame({"start": [0, 1]})
df.select(pl.lit([10, 20, 30]).list.slice(pl.col("start"), 2).alias("part"))
```

_Attribution: `1.41.0`._

### Row columns in evaluation expressions

`list.eval`, `arr.eval`, and `cumulative_eval` can reference other input columns. For example, `pl.col("items").list.eval(pl.element() + pl.col("offset"))` adds the row's offset to each list element. SQL lambdas can also reference columns from their enclosing row.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## Strings, formatting, and JSON decoding

### Character and byte offsets

`Expr.str.find` and `Expr.str.find_many` now report offsets in characters. For example, `pl.lit("éx").str.find("x")` returns `1`. Use the new `Expr.bin.find` and `Expr.bin.find_many` on binary data when you need byte offsets.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Per-row replacement patterns

`str.replace` and `str.replace_all` accept an expression for the pattern. For example, `pl.col("text").str.replace_all(pl.col("pattern"), "_")` uses each row's own pattern.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Format specifications

`pl.format` accepts format specifications, as in `pl.format("{:.2f}", pl.col("amount"))`. SQL `PRINTF` and `FORMAT` support format specifications too.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Unicode code points

Use `str.from_code_point` to turn code points into strings in expressions. The SQL equivalent is `CHR`, as in `SELECT CHR(65)` for `A`.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### Date and Time in JSON decoding

`str.json_decode` can decode JSON strings into `Date` and `Time` values when the target schema requests those types.

```python
s = pl.Series(['{"day":"2026-05-22","start":"08:30:00"}'])
s.str.json_decode(pl.Struct({"day": pl.Date, "start": pl.Time}))
```

_Attribution: `1.41.0`._

## Temporal parsing and arithmetic

### String-to-temporal casts

Direct casts from strings to temporal dtypes are deprecated. Parse explicitly with `str.to_date`, `str.to_datetime`, or `str.to_time`, as in `pl.col("day").str.to_date("%Y-%m-%d")`.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Fractional datetime precision

With `%f` or `%.f` in the format, `str.to_datetime` now defaults to microseconds. For example, `pl.Series(["2022-08-31 00:00:00.123456789"]).str.to_datetime("%Y-%m-%d %H:%M:%S%.f")` yields `00:00:00.123456` on that date.

_Attribution: `1.0-upgrade`._

### All-null time parsing

`str.to_time()` handles all-null string input and yields a `Time` result with null values. For example, `pl.Series([None], dtype=pl.String).str.to_time()` returns one null.

_Attribution: `1.41.0`._

### Datetime truncation origin

`dt.truncate` aligns buckets to the Unix epoch. Weekly buckets such as `"1w"` still start on Monday.

_Attribution: `1.30.0`._

### Temporal Series arithmetic

Adding or subtracting a non-temporal Series to or from a temporal Series now raises. Use a typed duration for an offset, as in `pl.col("ts") + pl.duration(days=1)`.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Temporal totals on overflow

Temporal `total_*` functions return null when a conversion overflows.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## Aggregations, windows, and numerical behavior

### Keyword-only decimal inference

Pass the inference length by name when converting strings to decimals, as in `pl.col("amount").str.to_decimal(inference_length=200)`.

_Attribution: `1.20.0`._

### Precision of decimal sums

Decimal `sum()` widens precision. Account for the resulting dtype when writing the aggregate to a fixed schema.

_Attribution: `1.41.0`._

### Decimal sum overflow

Decimal `sum()` raises on overflow. A result that exceeds the representable range can now fail the aggregation.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Null clipping bounds

A null lower or upper bound leaves that side unbounded for the row. For example, `pl.col("x").clip(lower_bound=pl.col("min"))` leaves `x` as-is where `min` is null.

_Attribution: `1.0`._

### Null rows in exponentially weighted results

`ewm_mean`, `ewm_std`, and `ewm_var` return null at null input rows. To restore the previously filled output, call `forward_fill()` on the result, as in `pl.col("x").ewm_mean(alpha=0.9).forward_fill()`.

_Attribution: `1.0`._

### First unbiased exponentially weighted statistic

With `bias=False`, the first observation yields null in `ewm_var` and `ewm_std`. Code that consumes the result must account for the missing initial value.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Exponentially weighted sums

Use `pl.col("value").ewm_sum(alpha=0.5)` for a decaying sum over rows or `pl.col("value").ewm_sum_by("ts", half_life="1h")` for decay based on elapsed time.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Index-count rolling windows

The `rolling_*_by` methods accept index-count windows over an integer index. For example, `pl.col("value").rolling_mean_by("index", window_size="3i")` uses a window of three index units.

_Attribution: `1.10.0`._

### Null rolling-window keys

`rolling_*_by` returns null for rows whose `by` value is null. For example, `pl.col("value").rolling_sum_by("ts", window_size="7d")` yields null where `ts` is null.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Dynamic window offset

`group_by_dynamic` now defaults to a zero offset. This can drop the preceding partial window when `period` exceeds `every`. For daily windows, use `df.group_by_dynamic("ts", every="1d", period="2d", offset="-1d").agg("value")` to restore the prior offset.

_Attribution: `1.0-upgrade`._

### Window expressions over the whole frame

`over()` accepts `order_by` without a partition key. For example, `pl.col("value").cum_sum().over(order_by="ts")` computes a cumulative sum across the whole frame in timestamp order.

_Attribution: `1.30.0`._

### Cumulative Boolean extrema

`cum_min()` and `cum_max()` now accept Boolean data. A cumulative maximum on a Boolean flag tracks whether it has been true so far.

_Attribution: `1.10.0`._

### Nulls in bitwise aggregations

Bitwise AND, OR, and XOR aggregations skip null inputs. For example, `pl.col("flags").bitwise_and()` combines the non-null flags.

_Attribution: `1.10.0`._

### Mixed Boolean and integer bitwise operations

Bitwise operations between Boolean and integer operands are deprecated. For an integer bitmask, cast the Boolean operand to the integer operand's dtype before applying the operator.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Deprecated rolling correlation argument

`pl.rolling_corr` ignores its deprecated `ddof` argument. Drop the argument from existing calls.

_Attribution: `1.40.0`._

### Covariance with a constant input

Covariance returns zero when one input is constant and there are enough valid observations.

_Attribution: `1.40.0`._

### Binning deprecations

The `cut` and `qcut` APIs are deprecated in 2.0, which introduces new binning functions.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Approximate quantiles

`approx_quantile` works in both the in-memory and streaming engines and is available in SQL as `SELECT APPROX_QUANTILE(score, 0.95) AS p95 FROM scores`. Sketch states can be merged across processes, and 2.1 adds deterministic merging of finalized sketches.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Group-specific quantile fractions

`quantile` can evaluate its fraction separately for each group in `group_by`. A null fraction yields a null result.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## Callbacks and expression metadata

### Null Struct values in element UDFs

`map_elements(..., skip_nulls=True)` now skips the callback on null Struct values and leaves nulls in the result.

_Attribution: `1.20.0`._

### Dtype-aware expression callbacks

Use `pipe_with_dtype` to build an expression based on the resolved dtypes of its inputs. It supports both single and multiple input expressions.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Schema-aware expression metadata

`Expr.meta` properties can accept a `schema` argument for checks that depend on the input column types.

_Attribution: `2026-11-pola-rs-polars-release-notes`._
