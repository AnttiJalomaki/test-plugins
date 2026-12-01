# Vector Search and Ranking

## Quantization and vector storage

### 1.5-bit and 2-bit binary quantization

*Source: 1.15.0.*

Binary quantization supports 1.5-bit and 2-bit encodings per vector dimension. The 2-bit encoding represents values near zero explicitly, improving precision for lower-dimensional vectors, while 1.5-bit encoding offers a middle ground between 1-bit and 2-bit storage.

### Asymmetric quantization

*Source: 1.15.0.*

Nearest-vector search can use binary encoding for stored vectors and 8-bit scalar encoding for queries. This can improve scoring precision while retaining the storage footprint of binary quantization.

### TurboQuant

*Source: 1.18.0.*

TurboQuant is available in 1-bit, 1.5-bit, 2-bit, and 4-bit configurations. It supports cosine, dot-product, and L2 distance metrics.

### 4-bit TurboQuant primary storage

*Source: 1.19.0-update-2.*

Use 4-bit TurboQuant as a vector field's primary storage datatype to store only the quantized representation and save the disk space used by original vectors. [Turbo4 vector storage](https://qdrant.tech/documentation/manage-data/vectors/#turbo4)

### Higher-precision TurboQuant vector storage

*Source: 2026-10-qdrant-qdrant-release-notes.*

Version 1.20.0 adds `turbo8` and `turbo16` as vector datatypes. Set `datatype` on the vector definition when creating the collection. [TurboQuant datatypes](https://qdrant.tech/documentation/manage-data/vectors/#turboquant-datatypes)

```json
{"vectors": {"size": 768, "distance": "Cosine", "datatype": "turbo8"}}
```

### Inline HNSW vector storage

*Source: 1.16.0.*

Enable quantization and set `inline_storage` to `true` in the collection's HNSW configuration. Inline storage reduces random reads during disk-based search and increases index storage requirements.

*Source: 2026-10-qdrant-qdrant-release-notes.*

In 1.20.0, with `hnsw_config.inline_storage` enabled, the graph file holds the sole stored copy of the vectors. [Inline storage](https://github.com/qdrant/qdrant/milestone/58?closed=1)

### Immutable segment mmap storage

*Source: 1.19.0-update-2.*

Immutable segments use single-file memory-mapped vector storage by default.

## HNSW graphs and GPU indexing

### ACORN for filtered vector search

*Source: 1.16.0.*

Enable ACORN with the optional query-time `acorn` parameter when combined filters are hurting HNSW recall. It works with the existing index.

*Source: 2026-10-qdrant-qdrant-release-notes.*

ACORN can search an HNSW graph configured with `m: 0` using its payload-block links. [ACORN on payload links](https://github.com/qdrant/qdrant/pull/10907)

### Payload index participation in HNSW

*Source: 1.17.0.*

Choose whether each payload field index adds extra HNSW edges. Disable these edges for fields used only in standalone payload filters.

*Source: 2026-10-qdrant-qdrant-release-notes.*

Changing `enable_hnsw` updates the payload index in place and leaves its existing data intact. [In-place payload index update](https://github.com/qdrant/qdrant/pull/10790)

### Default HNSW graph construction

*Source: 2026-11-qdrant-qdrant-release-notes.*

Version 1.20.2 restores classic HNSW construction as the default, so `ef_construct` again tunes graph quality on large segments. [HNSW construction default](https://github.com/qdrant/qdrant/pull/11553)

### Vulkan GPU indexing

*Source: 1.13.0.*

Self-hosted deployments can build HNSW indexes on Vulkan-capable GPUs, including compatible integrated GPUs. For Docker deployments, use a preconfigured GPU image and check the service logs to confirm that the GPU was detected and used.

### GPU indexing without an HNSW main graph

*Source: 1.18.0-update-2.*

GPU indexing now works for HNSW configurations that omit the main graph.

### GPU Docker base image

*Source: 2026-11-qdrant-qdrant-release-notes.*

GPU Docker images use Debian 13 starting in 1.20.1. [GPU Docker image](https://github.com/qdrant/qdrant/pull/11471)

## Ranking formulas and relevance

### Reranking by recency

*Source: 1.14.0.*

Add a `gauss_decay` term to `$score` in a query formula to boost prefetched results whose timestamps are closer to the target time. Set `target.datetime` to the current time, `x.datetime_key` to the datetime payload field, and `scale` in seconds.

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

*Source: 2026-10-qdrant-qdrant-release-notes.*

Score formulas support `max` and `min` for selecting an extremum and `acosh` for inverse hyperbolic cosine. [Max and min](https://qdrant.tech/documentation/search/search-relevance/#max-and-min) · [Hyperbolic distance](https://qdrant.tech/documentation/search/search-relevance/#hyperbolic-distance)

### Distance formulas for multiple geo points

*Source: 2026-11-qdrant-qdrant-release-notes.*

In 1.20.1, when a payload field holds multiple geo points, the `geo_distance` formula uses the point closest to the formula's origin. [Geo distance formulas](https://github.com/qdrant/qdrant/pull/11329)

### Maximal Marginal Relevance reranking

*Source: 1.15.0.*

Add `mmr` beside `nearest` to diversify search results. Set `candidates_limit` to size the candidate pool and `diversity` to tune the trade-off from `0.0` for relevance to `1.0` for diversity.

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

*Source: 1.17.0.*

Use feedback on a few top results to refine a second retrieval pass. Pairs of more- and less-relevant examples adjust similarity scoring across the vector space.

### Reciprocal Rank Fusion controls

*Source: 1.16.0.*

Set the Reciprocal Rank Fusion constant `k` to tune how heavily higher-ranked results influence the fused ranking.

*Source: 1.17.0.*

Assign weights to individual input queries to control how much each ranked list contributes to the fused results.

## Score thresholds and recommendation validation

### Score thresholds in score-boosting queries

*Source: 1.17.0-update-2.*

Score-boosting queries now apply `score_threshold` when selecting results.

### Scalar-quantized L2 scores

*Source: 1.19.0-update-2.*

Scalar-quantized L2 scores use a corrected offset, which can change which results pass a fixed `score_threshold`.

### Missing point IDs in recommendation queries

*Source: 1.19.0-update-2.*

Recommendation queries in the Query API return an error if a referenced point ID is missing.

### Dimensions in average-vector recommendations

*Source: 1.19.1.*

Average-vector recommendations now require all positive and negative vector examples to have the same number of dimensions.

### Best-score recommendation thresholds with Euclid distance

*Source: 2026-11-qdrant-qdrant-release-notes.*

Version 1.20.1 corrects how `score_threshold` is applied to recommendations that use the best-score strategy with Euclid distance. [Recommendation score thresholds](https://github.com/qdrant/qdrant/pull/11350)

## Query execution and grouping

### Search and point retrieval timeouts

*Source: 1.16.3.*

Search and point retrieval honor the request timeout while trying to access segments.

*Source: 2026-10-qdrant-qdrant-release-notes.*

The get points API accepts a `timeout` parameter in 1.20.0. [Get points timeout](https://github.com/qdrant/qdrant/pull/10235)

### Zero-limit queries and batch result positions

*Source: 1.17.0-update-2.*

Search aggregation now handles `limit: 0`.

*Source: 1.19.0-update-2.*

A zero-limit batch preserves an empty result list for each query, keeping response positions aligned with the input queries.

### Grouping by payload values

*Source: 2026-10-qdrant-qdrant-release-notes.*

In 1.19.2, `group_by` handles a payload path with an explicit array index, such as `items[0].category`. [Array-index grouping](https://github.com/qdrant/qdrant/pull/10897)

*Source: 2026-11-qdrant-qdrant-release-notes.*

In 1.20.1, a `group_by` query can still return groups for supported values when many matching points have unsupported values in the grouping field. [Grouped query results](https://github.com/qdrant/qdrant/pull/11370)

### Web UI point search

*Source: 1.17.0.*

Use the collection's point search to find points similar to an existing point, filter by payload values, or look up a point by ID.
