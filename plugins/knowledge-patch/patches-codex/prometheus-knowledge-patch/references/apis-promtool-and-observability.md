# APIs, Promtool, and Observability

## HTTP query, configuration, and status APIs

### Query result series limit

Set `limit` on `/api/v1/query` or `/api/v1/query_range` to cap the number of returned series. (3.2.0)

```http
GET /api/v1/query?query=up&limit=10
```

### UTF-8 label names in the label-values API

Starting in 3.0.1, the label-values endpoint accepts UTF-8 label names in its URL path. (3.0.0)

### Rules API pagination token

Read the next-page token from `groupNextToken` in the list-rules response. Update clients that look for the old literal JSON key `groupNextToken:omitempty`. (3.1.0)

### Server identity and time in the status API

The status API reports the server node and its current time. (3.2.0)

### Loaded TSDB block metadata

Use `GET /api/v1/status/tsdb/blocks` to inspect metadata for the blocks the TSDB currently has loaded. (3.6.0)

### Feature discovery API

Call `GET /api/v1/features` to discover which features a Prometheus server supports. (3.9.0)

### TSDB statistics limit

When setting `limit` on `GET /api/v1/status/tsdb`, use a value no higher than `10000`. The cap applies to the cardinality statistics returned by that endpoint. (3.9.0)

### Self-metrics status API

Call `GET /api/v1/status/self_metrics` to retrieve the server’s own current metrics as JSON. (3.12.0)

### HTTP API OpenAPI specification

Fetch `GET /api/v1/openapi.yaml` for the HTTP API's OpenAPI 3.2 specification. (3.10.0)

### Duration expressions in the AST API

The `/parse_ast` response includes duration expressions, allowing API clients to inspect calculated selector ranges. (3.12.0)

### Empty relabel values in the configuration API

`/api/v1/status/config` preserves explicit `separator: ""` and `replacement: ""` entries in the reported relabeling configuration. (3.13.2-3.14.0)

### Readiness response header

The `/-/ready` endpoint includes `X-Prometheus-Stopping` in the `NotReady` state. (3.10.0)

### Caching HTTP API responses by origin

HTTP API responses include `Vary: Origin`, allowing shared caches to keep responses for different request origins separate. (3.5.0)

### Per-query start timestamp processing

Send the `X-Prometheus-Use-Start-Timestamps` HTTP header to override PromQL start timestamp processing for an individual API query. (2026-11-prometheus-prometheus-release-notes)

## Search API and result limits

### Experimental search and request limits

The HTTP API adds experimental endpoints for searching metric names, label names, and label values. (3.13.0)

Enable `--enable-feature=search-api` for fuzzy matching and filtering. The `--web.search.max-limit` cap defaults to `10000`, rejects larger explicit `limit` values with HTTP 400, and clamps the default response limit of `100` to the cap. A cap of `0` removes the limit on explicit requests. (feature-flags)

The experimental search endpoints clamp `batch_size` to `1000`. (2026-11-prometheus-prometheus-release-notes)

### Search across remote-read storage

Search responses warn when a participating remote-read backend lacks search support, so results can omit series from that backend. (2026-11-prometheus-prometheus-release-notes)

### Search label-value limits

With `limit` set, `/api/v1/search/label_values` returns the lexically smallest matching label values. (2026-11-prometheus-prometheus-release-notes)

## Query statistics and monitoring

### Query statistics parameter values

Use `stats=true` or `stats=all` on `/api/v1/query` and `/api/v1/query_range`. Other values still enable basic statistics with a deprecation warning in 3.14.0 and will be rejected in the next major release. (3.13.2-3.14.0)

### Query storage sample counts

Query statistics now report `samplesRead` for samples read from storage, and the engine exports `prometheus_engine_query_samples_read_total`. Request `stats=all` with `--enable-feature=promql-per-step-stats` to get `samplesReadPerStep`. `totalQueryableSamples` can count a reused sample in multiple range-vector windows. (3.13.0)

### Per-step sample counts

For a range-vector function evaluated over multiple steps, `totalQueryableSamplesPerStep` counts the full window at each step, the same basis used by `prometheus_engine_query_samples_total`. `samplesReadPerStep` counts the full first window and then only points absent from the previous step's window. (feature-flags)

### Sample accounting in range queries

When `end` falls between steps, subqueries stop at the parent query’s last evaluation step, correcting `peakSamples` and accounting against `query.max-samples`. Functions such as `predict_linear()` over a range vector pinned with `@` now count `totalQueryableSamples` correctly after the first step. (3.13.0)

### Subqueries in query statistics

`TotalSamples` and `TotalSamplesPerStep` now include samples evaluated by subqueries and exclude the materialized subquery output. For range queries, `SamplesRead` also includes reads from subqueries pinned with `@`. (2026-11-prometheus-prometheus-release-notes)

### Rule evaluation duration sum

The rule-group metric with suffix `rule_group_last_rule_duration_sum_seconds` reports the sum of individual rule evaluation times during the group's last evaluation. (3.1.0)

### Go mutex wait metric

Prometheus exposes `go_sync_mutex_wait_total_seconds_total` to track cumulative Go mutex wait time in seconds. (3.1.0)

### Self-monitoring histograms

PromQL, rule evaluation, service discovery, and scraping expose native histograms alongside their existing summaries. For notification latency, use the new histogram `prometheus_notifications_latency_histogram_seconds`. (3.9.0)

### Cluster label in the Prometheus mixin

Set `clusterLabel` in the mixin configuration when cluster identity uses a different label name. (3.3.0)

```jsonnet
local mixin = import 'mixin.libsonnet';
mixin + { _config+:: { clusterLabel: 'k8s_cluster' } }
```

### Stable remote-write dashboard UID

The Prometheus mixin assigns a fixed UID to its remote-write dashboard, so dashboard links can use the same UID across imports. (3.8.0-update-2)

### Query log trace correlation

With tracing enabled, the query log includes `traceID` alongside `spanID` for correlation with distributed traces. (3.11.0)

### Wall-time profiling

Request `GET /debug/pprof/fgprof` to collect an on-demand wall-time profile, which includes time spent waiting. (3.10.0)

The `fgprof` endpoint accepts one profile at a time. Wait for the active collection to finish before requesting another. (3.12.0)

## Promtool checks and rule tests

### Scrape interval lint

Use `too-long-scrape-interval` to have `promtool` flag overly long scrape intervals when checking a configuration. (3.2.0)

```sh
promtool check config --lint=too-long-scrape-interval prometheus.yml
```

### Unknown fields in rule files

Use `--ignore-unknown-fields` when checking rule files that contain extra fields. (3.2.0)

```sh
promtool check rules --ignore-unknown-fields rules.yml
```

### Configuration checks with lint disabled

Upgrade to 3.7.3 if `promtool check config --lint=none prometheus.yml` fails because linting is disabled. (3.7.0)

### Fuzzy rule-test comparisons

Set `fuzzy_compare: true` at the top level of a `promtool test rules` YAML file to tolerate differences in the last bit of the floating-point mantissa. (3.5.0)

### Feature flags in rule checks and tests

Enable the relevant PromQL features in `promtool` when testing rules that use gated syntax. (3.4.0)

Promtool supports `promql-duration-expr` and `promql-extended-range-selectors`. Enable the corresponding feature in promtool when checking rules that use calculated durations or `anchored` and `smoothed` selectors. (3.10.0)

Pass `--enable-feature=promql-binop-fill-modifiers` to `promtool check rules` to validate rules using `fill()`, `fill_left()`, or `fill_right()`. (3.13.2-3.14.0)

`promtool test rules` now honors `--enable-feature` during rule evaluation. (2026-11-prometheus-prometheus-release-notes)

### Rule test start timestamps

Set `start_timestamp` in a `promtool test rules` test to control when it starts. This lets you test rules that depend on the date or time of day. (3.9.0)

### Per-sample start timestamps in PromQL tests

Use `@st` in `promqltest` `load` blocks to attach start timestamps to individual samples. (3.12.0)

### Rule-test and promtool debug output

Promtool can emit debug output when running `promtool test rules`, helping diagnose failing rule expectations. (3.0.0)

Promtool sends debug output to stderr. Scripts can parse command output from stdout and capture diagnostics separately. (3.11.0)

### Versioned promtool installation

`promtool` can now be installed with a version-suffixed `go install` command. (2026-11-prometheus-prometheus-release-notes)

## Promtool HTTP requests and metric transport

### Relative paths in promtool HTTP configuration

Promtool resolves relative paths inside the file passed to `--http.config.file` from that file’s directory. With `--http.config.file=config/http.yml`, a CA path of `ca.pem` resolves to `config/ca.pem`. (3.13.0)

### HTTP headers for promtool instant queries

Use `--header` with `promtool query instant` to send custom HTTP headers, using the same flag as `promtool query range`. (3.12.0)

### Remote Write 2.0 in promtool

Select the Remote Write 2.0 protobuf message when pushing metrics with `promtool`. (3.8.0)

```sh
promtool push metrics --protobuf_message=io.prometheus.write.v2.Request http://localhost:9090/api/v1/write metrics.prom
```

### Custom remote-write paths in promtool

Set `--remote-write.path` on `promtool push metrics` when the receiver uses a custom endpoint path. (3.13.2-3.14.0)

```sh
promtool push metrics --remote-write.path=/custom/write http://localhost:9090 metrics.prom
```

## Promtool blocks and dumps

### Piped OpenMetrics block creation

`promtool tsdb create-blocks-from openmetrics` can read from a pipe, allowing a producer to stream input directly into block creation. (3.3.0)

```sh
cat metrics.openmetrics | promtool tsdb create-blocks-from openmetrics /dev/stdin ./data
```

### Series labels in promtool dumps

Use the `seriesjson` format to export series label sets as JSON without sample values. (3.9.0)

```sh
promtool tsdb dump --format=seriesjson ./data
```

### Native histograms in TSDB dumps

`promtool tsdb dump` now includes native histogram samples. (2026-09-prometheus-prometheus-release-notes)

### Promtool block durations

Pass `--allow-incompatible-block-duration` with `--max-block-duration` to generate blocks using a duration outside Prometheus's default set. (2026-11-prometheus-prometheus-release-notes)

## Query editor and graph controls

### Legacy UI for exemplars and heatmaps

The default UI adds a query tree and an Explain tab. In 3.0.0, use `--enable-feature=old-ui` to view exemplars or heatmaps in the legacy UI. (3.0.0)

### Query statistics in the Table tab

Hover over the Table tab to see query statistics. (3.5.0-update-2)

### Query annotations in the Graph view

The Graph view displays query warnings and informational messages alongside the results. (3.5.0-update-2)

### Query diagnostic display

Use **Query page settings** to hide informational messages and warnings for queries in the UI. (3.6.0)

### Range modifiers in the query UI

The PromQL editor supports `anchored` and `smoothed`. The Explain tab shows these modifiers when you inspect a query that uses them. (3.8.0-update-2)

### Duplicate a query panel

Use the query panel’s dropdown menu to duplicate the panel. Edit the copy to compare a variation of the query alongside the original. (3.9.0-update-2)

### Start the graph’s Y axis at zero

Enable the graph option that starts the Y axis at zero to display values against a zero baseline. (3.9.0-update-2)

### OpenMetrics counter metadata in autocomplete

PromQL autocomplete shows the metric type and `HELP` text for OpenMetrics counter samples whose names end in `_total`. (3.9.0-update-2)

### Autocomplete for first-sample functions

The Prometheus query editor now suggests the experimental `first_over_time()` and `ts_of_first_over_time()` functions. (3.11.0-update-2)

### Escaped label values in autocomplete

The PromQL editor escapes label values inserted by autocomplete, so values containing quotes or backslashes can be used in label matchers. (3.12.0-update-2)

### Metric family metadata in the UI

The UI accounts for the `_count`, `_sum`, and `_bucket` suffixes when looking up metric metadata for histogram and summary series. (3.6.0-update-2)

## Rules, alerts, targets, and storage pages

### Alertmanager discovery navigation

Find the Alertmanager discovery page under **Server status** in the new UI. (3.0.0)

### Rules page pagination

The Rules page paginates rule groups. Scroll within a group to load more rules from that group. (3.1.0)

### Persistent empty-rule filtering

The Prometheus UI keeps the **Hide empty rules** setting across page reloads. (3.2.0-update-2)

### Rules page filtering

Use the filter on `/rules` to narrow the list of displayed rules. (3.5.0-update-2)

### Collapsed alert annotations

The `/alerts` page starts with alert annotations collapsed. Expand them to view the annotation text. (3.10.0)

### Scrape pools for dropped targets

Each entry in `data.droppedTargets` from `/api/v1/targets` now includes a `scrapePool` field. Clients can use it to identify which scrape pool a dropped target came from. (3.3.0)

### Scrape timing on the Targets page

The Targets page shows the scrape interval and scrape timeout for each target. (3.7.0)

### Target relabeling details

Inspect the relabeling steps for an individual target in the service discovery UI to see where its labels changed or why the target was dropped. (3.8.0)

### Effective scrape-pool configuration

The Targets and Service Discovery pages show the effective configuration for each scrape pool. (2026-09-prometheus-prometheus-release-notes)

### Time-series maintenance in the web UI

Open the **Status** menu to access the interface for deleting time series and cleaning tombstones. (3.12.0)

With `--web.enable-admin-api` enabled, the delete-series form appears on the **TSDB Status** page. (3.13.2-3.14.0)

## Range-query diagnostics

### Sorting warnings in range queries

Range queries warn when they use `sort()`, `sort_by_label()`, or `sort_by_label_desc()`. These functions only reorder instant-query results. (3.12.0)
