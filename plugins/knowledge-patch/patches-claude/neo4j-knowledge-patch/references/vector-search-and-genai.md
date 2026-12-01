# Vector Search and GenAI

## Vector API migrations

### Vector query procedures

In Cypher 25, use the `SEARCH` clause in place of `db.index.vector.queryNodes()` and `db.index.vector.queryRelationships()`, both deprecated as of 2026.04.

### Vector index creation procedure

Use `CREATE VECTOR INDEX` for node vector indexes. Cypher 25 removes `db.index.vector.createNodeIndex()`.

### Node vector property procedure

Use `db.create.setNodeVectorProperty()` to write a node vector property. Cypher 25 removes `db.create.setVectorProperty()`.

## Quantization and index configuration

### Hi-Fidelity quantized vector indexes (2026.06.0)

The HFQ preview expands the initial search over quantized vectors, then reranks candidates using their full-precision vectors. Rebuild an existing index to use HFQ.

```cypher
CREATE VECTOR INDEX moviePlotsHfq IF NOT EXISTS
FOR (m:Movie) ON m.embedding
OPTIONS {indexConfig: {
  `vector.quantization.type`: 'binary',
  `vector.default_search_expansion_factor`: 2.0,
  `vector.dimensions`: 1536,
  `vector.similarity_function`: 'cosine'
}}
```

### HFQ vector index defaults (2026.07.0)

High-Fidelity Quantized vector search is generally available. New vector indexes default to scalar quantization and a `vector.default_search_expansion_factor` of `1.5`. Rebuilding an older index with the new defaults applies both settings.

### Disabling vector quantization (2026.07.0)

Set `vector.quantization.enabled` to `false` on its own to create an unquantized vector index.

```cypher
CREATE VECTOR INDEX itemVectors FOR (n:Item) ON n.embedding
OPTIONS {indexConfig: {`vector.quantization.enabled`: false}}
```

## Filtering vector search

### Membership filters in vector search (2026.06.0)

Cypher 25 accepts `IN` inside the vector `SEARCH` filter. With `moviePlots` configured to filter on `genre`, use the following query with `queryVector` and `topK` bound.

```cypher
CYPHER 25
MATCH (movie:Movie)
SEARCH movie IN (
  VECTOR INDEX moviePlots
  FOR $queryVector
  WHERE movie.genre IN ['Horror', 'SciFi']
  LIMIT $topK
)
RETURN movie.title
```

## GenAI text processing and file embeddings

### GenAI text-call base URL (2026.04.0)

Set `GENAI_AZURE_OPENAI_BASE_URL` to override the base URL used by the corresponding `ai.text` calls.

### GenAI token functions (2026.04.0)

`ai.text.countToken` estimates the token count of a string. `ai.text.chunkByTokenLimit` splits a string into a list of strings that each fit within a specified token limit.

### File embeddings (2026.05.0)

The GenAI plugin's `ai.file.embedBatch` procedure reads text from a local or remote file, optionally splits it into chunks, and returns one row per chunk with its index, text, and embedding vector.
