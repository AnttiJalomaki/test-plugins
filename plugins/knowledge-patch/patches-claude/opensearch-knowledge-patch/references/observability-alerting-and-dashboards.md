# Observability, Alerting, and Dashboards

## Alerting and notifications

### Alert insights on the overview page (3.1.0-update-2)

Open an alert card on the Alerting overview page to view its alert insight.

### Alerting finding publication (3.2.0-update-2)

The Alerting `PublishFindingsRequest` payload reverts to one finding per request. Update consumers that expect a list of findings.

### Alerting in Dashboards (3.4.0)

Bucket-level monitor triggers can use keyword filters. When multiple data sources are enabled, Alerting Dashboards routes OpenSearch API requests through the data-source client.

### Alerting notification dependencies (breaking-changes)

In 2.0, install both `notifications-core` and `notifications` to keep Alerting notification actions working. Install `notificationsDashboards` to manage notifications in Dashboards.

### Alerting requests and findings (3.1.0)

Document-level monitors require concrete index names when created, updated, or run as a dry run. Consumers of `PublishFindingsRequest` now receive a list of findings per publication.

### Alerting system-index shards (3.7.0-update-2)

Alerting creates its system indexes with one primary shard.

### Alerting trigger limits (3.6.0)

Set the cluster setting `plugins.alerting.monitor.max_triggers` to cap the triggers allowed per monitor. For cluster metrics monitors, `api_type` must match the configured API path.

### Alerting trigger results (3.5.0)

Alerting applies access control to results exposed in the trigger execution context.

### Alerting user attributes (3.3.0)

Alerting monitors can use custom attributes of the user.

### Anomaly Detection in Alert Manager (3.8.0)

Alert Manager in Dashboards includes Anomaly Detection detectors and forecasters.

### Centralized alerting (ersion-history)

Starting in 2.13.0, a deployment can designate an alerting cluster to manage alerting tasks centrally.

### Experimental SLO and alert views (3.7.0)

The SLO catalog ranks objectives by remaining error budget and supports multi-window burn-rate alerts. The unified alerts view groups Alerting monitors and Prometheus alerts by service and shows the Alertmanager routing tree in read-only form.

### Mattermost notifications (3.5.0)

Select Mattermost as a notification channel destination in Dashboards.

### Notifications configuration (3.6.0)

The Notifications plugin adds `multi_tenancy_enabled` and changes its settings prefix.

### PPL Alerting monitor operations (3.4.0)

PPL Alerting supports executing monitors, reading monitor statistics, getting, searching, and deleting monitors, and retrieving alerts and managing their lifecycle. Security's `roles.yml` includes roles for Alerting V2.

### PPL alerting transition (3.6.0)

Dashboards routes PPL alerting through the v1 endpoints, combines legacy and PPL alerting in the UI, and exposes a lookback window for PPL and SQL monitors. The Alerting plugin removes its experimental PPL alerting assets pending a future refactor.

## Anomaly detection and forecasting

### Anomaly correlation (3.5.0)

Anomaly Detection can correlate anomalies based on the overlap of their time windows.

### Anomaly Detection Daily Insights (3.4.0)

The Daily Insights page in Dashboards lets you choose the data source and manage the indexes used for daily insights. Detector requests also support an optional auto-create field.

### Anomaly Detection intervals and forecaster recovery (3.2.0-update-2)

Anomaly Detection supports intervals longer than one hour. In Dashboards, you can stop a forecaster in `FORECAST_FAILURE`.

### Anomaly Detection provisioning (3.6.0)

Use Terraform to provision and manage the lifecycle of anomaly detectors.

### Anomaly Detection setup (3.3.0)

Real-time detectors accept an optional scheduling frequency. Use the Suggest API or **Suggest parameters** in Dashboards when configuring a detector, and find operational settings in **Configure Model**.

### Contextual anomaly investigation (3.0.0-update-2)

Launch anomaly detection from the main dashboard to open Discover with the relevant logs already populated.

### Feature-level anomaly detection (2.19.0)

Configure anomaly detection per feature to trigger on rises or drops. Dashboards also supports moving suppression rules per feature.

### Flattened anomaly results (2.19.0)

Anomaly Detection can flatten entity values and arrays in a custom results index when flattening is enabled. Account for the flattened shape when querying that index or building visualizations.

### Forecasting permissions in Dashboards (3.1.0-update-2)

Forecasting transport actions are available in the Security Dashboards action dropdown when configuring permissions.

### Forecasting results replicas (3.4.0-update-2)

On three-availability-zone domains, Forecasting automatically expands replicas for its default results index.

### PPL anomaly detectors (3.8.0-update-2)

Select PPL as the source type for a single-stream anomaly detector to run its feature queries through PPL.

### Run-once anomaly visualization (3.1.0-update-2)

Anomaly Detection persists cold-start results for run-once visualization.

### Time-series forecasting (3.1.0)

Create a forecaster on an index with a timestamp field to generate predictions that update as new observations arrive. Alerting can notify on predicted threshold crossings, and the Security plugin provides forecasting roles and permissions.

## Assistant and investigations

### Assistant agent prerequisite (3.0.0-update-2)

Dashboards hides the Assistant entry when the `data2summary` agent is absent. The `os_insight` agent is removed.

### Dashboards Assistant administration (3.1.0-update-2)

The Dashboards admin UI has a setting that controls all Assistant features.

### Dashboards investigation and Assistant (3.4.0-update-2)

Enabling the Dashboards investigation feature flag disables the Assistant chatbot. Assistant summaries in Discover can include log patterns.

### Dashboards investigations (3.6.0)

Accept a hypothesis on an investigation and rerun log analysis during reinvestigation. Dashboards tracks durations for investigations, steps, and substeps.

### Text to Visualization from Discover (3.1.0-update-2)

Text to Visualization can use the time range from the current context. Discover blocks the launch when the PPL query fails or returns no results.

## Discover, dashboards, maps, and notebooks

### Analytics-engine data source pickers (3.8.0)

Dashboards excludes analytics-engine data sources from the Anomaly Detection and Forecasting pickers, the Maps layer configuration picker, and Search Relevance pickers that require DSL support.

### Custom WMS coordinate system (2.19.0)

Dashboards Maps fixes custom Web Map Service (WMS) layers to `EPSG:3857`.

### Dashboard panel loading (3.8.0)

Dashboards defer data requests for panels below the fold until those panels scroll into view.

### Dashboard variables (3.7.0)

Use `$name` or `${name}` to substitute text into dashboard queries, including field names, filters, and aggregation dimensions. For example, `sum by (${dimension}) (http_requests_total)` lets a variable select the PromQL grouping label.

### Dashboards visualization plugin (breaking-changes)

Dashboards 3.0 removes the `dashboards-visualizations` plugin, including its Gantt chart. Use Vega for custom visualizations or Trace Analytics for trace views.

### Discover DataGrid (breaking-changes)

Dashboards 3.0 removes the DataGrid table from Discover.

### Document-level monitor timeouts (3.1.0-update-2)

Alerting now imposes a time limit on document-level monitor runs.

### Experimental Discover query languages (2.19.0)

The opt-in Discover view accepts SQL and Piped Processing Language (PPL) queries alongside Dashboards Query Language and Lucene.

### Experimental Explore settings (3.5.0)

Dashboards Explore can show histogram breakdowns and field statistics through opt-in advanced settings.

### Experimental SQL in Discover logs (3.8.0-update-2)

Discover logs can run SQL queries with the date picker across the Logs, Visualization, and Statistics tabs. SQL support there is disabled by default.

### Explore logs onboarding (3.8.0)

Use the per-index cards in Explore logs to preview live log lines and severity histograms before creating a reusable dataset.

### External monitor scheduling (3.7.0)

Alerting supports external monitor scheduling with EventBridge Scheduler and an SQS job queue. The two-role scheduler setup uses the `execution_role_arn` setting.

### Observability notebook migration

**Legacy Observability notebooks (3.0.0-update-2).**

Dashboards Observability removes support for legacy notebooks.

**Observability notebook migration (breaking-changes).**

Before upgrading to 3.0, migrate notebooks stored in `.opensearch-observability` to the `.kibana`-backed notebook format introduced in 2.17.

### PPL and Grok authoring in Dashboards (3.8.0-update-2)

Explore has a visual PPL query builder that can switch to the raw editor, plus a linter for field and command names. In Dev Tools, use Grok Debugger to test a pattern against a sample log line and inspect the parsed fields.

### PPL monitor management (3.7.0)

Create PPL monitors through the existing Alerting APIs with names up to 100 characters. Manual execution enforces role-based access control, and domains with a pluggable data format restrict monitor CRUD to PPL monitors.

### Reporting notebook discovery (3.5.0)

The Reporting plugin lists saved Observability notebooks through `/api/observability/notebooks/savedNotebook`.

### Visualization transformations (3.7.0)

The visualization editor can limit, sort, filter, compute fields, and aggregate existing query results without rerunning the base query. It also supports cross-query PromQL for composite views.

## Metrics and instrumentation

### Explore Metrics (3.7.0)

Explore Metrics detects Prometheus data sources and generates PromQL as you select metrics, labels, aggregations, and functions. The visual builder and raw query editor stay in sync.

### Hot threads snapshot limit (2026-10-opensearch-project-opensearch-release-notes)

OpenSearch 2.19.7 caps the Nodes Hot Threads API's `snapshots` parameter. Set `monitor.jvm.hot_threads.max_snapshots` to control the maximum.

```yaml
monitor.jvm.hot_threads.max_snapshots: 10
```

### Node runtime metrics (github-releases)

OpenSearch 3.6.0 adds node-level JVM and CPU runtime metrics that follow OpenTelemetry semantic conventions.

### OpenTelemetry export settings (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, the `telemetry-otel` plugin supports configurable histogram aggregation. Set `telemetry.otel.service.name` to override the exported service name, for example `telemetry.otel.service.name: search-prod`.

### Performance Analyzer Java selection (ersion-history)

Starting in 1.3.0, Performance Analyzer honors `OPENSEARCH_JAVA_HOME` when choosing its Java runtime.

### Performance Analyzer RCA (breaking-changes)

OpenSearch 3.0 removes the `performance-analyzer-rca` agent. Use the Telemetry plugin with OpenTelemetry for performance metrics.

### Prometheus exporter release cadence (3.2.0-update-2)

The Prometheus exporter is released on the OpenSearch release schedule. Scrape metrics at `GET /_prometheus/metrics`.

### Prometheus in Dashboards (3.5.0)

Query and visualize Prometheus metrics directly in Dashboards. The integration supports PromQL autocomplete and gauge metrics.

### Prometheus rules in Dashboards (3.8.0-update-2)

Use **Create alert rule** from metric exploration. Dashboards can create, edit, clone, and delete Prometheus rules via the Cortex ruler API.

## Traces, APM, and deployment

### Agent Traces (3.6.0)

Instrument agent invocations, LLM calls, and tool executions with the OpenTelemetry-based Python SDK. In Dashboards, inspect execution graphs and token use.

### APM time range persistence (3.8.0)

Dashboards preserves the selected APM time range across pages and reloads within the same browser session.

### Application performance monitoring in Dashboards (3.5.0)

Set up APM from its Configuration page. Use Application Map to inspect service topology and Services to open individual service details and correlations.

### Discover traces and visualizations (3.3.0)

The opt-in Discover interface selects charts automatically for supported results. In Discover Traces, click to filter spans and build PPL queries, then open a trace to inspect its journey and attributes.

### Observability deployment (3.6.0)

Deploy the Observability Stack as a single installation containing OpenTelemetry Collector, Data Prepper, OpenSearch, Prometheus, and Dashboards.

### Trace Analytics format and map limits (3.2.0-update-2)

Trace Analytics accepts the OpenTelemetry output format introduced in Data Prepper 2.11. Configure the maximum node and edge counts for service maps in Dashboards.

### Trace and log correlation (3.1.0)

Trace Analytics accepts custom index names for spans, logs, and service maps, and custom field mappings for logs stored outside the OpenTelemetry format. Cross-cluster trace search supports correlating traces and logs across clusters.
