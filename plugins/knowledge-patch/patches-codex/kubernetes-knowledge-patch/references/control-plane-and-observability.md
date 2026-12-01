# Control Plane and Observability

## Component startup, configuration, and feature gates

### Feature gate dependencies at startup

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Components reject configurations that enable a feature while leaving one of its dependencies disabled. If you set `AllAlpha=true`, explicitly enable any required beta gates that default to off, or enable them with `AllBeta=true`.

### Minimum compatibility version flag

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

`kube-apiserver`, `kube-controller-manager`, and `kube-scheduler` accept `--min-compatibility-version` to set their minimum compatibility version.

### Log flush interval validation

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

Component log configuration requires a positive `--log-flush-frequency`. An invalid interval returns a configuration error at startup.

### Removed component feature gates

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

Remove `SizeMemoryBackedVolumes` and `ComponentSLIs` from explicit feature-gate settings. Both gates have been removed after graduation.

### Removed feature gates

*Attribution: 2026-08-kubernetes-release-notes-2.*

Remove `RetryGenerateName`, `BtreeWatchCache`, `OrderedNamespaceDeletion`, `StreamingCollectionEncodingToJSON`, `StreamingCollectionEncodingToProtobuf`, `APIServerTracing`, `ResilientWatchCacheInitialization`, and `ConsistentListFromCache` from v1.37 feature-gate settings. The v1.37 removal also includes `RelaxedDNSSearchValidation`, `PreventStaticPodAPIReferences`, and `SidecarContainers`.

### Removed controller-manager service sync flag

*Attribution: 2026-08-kubernetes-release-notes-2.*

Remove `--concurrent-service-syncs` from kube-controller-manager arguments before upgrading. The flag had been a no-op since v1.31.

## Diagnostics, logs, and health checks

### Structured component diagnostics

*Attribution: 1.35-guide.*

Authorized clients can use HTTP content negotiation on `/flagz` and `/statusz` to retrieve versioned JSON for component flags and status.

*Attribution: 1.36.*

`ComponentStatusz` and `ComponentFlagz` are beta and enabled by default, with access granted to the `system:monitoring` group. Request `config.k8s.io/v1beta1` using content negotiation, for example with `kubectl proxy` running locally.

```sh
curl -H 'Accept: application/json;v=v1beta1;g=config.k8s.io;as=Statusz' http://127.0.0.1:8001/statusz
curl -H 'Accept: application/json;v=v1beta1;g=config.k8s.io;as=Flagz' http://127.0.0.1:8001/flagz
```

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Request YAML from `/statusz` and `/flagz` using content negotiation. This request uses the beta status schema through a running `kubectl proxy`.

```sh
curl -H 'Accept: application/yaml;v=v1beta1;g=config.k8s.io;as=Statusz' http://127.0.0.1:8001/statusz
```

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

The kubelet, kube-scheduler, and kube-proxy now list their exposed endpoint paths on `/statusz`.

### Node log queries are stable

*Attribution: 1.36.*

The `NodeLogQuery` feature gate is enabled by default. To query system logs through the kubelet, set `enableSystemLogQuery: true` in its configuration.

### API server audit log retention

*Attribution: 1.36.0.*

Rotated audit logs now default to a maximum age of 366 days and a maximum count of 100 backups. Set `--audit-log-maxage=0 --audit-log-maxbackup=0` to keep all rotated files, or set `--audit-log-maxsize=0` to disable rotation entirely.

### Component configz responses use public types

*Attribution: changelog-1.36-part-001.*

Decode `/configz` responses from kubelet, kube-scheduler, cloud-controller-manager, and kube-proxy using their public configuration types. The serialized configuration now includes `apiVersion` and `kind`.

### TLS key exchange preferences

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Use `--tls-curve-preferences` to configure the TLS key exchange groups a component permits.

### API server loopback certificate validity and liveness

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The kube-apiserver loopback client certificate now has a validity period of 14 months.

*Attribution: changelog-1.36-part-001.*

An expired API server loopback client certificate now causes its liveness probe to fail. Check the loopback certificate if the server starts failing liveness checks after running for an extended period.

### Health checks for etcd overrides

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Each distinct server set in `--etcd-servers-overrides` has checks named `etcd-override-<index>` and `etcd-override-readiness-<index>`. The `?exclude=etcd` and `?exclude=etcd-readiness` filters also exclude the corresponding override checks.

### Rotation and retention for kube-log-runner

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Set `-log-file-size` to rotate log output at a size threshold, `-log-file-age` to remove old output files, and `-flush-interval` to flush periodically.

### Kubelet metrics permission in the monitoring role

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

The built-in `system:monitoring` role now grants access to the kubelet metrics endpoints.

### Kubelet event rate of zero

*Attribution: 2026-08-kubernetes-release-notes-1.*

`eventRecordQPS: 0` now disables rate limiting for kubelet events. Set an explicit nonzero rate, such as `eventRecordQPS: 50`, to retain a limit.

### Kubelet startup logs include effective configuration

*Attribution: 2026-08-kubernetes-release-notes-1.*

Kubelet logs its effective configuration at startup. Restrict RBAC access to `nodes/logs` to trusted users.

### API server logs handler

*Attribution: 2026-08-kubernetes-release-notes-2.*

Kube-apiserver lifted the deprecation of `--enable-logs-handler`. Set `--enable-logs-handler=true` to opt in.

## API server storage, caching, proxying, and request cost

### WatchList and streaming defaults

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

In v1.33, kube-apiserver disables `WatchList` by default and kube-controller-manager stops opting in to `WatchListClient`. The API server can stream ordinary LIST responses using `StreamingCollectionEncodingToJSON` and `StreamingCollectionEncodingToProtobuf`.

*Attribution: 1.34-guide.*

The API server and controller manager use the `WatchList` mechanism by default. Streaming informers can receive the initial list of objects through the watch stream.

*Attribution: 2026-08-kubernetes-release-notes-1.*

With the default-on beta `WatchListCompression` gate, send `Accept-Encoding: gzip` to receive a compressed WatchList response. Regular watch requests retain their existing behavior.

### Mixed-version peer proxy and discovery

*Attribution: 1.36.*

During a mixed-version control-plane rollout, an API server with the proxy enabled can forward a request for a group, version, and resource it cannot serve to a peer that serves it. The proxy uses peer-aggregated discovery to select the destination.

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Set `--peer-ca-file` on kube-apiserver to activate the mixed-version peer proxy. The default-enabled `UnknownVersionInteroperabilityProxy` feature gate still requires this flag.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

With `UnknownVersionInteroperabilityProxy` enabled, discovery responses merge API groups and resources from peer API servers. Discovery can therefore advertise resources served by peers during a mixed-version rollout.

### API server watch settings

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

`WatchCacheInitializationPostStartHook` is enabled by default. Remove `WatchFromStorageWithoutResourceVersion` from feature-gate settings and remove any override that enables `SeparateCacheWatchRPC`, which is locked to `false`.

### Namespace index feature gate

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

`StorageNamespaceIndex` defaults to `false` and is deprecated.

### APF list request cost

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

`SizeBasedListCostEstimate` is enabled by default. API Priority and Fairness estimates the cost of a LIST at one seat per 100 KB loaded into memory at once, with a maximum of 100 seats for a LIST request.

### APF rules for legacy leader locks

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

The default APF configuration removes the `endpoint-controller` and `workload-leader-election` FlowSchemas. Switch workloads using `configmapsleases` or `endpointsleases` leader-election locks to `leases`.

### Watch cache consistency checks

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Set `--feature-gates=DetectCacheInconsistency=true` on kube-apiserver to compare the watch cache with etcd periodically. A mismatch purges the cache snapshots and is reported by `apiserver_storage_consistency_checks_total`.

### APF cost of legacy watches

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Watches with `resourceVersion` unset or set to `"0"` that send initial events consume more API Priority and Fairness seats. Clients making these requests can encounter more throttling.

### Dry-run deletion of corrupt objects

*Attribution: 2026-08-kubernetes-release-notes-1.*

`AllowUnsafeMalformedObjectDeletion` is beta and enabled by default. Test an unsafe deletion with a server-side dry run, and inspect list errors for the first storage error when the API server cannot read an object.

### Consistent LIST cache timeouts

*Attribution: 2026-08-kubernetes-release-notes-1.*

With alpha `ConsistentListFromCacheSkipTimeoutFallback` enabled, a consistent LIST request returns HTTP 429 when the watch cache cannot serve it within the timeout.

### API server request header count limit

*Attribution: 2026-10-kubernetes-release-notes.*

When built with Go 1.27, kube-apiserver and other servers using `k8s.io/apiserver` accept up to 16,384 request header values, avoiding HTTP 431 for impersonated or proxied users with around 500 groups. The v1.37.2 release uses Go 1.26.10, which has no separate header-count limit.

### WebSocket streaming moves to the kubelet

*Attribution: 1.36.0.*

The default-enabled `ExtendWebSocketsToKubelet` gate proxies WebSocket requests for `exec`, `attach`, and `portforward` directly to a kubelet that advertises support through `NodeDeclaredFeatures`. Track the API server's routing decisions with `apiserver_websocket_streaming_requests_total` and its `proxy_type` label.

## Controller concurrency, consistency, and leader election

### Controller-manager leader election on exit

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Set `--feature-gates=ControllerManagerReleaseLeaderElectionLockOnCancel=true` on kube-controller-manager to release its leader-election lock on exit.

### Node status update concurrency

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Use `--concurrent-node-status-updates` to tune node status updates independently of `--concurrent-node-syncs`.

### ResourceClaim reconcile concurrency

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Set `--concurrent-resourceclaim-syncs` on kube-controller-manager to tune how many ResourceClaims it reconciles concurrently.

### Job and DaemonSet syncs wait for prior writes

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

The Job and DaemonSet controllers skip reconciliation until their caches observe their prior writes. Check `job_controller_stale_sync_skips_total` and `daemonset_controller_stale_sync_skips_total` for skipped syncs, or temporarily disable the behavior through `StaleControllerConsistencyJob` and `StaleControllerConsistencyDaemonSet`, respectively.

### Beta LeaseCandidate API

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Use `apiVersion: coordination.k8s.io/v1beta1` and `kind: LeaseCandidate` to refer to the beta candidate resource for coordinated leader election.

### Separate taint eviction controller gate

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

`SeparateTaintEvictionController` is stable and enabled unconditionally. Remove any `false` override from the controller-manager's feature-gate settings.

### Cloud node monitor configuration

*Attribution: 2026-08-kubernetes-release-notes-1.*

Replace `KubeCloudSharedConfiguration.NodeSyncPeriod` with `CloudControllerManagerConfiguration.NodeLifecycleController.NodeMonitorPeriod`.

### Namespace deletion removes Pods first

*Attribution: 1.34-guide.*

The namespace controller removes Pods before deleting other namespaced resources. NetworkPolicies therefore stay in place while the Pods are terminating.

## Metrics and monitoring migrations

### Outgoing watch traffic metrics

*Attribution: 1.34.0.*

In v1.34.4, `apiserver_watch_events_sizes` again measures total outgoing watch traffic.

### Renamed monitoring metrics

*Attribution: 1.36.0.*

Update dashboards and alert rules to use `volume_operation_errors_total` in place of `volume_operation_total_errors`, and `etcd_bookmark_total` in place of `etcd_bookmark_counts`.

### Kubelet Summary API reports PSI

*Attribution: changelog-1.36-part-001.*

`KubeletPSI` is stable and enabled by default in v1.36. Read CPU, memory, and I/O pressure stall information in the kubelet Summary API on Linux nodes with PSI support.

### Native and classic Prometheus histograms

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

With native histograms enabled, kube-apiserver, kube-controller-manager, kube-proxy, kubelet, and kube-scheduler expose both classic and native histograms. Native histograms use a bucket factor of 1.1 and a maximum of 160 buckets.

*Attribution: 2026-11-kubernetes-release-notes.*

With `NativeHistograms` enabled, metrics defined without explicit `Buckets`, such as kubelet's `prober_probe_duration_seconds`, again expose the default classic buckets from `0.005` through `10` in addition to `le="+Inf"`.

### Dropped cAdvisor metrics

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Update monitoring queries that depend on `container_cpu_load_average_10s`, `container_cpu_load_d_average_10s`, or `cpu_tasks_state`. The kubelet's cAdvisor metrics no longer report these series.

### Removed scheduler latency metric

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Replace `pod_scheduling_duration_seconds` with `pod_scheduling_sli_duration_seconds` in dashboards and alerts.

### Kube-proxy diagnostics include IP family

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The kube-proxy `/healthz`, `/livez`, and `/metrics` response schemas now include IP-family information.

### Scheduler cache metric rename

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Switch queries from `scheduler_scheduler_cache_size` to `scheduler_cache_size`. The old name is deprecated and scheduled for removal in v1.34.

### API server and etcd metric labels

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Replace `resource_prefix` with `group` and `resource` in `apiserver_cache_list_{fetched_objects_total,returned_objects_total,total}`. Replace `type` with `group` and `resource` in `etcd_request_duration_seconds`, `etcd_requests_total`, and `etcd_request_errors_total`.

Replace `kind` with `resource` in `apiserver_watch_events_sizes` and `apiserver_watch_events_total`. Use the separate `group` label on affected storage and watch-cache metrics that previously encoded the API group in `resource`, and account for the new `group` label on `apiserver_selfrequest_total`.

### Active DRA ResourceClaim metric

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Use the kubelet's `dra_resource_claims_in_use` metric to monitor active ResourceClaims overall and by driver.

### Encryption configuration reload metric migration

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Replace the `apiserver_encryption_config_controller_automatic_reload_success_total` and `apiserver_encryption_config_controller_automatic_reload_failure_total` queries with `apiserver_encryption_config_controller_automatic_reloads_total`. The two deprecated series were removed.

### Dry-run requests and API latency

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

`apiserver_request_sli_duration_seconds` excludes requests made with `dryRun`. This changes the population measured by dashboards and alerts that use the metric.

### Stable resource metrics API

*Attribution: 2026-08-kubernetes-release-notes-1.*

Use `metrics.k8s.io/v1` for resource metrics clients. The schema is unchanged from `v1beta1`, and `kubectl top` supports the stable version.

### DRA claim creation metrics

*Attribution: 2026-08-kubernetes-release-notes-2.*

Update claim creation queries to use `dynamic_resource_allocation_resourceclaim_creates_total` on both kube-controller-manager and kube-scheduler. The controller manager's claim count is now `dynamic_resource_allocation_resource_claims`.

### Watch-cache list metrics

*Attribution: 2026-08-kubernetes-release-notes-2.*

The API server hides `apiserver_cache_list_total`, `apiserver_cache_list_fetched_objects_total`, and `apiserver_cache_list_returned_objects_total` by default. Update monitoring to use the corresponding `apiserver_storage_list_*` metrics filtered by `storage="watchcache"`.
