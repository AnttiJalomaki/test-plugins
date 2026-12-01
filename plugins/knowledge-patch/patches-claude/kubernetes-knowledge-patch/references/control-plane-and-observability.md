# Control Plane and Observability

## Component startup and configuration migration

### Removed API server cloud flags

(`kubernetes-1.33.0-changelog-1.33-part-002`)

Remove `--cloud-provider` and `--cloud-config` from kube-apiserver arguments. Remove the retired `DisableCloudProviders` and `DisableKubeletCloudCredentialProviders` gates from component configuration.

### Feature gate dependencies at startup

(`kubernetes-1.35.0-changelog-1.35-part-001`)

Components reject configurations that enable a feature while leaving one of its dependencies disabled. If you set `AllAlpha=true`, explicitly enable any required beta gates that default to off, or enable them with `AllBeta=true`.

### Minimum compatibility version flag

(`kubernetes-1.35.0-changelog-1.35-part-001`)

`kube-apiserver`, `kube-controller-manager`, and `kube-scheduler` accept `--min-compatibility-version` to set their minimum compatibility version.

### Removed component feature gates

(`kubernetes-1.35.0-changelog-1.35-part-002`)

Remove `SizeMemoryBackedVolumes` and `ComponentSLIs` from explicit feature-gate settings. Both gates have been removed after graduation.

### Removed feature gates

(`2026-08-kubernetes-release-notes-2`)

Remove `RetryGenerateName`, `BtreeWatchCache`, `OrderedNamespaceDeletion`, `StreamingCollectionEncodingToJSON`, `StreamingCollectionEncodingToProtobuf`, `APIServerTracing`, `ResilientWatchCacheInitialization`, and `ConsistentListFromCache` from v1.37 feature-gate settings. The v1.37 removal also includes `RelaxedDNSSearchValidation`, `PreventStaticPodAPIReferences`, and `SidecarContainers`.

### Removed controller-manager service sync flag

(`2026-08-kubernetes-release-notes-2`)

Remove `--concurrent-service-syncs` from kube-controller-manager arguments before upgrading. The flag had been a no-op since v1.31.

### Removed API server watch-cache option

(`2026-08-kubernetes-release-notes-2`)

Remove `DefaultWatchCacheSize` from initializers for `k8s.io/apiserver/pkg/server/options.EtcdOptions`.

### Cloud node monitor configuration

(`2026-08-kubernetes-release-notes-1`)

Replace `KubeCloudSharedConfiguration.NodeSyncPeriod` with `CloudControllerManagerConfiguration.NodeLifecycleController.NodeMonitorPeriod`.

### Log flush interval validation

(`kubernetes-1.35.0-changelog-1.35-part-002`)

Component log configuration requires a positive `--log-flush-frequency`. An invalid interval returns a configuration error at startup.

## API server availability and mixed-version operation

### Mixed-version peer proxy and aggregated discovery

**Mixed-version API server proxy (beta)** (`1.36`)

During a mixed-version control-plane rollout, an API server with the proxy enabled can forward a request for a group, version, and resource it cannot serve to a peer that serves it. The proxy uses peer-aggregated discovery to select the destination.

**Peer proxy CA configuration** (`changelog-1.36-part-002`)

Set `--peer-ca-file` on kube-apiserver to activate the mixed-version peer proxy. The default-enabled `UnknownVersionInteroperabilityProxy` feature gate still requires this flag.

**Peer-aggregated API discovery** (`kubernetes-1.35.0-changelog-1.35-part-001`)

With `UnknownVersionInteroperabilityProxy` enabled, discovery responses merge API groups and resources from peer API servers. Discovery can therefore advertise resources served by peers during a mixed-version rollout.

### Loopback certificate validity and liveness

**API server liveness checks the loopback certificate** (`changelog-1.36-part-001`)

An expired API server loopback client certificate now causes its liveness probe to fail. Check the loopback certificate if the server starts failing liveness checks after running for an extended period.

**API server loopback certificate validity** (`kubernetes-1.33.0-changelog-1.33-part-002`)

The kube-apiserver loopback client certificate now has a validity period of 14 months.

### Health checks for etcd overrides

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Each distinct server set in `--etcd-servers-overrides` has checks named `etcd-override-<index>` and `etcd-override-readiness-<index>`. The `?exclude=etcd` and `?exclude=etcd-readiness` filters also exclude the corresponding override checks.

### Dry-run deletion of corrupt objects

(`2026-08-kubernetes-release-notes-1`)

`AllowUnsafeMalformedObjectDeletion` is beta and enabled by default. Test an unsafe deletion with a server-side dry run, and inspect list errors for the first storage error when the API server cannot read an object.

### API server request header count limit

(`2026-10-kubernetes-release-notes`)

When built with Go 1.27, kube-apiserver and other servers using `k8s.io/apiserver` accept up to 16,384 request header values, avoiding HTTP 431 for impersonated or proxied users with around 500 groups. The v1.37.2 release uses Go 1.26.10, which has no separate header-count limit.

## Watch caches, LISTs, and API Priority and Fairness

### WatchList and ordinary LIST streaming defaults

**WatchList is enabled by default** (`1.34-guide`)

The API server and controller manager use the `WatchList` mechanism by default. Streaming informers can receive the initial list of objects through the watch stream.

**WatchList defaults** (`kubernetes-1.33.0-changelog-1.33-part-001`)

In v1.33, kube-apiserver disables `WatchList` by default and kube-controller-manager stops opting in to `WatchListClient`. The API server can stream ordinary LIST responses using `StreamingCollectionEncodingToJSON` and `StreamingCollectionEncodingToProtobuf`.

### API server watch settings

(`changelog-1.36-part-002`)

`WatchCacheInitializationPostStartHook` is enabled by default. Remove `WatchFromStorageWithoutResourceVersion` from feature-gate settings and remove any override that enables `SeparateCacheWatchRPC`, which is locked to `false`.

### Namespace index feature gate

(`kubernetes-1.33.0-changelog-1.33-part-002`)

`StorageNamespaceIndex` defaults to `false` and is deprecated.

### APF list request cost

(`kubernetes-1.34.0-changelog-1.34-part-001`)

`SizeBasedListCostEstimate` is enabled by default. API Priority and Fairness estimates the cost of a LIST at one seat per 100 KB loaded into memory at once, with a maximum of 100 seats for a LIST request.

### APF rules for legacy leader locks

(`kubernetes-1.34.0-changelog-1.34-part-001`)

The default APF configuration removes the `endpoint-controller` and `workload-leader-election` FlowSchemas. Switch workloads using `configmapsleases` or `endpointsleases` leader-election locks to `leases`.

### Watch cache consistency checks

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Set `--feature-gates=DetectCacheInconsistency=true` on kube-apiserver to compare the watch cache with etcd periodically. A mismatch purges the cache snapshots and is reported by `apiserver_storage_consistency_checks_total`.

### APF cost of legacy watches

(`kubernetes-1.35.0-changelog-1.35-part-001`)

Watches with `resourceVersion` unset or set to `"0"` that send initial events consume more API Priority and Fairness seats. Clients making these requests can encounter more throttling.

### WatchList response compression

(`2026-08-kubernetes-release-notes-1`)

With the default-on beta `WatchListCompression` gate, send `Accept-Encoding: gzip` to receive a compressed WatchList response. Regular watch requests retain their existing behavior.

### Consistent LIST cache timeouts

(`2026-08-kubernetes-release-notes-1`)

With alpha `ConsistentListFromCacheSkipTimeoutFallback` enabled, a consistent LIST request returns HTTP 429 when the watch cache cannot serve it within the timeout.

## Controller reconciliation and concurrency

### Controller-manager leader election on exit

(`changelog-1.36-part-002`)

Set `--feature-gates=ControllerManagerReleaseLeaderElectionLockOnCancel=true` on kube-controller-manager to release its leader-election lock on exit.

### Node status update concurrency

(`changelog-1.36-part-002`)

Use `--concurrent-node-status-updates` to tune node status updates independently of `--concurrent-node-syncs`.

### ResourceClaim reconcile concurrency

(`changelog-1.36-part-002`)

Set `--concurrent-resourceclaim-syncs` on kube-controller-manager to tune how many ResourceClaims it reconciles concurrently.

### Job and DaemonSet syncs wait for prior writes

(`changelog-1.36-part-002`)

The Job and DaemonSet controllers skip reconciliation until their caches observe their prior writes. Check `job_controller_stale_sync_skips_total` and `daemonset_controller_stale_sync_skips_total` for skipped syncs, or temporarily disable the behavior through `StaleControllerConsistencyJob` and `StaleControllerConsistencyDaemonSet`, respectively.

### Beta LeaseCandidate API

(`kubernetes-1.33.0-changelog-1.33-part-002`)

Use `apiVersion: coordination.k8s.io/v1beta1` and `kind: LeaseCandidate` to refer to the beta candidate resource for coordinated leader election.

## Component diagnostics and logs

### Structured component diagnostics in JSON and YAML

**Structured component diagnostics** (`1.35-guide`)

Authorized clients can use HTTP content negotiation on `/flagz` and `/statusz` to retrieve versioned JSON for component flags and status.

**Versioned component diagnostics** (`1.36`)

`ComponentStatusz` and `ComponentFlagz` are beta and enabled by default, with access granted to the `system:monitoring` group. Request `config.k8s.io/v1beta1` using content negotiation, for example with `kubectl proxy` running locally.

```sh
curl -H 'Accept: application/json;v=v1beta1;g=config.k8s.io;as=Statusz' http://127.0.0.1:8001/statusz
curl -H 'Accept: application/json;v=v1beta1;g=config.k8s.io;as=Flagz' http://127.0.0.1:8001/flagz
```

**YAML component diagnostics** (`changelog-1.36-part-002`)

Request YAML from `/statusz` and `/flagz` using content negotiation. This request uses the beta status schema through a running `kubectl proxy`.

```sh
curl -H 'Accept: application/yaml;v=v1beta1;g=config.k8s.io;as=Statusz' http://127.0.0.1:8001/statusz
```

### Component configz responses use public types

(`changelog-1.36-part-001`)

Decode `/configz` responses from kubelet, kube-scheduler, cloud-controller-manager, and kube-proxy using their public configuration types. The serialized configuration now includes `apiVersion` and `kind`.

### Endpoint discovery through statusz

(`kubernetes-1.35.0-changelog-1.35-part-002`)

The kubelet, kube-scheduler, and kube-proxy now list their exposed endpoint paths on `/statusz`.

### API server logs handler

(`2026-08-kubernetes-release-notes-2`)

Kube-apiserver lifted the deprecation of `--enable-logs-handler`. Set `--enable-logs-handler=true` to opt in.

### Rotation and retention for kube-log-runner

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Set `-log-file-size` to rotate log output at a size threshold, `-log-file-age` to remove old output files, and `-flush-interval` to flush periodically.

## Metrics migration and monitoring

### Outgoing watch traffic metrics

(`1.34.0`)

In v1.34.4, `apiserver_watch_events_sizes` again measures total outgoing watch traffic.

### Renamed monitoring metrics

(`1.36.0`)

Update dashboards and alert rules to use `volume_operation_errors_total` in place of `volume_operation_total_errors`, and `etcd_bookmark_total` in place of `etcd_bookmark_counts`.

### Kubelet Summary API reports PSI

(`changelog-1.36-part-001`)

`KubeletPSI` is stable and enabled by default in v1.36. Read CPU, memory, and I/O pressure stall information in the kubelet Summary API on Linux nodes with PSI support.

### Native and classic Prometheus histograms

**Native Prometheus histograms** (`changelog-1.36-part-002`)

With native histograms enabled, kube-apiserver, kube-controller-manager, kube-proxy, kubelet, and kube-scheduler expose both classic and native histograms. Native histograms use a bucket factor of 1.1 and a maximum of 160 buckets.

**Classic buckets with native histograms enabled** (`2026-11-kubernetes-release-notes`)

With `NativeHistograms` enabled, metrics defined without explicit `Buckets`, such as kubelet's `prober_probe_duration_seconds`, again expose the default classic buckets from `0.005` through `10` in addition to `le="+Inf"`.

### Dropped cAdvisor metrics

(`changelog-1.36-part-002`)

Update monitoring queries that depend on `container_cpu_load_average_10s`, `container_cpu_load_d_average_10s`, or `cpu_tasks_state`. The kubelet's cAdvisor metrics no longer report these series.

### Removed scheduler latency metric

(`kubernetes-1.33.0-changelog-1.33-part-001`)

Replace `pod_scheduling_duration_seconds` with `pod_scheduling_sli_duration_seconds` in dashboards and alerts.

### Kube-proxy diagnostics include IP family

(`kubernetes-1.33.0-changelog-1.33-part-002`)

The kube-proxy `/healthz`, `/livez`, and `/metrics` response schemas now include IP-family information.

### Scheduler cache metric rename

(`kubernetes-1.33.0-changelog-1.33-part-002`)

Switch queries from `scheduler_scheduler_cache_size` to `scheduler_cache_size`. The old name is deprecated and scheduled for removal in v1.34.

### API server and etcd metric labels

(`kubernetes-1.34.0-changelog-1.34-part-001`)

Replace `resource_prefix` with `group` and `resource` in `apiserver_cache_list_{fetched_objects_total,returned_objects_total,total}`. Replace `type` with `group` and `resource` in `etcd_request_duration_seconds`, `etcd_requests_total`, and `etcd_request_errors_total`.

Replace `kind` with `resource` in `apiserver_watch_events_sizes` and `apiserver_watch_events_total`. Use the separate `group` label on affected storage and watch-cache metrics that previously encoded the API group in `resource`, and account for the new `group` label on `apiserver_selfrequest_total`.

### Kubelet metrics permission in the monitoring role

(`kubernetes-1.34.0-changelog-1.34-part-002`)

The built-in `system:monitoring` role now grants access to the kubelet metrics endpoints.

### Active DRA ResourceClaim metric

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Use the kubelet's `dra_resource_claims_in_use` metric to monitor active ResourceClaims overall and by driver.

### Encryption configuration reload metric migration

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Replace the `apiserver_encryption_config_controller_automatic_reload_success_total` and `apiserver_encryption_config_controller_automatic_reload_failure_total` queries with `apiserver_encryption_config_controller_automatic_reloads_total`. The two deprecated series were removed.

### Dry-run requests and API latency

(`kubernetes-1.35.0-changelog-1.35-part-002`)

`apiserver_request_sli_duration_seconds` excludes requests made with `dryRun`. This changes the population measured by dashboards and alerts that use the metric.

### Stable resource metrics API

(`2026-08-kubernetes-release-notes-1`)

Use `metrics.k8s.io/v1` for resource metrics clients. The schema is unchanged from `v1beta1`, and `kubectl top` supports the stable version.

### DRA claim creation metrics

(`2026-08-kubernetes-release-notes-2`)

Update claim creation queries to use `dynamic_resource_allocation_resourceclaim_creates_total` on both kube-controller-manager and kube-scheduler. The controller manager's claim count is now `dynamic_resource_allocation_resource_claims`.

### Watch-cache list metrics

(`2026-08-kubernetes-release-notes-2`)

The API server hides `apiserver_cache_list_total`, `apiserver_cache_list_fetched_objects_total`, and `apiserver_cache_list_returned_objects_total` by default. Update monitoring to use the corresponding `apiserver_storage_list_*` metrics filtered by `storage="watchcache"`.
