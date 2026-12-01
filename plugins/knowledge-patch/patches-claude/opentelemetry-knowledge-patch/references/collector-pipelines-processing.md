# Collector Pipelines and Processing

## Contents

- [Connectors and pipeline routing](#connectors-and-pipeline-routing)
- [Metric and log processing](#metric-and-log-processing)
- [OTTL, Transform, and Filter](#ottl-transform-and-filter)
- [Resource detection and metadata enrichment](#resource-detection-and-metadata-enrichment)
- [Sampling, trace grouping, and span analysis](#sampling-trace-grouping-and-span-analysis)
- [Signing, verification, and redaction](#signing-verification-and-redaction)

## Connectors and pipeline routing

### Exceptions connector signal routes [^contrib-09]

The Exceptions connector adds `logs_to_logs` and `logs_to_metrics` in 0.162.0. Its `traces_to_logs` route emits exception LogEvents with `event.name`, the required `exception.*` attributes, and the source resource attributes.

### Failover connector configuration [^collector-0157]

Remove the deprecated `retry_gap` and `max_retries` fields from `failover` connector configurations.

### Failover connector error matching [^contrib-09]

The Failover connector can use `condition.error.contains` to select failover based on returned errors.

### Failover connector error validation [^contrib-10]

In 0.163.0, `condition.error.contains` must be a list of non-empty strings. With the condition configured, only a matching downstream error triggers failover.

### Grafana Cloud connector host identifiers [^contrib-09]

In 0.162.0, the Grafana Cloud connector defaults to `host_identifiers: ["k8s.node.name", "host.id", "k8s.node.uid"]` so telemetry sources can count the same node once.

### Routing connector error handling [^collector-0157]

The default `error_mode` is now `ignore` as `connector.routing.defaultErrorModeIgnore` moves to beta. Use `--feature-gates=-connector.routing.defaultErrorModeIgnore` to restore the `propagate` default.

### Routing connector error handling stability [^contrib-11]

In Contrib 0.165.0, `connector.routing.defaultErrorModeIgnore` reaches stable. Remove any flag disabling it and set `error_mode: propagate` on the connector to override its default.

### Routing connector startup validation [^contrib-10]

In 0.163.0, `routing` parses OTTL conditions and statements during configuration, so invalid expressions are reported at startup.

### Service Graph connector dimensions [^contrib-10]

In 0.163.0, `service_graph` recognizes `peer.service.name`, `db.namespace`, and `db.system.name` alongside legacy keys when deriving peer and database dimensions. In 0.164.0, remove the retired `connector.servicegraph.virtualNode` gate from the Collector's feature flags.

### Service Graph connector latency gates [^contrib-11]

Contrib 0.165.0 removes `connector.servicegraph.legacyLatencyMetricNames` and `connector.servicegraph.legacyLatencyUnitMs`. Remove both from the Collector's feature flags.

### Signal to Metrics connector error handling [^contrib-09]

The `signal_to_metrics` connector defaults to `error_mode: ignore` in 0.162.0. Set `error_mode: propagate` to retain propagation.

### Span Metrics connector delta timestamp cache [^contrib-11]

In Contrib 0.165.0, the delta timestamp cache distinguishes resources with matching dimensions. The default `metric_timestamp_cache_size` is ten times `resource_metrics_cache_size`, with a minimum of 1,000, so review an explicit cache size when many resources share dimensions.

### Span Metrics connector initial histogram points [^contrib-11]

In Contrib 0.166.0, a new or recreated cumulative duration histogram series first reports zero count, sum, and buckets. The accumulated observations and their exemplars appear on the next flush. Calls exemplars likewise follow the first point that reports their observations.

### Span Metrics connector self time [^contrib-11]

In Contrib 0.166.0, set `histogram.self_time: true` on `span_metrics` to emit `traces.span.metrics.duration_self_time` using the duration histogram's unit, buckets, and dimensions. Put `groupbytrace` upstream so each batch has complete traces. The connector subtracts merged direct-child time from each parent span and emits self-time values only for complete traces.

```yaml
connectors:
  span_metrics:
    histogram:
      self_time: true
```


## Metric and log processing

### Cumulative to Delta processor ID [^collector-0157]

Use `cumulative_to_delta` for the Cumulative to Delta processor. `cumulativetodelta` is a deprecated alias.

### Cumulative to Delta stream identity [^contrib-10]

In 0.164.0, `cumulative_to_delta` distinguishes streams that differ in instrumentation scope attributes, so those streams have independent delta state.

### Drain processor startup validation [^contrib-10]

In 0.164.0, `drain` requires positive `max_node_children`, nonnegative `max_clusters`, and a non-empty `template_attribute`. It also requires a non-empty `wildcards_attribute` when `emit_wildcards` is enabled and a non-empty `parameter_key_prefix` when `masking_rules` are configured.

### Drain processor template parameters [^collector-0157]

Set `extract_parameters: true` to write the tokens matched by `<*>` placeholders to a string slice attribute, `log.record.template.params` by default. Entries follow the template's placeholder order.

### Interval processor delta metrics [^contrib-09]

The `interval` processor supports delta-temporality metrics in 0.162.0.

### Log Dedup timestamp modes [^contrib-11]

In Contrib 0.165.0, the default `timestamp_mode: aggregated` stamps the emitted record at export and adds `first_event_timestamp`. Set `timestamp_mode: preserved` to keep the first received log's timestamp on the aggregated record. Both modes add `last_event_timestamp` from the last log received in the window.

### Lookup processor CSV source [^collector-0157]

The `csv` source supports scalar or whole-row map values and optional reload via `reload_interval`. Select columns by header with `key_column` and `value_column` or by zero-based index with `key_column_index` and `value_column_index`.

### Lookup processor YAML reload [^collector-0157]

Set `reload_interval: 30s` on a `yaml` lookup source to reread it periodically. A failed reload keeps the previous data, and reload outcomes are recorded as `lookup_source_reloads` and `lookup_source_reload_failures`.

### Metrics Transform Summary metrics [^collector-0157]

When `aggregate_labels` or `aggregate_label_values` targets a Summary metric, the Metrics Transform processor now skips the operation and logs a warning while preserving the data points.

### Partitioning processor availability [^contrib-10]

In 0.164.0, `partitioning` ships in Contrib at alpha for logs, metrics, and traces. Use `otelcol.processor.partitioning.partitions` and `otelcol.processor.partitioning.key_evaluation.errors` to monitor partitions and key evaluation errors.

### Unroll processor stability [^contrib-11]

The `unroll` processor reaches beta in Contrib 0.166.0.


## OTTL, Transform, and Filter

### Filter and Transform processor error handling [^collector-0157]

The top-level `error_mode` default for `filter` and `transform` is permanently `ignore` as their `defaultErrorModeIgnore` gates reach stable. Set `error_mode: propagate` explicitly to preserve propagation and remove gate flags before 0.159.0.

### Filter processor feature gate removal [^contrib-10]

In 0.164.0, remove `processor.filter.defaultErrorModeIgnore` from the Collector's feature flags.

### OTTL Go API migrations [^contrib-10]

In 0.163.0, use keyed literals for `FunctionContext` and the `Standard*Getter` structs. Import `LambdaExpression`, `LambdaActivation`, `NewTestingLambdaExpression`, `SliceGetter`, `GetLiteralValues`, `GetScalarLiteralValues`, and `NewTestingSliceGetter` from `pkg/ottl/xottl`. Replace uses of the removed `LocalIdentifierDecl` and `LambdaExpression.Formals`.

### OTTL Go context and getter APIs [^contrib-09]

From 0.161.0, use `NewTransformContext` in place of `NewTransformContextPtr` in OTTL contexts. In 0.160.0, the OTTL `*LikeGetter` APIs return a value and a presence boolean, so switch pointer checks to the boolean result.

### OTTL dynamic map keys [^contrib-11]

In Contrib 0.165.0, enable `pkg.ottl.enableDynamicMapKeys` to use paths and converter expressions as map keys, for example `{ToUpperCase("key"): "value"}`.

### OTTL experimental converter imports [^contrib-09]

In 0.162.0, custom parsers can use `WithExperimentalConverters` from `pkg/ottl/xottl/ottlfuncs` to merge the lambda converters and `WithProfileConverters` from `pkg/ottl/contexts/xprofile/ottlfuncs` to merge `ProfileID`, as both leave `StandardFuncs` and `StandardConverters`. Profile context imports also move to `pkg/ottl/contexts/xprofile`.

### OTTL experimental functions and dynamic arguments [^contrib-10]

In 0.163.0, enable `pkg.ottl.functions.enableExperimental` to use experimental OTTL functions. The beta `pkg.ottl.functions.enableDynamicSliceArguments` gate controls passing a path or converter as a slice argument, including in `keep_keys` and `Concat`. Use a list for literal slice arguments, for example `keep_keys(attributes, ["http.method"])`, since a scalar literal now fails parsing.

### OTTL factory stability [^contrib-09]

The OTTL `Factory` interface adds `Experimental()` in 0.162.0. Use `WithExperimental` to declare that a function falls outside stability guarantees.

### OTTL lambda converters [^collector-0157]

OTTL adds `When` for conditional value selection, `MapKeys` for mapping keys, and `MapEach` for mapping values. `All` and `Any` test slice or map elements, `Filter` keeps matching values, `Find` returns the first matching value with an optional result mapper, and `Reduce` folds slice or map values into an accumulator.

### OTTL nil assignment and base64 decoding [^contrib-09]

Contrib 0.162.0 makes `ottl.set.allowNil` stable and permanently enabled. Replace the removed `Base64Decode` converter with calls such as `Decode(attributes["encoded"], "base64")`.

### OTTL slice arguments [^contrib-09]

`SliceGetter` accepts list literals or expressions resolving to slices, and `Concat` can take a slice-valued expression such as `Concat(attributes["parts"], ",")`. In 0.162.0, `SliceGetter.Range` returns `(bool, error)` with the boolean indicating a non-nil slice.

### OTTL span link context [^contrib-11]

Contrib 0.165.0 adds `ottlspanlink` in the experimental `pkg/ottl/contexts/xspanlink` module. Statements in this context can access `trace_id`, `span_id`, `trace_state`, `attributes`, `dropped_attributes_count`, and `flags` on each link.

### OTTL stable Go API [^contrib-09]

In 0.162.0, use factories or standard function registries for built-ins, whose implementations and argument structs are now private, and use `ParserCollection.Settings()` and `ParserCollection.ErrorMode()` in place of field access. Remove imports of the deleted `ottltest` package and drop the removed gate flags `ottl.PanicDuplicateName` and `ottl.contexts.enableOTelColContext`.

### OTTL stable signals [^contrib-10]

In 0.164.0, OTTL support for traces, metrics, and logs reaches stable. Remove the retired `ottl.set.allowNil` gate from the Collector's feature flags.

### OTTL time zones [^contrib-10]

In 0.163.0, a trailing strptime `%Z` in `Time` no longer implies UTC when the location argument is omitted. Pass the location explicitly if the conversion must use UTC.

### OTTL truncation marker [^collector-0157]

Pass the optional `truncation_marker` argument to append a marker to values truncated by `truncate_all`, as in `truncate_all(attributes, 128, truncation_marker="...")`.

### OTTL value handling and span-name transforms [^aug-stable]

OTTL supports `==`, `!=`, `<`, `<=`, `>`, and `>=` on `pcommon.Value`, and `ottl.set.allowNil` passes `nil` through to the assignment target in calls like `set(attributes["example"], nil)`. The Transform processor's `set_semconv_span_name()` supports Semantic Conventions 1.41.0 through 1.43.0.

### Transform processor Go statement configuration [^contrib-11]

In Contrib 0.166.0, use the exported `ContextStatements` and `ContextID` types in `transformprocessor` to populate statement fields on a factory-created `Config`.

### Transform processor configuration removal [^contrib-11]

Contrib 0.165.0 removes the deprecated `flatten_data` option from the `transform` processor configuration and Go API.

### Transform processor experimental functions [^contrib-11]

Contrib 0.165.0 introduces `processor.transform.enableExperimentalFunctions`. New Transform functions require this gate while experimental.

### Transform processor fallback span names [^contrib-11]

In Contrib 0.166.0, `set_semconv_span_name` uses `HTTP` for `_OTHER` HTTP methods. With `semconvVersion` 1.39.0 or later, it uses `rpc.system.name` for an `_OTHER` or missing RPC method and keeps an already qualified `rpc.method` without adding a service prefix.

### Transform processor log flattening [^contrib-10]

In 0.164.0, replace `flatten_data: true` with `flatten: {log: true}` on the `transform` processor.

### Transform processor profiles API [^contrib-11]

In Contrib 0.166.0, `processor.transform.enableProfiles` controls profiles support and defaults to enabled. Go callers must import `WithProfileFunctions` and `DefaultProfileFunctions` from the new `processor/transformprocessor/xtransformprocessor` module.

### Transform processor statement cache [^contrib-09]

Set `shared_cache: true` on a Transform processor statement list to share cached values across statement sets. In 0.162.0, each batch starts with a fresh cache.


## Resource detection and metadata enrichment

### AWS ECS Attributes processor ID [^collector-0157]

Replace `awsecsattributes` with `aws_ecs_attributes` in the processor configuration and in pipeline references. The old ID has been removed.

### ECS Attributes processor enrichment [^contrib-11]

In Contrib 0.165.0, `aws_ecs_attributes` enriches logs, metrics, traces, and profiles with ECS metadata.

### Kubernetes Attributes HPA metadata [^contrib-11]

In Contrib 0.166.0, the Kubernetes Attributes processor can extract labels and annotations from HorizontalPodAutoscalers.

### Kubernetes Attributes extraction [^contrib-09]

The Kubernetes Attributes processor can extract labels and annotations from CronJobs and ReplicaSets. It rejects duplicate `pod_association` rules even when their sources appear in different orders.

### Kubernetes Attributes kubelet metadata [^contrib-10]

In 0.164.0, `k8s_attributes` offers experimental opt-in polling of the kubelet `/pods` endpoint as a pod metadata source.

### Kubernetes Attributes processor defaults [^contrib-09]

Remove `deployment_name_from_replicaset` in 0.160.0 and migrate Collector self-metric queries to the new format enabled by `processor.k8sattributes.telemetry.enableNewFormatMetrics` and `processor.k8sattributes.telemetry.disableOldFormatMetrics`.

### Kubernetes Attributes semantic-convention defaults [^contrib-09]

In 0.161.0, logs, metrics, and traces reach stable, and the processor defaults to stable Kubernetes attribute names such as `k8s.pod.label.*`. Enable both old and new names during migration with `--feature-gates=-processor.k8sattributes.DontEmitV0K8sConventions,processor.k8sattributes.EmitV1K8sConventions`.

### Resource Detection Azure instance metadata [^contrib-11]

In Contrib 0.166.0, both `azure` and `aks` detectors bypass configured HTTP proxies for instance metadata. The Azure detector uses API version `2021-12-13`. AKS metadata requests time out after two seconds, and a response with no resource group name leaves `k8s.cluster.name` unset.

### Resource Detection Azure resource-group name [^contrib-11]

In Contrib 0.165.0, enable `processor.azuredetector.RenameResourceGroupAttribute` to switch the `azure` detector from `azure.resourcegroup.name` to `azure.resource_group.name`. The alpha gate defaults to off.

### Resource Detection Cloud Run task index [^contrib-11]

In Contrib 0.166.0, the `gcp` detector emits `gcp.cloud_run.job.task_index` as an integer. Update filters that compare it to a string.

### Resource Detection Consul metadata [^contrib-11]

In Contrib 0.166.0, the `consul` detector treats an unreadable `token_file` or invalid `address` as an error only when `fail_on_missing_metadata` is enabled. Missing node name, datacenter, or node ID yields a partial resource.

### Resource Detection EC2 metadata fallback [^contrib-10]

In 0.163.0, with `fail_on_missing_metadata: false`, the `ec2` detector returns an empty resource for an HTTP 404 on the instance identity document and omits `host.name` if hostname lookup fails. Other identity document errors propagate.

### Resource Detection ECS host metadata [^contrib-11]

In Contrib 0.166.0, the `ecs` detector supports optional EC2 host metadata lookup through AWS APIs when host attributes are enabled.

### Resource Detection EKS API routing [^contrib-10]

In 0.164.0, the EKS detector bypasses environment proxies for requests to the in-cluster Kubernetes API and accepts API server configuration for its connection.

### Resource Detection Kubernetes node metadata [^contrib-11]

In Contrib 0.165.0, opt in to `host.id` on `k8s_api` to use the node's `status.nodeInfo.machineID`. Outside Kubernetes, `eks`, `k8s_api`, and `kubeadm` start and return no attributes, with detection failing when `fail_on_missing_metadata` is enabled.

### Resource Detection OS attributes [^contrib-11]

In Contrib 0.165.0, the `system` and `docker` detectors report `os.type: zos` on z/OS in place of `z_os`. The `system` detector adds `os.build_id` and deprecates `os.build.id`.

### Resource Detection OpenShift region [^contrib-11]

In Contrib 0.165.0, enable `processor.resourcedetection.openshift.removeCloudNameRegion` to stop the `openshift` detector from reporting the Azure cloud environment or OpenStack `clouds.yaml` entry name as `cloud.region`.

### Resource Detection attribute migrations [^aug-stable]

For Elastic Beanstalk, enable `processor.resourcedetection.elasticbeanstalk.EmitV1DeploymentConventions` to emit `deployment.environment.name` and `deployment.id` alongside `deployment.environment` and `service.instance.id`, then also enable `processor.resourcedetection.elasticbeanstalk.DontEmitV0DeploymentConventions` to remove the old attributes. Enable `processor.resourcedetection.consul.prefixMetaAttributes` to emit Consul node metadata as `consul.meta.<key>`.

### Resource Detection coverage and retry [^aug-stable]

Resource Detection adds an Azure Container Apps detector and supports global retry configuration.

### Resource Detection detector build tags [^contrib-10]

In 0.163.0, custom builds can omit selected Resource Detection detectors using Go build tags such as `omit_detector_system`, `omit_detector_aws_ec2`, `omit_detector_gcp`, and `omit_detector_openstack_nova`.

### Resource Detection environment attribute decoding [^contrib-11]

In Contrib 0.166.0, the `env` detector preserves literal `+` characters in `OTEL_RESOURCE_ATTRIBUTES` values.

### Resource Detection environment attribute filters [^contrib-10]

In 0.164.0, configure `attributes.included` and `attributes.excluded` on the `env` detector to filter keys from `OTEL_RESOURCE_ATTRIBUTES`. Both lists support `*` and `?`, and exclusions apply after inclusions.

### Resource Detection on Azure and GKE [^contrib-09]

Resource Detection adds Azure App Service and Azure Functions detectors. On GKE, enabling `host.type` in the `gcp` detector makes a Compute API call that requires `compute.instances.get`.


## Sampling, trace grouping, and span analysis

### Adaptive Tail Sampling fingerprint output [^contrib-09]

Set `record_fingerprint: hash` for a deterministic 16-character SHA-256 prefix or `record_fingerprint: value` for the raw fingerprint. This opt-in setting writes `otelcol.processor.adaptive_tail_sampling.fingerprint` on kept spans, including late arrivals.

### Adaptive Tail Sampling fingerprint selectors [^contrib-09]

Replace `key_attributes` with `fingerprint_attributes` and qualify selectors, for example `resource.attributes["service.name"]` or `any.attributes["tenant"]`. Starting in 0.162.0 replace `root.attributes["http.route"]` with `root.span.attributes["http.route"]`, or use `root.resource`, `root.scope`, or `root.any` to read from other origins on spans matched by `root_span_condition`.

### Adaptive Tail Sampling fleet throughput [^contrib-10]

The `adaptive_tail_sampling` processor ships at alpha in Contrib 0.163.0 and adds `fleet_tracker`. Configure it to divide each `adaptive_throughput` rule's `goal_throughput` by the live Collector count. Contrib 0.164.0 provides the `redis_fleet_tracker` extension to report that count.

### Adaptive Tail Sampling key limits and cold start [^contrib-09]

In 0.162.0, `max_keys` defaults to `500` when omitted and explicit `0` allows unlimited keys. The `windowed` throughput sampler uses `initial_sampling_percentage` (default `10`) during cold start and for untracked fingerprints, including overflow beyond `max_keys`.

### Adaptive Tail Sampling processor migration [^contrib-09]

Contrib 0.160.0 replaces `dynamic_sampling` with `adaptive_tail_sampling` in configuration and pipeline references and renames `dynamic_percentage` and `dynamic_throughput` to `adaptive_percentage` and `adaptive_throughput`. Update the metric prefix to `otelcol_processor_adaptive_tail_sampling_`, the span attribute prefix to `otelcol.processor.adaptive_tail_sampling.`, and the Go module suffix to `processor/adaptivetailsamplingprocessor`.

### Adaptive Tail Sampling sampler configuration [^contrib-09]

Use `probabilistic` for `deterministic`, `adaptive_percentage` for `ema_dynamic`, and `adaptive_throughput` for `ema_throughput` and `windowed_throughput`, choosing `algorithm: ema` (default) or `algorithm: windowed`. Migrate `goal_sampling_percentage` to `goal_percentage` and `goal_throughput_per_sec` to `goal_throughput`, which is measured in spans per second for per-trace decisions.

### Adaptive Tail Sampling span buffering [^contrib-09]

The processor decides a trace immediately at `span_limit` (default `10000`) and applies the cached decision to later spans. Set `span_limit: 0` to remove the per-trace cap.

### Dynamic Sampling rule names and shutdown [^aug-stable]

Rename custom `dynamic_sampling` rules starting with `_`, which is reserved for internal labels, and update decision metric filters from `unmatched` to `_unmatched`. On shutdown the processor evaluates pending traces with the spans seen so far, forwards the traces it keeps, and counts new decisions with `trigger="shutdown"`.

### Dynamic Sampling tracestate [^collector-0157]

The `dynamic_sampling` processor uses the incoming `ot` tracestate entry's `rv` for randomness when present and the trace ID otherwise. It composes the upstream `th` with its local sampling probability using `min(upstream probability, 1/rate)` and emits the effective threshold.

### Group by Trace service emission [^contrib-10]

In 0.163.0, set `emit_strategy: service` on `groupbytrace` to emit groups of spans from the same service within a trace.

### Probabilistic Sampler processor counts [^contrib-10]

In 0.164.0, the `probabilistic_sampler` processor adds `otelcol_processor_probabilistic_sampler_count_spans_processed` and deprecates `otelcol_processor_probabilistic_sampler_count_traces_sampled`. The deprecated metric is available during migration.

### Rolling Span Latency processor availability [^contrib-10]

In 0.163.0, `rolling_span_latency` reaches alpha and ships in the Contrib distribution.

### Rolling Span Latency processor scope [^contrib-11]

In Contrib 0.165.0, set `span_kinds` to restrict the span kinds tracked and labeled, and `always_include_root_spans` to include root spans in the analysis.

### Span Pruning byte counters [^collector-0157]

Set `enable_bytes_metrics: true` on the `span_pruning` processor to emit the `bytes_received`, `bytes_emitted`, `bytes_processed_input`, and `bytes_processed_output` counters.

### Span Pruning processor ID [^collector-0157]

Use `span_pruning` for the Span Pruning processor. `spanpruning` is a deprecated alias.

### Span Pruning processor duration transform [^contrib-11]

In Contrib 0.166.0, configure `outlier_analysis.duration_transform` to measure outlier spread on log durations.

### Span Pruning processor exemplar sampling [^contrib-09]

Span Pruning can keep random exemplar subtrees alongside the summary span. It samples `ceil(precision_multiplier * sqrt(N))` spans from each top-level aggregation group and updates their sampling threshold for adjusted counts.

### Tail Sampling latency threshold [^collector-0157]

For the Tail Sampling latency policy, `threshold_ms` is an exclusive lower bound when `upper_threshold_ms` is omitted. A trace whose duration equals `threshold_ms` falls outside the policy.

### Tail Sampling sharding [^aug-stable]

Set `num_shards` above its default of `1` to shard by trace ID. The processor divides `num_traces`, `expected_new_traces_per_sec`, decision-cache sizes, and policy rates across shards, with the full `burst_capacity` available per shard.

### Tail Sampling tracestate [^collector-0157]

Enable the alpha gate `processor.tailsamplingprocessor.usetracestate` to make the `probabilistic` policy use W3C tracestate randomness. The processor rewrites outgoing `th` to the effective threshold across matched policies.

### Tail Sampling tracestate policies [^contrib-09]

The Tail Sampling processor adds tracestate support for `rate_limiting` and `bytes_limiting`. In 0.162.0, late spans of sampled traces receive the threshold from the original decision.


## Signing, verification, and redaction

### Redaction processor masking configuration [^contrib-11]

In Contrib 0.165.0, set `masking_string` to customize the redaction mask. FIPS 140-3 mode rejects `hash_function: md5` and `hash_function: sha1` during configuration validation.

### Redaction processor summaries in chained pipelines [^contrib-10]

In 0.163.0, `summary: debug` or `summary: info` protects existing summary attributes. Allowed and ignored summaries are recalculated at each stage, while redacted and masked summaries accumulate. With the default unset `summary`, a stage using `allow_all_keys: false` keeps upstream summary attributes only if they are in `allowed_keys`. Matching keys inside a log body are treated as ordinary body data.

### Signing processor canonical payload [^contrib-09]

The signed payload includes structured bodies from 0.161.0. The 0.162.0 format invalidates earlier signatures by encoding timestamps and integers as decimal strings, wrapping attribute scalars in type-tagged objects such as `{"intValue":"123"}`, and omitting severity number and text.

### Signing processor key material and output [^contrib-09]

The Signing processor writes a base64 signature to `audit.integrity.value` and publishes `audit.integrity.algorithm` and `audit.integrity.certificate` as resource attributes. It accepts key material from a file, environment variables, a Kubernetes Secret, or an OpenBao/Vault KV secret and sets `audit.integrity.signer` to `collector` in 0.162.0.

### Signing processor traces [^contrib-11]

In Contrib 0.166.0, the `signing` processor can sign spans individually, using the same JSON Canonicalization Scheme and algorithms as its log signatures.

### Verify processor log integrity [^contrib-11]

Contrib 0.165.0 adds cryptographic verification of log records through the `verify` processor. Contrib 0.166.0 also allows its key material to come from Kubernetes Secrets and OpenBao.

## Source batch attributions

[^aug-stable]: `2026-08-stable`.
[^collector-0157]: `collector-0.157.0`.
[^contrib-09]: `2026-09-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^contrib-10]: `2026-10-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^contrib-11]: `2026-11-open-telemetry-opentelemetry-collector-contrib-release-notes`.
