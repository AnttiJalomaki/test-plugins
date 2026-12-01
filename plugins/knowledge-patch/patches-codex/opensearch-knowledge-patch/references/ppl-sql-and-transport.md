# PPL, SQL, Query APIs, and Transports

## PPL planning, execution, and compatibility

### Calcite PPL query coverage

(3.0.0-update-2) Calcite-backed PPL supports multiple tables and index patterns, nested fields, and fields of type IP, geo-point, and binary. It also supports `TYPEOF` expressions and grouping by time spans.

### Calcite pushdown and explain output

(3.0.0-update-2) Calcite enables pushdown optimization by default, including support for pushing aggregations into index scans. Consumers of the PPL explain endpoint need to account for the Calcite plan output.

### Calcite-backed log patterns

(3.1.0-update-2) The Calcite implementation of the PPL `patterns` command supports the Brain and simple pattern methods. The stream pattern method was reverted in the V2 engine.

### Double overflow in query arithmetic

(3.6.0-update-2) The SQL plugin returns `null` when double-precision arithmetic overflows to infinity.

### Incompatible PPL case branches

(3.8.0) A `case()` expression with incompatible branch types returns HTTP 400.

### Nested operations in Calcite

(3.5.0-update-2) The Calcite query engine supports aggregations on nested fields and can push filters on those fields down as OpenSearch `nested` queries.

### PIT search sort tiebreaker

(3.3.0) The SQL plugin uses `_shard_doc` as the default sort tiebreaker for point-in-time searches.

### PPL and SQL time zone

(3.2.0-update-2) Date and time functions default to UTC in PPL and SQL.

### PPL comments

(3.0.0-update-2) PPL accepts line and block comments. For example, `source=logs /* preview */ | head 5` uses an inline block comment.

### PPL explain and query controls

(3.4.0) Request `format=yaml` on the Explain API to get a YAML plan. Calcite queries support timeouts, and the composite aggregation bucket size is configurable.

### PPL explain and results

(3.8.0-update-2) Use `_explain?format=json_tree` for a machine-readable plan tree. The `head` command preserves struct and nested columns, and the analytics-engine route honors `fetch_size`.

### PPL fallback behavior

(3.2.0-update-2) Automatic fallback to the V2 engine after a failed PPL query is disabled by default.

(3.3.0) PPL implicitly falls back to the V2 engine for commands that Calcite does not support. The SQL plugin supports direct-query data sources, with experimental permissions for them in Security Dashboards.

### PPL log-pattern output

(3.3.0) The `patterns` command can return examples in `sample_logs`. Numbered pattern tokens are optional.

### PPL machine learning categories

(3.5.0) The `ml` command accepts `category_field` to identify the field that contains the category.

### PPL metadata fields

(2.19.0) PPL queries can reference document metadata fields alongside ordinary document fields.

### PPL nested field updates

(3.7.0-update-2) Multiple dotted-path assignments in one `eval` preserve the root map. `json_set` and `json_delete` accept paths with an explicit root, such as `$.key`.

### PPL profiling and explain options

(3.5.0) PPL profiling reports metrics for query phases and individual operators. Explain mode and output format are separate options.

### PPL query execution

(3.6.0) Set `fetch_size` to page PPL results and use `POST /_tasks/<task_id>/_cancel` to cancel an in-flight query. PPL accepts trailing or empty pipes, supports CloudWatch-style substring matching, and can highlight search results.

### PPL source filtering and subsearch limits

(3.4.0) A dynamic `source` clause can use metadata-only filters. Limits are configurable for subsearches and joins, and setting `subsearch.maxout` to zero or a negative number makes the subsearch result limit unlimited.

### PPL time bounds

(3.1.0-update-2) PPL conditions support the `earliest` and `latest` time bounds.

### PPL types and arithmetic

(3.8.0-update-2) PPL treats `constant_keyword` fields as strings and widens narrow integer operands before arithmetic. Arithmetic that overflows `BIGINT` now returns an error, and the maximum expression depth is configurable.

### PPL value and aggregation behavior

(3.6.0) Struct results are returned as maps, and `JSON_EXTRACT` returns null for missing or null paths. `LAST`, `FIRST`, and `TAKE` accept text fields and scripted inputs.

### PPL with Calcite

(3.0.0) Calcite is enabled by default for PPL and can be configured through `/_plugins/_query/settings`. The new `join`, `lookup`, and subsearch features require Calcite, including `IN`, `EXISTS`, relation, and scalar subqueries.

### SQL and PPL result changes

(3.7.0) `NOT IN` and `NOT LIKE` exclude rows with null or missing values, and `COALESCE(NULL, 1)` returns an integer. PPL searches across wildcard index patterns retain matches when the same field is mapped as `text` and `keyword` in different indexes.

### Unified query APIs and PPL tooling

(3.6.0) The unified query APIs add parsing and profiling, and the unified planner supports native Calcite planning for SQL. The SQL plugin also exposes a grammar-bundle generation API for PPL tooling.

### Unified query interfaces

(3.5.0-update-2) The SQL plugin adds unified APIs for transpiling and compiling queries and for discovering functions.

## PPL commands, expressions, and query composition

### Calcite casts and expressions

(3.2.0-update-2) Calcite supports casting to IP and converting a date literal to a timestamp. It also supports function argument coercion and full expressions in SQL `WHERE` clauses.

For example, `source=logs | eval client_addr=cast(client_ip as ip)` casts a string IP address in PPL.

### Calcite-backed PPL commands

(3.1.0) Calcite adds support for `flatten`, `expand`, `trendline`, `appendcol`, `grok`, `top`, `rare`, `fillnull`, `describe`, and `eventstats`. For example, `source=logs | expand tags` expands an array-valued `tags` field into rows.

### Calcite-backed PPL expressions

(3.1.0) Calcite supports decimal literals, lambda expressions and array functions, nested JSON functions, cryptographic hash functions, `distinct_count_approx`, `coalesce`, `isempty`, `isblank`, `ispresent`, `geoip`, and `cidrmatch`.

### Cross-cluster PPL

(ersion-history) Starting in 2.8.0, PPL queries can read indexes on remote clusters.

### PPL case-sensitive matching

(3.4.0) `like(string, pattern, case_sensitive)` accepts an optional Boolean third argument. For example, `source=logs | where like(level, 'ERR%', true)` performs a case-sensitive match.

### PPL chart and running statistics

(3.4.0) Calcite PPL supports `chart` for chart-oriented aggregations and `streamstats` for running statistics, as in `source=logs | streamstats count() by host`. Control inclusion of null group keys with `bucket_nullable` in `streamstats` and `eventstats`, and with `usenull` in `top` and `rare`.

### PPL conversions and multivalue operations

(3.5.0) Use `split()` to produce a multivalue field and `tonumber()` to convert text to a number. Use `mvzip()` to pair values by position, `mvfind()` to locate a matching value, and `mvmap()` to transform each value.

```text
source=logs | eval tags=split(tag_list, ','), code=tonumber(status)
```

### PPL dynamic path fields

(3.5.0) `spath` supports dynamic fields, including in pipelines using `appendcol`, `appendpipe`, or `multisearch`.

### PPL expression types

(3.4.0) Division in `eval` preserves fractional results, and `tostring()` converts values to strings. `geoip()` accepts IP-typed input, and `case()` requires Boolean conditions.

### PPL extraction and nested fields

(3.4.0) `rex`, `spath`, and `parse` support automatic conversion of extracted values. `spath` accepts escaped field names, and nested struct fields can be accessed after a `fields` command.

### PPL graph traversal

(3.6.0) Use `graphlookup` for recursive traversal in either direction. A literal value can serve as the starting point.

### PPL iteration

(3.8.0-update-2) Use `foreach` to apply an expression across a field list, a multivalue field, or a JSON array.

### PPL join and lookup behavior

(3.5.0) When `plugins.ppl.syntax.legacy.preferred=false`, `join` defaults to `max=1`, limiting each left row to one match. `lookup` accepts `OUTPUT` as an alias for `REPLACE`.

### PPL joins

(3.8.0-update-2) For a join on a field of the same name on both sides, use the shorthand `join on host` in place of an explicit field equality condition.

### PPL JSON auto-extraction

(3.6.0) Omit `path` from `spath` to extract JSON fields automatically, as in `source=logs | spath input=message`.

### PPL JSON expressions

(3.0.0) Use `json(x)` or `cast(x as json)` in a PPL expression. For example, `source=logs | eval parsed=cast(payload as json)` parses a JSON payload from the `payload` field.

### PPL multivalue and formatting commands

(3.6.0) Use `mvexpand` to emit one row per value, as in `source=logs | mvexpand tags`, and `nomv` to turn multivalue fields into single values. Use `convert` for field conversions and `fieldformat` to format displayed field values.

### PPL multivalue expressions

(3.4.0) Use `mvdedup()` to remove duplicate values, `mvindex()` to select by position, and `mvappend()` to combine values. For example, `source=logs | eval unique_tags=mvdedup(tags), first_tag=mvindex(tags, 0)` returns distinct tags and the first original tag.

### PPL period comparisons

(3.8.0-update-2) Append `timewrap` after `timechart` to compare equivalent time buckets across periods.

### PPL pivots

(3.8.0-update-2) The experimental `xyseries` command pivots grouped rows into a wide table.

### PPL query composition and time buckets

(3.3.0) `append` combines results from multiple queries, and `join` accepts field lists and options. Calcite supports `timechart`, and date or time `span` aggregations omit the null bucket.

```text
source=logs | timechart span=5m count()
```

### PPL query syntax

(3.7.0) PPL `union` coerces types and retains duplicates with `UNION ALL` semantics. PPL also accepts `IS NULL` and `IS NOT NULL`, and both `head` and `top` take `limit=N`, as in `source=logs | where host IS NOT NULL | head limit=10`.

### PPL replacement

(3.4.0) The `replace` command supports wildcard replacements. In `eval`, use `replace()` or its alias `regexp_replace()` for regular expression substitutions, as in `source=logs | eval masked=regexp_replace(message, '[0-9]+', 'X')`.

### PPL row generation

(3.8.0-update-2) Run `makeresults` to generate in-memory rows without scanning an index.

### PPL row transformations

(3.5.0) Use `mvcombine` to combine field values across otherwise identical rows and `transpose` to turn rows into columns. Use `addtotals` for row totals and `addcoltotals` for a summary row of column totals.

```text
source=logs | fields bytes_in, bytes_out | addtotals
```

### PPL search branches

(3.4.0) Use `multisearch` to combine independent searches. Use `appendpipe` to run a subpipeline on the current rows and append its output, for example `source=logs | stats count() by host | appendpipe [ stats count() ]`.

### PPL statistics and expressions

(3.3.0) `stats` supports `values()`, `list()`, `first()`, and `last()`, and `eventstats` supports `distinct_count()` (`dc()`), `earliest()`, and `latest()`. PPL adds `mvjoin`, `regex_match`, and `strftime`, and `max` and `min` accept non-numeric fields.

### PPL text and field commands

(3.3.0) Use `regex` to filter rows by a regular expression, `rex` to extract fields or apply `mode=sed`, and `spath` to extract structured data. `rex` accepts `offset_field`, and `rename` accepts wildcards.

```text
source=logs | rex field=message "status=(?<status>[0-9]+)"
```

### PPL time conversion

(3.7.0) The `convert` command accepts a `timeformat` parameter and the `ctime`, `mktime`, `mstime`, and `dur2sec` functions.

### PPL timechart inputs and rates

(3.4.0) Use `timefield` to select the timestamp field in `timechart`, and use `per_second`, `per_minute`, `per_hour`, or `per_day` for rate aggregations. Spans support milliseconds and decimal literals, and a span can refer to the implicit `@timestamp` field.

## SQL compatibility and query interfaces

### Query Workbench exports

(3.0.0-update-2) Query Workbench removes the Download JSON action. Use the query API when a workflow needs the raw JSON response.

### Spark Bloom filter skipping indexes

(ersion-history) Starting in 2.13.0, Spark data sources support Bloom filter skipping indexes to prune data during queries.

### SQL cursor authorization

(3.7.0-update-2) Under fine-grained access control, continuing a SQL cursor is scoped to the indexes of the original query.

### SQL date and time constructors

(ersion-history) The SQL plugin adds the `makedate` and `maketime` date and time functions in 2.3.0.

### SQL queries across multiple indexes

(3.7.0-update-2) Enclose the comma-separated index list in backticks.

```sql
SELECT * FROM `logs-a,logs-b`
```

### SQL removals, deprecations, pagination, and Spark connectivity

(3.0.0) SparkSQL support and the legacy Open Distro SQL settings and endpoints are removed. SQL scroll API usage is deprecated.

(breaking-changes) OpenSearch 3.0 removes SQL `DELETE` support, the `plugins.sql.delete.enabled` setting, and the OpenSearch Query DSL response format.

(breaking-changes) In 3.0, SQL pagination defaults to Point in Time, and `plugins.sql.pagination.api` is removed.

(breaking-changes) The legacy Spark Connector module is deprecated in 3.0. Use `async-query-core` for Spark connectivity.

### SQL schema and result behavior

(3.1.0) SQL supports `match_only_text` fields and merges object fields during index schema discovery. `query.size_limit` caps the final result only, and `UNIX_TIMESTAMP` returns a double with fractional precision.

### SQL vector search

(3.7.0) Use the `vectorSearch()` table function for SQL vector search with k-NN pushdown and filtering modes.

### Unified SQL query coverage

(3.7.0) The unified SQL path supports derived tables, window functions, `LIMIT` and `OFFSET`, `IN` and `EXISTS` subqueries, and inner, left, right, and cross joins. It rejects non-query statements such as DML and DDL.

## Analytics engine

### Analytics engine query execution

(3.7.0-update-2) The analytics engine supports distributed joins and aggregations, asynchronous PPL execution, and index-level authorization. Use `/_analytics/ppl/_explain` to see stage-level profiling for a PPL query.

### Analytics memory controls

(3.7.0-update-2) The coordinator's per-query Arrow buffer limit is configurable, and the DataFusion memory pool limit can change at runtime.

### PPL on the analytics engine

(3.7.0-update-2) The analytics route supports `append`, `dedup`, `eventstats`, `streamstats`, `top`, `rare`, regex `parse`, extraction and substitution with `rex`, and auto-extraction with `spath`. It also supports relevance functions such as `match_phrase`, `multi_match`, and `query_string`, plus `take`, `first`, `last`, `list`, and `values` aggregations.

### Scalar functions on the analytics PPL route

(github-releases) The 3.7.0 analytics route adds PPL conditional functions such as `coalesce`, `isempty`, `isblank`, `case`, `if`, and `ifnull`, plus conversions such as `num`, `memk`, and `dur2sec`. It also supports `strftime`, `date_format`, and `maketime`, hashes such as `md5` and `sha2`, and bucket functions `span_bucket`, `width_bucket`, `minspan_bucket`, and `range_bucket`.

### SQL and analytics request errors

(3.8.0-update-2) Unsupported SQL features and unsupported output formats on the analytics-engine route return HTTP 4xx responses.

## gRPC, HTTP, and Arrow Flight transports

### Arrow Flight caller TLS sessions

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, Arrow Flight server channels expose the caller's TLS session to server-side integrations.

### Arrow Flight during mixed-version operation

(2026-09-opensearch-project-opensearch-release-notes) In a mixed-version cluster, stream connections skip nodes that lack a stream address.

### Arrow Flight memory defaults

(2026-09-opensearch-project-opensearch-release-notes) `arrow.flight.channel.outbound_buffer_threshold` defaults to 512 KB, down from 64 MB. Arrow native memory pools stay bounded when `node.native_memory.limit` is unknown.

### Compressed HTTP request bodies

(3.8.0-update-2) The `reactor-netty4` transport accepts gzip- and deflate-compressed request bodies. Send the corresponding `Content-Encoding` header with the compressed body.

### Cross-cluster streaming

(3.8.0-update-2) The remote cluster client supports cross-cluster streaming over Arrow Flight.

### Experimental Arrow Flight streaming

(3.3.0) The opt-in Arrow Flight transport exposes `StreamTransportService` for node-to-node streaming. Experimental streaming aggregations send partial results per Lucene segment to coordinators for reduction.

### Experimental HTTP/3

(3.5.0) Server-side HTTP/3 support is available as an opt-in feature and is disabled by default.

### gRPC authentication

(3.6.0) The Security plugin supports Basic authentication on the gRPC transport.

### gRPC availability and bulk ingestion

(3.0.0) OpenSearch supports protobuf requests over gRPC and concurrent requests on a single connection. The transport is disabled by default.

(3.2.0-update-2) Bulk document ingestion over gRPC is generally available. The transport also supports k-NN queries and encryption in transit.

(version-history) OpenSearch 3.2.0 promotes the gRPC APIs to general availability.

### gRPC bulk indexing outside the source

(3.8.0-update-2) Use `extra_field_values` in gRPC bulk requests to index values outside `_source`. `ExtraFieldValue` supports `double`, `int`, and `long` values.

### gRPC plugin extensions

(3.4.0-update-2) Plugins can register gRPC interceptors with explicit ordering and supply services through the `BindableServices` extension point in `transport-grpc-spi`.

### gRPC point-in-time operations

(3.8.0-update-2) gRPC clients can create and delete point-in-time (PIT) contexts.

### gRPC protobuf versions

(github-releases) The gRPC transport in OpenSearch 3.4.0 uses `opensearch-protobufs` 0.24.0. OpenSearch 3.5.0 updates it to 1.0.0. Use the corresponding schema when generating client bindings for either release.

### gRPC query coverage

(3.3.0) gRPC search adds term-level, full-text, geographic, boolean, script, and nested queries. Python clients can install the `opensearch-protobufs` package from PyPI.

### gRPC search and authentication

(3.5.0) gRPC supports hybrid queries and circuit breaker protection. The Security plugin supports JWT authentication over gRPC and treats JWT metadata header names case-insensitively.

### gRPC search and bulk formats

(3.4.0) Search requests add `ConstantScoreQuery`, `FuzzyQuery`, `MatchBoolPrefixQuery`, `MatchPhrasePrefixQuery`, `PrefixQuery`, and `MatchQuery`. Bulk requests accept CBOR, Smile, and YAML document payloads.

### gRPC search and error handling

(3.4.0-update-2) Search requests support highlighting, sorting, and `FunctionScoreQuery`, and bulk requests support `error_trace`. The transport returns full error details and rejects unsupported request fields.

### gRPC search requests

(3.7.0-update-2) gRPC search supports min, max, and terms aggregations, and accepts an array of per-index boosts in `indices_boost_2`.

### HTTP client fallback on platforms without AWS CRT

(github-releases) OpenSearch 3.6.0 uses the Netty HTTP client as a fallback when the AWS CRT HTTP client is unavailable on the target platform.

### HTTP clients

(3.8.0-update-2) The JDK `HttpClient` supports client-side HTTP/3. OpenSearch deprecates its `RestClient` in favor of its internal HTTP client.

### HTTP/3 advertisement

(3.5.0-update-2) The server can advertise HTTP/3 availability to clients using the `Alt-Svc` response header.

### Streaming REST response headers

(3.5.0-update-2) The Reactor Netty 4 streaming transport propagates `X-Opaque-Id` and other response headers on streaming responses.

### Streaming transport certificate reload

(3.6.0-update-2) TLS certificate hot reload applies to the Arrow Flight and stream transports.

### Unsigned long values over gRPC

(3.5.0-update-2) The gRPC transport supports `BigInteger` for `unsigned_long` fields, including values above the signed 64-bit range.

### Zstandard HTTP request encoding

(2026-10-opensearch-project-opensearch-release-notes) Netty4 and NIO treat `Content-Encoding: zstd` as an unsupported request encoding. Use a supported encoding or send the body uncompressed.
