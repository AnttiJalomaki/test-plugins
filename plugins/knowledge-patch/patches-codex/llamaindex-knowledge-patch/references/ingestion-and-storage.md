# Ingestion and Storage

## Ingestion runs and document lifecycle

### Deletion requires a full source inventory

Source batch: `llamaindex-core-rag`.

Use a deletion-enabled `DocstoreStrategy` only when the run includes every source document that should remain indexed. On a partial crawl, the strategy can treat documents outside the batch as removed.

### Ingestion cache invalidation

Source batch: `llamaindex-core-rag`.

`IngestionPipeline` caches results by node input and transformation configuration. When a custom transformation changes behavior without changing its serialized configuration, invalidate the cache, including any local cache saved with `pipeline.persist()` and restored with `pipeline.load()`.

### Process workers for ingestion

Source batch: `llamaindex-core-rag`.

`IngestionPipeline.run()` can execute transformations in separate processes with `num_workers`. Use transformations that can be pickled when enabling workers.

```python
nodes = pipeline.run(documents=documents, num_workers=2)
```

### Ingestion upserts preserve all document nodes

Source batch: `0.14.24`.

`IngestionPipeline` upserts retain every node produced for a document. Upsert a document that splits into multiple chunks and expect all of its chunks in the updated index.

## Parsing and graph extraction

### Oversized code leaves survive splitting

Source batch: `0.14.24`.

`CodeSplitter` preserves an oversized leaf node. Check the returned chunk sizes if a downstream component enforces a hard limit.

### HTML parsing omits empty nodes

Source batch: `0.14.24`.

`HTMLNodeParser` filters empty nodes out of its result.

### Property-graph extraction errors

Source batch: `0.14.24`.

Set `raise_on_error=True` on an LLM path extractor to propagate extraction failures to the caller.

## Readers

### Drive reader return type on suppressed errors

Source batch: `0.14.24`.

`GoogleDriveReader` returns a list even when it suppresses a load error.

### S3 TLS verification

Source batch: `0.14.24`.

`BotoMinioReader` now uses the S3 client's normal TLS certificate verification.

## Vector stores

### Falsy indexing metadata

Source batch: `0.14.24`.

`llama-index-vector-stores-azureaisearch` preserves falsy node metadata such as `0` and `False` during indexing.

### Pinecone client compatibility

Source batch: `0.14.24`.

`llama-index-vector-stores-pinecone` 0.8.1 supports client major versions 8 and 9.

### Qdrant async shard selection

Source batch: `0.14.24`.

`aquery()` honors falsy shard identifiers such as `shard_identifier=0`.

### Qdrant client compatibility

Source batch: `0.14.24`.

`llama-index-vector-stores-qdrant` 0.10.3 restores compatibility with `qdrant-client` 1.19.0.

### Vector search V2 support

Source batch: `0.14.24`.

`llama-index-vector-stores-vertexaivectorsearch` 0.5.0 expands V2 API support in `VertexAIVectorStore`.

### Metadata from pre-existing Weaviate collections

Source batch: `0.14.24`.

Queries against pre-existing collections return stored collection properties as node metadata.

### Vector-store queries by node ID

Source batch: `2026-09-llamaindex-python-release-notes`.

`llama-index-vector-stores-weaviate` 1.7.1 matches `VectorStoreQuery.node_ids` against stored object IDs.

## Search thresholds, filters, and query history

### Zero MMR thresholds are honored

Source batch: `0.14.24`.

Passing `mmr_threshold=0` to MMR embedding search now uses the supplied zero threshold.

### Metadata filters default to AND

Source batch: `0.14.24`.

`MetadataFilters` treats `condition=None` as AND, so a match must satisfy every supplied filter.

### Retrieval query history

Source batch: `0.14.24`.

The retriever in `llama-index-indices-managed-dashscope` sends the supplied `query_history` with the query.

## Reranking and metadata replacement

### Asynchronous reranking

Source batch: `0.14.24`.

`LLMRerank` supports asynchronous postprocessing.

### Native async structured reranking

Source batch: `2026-09-llamaindex-python-release-notes`.

`StructuredLLMRerank` supports native async postprocessing. Given a configured reranker, await it in an async retrieval pipeline.

```python
ranked_nodes = await reranker.apostprocess_nodes(nodes, query_str=query)
```

### Metadata replacement with a null value

Source batch: `2026-09-llamaindex-python-release-notes`.

`MetadataReplacementPostProcessor` keeps the original node content when the target metadata key has a `None` value.

## Prompt sizing, citations, and response synthesis

### Prompt sizing fallback

Source batch: `0.14.24`.

`PromptHelper` can again use caller-supplied LLM metadata as a fallback for prompt sizing.

### Citation node IDs and offsets

Source batch: `0.14.24`.

Each citation node from `CitationQueryEngine` has its own ID and offsets. Multiple citations split from one source node can be keyed by their individual IDs.

### Streaming with compact and refine synthesis

Source batch: `2026-09-llamaindex-python-release-notes`.

Query engines configured with `streaming=True` can stream synthesized responses again with either `response_mode="compact"` or `response_mode="refine"`.
