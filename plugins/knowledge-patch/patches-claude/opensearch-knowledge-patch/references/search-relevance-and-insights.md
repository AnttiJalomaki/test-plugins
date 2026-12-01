# Search, Relevance, and Query Insights

## Aggregations and star-tree indexes

### Cardinality execution hints (3.0.0-update-2; version-history)

Cardinality aggregations accept `execution_hint` to control how distinct values are collected. On the 2.19 branch, this is available starting in 2.19.1.

### Experimental star-tree aggregation (2.19.0)

Star-tree indexes support metric aggregations and date histograms with metric subaggregations. This feature is disabled by default.

### Filtered terms with star-tree indexes (3.0.0)

Star-tree indexes can accelerate supported queries that use filtered terms.

### Multivalue document counts (3.8.0-update-2)

The `multivalue_doc_count` aggregation counts documents that have at least two values for the aggregated field.

### Scripted metric combine results (3.7.0-update-2)

A `scripted_metric` aggregation can handle a `null` result from its combine script.

### Star-tree indexes (3.1.0)

Star-tree indexes graduate from experimental status to general availability.

### Star-tree multi-terms aggregations (3.3.0)

Star-tree indexes can accelerate `multi_terms` aggregations. Index, node, and shard search statistics now include star-tree failures.

### Star-tree query coverage and statistics (3.2.0-update-2)

Star-tree indexes can accelerate aggregations whose queries filter on IP fields. Index, node, and shard statistics report completed and running star-tree queries and total time spent resolving them.

### Star-tree search profiling (3.3.1)

Searches with star-tree subaggregations can run with `"profile": true` in the `_search` request body. This release fixes a casting error that could cause those profiled searches to fail.

## Hybrid queries and score combination

### Hybrid field collapse (3.1.0)

Hybrid search accepts the top-level `collapse` option. Add `"collapse": {"field": "product_id"}` to a hybrid `_search` request to return the top hit per product when `product_id` is a keyword field.

### Hybrid query nesting validation (3.1.0-update-2)

Unsupported nesting of a `hybrid` query now fails validation. Place the `hybrid` clause at the top level and its component queries under `hybrid.queries`.

### Hybrid query pagination (2.19.0)

Set `pagination_depth` on the `hybrid` query to control the candidate depth used for pagination. Keep that depth fixed between pages as you change `from`.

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

### Hybrid reciprocal rank fusion

**Hybrid rank fusion (2.19.0).**

A hybrid search pipeline can use reciprocal rank fusion to combine results by each document's rank within the subqueries.

**Weighted reciprocal rank fusion (3.1.0).**

The rank-based normalization processor accepts custom weights so hybrid subqueries can contribute unequally to reciprocal rank fusion.

### Hybrid score bounds (3.2.0-update-2)

The min-max normalization processor accepts an upper score bound in the search pipeline.

### Hybrid score explanations (2.19.0)

Add the `hybrid_score_explanation` response processor to the search pipeline and request `explain=true` to see how hybrid scores were normalized and combined.

### Hybrid score filtering (3.5.0)

Hybrid search accepts `min_score` to filter hits below a score threshold.

### Hybrid score normalization (3.0.0)

Hybrid search pipelines can use z-score normalization. With min-max normalization, configure lower bounds to reduce the amplification of weak matches.

### Hybrid search type (3.8.0-update-2)

Hybrid queries cannot run with `search_type=dfs_query_then_fetch`. Use `query_then_fetch` for hybrid searches.

### Inner hits in hybrid collapse (3.2.0-update-2)

A hybrid search can request `collapse.inner_hits` to expand each returned group. The number of documents the hybrid collapse collector retains is configurable.

### Inner hits in hybrid search (3.0.0)

Request `inner_hits` on nested or parent-join subqueries in a hybrid search to retrieve the documents that matched those subqueries.

## Query Insights and search diagnostics

### Failed queries in Query Insights (3.6.0-update-2)

Query Insights tags failed queries with a `failed` attribute.

### Live Queries history and shard tasks (3.6.0)

Live Queries can return shard-level tasks and recently completed searches alongside active ones. The finished-query cache activates on demand.

### Live Queries identity (3.8.0-update-2)

Query Insights includes the username, roles, and backend roles in Live Queries records.

### Live queries in Query Insights (3.0.0)

Use the inflight queries API to inspect searches currently running. Add `verbose=false` to a `top_queries` request when the overview needs less detail.

### Query Insights access filtering (3.6.0)

In filter mode, users can see their own queries and queries from users who share a backend role with them. Administrators retain full visibility.

### Query Insights API and index template on 2.19 (version-history)

On the 2.19 branch, Query Insights adds the `verbose` API parameter and a default index template in 2.19.2.

### Query Insights collection and storage defaults (3.0.0-update-2)

Query Insights skips profiled searches. Its default template for exported local indexes uses zero replicas.

### Query Insights dashboards (3.1.0-update-2)

Query Insights Dashboards adds views for Live Queries and Workload Management.

### Query Insights diagnostics (3.7.0)

Pass the `recommendations` parameter to the Top Queries API for inline recommendations. Use **Open in Profiler** from Query Details or open **Query Profiler** in Dev Tools to inspect shard timings and the query hierarchy.

### Query Insights history and retention (2.19.0)

Top N query records can be fetched by ID, and the `top_queries` response consistently includes `query_group_hashcode`. Query Insights Dashboards exposes historical query details and lets you configure the exporter and automatic index expiry through `delete_after`.

### Query Insights live and historical queries (3.2.0-update-2)

Live Queries supports multiple data sources and refreshes every 30 seconds by default. The Query Insights reader search limit increases to 500 records.

### Query Insights local history (3.5.0)

New local records store `source` as a string that can be truncated by configuration. Consumers of historical records should accept both strings and JSON objects. The local index maps `timestamp` as a date and retains existing local indexes when the exporter type changes.

### Query Insights recommendations (3.6.0)

Query Insights asynchronously analyzes Top N queries and reports suggested actions with confidence scores and estimated impact.

### Query Insights responses and index exclusions (3.1.0)

Query Insights adds an index exclusion setting and consolidates grouping settings. Historical results include metric labels, and the Live Queries API adds `isCancelled`.

### Query Insights settings and exclusions (3.4.0)

Dashboards shows Query Insights settings according to the selected cluster's version. Query Insights excludes its internal `top_queries-*` indexes from collection, and the query and query-group details views remove the **Open in search comparison** action.

### Query Insights table columns (3.8.0)

Use the column picker in Top N Queries and Live Queries to show or hide columns. Dashboards stores the selection in the browser's local storage.

### Search request IDs

**Search request IDs (3.5.0-update-2).**

Search requests have an `X-Request-Id` identifier for correlating work for an individual request.

**Search request ID format and length (3.6.0-update-2).**

Search requests accept custom `X-Request-Id` formats up to a configurable maximum length. The Security plugin also processes the header.

### Search request slow logs (3.6.0-update-2)

Search request slow-log entries include the indexes involved in the request.

### Top N query attribution and access (3.5.0)

Query Insights records the username and roles for Top N queries and exposes dedicated REST endpoints for settings so access can be granted independently. In the Top N Queries dashboard, filter or sort by workload group.

### Top N query export to S3 (3.6.0)

Export Top N queries to an S3 repository for long-term storage. The exporter writes timestamp-organized JSON files, and bucket lifecycle rules control retention.

### Top N query visualizations (3.6.0-update-2)

In Top N Queries, Stats & Visualizations shows P90 and P99 statistics and breaks queries down by node, index, user, or workload group. Performance Analysis includes line charts and a heatmap.

## Query validation, routing, and compatibility

### 64-bit bitmap queries (3.6.0-update-2)

Bitmap queries support 64-bit values through `bitmap64`.

### Completion suggester state limit (2026-09-opensearch-project-opensearch-release-notes)

The completion suggester now caps `max_determinized_states`.

### Default BM25 similarity (3.0.0)

The default similarity changes from `LegacyBM25Similarity` to `BM25Similarity`. Recheck score thresholds against the new default when upgrading.

### Mustache partials (3.8.0-update-2)

Core and Learning to Rank search templates no longer resolve Mustache partial includes. Inline the content of any partial that a template depends on.

### Nested query depth setting (breaking-changes)

In 3.0, `index.query.max_nested_depth` caps the number of levels of `nested` queries. It defaults to `20` and accepts values of at least `1`.

### Query clause limit responses (2026-09-opensearch-project-opensearch-release-notes)

`too_many_clauses` and `too_many_nested_clauses` now return HTTP 400.

### Query nesting limit (3.0.0-update-2)

Query parsing enforces a maximum nesting depth. Flatten generated query trees that exceed the limit.

### Query Workbench exports (3.0.0-update-2)

Query Workbench removes the Download JSON action. Use the query API when a workflow needs the raw JSON response.

### Query-string length limit on 2.19 (github-releases)

OpenSearch 2.19.4 adds the cluster setting `search.query.max_query_string_length` to cap search query-string length.

```yaml
search.query.max_query_string_length: 4096
```

### Query-string length monitoring (3.4.0-update-2)

Set the cluster setting `search.query.max_query_string_length_monitor_only` to `true` to monitor queries that exceed the query-string length limit while continuing to accept them.

### Query-string parenthesis depth (2026-10-opensearch-project-opensearch-release-notes)

Set `search.query.max_query_nesting_depth` to cap parenthesis nesting inside `query_string` expressions.

```yaml
search.query.max_query_nesting_depth: 100
```

### Remote cluster name validation (3.6.0-update-2)

Cross-cluster search in sniff mode can validate the connected cluster against an expected cluster name.

### Source filtering validation (3.7.0-update-2)

Ambiguous `_source` filters are subject to validation and deprecation warnings. Java callers should use the static `FetchSourceContext` constants in place of its deprecated boolean constructor.

### Terms lookup clause limits (3.6.0-update-2)

Terms lookup subqueries honor the cluster's `max_clause_count` setting.

### Weighted search routing preferences (2026-09-opensearch-project-opensearch-release-notes)

Server-injected search preferences are scoped per index and exempt from the strict weighted routing check.

### Weighted zonal search routing (ersion-history)

OpenSearch 2.5.0 supports assigning weights to zones to control how search requests are routed.

### Wildcard case handling on text fields (breaking-changes)

Starting in 2.5.0, `wildcard` queries on `text` fields honor `case_insensitive`. Existing patterns that relied on the previous behavior can return different matches.

### Wildcard field matching on 2.19 (github-releases)

OpenSearch 2.19.6 corrects case-insensitive matching and escaped patterns in queries on fields mapped as `wildcard`.

## Relevance experiments and judgments

### Cross-cluster search relevance (3.0.0-update-2)

Dashboards Search Relevance supports cross-cluster search, so relevance comparisons can query indexes on remote clusters.

### Custom indexes for implicit judgments (3.5.0-update-2)

Search Relevance can parse custom User Behavior Insights indexes when building implicit judgments.

### Failed queries in Search Evaluation (3.8.0)

Search Evaluation distinguishes a failed query from a successful query that returns zero hits.

### Hybrid search optimizer (3.7.0)

`HYBRID_OPTIMIZER` can evaluate 82 variants per query, including `z_score` normalization and reciprocal rank fusion with different `rank_constant` values. Select specific techniques to restrict an experiment.

### Judgment set CSV uploads (3.7.0)

Upload judgment sets as CSV files of up to 10,000 rows directly in Search Relevance Workbench.

### LLM-generated relevance judgments (3.8.0-update-2)

Search Relevance can generate judgments through any ML Commons LLM connector, including existing compatible connectors. Judgment metadata includes success and failure counts and identifies failed queries.

### Numeric judgment token limits (3.8.0)

The Search Relevance judgment route in Dashboards accepts a JSON number for `tokenLimit`, for example `"tokenLimit": 512`.

### Parameterized relevance experiments (3.8.0-update-2)

Search configurations accept Mustache variables in query DSL alongside legacy `%SearchText%` placeholders. For example, a query can use `{"query":{"term":{"category":"{{category}}"}}}` to parameterize the category filter.

### Plugin queries in Search Relevance (3.4.0-update-2)

Search Relevance can serialize queries that use DSL extensions from installed plugins such as Learning to Rank, allowing those queries in relevance experiments.

### Query set reference answers (3.8.0)

The Query Set Details page in Dashboards displays stored reference answers.

### Relevance experiment validation (3.8.0-update-2)

Referenced Search Relevance resources must exist at creation or update time. Call `GET /_plugins/_search_relevance/experiments/{id}/validate` to check the current query set, judgments, and search configurations against the inputs used at execution. The check reports `VALID`, `DRIFTED`, or `UNAVAILABLE`.

### Relevance tuning in Dashboards (3.8.0-update-2)

The `chatCommandEnabled` feature flag controls the availability of the `/search-relevance` chat command.

### Search Relevance API prefix (3.1.0)

The release notes list `/_plugin/_search_relevance` as the backend API prefix.

### Search Relevance descriptions (3.8.0)

Search configurations in Dashboards can have a description. A description is optional when creating a query set.

### Search Relevance experiment and judgment workflows (3.2.0-update-2)

Dashboards defaults to the new Search Relevance Workbench interface with an opt-out and can visualize evaluation and hybrid experiment results. Use the start and end dates in the implicit judgment form to restrict the User Behavior Insights events used to calculate judgments.

### Search Relevance experiments (3.4.0)

Schedule or unschedule experiments in the Workbench or through the scheduling APIs, and compare agentic search results in the single-query comparison tool. Filter experiments by type, status, or GUID, and look up search configurations, query sets, and judgment lists by GUID.

### Search Relevance index initialization (3.1.0-update-2)

Search Relevance APIs create their backing indexes on demand. A plugin installation can therefore have no backing indexes until an operation needs them.

### Search Relevance judgment prompts (3.5.0)

Supply a custom prompt template when using an LLM to judge relevance. The single-query comparison UI can reuse saved search configurations.

### Search relevance metrics (3.6.0)

Evaluate experiments with Recall@K, Mean Reciprocal Rank, or DCG@K. Precision and MAP now use a percentile-based threshold to decide which judgments count as relevant.

### Search Relevance monitoring (3.2.0-update-2)

Search Relevance Dashboards publishes metrics statistics without authorization so monitoring systems can collect them.

### Search Relevance query set uploads (3.1.0-update-2)

Search Relevance validates the query set text and checks the file size on upload.

### Search Relevance resource searches (3.5.0)

Use the `_search` endpoints to query search configurations, judgments, query sets, and experiments with OpenSearch Query DSL. Use `status=COMPLETED` when listing judgments for experiments that require completed judgments.

### Search Relevance Workbench

**Search Relevance Workbench (3.1.0).**

Use the workbench to compare search configurations, run hybrid search experiments, and evaluate results with User Behavior Insights or imported judgments. The backend adds a stats API and represents judgment values as ratings.

**Search Relevance Workbench (3.6.0).**

Run experiments against multiple data sources and give them optional names and descriptions. Create query sets in the UI from plain text, key-value input, or NDJSON, and upload `.ndjson` or `.jsonl` files.

**Search Relevance Workbench general availability (version-history).**

Search Relevance Workbench reaches general availability in OpenSearch 3.5.0.

## Search pipelines, inference, and reranking

### Deferred query templates (2.19.0)

A `template` query can contain placeholders that a search request processor fills in during pipeline execution.

### Field-based reranking (ersion-history)

OpenSearch 2.18.0 can rerank search hits using the value of a document field.

### Learning to Rank administration (2.19.0)

The Learning to Rank plugin exposes runtime statistics through a REST endpoint and has read and full-access security roles. Its `.ltrstore*` indexes are system indexes.

### Learning to Rank missing values (3.2.0-update-2)

Learning to Rank supports missing feature values when scoring with XGBoost models.

### ML inference search processor failures (2.19.1)

The search pipeline now honors `ignore_failure` on `ml_inference` processors. Set it to `true` to let the pipeline continue when the processor fails.

### Multi-search template request limits (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, `_msearch/template` enforces a subrequest count limit and applies circuit breaking.

### Nested fields in reranking (3.6.0-update-2)

In the rerank processor's `document_fields`, use nested and dotted field references to extract text for reranking.

### Numeric values in ML inference templates (3.6.0-update-2)

ML inference query template substitution preserves numeric types.

### Reranking score storage (3.8.0-update-2)

Configure a custom field for the previous rerank score to avoid overwriting an existing document field.

### Search pipeline tracing (2.19.0)

Set `verbose_pipeline=true` to see how each processor transforms the request or response. For example, run `GET /products/_search?search_pipeline=debug&verbose_pipeline=true` against an existing `debug` pipeline.

### Search-time inference inputs (2.19.0)

The ML inference search request extension supplies additional model inputs with each search request. Use it when the inference processor needs request-specific data beyond the fields it reads from the query.

### Semantic sentence highlighting (3.0.0)

A pretrained model can highlight sentences by meaning in keyword, neural, and hybrid searches. The semantic highlighter supports custom highlight tags.
