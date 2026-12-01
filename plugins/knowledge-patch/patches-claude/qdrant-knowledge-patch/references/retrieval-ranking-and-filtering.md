# Retrieval, Ranking, and Filtering

## Scoring, reranking, and recommendation

### Reranking by recency

(1.14.0) Add a `gauss_decay` term to `$score` in a query formula to boost prefetched results whose timestamps are closer to the target time. Set `target.datetime` to the current time, `x.datetime_key` to the datetime payload field, and `scale` in seconds.

```http
POST /collections/{collection_name}/points/query
{
  "prefetch": {"query": [0.2, 0.8], "limit": 50},
  "query": {
    "formula": {
      "sum": [
        "$score",
        {
          "gauss_decay": {
            "target": {"datetime": "2025-04-22T00:00:00Z"},
            "x": {"datetime_key": "published_at"},
            "scale": 604800
          }
        }
      ]
    }
  }
}
```

### Formula query expressions

(2026-10-qdrant-qdrant-release-notes) Score formulas support `max` and `min` for selecting an extremum and `acosh` for inverse hyperbolic cosine. [Max and min](https://qdrant.tech/documentation/search/search-relevance/#max-and-min) · [Hyperbolic distance](https://qdrant.tech/documentation/search/search-relevance/#hyperbolic-distance)

### Distance formulas for multiple geo points

(2026-11-qdrant-qdrant-release-notes) In 1.20.1, when a payload field holds multiple geo points, the `geo_distance` formula uses the point closest to the formula's origin. [Geo distance formulas](https://github.com/qdrant/qdrant/pull/11329)

### Maximal Marginal Relevance reranking

(1.15.0) Add `mmr` beside `nearest` to diversify search results. Set `candidates_limit` to size the candidate pool and `diversity` to tune the trade-off from `0.0` for relevance to `1.0` for diversity.

```http
POST /collections/{collection_name}/points/query
{
  "query": {
    "nearest": [0.01, 0.45, 0.67, 0.12],
    "mmr": {"diversity": 0.5, "candidates_limit": 100}
  },
  "limit": 10
}
```

### Relevance Feedback Query

(1.17.0) Use feedback on a few top results to refine a second retrieval pass. Pairs of more- and less-relevant examples adjust similarity scoring across the vector space.

### Reciprocal Rank Fusion constant and weights

(1.16.0) Set the Reciprocal Rank Fusion constant `k` to tune how heavily higher-ranked results influence the fused ranking.

(1.17.0) Assign weights to individual input queries to control how much each ranked list contributes to the fused results.

### Score thresholds in score-boosting queries

(1.17.0-update-2) Score-boosting queries now apply `score_threshold` when selecting results.

### Scalar-quantized L2 scores

(1.19.0-update-2) Scalar-quantized L2 scores use a corrected offset, which can change which results pass a fixed `score_threshold`.

### Best-score recommendation thresholds with Euclid distance

(2026-11-qdrant-qdrant-release-notes) Version 1.20.1 corrects how `score_threshold` is applied to recommendations that use the best-score strategy with Euclid distance. [Recommendation score thresholds](https://github.com/qdrant/qdrant/pull/11350)

### Missing point IDs in recommendation queries

(1.19.0-update-2) Recommendation queries in the Query API return an error if a referenced point ID is missing.

### Dimensions in average-vector recommendations

(1.19.1) Average-vector recommendations now require all positive and negative vector examples to have the same number of dimensions.

## Filtered vector search

### ACORN for filtered vector search

(1.16.0) Enable ACORN with the optional query-time `acorn` parameter when combined filters are hurting HNSW recall. It works with the existing index.

(2026-10-qdrant-qdrant-release-notes) ACORN can search an HNSW graph configured with `m: 0` using its payload-block links. [ACORN on payload links](https://github.com/qdrant/qdrant/pull/10907)

## Payload conditions and grouping

### Keyword prefix filtering

(1.19.0-update-2) Enable prefix matching on the field's keyword index, then use `match.prefix` in the filter. This condition matches SKUs that start with `AB-`. [Prefix matching](https://qdrant.tech/documentation/search/filtering/#prefix-match)

```json
{"key": "sku", "match": {"prefix": "AB-"}}
```

### Substring filtering

(2026-10-qdrant-qdrant-release-notes) Use `match.substring` to match a substring within a payload string. Substring filters require a full scan. [Substring match](https://qdrant.tech/documentation/search/filtering/#substring-match)

```json
{"key": "sku", "match": {"substring": "AB-"}}
```

### Slice filtering

(1.19.0-update-2) Use a slice condition to divide a scroll into deterministic subsets or to take a repeatable sample of points. [Slice filtering](https://qdrant.tech/documentation/search/filtering/#slice)

### Floating-point values with integer payload indexes

(1.17.0-update-2) An integer payload index now includes whole-number JSON values written as floats, such as `3.0`.

(1.18.1) Range filters on fields with an integer payload index now handle floating-point values correctly.

### Empty exclusion lists with a payload index

(1.18.1) An empty `match.except` list now matches any indexed value for the field. For example, `{"key": "category", "match": {"except": []}}` allows every indexed category value.

### Empty `match.any` lists on integer indexes

(1.18.2) A field condition with an empty `match.any` list is now accepted for a field with an integer payload index.

```json
{"key": "category_id", "match": {"any": []}}
```

### Large and empty min_should filters

(1.17.1) A `min_should` filter can now contain a large list of conditions without triggering the previous server panic.

(1.19.0-update-2) An empty `min_should` condition list with a positive `min_count` matches no points.

### Null matching on unindexed payload fields

(1.19.1) An `is_null` condition now matches explicit JSON nulls on unindexed payload fields.

### Minute-precision datetimes

(1.18.0-update-2) The datetime parser accepts values in `YYYY-MM-DDTHH:MM` format, such as `2026-05-11T15:04`.

### Grouping by an array element

(2026-10-qdrant-qdrant-release-notes) In 1.19.2, `group_by` handles a payload path with an explicit array index, such as `items[0].category`. [Array-index grouping](https://github.com/qdrant/qdrant/pull/10897)

### Grouping with unsupported payload values

(2026-11-qdrant-qdrant-release-notes) In 1.20.1, a `group_by` query can still return groups for supported values when many matching points have unsupported values in the grouping field. [Grouped query results](https://github.com/qdrant/qdrant/pull/11370)

## Timeouts, result shape, and read errors

### Search and point retrieval timeouts

(1.16.3) Search and point retrieval honor the request timeout while trying to access segments.

(2026-10-qdrant-qdrant-release-notes) The get points API accepts a `timeout` parameter in 1.20.0. [Get points timeout](https://github.com/qdrant/qdrant/pull/10235)

### Zero-limit queries and batch result positions

(1.17.0-update-2) Search aggregation now handles `limit: 0`.

(1.19.0-update-2) A zero-limit batch preserves an empty result list for each query, keeping response positions aligned with the input queries.

### Memory-mapped read errors

(1.19.1) Requests that encounter memory-mapped read errors now return the error to the caller.
