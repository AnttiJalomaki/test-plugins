# Vector, Hybrid, and Search Relevance

## Vector mappings, engines, builds, and compression

### Binary vector encoding and search

(3.2.0-update-2) Enable random rotation to redistribute variance across dimensions before 32x binary compression. Asymmetric distance computation is a separate opt-in for binary-quantized Faiss indexes, including Lucene-on-Faiss search, and compares full-precision query vectors with compressed document vectors.

### Built-in byte vector quantization

(ersion-history) Starting in 2.16.0, k-NN can quantize vectors to bytes as part of indexing.

### Default k-NN engine and stored cosine vectors

(breaking-changes) Starting in 2.18.0, omitting the k-NN engine selects Faiss. With `space_type: "cosinesimil"`, indexing normalizes vectors to unit length, so retrieved vectors can differ from the input. If you normalize vectors yourself, use `space_type: "innerproduct"` for equivalent similarity ranking.

### Faiss CAGRA parent joins

(3.0.0-update-2) Faiss HNSW indexes built with CAGRA support parent-join searches.

### GPU and remote vector index builds

(3.0.0) Experimental in this release. OpenSearch can use GPUs to build vector indexes. This capability is disabled by default.

(3.1.0) GPU-accelerated vector index builds are production-ready. The per-index `index.knn.remote_index_build.enabled` setting now defaults to `true`, and remote builds support an upper bound on segment size.

(3.2.0-update-2) GPU vector index builds support FP16, byte, and binary vectors. Binary HNSW indexes built with CAGRA also support nested searches.

(3.2.0-update-2) The default k-NN indexing thread count now scales with processor count. A terminal remote vector-build error now fails the build instead of triggering a CPU rebuild.

(3.7.0) Remote k-NN index builds support one-bit scalar quantization.

### k-NN index settings

(2.19.0) Set `index.knn` at index creation because it cannot be changed later or overridden or removed during snapshot restore. The vector graph build threshold now defaults to `0`, so graph creation does not wait for a minimum vector count.

### Lucene k-NN candidate and result counts

(3.5.0-update-2) Lucene k-NN uses `ef_search` for candidate exploration and reduces the result to the top `k` hits.

### NMSLIB index creation

(3.0.0-update-2) Creation of new k-NN indexes using NMSLIB is blocked. Choose another engine when provisioning a new vector index.

### On-disk 4x vector rescoring

(3.1.0) New on-disk k-NN indexes with `4x` compression use rescoring by default.

### One-bit scalar quantization

(3.6.0) Faiss and Lucene support 32x scalar quantization for both approximate and exact k-NN search. Faiss uses one-bit scalar quantization as the default encoder for `32x`, and Lucene supports one-bit BBQ Flat storage.

```http
PUT /items
{
  "settings": {"index.knn": true},
  "mappings": {"properties": {"embedding": {
    "type": "knn_vector", "dimension": 128, "engine": "faiss",
    "mode": "on_disk", "compression_level": "32x"
  }}}
}
```

### Optional k-NN doc values

(ersion-history) Starting in 2.15.0, a k-NN field mapping can disable doc values.

### Top-level vector engine

(3.3.0) Specify `engine` directly on a `knn_vector` field when creating the mapping. For example, `{"type":"knn_vector","dimension":128,"engine":"faiss"}` selects Faiss.

### Trained k-NN mappings

(2.19.0) A mapping that sets `model_id` inherits its dimension from training and rejects a separate `dimension`. Trained indexes can override method parameters.

### Vector derived source and validation

(2.19.0) Experimental in this release. Derived source omits vectors from stored JSON `_source` and reconstructs them on retrieval. This opt-in feature supports top-level fields, fields in objects, and fields nested one level deep.

(3.0.0) Vector derived source graduates from experimental status in this release for Faiss, Lucene, and NMSLIB.

(3.1.0) Indexes created before 2.17.0 reject vector `mode` and `compression_level` settings. Enabling vector derived source requires `index.knn` to be `true`.

### Vector engine support

(2.19.0) Lucene can index binary vectors. Faiss supports cosine similarity for k-NN and radial search and handles vector normalization for those searches.

### Vector index settings removed

(3.0.0) Set `m` and `ef_construction` in the HNSW method parameters on the vector field and configure `space_type` in the vector mapping. The legacy index settings for all three and the global k-NN plugin enable setting are removed.

## Vector search, retrieval, filtering, and reranking

### Binary Faiss search

(3.1.0) Memory-optimized search can run Lucene's HNSW search directly against binary Faiss indexes.

### Faiss filtered search

(3.5.0) Use the index-level setting for Faiss efficient filters to disable the exact-search fallback after approximate nearest-neighbor search. With the fallback disabled, a filtered search can return fewer than `k` hits.

### Faiss search options

(3.0.0) Faiss supports memory-optimized search on nodes with limited memory. Request `explain=true` to inspect Faiss scoring for exact, approximate, radial, and on-disk k-NN searches.

### Field-based reranking

(ersion-history) OpenSearch 2.18.0 can rerank search hits using the value of a document field.

### k-NN request behavior

(2.19.0) Searches against indexes with `knn_vector` mappings accept the `fields` parameter, and `"rescore": false` disables the rescore step for on-disk k-NN queries. The field falls back to the index's `space_type` setting when neither the method nor the field mapping specifies one.

### k-NN search defaults and memory controls

(3.0.0) Concurrent segment search is enabled by default for k-NN. Configure k-NN circuit breaker limits per node when nodes have different memory capacities.

### Memory-optimized vector search

(3.8.0-update-2) Memory Optimized Search falls back to exact search when Lucene exhausts its search budget.

### Memory-optimized vector warmup

(3.4.0) The k-NN warmup API supports memory-optimized search. Eligible indexes created before 2.18 can also use memory-optimized search.

### Nested k-NN filters

(3.5.0) Nested k-NN joins filter clauses to root-parent scope, so a filter can apply at the root document level.

### Nested k-NN results

(2.19.0) Lucene and Faiss support multiple nested vector matches in `inner_hits`. NMSLIB accepts `expand_nested_docs` to expand the nested matches returned by the query.

### Vector fields in k-NN responses

(3.8.0-update-2) A k-NN search request processor can automatically exclude vector fields from the response's `_source`.

### Vector reranking

(3.3.0) k-NN and `neural` queries support native Maximal Marginal Relevance to diversify results. Use the Painless `lateInteractionScore` function to rescore single-vector candidates against multiple vectors.

### Vector retrieval through doc values

(3.7.0) Request k-NN vectors on Lucene and Faiss indexes at any compression level without reindexing. For a float, byte, or binary vector field named `embedding`, use the search body `{"_source": false, "docvalue_fields": ["embedding"]}` and expect base64-encoded vector values by default.

## Hybrid queries and search pipelines

### Deferred query templates

(2.19.0) A `template` query can contain placeholders that a search request processor fills in during pipeline execution.

### Hybrid field collapse

(3.1.0) Hybrid search accepts the top-level `collapse` option. Add `"collapse": {"field": "product_id"}` to a hybrid `_search` request to return the top hit per product when `product_id` is a keyword field.

### Hybrid query nesting validation

(3.1.0-update-2) Unsupported nesting of a `hybrid` query now fails validation. Place the `hybrid` clause at the top level and its component queries under `hybrid.queries`.

### Hybrid query pagination

(2.19.0) Set `pagination_depth` on the `hybrid` query to control the candidate depth used for pagination. Keep that depth fixed between pages as you change `from`.

```json
{
  "from": 10,
  "size": 10,
  "query": {
    "hybrid": {
      "pagination_depth": 100,
      "queries": [{"match": {"title": "tent"}}, {"match": {"description": "tent"}}]
    }
  }
}
```

### Hybrid rank fusion

(2.19.0) A hybrid search pipeline can use reciprocal rank fusion to combine results by each document's rank within the subqueries.

### Hybrid score bounds

(3.2.0-update-2) The min-max normalization processor accepts an upper score bound in the search pipeline.

### Hybrid score explanations

(2.19.0) Add the `hybrid_score_explanation` response processor to the search pipeline and request `explain=true` to see how hybrid scores were normalized and combined.

### Hybrid score filtering

(3.5.0) Hybrid search accepts `min_score` to filter hits below a score threshold.

### Hybrid score normalization

(3.0.0) Hybrid search pipelines can use z-score normalization. With min-max normalization, configure lower bounds to reduce the amplification of weak matches.

### Hybrid search type

(3.8.0-update-2) Hybrid queries cannot run with `search_type=dfs_query_then_fetch`. Use `query_then_fetch` for hybrid searches.

### Inner hits in hybrid collapse

(3.2.0-update-2) A hybrid search can request `collapse.inner_hits` to expand each returned group. The number of documents the hybrid collapse collector retains is configurable.

### Inner hits in hybrid search

(3.0.0) Request `inner_hits` on nested or parent-join subqueries in a hybrid search to retrieve the documents that matched those subqueries.

### Search pipeline tracing

(2.19.0) Set `verbose_pipeline=true` to see how each processor transforms the request or response. For example, run `GET /products/_search?search_pipeline=debug&verbose_pipeline=true` against an existing `debug` pipeline.

### Weighted reciprocal rank fusion

(3.1.0) The rank-based normalization processor accepts custom weights so hybrid subqueries can contribute unequally to reciprocal rank fusion.

## Semantic fields, embeddings, sparse retrieval, and highlighting

### Asymmetric embedding models

(3.5.0) Neural Search supports asymmetric embedding models, which can encode documents and search queries differently.

### Fixed-length text chunking

(3.1.0-update-2) Neural Search supports splitting text by character count through `FixedCharLengthChunker`.

### Nested fields in reranking

(3.6.0-update-2) In the rerank processor's `document_fields`, use nested and dotted field references to extract text for reranking.

### Nested SEISMIC fields

(3.4.0) SEISMIC sparse ANN supports ingesting and querying nested fields. A SEISMIC query can omit `method_parameters`.

### Nested semantic highlighting

(3.7.0) Batch semantic highlighting supports nested `inner_hits` with a request-level opt-in, so a search can highlight the matching nested passage.

### Neural Search statistics

(3.0.0-update-2) Neural Search exposes a stats API for monitoring plugin activity.

(3.1.0) The stats API adds `include_individual_nodes`, `include_all_nodes`, and `include_info` to control response detail. Requests with unknown stat names now return a bad request error.

(3.1.0-update-2) The stats API tracks chunking algorithms, text embedding settings, custom ingest flags, semantic fields, and semantic highlighting. It also tracks score and rank normalization, neural query enrichment, sparse encoding, two-phase processing, and reranking.

### Neural sparse query validation

(3.1.0) A neural sparse query accepts either an analyzer or a model ID. Supplying both now fails validation.

### Pre-encoded sparse query vectors

(ersion-history) Starting in 2.14.0, the low-level neural sparse query interface accepts a sparse vector that the caller has already encoded.

### Reranking score storage

(3.8.0-update-2) Configure a custom field for the previous rerank score to avoid overwriting an existing document field.

### SEISMIC query explanations

(3.5.0) Request `explain` to inspect scoring for SEISMIC sparse approximate nearest-neighbor queries.

### Semantic fields and analyzer-based sparse queries

(3.0.0-update-2) Neural Search adds a semantic field mapper and supports using an analyzer for neural sparse queries.

(3.1.0) A `semantic` field with an ML model ID can use model metadata to create the embedding field automatically, and a `neural` query can target that semantic field directly with text. Configure chunking on the field and set its search analyzer at index creation or at query time.

(3.2.0-update-2) Configure `engine`, `mode`, `compression_level`, and `method` for the generated `knn_vector` through the `semantic` field. The field also supports ingestion batch sizing, sparse pruning, reuse of existing embeddings, and configuration of the chunking algorithm.

### Semantic sentence highlighting

(3.0.0) A pretrained model can highlight sentences by meaning in keyword, neural, and hybrid searches. The semantic highlighter supports custom highlight tags.

### Sparse retrieval and semantic processing

(3.3.0) Neural Search supports SEISMIC for approximate nearest-neighbor retrieval over sparse vectors. Semantic fields can use the sparse two-phase processor, and the semantic highlighting response processor supports batched inference with remote models.

### Text and image embedding inputs

(3.0.0-update-2) The `text_image_embedding` processor accepts unmapped text and image input fields. Empty values for `input_text_field` and `input_image_field` are rejected.

## Search Relevance Workbench and evaluations

### Cross-cluster search relevance

(3.0.0-update-2) Dashboards Search Relevance supports cross-cluster search, so relevance comparisons can query indexes on remote clusters.

### Custom indexes for implicit judgments

(3.5.0-update-2) Search Relevance can parse custom User Behavior Insights indexes when building implicit judgments.

### Experimental Relevance Agent

(3.6.0) Use the Relevance Agent in Dashboards to analyze user behavior, propose search changes, and evaluate them offline.

### Failed queries in Search Evaluation

(3.8.0) Search Evaluation distinguishes a failed query from a successful query that returns zero hits.

### Hybrid search optimizer

(3.7.0) `HYBRID_OPTIMIZER` can evaluate 82 variants per query, including `z_score` normalization and reciprocal rank fusion with different `rank_constant` values. Select specific techniques to restrict an experiment.

### Judgment set CSV uploads

(3.7.0) Upload judgment sets as CSV files of up to 10,000 rows directly in Search Relevance Workbench.

### LLM-generated relevance judgments

(3.8.0-update-2) Search Relevance can generate judgments through any ML Commons LLM connector, including existing compatible connectors. Judgment metadata includes success and failure counts and identifies failed queries.

### Numeric judgment token limits

(3.8.0) The Search Relevance judgment route in Dashboards accepts a JSON number for `tokenLimit`, for example `"tokenLimit": 512`.

### Parameterized relevance experiments

(3.8.0-update-2) Search configurations accept Mustache variables in query DSL alongside legacy `%SearchText%` placeholders. For example, a query can use `{"query":{"term":{"category":"{{category}}"}}}` to parameterize the category filter.

### Plugin queries in Search Relevance

(3.4.0-update-2) Search Relevance can serialize queries that use DSL extensions from installed plugins such as Learning to Rank, allowing those queries in relevance experiments.

### Query set reference answers

(3.8.0) The Query Set Details page in Dashboards displays stored reference answers.

### Relevance experiment validation

(3.8.0-update-2) Referenced Search Relevance resources must exist at creation or update time. Call `GET /_plugins/_search_relevance/experiments/{id}/validate` to check the current query set, judgments, and search configurations against the inputs used at execution. The check reports `VALID`, `DRIFTED`, or `UNAVAILABLE`.

### Relevance tuning in Dashboards

(3.8.0-update-2) The `chatCommandEnabled` feature flag controls the availability of the `/search-relevance` chat command.

### Search Relevance API prefix

(3.1.0) The release notes list `/_plugin/_search_relevance` as the backend API prefix.

### Search Relevance descriptions

(3.8.0) Search configurations in Dashboards can have a description. A description is optional when creating a query set.

### Search Relevance experiment and judgment workflows

(3.2.0-update-2) Dashboards defaults to the new Search Relevance Workbench interface with an opt-out and can visualize evaluation and hybrid experiment results. Use the start and end dates in the implicit judgment form to restrict the User Behavior Insights events used to calculate judgments.

### Search Relevance experiments

(3.4.0) Schedule or unschedule experiments in the Workbench or through the scheduling APIs, and compare agentic search results in the single-query comparison tool. Filter experiments by type, status, or GUID, and look up search configurations, query sets, and judgment lists by GUID.

### Search Relevance index initialization

(3.1.0-update-2) Search Relevance APIs create their backing indexes on demand. A plugin installation can therefore have no backing indexes until an operation needs them.

### Search Relevance judgment prompts

(3.5.0) Supply a custom prompt template when using an LLM to judge relevance. The single-query comparison UI can reuse saved search configurations.

### Search relevance metrics

(3.6.0) Evaluate experiments with Recall@K, Mean Reciprocal Rank, or DCG@K. Precision and MAP now use a percentile-based threshold to decide which judgments count as relevant.

### Search Relevance monitoring

(3.2.0-update-2) Search Relevance Dashboards publishes metrics statistics without authorization so monitoring systems can collect them.

### Search Relevance query set uploads

(3.1.0-update-2) Search Relevance validates the query set text and checks the file size on upload.

### Search Relevance resource searches

(3.5.0) Use the `_search` endpoints to query search configurations, judgments, query sets, and experiments with OpenSearch Query DSL. Use `status=COMPLETED` when listing judgments for experiments that require completed judgments.

### Search Relevance Workbench

(3.1.0) Use the workbench to compare search configurations, run hybrid search experiments, and evaluate results with User Behavior Insights or imported judgments. The backend adds a stats API and represents judgment values as ratings.

(version-history) Search Relevance Workbench reaches general availability in OpenSearch 3.5.0.

(3.6.0) Run experiments against multiple data sources and give them optional names and descriptions. Create query sets in the UI from plain text, key-value input, or NDJSON, and upload `.ndjson` or `.jsonl` files.

## Star-tree aggregations and Learning to Rank

### Learning to Rank administration

(2.19.0) The Learning to Rank plugin exposes runtime statistics through a REST endpoint and has read and full-access security roles. Its `.ltrstore*` indexes are system indexes.

### Learning to Rank missing values

(3.2.0-update-2) Learning to Rank supports missing feature values when scoring with XGBoost models.

### Star-tree access restrictions

(3.2.0-update-2) Document-level security, field-level security, and field masking disable star-tree optimization for affected searches.

### Star-tree availability and aggregation coverage

(2.19.0) Experimental in this release. Star-tree indexes support metric aggregations and date histograms with metric subaggregations. This feature is disabled by default.

(3.1.0) Star-tree indexes graduate from experimental status to general availability.

(3.0.0) Star-tree indexes can accelerate supported queries that use filtered terms.

(3.2.0-update-2) Star-tree indexes can accelerate aggregations whose queries filter on IP fields. Index, node, and shard statistics report completed and running star-tree queries and total time spent resolving them.

(3.3.0) Star-tree indexes can accelerate `multi_terms` aggregations. Index, node, and shard search statistics now include star-tree failures.

### Star-tree search profiling

(3.3.1) Searches with star-tree subaggregations can run with `"profile": true` in the `_search` request body. This release fixes a casting error that could cause those profiled searches to fail.
