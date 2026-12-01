# Data sources and observability

## Data source configuration and query transport

### Default alert management for data sources

(11.5.0-update-2)

A toggle controls the default state of the data source setting **Manage alerts via Alerts UI**.

### Data source UID validation

(12.0-upgrade)

Version 12.0 enables `failWrongDSUID` by default, so REST and provisioning reject data source creates and updates with invalid UIDs. Use 1–40 ASCII letters, digits, or hyphens for new UIDs, and check existing UIDs through `/api/datasources` or look for `Invalid datasource uid` in the server logs.

The guide’s audit below also accepts underscores. Set `GRAFANA_TOKEN` to a token with access to the data sources.

```sh
curl -fsS -H "Authorization: Bearer ${GRAFANA_TOKEN}" http://localhost:3000/api/datasources |
  jq '.[] | select(.uid | test("^[A-Za-z0-9_-]{1,40}$") | not) | {id, uid, name, type}'
```

For each affected data source, create a replacement with a valid UID and update references in the dashboard panel picker or dashboard JSON and in alert rule queries and conditions.

### Query request headers

(12.1.0)

Query requests carry the dashboard title and panel title in headers.

### Data source configuration API

(12.2.0)

Support for creating, reading, updating, and deleting data source configuration through the API servers was reverted. Use the existing `/api/datasources` REST API.

### Data source update UID validation

(12.2.0)

Starting in 12.2.10, `PUT /api/datasources/uid/:uid` returns HTTP 400 when the payload UID differs from the URL UID.

### Experimental data source API groups

(12.4.0-update-2)

Experimental data source API group names now use the full plugin ID.

### Data source User-Agent forwarding

(13.1.0)

Enable `forward_user_agent` to preserve the client’s `User-Agent` on forwarded data source requests.

## Dashboard, Graphite, OpenTSDB, and built-in queries

### Graphite alert query resolution

(11.5.0)

Graphite alert queries honor the configured `maxDataPoints` value.

### Dashboard queries in mixed panels

(11.5.0)

A panel using the Mixed data source can include a Dashboard data source query to reuse another panel's results alongside its other queries.

### OpenTSDB compatibility

(11.6.0)

The OpenTSDB data source supports OpenTSDB 2.4.

### Random walk queries

(12.3.0-update-2)

The built-in data source exposes configuration options for random walk queries.

### Chained Dashboard data source panels

(13.1.1)

A panel that reads another panel through the Dashboard data source now receives refreshed results even when the upstream panel also uses the Dashboard data source.

## Loki labels and queries

### Loki label enumeration

(11.5.0)

Loki now defaults to `/labels` with a `query` parameter for scoped label enumeration. A Loki endpoint in front of this data source needs to support that request shape in place of the previous `/series` default.

### Loki label-derived fields

(11.5.0)

A derived field of type `label` can match label names with a regular expression.

### Loki query controls

(11.5.0)

Explore and dashboards use the display sort order to set the Loki query direction. The query builder can keep an operation in the query definition with the operation disabled.

### Loki log details

(11.5.0)

Log Details shows label types. It hides a specific set of internal labels and preserves other labels whose names start with `__`.

### Loki experimental option removals

(12.1.0)

The `lokiQuerySplittingConfig` toggle and experimental predefined operations have been removed.

### Loki step validation

(12.1.0-update-2)

The Loki query editor accepts a template variable in the **Step** field without marking it invalid.

### Loki alert management default

(12.4.0-update-2)

The Loki data source now honors `default_manage_alerts_ui_toggle` for the default state of **Manage alerts via Alerts UI**.

### Loki query step

(13.1.0)

The Loki query editor exposes **Step** for all query types.

## Query editor removals

### Query editor removals

(11.6.0)

The Loki query editor has removed **Resolution**. The Prometheus query editor has removed its query assistant.

## Prometheus queries, authentication, and packaging

### Prometheus info annotations

(11.5.0-update-2)

The Prometheus data source displays info-level annotations returned by queries in the UI.

### Prometheus query defaults

(12.0.0)

`prometheusRunQueriesInParallel` is enabled by default, and the metric picker defaults to the Combobox control.

### Prometheus Azure authentication deprecation

(12.1.0)

The Prometheus data source now shows a deprecation notice for Azure authentication.

### Prometheus incremental queries

(12.2.0)

Incremental querying is skipped if any query in the request uses `$__range`.

### Prometheus type migration check

(12.3.0-update-2)

Use the **Prometheus Type Migration** check in Advisor to identify Prometheus data sources that need type migration.

### Prometheus data source

(13.0.0)

The **Auto** legend mode suppresses labels common to all series. Bundled Prometheus dashboards have been removed.

### Core Prometheus authentication

(13.1.0)

The core Prometheus data source no longer supports Azure authentication or AWS Signature Version 4 (SigV4). Check whether existing data source configurations rely on either authentication mode before upgrading.

### Prometheus package

(13.1.0)

The in-tree `grafana-prometheus` package has been removed. This release uses `@grafana/prometheus` version 13.1.2.

## CloudWatch metrics and logs

### CloudWatch query options

(11.5.0)

Logs Insights supports OpenSearch PPL and SQL, and the data source accepts an empty Logs timeout. The `AWS/AmplifyHosting` namespace is supported for metrics queries.

### CloudWatch annotation queries

(11.6.0-update-2)

CloudWatch annotation queries require dimensions. Set dimensions in the annotation query for it to run.

### CloudWatch log grouping

(12.0.0)

CloudWatch Logs query grouping fields preserve numeric-looking strings as grouping values.

### CloudWatch default region fallback

(12.1.0)

Starting in 12.1.2, CloudWatch queries with an unset region use the data source's default region.

### CloudWatch Logs query options

(12.3.0)

Select **Log Anomalies** as a query type in the CloudWatch Logs editor. The editor also highlights and autocompletes the `diff` command.

### CloudWatch Logs console links

(12.3.0-update-2)

CloudWatch Logs now attaches console links only to selected response fields.

### CloudWatch log group selection

(12.4.0)

For OpenSearch SQL queries in CloudWatch Logs, select log groups in the editor and reference them with `$__logGroups`. CloudWatch Logs also supports log group prefixes and all-log queries and uses `logGroupIdentifiers` only for monitoring accounts.

### CloudWatch Match Exact

(12.4.0)

The CloudWatch data source defaults **Match Exact** to off. Turn it on for queries that require an exact metric dimension match.

### CloudWatch query batching

(12.4.0-update-2)

The `cloudwatchBatchQueries` feature has reached general availability.

### CloudWatch Logs result links

(13.1.0)

CloudWatch Logs query results no longer include data links.

### CloudWatch Logs data source selection

(13.2.0)

The CloudWatch Logs query editor supports querying by data source.

## Azure Monitor, Azure Prometheus, and Cloud Monitoring

### Azure Monitor variable queries

(11.5.0)

Version 11.5.4 adds resource-group filtering for namespaces and supports custom namespaces and custom metrics in template variable queries.

### Azure Monitor user authentication

(11.5.0-update-2)

A feature toggle can control user authentication for the Azure Monitor data source alone.

### Azure Monitor Logs queries

(12.0.0)

Azure Monitor has a Logs query builder with Basic Logs table selection. Select a single resource for a Basic Logs query.

### Azure Prometheus exemplars

(12.0.0)

Azure Prometheus exemplar support is generally available and enabled by default.

### Azure Resource Graph scope

(12.1.0)

Resource Graph queries let you select the query scope.

### Cloud Monitoring service account impersonation

(12.1.0)

The Cloud Monitoring data source supports service account impersonation.

### Azure Monitor Logs aggregate columns

(12.2.0)

Starting in 12.2.3, the Logs query builder includes aggregate columns.

### Azure Monitor resource picker

(12.2.0-update-2)

The resource picker shows the resource group, so you can distinguish resources with the same name.

### Cloud Monitoring universe domain

(12.4.0-update-2)

The Cloud Monitoring data source supports the `universe_domain` setting.

### Cloud Monitoring authentication

(13.1.0)

The Cloud Monitoring data source configuration offers **Forward OAuth Identity** as an authentication option.

## Elasticsearch queries and plugin

### Elasticsearch field discovery

(11.5.0)

Field discovery sends `_field_caps` requests in place of `_mapping` requests. Include the field capabilities endpoint when configuring access for the data source.

### Elasticsearch log-level filters

(11.6.0)

Elasticsearch ad hoc filters for log severity use the configured log-level field name as the filter key.

### Elasticsearch terms aggregation size

(11.6.0-update-2)

Enter the desired number of terms directly in the **Size** field when configuring an Elasticsearch terms aggregation.

### Elasticsearch scripts

(12.0.0-update-2)

Enter multiline scripts directly in the Elasticsearch query editor's script field.

### Elasticsearch query modes

(12.4.0)

The Elasticsearch data source can set a default query mode and has a raw DSL query editor. It also supports connections to serverless Elasticsearch.

### Elasticsearch plugin

(13.0.0)

Elasticsearch has been removed from the core data sources. The Elasticsearch plugin adds ES|QL support and a dashboard variable query editor.

## InfluxDB filters and connectivity

### InfluxDB template variables in filters

(11.5.0)

InfluxDB ad hoc filter values can reference template variables. Version 11.5.3 improves interpolation of template variables within InfluxQL regular expressions.

### InfluxDB connectivity and filters

(12.0.0)

InfluxDB SQL supports Private Data Source Connect. InfluxDB also supports ad hoc filters with raw queries.

### InfluxDB tag autocomplete

(12.1.0)

The InfluxDB query editor can apply an optional time range filter to its tag autocomplete queries.

### InfluxDB filters and TLS

(12.2.0)

InfluxDB supports ad hoc filters for expressions. The data source also accepts a self-signed CA certificate.

## SQL data sources and query editors

### SQL visual query builder table names

(12.1.0)

Enter a custom table name in the table selector. Columns selected in the builder also appear in the **Group by** dropdown.

### PostgreSQL data source driver

(12.1.0-update-2)

The PostgreSQL data source now uses `pgx` for database connections and queries.

### PostgreSQL password files

(12.3.0)

To use a password file, leave the data source password unset and set `PGPASSFILE` in the server process environment.

```sh
export PGPASSFILE=/etc/grafana/pgpass
```

### MSSQL current-user authentication

(12.4.0)

The MSSQL data source supports authenticating as the current user.

### SQL variable query editors

(12.4.0-update-2)

The MySQL and PostgreSQL data sources provide editors for dashboard variable queries.

### PostgreSQL query plans

(13.1.0)

The PostgreSQL data source can return the results of `EXPLAIN` queries.

## SQL Expressions and server-side expressions

### Expressions with backend data sources

(12.0.0)

Expressions can use queries from a plugin with the following fields in its `plugin.json`, even when the data source has disabled alerting support.

```json
{
  "backend": true,
  "alerting": false
}
```

### SQL Expressions preview

(12.2.0)

The feature toggle for SQL Expressions is in public preview.

### SQL Expressions filters

(12.4.0)

SQL Expressions allow `NOT` in a filter, for example `SELECT * FROM A WHERE NOT (reading = 0)` when query `A` returns a `reading` column.

### Partial expression results

(13.0.0)

Server-side expression pipelines can return partial results when an individual node fails.

### SQL Expressions schema queries

(13.1.0)

SQL Expressions interpolate dashboard variables in schema queries.

### SQL Expressions input columns

(2026-10-grafana-grafana-release-notes)

13.3.0 reads enum fields as text and renames label columns whose names collide with generated columns.

## Tempo, Jaeger, Zipkin, and trace links

### Tempo queries and trace panel settings

(11.5.0)

Tempo supports TraceQL Metrics exemplars and applies the data source's TLS settings to gRPC requests. Trace view span filters can be saved as panel options.

### Zipkin query execution

(11.5.0)

Zipkin queries run through the data source backend, so the server needs network access to the Zipkin endpoint.

### Clearing trace data source links

(11.5.0-update-2)

The trace-to-logs, trace-to-metrics, and trace-to-profiles data source pickers can be cleared to remove the corresponding links.

### TraceQL metrics query modes

(11.6.0)

Tempo supports instant TraceQL metrics queries and streaming TraceQL metrics results.

### Tempo query options

(12.0.0)

Tempo supports ad hoc filters. The **Aggregate by** option and the `traceQLStreaming` toggle have been removed.

### Trace span details

(12.0.0-update-2)

Span details show instrumentation scope attributes and all links associated with the span.

### Trace resource attribute links

(12.1.0)

Trace view exposes a link extension point for resource attributes.

### Tempo service graph histograms

(12.1.0)

The Tempo service graph supports native histograms.

### Jaeger gRPC endpoint

(12.3.0)

The Jaeger data source now uses Jaeger’s gRPC endpoint for API calls. Ensure the server can reach that endpoint when deploying behind a proxy or firewall.

### Explore compact mode

(12.3.0-update-2)

Explore uses compact mode only for Tempo targets.

### Enterprise Tempo tag lookups

(12.3.0-update-2)

Enterprise Tempo sends tag and tag-value requests through the data source backend’s `CallResource` interface. The backend needs access to Tempo for tag lookups.

### Tempo streaming headers

(12.4.0)

Tempo omits incoming headers and team headers on streaming requests.

### VictoriaMetrics trace links

(12.4.0-update-2)

VictoriaMetrics can be selected as the destination for **Traces to metrics** links.

### Zipkin data source

(13.1.0)

Zipkin is no longer bundled as a core data source plugin. Review deployments that rely on the bundled plugin before upgrading.

### Tempo span attribute types

(13.1.0)

Tempo returns dynamic integer and double span attributes as `float64`. Account for the unified type when processing span query results.

## Profiles and flame graphs

### Explore Profiles on self-hosted instances

(11.5.0)

Self-hosted instances preinstall Explore Profiles.

### Flame graph units

(12.0.0-update-2)

Set the display unit for flame graph values under the panel's standard options.

### Profiling data source response headers

(12.1.0-update-2)

The Pyroscope and Parca data sources no longer forward upstream response headers.

### Pyroscope sampling annotations

(12.2.0)

Pyroscope sampling annotations are processed and displayed with profiling results.

### Flame graph analysis

(12.2.0-update-2)

When Assistant is available, use **Analyze with Grafana Assistant** from the flame graph to analyze the profile.

### Pyroscope profile-type requests

(12.2.0-update-2)

The Pyroscope data source sends start and end dates with its `profiletypes` requests.

### Exact flame graph symbol searches

(12.3.0-update-2)

Click a symbol in the flame graph table to search for that exact symbol.

### Pyroscope series exemplars

(12.4.0-update-2)

Pyroscope series queries can return exemplars.

### Pyroscope profile selection

(13.0.0)

Pyroscope supports `profileIdSelector` and includes the full label set on exemplars. Use the Call Tree visualization to inspect call paths.

### Pyroscope heatmap queries

(13.1.0)

The Pyroscope data source supports the heatmap query API.

## Logs visualization and downloads

### Logs panel display controls

(11.5.0)

Logs panels in dashboards and apps support infinite scrolling. You can show the full log body alongside selected displayed fields and turn the log popover menu off or back on.

### Explore log downloads

(11.6.0)

Set `hide_logs_download` to hide the log download button in Explore.

### Log field selection

(12.0.0)

Log views retain the selected displayed fields when the query changes.

### Log scroll position

(12.0.0-update-2)

Once you scroll manually in a log view, refreshing the results preserves your scroll position.

### Log download dates

(12.0.0-update-2)

Files downloaded from the Logs panel include a date in ISO 8601 format.

### Panel log fields and downloads

(12.3.0)

Select displayed fields in the Logs and Logs table visualizations. Downloads from the Logs panel use the selected fields.

### Logs visualization

(12.4.0)

The new Logs visualization is enabled by default and supports transformations with infinite scrolling. The `logRowsPopoverMenu` and `logsInfiniteScrolling` feature flags have been removed.

### Logs panel options

(13.0.0)

Dashboard Logs panels can save displayed fields in panel options and hide the level through the field selector. Select the log line body as a field to include it in CSV exports.

### Dashboard log downloads

(13.1.0)

Log downloads can be enabled on dashboards.

### Missing log levels

(13.1.0)

A log entry with no level is classified as `unspecified`, which is a separate level from `unknown`.

### Logs panel feature toggle

(13.1.0)

Remove `logsPanelControls` from feature-toggle settings. The toggle has been removed.

### Logs display defaults

(2026-10-grafana-grafana-release-notes)

In 13.3.0, the log details sidebar replaces the current log by default. Hover overflow in the Logs Table defaults to disabled.

## Explore and Drilldown navigation

### Queryless app links in Explore

(11.5.0-update-2)

Explore displays links to apps that can open without a query.

### Drilldown navigation

(11.6.0-update-2)

Open the Drilldown apps from **Drilldown** in the main navigation. Their entry point moved from Explore.

### Drilldown apps

(12.0.0)

Metrics Drilldown uses the external app plugin, and `exploreMetricsUseExternalAppPlugin` reached general availability. Traces Drilldown is preinstalled.

### Metrics Drilldown from Explore

(12.0.0-update-2)

Explore again provides a link to Metrics Drilldown.

## HTTP metrics and trace export

### HTTP and plugin request metrics

(12.2.0)

HTTP response size is available through `http_response_size_bytes`. Plugin request metrics now record the plugin version.

### HTTP and alerting metrics

(12.4.0)

Native HTTP histograms are enabled by default, and classic HTTP histograms are configurable. The `grafana_alerting_rule_group_rules` metric now includes a `folder_uid` label.

### Trace file export

(13.2.0)

The tracing file exporter writes traces to disk in OTLP/JSON format.
