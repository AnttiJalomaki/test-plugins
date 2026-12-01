# ES|QL and Distributed Querying

## Lookup joins, views, and enrichment ordering

### Lookup joins: keys, remote input, filtering, and ordering

**8.18.0.** `LOOKUP JOIN` is available in technical preview. It enriches rows in an ES|QL pipeline with matching records from a lookup index.

In 9.0.3, ES|QL `LOOKUP JOIN` accepts `date_nanos` join keys. [Release note reference](https://github.com/elastic/elasticsearch/pull/127962)

**9.1.0.** `LOOKUP JOIN` accepts lookup-index aliases and compatible mixed numeric key types. Put remote `ENRICH` before the lookup join because the pipeline rejects it afterward.

**9.2.0.** `LOOKUP JOIN` accepts multiple key fields and cross-cluster input. Comparison expressions in `ON` are in technical preview, and remote `ENRICH` can now follow a lookup join.

```esql
FROM index1 | LOOKUP JOIN lookup_index ON field1, field2
FROM index1 | LOOKUP JOIN lookup_index ON left_field1 > right_field1 AND left_field2 <= right_field2
FROM logs-*, remote:logs-* | LOOKUP JOIN clients ON ip
```

**9.3.0.** Full-text functions and other Lucene-pushable conditions can reference fields added by `LOOKUP JOIN`. The `KQL` function also accepts an options map.

In 9.4.0, ES|QL warns when a `SORT` appears before `LOOKUP JOIN`. To order the joined output, place `SORT` after the join.

### ES|QL remote enrichment ordering

In 9.1.1, a remote-only `ENRICH` cannot follow `FORK`. In 9.1.5, it also cannot follow the sequence `LIMIT ... | MV_EXPAND ...`. Move the enrichment earlier in the pipeline where the query permits. [FORK restriction](https://github.com/elastic/elasticsearch/pull/131945) · [LIMIT and MV_EXPAND restriction](https://github.com/elastic/elasticsearch/pull/135051)

### ES|QL views

**9.4.0.** A view exposes the columns of a saved ES|QL pipeline as a virtual index. A `FROM` clause can mix views, indices, and wildcard patterns, for example `FROM recent_orders, daily_totals, archived-orders-*`.

### ES|QL view privileges

**9.4.0.** View create, read, update, and delete operations are authorized as index actions, and one delete request can remove multiple views. Querying views is unavailable with document-level or field-level security.

### ES|QL views on serverless

In 9.5.0, the views REST API is available on serverless deployments.

## Pipeline expressions, branches, grouping, and fusion

### Sequential ES|QL renaming

**9.0.0.** Each rename in a `RENAME` command sees the result of earlier renames in that command. `ROW a = 1 | RENAME a AS b, b AS c` returns the single column `c`.

### References within `ROW`

**9.4.0.** A `ROW` expression can reference a column defined earlier in the same command, for example `ROW a = 1, b = a + 1`.

### ES|QL parameters for identifiers and limits

**9.1.0.** Use a double marker for an identifier, as in `KEEP ??field`, and a value parameter for a row limit, as in `LIMIT ?limit`.

### Empty list parameters in ES|QL

In 9.4.1 and 9.3.5, named parameters reject empty lists. In 9.4.4, empty list query parameters are treated as null.

### ES|QL `FORK`

**9.1.0.** In technical preview, `FORK` runs each branch on the same input and combines their rows. The `_fork` column identifies the branch as `fork1`, `fork2`, and so on.

```esql
FROM test
| FORK (WHERE content:"fox") (WHERE content:"dog")
| SORT _fork
```

### ES|QL patterns and branches

**9.3.0.** `LIKE` and `RLIKE` accept parameterized patterns, as in `WHERE service.name RLIKE ?pattern`. `GROK` accepts multiple patterns, and `FORK` supports a single branch and cross-cluster queries.

### ES|QL branch limits

**9.4.0.** Use an explicit `LIMIT` inside a `FORK` or subquery branch to cap its output. Branches no longer receive individual implicit row limits.

### Per-group limits in ES|QL

**9.4.0.** `LIMIT BY` is in technical preview and accepts grouping expressions such as `BUCKET`. Use `FROM logs-* | SORT @timestamp DESC | LIMIT 2 BY host.name` to keep up to two rows per host in timestamp order.

### ES|QL `INLINESTATS`

**9.2.0.** The technical-preview `INLINESTATS` command adds aggregate columns while retaining input rows. It supports aggregate filters and cross-cluster queries. `TS` queries reject it.

```esql
FROM logs-* | INLINESTATS events = COUNT(*) BY host.name
```

### ES|QL categorization with multiple grouping keys

**9.0.0.** `CATEGORIZE` handles null inputs and can be combined with other grouping expressions. For example, use `STATS total = COUNT(*) BY category = CATEGORIZE(message), service.name` to count message categories by service.

### ES|QL `TOP` output field

**9.3.0.** `TOP` accepts an extra output field. It ranks by the input field and returns the corresponding values from the output field.

### ES|QL aggregate input types

In 9.5.0, `FIRST`, `EARLIEST`, `LAST`, and `LATEST` support spatial types, `version`, `unsigned_long`, `dense_vector`, `exponential_histogram`, and `tdigest`. `TOP` also accepts `keyword` and `text` when an output field is supplied.

### ES|QL unsigned extrema

In 9.2.0, `MIN` and `MAX` accept `unsigned_long` inputs. [Release note reference](https://github.com/elastic/elasticsearch/pull/131694)

### ES|QL rounding points

In 9.1.0, `ROUND_TO` rounds values down to points you supply. For example, `ROW value = 17 | EVAL band = ROUND_TO(value, 0, 10, 20)` returns a band of `10`. [Release note reference](https://github.com/elastic/elasticsearch/pull/128278)

### ES|QL sampling

In 9.1.0, ES|QL adds random row sampling and a separate `SAMPLE` aggregation for sampling values within groups. [Random sampling](https://github.com/elastic/elasticsearch/pull/125570) · [Sample aggregation](https://github.com/elastic/elasticsearch/pull/127629)

### ES|QL duplicate removal

In 9.5.0, `DEDUP` keeps one row per distinct key, for example `FROM events | DEDUP event.id`.

### Grouped ES|QL change detection

In 9.5.0, `CHANGE_POINT` accepts a `BY` clause to detect changes separately for each group.

```esql
FROM service-metrics
| SORT @timestamp
| CHANGE_POINT latency BY service.name
```

### ES|QL fusion keys

In 9.3.0, `FUSE KEY BY` takes a list of qualified names. `FUSE GROUP BY` accepts dotted names such as `service.name` and identifier parameters such as `??group_field`.

### ES|QL `FUSE` passthrough values

In 9.5.0, `FUSE` uses `FIRST` to select the value of each passthrough column when combining results.

### ES|QL `FUSE` availability

`FUSE` is generally available in 9.5.0.

### ES|QL approximate analytics

In 9.4.0, use the `SET approximate` query setting to opt into approximate analytical queries. [Release note reference](https://github.com/elastic/elasticsearch/pull/139908)

### ES|QL approximation coverage

In 9.5.0, approximate queries support `FORK`, `LOOKUP JOIN`, and `INLINESTATS`.

## Full-text matching, patterns, and query validation

### ES|QL full-text options and scoring

**9.0.0.** `MATCH` and `QSTR` accept options maps. Full-text predicates can be combined with `OR` and still contribute to the score when the query requests `METADATA _score`.

```esql
FROM articles METADATA _score
| WHERE MATCH(title, "quick fox", {"operator": "and"}) OR MATCH(body, "quick fox")
| SORT _score DESC
```

### ES|QL full-text functions

**9.1.0.** `MATCH_PHRASE(message, "brown fox")` is in technical preview. Full-text predicates can be used in `STATS`, and search functions require indices in `standard` mode.

### KQL predicates in ES|QL

The `KQL` function is in technical preview in 9.0.0. Use `FROM access-logs | WHERE KQL("status: 500")` to apply a KQL filter in an ES|QL pipeline. [Release note](https://github.com/elastic/elasticsearch/pull/119730)

### ES|QL matching with no analyzed terms

In 9.2.7 and 9.3.2, `MATCH` accepts the `zero_terms_query` option. Use `MATCH(message, "the", {"zero_terms_query": "all"})` to match all documents if the analyzer removes every search term.

### Full-text search on ES|QL expressions

In 9.5.0, `MATCH` and `:` can analyze a computed `text` expression row by row. For example, `ROW status = "service ready" | WHERE MATCH(TO_TEXT(status), "ready")` can match a row without an indexed field.

### ES|QL full-text casts on indexed fields

In 9.5.5, `MATCH` and `MATCH_PHRASE` honor `TO_STRING` and `TO_TEXT` on indexed fields. [String casts](https://github.com/elastic/elasticsearch/pull/159416) · [Text casts](https://github.com/elastic/elasticsearch/pull/159269)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### ES|QL full-text validation

**9.4.0.** Put full-text predicates before `MV_EXPAND`. The query argument to `TOP_SNIPPETS` must be foldable, for example a string literal, and `TOP_SNIPPETS`, `CHUNK`, and `RERANK` accept multi-valued fields.

### ES|QL full-text predicates after a union

In 9.5.5, ES|QL rejects a full-text function after a union of subqueries if a branch has a top-N operation, such as `SORT` followed by `LIMIT`. [Release note](https://github.com/elastic/elasticsearch/pull/158578)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### ES|QL wildcard pattern lists

**9.1.0.** Use `WHERE service.name LIKE ("api-*", "worker-*")` to match either wildcard pattern.

### ES|QL regular-expression lists

**9.2.0.** `RLIKE` accepts a list of alternative regex patterns, as in `WHERE service.name RLIKE ("api-.*", "worker-.*")`.

### ES|QL pattern lists on keyword and wildcard fields

Version 9.5.4 corrects `LIKE` and `RLIKE` with pattern lists on `keyword` fields mapped with `index: false` and fixes errors for these lists on `wildcard` fields. [Release note](https://github.com/elastic/elasticsearch/pull/158228)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Quoting ES|QL index patterns

Quote a pattern containing parentheses, as in `FROM "logs-(prod)"`. For remote patterns, quote the entire expression or leave it entirely unquoted, as in `FROM "remote:logs-*"` or `FROM remote:logs-*`.

## Vector search, inference, and snippets

### ES|QL vector queries

**9.2.0.** ES|QL supports `dense_vector` fields and the `KNN` search function. Use `V_HAMMING` to compute Hamming distance between dense vectors and `V_MAGNITUDE` to get a vector’s magnitude.

### ES|QL `KNN` search breadth

**9.3.0.** The `KNN` options map accepts `k` and `visit_percentage`, for example `KNN(embedding, [1.0, 0.0], {"k": 10, "visit_percentage": 5})`.

### Dense vectors in ES|QL

**9.4.0.** `dense_vector` values support equality, scalar and vector arithmetic, `COALESCE`, `SUM`, `COUNT`, `PRESENT`, and `ABSENT`. Dense-vector functions, including `TEXT_EMBEDDING`, and the `RERANK` command are generally available.

### ES|QL `COMPLETION`

**9.1.0.** The technical-preview `COMPLETION` command runs text generation through an inference endpoint from within a query pipeline.

### ES|QL inference availability

**9.3.0.** `TEXT_EMBEDDING` is available in release builds. Inference commands support cross-cluster queries, and `COMPLETION` and `RERANK` have usage limits.

### ES|QL text chunks and snippets

**9.3.0.** `CHUNK` and `TOP_SNIPPETS` are in technical preview. `CHUNK` accepts an optional `chunking_settings` argument, and `TOP_SNIPPETS` returns the best snippets for a field.

### ES|QL snippets

In 9.5.0, `TOP_SNIPPETS` supports highlighting, analyzer selection, and ordering.

### Unresolved ES|QL MMR query vectors

In 9.4.7 and 9.5.4, an unresolved query vector for ES|QL `MMR` returns HTTP `400`. [Release note](https://github.com/elastic/elasticsearch/pull/158301)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

## Time-series aggregation and date expressions

### Sliding windows in ES|QL time-series aggregations

**9.3.0.** Pass the window as the second argument to a time-series aggregation. The window must be a multiple of the grouping bucket, and omitting it uses the bucket width.

```esql
TS metrics
| WHERE TRANGE(1h)
| STATS avg(rate(requests, 10m)) BY TBUCKET(1m), host
```

### Time-series window widths

**9.4.0.** A time-series aggregation window can be shorter than the bucket width or any other duration that is valid for the aggregation, even when it is not an exact multiple. For a `10m` bucket, both `RATE(requests, 5m)` and `RATE(requests, 15m)` are valid.

```esql
TS metrics | STATS AVG(RATE(requests, 15m)) BY TBUCKET(10m), host
```

### ES|QL time-series grouping

**9.3.0.** In a `TS` query, `GROUP BY ALL` groups by the time-series dimensions and returns those dimensions as columns. `MV_EXPAND` is disallowed before `STATS` in a `TS` query.

### ES|QL `FORK` placement in time-series queries

In 9.5.7, `TS` pipelines reject `FORK` before the first `STATS`. Put the first `STATS` ahead of `FORK` when using both commands. [Release note](https://github.com/elastic/elasticsearch/pull/165906)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### ES|QL implicit timestamps and grouping

In 9.4.10 and 9.5.7, ES|QL leaves the implicit `@timestamp` column out of `STATS` grouping keys. Specify timestamp grouping explicitly when needed. [Release note](https://github.com/elastic/elasticsearch/pull/164602)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Target bucket counts

**9.4.0.** `TBUCKET` accepts a numeric target bucket count with explicit start and end dates. Use `TBUCKET(100)` when Kibana supplies the timestamp range filter.

### Time-series metric discovery

**9.4.0.** `TS metrics | METRICS_INFO` returns one row per metric with `metric_name`, `data_stream`, `unit`, `metric_type`, `field_type`, and `dimension_fields`. Use `TS metrics | TS_INFO` for one row per metric and series, including a `dimensions` column with the series’ dimension names and values as a JSON object.

### `aggregate_metric_double` in ES|QL

**9.4.0.** Native aggregations such as `MIN`, `MAX`, `SUM`, `AVG`, and `COUNT` use the stored metric components. Operations without native support, such as `STD_DEV`, use each input’s `sum / value_count`.

### ES|QL time-series arithmetic

In 9.4.0, `TS | STATS` accepts arithmetic across time-series aggregates, as in `TS metrics | STATS per_minute = AVG(RATE(requests)) * 60 BY TBUCKET(1m)`. Binary operators can also take `aggregate_metric_double` operands.

### Time-series metric casts

In 9.5.0, ES|QL can explicitly interpret a metric as a counter with `TO_COUNTER(requests)` or `requests::counter`, or as a gauge with `TO_GAUGE(temperature)` or `temperature::gauge`.

### ES|QL missing time-series values

In 9.2.0, `ABSENT_OVER_TIME` detects missing values over a time-series aggregation interval. [Release note reference](https://github.com/elastic/elasticsearch/pull/134475)

### Time-series identifier metadata in ES|QL

In 9.2.0, select `_tsid` as metadata to use the time-series identifier in the pipeline, for example `FROM metrics-* METADATA _tsid | KEEP _tsid`. [Release note reference](https://github.com/elastic/elasticsearch/pull/135204)

### ES|QL nanosecond dates

**9.0.0.** `date_nanos` works with `IN`, `BUCKET`, `DATE_DIFF`, `DATE_EXTRACT`, and `DATE_FORMAT`. Comparisons can mix nanosecond and millisecond date values.

### ES|QL date expressions

**9.1.0.** `DATE_TRUNC` accepts arbitrary intervals such as `DATE_TRUNC(7 minutes, @timestamp)`. Inline casts accept the `::date` spelling.

### ES|QL time zones and locales

**9.3.0.** The request `time_zone` applies to `KQL` and `QSTR`. `DATE_TRUNC`, `BUCKET`, `TBUCKET`, and `DATE_DIFF` support time zones, and `DATE_PARSE` accepts locale and time-zone arguments.

### ES|QL date and time operations

In 9.4.0, `DATE_FORMAT`, `TO_DATETIME`, `TO_DATE_NANOS`, `TO_STRING`, and `TRANGE` support time zones, and the query response formats dates using the requested time zone. In 9.3.0, `DATE_TRUNC` can be used in `TS` queries.

### ES|QL `TRANGE` null arguments

Versions 9.4.8 and 9.5.5 reject `TRANGE` queries when either the start or the offset is null. [Release note](https://github.com/elastic/elasticsearch/pull/159125)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### ES|QL cumulative T-Digest warnings

In 9.5.5, encountering a cumulative T-Digest histogram produces an ES|QL warning and the query can continue. [Release note](https://github.com/elastic/elasticsearch/pull/160534)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

## Multivalue, string, spatial, and field functions

### ES|QL multivalue set operations

ES|QL adds `MV_INTERSECTION` in 9.3.0 and `MV_UNION`, `MV_DIFFERENCE`, and `MV_INTERSECTS` in 9.4.0. For example, `ROW a = [1, 2], b = [2, 3] | EVAL shared = MV_INTERSECTION(a, b), overlaps = MV_INTERSECTS(a, b)` returns the shared value and whether the inputs overlap.

### Multivalue containment in ES|QL

In 9.2.0, `MV_CONTAINS` tests whether one multivalued expression contains every value in another. For example, `ROW tags = ["web", "prod", "us"] | WHERE MV_CONTAINS(tags, ["web", "prod"])`. [Release note reference](https://github.com/elastic/elasticsearch/pull/133636)

### Mixed numeric arguments in ES|QL

`CASE`, `GREATEST`, and `LEAST` implicitly convert mixed numeric inputs to a common type. For example, `ROW result = GREATEST(1, 2.5)` returns `2.5`. [Release note](https://github.com/elastic/elasticsearch/pull/122601)

### ES|QL `CASE` conditions with list values

In 9.4.9 and 9.5.6, `CASE` accepts a single-element boolean list as a condition, as in `ROW result = CASE([true], "yes", "no")`. Conditions with multiple values emit the `single-value function encountered multi-value` warning. [Release note](https://github.com/elastic/elasticsearch/pull/157956)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Hashing values in ES|QL

Use `HASH` with an algorithm and a string, as in `ROW digest = HASH("SHA-256", "hello")`. [Release note](https://github.com/elastic/elasticsearch/pull/117989)

### ES|QL base64 decoding

In 9.4.5 and 9.5.1, `FROM_BASE64` returns null with a warning when the decoded bytes are invalid UTF-8.

### Reversing strings with CRLF in ES|QL

In 9.4.7 and 9.5.4, string reversal treats CRLF as a single unit. A `\r\n` pair keeps that order in the result. [Release note](https://github.com/elastic/elasticsearch/pull/158745)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### ES|QL circuit breaking for large values

In 9.4.8 and 9.5.5, memory allocations by the Base64 functions, `MV_CONCAT`, and `MV_ZIP` can trip a circuit breaker. [Release note](https://github.com/elastic/elasticsearch/pull/159659)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### ES|QL geolocation

In 9.5.0, use the ES|QL `IP_LOCATION` command to enrich IP addresses with geolocation data.

### ES|QL event parsing

In 9.4.0, ES|QL provides the `USER_AGENT`, `REGISTERED_DOMAIN`, and `URI_PART` commands to parse browser details, registered domains, and URI components. In 9.3.0, the `NETWORK_DIRECTION` function classifies traffic direction from IP addresses.

### ES|QL Grok timeout

In 9.3.8 and 9.4.4, a watchdog limits the time ES|QL `GROK` spends matching a pattern.

### ES|QL `GROK` conversion warnings

In 9.4.8 and 9.5.5, ES|QL `GROK` emits a warning when a capture fails conversion to the type declared in the pattern. [Release note](https://github.com/elastic/elasticsearch/pull/160574)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### ES|QL JSON extraction

`JSON_EXTRACT` is generally available in 9.5.0. Calling it on `_source` produces a warning when `_source` is null.

### Flattened fields in ES|QL

In 9.5.0 technical preview, `FIELD_EXTRACT` takes the literal key of a `flattened` field, including any dots. It returns a `keyword`, which is multivalued when the key holds multiple values.

```esql
FROM events
| EVAL hostname = FIELD_EXTRACT(attributes, "host.name")
```

### Date ranges in ES|QL

In 9.5.0 technical preview, ES|QL supports `date_range` with `TO_DATE_RANGE`, `TO_RANGE`, `RANGE_MIN`, `RANGE_MAX`, `RANGE_CONTAINS`, `RANGE_INTERSECTS`, and `RANGE_WITHIN`. These fields also work with generic functions such as `COUNT`, `PRESENT`, `ABSENT`, and multivalue functions.

### Geographic decay origins in ES|QL

In 9.5.0, a `geo_point` origin for `DECAY` uses latitude followed by longitude.

### ES|QL spatial set operations

In 9.5.0, ES|QL provides `ST_UNION`, `ST_INTERSECTION`, `ST_DIFFERENCE`, and `ST_SYMDIFFERENCE` for combining or comparing geometries.

### ES|QL spatial functions

In 9.4.0, `ST_CENTROID_AGG` accepts `geo_shape` and `cartesian_shape`. ES|QL also adds `ST_DIMENSION`, `ST_GEOMETRYTYPE`, `ST_ISEMPTY`, `ST_BUFFER`, `ST_SIMPLIFY`, and `ST_SimplifyPreserveTopology` for inspecting and transforming geometries.

### ES|QL geographic grid predicates

In 9.2.0, `ST_INTERSECTS` and `ST_DISJOINT` accept geohash, geotile, and geohex grid values. [Release note reference](https://github.com/elastic/elasticsearch/pull/133546)

### Spatial bounds in ES|QL

Use `ST_ENVELOPE(geometry)` for the bounds of one geometry and `ST_EXTENT_AGG(geometry)` for the bounds across rows. For example, `FROM places | STATS bounds = ST_EXTENT_AGG(location) | EVAL west = ST_XMIN(bounds)` reads one coordinate of the aggregate bounds. `ST_XMAX`, `ST_YMIN`, and `ST_YMAX` are also available. [Extent aggregation](https://github.com/elastic/elasticsearch/pull/117451) · [Envelope and accessors](https://github.com/elastic/elasticsearch/pull/116964)

### Collecting spatial values in ES|QL

`VALUES` accepts spatial fields, so `FROM places | STATS locations = VALUES(location) BY region` can collect distinct geometries by region. [Release note](https://github.com/elastic/elasticsearch/pull/122886)

## Unmapped fields, external datasets, and metadata

### ES|QL unmapped field policies

In 9.3.0 technical preview, use `SET unmapped_fields = "nullify";` to resolve unmapped field references to null, or `SET unmapped_fields = "fail";` to reject them.

### Loading unmapped fields in ES|QL

**9.4.0.** The technical-preview `unmapped_fields="load"` mode loads unmapped values from `_source`, including synthetic source. In this mode, partially mapped `keyword` fields trigger loading automatically, and partially mapped fields of other types can be projected.

```esql
SET unmapped_fields = "load";
FROM logs-* | KEEP extra_tag
```

### Loading unmapped fields in ES|QL branches

In 9.5.0, `SET unmapped_fields = "load";` works with views, subqueries, and `FORK`. Full-text functions can use loaded unmapped fields, and partially unmapped values that cannot be implicitly converted yield null.

### ES|QL external data sources

**9.4.0.** The external source framework supports CSV, TSV, NDJSON, Parquet, and ORC. For public object storage, the Azure, GCS, and S3 connectors accept `auth=none`.

### ES|QL external source formats

In 9.4.0, the external-source framework adds support for gzip, bzip2, Zstandard, LZ4, Snappy, and Brotli compression. The CSV reader supports configurable error handling and bracket-delimited multivalues.

### Experimental ES|QL data federation

In 9.5.0, enabling managed external data sources for S3 requires `esql.federation.enabled: true` in the server configuration and `xpack.dataFederation.enabled: true` in the UI configuration.

### ES|QL external data partition options

In 9.5.5, ES|QL applies `partition_detection` and `partition_path` when querying external data. [Release note](https://github.com/elastic/elasticsearch/pull/157208)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### ES|QL external dataset schema width

Version 9.5.7 caps the number of columns in schemas for external CSV, TSV, and Parquet datasets. [Release note](https://github.com/elastic/elasticsearch/pull/160944)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### ES|QL request options

**9.2.0.** Query parameters can be multivalued, and `include_execution_metadata` requests execution metadata. Text response formats reject `profile`.

### ES|QL metadata

In 9.4.0, ES|QL can expose project metadata for cross-project search and the mapper-size plugin's `_size` metadata. For an index with that plugin and field enabled, use `FROM events METADATA _size | KEEP _size`. In 9.3.0, `include_execution_metadata` also returns execution metadata for local-only queries.

### ES|QL `METADATA` in subqueries and views

Version 9.5.5 fixes the handling of `METADATA` with subqueries and extends it to logical views. [Release note](https://github.com/elastic/elasticsearch/pull/157233)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

## Partial results, async retrieval, and response formats

### ES|QL partial results by default

ES|QL returns partial results by default in 8.19.0 and 9.1.0, so check `is_partial` before treating a response as complete. To require complete results, pass `?allow_partial_results=false` or set `esql.query.allow_partial_results` to `false` on the cluster.

### ES|QL partial results

**9.1.0.** Set `allow_partial_results` to permit partial results, including for cross-cluster queries. Partial responses report failures, and `skip_unavailable=true` can skip a remote cluster that fails during execution.

### ES|QL errors from missing remote indices

With `skip_unavailable=true`, a missing index on a remote cluster is nonfatal in 9.1.0. Check the cluster metadata for `skipped` or `partial` status.

### Async ES|QL results

**9.0.0.** Clients can request partial results while an async query is running and inspect cross-cluster metadata before completion. Async retrieval supports response formatting, for example `GET /_query/async/<id>?format=csv`.

### ES|QL async expiry

In 9.2.8 and 9.3.3, expiry cancels an ES|QL async query that is still running.

### Cancelled ES|QL queries

In 9.4.10 and 9.5.7, cancellation fails the query even when partial results are enabled. [Release note](https://github.com/elastic/elasticsearch/pull/163047)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Null columns in ES|QL text output

Text response formats omit columns whose values are all null. Consumers that require a fixed set of columns can request JSON. [Release note](https://github.com/elastic/elasticsearch/pull/117643)

### ES|QL Arrow date output

In 9.5.0, Arrow output supports `date_nanos` and `date_range` columns.

### ES|QL Arrow output and all-null columns

In 9.5.6, Arrow responses honor `drop_null_columns`. Set `"drop_null_columns": true` in the query request body to omit columns whose values are all null. [Release note](https://github.com/elastic/elasticsearch/pull/163009)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Async result retrieval

**9.4.0.** Use `?return_intermediate_results=false` on async result retrieval to suppress partial results. Async task status exposes `keep_alive`.

### Pagination in interim cross-cluster search responses

In 9.5.7, interim async cross-cluster search results honor the original search's `from` and `size`. [Release note](https://github.com/elastic/elasticsearch/pull/163290)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## Cross-cluster and cross-project queries, SQL, and EQL

### Cross-cluster ES|QL availability and licensing

**9.0.0.** Cross-cluster ES|QL queries require an Enterprise license.

**8.19.0.** Cross-cluster ES|QL queries move from technical preview to general availability in 8.19.0 and 9.1.0.

### Cross-project search routing

**9.3.0.** Use `project_routing` with `_search`, `_async_search`, `_msearch`, EQL, SQL and JDBC. Field capabilities can take it in the request body, and point-in-time handles can be opened and closed across projects.

### SQL clients and cross-project routing

**9.4.0.** SQL JDBC and CLI clients accept API-key authentication, and the CLI accepts `project_routing`. Cross-project search supports templated search requests, data streams, and scroll.

### Cross-cluster search exclusion order

In 9.5.0, a remote cluster exclusion applies only to targets listed before it. For example, `GET /remote*:logs-*,-remote1:*,remote1:logs-keep/_search` excludes `remote1` from the wildcard target and then explicitly includes `remote1:logs-keep`.

### Fleet search endpoints

In 9.3.0, `/_fleet/_fleet_search` and `/_fleet/_fleet_msearch` search only the local cluster.

### EQL partial search results

In 9.0.0, EQL defaults `allow_partial_search_results` to `true`. Set it to `false` to fail on partial searches.

### Cross-cluster point-in-time metadata

In 9.5.0, the open point-in-time response includes `_clusters` for cross-cluster requests so clients can inspect cluster participation when opening the point in time.

### Cross-cluster point-in-time searches during upgrades

Versions 9.4.8 and 9.5.5 fix the `unknown transport version` error when a cross-cluster search uses a point in time across mixed versions. [Release note](https://github.com/elastic/elasticsearch/pull/159248)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### Missing remote indices during inference rewrite

In 9.4.8 and 9.5.5, cross-cluster search tolerates missing remote indices during the inference rewrite. [Release note](https://github.com/elastic/elasticsearch/pull/160207)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### SQL string insertion result limit

In 9.4.7 and 9.5.3, the SQL string function `INSERT` applies the result size limit to its output. [Release note](https://github.com/elastic/elasticsearch/pull/157752)

*Batch attribution: 2026-09-elasticsearch-release-notes.*
