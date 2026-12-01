# Search, Vectors, Reranking, and Inference

## Semantic field mappings, inference, and retrieval

### `semantic_text` general availability

**8.18.0.** The `semantic_text` field type is generally available. It integrates inference into the field mapping workflow for semantic search.

### Semantic multi-fields

A mapping can use `semantic_text` as a multi-field, for example `{"body": {"type": "text", "fields": {"semantic": {"type": "semantic_text"}}}}` under `properties`. This lets the same input support lexical search on `body` and semantic search on `body.semantic`. [Release note](https://github.com/elastic/elasticsearch/pull/120128)

### Querying and highlighting semantic fields

**9.0.0.** `semantic_text` accepts `match` queries and supports semantic highlighting. Use `sparse_vector` or `knn` with a field backed by sparse or dense embeddings, respectively.

### Semantic field format on upgrade

**9.0.0.** The new `semantic_text` storage format applies to newly created indices. Indices upgraded from 8.x retain the legacy format.

### Adding semantic fields to existing indices

In 9.0.7 and 9.1.4, adding a `semantic_text` mapping to an index created before 8.11.0 is rejected. Reindex into a new index to use the field with that data. [Release note reference](https://github.com/elastic/elasticsearch/pull/133080)

### Semantic field vector and chunking controls

**9.1.0.** Configure vector indexing with `index_options` and chunking on the `semantic_text` field mapping. Compatible models default to BBQ for new fields, and bit-vector embeddings are supported.

### Semantic field retrieval and search

**9.2.0.** The `fields` API can return the indexed chunks of `semantic_text`, and the field’s embeddings can be included in `_source`. A `semantic` query supports multiple inference IDs, and cross-cluster semantic search supports `ccs_minimize_roundtrips=true`.

### `semantic_text` inference and search

**9.3.0.** New `semantic_text` fields use hosted sparse inference by default when available, and existing mappings accept updates to `inference_id`. Dense semantic queries apply filters before vector search automatically, and cross-cluster semantic search supports `ccs_minimize_roundtrips=false`.

### Inference ID preservation during mapping updates

In 9.4.10 and 9.5.7, a `semantic_text` mapping update that omits `inference_id` keeps the field's current endpoint. [Release note](https://github.com/elastic/elasticsearch/pull/165645)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Multipage PDFs in semantic fields

Version 9.5.5 supports ingesting multipage PDFs into semantic fields. [Release note](https://github.com/elastic/elasticsearch/pull/159641)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### Inference field discovery

In 9.5.0, field capabilities reports an inference flag that clients can use to identify inference fields.

### Source filtering for inference fields

In 9.3.5 and 9.4.2, REST requests that omit `exclude_inference_fields` use the value of `exclude_vectors` for that option.

## Vector representations, indexing, and rescoring

### Multi-vector reranking with `rank_vectors`

**8.18.0.** The experimental `rank_vectors` field type stores multiple dense vectors per document for second-stage reranking with late-interaction models such as ColBERT and ColPali.

### BBQ vector indexes

BBQ vector indexes are generally available in 9.0.0. [Release note](https://github.com/elastic/elasticsearch/pull/121105)

### DiskBBQ vector indexes

**9.2.0.** Set `index_options.type` to `bbq_disk` on a `dense_vector` field to use DiskBBQ. It supports floating-point vectors and uses single-bit quantization. Use `num_candidates` or `visit_percentage` to tune kNN search breadth.

```http
PUT /vectors
{"mappings": {"properties": {"vector": {"type": "dense_vector", "index_options": {"type": "bbq_disk"}}}}}
```

### Vector index defaults and controls

**9.4.0.** New dense vector indexes default to `bbq_disk`, and new dense `semantic_text` fields inherit this default and use `bfloat16`. DiskBBQ supports configurable 1-, 2-, 4-, and 7-bit quantization, and HNSW dense vectors accept `flat_index_threshold`.

### Bfloat16 vectors and on-disk rescoring

**9.3.0.** `element_type: bfloat16` stores two bytes per component and rounds float inputs at index time. `dense_vector`, `rank_vectors`, and dense `semantic_text` support bfloat16, and `index_options.on_disk_rescore: true` lets kNN rescoring read original values from disk, including with DiskBBQ.

```json
{"type": "dense_vector", "dims": 128, "element_type": "bfloat16", "index_options": {"type": "bbq_disk", "on_disk_rescore": true}}
```

### Updating dense-vector quantization

**9.1.0.** Existing `dense_vector` mappings can be updated to use `bbq_flat` or `bbq_hnsw` as the index type.

### Vector storage in new indices

Starting in 9.2.0, `exclude_source_vectors` is enabled by default for new indices, so stored `_source` omits vector values.

### Vector reindexing and nested filters

**9.2.0.** Reindex carries vector values even when stored `_source` omits them. kNN queries support filters on nested metadata.

### Quantized kNN rescoring

**9.0.0.** Use `"rescore_vector": {"oversample": 2.0}` inside a `knn` clause on a quantized vector field to collect extra candidates and rescore them with their original vectors.

### Quantized vector rescoring defaults

**9.1.0.** Quantized index types can set rescoring defaults at mapping time, and `bbq_hnsw` and `bbq_flat` have a default oversampling factor. To bypass oversampling and rescoring for a request, set `"rescore_vector": {"oversample": 0}`.

### Direct I/O for BBQ rescoring

**9.2.0.** Set the JVM option `-Dvector.rescoring.directio=true` on vector search nodes to use direct I/O during BBQ rescoring. This can reduce high latency when vector data exceeds the available page cache.

### Vector input and GPU indexing

**9.3.0.** Dense vector values can be indexed from base64 input. GPU indexing is limited to `float` vectors, supports cosine similarity with cuVS 2025.12, and can be used for `semantic_text` with `hnsw` or `int8_hnsw`.

### GPU vector indexing per node

In 9.2.3, set `vectors.indexing.use_gpu: false` in a node's configuration to disable GPU vector indexing on that node.

### GPU similarity for quantized HNSW

In 9.2.1, GPU indexing for `int8_hnsw` switches from `dot_product` to `cosine` support and excludes `max_inner_product`. [Release note reference](https://github.com/elastic/elasticsearch/pull/136881)

### Float query vectors for byte fields

**9.1.0.** Painless `dotProduct` and `cosineSimilarity` accept float query vectors when the indexed vector field uses bytes.

### Sparse-vector pruning availability and mapping defaults

**8.19.0.** Token pruning for `sparse_vector` queries moves from technical preview to general availability in 8.19.0 and 9.1.0.

**9.1.0.** Set the default token-pruning behavior for queries on the `sparse_vector` field mapping.

### Nested kNN scoring

In 9.4.6, nested kNN `inner_hits` use the same scoring as the query phase. [Release note](https://github.com/elastic/elasticsearch/pull/156332)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### kNN pre-filtering on inference fields

Versions 9.4.7, 9.5.3, and 9.5.4 correct automatic kNN pre-filtering for `exists` queries on inference fields. [Release note](https://github.com/elastic/elasticsearch/pull/158296)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Reading older bfloat16 vector indices

Versions 9.4.7 and 9.5.3 fix reads of `bfloat16` vector values in older index formats with a different byte order. [Release note](https://github.com/elastic/elasticsearch/pull/157730)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### kNN inner hits on older quantized segments

Version 9.5.7 fixes kNN `inner_hits` failures on `int8_hnsw` segments written before 9.2. [Release note](https://github.com/elastic/elasticsearch/pull/164526)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## Retrievers and result reranking

### Linear retriever score controls

**9.1.0.** A linear retriever supports `l2_norm` to normalize child scores and `min_score` to filter results by score.

### Retriever weights and normalization

**9.2.0.** RRF supports weighted child retrievers and per-field weights in its simplified syntax. Both simplified RRF and linear retrievers can query multiple indices, and the linear retriever accepts a top-level `normalizer`.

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

### Script rescoring and contextual snippet reranking

**9.2.0.** Search supports script-based rescoring. The `text_similarity_reranker` supports `chunk_rescorer` for scoring contextual snippets from a field.

In 9.4.0, `chunk_rescorer` is generally available on the text similarity reranker, which defaults to chunking settings chosen for its inference ID. In 9.3.0, explain and profile output can show when `chunk_rescorer` was used.

### Default reranker endpoint

If a `text_similarity_reranker` omits `inference_id`, it uses the built-in `.rerank-v1-elasticsearch` endpoint. [Default endpoint](https://github.com/elastic/elasticsearch/pull/117939) · [Retriever default](https://github.com/elastic/elasticsearch/pull/120551)

### Text similarity reranker fallback

In 9.1.0, the text similarity reranker can be configured to return the underlying retriever’s results when reranking fails. [Release note reference](https://github.com/elastic/elasticsearch/pull/121784)

### Pinned retriever

In 9.1.0, the pinned retriever promotes designated documents ahead of the results from a child retriever. The child retriever can use non-score secondary sort keys. [Pinned retriever](https://github.com/elastic/elasticsearch/pull/126401) · [Secondary sorting](https://github.com/elastic/elasticsearch/pull/128323)

### MMR result diversification

**9.3.0.** The maximum marginal relevance (MMR) retriever reranks candidates to balance relevance with diversity. It can reduce near-duplicates in the returned set.

### Result diversification

**9.4.0.** ES|QL has an `MMR` command for diversification in a query pipeline, and the MMR retriever accepts `semantic_text` fields.

### Optional kNN retriever candidates

In 9.5.0, `num_candidates` can be omitted from a kNN retriever definition.

## Inference endpoints, requests, services, and licensing

### Inference licensing

Version 9.0.0 adds Enterprise license enforcement to Inference API actions, including inference for `semantic_text` fields. [Inference API](https://github.com/elastic/elasticsearch/pull/119893) · [Semantic field inference](https://github.com/elastic/elasticsearch/pull/122293)

### Hosted inference controls

**9.3.0.** The hosted inference service requires a Basic license, supports the `completion` task, and accepts `max_batch_size` in its dense and sparse service settings. Custom sparse embedding endpoints accept `chunking_settings`.

### Inference IDs referenced by mappings

In 9.1.7 and 9.2.1, endpoint creation rejects an inference ID already referenced by an existing mapping. Create the inference endpoint before adding a mapping that references its ID. [Release note reference](https://github.com/elastic/elasticsearch/pull/137055)

### Inference endpoint creation timeout

In 9.1.0, inference endpoint creation accepts a request timeout, for example `PUT /_inference/text_embedding/my-endpoint?timeout=60s` with the endpoint configuration in the body. [Release note reference](https://github.com/elastic/elasticsearch/pull/126805)

### Updating an inference endpoint

Send endpoint updates with `PUT /_inference/<task_type>/<inference_id>/_update`. [Release note](https://github.com/elastic/elasticsearch/pull/121048)

### Inference credential rotation

Version 9.5.3 fixes credential rotation through the inference endpoint `_update` API. [Release note](https://github.com/elastic/elasticsearch/pull/157214)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Force-deleting unusable inference endpoints

In 9.2.0, forced endpoint deletion can remove endpoints with invalid models and can proceed if stopping the model deployment fails. Use `DELETE /_inference/<id>?force=true`. [Release note reference](https://github.com/elastic/elasticsearch/pull/129090)

### Inference endpoint chunking

**9.1.0.** Set `"chunking_settings": {"strategy": "none"}` when you need an inference endpoint to keep each input intact. A recursive chunking strategy is also available.

### Recursive chunking separator limit

Versions 9.4.8 and 9.5.5 cap the size of the separator list for recursive inference chunking. [Release note](https://github.com/elastic/elasticsearch/pull/158589)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### Inference embedding input type

**9.1.0.** For a `text_embedding` inference request, set `input_type` at the root of the request body to select how the service treats the input.

### Query fields on embedding requests

In 9.2.0, the Inference API rejects embedding requests that contain `query`. Supply the text as `input`. [Release note reference](https://github.com/elastic/elasticsearch/pull/131641)

### Inference scale-to-zero delay

**9.1.0.** Adaptive allocations now use a configurable scale-to-zero delay that defaults to 24 hours.

### Inference requests

**9.4.0.** Chat completion integrations accept multimodal inputs, and chat completions with reasoning no longer accept `max_tokens`. Base64 embedding inputs must use data URIs, and inference timeouts return HTTP 504.

### Inference secret parameters

In 9.3.8 and 9.4.4, the Inference API rejects attempts to override `secret_parameters`.

### Inference timeout controls

In 9.5.0, the inference endpoint update API accepts a timeout, and ES|QL adds timeouts to `COMPLETION`, `RERANK`, and `TEXT_EMBEDDING`. Inference defaults can vary by task type.

### Multimodal embeddings

In 9.5.0, the embedding task supports audio, video, and PDF inputs alongside its existing modalities. The ES|QL `EMBEDDING` function produces dense vectors from multimodal input.

### Multimodal reranking

In 9.5.0, the hosted inference reranker supports images. Its rerank request format represents the query and documents as objects to carry multimodal content.

### Inference task and endpoint support

In 9.5.0, the `anthropic` service accepts `chat_completion`, the `openai` service supports the `embedding` task and OAuth2, and the `googlevertexai` service supports global endpoints.

### Reasoning effort in chat completions

In 9.4.8 and 9.5.5, the Inference API forwards the requested reasoning effort for chat completions through the `openai` service. [Release note](https://github.com/elastic/elasticsearch/pull/156505)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### Thought signatures in inference chat completions

In 9.4.9 and 9.5.6, the Inference API supports thought signatures for the 3.x model family identified in the release note. Thought signatures carry context across tool-call turns. [Release note](https://github.com/elastic/elasticsearch/pull/160167)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## Machine-learning model validation and datafeeds

### Machine-learning datafeeds and allocations

**9.3.0.** Set `close_job: true` when stopping a datafeed to also close its associated job. Low-priority model deployments reject `max_number_of_allocations` values above 1.

### Trained model deployment validation

In 9.4.1 and 9.5.0, native inference validates TorchScript model graphs when loading models. The 9.4.5 and 9.5.1 releases reject model custom state hooks, and the 9.3.5 and 9.4.1 releases restrict model filesystem access.

### TorchScript model loading

In 9.4.6, 9.4.7, and 9.5.4, model loading fails if the pre-load scan for custom state hooks is incomplete. Models that use `inductor::_reinterpret_tensor` are also rejected. [Incomplete scans](https://github.com/elastic/ml-cpp/pull/3149) · [Rejected operator](https://github.com/elastic/ml-cpp/pull/3078)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Skipped clusters in datafeed stats

In 9.4.7 and 9.5.3, machine-learning datafeed stats report skipped clusters after a cross-cluster search failure. [Release note](https://github.com/elastic/elasticsearch/pull/157567)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### HTTP errors when machine-learning nodes are exhausted

Versions 9.4.7 and 9.5.4 return HTTP `4xx` status codes when machine-learning nodes are exhausted. [Release note](https://github.com/elastic/elasticsearch/pull/155310)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Datafeed shutdown after extraction failures

In 9.4.8, a machine-learning datafeed stops automatically after consecutive extraction failures. [Release note](https://github.com/elastic/elasticsearch/pull/159554)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

## Analysis and synonyms

### Analyzer output changes

The `persian` analyzer stems by default in 9.0.0, and the `german2` Snowball stemmer is an alias for `german`. The Snowball stemmers and Nori's Korean dictionary were also updated, which can change emitted tokens.

### Custom ICU transliteration rules

In 9.4.0, the `icu_transform` token filter supports custom transliteration rulesets. [Release note reference](https://github.com/elastic/elasticsearch/pull/143060)

### Analysis filter character limits

Version 9.4.7 adds an option to cap the number of characters handled by analysis filters. [Release note](https://github.com/elastic/elasticsearch/pull/158713)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### MinHash token filter limits

Versions 9.4.7, 9.5.3, and 9.5.4 enforce bounds on `min_hash` token filter parameters. Check custom analyzers with large parameter values when upgrading. [Parameter bounds](https://github.com/elastic/elasticsearch/pull/158211) · [Memory limits](https://github.com/elastic/elasticsearch/pull/154480)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Synonyms API refresh control

**9.1.0.** Use `refresh=true` on synonym PUT and DELETE requests to wait for the synonyms index to reflect the change and for analyzers to reload.

### Synonym sets and rule limits

In 9.5.0, `PUT /_synonyms/my-set?append=true` appends rules to an existing set, and a filter can use multiple API-managed sets. The synonym rule limit rises from 10,000 to 100,000 and is configurable at cluster level.

### Synonym pagination

In 9.5.0, synonym listings support `search_after` pagination.

### Shard recovery with missing synonym sets

Shard recovery can proceed when an existing index references a synonym set that is missing. [Release note](https://github.com/elastic/elasticsearch/pull/125659)

## Search limits, scoring, sorting, and response handling

### Search query limits

**9.4.0.** The `ids` query is capped by the index’s maximum result window. A `match` query that expands past the allowed clause count now fails.

### Search timeout coverage

In 9.3.8 and 9.4.4, the search timeout applies to query rewriting, including the distributed frequency search (DFS) phase. In 9.5.0, timed-out shard requests skip retries on replicas.

### Interval pattern length limit

In 9.4.5 and 9.5.0, interval queries apply `max_regex_length` to their `regexp` and `wildcard` rules.

### Intervals rule expansion errors

In 9.4.9 and 9.5.6, a search returns HTTP `400` when an `intervals` rule expands to too many terms. [Release note](https://github.com/elastic/elasticsearch/pull/162833)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Aggregation and retriever nesting

In 9.5.2, requests with deeply nested aggregations can fail under a nesting limit. In 9.4.5 and 9.5.0, nested retrievers are also subject to a hardcoded limit.

### Configurable aggregation depth

In 9.4.6 and 9.5.2, `search.aggs.max_nested_depth` controls how deeply requests can nest aggregations.

### `multi_terms` field limit

In 9.4.8 and 9.5.5, a `multi_terms` aggregation accepts at most 128 fields in its `terms` list. [Release note](https://github.com/elastic/elasticsearch/pull/157906)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### Terms lookup limits during rewrite

In 9.4.9 and 9.5.6, `terms` lookup deduplicates fetches and enforces `index.max_terms_count` during query rewrite. [Release note](https://github.com/elastic/elasticsearch/pull/159241)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Boolean date histograms

In 9.0.0, `date_histogram` rejects boolean fields.

### Highlighting source option

Remove `force_source` from highlight requests for 9.0.0 because the highlighter no longer accepts it.

### Default field for random scoring

In 9.0.0, `random_score` defaults to the `_seq_no` field.

### Search pagination validation

In 9.4.6 and 9.5.2, `search_after` rejects explicit `null` values, and transient search queue rejections preserve the scroll context so the client can retry.

### Integer sorting on older indices

Version 9.4.6 corrects nested and `mode`-based sorts on `integer` fields for indices created before 8.19 or in 9.0.x. [Release note](https://github.com/elastic/elasticsearch/pull/155580)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### User-defined `_type` fields in search responses

In 9.4.6, read a user-defined `_type` field from document data such as `_source._type`. The search response omits that value from hit metadata. [Release note](https://github.com/elastic/elasticsearch/pull/155706)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Field collapse on binary doc values

Version 9.4.9 supports `collapse` on high-cardinality `keyword` fields. In 9.5.6 this includes `keyword` fields backed by binary doc values in columnar index modes. [Release note](https://github.com/elastic/elasticsearch/pull/160941)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Multi-search template limits and cancellation

In 9.4.7 and 9.5.4, `_msearch/template` uses `_msearch` memory bounds and cancellation behavior, and its activity is included in multi-search metrics. [Release note](https://github.com/elastic/elasticsearch/pull/157642)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Mustache output limit

**9.0.0.** Set `mustache.max_output_size_bytes` to cap the rendered output of Mustache scripts.

### Batched search query phase

In 9.5.0, `search.batched_query_phase` is on by default. It groups query-phase work for shards on the same data node and performs partial reductions there.

### Clearing only the request cache

In 9.3.4 and 9.4.0, `POST /events/_cache/clear?request=true` clears only the request cache for the selected index.

### Scroll or point-in-time node loss

In 9.4.0, a scroll or point-in-time request that references a departed node returns HTTP 404. Reopen the search context before retrying.

### Term vectors for artificial nested documents

In 9.2.0, the Term Vectors API supports nested fields when the request supplies an artificial document in `doc`. [Release note reference](https://github.com/elastic/elasticsearch/pull/92568)

### Timeout HTTP status

In 9.0.0, timeout errors can return HTTP 429. Include that status when reviewing client timeout and retry handling.

### Retryable transport errors

A `ConnectTransportException` returned over HTTP has status 502, which clients can treat as retryable. [Release note](https://github.com/elastic/elasticsearch/pull/118681)
