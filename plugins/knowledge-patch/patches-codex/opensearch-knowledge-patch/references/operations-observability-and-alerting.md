# Operations, Observability, and Alerting

## Cluster operations, metrics, and resource limits

### Adaptive action concurrency limits

(2026-09-opensearch-project-opensearch-release-notes) OpenSearch supports adaptive concurrency limits per action using Vegas, Gradient2, or AIMD.

### Bitset filter cache sizing

(3.7.0-update-2) The bitset filter cache is shared at node scope and has a configurable size limit.

### Cardinality execution hints

(3.0.0-update-2) Cardinality aggregations accept an execution hint to control how distinct values are collected.

(version-history) On the 2.19 branch, cardinality aggregations accept `execution_hint` starting in 2.19.1.

### Cluster health by awareness attribute

(ersion-history) Starting in 2.5.0, request cluster health grouped by an allocation awareness attribute to inspect health by zone or another configured attribute.

### Cluster manager task throttling

(ersion-history) Starting in 2.5.0, cluster manager tasks can be throttled to limit load on the cluster manager.

### Cluster settings metadata

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, `GET /_cluster/settings/_describe` reports whether settings are dynamic, along with their defaults, validation bounds, and descriptions. The receiving node serves the request, and the API supports prefix filtering with wildcards.

### Cluster-state application timing

(3.7.0-update-2) The Node Stats API includes `current_application_duration_ms` in the cluster-state download statistics.

### Cluster-wide search cache control

(2026-11-opensearch-project-opensearch-release-notes) OpenSearch 3.10.0 adds a cluster setting to enable or disable the request and query caches across the cluster.

### Completed task result cleanup

(2026-09-opensearch-project-opensearch-release-notes) Use the Tasks API's `DELETE` operation to remove a stored result after the task completes.

### Coordinating-node search backpressure

(ersion-history) In 2.6.0, search backpressure extends to coordinating nodes.

### Coordinating-only nodes

(3.0.0) Set `node.roles: []` in `opensearch.yml` to run a node with only coordinating duties.

(breaking-changes) In 3.0, the environment entry `node.roles=` configures a coordinating-only node.

### Default replica counts

(3.8.0-update-2) OpenSearch honors the default replica count from `opensearch.yml` when resolving the replica count for a new index.

### Default segment replication

(ersion-history) Starting in 2.8.0, segment replication can be configured as the default replication type.

### Deployment drain and finish APIs

(2026-09-opensearch-project-opensearch-release-notes) Use the deployment drain and finish APIs to coordinate zero-downtime node deployments. Drain before taking a node out of service and finish the deployment when the node is ready.

### Hot threads snapshot limit

(2026-10-opensearch-project-opensearch-release-notes) OpenSearch 2.19.7 caps the Nodes Hot Threads API's `snapshots` parameter. Set `monitor.jvm.hot_threads.max_snapshots` to control the maximum.

```yaml
monitor.jvm.hot_threads.max_snapshots: 10
```

### I/O-based admission control

(ersion-history) OpenSearch 2.13.0 adds admission control that can limit requests based on I/O load.

### Index read-block auto-release

(2026-09-opensearch-project-opensearch-release-notes) Set `cluster.blocks.read.auto_release` to `false` to prevent automatic removal of user-set index read blocks.

```yaml
cluster.blocks.read.auto_release: false
```

### Indexing-buffer response formats

(3.0.0-update-2) Read `total_indexing_buffer_in_bytes` as a numeric byte count and `total_indexing_buffer` as a human-readable size. Update consumers that accounted for the previously swapped formats.

### Local and remote shard limits

(3.4.0-update-2) Shard-limit validation checks local and remote indexes separately. Account for the limit that applies to the index when adding shards.

### Merge scheduler defaults

(3.4.0-update-2) Configure cluster-wide defaults for merge auto-throttling, the maximum merge thread count, and the maximum merge count. The merged segment warmer supports a segment size filter and no longer requires its experimental feature flag.

### Native memory pressure

(3.7.0-update-2) Native memory pressure can throttle transport requests and cancel searches. The Node Stats API exposes native-memory and task-cancellation statistics, and the JMX CLI can trigger jemalloc heap profiling on demand.

### Node runtime metrics

(github-releases) OpenSearch 3.6.0 adds node-level JVM and CPU runtime metrics that follow OpenTelemetry semantic conventions.

### OpenTelemetry export settings

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, the `telemetry-otel` plugin supports configurable histogram aggregation. Set `telemetry.otel.service.name` to override the exported service name, for example `telemetry.otel.service.name: search-prod`.

### Primary promotion during rolling upgrades

(2026-09-opensearch-project-opensearch-release-notes) For document replication, primary failover promotes the eligible replica running the lowest OpenSearch version. This keeps older replicas able to follow the new primary during an upgrade.

### Prometheus exporter release cadence

(3.2.0-update-2) The Prometheus exporter is released on the OpenSearch release schedule. Scrape metrics at `GET /_prometheus/metrics`.

### Remote cluster name validation

(3.6.0-update-2) Cross-cluster search in sniff mode can validate the connected cluster against an expected cluster name.

### Search request ID format and length

(3.6.0-update-2) Search requests accept custom `X-Request-Id` formats up to a configurable maximum length. The Security plugin also processes the header.

### Search request IDs

(3.5.0-update-2) Search requests have an `X-Request-Id` identifier for correlating work for an individual request.

### Search request slow logs

(3.6.0-update-2) Search request slow-log entries include the indexes involved in the request.

### Shard allocation settings

(3.8.0-update-2) Set the cluster-wide default delay after a node leaves with `cluster.routing.allocation.unassigned.node_left.delayed_timeout`. The two allocation balance factors cannot both be zero, and index templates validate `total_primary_shards_per_node` against the cluster configuration.

### Tiered cache partitions

(2026-09-opensearch-project-opensearch-release-notes) The tiered cache now defaults to 16 partitions.

### Weighted search routing preferences

(2026-09-opensearch-project-opensearch-release-notes) Server-injected search preferences are scoped per index and exempt from the strict weighted routing check.

### Weighted zonal search routing

(ersion-history) OpenSearch 2.5.0 supports assigning weights to zones to control how search requests are routed.

### Zone awareness and replica expansion

(3.7.0-update-2) Replica allocation bypasses zone awareness when the upper bound of `index.auto_expand_replicas` is `all`, as in `{"index.auto_expand_replicas": "0-all"}`.

### Zone awareness during node exclusion

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, allocation excludes filtered-out nodes from zone awareness counts, allowing shards to drain from a fully excluded zone.

## Workload Management

### Index-based workload tagging

(3.1.0) Workload Management can assign searches to workload groups using rules based on the indexes being searched. Clients can use those rules without sending a workload-group header.

### Workload group API and settings

(breaking-changes) In 3.0, switch calls from `wlm/query_group` to `wlm/workload_group` and read `workloadGroupID` from the response in place of `queryGroupID`. Workload management cluster settings use the `wlm.workload_group` prefix.

### Workload group request precedence

(3.7.0-update-2) Use `override_request_values` to control whether workload group search settings take precedence over values explicitly supplied in a request.

### Workload group search overrides

(3.7.0) Workload groups can override the cancellation interval and maximum bucket count for search requests routed to the group.

### Workload group search timeouts

(3.6.0-update-2) Set `timeout` in a workload group's `search_settings` to apply a search timeout to that group.

### Workload Management request throttling

(2026-11-opensearch-project-opensearch-release-notes) Workload Management in 3.10.0 supports per-node request throttling and a shared cluster-wide request limit.

### Workload Management threshold validation

(2026-09-opensearch-project-opensearch-release-notes) Workload Management rejects out-of-range updates to node thresholds during validation.

### Workload rules and live queries

(3.3.0) Workload auto-tagging rules can match principal attributes such as username and role. Filter the Live Queries API by workload group and navigate between a workload group and its live queries in Dashboards.

### Workload tagging for scroll searches

(3.6.0-update-2) Workload Management's rule-based auto-tagging applies to Scroll API requests.

## Query Insights and query diagnostics

### Failed queries in Query Insights

(3.6.0-update-2) Query Insights tags failed queries with a `failed` attribute.

### Live Queries history and shard tasks

(3.6.0) Live Queries can return shard-level tasks and recently completed searches alongside active ones. The finished-query cache activates on demand.

### Live Queries identity

(3.8.0-update-2) Query Insights includes the username, roles, and backend roles in Live Queries records.

### Live queries in Query Insights

(3.0.0) Use the inflight queries API to inspect searches currently running. Add `verbose=false` to a `top_queries` request when the overview needs less detail.

### Query Insights access filtering

(3.6.0) In filter mode, users can see their own queries and queries from users who share a backend role with them. Administrators retain full visibility.

### Query Insights collection and local-index defaults

(3.0.0-update-2) Query Insights skips profiled searches. Its default template for exported local indexes uses zero replicas.

(version-history) On the 2.19 branch, Query Insights adds the `verbose` API parameter and a default index template in 2.19.2.

### Query Insights dashboards

(3.1.0-update-2) Query Insights Dashboards adds views for Live Queries and Workload Management.

### Query Insights diagnostics

(3.7.0) Pass the `recommendations` parameter to the Top Queries API for inline recommendations. Use **Open in Profiler** from Query Details or open **Query Profiler** in Dev Tools to inspect shard timings and the query hierarchy.

### Query Insights history and retention

(2.19.0) Top N query records can be fetched by ID, and the `top_queries` response consistently includes `query_group_hashcode`. Query Insights Dashboards exposes historical query details and lets you configure the exporter and automatic index expiry through `delete_after`.

### Query Insights live and historical queries

(3.2.0-update-2) Live Queries supports multiple data sources and refreshes every 30 seconds by default. The Query Insights reader search limit increases to 500 records.

### Query Insights local history

(3.5.0) New local records store `source` as a string that can be truncated by configuration. Consumers of historical records should accept both strings and JSON objects. The local index maps `timestamp` as a date and retains existing local indexes when the exporter type changes.

### Query Insights recommendations

(3.6.0) Query Insights asynchronously analyzes Top N queries and reports suggested actions with confidence scores and estimated impact.

### Query Insights responses and index exclusions

(3.1.0) Query Insights adds an index exclusion setting and consolidates grouping settings. Historical results include metric labels, and the Live Queries API adds `isCancelled`.

### Query Insights settings and exclusions

(3.4.0) Dashboards shows Query Insights settings according to the selected cluster's version. Query Insights excludes its internal `top_queries-*` indexes from collection, and the query and query-group details views remove the **Open in search comparison** action.

### Query Insights table columns

(3.8.0) Use the column picker in Top N Queries and Live Queries to show or hide columns. Dashboards stores the selection in the browser's local storage.

### Top N query attribution and access

(3.5.0) Query Insights records the username and roles for Top N queries and exposes dedicated REST endpoints for settings so access can be granted independently. In the Top N Queries dashboard, filter or sort by workload group.

### Top N query export to S3

(3.6.0) Export Top N queries to an S3 repository for long-term storage. The exporter writes timestamp-organized JSON files, and bucket lifecycle rules control retention.

### Top N query visualizations

(3.6.0-update-2) In Top N Queries, Stats & Visualizations shows P90 and P99 statistics and breaks queries down by node, index, user, or workload group. Performance Analysis includes line charts and a heatmap.

## Anomaly Detection and Forecasting

### Anomaly correlation

(3.5.0) Anomaly Detection can correlate anomalies based on the overlap of their time windows.

### Anomaly Detection Daily Insights

(3.4.0) The Daily Insights page in Dashboards lets you choose the data source and manage the indexes used for daily insights. Detector requests also support an optional auto-create field.

### Anomaly Detection in Alert Manager

(3.8.0) Alert Manager in Dashboards includes Anomaly Detection detectors and forecasters.

### Anomaly Detection intervals and forecaster recovery

(3.2.0-update-2) Anomaly Detection supports intervals longer than one hour. In Dashboards, you can stop a forecaster in `FORECAST_FAILURE`.

### Anomaly Detection provisioning

(3.6.0) Use Terraform to provision and manage the lifecycle of anomaly detectors.

### Anomaly Detection setup

(3.3.0) Real-time detectors accept an optional scheduling frequency. Use the Suggest API or **Suggest parameters** in Dashboards when configuring a detector, and find operational settings in **Configure Model**.

### Contextual anomaly investigation

(3.0.0-update-2) Launch anomaly detection from the main dashboard to open Discover with the relevant logs already populated.

### Feature-level anomaly detection

(2.19.0) Configure anomaly detection per feature to trigger on rises or drops. Dashboards also supports moving suppression rules per feature.

### Flattened anomaly results

(2.19.0) Anomaly Detection can flatten entity values and arrays in a custom results index when flattening is enabled. Account for the flattened shape when querying that index or building visualizations.

### Forecasting permissions in Dashboards

(3.1.0-update-2) Forecasting transport actions are available in the Security Dashboards action dropdown when configuring permissions.

### Forecasting results replicas

(3.4.0-update-2) On three-availability-zone domains, Forecasting automatically expands replicas for its default results index.

### PPL anomaly detectors

(3.8.0-update-2) Select PPL as the source type for a single-stream anomaly detector to run its feature queries through PPL.

### Run-once anomaly visualization

(3.1.0-update-2) Anomaly Detection persists cold-start results for run-once visualization.

### Time-series forecasting

(3.1.0) Create a forecaster on an index with a timestamp field to generate predictions that update as new observations arrive. Alerting can notify on predicted threshold crossings, and the Security plugin provides forecasting roles and permissions.

## Alerting, Notifications, and Job Scheduler

### Alert insights on the overview page

(3.1.0-update-2) Open an alert card on the Alerting overview page to view its alert insight.

### Alerting finding publication

(3.2.0-update-2) The Alerting `PublishFindingsRequest` payload reverts to one finding per request. Update consumers that expect a list of findings.

### Alerting in Dashboards

(3.4.0) Bucket-level monitor triggers can use keyword filters. When multiple data sources are enabled, Alerting Dashboards routes OpenSearch API requests through the data-source client.

### Alerting notification dependencies

(breaking-changes) In 2.0, install both `notifications-core` and `notifications` to keep Alerting notification actions working. Install `notificationsDashboards` to manage notifications in Dashboards.

### Alerting requests and findings

(3.1.0) Document-level monitors require concrete index names when created, updated, or run as a dry run. Consumers of `PublishFindingsRequest` now receive a list of findings per publication.

### Alerting system-index shards

(3.7.0-update-2) Alerting creates its system indexes with one primary shard.

### Alerting trigger limits

(3.6.0) Set the cluster setting `plugins.alerting.monitor.max_triggers` to cap the triggers allowed per monitor. For cluster metrics monitors, `api_type` must match the configured API path.

### Alerting trigger results

(3.5.0) Alerting applies access control to results exposed in the trigger execution context.

### Alerting user attributes

(3.3.0) Alerting monitors can use custom attributes of the user.

### Centralized alerting

(ersion-history) Starting in 2.13.0, a deployment can designate an alerting cluster to manage alerting tasks centrally.

### Document-level monitor timeouts

(3.1.0-update-2) Alerting now imposes a time limit on document-level monitor runs.

### Experimental SLO and alert views

(3.7.0) The SLO catalog ranks objectives by remaining error budget and supports multi-window burn-rate alerts. The unified alerts view groups Alerting monitors and Prometheus alerts by service and shows the Alertmanager routing tree in read-only form.

### External monitor scheduling

(3.7.0) Alerting supports external monitor scheduling with EventBridge Scheduler and an SQS job queue. The two-role scheduler setup uses the `execution_role_arn` setting.

### Job Scheduler APIs

(3.2.0-update-2) Job Scheduler REST APIs can list jobs across nodes or per node, list all locks, and retrieve a specific lock. In a job listing, read the delay from the schedule portion of the response.

(version-history) The Job Scheduler REST APIs introduced in OpenSearch 3.2.0 are experimental.

### Job Scheduler intervals

(3.2.0-update-2) `IntervalSchedule` accepts seconds as a schedule unit.

### Mattermost notifications

(3.5.0) Select Mattermost as a notification channel destination in Dashboards.

### Notifications configuration

(3.6.0) The Notifications plugin adds `multi_tenancy_enabled` and changes its settings prefix.

### PPL Alerting monitor operations

(3.4.0) PPL Alerting supports executing monitors, reading monitor statistics, getting, searching, and deleting monitors, and retrieving alerts and managing their lifecycle. Security's `roles.yml` includes roles for Alerting V2.

### PPL alerting transition

(3.6.0) Dashboards routes PPL alerting through the v1 endpoints, combines legacy and PPL alerting in the UI, and exposes a lookback window for PPL and SQL monitors. The Alerting plugin removes its experimental PPL alerting assets pending a future refactor.

### PPL monitor management

(3.7.0) Create PPL monitors through the existing Alerting APIs with names up to 100 characters. Manual execution enforces role-based access control, and domains with a pluggable data format restrict monitor CRUD to PPL monitors.

### Prometheus rules

(3.6.0) The SQL plugin supports creating and updating Prometheus rules.

### Prometheus rules in Dashboards

(3.8.0-update-2) Use **Create alert rule** from metric exploration. Dashboards can create, edit, clone, and delete Prometheus rules via the Cortex ruler API.

## Index State Management and cross-cluster replication

### Applied ISM policy in Explain

(ersion-history) Starting in 1.3.0, the Index State Management Explain API can include the policy applied to an index when requested.

### Autofollow follower names

(3.8.0-update-2) Set `follower_index_pattern` in an autofollow rule to rename follower indexes. For example, `"follower_index_pattern": "replica-{{leader_index}}"` prefixes each leader index name with `replica-` on the follower cluster.

### Bulk cross-cluster replication

(3.8.0-update-2) Start, stop, pause, or resume replication on multiple indexes in one call by supplying an index pattern.

### Cross-cluster replication controls

(3.7.0) All replication REST APIs accept `cluster_manager_timeout`, and start, stop, pause, and resume can clear stale persistent tasks. A follower with `auto_expand_replicas` active keeps its own replica count.

### Index Management history indexes

(3.2.0-update-2) Index Management registers its history index pattern as a system index descriptor.

### Index State Management transition conditions

(3.2.0-update-2) Use `no_alias` to test for an absent alias or `min_state_age` to wait until the index has spent a minimum time in its current state. For example, set `"conditions": {"min_state_age": "7d"}` on a transition.

### ISM index exclusions

(3.4.0) Index State Management policy templates support exclusion patterns. Use them to keep selected indexes out of automatic policy attachment when those indexes also match an inclusion pattern.

### ISM policy removal

(3.4.0-update-2) Explicitly removing an Index State Management policy from an index now prevents the automatic attachment sweep from reattaching it when the index still matches the template.

### ISM policy simulation

(3.7.0) Use the ISM Simulate API to evaluate all policy transition conditions against live index metrics and see the next state without changing the cluster.

### ISM reader and writer separation

(3.5.0) Use the `search_only` ISM action to make an index search-only. The `convert_index_to_remote` action accepts an optional `rename_pattern` for the conversion.

### ISM rollups

(3.5.0) Rollups support `cardinality` as a metric. ISM supports multi-tier rollups and requires OpenSearch 3.5.0 or later to use the source-index option for ISM rollups.

### Mixed ISM rollover conditions

(3.8.0-update-2) Use `any_of` groups in an Index State Management rollover action to combine OR alternatives with conditions that must all be met.

### Pausing cross-cluster replication

(3.4.0) The pause replication API accepts a request with no body, for example `POST /_plugins/_replication/follower-index/_pause`.

### Stop replication from an ISM policy

(3.0.0) Use the Index State Management `unfollow` action to stop cross-cluster replication for a follower index. The `index_management_full_access` role includes the stop-replication permission.

## Dashboards, logs, traces, and visualizations

### Agent Traces

(3.6.0) Instrument agent invocations, LLM calls, and tool executions with the OpenTelemetry-based Python SDK. In Dashboards, inspect execution graphs and token use.

### Analytics-engine data source pickers

(3.8.0) Dashboards excludes analytics-engine data sources from the Anomaly Detection and Forecasting pickers, the Maps layer configuration picker, and Search Relevance pickers that require DSL support.

### APM time range persistence

(3.8.0) Dashboards preserves the selected APM time range across pages and reloads within the same browser session.

### Application performance monitoring in Dashboards

(3.5.0) Set up APM from its Configuration page. Use Application Map to inspect service topology and Services to open individual service details and correlations.

### Custom WMS coordinate system

(2.19.0) Dashboards Maps fixes custom Web Map Service (WMS) layers to `EPSG:3857`.

### Dashboard panel loading

(3.8.0) Dashboards defer data requests for panels below the fold until those panels scroll into view.

### Dashboard variables

(3.7.0) Use `$name` or `${name}` to substitute text into dashboard queries, including field names, filters, and aggregation dimensions. For example, `sum by (${dimension}) (http_requests_total)` lets a variable select the PromQL grouping label.

### Dashboards investigations

(3.6.0) Accept a hypothesis on an investigation and rerun log analysis during reinvestigation. Dashboards tracks durations for investigations, steps, and substeps.

### Discover traces and visualizations

(3.3.0) The opt-in Discover interface selects charts automatically for supported results. In Discover Traces, click to filter spans and build PPL queries, then open a trace to inspect its journey and attributes.

### Experimental Discover query languages

(2.19.0) The opt-in Discover view accepts SQL and Piped Processing Language (PPL) queries alongside Dashboards Query Language and Lucene.

### Experimental Explore settings

(3.5.0) Dashboards Explore can show histogram breakdowns and field statistics through opt-in advanced settings.

### Experimental SQL in Discover logs

(3.8.0-update-2) Discover logs can run SQL queries with the date picker across the Logs, Visualization, and Statistics tabs. SQL support there is disabled by default.

### Explore logs onboarding

(3.8.0) Use the per-index cards in Explore logs to preview live log lines and severity histograms before creating a reusable dataset.

### Explore Metrics

(3.7.0) Explore Metrics detects Prometheus data sources and generates PromQL as you select metrics, labels, aggregations, and functions. The visual builder and raw query editor stay in sync.

### Observability deployment

(3.6.0) Deploy the Observability Stack as a single installation containing OpenTelemetry Collector, Data Prepper, OpenSearch, Prometheus, and Dashboards.

### PPL and Grok authoring in Dashboards

(3.8.0-update-2) Explore has a visual PPL query builder that can switch to the raw editor, plus a linter for field and command names. In Dev Tools, use Grok Debugger to test a pattern against a sample log line and inspect the parsed fields.

### Prometheus in Dashboards

(3.5.0) Query and visualize Prometheus metrics directly in Dashboards. The integration supports PromQL autocomplete and gauge metrics.

### Reporting notebook discovery

(3.5.0) The Reporting plugin lists saved Observability notebooks through `/api/observability/notebooks/savedNotebook`.

### Trace Analytics format and map limits

(3.2.0-update-2) Trace Analytics accepts the OpenTelemetry output format introduced in Data Prepper 2.11. Configure the maximum node and edge counts for service maps in Dashboards.

### Trace and log correlation

(3.1.0) Trace Analytics accepts custom index names for spans, logs, and service maps, and custom field mappings for logs stored outside the OpenTelemetry format. Cross-cluster trace search supports correlating traces and logs across clusters.

### Visualization transformations

(3.7.0) The visualization editor can limit, sort, filter, compute fields, and aggregate existing query results without rerunning the base query. It also supports cross-query PromQL for composite views.
