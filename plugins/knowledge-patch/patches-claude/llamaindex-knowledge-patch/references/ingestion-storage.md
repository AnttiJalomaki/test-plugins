# Ingestion and storage

Source batches: `llamaindex-core-rag`, `0.14.24`.

## Cache and run ingestion transformations

### Ingestion cache invalidation

`IngestionPipeline` caches results by node input and transformation configuration. When a custom transformation changes behavior without changing its serialized configuration, invalidate the cache, including any local cache saved with `pipeline.persist()` and restored with `pipeline.load()`.

### Process workers for ingestion

`IngestionPipeline.run()` can execute transformations in separate processes with `num_workers`. Use transformations that can be pickled when enabling workers.

```python
nodes = pipeline.run(documents=documents, num_workers=2)
```

## Upsert and delete source documents

### Ingestion upserts preserve all document nodes (0.14.24)

`IngestionPipeline` upserts retain every node produced for a document. Upsert a document that splits into multiple chunks and expect all of its chunks in the updated index.

### Deletion requires a full source inventory

Use a deletion-enabled `DocstoreStrategy` only when the run includes every source document that should remain indexed. On a partial crawl, the strategy can treat documents outside the batch as removed.

## Split, parse, and extract nodes

### Oversized code leaves survive splitting (0.14.24)

`CodeSplitter` preserves an oversized leaf node. Check the returned chunk sizes if a downstream component enforces a hard limit.

### HTML parsing omits empty nodes (0.14.24)

`HTMLNodeParser` filters empty nodes out of its result.

### Property-graph extraction errors (0.14.24)

Set `raise_on_error=True` on an LLM path extractor to propagate extraction failures to the caller.

## Load source documents

### Drive reader return type on suppressed errors (0.14.24)

`GoogleDriveReader` returns a list even when it suppresses a load error.

### S3 TLS verification (0.14.24)

`BotoMinioReader` now uses the S3 client's normal TLS certificate verification.

## Index metadata and use vector-store APIs

### Falsy indexing metadata (0.14.24)

`llama-index-vector-stores-azureaisearch` preserves falsy node metadata such as `0` and `False` during indexing.

### Vector search V2 support (0.14.24)

`llama-index-vector-stores-vertexaivectorsearch` 0.5.0 expands V2 API support in `VertexAIVectorStore`.
