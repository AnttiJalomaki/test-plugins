# Retrieval and citations

Source batches: `0.14.24`, `2026-09-llamaindex-python-release-notes`.

## Apply retrieval filters and preserve query arguments

### Zero MMR thresholds are honored (0.14.24)

Passing `mmr_threshold=0` to MMR embedding search now uses the supplied zero threshold.

### Metadata filters default to AND (0.14.24)

`MetadataFilters` treats `condition=None` as AND, so a match must satisfy every supplied filter.

### Retrieval query history (0.14.24)

The retriever in `llama-index-indices-managed-dashscope` sends the supplied `query_history` with the query.

### Qdrant async shard selection (0.14.24)

`aquery()` honors falsy shard identifiers such as `shard_identifier=0`.

## Query stored object IDs and collection properties

### Vector-store queries by node ID

`llama-index-vector-stores-weaviate` 1.7.1 matches `VectorStoreQuery.node_ids` against stored object IDs.

### Metadata from pre-existing Weaviate collections (0.14.24)

Queries against pre-existing collections return stored collection properties as node metadata.

## Postprocess and rerank retrieved nodes

### Metadata replacement with a null value

`MetadataReplacementPostProcessor` keeps the original node content when the target metadata key has a `None` value.

### Asynchronous reranking (0.14.24)

`LLMRerank` supports asynchronous postprocessing.

### Native async structured reranking

`StructuredLLMRerank` supports native async postprocessing. Given a configured reranker, await it in an async retrieval pipeline.

```python
ranked_nodes = await reranker.apostprocess_nodes(nodes, query_str=query)
```

## Size prompts and stream synthesized responses

### Prompt sizing fallback (0.14.24)

`PromptHelper` can again use caller-supplied LLM metadata as a fallback for prompt sizing.

### Streaming with compact and refine synthesis

Query engines configured with `streaming=True` can stream synthesized responses again with either `response_mode="compact"` or `response_mode="refine"`.

## Track individual citations

### Citation node IDs and offsets (0.14.24)

Each citation node from `CitationQueryEngine` has its own ID and offsets. Multiple citations split from one source node can be keyed by their individual IDs.
