# Migration and Core API

## Constructing frames and Series

### DataFrame row orientation

The constructor now infers orientation from the dimensions of the input and schema. Inferred row orientation emits a warning. Pass `orient="row"` for row data, especially when both dimensions are the same.

```python
pl.DataFrame([[1, "a"], [2, "b"]], schema=["id", "label"], orient="row")
```

_Attribution: `1.0-upgrade`._

### Explicit dtype with non-strict Series construction

With `strict=False`, the constructor infers a common type for mixed values when `dtype` is omitted and casts to the requested type when it is supplied. For example, `pl.Series([1, 2, 3.5], dtype=pl.Int8, strict=False)` contains `[1, 2, 3]`.

_Attribution: `1.0`._

### Time-zone conversion in constructors

Column-wise construction now converts to the time zone in the declared dtype, matching row-wise construction. In this example the naive input is treated as UTC and the result is 01:00 CET.

```python
from datetime import datetime

pl.Series([datetime(2020, 1, 1)], dtype=pl.Datetime("us", "Europe/Amsterdam"))
```

_Attribution: `1.0`._

### Series construction from 2D NumPy arrays

A two-dimensional NumPy input now becomes a Series of fixed-size arrays. Each row becomes one element, with its width set by the second dimension.

```python
import numpy as np

pl.Series(np.array([[1, 2], [3, 4]])).dtype  # Array with width 2
```

_Attribution: `1.0-upgrade`._

### Byte scalars in frame construction

The DataFrame constructor broadcasts `bytes` values across rows. `pl.DataFrame({"id": [1, 2], "payload": b"x"})` creates two rows with the same binary payload.

_Attribution: `1.41.0`._

### Extra dictionary keys

Extra keys in records passed to `pl.from_dicts` can now raise. Normalize the record keys before construction when you need to discard extra fields.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

## Indexing, assignment, and row selection

### Positional inputs to `nth`

Each positional argument to `pl.nth` is a column index. To retrieve a row value from a named column, use `df.select(pl.col("a").get(1))` in place of `df.select(pl.nth(1, "a"))`.

_Attribution: `1.0`._

### Out-of-bounds indexing defaults

`get` and `gather` operations now raise by default on out-of-bounds indices. Use `null_on_oob=True` where null results are desired, as in `pl.Series([[0, 1], [0]]).list.get(1, null_on_oob=True)`.

_Attribution: `1.0`._

### Integer Series as assignment indices

Series index assignment accepts index Series of any integer dtype. For example, `s[pl.Series([0, 2], dtype=pl.UInt8)] = 0` updates positions 0 and 2.

_Attribution: `1.40.0`._

### Series scatter validation and coercion

When `Series.scatter` receives a sequence of replacement values, its length must match the number of indices. Both `scatter` and Series index assignment cast replacement values to the target column's dtype.

_Attribution: `2026-11-pola-rs-polars-release-notes`._

### First occurrence index

`index_of` returns the position of the first match and is available on both Series and expressions. For example, `pl.Series([8, 3, 8]).index_of(8)` returns `0`.

_Attribution: `1.20.0`._

### Tied extrema indices

`arg_min` and `arg_max` may return any index tied for the extremum. Code that needs the first occurrence must select it explicitly.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

## Reshaping, pivots, and expanding nested data

### Fixed-size output from `reshape`

Reshaping a Series into two dimensions now produces a fixed-size `Array` column. Call `.arr.to_list()` if downstream code requires a `List` column.

```python
pl.Series([1, 2, 3, 4, 5, 6]).reshape((2, 3)).arr.to_list()
```

_Attribution: `1.0-upgrade`._

### Column names in multi-value pivots

With multiple value columns, pivoted names combine the value column name and the pivot key's value. The `on` column's name is dropped from the generated names.

```python
df = pl.DataFrame({"name": ["Cady"], "subject": ["math"], "test_1": [98], "test_2": [100]})
df.pivot(on="subject", index="name")  # name, test_1_math, test_2_math
```

_Attribution: `1.0`._

### Time-valued pivot keys

`DataFrame.pivot` accepts a `Time` column as the pivot key. For example, `df.pivot(on="time", index="day", values="value")` makes a column for each distinct time.

_Attribution: `1.30.0`._

### Null pivot keys

`DataFrame.pivot` preserves data from rows where the `on` value is null.

_Attribution: `1.40.0`._

### Explicit handling of empty lists in `explode`

Pass `empty_as_null` explicitly. Use `df.explode("items", empty_as_null=True)` to emit a null row for an empty list, or pass `False` to emit zero rows for it.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

### Unnesting without column arguments

`df.unnest()` now selects every column, so a frame containing only Struct columns can expand all of them in one call. Pass column names to expand a subset, as in `df.unnest("payload")`.

_Attribution: `1.40.0`._

### Unique dummy-column names

`Series.to_dummies()` now yields unique output column names even when dummy labels would collide.

_Attribution: `1.10.0`._

### Run-length encoding fields

The struct returned by `rle()` has fields `len` and `value`, replacing `lengths` and `values`. The length now uses the Polars index type, typically `UInt32`.

_Attribution: `1.0`._

## Sorting and merging sorted frames

### Marking sorted columns

`set_sorted` accepts one column per call. If both columns are already sorted individually, use `df.set_sorted("a").set_sorted("b")`.

_Attribution: `1.0-upgrade`._

### Merging several sorted frames

Use `pl.merge_sorted([first, second, third], key="ts")` to merge frames with the same schema that are already sorted by `ts`.

_Attribution: `1.40.0`._

### Multikey sorted merges

Pass the sort keys to `merge_sorted` in priority order, as in `left.merge_sorted(right, key=["day", "id"])`. Both inputs must already be sorted by those keys with nulls first.

_Attribution: `py-1.43.2-rs-0.55.1-0.55.2`._

## Joining frames

### Overlapping names in non-equi joins

`join_where` can resolve predicates when only some column names overlap between the inputs. For a shared name such as `key`, refer to its right-hand counterpart by the suffixed name, such as `key_right` with the default suffix.

_Attribution: `1.10.0`._

### Full non-equi joins

Use `left.join_where(right, pl.col("x") < pl.col("y"), how="full")` to retain unmatched rows from both inputs in a non-equi join.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Selectors as join keys

The `join` API accepts column selectors as keys. For example, `left.join(right, on=cs.starts_with("key_"))` uses matching key columns selected by `polars.selectors`.

_Attribution: `2026-10-pola-rs-polars-release-notes`._

### Strict matches in as-of joins

By default, an as-of join can match equal keys. Pass `allow_exact_matches=False` to look for a strictly earlier key with the backward strategy or a strictly later key with the forward strategy.

```python
left = pl.DataFrame({"ts": [2]})
right = pl.DataFrame({"ts": [1, 2], "value": ["previous", "equal"]})
left.join_asof(right, on="ts", strategy="backward", allow_exact_matches=False)
```

_Attribution: `1.20.0`._

### Null keys in grouped as-of joins

Grouped `join_asof(..., by=...)` retains left-side rows with null as-of keys. Unmatched rows have nulls in the right-side result columns.

_Attribution: `1.40.0`._

## Grouping, missing values, and sampling

### Fixed-size Array group keys

`group_by` accepts fixed-size `Array` columns as keys. For example, `df.group_by("coords").len()` counts rows for each distinct array in `coords`.

_Attribution: `1.30.0`._

### Grouping without keys

`group_by()` accepts zero key expressions and aggregates the input as one group. For example, `df.group_by().agg(pl.len())` produces a single row count for a nonempty frame.

_Attribution: `1.40.0`._

### Empty subsets for null and NaN dropping

`df.drop_nulls(subset=[])` and `df.drop_nans(subset=[])` now retain every row because no columns are selected for checking.

_Attribution: `1.30.0`._

### Filling Null-typed columns

`DataFrame.fill_null` can fill a column whose dtype is `Null`. For example, `pl.DataFrame({"value": [None]}).fill_null(0)` fills the missing value with zero.

_Attribution: `1.40.0`._

### Global random seed for sampling

`sample()` respects the global random seed. Set it with `pl.set_random_seed(42)` before sampling when leaving the call's `seed` unspecified.

_Attribution: `1.40.0`._

## Imports and deprecation tooling

### Type alias import paths

The top-level and `polars.datatypes` re-exports of type aliases were removed. Define application aliases locally or import them from the internal `polars.type_aliases` module, as in `from polars.type_aliases import PolarsDataType`.

_Attribution: `1.0`._

### Static detection of deprecated APIs

Polars supports PEP 702 deprecation annotations. Type checkers that support PEP 702 can flag calls to annotated APIs.

_Attribution: `1.30.0`._
