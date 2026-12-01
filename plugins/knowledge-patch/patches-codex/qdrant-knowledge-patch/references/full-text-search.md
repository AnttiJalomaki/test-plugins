# Full-Text Search

## Tokenizers and normalization

### Multilingual tokenization in standard builds

*Source: 1.15.0.*

The standard build includes the `multilingual` full-text tokenizer, which handles languages without whitespace word boundaries, such as Japanese and Chinese.

```http
PUT /collections/{collection_name}/index
{"field_name": "description", "field_index_params": {"type": "text", "tokenizer": "multilingual"}}
```

### Code tokenizer for full-text search

*Source: 2026-10-qdrant-qdrant-release-notes.*

Set the full-text payload index tokenizer to `code` when indexing source code. [Code tokenizer](https://qdrant.tech/documentation/manage-data/indexing/#code)

```http
PUT /collections/{collection_name}/index
{"field_name": "source", "field_schema": {"type": "text", "tokenizer": "code"}}
```

### Japanese tokenizer settings

*Source: 2026-10-qdrant-qdrant-release-notes.*

The Japanese tokenizer now honors `min_token_len`, `max_token_len`, `stemmer`, `ascii_folding`, and case-insensitive stop words. [Japanese tokenizer settings](https://github.com/qdrant/qdrant/pull/10796)

### ASCII folding for text indexes

*Source: 1.16.0.*

Set `ascii_folding` when creating a full-text payload index to normalize indexed text and search terms so that a search for `cafe` can match `café`.

```http
PUT /collections/{collection_name}/index
{"field_name": "description", "field_index_params": {"type": "text", "ascii_folding": true}}
```

## Stop words and stemming

### Stop-word removal and casing

*Source: 1.15.0.*

Set `stopwords` to a language when creating a text index to remove common words from indexed text and filter queries.

```http
PUT /collections/{collection_name}/index
{"field_name": "title", "field_index_params": {"type": "text", "stopwords": "english"}}
```

*Source: 1.18.0-update-2.*

Text indexes configured over gRPC preserve the case of stop words when lowercasing is disabled.

### Snowball stemming

*Source: 1.15.0.*

A text index can use a language-specific Snowball stemmer to match inflected forms such as “running” and “runs” to the same stem.

```http
PUT /collections/{collection_name}/index
{"field_name": "body", "field_index_params": {"type": "text", "stemmer": {"type": "snowball", "language": "english"}}}
```

### Disabling BM25 stemming

*Source: 1.19.0-update-2.*

Use the explicit option to disable the BM25 stemmer. The legacy `"none"` workaround is deprecated. [BM25 stemmer option](https://github.com/qdrant/qdrant/pull/9376)

## Phrase and token matching

### Phrase matching on indexed fields, arrays, and unindexed fields

*Source: 1.15.0.*

Enable `phrase_matching` when creating the text index, then use `match.phrase` to match consecutive tokens in the specified order.

```http
PUT /collections/{collection_name}/index
{"field_name": "headline", "field_index_params": {"type": "text", "phrase_matching": true}}
```

```http
POST /collections/{collection_name}/points/query
{
  "query": [0.01, 0.45, 0.67, 0.12],
  "filter": {"must": {"key": "headline", "match": {"phrase": "machine time"}}},
  "limit": 10
}
```

*Source: 1.18.0-update-2.*

When the payload value is an array of strings, all tokens in a `match.phrase` match must occur within a single element.

*Source: 1.19.1.*

On unindexed payload fields, `match.phrase` now requires consecutive tokens in the order specified by the phrase.

### Matching any full-text term

*Source: 1.16.0.*

Use `match.text_any` in a field condition to match at least one token from a query string. The server tokenizes the string.

```json
{"key": "description", "match": {"text_any": "apple banana cherry"}}
```

*Source: 2026-10-qdrant-qdrant-release-notes.*

Starting in 1.19.2, `match.text_any` works on payload fields without a full-text index. [Unindexed text-any matching](https://github.com/qdrant/qdrant/pull/10593)

## Text scoring and corpus selection

### BM25 scoring on a full-text payload index

*Source: 2026-10-qdrant-qdrant-release-notes.*

In 1.20.0, a full-text payload index can rank matches with BM25 using the indexed text. [Full-text search](https://qdrant.tech/documentation/search/text-search/full-text-search/)

### Per-query IDF corpus

*Source: 1.19.0-update-2.*

Choose the corpus used to calculate inverse document frequency for a sparse-vector query. This lets tenants sharing a collection score against their own corpus statistics. [Per-tenant IDF statistics](https://qdrant.tech/documentation/search/text-search/full-text-search/#per-tenant-idf-statistics)

## Keyword prefixes and substrings

### Keyword prefix filtering

*Source: 1.19.0-update-2.*

Enable prefix matching on the field's keyword index, then use `match.prefix` in the filter. This condition matches SKUs that start with `AB-`. [Prefix matching](https://qdrant.tech/documentation/search/filtering/#prefix-match)

```json
{"key": "sku", "match": {"prefix": "AB-"}}
```

### Substring filtering

*Source: 2026-10-qdrant-qdrant-release-notes.*

Use `match.substring` to match a substring within a payload string. Substring filters require a full scan. [Substring match](https://qdrant.tech/documentation/search/filtering/#substring-match)

```json
{"key": "sku", "match": {"substring": "AB-"}}
```
