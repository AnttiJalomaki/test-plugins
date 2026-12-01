# Data Sources and Observability

## Loki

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

## CloudWatch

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

## Elasticsearch, Graphite, and OpenTSDB

### Elasticsearch field discovery

(11.5.0)

Field discovery sends `_field_caps` requests in place of `_mapping` requests. Include the field capabilities endpoint when configuring access for the data source.

### Graphite alert query resolution

(11.5.0)

Graphite alert queries honor the configured `maxDataPoints` value.

### Elasticsearch log-level filters

(11.6.0)

Elasticsearch ad hoc filters for log severity use the configured log-level field name as the filter key.

### OpenTSDB compatibility

(11.6.0)

The OpenTSDB data source supports OpenTSDB 2.4.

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

## Shared query behavior and instrumentation

### Dashboard queries in mixed panels

(11.5.0)

A panel using the Mixed data source can include a Dashboard data source query to reuse another panel's results alongside its other queries.

### Default alert management for data sources

(11.5.0-update-2)

A toggle controls the default state of the data source setting **Manage alerts via Alerts UI**.

### Query editor removals

(11.6.0)

The Loki query editor has removed **Resolution**. The Prometheus query editor has removed its query assistant.

### Query request headers

(12.1.0)

Query requests carry the dashboard title and panel title in headers.

### HTTP and plugin request metrics

(12.2.0)

HTTP response size is available through `http_response_size_bytes`. Plugin request metrics now record the plugin version.

### Random walk queries

(12.3.0-update-2)

The built-in data source exposes configuration options for random walk queries.

### HTTP and alerting metrics

(12.4.0)

Native HTTP histograms are enabled by default, and classic HTTP histograms are configurable. The `grafana_alerting_rule_group_rules` metric now includes a `folder_uid` label.

### Data source User-Agent forwarding

(13.1.0)

Enable `forward_user_agent` to preserve the client’s `User-Agent` on forwarded data source requests.

### Dashboard version metric

(13.1.0)

The dashboard version metric has been removed. Review monitoring that depends on it.

### Chained Dashboard data source panels

(13.1.1)

A panel that reads another panel through the Dashboard data source now receives refreshed results even when the upstream panel also uses the Dashboard data source.

## Logs, Explore, and Drilldown

### Logs panel display controls

(11.5.0)

Logs panels in dashboards and apps support infinite scrolling. You can show the full log body alongside selected displayed fields and turn the log popover menu off or back on.

### Explore Profiles on self-hosted instances

(11.5.0)

Self-hosted instances preinstall Explore Profiles.

### Queryless app links in Explore

(11.5.0-update-2)

Explore displays links to apps that can open without a query.

### Explore log downloads

(11.6.0)

Set `hide_logs_download` to hide the log download button in Explore.

### Drilldown navigation

(11.6.0-update-2)

Open the Drilldown apps from **Drilldown** in the main navigation. Their entry point moved from Explore.

### Drilldown apps

(12.0.0)

Metrics Drilldown uses the external app plugin, and `exploreMetricsUseExternalAppPlugin` reached general availability. Traces Drilldown is preinstalled.

### Log field selection

(12.0.0)

Log views retain the selected displayed fields when the query changes.

### Log scroll position

(12.0.0-update-2)

Once you scroll manually in a log view, refreshing the results preserves your scroll position.

### Log download dates

(12.0.0-update-2)

Files downloaded from the Logs panel include a date in ISO 8601 format.

### Metrics Drilldown from Explore

(12.0.0-update-2)

Explore again provides a link to Metrics Drilldown.

### Panel log fields and downloads

(12.3.0)

Select displayed fields in the Logs and Logs table visualizations. Downloads from the Logs panel use the selected fields.

### Explore compact mode

(12.3.0-update-2)

Explore uses compact mode only for Tempo targets.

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

### Logs display defaults

(2026-10-grafana-grafana-release-notes)

In 13.3.0, the log details sidebar replaces the current log by default. Hover overflow in the Logs Table defaults to disabled.

## Tracing and profiling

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

### Tempo service graph histograms

(12.1.0)

The Tempo service graph supports native histograms.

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

### Jaeger gRPC endpoint

(12.3.0)

The Jaeger data source now uses Jaeger’s gRPC endpoint for API calls. Ensure the server can reach that endpoint when deploying behind a proxy or firewall.

### Exact flame graph symbol searches

(12.3.0-update-2)

Click a symbol in the flame graph table to search for that exact symbol.

### Enterprise Tempo tag lookups

(12.3.0-update-2)

Enterprise Tempo sends tag and tag-value requests through the data source backend’s `CallResource` interface. The backend needs access to Tempo for tag lookups.

### Tempo streaming headers

(12.4.0)

Tempo omits incoming headers and team headers on streaming requests.

### Pyroscope series exemplars

(12.4.0-update-2)

Pyroscope series queries can return exemplars.

### VictoriaMetrics trace links

(12.4.0-update-2)

VictoriaMetrics can be selected as the destination for **Traces to metrics** links.

### Pyroscope profile selection

(13.0.0)

Pyroscope supports `profileIdSelector` and includes the full label set on exemplars. Use the Call Tree visualization to inspect call paths.

### Zipkin data source

(13.1.0)

Zipkin is no longer bundled as a core data source plugin. Review deployments that rely on the bundled plugin before upgrading.

### Pyroscope heatmap queries

(13.1.0)

The Pyroscope data source supports the heatmap query API.

### Tempo span attribute types

(13.1.0)

Tempo returns dynamic integer and double span attributes as `float64`. Account for the unified type when processing span query results.

### Trace file export

(13.2.0)

The tracing file exporter writes traces to disk in OTLP/JSON format.

## SQL, InfluxDB, and expressions

### InfluxDB template variables in filters

(11.5.0)

InfluxDB ad hoc filter values can reference template variables. Version 11.5.3 improves interpolation of template variables within InfluxQL regular expressions.

### InfluxDB connectivity and filters

(12.0.0)

InfluxDB SQL supports Private Data Source Connect. InfluxDB also supports ad hoc filters with raw queries.

### Expressions with backend data sources

(12.0.0)

Expressions can use queries from a plugin with the following fields in its `plugin.json`, even when the data source has disabled alerting support.

```json
{
  "backend": true,
  "alerting": false
}
```

### InfluxDB tag autocomplete

(12.1.0)

The InfluxDB query editor can apply an optional time range filter to its tag autocomplete queries.

### SQL visual query builder table names

(12.1.0)

Enter a custom table name in the table selector. Columns selected in the builder also appear in the **Group by** dropdown.

### PostgreSQL data source driver

(12.1.0-update-2)

The PostgreSQL data source now uses `pgx` for database connections and queries.

### SQL Expressions preview

(12.2.0)

The feature toggle for SQL Expressions is in public preview.

### InfluxDB filters and TLS

(12.2.0)

InfluxDB supports ad hoc filters for expressions. The data source also accepts a self-signed CA certificate.

### PostgreSQL password files

(12.3.0)

To use a password file, leave the data source password unset and set `PGPASSFILE` in the server process environment.

```sh
export PGPASSFILE=/etc/grafana/pgpass
```

### MSSQL current-user authentication

(12.4.0)

The MSSQL data source supports authenticating as the current user.

### SQL Expressions filters

(12.4.0)

SQL Expressions allow `NOT` in a filter, for example `SELECT * FROM A WHERE NOT (reading = 0)` when query `A` returns a `reading` column.

### SQL variable query editors

(12.4.0-update-2)

The MySQL and PostgreSQL data sources provide editors for dashboard variable queries.

### Partial expression results

(13.0.0)

Server-side expression pipelines can return partial results when an individual node fails.

### SQL Expressions schema queries

(13.1.0)

SQL Expressions interpolate dashboard variables in schema queries.

### PostgreSQL query plans

(13.1.0)

The PostgreSQL data source can return the results of `EXPLAIN` queries.

### SQL Expressions input columns

(2026-10-grafana-grafana-release-notes)

13.3.0 reads enum fields as text and renames label columns whose names collide with generated columns.

## Azure Monitor and Cloud Monitoring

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

## Prometheus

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
