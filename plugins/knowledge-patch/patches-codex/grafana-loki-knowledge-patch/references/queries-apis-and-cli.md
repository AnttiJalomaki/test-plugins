# Queries, APIs, and Command-Line Tools

## LogQL label parsing and range evaluation

### LogQL structured metadata precedence (3.7.0)

When a parser produces a label with the same name as structured metadata, the original name still resolves to the structured metadata value. This query matches an entry with structured metadata `status=ready` even if its logfmt line contains `status=failed`. [Label precedence](https://github.com/grafana/loki/issues/19991)

```logql
{app="worker"} | logfmt | status="ready"
```

### Byte comparisons and detected byte values

(3.4.0) Byte-valued label filters can compare a parsed field with zero.

```logql
{app="web"} | logfmt | size = 0B
```

(3.4.0-update-2) Detected-field values that represent byte quantities are returned in a format that can be used in LogQL byte comparisons.

### LogQL range offsets (3.5.0)

`first_over_time`, `last_over_time`, and `quantile_over_time` now account for the range's `offset` when evaluating results.

### LogQL result retention (2026-10-grafana-loki-release-notes)

Loki 3.7.9 fixes a LogQL query issue that could drop matching log entries while the stream’s result buffer still had room. [Log entry retention fix](https://github.com/grafana/loki/issues/24703)

## v2 query engine

### Min and max in the v2 query engine (3.7.0-update-2)

The v2 engine supports `min` and `max` aggregations and the `min_over_time` and `max_over_time` range functions. [Engine support](https://github.com/grafana/loki/issues/19841)

### Regular expression parsing in the v2 query engine (3.7.0-update-2)

Use the LogQL `regexp` parser with named captures to extract labels from log lines in v2 log queries. [Regexp parser support](https://github.com/grafana/loki/issues/20286)

```logql
{app="web"} | regexp "status=(?P<status>[0-9]+)"
```

### Strict parsing and empty values in v2 logfmt (3.7.0-update-2)

The v2 engine supports `logfmt --strict` to stop parsing a line at the first malformed pair and `--keep-empty` to retain keys with empty values. The flags can be combined. [Logfmt modes](https://github.com/grafana/loki/issues/19668) · [Empty values](https://github.com/grafana/loki/issues/19717)

```logql
{app="web"} | logfmt --strict --keep-empty
```

### Categorized labels in v2 responses (3.7.0-update-2)

The v2 engine honors the `categorizeLabels` response-encoding flag. Clients requesting categorized labels can distinguish stream labels, structured metadata, and parsed labels. [Response encoding](https://github.com/grafana/loki/issues/20098)

## Labels, patterns, and Logs Drilldown

### Label discovery (3.6.0)

The `/series` and `/labels` endpoints hide the internal `__aggregated_metric__` label. Detected labels can include boolean and numeric values. [Aggregate marker](https://github.com/grafana/loki/issues/14677) · [Detected values](https://github.com/grafana/loki/issues/16997)

### Label-value queries with an HTTP path prefix (3.5.0)

Label-value queries work when Loki is served under a prefix configured with `server.http_path_prefix`.

### Sketches in merged query-range label results (3.7.6)

Loki preserves sketch data when merging label results for a query range. [Release notes](https://github.com/grafana/loki/releases/tag/v3.7.6)

### Multi-tenant Patterns API (3.7.0)

The Patterns API supports queries across multiple tenants. [Patterns tenant support](https://github.com/grafana/loki/issues/19809)

### Logs Drilldown responses, configuration, and series limits

(3.6.0) Metric queries from Logs Drilldown can return partial results. A separate endpoint exposes Drilldown configuration. [Partial query results](https://github.com/grafana/loki/issues/18286) · [Configuration endpoint](https://github.com/grafana/loki/pull/19028)

(2026-11-grafana-loki-release-notes) In Loki 3.7.10, LogQL skips every new series it encounters after a Logs Drilldown query reaches its series limit. [Series limit handling](https://github.com/grafana/loki/issues/26433)

## API bounds and tenant scope

### Request-specific query limits (3.7.0)

Loki accepts limits supplied with a query request even when its baseline limits are uninitialized. [Request limit handling](https://github.com/grafana/loki/issues/19891)

### Query interval errors (3.7.0)

When a request exceeds the query interval limit, Loki returns HTTP `400 Bad Request`. [Interval-limit response](https://github.com/grafana/loki/issues/19895)

### Request body limits (2026-10-grafana-loki-release-notes)

Loki 3.7.9 enforces request body size limits on the ruler’s `CreateRuleGroup` API and the `LogQLAnalyzer` API. [Request body limits](https://github.com/grafana/loki/issues/24838)

### HTTP timestamp bounds (2026-11-grafana-loki-release-notes)

Loki 3.6.23 and 3.7.11 reject HTTP timestamps outside the inclusive range from `1970-01-01T00:00:00Z` through `2262-04-11T23:47:16.854775807Z`, the maximum signed 64-bit Unix timestamp in nanoseconds. [3.6.23](https://github.com/grafana/loki/issues/26759) · [3.7.11](https://github.com/grafana/loki/issues/26760)

### Ruler tenant scope (3.6.0)

The ruler returns HTTP `400 Bad Request` for requests with multiple tenant IDs. [Ruler response](https://github.com/grafana/loki/issues/17850)

## Scheduler capacity and request failures

### Scheduler capacity and query bounds

(3.7.0) The query engine scheduler accounts for total compute capacity. Worker threads form a single pool shared across scheduler connections. [Capacity accounting](https://github.com/grafana/loki/issues/19876) · [Shared worker pool](https://github.com/grafana/loki/issues/20229)

(3.7.0) The querier bounds scheduler work to the requested start and end timestamps. [Scheduler time bounds](https://github.com/grafana/loki/issues/20086)

### Query frontend encoding failures (2026-11-grafana-loki-release-notes)

In Loki 3.6.23 and 3.7.11, the query frontend fails requests it cannot encode and keeps the scheduler stream open for other requests. [3.6.23](https://github.com/grafana/loki/issues/26769) · [3.7.11](https://github.com/grafana/loki/issues/26770)

### Query worker reconnection after cancellation (2026-11-grafana-loki-release-notes)

In Loki 3.7.11, the querier reconnects query workers without backoff after a query is canceled. [Worker reconnection](https://github.com/grafana/loki/issues/26667)

## Command-line tools

### Logcli proxy settings and request headers

(3.4.0) Logcli can opt in to reading the proxy settings from the environment, including `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`.

(3.7.0) Logcli accepts custom HTTP request headers, which lets it query endpoints that require extra headers. [Logcli headers](https://github.com/grafana/loki/issues/20231)

### Common labels in Logcli (3.4.0-update-2)

Logcli can include labels shared by all returned streams in its query output.

### Logcli diagnostic logging (3.6.0)

Use Logcli's `--log.level` flag to control diagnostic verbosity. [Log level flag](https://github.com/grafana/loki/issues/19136)

### Loki health command (3.7.0)

Use `loki health` to check health from the Loki CLI. [Health command](https://github.com/grafana/loki/issues/20313)

### Lokitool namespace filtering (3.7.0)

Lokitool accepts regular expressions for matching rule namespaces. [Namespace filtering](https://github.com/grafana/loki/issues/20209)

### Tenant output in data object inspection (3.6.0-update-2)

The `dump` and `stats` subcommands of `dataobj-inspect` print tenant information alongside the object data. [Tenant output](https://github.com/grafana/loki/pull/19033)

## Query comparison and inspection

### Query-tee backend racing and splitting

(3.7.0-update-2) Query-tee can race backend requests. Its race tolerance affects backend response selection. [Backend racing](https://github.com/grafana/loki/issues/20156) · [Race tolerance](https://github.com/grafana/loki/issues/20228)

(3.7.0-update-2) Query-tee can split a query into smaller requests before sending them to its backends. [Query splitting](https://github.com/grafana/loki/issues/20039)

### Query-tee sampling and response headers

(3.7.0-update-2) Query-tee duplicates only sampled queries for comparison. Queries outside the sample pass through without being duplicated. [Sampling behavior](https://github.com/grafana/loki/issues/20306)

(3.7.0-update-2) Query-tee forwards backend response headers to the client. [Header forwarding](https://github.com/grafana/loki/issues/20036)

### Goldfish query inspection (3.6.0-update-2)

Use the Goldfish UI to inspect query samples collected by Querytee. It shows the user, query engine, and trace ID, and the samples record whether the query came from Logs Drilldown. [Querytee integration](https://github.com/grafana/loki/issues/17959) · [Goldfish UI](https://github.com/grafana/loki/issues/17983) · [User and engine](https://github.com/grafana/loki/pull/18801) · [Trace IDs](https://github.com/grafana/loki/issues/18726) · [Drilldown flag](https://github.com/grafana/loki/pull/19242)

### Goldfish stored results, statistics, and tolerance

(3.7.0-update-2) Goldfish exposes endpoints to retrieve stored query results and comparison statistics. The comparison status is stored in the database. [Stored results](https://github.com/grafana/loki/issues/19640) · [Comparison statistics](https://github.com/grafana/loki/issues/19698)

(3.7.0-update-2) Goldfish checks differences between Query-tee results against a tolerance when classifying mismatches. [Comparison tolerance](https://github.com/grafana/loki/issues/20004)

### RDS settings for the Goldfish UI (3.7.0-update-2)

The Goldfish UI exposes configuration arguments for an RDS database. [RDS arguments](https://github.com/grafana/loki/issues/19724)
