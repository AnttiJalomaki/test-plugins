# Search, JSON, and Time Series

## Search schemas and indexes

### Empty Search field names
Version boundary: Changed in 8.10.0

`FT.CREATE` and `FT.ALTER` now return an error when a field name is an empty string. Earlier versions accepted those schemas silently.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Compressed vector indexes
Version boundary: Added in 8.2

Search supports vector compression with the `SVS-VAMANA` index type. Starting in 8.2.2, builds can use `BUILD_INTEL_SVS_OPT` for Intel optimizations and `INFO SEARCH` reports `SVS-VAMANA` metrics.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes>

### Listing Search index aliases
Version boundary: Added in 8.10.0

Use `FT.ALIASLIST` to list all aliases for a Search index.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

## Search queries

### Search timeout default
Version boundary: Changed in 8.0.1

`search-on-timeout` defaults to `RETURN` again, allowing a query to return the results collected before timing out.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes>

### Configurable default Search scorer
Version boundary: Added in 8.2.4 and 8.4.1

`search-default-scorer` selects the default scorer for text and tag queries.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes>

### Search aggregate result counts
Version boundary: Added in 8.2.4 and 8.4.1

Use `WITHCOUNT` in `FT.AGGREGATE` when you need the total result count.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes>

### Malay and Tagalog stemming
Version boundary: Added in 8.10.0

Search supports stemming for Malay and Tagalog.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

## Hybrid search

### Hybrid search and score fusion
Version boundary: Added in 8.4.0

`FT.HYBRID` can combine text and vector results using `RRF` or `LINEAR`. In 8.4.0, the default response contains only `key_id` and `score`. That release does not support `WITHCURSOR`, `EXPLAINSCORE`, `SHARD_K_RATIO`, `YIELD_DISTANCE_AS`, or `FILTER` after `COMBINE`.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes>

### Hybrid-search candidates per shard
Version boundary: Added in 8.8.0

The `KNN` clause of `FT.HYBRID` accepts an argument to request fewer candidates per shard.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

### Hybrid-search profiling
Version boundary: Added in 8.8.0

Use the `HYBRID` mode of `FT.PROFILE` to profile an `FT.HYBRID` query.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

## Vector sets

### Vector-set result options
Version boundary: Added in 8.0.3, 8.0.4, and 8.2.2

In 8.0.3, `VSIM WITHATTRIBS` can return each result's associated JSON attribute. The `EPSILON` argument sets a maximum distance starting in 8.0.4 and 8.2.2.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes>

## JSON

### Homogeneous floating-point JSON arrays
Version boundary: Added in 8.8.0

Use the `FPHA` argument to `JSON.SET` to specify the floating-point type for homogeneous floating-point arrays.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

## Time series

### NaN time-series samples
Version boundary: Added in 8.6.0

Time series can store NaN samples, for example with `TS.ADD sensor * NaN`. Use `COUNTNAN` to count NaN samples and `COUNTALL` to count all samples including NaN.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Multiple time-series aggregators
Version boundary: Added in 8.8.0

`TS.RANGE`, `TS.REVRANGE`, `TS.MRANGE`, and `TS.MREVRANGE` can apply multiple aggregators in a single call.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

### Time-series ranges grouped by timestamp
Version boundary: Added in 8.10.0

`TS.NRANGE` and `TS.NREVRANGE` query a range across multiple time series and group the results by timestamp.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Optionally blocking time-series reads
Version boundary: Added in 8.10.0

`TS.READ` reads time-series data and can optionally block.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Listing time-series labels and values
Version boundary: Added in 8.10.0

Use `TS.QUERYLABELS` to list time-series labels and label values.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Omitting empty time series from range results
Version boundary: Added in 8.10.0

Use `EXCLUDEEMPTY` with `TS.MRANGE` or `TS.MREVRANGE` to omit series with no reported samples.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>
