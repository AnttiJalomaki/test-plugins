# Lazy execution and joins

## Schemas and lazy row selection

### LazyFrame schema access (1.0-upgrade)

Accessing `schema`, `dtypes`, `columns`, or `width` on a `LazyFrame` now emits `PerformanceWarning`. Use `lf.collect_schema()` to resolve the schema explicitly and get a `Schema` object.

### Matching a lazy frame to a schema (1.30.0)

`LazyFrame.match_to_schema` aligns a lazy frame to a target schema. For example, `lf.match_to_schema({"id": pl.Int64, "label": pl.String})` places `id` before `label` in a frame with those column types.

### Lazy row gathering (1.41.0)

Use `LazyFrame.gather` to select rows by position while keeping the result lazy. For example, `lf.gather([2, 0])` selects the third row followed by the first.

## Streaming execution and sinks

### Stable streaming engine (1.41.0)

The streaming engine is stable. Select it with `lf.collect(engine="streaming")`.

### Streaming query coverage (1.40.0)

The streaming engine now supports grouped as-of joins, interpolation, `str.strptime` with `format=None`, covariance and correlation, and sources opened with `pl.scan_pyarrow_dataset`.

### Aggregations and Parquet sinks in the new streaming engine (1.20.0)

The new streaming engine supports grouped `first()` and `last()` aggregations and can write query results through a Parquet sink.

### Stable lazy sinks (1.30.0)

The `LazyFrame.sink_*` methods are now stable APIs for writing query results.

## Out-of-core processing

### Out-of-core defaults (2026-10-pola-rs-polars-release-notes)

Polars 2.0 enables out-of-core processing by default with a threshold of 80% of available RAM and a 64 GB disk budget. Set `POLARS_OOMKILL_THRESHOLD_MB` to configure the out-of-memory kill threshold in MB. In 2.1 the kill threshold can also be expressed as a fraction, the default prefetch fraction is 0.5, and the default spill compression level is 1.

### Out-of-core disk budget (py-1.43.2-rs-0.55.1-0.55.2)

Set `POLARS_OOC_DISK_BUDGET_MB=4096` to give out-of-core spilling a disk budget of 4096 MB.

### Out-of-core dirty-page limit (2026-11-pola-rs-polars-release-notes)

The default dirty-page limit for out-of-core processing is now 80% of total memory.

### Out-of-core joins (2026-11-pola-rs-polars-release-notes)

Streaming equi-joins can spill their build side to disk when memory is tight.

## Optimization and batch callbacks

### Optimization defaults for batch UDFs (1.40.0)

`LazyFrame.map_batches` disables optimizations by default. When opting into a pushdown, ensure the callback yields equivalent results if filtering, column selection, or slicing happens before it runs.

### Lazy query optimization flags (1.30.0)

Configure lazy query optimizations with `QueryOptFlags`. For example, `lf.collect(optimizations=pl.QueryOptFlags(predicate_pushdown=False))` disables predicate pushdown for that collection.

## Remote execution

### Remote collection (2026-10-pola-rs-polars-release-notes)

Pass a `RemoteEngine` as `engine` to `LazyFrame.collect` or `LazyFrame.collect_batches` to execute the lazy query remotely.

## Join keys and non-equi joins

### Selectors as join keys (2026-10-pola-rs-polars-release-notes)

The `join` API accepts column selectors as keys. For example, `left.join(right, on=cs.starts_with("key_"))` uses matching key columns selected by `polars.selectors`.

### Overlapping names in non-equi joins (1.10.0)

`join_where` can resolve predicates when only some column names overlap between the inputs. For a shared name such as `key`, refer to its right-hand counterpart by the suffixed name, such as `key_right` with the default suffix.

### Full non-equi joins (2026-10-pola-rs-polars-release-notes)

Use `left.join_where(right, pl.col("x") < pl.col("y"), how="full")` to retain unmatched rows from both inputs in a non-equi join.

## As-of joins

### Strict matches in as-of joins (1.20.0)

By default, an as-of join can match equal keys. Pass `allow_exact_matches=False` to look for a strictly earlier key with the backward strategy or a strictly later key with the forward strategy.

```python
left = pl.DataFrame({"ts": [2]})
right = pl.DataFrame({"ts": [1, 2], "value": ["previous", "equal"]})
left.join_asof(right, on="ts", strategy="backward", allow_exact_matches=False)
```

### Null keys in grouped as-of joins (1.40.0)

Grouped `join_asof(..., by=...)` retains left-side rows with null as-of keys. Unmatched rows have nulls in the right-side result columns.

## Sorted columns and merges

### Marking sorted columns (1.0-upgrade)

`set_sorted` accepts one column per call. If both columns are already sorted individually, use `df.set_sorted("a").set_sorted("b")`.

### Merging several sorted frames (1.40.0)

Use `pl.merge_sorted([first, second, third], key="ts")` to merge frames with the same schema that are already sorted by `ts`.

### Multikey sorted merges (py-1.43.2-rs-0.55.1-0.55.2)

Pass the sort keys to `merge_sorted` in priority order, as in `left.merge_sorted(right, key=["day", "id"])`. Both inputs must already be sorted by those keys with nulls first.
