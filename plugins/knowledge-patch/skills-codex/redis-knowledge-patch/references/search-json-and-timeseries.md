# Search, JSON, and Time Series

## Search schemas, defaults, and aggregation

### Empty Search field names

Source batch: 8.10.0.

`FT.CREATE` and `FT.ALTER` now reject empty field names. Use nonempty names in index schemas.

### Search timeout default

Source batch: 8.0-8.6.

Redis 8.0.1 restores `RETURN` as the default for `search-on-timeout`, so a query may return partial results when it times out.

### Default Search scorer

Source batch: 8.0-8.6.

Redis 8.2.4 and 8.4.1 document a default scorer setting for text and tag queries. Use `search-default-scorer` to choose the scorer, with `BM25STD` as the new default.

### Aggregate result counts

Source batch: 8.0-8.6.

Redis 8.2.4 and 8.4.1 add `WITHCOUNT` support to `FT.AGGREGATE`.

### Listing Search index aliases

Source batch: 8.10.0.

Use `FT.ALIASLIST` to list the aliases for a Search index.

### Malay and Tagalog stemming

Source batch: 8.10.0.

Search supports stemming for Malay and Tagalog text.

## Vector indexes and hybrid queries

### Compressed vector indexes

Source batch: 8.0-8.6.

Redis 8.2 adds `SVS-VAMANA` as a vector index type with compression. Redis 8.2.1 removes the proprietary LeanVec and LVQ optimizations, 8.2.2 allows the `BUILD_INTEL_SVS_OPT` build flag, and 8.2.4 and 8.4.1 accept LeanVec parameters on previously rejected architectures.

### Hybrid Search result fusion

Source batch: 8.0-8.6.

Redis 8.4 adds `FT.HYBRID` to combine results with RRF or LINEAR, and 8.4.1 requires passing vector blobs as query parameters. In 8.4.0 the default reply contains `key_id` and `score`, and post-`COMBINE` filtering, `WITHCURSOR`, `EXPLAINSCORE`, `SHARD_K_RATIO`, and `YIELD_DISTANCE_AS` are unavailable.

### Hybrid-search shard candidate counts

Source batch: 8.8.1.

The `KNN` clause of `FT.HYBRID` can request fewer candidates from each shard, reducing the number of candidates returned for merging.

### Hybrid-search profiling

Source batch: 8.8.1.

`FT.PROFILE` accepts the `HYBRID` query type to profile an `FT.HYBRID` query.

## JSON arrays

### Floating-point JSON arrays

Source batch: 8.8.1.

Use the `FPHA` option on `JSON.SET` to specify the floating-point type for a homogeneous array.

## Time-series samples, queries, and labels

### NaN time-series samples

Source batch: 8.0-8.6.

Redis 8.6 accepts samples such as `TS.ADD sensor:temp * NaN`. `COUNTNAN` counts NaN samples and `COUNTALL` includes them in the total.

### Multiple time-series aggregators

Source batch: 8.8.1.

`TS.RANGE`, `TS.REVRANGE`, `TS.MRANGE`, and `TS.MREVRANGE` can compute multiple aggregations in one request.

### Time-series ranges grouped by timestamp

Source batch: 8.10.0.

Use `TS.NRANGE` or `TS.NREVRANGE` to query a range across multiple time series and group the returned samples by timestamp.

### Blocking time-series reads

Source batch: 8.10.0.

Use `TS.READ` for time-series reads that can optionally block.

### Discovering time-series labels

Source batch: 8.10.0.

Use `TS.QUERYLABELS` to list time-series label names and their values.

### Omitting empty time series from range results

Source batch: 8.10.0.

Pass `EXCLUDEEMPTY` to `TS.MRANGE` or `TS.MREVRANGE` to omit series with no samples in the query result.
