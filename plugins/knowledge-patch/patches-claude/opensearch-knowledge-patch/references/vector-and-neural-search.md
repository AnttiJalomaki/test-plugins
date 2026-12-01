# Vector and Neural Search

## Embeddings, semantic fields, and highlighting

### Asymmetric embedding models (3.5.0)

Neural Search supports asymmetric embedding models, which can encode documents and search queries differently.

### Fixed-length text chunking (3.1.0-update-2)

Neural Search supports splitting text by character count through `FixedCharLengthChunker`.

### Nested semantic highlighting (3.7.0)

Batch semantic highlighting supports nested `inner_hits` with a request-level opt-in, so a search can highlight the matching nested passage.

### Nested text embedding field maps (breaking-changes)

In 2.19.0, `text_embedding` stops resolving `_ingest._value` references in `field_map`. Map the nested input path directly to its embedding field.

```json
{
  "text_embedding": {
    "model_id": "<model-id>",
    "field_map": {"books.title": "title_embedding"}
  }
}
```

### Semantic field processing (3.1.0)

A `semantic` field with an ML model ID can use model metadata to create the embedding field automatically, and a `neural` query can target that semantic field directly with text. Configure chunking on the field and set its search analyzer at index creation or at query time.

### Semantic field tuning (3.2.0-update-2)

Configure `engine`, `mode`, `compression_level`, and `method` for the generated `knn_vector` through the `semantic` field. The field also supports ingestion batch sizing, sparse pruning, reuse of existing embeddings, and configuration of the chunking algorithm.

### Semantic fields and analyzer-based sparse queries (3.0.0-update-2)

Neural Search adds a semantic field mapper and supports using an analyzer for neural sparse queries.

### Sparse retrieval and semantic processing (3.3.0)

Neural Search supports SEISMIC for approximate nearest-neighbor retrieval over sparse vectors. Semantic fields can use the sparse two-phase processor, and the semantic highlighting response processor supports batched inference with remote models.

### Text and image embedding inputs (3.0.0-update-2)

The `text_image_embedding` processor accepts unmapped text and image input fields. Empty values for `input_text_field` and `input_image_field` are rejected.

## Index builds and quantization

### Binary vector encoding and search (3.2.0-update-2)

Enable random rotation to redistribute variance across dimensions before 32x binary compression. Asymmetric distance computation is a separate opt-in for binary-quantized Faiss indexes, including Lucene-on-Faiss search, and compares full-precision query vectors with compressed document vectors.

### Built-in byte vector quantization (ersion-history)

Starting in 2.16.0, k-NN can quantize vectors to bytes as part of indexing.

### Faiss CAGRA parent joins (3.0.0-update-2)

Faiss HNSW indexes built with CAGRA support parent-join searches.

### GPU and remote vector index builds

**Experimental GPU vector indexing (3.0.0).**

OpenSearch can use GPUs to build vector indexes. This capability is disabled by default.

**Remote GPU vector index builds (3.1.0).**

GPU-accelerated vector index builds are production-ready. The per-index `index.knn.remote_index_build.enabled` setting now defaults to `true`, and remote builds support an upper bound on segment size.

**GPU vector formats (3.2.0-update-2).**

GPU vector index builds support FP16, byte, and binary vectors. Binary HNSW indexes built with CAGRA also support nested searches.

**Remote builds with one-bit quantization (3.7.0).**

Remote k-NN index builds support one-bit scalar quantization.

### One-bit scalar quantization (3.6.0)

Faiss and Lucene support 32x scalar quantization for both approximate and exact k-NN search. Faiss uses one-bit scalar quantization as the default encoder for `32x`, and Lucene supports one-bit BBQ Flat storage.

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

### Vector index build defaults and failures (3.2.0-update-2)

The default k-NN indexing thread count now scales with processor count. A terminal remote vector-build error now fails the build instead of triggering a CPU rebuild.

## Mappings, engines, and compatibility

### Default k-NN engine and stored cosine vectors (breaking-changes)

Starting in 2.18.0, omitting the k-NN engine selects Faiss. With `space_type: "cosinesimil"`, indexing normalizes vectors to unit length, so retrieved vectors can differ from the input. If you normalize vectors yourself, use `space_type: "innerproduct"` for equivalent similarity ranking.

### k-NN index settings (2.19.0)

Set `index.knn` at index creation because it cannot be changed later or overridden or removed during snapshot restore. The vector graph build threshold now defaults to `0`, so graph creation does not wait for a minimum vector count.

### k-NN index validation (3.1.0)

Indexes created before 2.17.0 reject vector `mode` and `compression_level` settings. Enabling vector derived source requires `index.knn` to be `true`.

### NMSLIB index creation (3.0.0-update-2)

Creation of new k-NN indexes using NMSLIB is blocked. Choose another engine when provisioning a new vector index.

### Optional k-NN doc values (ersion-history)

Starting in 2.15.0, a k-NN field mapping can disable doc values.

### Top-level vector engine (3.3.0)

Specify `engine` directly on a `knn_vector` field when creating the mapping. For example, `{"type":"knn_vector","dimension":128,"engine":"faiss"}` selects Faiss.

### Trained k-NN mappings (2.19.0)

A mapping that sets `model_id` inherits its dimension from training and rejects a separate `dimension`. Trained indexes can override method parameters.

### Vector derived source

**Experimental derived vector source (2.19.0).**

Derived source omits vectors from stored JSON `_source` and reconstructs them on retrieval. This opt-in feature supports top-level fields, fields in objects, and fields nested one level deep.

**Production-ready vector derived source (3.0.0).**

Vector derived source graduates from experimental status in this release for Faiss, Lucene, and NMSLIB.

### Vector engine support (2.19.0)

Lucene can index binary vectors. Faiss supports cosine similarity for k-NN and radial search and handles vector normalization for those searches.

### Vector index settings removed (3.0.0)

Set `m` and `ef_construction` in the HNSW method parameters on the vector field and configure `space_type` in the vector mapping. The legacy index settings for all three and the global k-NN plugin enable setting are removed.

### Vector retrieval through doc values (3.7.0)

Request k-NN vectors on Lucene and Faiss indexes at any compression level without reindexing. For a float, byte, or binary vector field named `embedding`, use the search body `{"_source": false, "docvalue_fields": ["embedding"]}` and expect base64-encoded vector values by default.

## Search, filters, rescoring, and retrieval

### Base64 vector ingestion (3.8.0-update-2)

Send a base64-encoded string for a `knn_vector` value when indexing a document. This adds an input format alongside JSON arrays.

### Binary Faiss search (3.1.0)

Memory-optimized search can run Lucene's HNSW search directly against binary Faiss indexes.

### Faiss filtered search (3.5.0)

Use the index-level setting for Faiss efficient filters to disable the exact-search fallback after approximate nearest-neighbor search. With the fallback disabled, a filtered search can return fewer than `k` hits.

### Faiss search options (3.0.0)

Faiss supports memory-optimized search on nodes with limited memory. Request `explain=true` to inspect Faiss scoring for exact, approximate, radial, and on-disk k-NN searches.

### k-NN request behavior (2.19.0)

Searches against indexes with `knn_vector` mappings accept the `fields` parameter, and `"rescore": false` disables the rescore step for on-disk k-NN queries. The field falls back to the index's `space_type` setting when neither the method nor the field mapping specifies one.

### k-NN search defaults and memory controls (3.0.0)

Concurrent segment search is enabled by default for k-NN. Configure k-NN circuit breaker limits per node when nodes have different memory capacities.

### Lucene k-NN candidate and result counts (3.5.0-update-2)

Lucene k-NN uses `ef_search` for candidate exploration and reduces the result to the top `k` hits.

### Memory-optimized vector search (3.8.0-update-2)

Memory Optimized Search falls back to exact search when Lucene exhausts its search budget.

### Memory-optimized vector warmup (3.4.0)

The k-NN warmup API supports memory-optimized search. Eligible indexes created before 2.18 can also use memory-optimized search.

### Nested k-NN filters (3.5.0)

Nested k-NN joins filter clauses to root-parent scope, so a filter can apply at the root document level.

### Nested k-NN results (2.19.0)

Lucene and Faiss support multiple nested vector matches in `inner_hits`. NMSLIB accepts `expand_nested_docs` to expand the nested matches returned by the query.

### Neural Search statistics (3.0.0-update-2)

Neural Search exposes a stats API for monitoring plugin activity.

### Neural Search statistics coverage (3.1.0-update-2)

The stats API tracks chunking algorithms, text embedding settings, custom ingest flags, semantic fields, and semantic highlighting. It also tracks score and rank normalization, neural query enrichment, sparse encoding, two-phase processing, and reranking.

### Neural Search statistics responses (3.1.0)

The stats API adds `include_individual_nodes`, `include_all_nodes`, and `include_info` to control response detail. Requests with unknown stat names now return a bad request error.

### On-disk 4x vector rescoring (3.1.0)

New on-disk k-NN indexes with `4x` compression use rescoring by default.

### Vector fields in k-NN responses (3.8.0-update-2)

A k-NN search request processor can automatically exclude vector fields from the response's `_source`.

### Vector reranking (3.3.0)

k-NN and `neural` queries support native Maximal Marginal Relevance to diversify results. Use the Painless `lateInteractionScore` function to rescore single-vector candidates against multiple vectors.

## Sparse retrieval and SEISMIC

### Nested SEISMIC fields (3.4.0)

SEISMIC sparse ANN supports ingesting and querying nested fields. A SEISMIC query can omit `method_parameters`.

### Neural sparse query validation (3.1.0)

A neural sparse query accepts either an analyzer or a model ID. Supplying both now fails validation.

### Pre-encoded sparse query vectors (ersion-history)

Starting in 2.14.0, the low-level neural sparse query interface accepts a sparse vector that the caller has already encoded.

### SEISMIC query explanations (3.5.0)

Request `explain` to inspect scoring for SEISMIC sparse approximate nearest-neighbor queries.
