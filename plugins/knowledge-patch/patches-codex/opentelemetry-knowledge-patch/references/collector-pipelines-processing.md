# Collector Pipelines and Processing

## Component IDs and support

### AWS ECS Attributes processor ID[^b2]

Replace `awsecsattributes` with `aws_ecs_attributes` in the processor configuration and in pipeline references. The old ID has been removed.

### Partitioning processor availability[^b9]

In 0.164.0, `partitioning` ships in Contrib at alpha for logs, metrics, and traces. Use `otelcol.processor.partitioning.partitions` and `otelcol.processor.partitioning.key_evaluation.errors` to monitor partitions and key evaluation errors.

### Unroll processor stability[^b14]

The `unroll` processor reaches beta in Contrib 0.166.0.

## Error handling and routing

### Failover connector configuration[^b2]

Remove the deprecated `retry_gap` and `max_retries` fields from `failover` connector configurations.

### Routing connector error handling[^b2][^b14]

The default `error_mode` is now `ignore` as `connector.routing.defaultErrorModeIgnore` moves to beta. Use `--feature-gates=-connector.routing.defaultErrorModeIgnore` to restore the `propagate` default.

In Contrib 0.165.0, `connector.routing.defaultErrorModeIgnore` reaches stable. Remove any flag disabling it and set `error_mode: propagate` on the connector to override its default.

### Filter and Transform processor error handling[^b2]

The top-level `error_mode` default for `filter` and `transform` is permanently `ignore` as their `defaultErrorModeIgnore` gates reach stable. Set `error_mode: propagate` explicitly to preserve propagation and remove gate flags before 0.159.0.

### Signal to Metrics connector error handling[^b7]

The `signal_to_metrics` connector defaults to `error_mode: ignore` in 0.162.0. Set `error_mode: propagate` to retain propagation.

### Failover connector error matching[^b7]

The Failover connector can use `condition.error.contains` to select failover based on returned errors.

### Failover connector error validation[^b9]

In 0.163.0, `condition.error.contains` must be a list of non-empty strings. With the condition configured, only a matching downstream error triggers failover.

### Routing connector startup validation[^b9]

In 0.163.0, `routing` parses OTTL conditions and statements during configuration, so invalid expressions are reported at startup.

### Filter processor feature gate removal[^b9]

In 0.164.0, remove `processor.filter.defaultErrorModeIgnore` from the Collector's feature flags.

## Adaptive Tail Sampling

### Dynamic Sampling rule names and shutdown[^b1]

Rename custom `dynamic_sampling` rules starting with `_`, which is reserved for internal labels, and update decision metric filters from `unmatched` to `_unmatched`. On shutdown the processor evaluates pending traces with the spans seen so far, forwards the traces it keeps, and counts new decisions with `trigger="shutdown"`.

### Dynamic Sampling tracestate[^b2]

The `dynamic_sampling` processor uses the incoming `ot` tracestate entry's `rv` for randomness when present and the trace ID otherwise. It composes the upstream `th` with its local sampling probability using `min(upstream probability, 1/rate)` and emits the effective threshold.

### Adaptive Tail Sampling processor migration[^b7]

Contrib 0.160.0 replaces `dynamic_sampling` with `adaptive_tail_sampling` in configuration and pipeline references and renames `dynamic_percentage` and `dynamic_throughput` to `adaptive_percentage` and `adaptive_throughput`. Update the metric prefix to `otelcol_processor_adaptive_tail_sampling_`, the span attribute prefix to `otelcol.processor.adaptive_tail_sampling.`, and the Go module suffix to `processor/adaptivetailsamplingprocessor`.

### Adaptive Tail Sampling sampler configuration[^b7]

Use `probabilistic` for `deterministic`, `adaptive_percentage` for `ema_dynamic`, and `adaptive_throughput` for `ema_throughput` and `windowed_throughput`, choosing `algorithm: ema` (default) or `algorithm: windowed`. Migrate `goal_sampling_percentage` to `goal_percentage` and `goal_throughput_per_sec` to `goal_throughput`, which is measured in spans per second for per-trace decisions.

### Adaptive Tail Sampling fingerprint selectors[^b7]

Replace `key_attributes` with `fingerprint_attributes` and qualify selectors, for example `resource.attributes["service.name"]` or `any.attributes["tenant"]`. Starting in 0.162.0 replace `root.attributes["http.route"]` with `root.span.attributes["http.route"]`, or use `root.resource`, `root.scope`, or `root.any` to read from other origins on spans matched by `root_span_condition`.

### Adaptive Tail Sampling span buffering[^b7]

The processor decides a trace immediately at `span_limit` (default `10000`) and applies the cached decision to later spans. Set `span_limit: 0` to remove the per-trace cap.

### Adaptive Tail Sampling key limits and cold start[^b7]

In 0.162.0, `max_keys` defaults to `500` when omitted and explicit `0` allows unlimited keys. The `windowed` throughput sampler uses `initial_sampling_percentage` (default `10`) during cold start and for untracked fingerprints, including overflow beyond `max_keys`.

### Adaptive Tail Sampling fingerprint output[^b7]

Set `record_fingerprint: hash` for a deterministic 16-character SHA-256 prefix or `record_fingerprint: value` for the raw fingerprint. This opt-in setting writes `otelcol.processor.adaptive_tail_sampling.fingerprint` on kept spans, including late arrivals.

### Adaptive Tail Sampling fleet throughput[^b9]

The `adaptive_tail_sampling` processor ships at alpha in Contrib 0.163.0 and adds `fleet_tracker`. Configure it to divide each `adaptive_throughput` rule's `goal_throughput` by the live Collector count. Contrib 0.164.0 provides the `redis_fleet_tracker` extension to report that count.

## Tail Sampling and trace grouping

### Tail Sampling sharding[^b1]

Set `num_shards` above its default of `1` to shard by trace ID. The processor divides `num_traces`, `expected_new_traces_per_sec`, decision-cache sizes, and policy rates across shards, with the full `burst_capacity` available per shard.

### Tail Sampling tracestate[^b2]

Enable the alpha gate `processor.tailsamplingprocessor.usetracestate` to make the `probabilistic` policy use W3C tracestate randomness. The processor rewrites outgoing `th` to the effective threshold across matched policies.

### Tail Sampling latency threshold[^b2]

For the Tail Sampling latency policy, `threshold_ms` is an exclusive lower bound when `upper_threshold_ms` is omitted. A trace whose duration equals `threshold_ms` falls outside the policy.

### Tail Sampling tracestate policies[^b7]

The Tail Sampling processor adds tracestate support for `rate_limiting` and `bytes_limiting`. In 0.162.0, late spans of sampled traces receive the threshold from the original decision.

### Group by Trace service emission[^b9]

In 0.163.0, set `emit_strategy: service` on `groupbytrace` to emit groups of spans from the same service within a trace.

## Span Pruning and latency analysis

### Span Pruning processor ID[^b2]

Use `span_pruning` for the Span Pruning processor. `spanpruning` is a deprecated alias.

### Span Pruning byte counters[^b2]

Set `enable_bytes_metrics: true` on the `span_pruning` processor to emit the `bytes_received`, `bytes_emitted`, `bytes_processed_input`, and `bytes_processed_output` counters.

### Span Pruning processor exemplar sampling[^b7]

Span Pruning can keep random exemplar subtrees alongside the summary span. It samples `ceil(precision_multiplier * sqrt(N))` spans from each top-level aggregation group and updates their sampling threshold for adjusted counts.

### Rolling Span Latency processor[^b9][^b14]

In 0.163.0, `rolling_span_latency` reaches alpha and ships in the Contrib distribution.

In Contrib 0.165.0, set `span_kinds` to restrict the span kinds tracked and labeled, and `always_include_root_spans` to include root spans in the analysis.

### Span Pruning processor duration transform[^b14]

In Contrib 0.166.0, configure `outlier_analysis.duration_transform` to measure outlier spread on log durations.

## Span Metrics and other connectors

### Exceptions connector signal routes[^b7]

The Exceptions connector adds `logs_to_logs` and `logs_to_metrics` in 0.162.0. Its `traces_to_logs` route emits exception LogEvents with `event.name`, the required `exception.*` attributes, and the source resource attributes.

### Grafana Cloud connector host identifiers[^b7]

In 0.162.0, the Grafana Cloud connector defaults to `host_identifiers: ["k8s.node.name", "host.id", "k8s.node.uid"]` so telemetry sources can count the same node once.

### Service Graph connector dimensions[^b9]

In 0.163.0, `service_graph` recognizes `peer.service.name`, `db.namespace`, and `db.system.name` alongside legacy keys when deriving peer and database dimensions. In 0.164.0, remove the retired `connector.servicegraph.virtualNode` gate from the Collector's feature flags.

### Service Graph connector latency gates[^b14]

Contrib 0.165.0 removes `connector.servicegraph.legacyLatencyMetricNames` and `connector.servicegraph.legacyLatencyUnitMs`. Remove both from the Collector's feature flags.

### Span Metrics connector delta timestamp cache[^b14]

In Contrib 0.165.0, the delta timestamp cache distinguishes resources with matching dimensions. The default `metric_timestamp_cache_size` is ten times `resource_metrics_cache_size`, with a minimum of 1,000, so review an explicit cache size when many resources share dimensions.

### Span Metrics connector self time[^b14]

In Contrib 0.166.0, set `histogram.self_time: true` on `span_metrics` to emit `traces.span.metrics.duration_self_time` using the duration histogram's unit, buckets, and dimensions. Put `groupbytrace` upstream so each batch has complete traces. The connector subtracts merged direct-child time from each parent span and emits self-time values only for complete traces.

```yaml
connectors:
  span_metrics:
    histogram:
      self_time: true
```

### Span Metrics connector initial histogram points[^b14]

In Contrib 0.166.0, a new or recreated cumulative duration histogram series first reports zero count, sum, and buckets. The accumulated observations and their exemplars appear on the next flush. Calls exemplars likewise follow the first point that reports their observations.

## Transform processor

### Transform processor statement cache[^b7]

Set `shared_cache: true` on a Transform processor statement list to share cached values across statement sets. In 0.162.0, each batch starts with a fresh cache.

### Transform processor log flattening[^b9][^b14]

In 0.164.0, replace `flatten_data: true` with `flatten: {log: true}` on the `transform` processor.

Contrib 0.165.0 removes the deprecated `flatten_data` option from the `transform` processor configuration and Go API.

### Transform processor experimental functions[^b14]

Contrib 0.165.0 introduces `processor.transform.enableExperimentalFunctions`. New Transform functions require this gate while experimental.

### Transform processor profiles API[^b14]

In Contrib 0.166.0, `processor.transform.enableProfiles` controls profiles support and defaults to enabled. Go callers must import `WithProfileFunctions` and `DefaultProfileFunctions` from the new `processor/transformprocessor/xtransformprocessor` module.

### Transform processor fallback span names[^b14]

In Contrib 0.166.0, `set_semconv_span_name` uses `HTTP` for `_OTHER` HTTP methods. With `semconvVersion` 1.39.0 or later, it uses `rpc.system.name` for an `_OTHER` or missing RPC method and keeps an already qualified `rpc.method` without adding a service prefix.

### Transform processor Go statement configuration[^b14]

In Contrib 0.166.0, use the exported `ContextStatements` and `ContextID` types in `transformprocessor` to populate statement fields on a factory-created `Config`.

## OTTL expressions and Go APIs

### OTTL value handling and span-name transforms[^b1]

OTTL supports `==`, `!=`, `<`, `<=`, `>`, and `>=` on `pcommon.Value`, and `ottl.set.allowNil` passes `nil` through to the assignment target in calls like `set(attributes["example"], nil)`. The Transform processor's `set_semconv_span_name()` supports Semantic Conventions 1.41.0 through 1.43.0.

### OTTL lambda converters[^b2]

OTTL adds `When` for conditional value selection, `MapKeys` for mapping keys, and `MapEach` for mapping values. `All` and `Any` test slice or map elements, `Filter` keeps matching values, `Find` returns the first matching value with an optional result mapper, and `Reduce` folds slice or map values into an accumulator.

### OTTL truncation marker[^b2]

Pass the optional `truncation_marker` argument to append a marker to values truncated by `truncate_all`, as in `truncate_all(attributes, 128, truncation_marker="...")`.

### OTTL nil assignment, decoding, and signal stability[^b7][^b9]

Contrib 0.162.0 makes `ottl.set.allowNil` stable and permanently enabled. Replace the removed `Base64Decode` converter with calls such as `Decode(attributes["encoded"], "base64")`.

In 0.164.0, OTTL support for traces, metrics, and logs reaches stable. Remove the retired `ottl.set.allowNil` gate from the Collector's feature flags.

### OTTL Go context and getter APIs[^b7]

From 0.161.0, use `NewTransformContext` in place of `NewTransformContextPtr` in OTTL contexts. In 0.160.0, the OTTL `*LikeGetter` APIs return a value and a presence boolean, so switch pointer checks to the boolean result.

### OTTL slice arguments[^b7]

`SliceGetter` accepts list literals or expressions resolving to slices, and `Concat` can take a slice-valued expression such as `Concat(attributes["parts"], ",")`. In 0.162.0, `SliceGetter.Range` returns `(bool, error)` with the boolean indicating a non-nil slice.

### OTTL stable Go API[^b7]

In 0.162.0, use factories or standard function registries for built-ins, whose implementations and argument structs are now private, and use `ParserCollection.Settings()` and `ParserCollection.ErrorMode()` in place of field access. Remove imports of the deleted `ottltest` package and drop the removed gate flags `ottl.PanicDuplicateName` and `ottl.contexts.enableOTelColContext`.

### OTTL factory stability[^b7]

The OTTL `Factory` interface adds `Experimental()` in 0.162.0. Use `WithExperimental` to declare that a function falls outside stability guarantees.

### OTTL experimental converter imports[^b7]

In 0.162.0, custom parsers can use `WithExperimentalConverters` from `pkg/ottl/xottl/ottlfuncs` to merge the lambda converters and `WithProfileConverters` from `pkg/ottl/contexts/xprofile/ottlfuncs` to merge `ProfileID`, as both leave `StandardFuncs` and `StandardConverters`. Profile context imports also move to `pkg/ottl/contexts/xprofile`.

### OTTL experimental functions and dynamic arguments[^b9]

In 0.163.0, enable `pkg.ottl.functions.enableExperimental` to use experimental OTTL functions. The beta `pkg.ottl.functions.enableDynamicSliceArguments` gate controls passing a path or converter as a slice argument, including in `keep_keys` and `Concat`. Use a list for literal slice arguments, for example `keep_keys(attributes, ["http.method"])`, since a scalar literal now fails parsing.

### OTTL Go API migrations[^b9]

In 0.163.0, use keyed literals for `FunctionContext` and the `Standard*Getter` structs. Import `LambdaExpression`, `LambdaActivation`, `NewTestingLambdaExpression`, `SliceGetter`, `GetLiteralValues`, `GetScalarLiteralValues`, and `NewTestingSliceGetter` from `pkg/ottl/xottl`. Replace uses of the removed `LocalIdentifierDecl` and `LambdaExpression.Formals`.

### OTTL time zones[^b9]

In 0.163.0, a trailing strptime `%Z` in `Time` no longer implies UTC when the location argument is omitted. Pass the location explicitly if the conversion must use UTC.

### OTTL dynamic map keys[^b14]

In Contrib 0.165.0, enable `pkg.ottl.enableDynamicMapKeys` to use paths and converter expressions as map keys, for example `{ToUpperCase("key"): "value"}`.

### OTTL span link context[^b14]

Contrib 0.165.0 adds `ottlspanlink` in the experimental `pkg/ottl/contexts/xspanlink` module. Statements in this context can access `trace_id`, `span_id`, `trace_state`, `attributes`, `dropped_attributes_count`, and `flags` on each link.

## Kubernetes and ECS enrichment

### Kubernetes Attributes processor defaults[^b7]

Remove `deployment_name_from_replicaset` in 0.160.0 and migrate Collector self-metric queries to the new format enabled by `processor.k8sattributes.telemetry.enableNewFormatMetrics` and `processor.k8sattributes.telemetry.disableOldFormatMetrics`.

### Kubernetes Attributes semantic-convention defaults[^b7]

In 0.161.0, logs, metrics, and traces reach stable, and the processor defaults to stable Kubernetes attribute names such as `k8s.pod.label.*`. Enable both old and new names during migration with `--feature-gates=-processor.k8sattributes.DontEmitV0K8sConventions,processor.k8sattributes.EmitV1K8sConventions`.

### Kubernetes Attributes extraction[^b7]

The Kubernetes Attributes processor can extract labels and annotations from CronJobs and ReplicaSets. It rejects duplicate `pod_association` rules even when their sources appear in different orders.

### Kubernetes Attributes kubelet metadata[^b9]

In 0.164.0, `k8s_attributes` offers experimental opt-in polling of the kubelet `/pods` endpoint as a pod metadata source.

### ECS Attributes processor enrichment[^b14]

In Contrib 0.165.0, `aws_ecs_attributes` enriches logs, metrics, traces, and profiles with ECS metadata.

### Kubernetes Attributes HPA metadata[^b14]

In Contrib 0.166.0, the Kubernetes Attributes processor can extract labels and annotations from HorizontalPodAutoscalers.

## Resource Detection

### Resource Detection attribute migrations[^b1]

For Elastic Beanstalk, enable `processor.resourcedetection.elasticbeanstalk.EmitV1DeploymentConventions` to emit `deployment.environment.name` and `deployment.id` alongside `deployment.environment` and `service.instance.id`, then also enable `processor.resourcedetection.elasticbeanstalk.DontEmitV0DeploymentConventions` to remove the old attributes. Enable `processor.resourcedetection.consul.prefixMetaAttributes` to emit Consul node metadata as `consul.meta.<key>`.

### Resource Detection coverage and retry[^b1]

Resource Detection adds an Azure Container Apps detector and supports global retry configuration.

### Resource Detection on Azure and GKE[^b7]

Resource Detection adds Azure App Service and Azure Functions detectors. On GKE, enabling `host.type` in the `gcp` detector makes a Compute API call that requires `compute.instances.get`.

### Resource Detection detector build tags[^b9]

In 0.163.0, custom builds can omit selected Resource Detection detectors using Go build tags such as `omit_detector_system`, `omit_detector_aws_ec2`, `omit_detector_gcp`, and `omit_detector_openstack_nova`.

### Resource Detection EC2 metadata fallback[^b9]

In 0.163.0, with `fail_on_missing_metadata: false`, the `ec2` detector returns an empty resource for an HTTP 404 on the instance identity document and omits `host.name` if hostname lookup fails. Other identity document errors propagate.

### Resource Detection environment attribute filters[^b9]

In 0.164.0, configure `attributes.included` and `attributes.excluded` on the `env` detector to filter keys from `OTEL_RESOURCE_ATTRIBUTES`. Both lists support `*` and `?`, and exclusions apply after inclusions.

### Resource Detection EKS API routing[^b9]

In 0.164.0, the EKS detector bypasses environment proxies for requests to the in-cluster Kubernetes API and accepts API server configuration for its connection.

### Resource Detection OS attributes[^b14]

In Contrib 0.165.0, the `system` and `docker` detectors report `os.type: zos` on z/OS in place of `z_os`. The `system` detector adds `os.build_id` and deprecates `os.build.id`.

### Resource Detection Azure resource-group name[^b14]

In Contrib 0.165.0, enable `processor.azuredetector.RenameResourceGroupAttribute` to switch the `azure` detector from `azure.resourcegroup.name` to `azure.resource_group.name`. The alpha gate defaults to off.

### Resource Detection Kubernetes node metadata[^b14]

In Contrib 0.165.0, opt in to `host.id` on `k8s_api` to use the node's `status.nodeInfo.machineID`. Outside Kubernetes, `eks`, `k8s_api`, and `kubeadm` start and return no attributes, with detection failing when `fail_on_missing_metadata` is enabled.

### Resource Detection OpenShift region[^b14]

In Contrib 0.165.0, enable `processor.resourcedetection.openshift.removeCloudNameRegion` to stop the `openshift` detector from reporting the Azure cloud environment or OpenStack `clouds.yaml` entry name as `cloud.region`.

### Resource Detection Cloud Run task index[^b14]

In Contrib 0.166.0, the `gcp` detector emits `gcp.cloud_run.job.task_index` as an integer. Update filters that compare it to a string.

### Resource Detection Azure instance metadata[^b14]

In Contrib 0.166.0, both `azure` and `aks` detectors bypass configured HTTP proxies for instance metadata. The Azure detector uses API version `2021-12-13`. AKS metadata requests time out after two seconds, and a response with no resource group name leaves `k8s.cluster.name` unset.

### Resource Detection Consul metadata[^b14]

In Contrib 0.166.0, the `consul` detector treats an unreadable `token_file` or invalid `address` as an error only when `fail_on_missing_metadata` is enabled. Missing node name, datacenter, or node ID yields a partial resource.

### Resource Detection environment attribute decoding[^b14]

In Contrib 0.166.0, the `env` detector preserves literal `+` characters in `OTEL_RESOURCE_ATTRIBUTES` values.

### Resource Detection ECS host metadata[^b14]

In Contrib 0.166.0, the `ecs` detector supports optional EC2 host metadata lookup through AWS APIs when host attributes are enabled.

## Signing, verification, and redaction

### Signing processor key material and output[^b7]

The Signing processor writes a base64 signature to `audit.integrity.value` and publishes `audit.integrity.algorithm` and `audit.integrity.certificate` as resource attributes. It accepts key material from a file, environment variables, a Kubernetes Secret, or an OpenBao/Vault KV secret and sets `audit.integrity.signer` to `collector` in 0.162.0.

### Signing processor canonical payload[^b7]

The signed payload includes structured bodies from 0.161.0. The 0.162.0 format invalidates earlier signatures by encoding timestamps and integers as decimal strings, wrapping attribute scalars in type-tagged objects such as `{"intValue":"123"}`, and omitting severity number and text.

### Redaction processor summaries in chained pipelines[^b9]

In 0.163.0, `summary: debug` or `summary: info` protects existing summary attributes. Allowed and ignored summaries are recalculated at each stage, while redacted and masked summaries accumulate. With the default unset `summary`, a stage using `allow_all_keys: false` keeps upstream summary attributes only if they are in `allowed_keys`. Matching keys inside a log body are treated as ordinary body data.

### Redaction processor masking configuration[^b14]

In Contrib 0.165.0, set `masking_string` to customize the redaction mask. FIPS 140-3 mode rejects `hash_function: md5` and `hash_function: sha1` during configuration validation.

### Verify processor log integrity[^b14]

Contrib 0.165.0 adds cryptographic verification of log records through the `verify` processor. Contrib 0.166.0 also allows its key material to come from Kubernetes Secrets and OpenBao.

### Signing processor traces[^b14]

In Contrib 0.166.0, the `signing` processor can sign spans individually, using the same JSON Canonicalization Scheme and algorithms as its log signatures.

## Log parsing, deduplication, and lookup

### Drain processor template parameters[^b2]

Set `extract_parameters: true` to write the tokens matched by `<*>` placeholders to a string slice attribute, `log.record.template.params` by default. Entries follow the template's placeholder order.

### Lookup processor YAML reload[^b2]

Set `reload_interval: 30s` on a `yaml` lookup source to reread it periodically. A failed reload keeps the previous data, and reload outcomes are recorded as `lookup_source_reloads` and `lookup_source_reload_failures`.

### Lookup processor CSV source[^b2]

The `csv` source supports scalar or whole-row map values and optional reload via `reload_interval`. Select columns by header with `key_column` and `value_column` or by zero-based index with `key_column_index` and `value_column_index`.

### Stanza TCP input authentication[^b7]

The `tcp_input` operator and receivers built on it, including TCP Log and Syslog, accept a server auth extension through `auth.authenticator`. Each accepted connection is authenticated before logs are read, and a failed authentication closes the connection.

### Drain processor startup validation[^b9]

In 0.164.0, `drain` requires positive `max_node_children`, nonnegative `max_clusters`, and a non-empty `template_attribute`. It also requires a non-empty `wildcards_attribute` when `emit_wildcards` is enabled and a non-empty `parameter_key_prefix` when `masking_rules` are configured.

### Stanza default instrumentation scope[^b9]

In 0.163.0, the beta `pkg.stanza.addDefaultScopeName` gate supplies a default instrumentation scope name and version for Stanza log entries with an unset scope name.

### Stanza Collector log parser[^b14]

In Contrib 0.165.0, use the `otelcol` Stanza operator to parse Collector self-logs. It promotes `ts`, `level`, `msg`, and `resource` to the log record's timestamp, severity, body, and resource.

### Log Dedup timestamp modes[^b14]

In Contrib 0.165.0, the default `timestamp_mode: aggregated` stamps the emitted record at export and adds `first_event_timestamp`. Set `timestamp_mode: preserved` to keep the first received log's timestamp on the aggregated record. Both modes add `last_event_timestamp` from the last log received in the window.

### Stanza parser input removal[^b14]

In Contrib 0.166.0, use `drop_field` on a Stanza parser to delete the parsed source field after extracting its contents.

## Metric processing and memory limits

### Cumulative to Delta processor ID[^b2]

Use `cumulative_to_delta` for the Cumulative to Delta processor. `cumulativetodelta` is a deprecated alias.

### Metrics Transform Summary metrics[^b2]

When `aggregate_labels` or `aggregate_label_values` targets a Summary metric, the Metrics Transform processor now skips the operation and logs a warning while preserving the data points.

### Queue Batch processor ID[^b6]

Rename `queuebatch` to `queue_batch` in the processor configuration and pipeline references for Collector 0.162.0.

### Interval processor delta metrics[^b7]

The `interval` processor supports delta-temporality metrics in 0.162.0.

### Probabilistic Sampler processor counts[^b9]

In 0.164.0, the `probabilistic_sampler` processor adds `otelcol_processor_probabilistic_sampler_count_spans_processed` and deprecates `otelcol_processor_probabilistic_sampler_count_traces_sampled`. The deprecated metric is available during migration.

### Cumulative to Delta stream identity[^b9]

In 0.164.0, `cumulative_to_delta` distinguishes streams that differ in instrumentation scope attributes, so those streams have independent delta state.

### Memory Limiter forced garbage collection[^b12]

In Collector 0.165.0, disable forced garbage collection by placing this setting inside the `memory_limiter` processor configuration.

```yaml
garbage_collector:
  enabled: false
```

### Queue Batch processor stability and metrics[^b12]

Collector 0.165.0 promotes `queue_batch` to beta for traces, metrics, and logs and to alpha for profiles. The processor reports its queue and batch telemetry as processor metrics.

## Source attributions

[^b1]: `2026-08-stable`.
[^b2]: `collector-0.157.0`.
[^b6]: `2026-09-open-telemetry-opentelemetry-collector-release-notes`.
[^b7]: `2026-09-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^b9]: `2026-10-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^b12]: `2026-11-open-telemetry-opentelemetry-collector-release-notes`.
[^b14]: `2026-11-open-telemetry-opentelemetry-collector-contrib-release-notes`.
