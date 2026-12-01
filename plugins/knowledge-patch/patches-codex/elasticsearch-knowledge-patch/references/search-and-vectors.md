# Search, Semantic Fields, and Vectors

## Semantic field mappings, inference, and retrieval

### `semantic_text` general availability

*Attribution: 8.18.0.*

The `semantic_text` field type is generally available. It integrates inference into the field mapping workflow for semantic search.

### Querying and highlighting semantic fields

*Attribution: 9.0.0.*

`semantic_text` accepts `match` queries and supports semantic highlighting. Use `sparse_vector` or `knn` with a field backed by sparse or dense embeddings, respectively.

### Semantic field format on upgrade

*Attribution: 9.0.0.*

The new `semantic_text` storage format applies to newly created indices. Indices upgraded from 8.x retain the legacy format.

### Semantic field vector and chunking controls

*Attribution: 9.1.0.*

Configure vector indexing with `index_options` and chunking on the `semantic_text` field mapping. Compatible models default to BBQ for new fields, and bit-vector embeddings are supported.

### Semantic field retrieval and search

*Attribution: 9.2.0.*

The `fields` API can return the indexed chunks of `semantic_text`, and the field’s embeddings can be included in `_source`. A `semantic` query supports multiple inference IDs, and cross-cluster semantic search supports `ccs_minimize_roundtrips=true`.

### `semantic_text` inference and search

*Attribution: 9.3.0.*

New `semantic_text` fields use hosted sparse inference by default when available, and existing mappings accept updates to `inference_id`. Dense semantic queries apply filters before vector search automatically, and cross-cluster semantic search supports `ccs_minimize_roundtrips=false`.

### Adding semantic fields to existing indices

In 9.0.7 and 9.1.4, adding a `semantic_text` mapping to an index created before 8.11.0 is rejected. Reindex into a new index to use the field with that data. [Release note reference](https://github.com/elastic/elasticsearch/pull/133080)

### Semantic multi-fields

A mapping can use `semantic_text` as a multi-field, for example `{"body": {"type": "text", "fields": {"semantic": {"type": "semantic_text"}}}}` under `properties`. This lets the same input support lexical search on `body` and semantic search on `body.semantic`. [Release note](https://github.com/elastic/elasticsearch/pull/120128)

### Inference field discovery

In 9.5.0, field capabilities reports an inference flag that clients can use to identify inference fields.

### Source filtering for inference fields

In 9.3.5 and 9.4.2, REST requests that omit `exclude_inference_fields` use the value of `exclude_vectors` for that option.

### Multipage PDFs in semantic fields

*Attribution: 2026-10-elasticsearch-release-notes.*

Version 9.5.5 supports ingesting multipage PDFs into semantic fields. [Release note](https://github.com/elastic/elasticsearch/pull/159641)

### Inference ID preservation during mapping updates

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.10 and 9.5.7, a `semantic_text` mapping update that omits `inference_id` keeps the field's current endpoint. [Release note](https://github.com/elastic/elasticsearch/pull/165645)

## Dense, sparse, and multi-vector indexes

### Multi-vector reranking with `rank_vectors`

*Attribution: 8.18.0.*

The experimental `rank_vectors` field type stores multiple dense vectors per document for second-stage reranking with late-interaction models such as ColBERT and ColPali.

### BBQ vector indexes

BBQ vector indexes are generally available in 9.0.0. [Release note](https://github.com/elastic/elasticsearch/pull/121105)

### DiskBBQ vector indexes

*Attribution: 9.2.0.*

Set `index_options.type` to `bbq_disk` on a `dense_vector` field to use DiskBBQ. It supports floating-point vectors and uses single-bit quantization. Use `num_candidates` or `visit_percentage` to tune kNN search breadth.

```http
PUT /vectors
{"mappings": {"properties": {"vector": {"type": "dense_vector", "index_options": {"type": "bbq_disk"}}}}}
```

### Vector index defaults and controls

*Attribution: 9.4.0.*

New dense vector indexes default to `bbq_disk`, and new dense `semantic_text` fields inherit this default and use `bfloat16`. DiskBBQ supports configurable 1-, 2-, 4-, and 7-bit quantization, and HNSW dense vectors accept `flat_index_threshold`.

### Bfloat16 vectors and on-disk rescoring

*Attribution: 9.3.0.*

`element_type: bfloat16` stores two bytes per component and rounds float inputs at index time. `dense_vector`, `rank_vectors`, and dense `semantic_text` support bfloat16, and `index_options.on_disk_rescore: true` lets kNN rescoring read original values from disk, including with DiskBBQ.

```json
{"type": "dense_vector", "dims": 128, "element_type": "bfloat16", "index_options": {"type": "bbq_disk", "on_disk_rescore": true}}
```

### Updating dense-vector quantization

*Attribution: 9.1.0.*

Existing `dense_vector` mappings can be updated to use `bbq_flat` or `bbq_hnsw` as the index type.

### Sparse-vector token pruning is generally available

*Attribution: 8.19.0.*

Token pruning for `sparse_vector` queries moves from technical preview to general availability in 8.19.0 and 9.1.0.

### Sparse-vector mapping defaults

*Attribution: 9.1.0.*

Set the default token-pruning behavior for queries on the `sparse_vector` field mapping.

### Float query vectors for byte fields

*Attribution: 9.1.0.*

Painless `dotProduct` and `cosineSimilarity` accept float query vectors when the indexed vector field uses bytes.

### Reading older bfloat16 vector indices

*Attribution: 2026-09-elasticsearch-release-notes.*

Versions 9.4.7 and 9.5.3 fix reads of `bfloat16` vector values in older index formats with a different byte order. [Release note](https://github.com/elastic/elasticsearch/pull/157730)

## kNN candidates, rescoring, filters, and inner hits

### Quantized kNN rescoring

*Attribution: 9.0.0.*

Use `"rescore_vector": {"oversample": 2.0}` inside a `knn` clause on a quantized vector field to collect extra candidates and rescore them with their original vectors.

### Quantized vector rescoring defaults

*Attribution: 9.1.0.*

Quantized index types can set rescoring defaults at mapping time, and `bbq_hnsw` and `bbq_flat` have a default oversampling factor. To bypass oversampling and rescoring for a request, set `"rescore_vector": {"oversample": 0}`.

### Direct I/O for BBQ rescoring

*Attribution: 9.2.0.*

Set the JVM option `-Dvector.rescoring.directio=true` on vector search nodes to use direct I/O during BBQ rescoring. This can reduce high latency when vector data exceeds the available page cache.

### Vector reindexing and nested filters

*Attribution: 9.2.0.*

Reindex carries vector values even when stored `_source` omits them. kNN queries support filters on nested metadata.

### Optional kNN retriever candidates

In 9.5.0, `num_candidates` can be omitted from a kNN retriever definition.

### kNN pre-filtering on inference fields

*Attribution: 2026-09-elasticsearch-release-notes.*

Versions 9.4.7, 9.5.3, and 9.5.4 correct automatic kNN pre-filtering for `exists` queries on inference fields. [Release note](https://github.com/elastic/elasticsearch/pull/158296)

### Nested kNN scoring

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.6, nested kNN `inner_hits` use the same scoring as the query phase. [Release note](https://github.com/elastic/elasticsearch/pull/156332)

### kNN inner hits on older quantized segments

*Attribution: 2026-11-elasticsearch-release-notes.*

Version 9.5.7 fixes kNN `inner_hits` failures on `int8_hnsw` segments written before 9.2. [Release note](https://github.com/elastic/elasticsearch/pull/164526)

## GPU indexing and memory statistics

### Vector input and GPU indexing

*Attribution: 9.3.0.*

Dense vector values can be indexed from base64 input. GPU indexing is limited to `float` vectors, supports cosine similarity with cuVS 2025.12, and can be used for `semantic_text` with `hnsw` or `int8_hnsw`.

### GPU vector indexing per node

In 9.2.3, set `vectors.indexing.use_gpu: false` in a node's configuration to disable GPU vector indexing on that node.

### GPU similarity for quantized HNSW

In 9.2.1, GPU indexing for `int8_hnsw` switches from `dot_product` to `cosine` support and excludes `max_inner_product`. [Release note reference](https://github.com/elastic/elasticsearch/pull/136881)

### Dense vector off-heap statistics

In 9.1.0, Nodes Stats and Index Stats report off-heap memory statistics for dense vectors. [Release note reference](https://github.com/elastic/elasticsearch/pull/126704)

## Retrievers, reranking, and result diversification

### Linear retriever score controls

*Attribution: 9.1.0.*

A linear retriever supports `l2_norm` to normalize child scores and `min_score` to filter results by score.

### Retriever weights and normalization

*Attribution: 9.2.0.*

RRF supports weighted child retrievers and per-field weights in its simplified syntax. Both simplified RRF and linear retrievers can query multiple indices, and the linear retriever accepts a top-level `normalizer`.

### Script rescoring and document chunk reranking

*Attribution: 9.2.0.*

Search supports script-based rescoring. The `text_similarity_reranker` supports `chunk_rescorer` for scoring contextual snippets from a field.

In 9.4.0, `chunk_rescorer` is generally available on the text similarity reranker, which defaults to chunking settings chosen for its inference ID. In 9.3.0, explain and profile output can show when `chunk_rescorer` was used.

### Rescoring inside a retriever tree

Wrap a retriever in `rescorer` to apply search rescoring to that retriever's candidates.

```http
POST /articles/_search
{
  "retriever": {
    "rescorer": {
      "retriever": {"standard": {"query": {"match": {"body": "quick fox"}}}},
      "rescore": {
        "window_size": 50,
        "query": {"rescore_query": {"match_phrase": {"body": "quick fox"}}}
      }
    }
  }
}
```

[Release note](https://github.com/elastic/elasticsearch/pull/118585)

### Default reranker endpoint

If a `text_similarity_reranker` omits `inference_id`, it uses the built-in `.rerank-v1-elasticsearch` endpoint. [Default endpoint](https://github.com/elastic/elasticsearch/pull/117939) · [Retriever default](https://github.com/elastic/elasticsearch/pull/120551)

### Text similarity reranker fallback

In 9.1.0, the text similarity reranker can be configured to return the underlying retriever’s results when reranking fails. [Release note reference](https://github.com/elastic/elasticsearch/pull/121784)

### Pinned retriever

In 9.1.0, the pinned retriever promotes designated documents ahead of the results from a child retriever. The child retriever can use non-score secondary sort keys. [Pinned retriever](https://github.com/elastic/elasticsearch/pull/126401) · [Secondary sorting](https://github.com/elastic/elasticsearch/pull/128323)

### MMR result diversification

*Attribution: 9.3.0.*

The maximum marginal relevance (MMR) retriever reranks candidates to balance relevance with diversity. It can reduce near-duplicates in the returned set.

### Result diversification

*Attribution: 9.4.0.*

ES|QL has an `MMR` command for diversification in a query pipeline, and the MMR retriever accepts `semantic_text` fields.

## Analyzers and synonyms

### Synonyms API refresh control

*Attribution: 9.1.0.*

Use `refresh=true` on synonym PUT and DELETE requests to wait for the synonyms index to reflect the change and for analyzers to reload.

### Synonym sets and rule limits

In 9.5.0, `PUT /_synonyms/my-set?append=true` appends rules to an existing set, and a filter can use multiple API-managed sets. The synonym rule limit rises from 10,000 to 100,000 and is configurable at cluster level.

### Synonym pagination

In 9.5.0, synonym listings support `search_after` pagination.

### Custom ICU transliteration rules

In 9.4.0, the `icu_transform` token filter supports custom transliteration rulesets. [Release note reference](https://github.com/elastic/elasticsearch/pull/143060)

### Analysis filter character limits

*Attribution: 2026-09-elasticsearch-release-notes.*

Version 9.4.7 adds an option to cap the number of characters handled by analysis filters. [Release note](https://github.com/elastic/elasticsearch/pull/158713)

### MinHash token filter limits

*Attribution: 2026-09-elasticsearch-release-notes.*

Versions 9.4.7, 9.5.3, and 9.5.4 enforce bounds on `min_hash` token filter parameters. Check custom analyzers with large parameter values when upgrading. [Parameter bounds](https://github.com/elastic/elasticsearch/pull/158211) · [Memory limits](https://github.com/elastic/elasticsearch/pull/154480)

### Shard recovery with missing synonym sets

Shard recovery can proceed when an existing index references a synonym set that is missing. [Release note](https://github.com/elastic/elasticsearch/pull/125659)

## Query limits, sorting, aggregation, and pagination

### Search query limits

*Attribution: 9.4.0.*

The `ids` query is capped by the index’s maximum result window. A `match` query that expands past the allowed clause count now fails.

### Search timeout coverage

In 9.3.8 and 9.4.4, the search timeout applies to query rewriting, including the distributed frequency search (DFS) phase. In 9.5.0, timed-out shard requests skip retries on replicas.

### Interval pattern length limit

In 9.4.5 and 9.5.0, interval queries apply `max_regex_length` to their `regexp` and `wildcard` rules.

### Aggregation and retriever nesting limits

In 9.5.2, requests with deeply nested aggregations can fail under a nesting limit. In 9.4.5 and 9.5.0, nested retrievers are also subject to a hardcoded limit.

In 9.4.6 and 9.5.2, `search.aggs.max_nested_depth` controls how deeply requests can nest aggregations.

### `multi_terms` field limit

*Attribution: 2026-10-elasticsearch-release-notes.*

In 9.4.8 and 9.5.5, a `multi_terms` aggregation accepts at most 128 fields in its `terms` list. [Release note](https://github.com/elastic/elasticsearch/pull/157906)

### Terms lookup limits during rewrite

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.9 and 9.5.6, `terms` lookup deduplicates fetches and enforces `index.max_terms_count` during query rewrite. [Release note](https://github.com/elastic/elasticsearch/pull/159241)

### Intervals rule expansion errors

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.9 and 9.5.6, a search returns HTTP `400` when an `intervals` rule expands to too many terms. [Release note](https://github.com/elastic/elasticsearch/pull/162833)

### Search pagination validation

In 9.4.6 and 9.5.2, `search_after` rejects explicit `null` values, and transient search queue rejections preserve the scroll context so the client can retry.

### Integer sorting on older indices

*Attribution: 2026-09-elasticsearch-release-notes.*

Version 9.4.6 corrects nested and `mode`-based sorts on `integer` fields for indices created before 8.19 or in 9.0.x. [Release note](https://github.com/elastic/elasticsearch/pull/155580)

### Field collapse on binary doc values

*Attribution: 2026-11-elasticsearch-release-notes.*

Version 9.4.9 supports `collapse` on high-cardinality `keyword` fields. In 9.5.6 this includes `keyword` fields backed by binary doc values in columnar index modes. [Release note](https://github.com/elastic/elasticsearch/pull/160941)

### User-defined `_type` fields in search responses

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.6, read a user-defined `_type` field from document data such as `_source._type`. The search response omits that value from hit metadata. [Release note](https://github.com/elastic/elasticsearch/pull/155706)

### Term vectors for artificial nested documents

In 9.2.0, the Term Vectors API supports nested fields when the request supplies an artificial document in `doc`. [Release note reference](https://github.com/elastic/elasticsearch/pull/92568)

### Field-level security for percolation

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.9 and 9.5.6, field-level security applies to `constant_keyword` fields at runtime in new or reindexed percolator queries. [Release note](https://github.com/elastic/elasticsearch/pull/162302)

## Cross-cluster and cross-project search contexts

### Cross-project search routing

*Attribution: 9.3.0.*

Use `project_routing` with `_search`, `_async_search`, `_msearch`, EQL, SQL and JDBC. Field capabilities can take it in the request body, and point-in-time handles can be opened and closed across projects.

### SQL clients and cross-project routing

*Attribution: 9.4.0.*

SQL JDBC and CLI clients accept API-key authentication, and the CLI accepts `project_routing`. Cross-project search supports templated search requests, data streams, and scroll.

### Cross-cluster point-in-time metadata

In 9.5.0, the open point-in-time response includes `_clusters` for cross-cluster requests so clients can inspect cluster participation when opening the point in time.

### Cross-cluster point-in-time searches during upgrades

*Attribution: 2026-10-elasticsearch-release-notes.*

Versions 9.4.8 and 9.5.5 fix the `unknown transport version` error when a cross-cluster search uses a point in time across mixed versions. [Release note](https://github.com/elastic/elasticsearch/pull/159248)

### Missing remote indices during inference rewrite

*Attribution: 2026-10-elasticsearch-release-notes.*

In 9.4.8 and 9.5.5, cross-cluster search tolerates missing remote indices during the inference rewrite. [Release note](https://github.com/elastic/elasticsearch/pull/160207)

### Pagination in interim cross-cluster search responses

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.5.7, interim async cross-cluster search results honor the original search's `from` and `size`. [Release note](https://github.com/elastic/elasticsearch/pull/163290)

### Async result retrieval

*Attribution: 9.4.0.*

Use `?return_intermediate_results=false` on async result retrieval to suppress partial results. Async task status exposes `keep_alive`.

### Scroll or point-in-time node loss

In 9.4.0, a scroll or point-in-time request that references a departed node returns HTTP 404. Reopen the search context before retrying.

## Search execution, caches, templates, and SQL

### Batched search query phase

In 9.5.0, `search.batched_query_phase` is on by default. It groups query-phase work for shards on the same data node and performs partial reductions there.

### Count API statistics groups

In 9.5.0, assign Count API requests to a statistics group with `stats`, for example `GET /events/_count?stats=event-counts`.

### Clearing only the request cache

In 9.3.4 and 9.4.0, `POST /events/_cache/clear?request=true` clears only the request cache for the selected index.

### Multi-search template limits and cancellation

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.7 and 9.5.4, `_msearch/template` uses `_msearch` memory bounds and cancellation behavior, and its activity is included in multi-search metrics. [Release note](https://github.com/elastic/elasticsearch/pull/157642)

### SQL string insertion result limit

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.7 and 9.5.3, the SQL string function `INSERT` applies the result size limit to its output. [Release note](https://github.com/elastic/elasticsearch/pull/157752)
