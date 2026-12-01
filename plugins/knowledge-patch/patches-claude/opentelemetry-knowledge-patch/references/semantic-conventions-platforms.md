# Semantic Conventions: Platforms, Runtimes, and Entities

## Contents

- [Cloud, browser, service, and resource identity](#cloud-browser-service-and-resource-identity)
- [Kubernetes and container metrics](#kubernetes-and-container-metrics)
- [Processes, hosts, and runtimes](#processes-hosts-and-runtimes)
- [Registry and ecosystem migrations](#registry-and-ecosystem-migrations)
- [SDK self-observability and event metadata](#sdk-self-observability-and-event-metadata)

## Cloud, browser, service, and resource identity

### Android and AWS log resource attributes [^semconv-11]

Use the `android` attribute group for Android resource metadata and attach AWS log attributes as resource metadata. The corresponding Android and AWS log entities were removed.

### Azure platform values [^semconv]

The `cloud.platform` values use the dotted `azure.` prefix for `aks`, `app_service`, `container_apps`, `container_instances`, `functions`, and `vm`. Replace `azure_openshift` with `azure.open_shift`.

### Azure resource identity and log names [^semconv]

Use `azure.resource_group.name` for the resource group and `cloud.account.id` for the subscription ID. Replace `az.service_request_id`, `az.namespace`, and the `az.resource.log` event with `azure.service.request.id`, `azure.resource_provider.namespace`, and `azure.resource.log`.

### Azure resource log schema [^semconv-11]

`azure.resource.log` moves to schema v2 and deprecates the description of its event body fields.

### Browser Web Vitals event schema [^aug-stable]

Semantic Conventions 1.44.0 moves the `browser.web_vital` event's body fields into `browser.web_vital.name`, `browser.web_vital.value`, `browser.web_vital.delta`, and `browser.web_vital.id` attributes. Update event consumers to read those attributes.

### Browser document identity [^semconv]

The `browser.document` entity carries the recommended `browser.document.url.full` attribute for the current document's absolute URL. Use that entity for document identity that changes on navigation while the `browser` entity describes the runtime for the SDK lifetime.

### Cloud and host identity [^aug-stable]

Semantic Conventions 1.44.0 recognizes Scaleway Cloud as a `cloud.provider` and adds `scaleway_cloud_compute` as a `cloud.platform` value. Use full command paths when gathering `host.id`.

### Cloud resource entities [^semconv-11]

Replace `aws.ecs` with `aws.ecs.task`, `aws.ecs.cluster`, and `aws.ecs.container`, each identified by its required ARN. Replace `gcp.gce` and `gcp.cloud_run` with `gcp.gce.instance` and `gcp.cloud_run.job.task`, and use separate `cloudfoundry.system` and `cloudfoundry.system.instance` entities for Cloud Foundry.

### Deployment environment and service criticality [^semconv]

The `deployment.environment.name` attribute is stable and has well-known values for production, staging, test, and development. The alpha `service.criticality` attribute accepts `critical`, `high`, `medium`, and `low`.

### Peer service identity [^semconv-11]

Replace `service.peer.name` and `service.peer.namespace` with `server.service.name` and `server.service.namespace` when identifying the remote server, or `client.service.name` and `client.service.namespace` when identifying the remote client.

### Service identity [^semconv]

Service conventions split namespace, service, and instance into three entities, and `service.instance.id` is stable as of 1.40.0. Replace `peer.service` with `service.peer.name` and use `service.peer.namespace` for the remote service's namespace.

### Service instance cost center [^semconv-11]

Use `service.instance.cost_center.id` and `service.instance.cost_center.name` to record a service instance's cost center.


## Kubernetes and container metrics

### Container filesystem metrics from cAdvisor [^semconv-11]

For container filesystem capacity and usage collected from cAdvisor, use `container_fs_limit_bytes` and `container_fs_usage_bytes` for `container.filesystem.capacity` and `container.filesystem.usage`, respectively.

### Kubernetes Pod CPU resources [^semconv-11]

Pod-level CPU metrics add `k8s.pod.cpu.{limit,request}.{desired,current,utilization}` for Kubernetes Pod-level resources. Container CPU request utilization can exceed 1.0 because the request is a scheduling reservation.

### Kubernetes Pod and container memory resources [^semconv-11]

Pod-level memory metrics add `k8s.pod.memory.{limit,request}.{desired,current}`. The new `k8s.{pod,container}.memory.{limit,request}.utilization` metrics divide memory working set by the corresponding limit or request.

### Kubernetes allocatable and workload metrics [^semconv]

Update selectors from `k8s.node.allocatable.{cpu,memory,ephemeral_storage,pods}` to `k8s.node.{cpu,memory,ephemeral_storage,pod}.allocatable`. Workload UpDownCounters move the counted object before the state, for example `k8s.daemonset.ready_nodes` becomes `k8s.daemonset.node.ready`, `k8s.cronjob.active_jobs` becomes `k8s.cronjob.job.active`, and `k8s.deployment.available_pods` and `k8s.hpa.current_pods` become `k8s.deployment.pod.available` and `k8s.hpa.pod.current`.

### Kubernetes and container CPU usage [^aug-stable]

Semantic Conventions 1.44.0 specifies CPU usage in cores for Kubernetes and container entities. Compute it as `(cpuTimeEnd - cpuTimeStart) / elapsedSeconds` with CPU time measured in seconds.

### Kubernetes and container memory metrics [^aug-stable]

In Semantic Conventions 1.44.0, `k8s.node`, `k8s.pod`, and `container` metrics ending in `.memory.paging.faults` now end in `.paging.faults`. For all three prefixes, `.memory.usage` becomes an UpDownCounter and reaches Release Candidate alongside `.memory.available`, `.memory.rss`, and `.memory.working_set`.

### Kubernetes and container metric stability [^semconv-11]

The `container`, `k8s.pod`, and `k8s.node` metrics ending in `.uptime`, `.cpu.usage`, `.filesystem.*`, and `.paging.faults` reach Release Candidate, along with `k8s.{pod,node}.network.{io,errors}`. For uptime, use the corresponding Kubelet Stats Summary `StartTime` field.

### Kubernetes autoscaler targets [^semconv]

Use `k8s.hpa.scaletargetref.{kind,name,api_version}` to identify the scaled resource and `k8s.hpa.metric.target.cpu.{value,average_value,average_utilization}` for the configured CPU target.

### Kubernetes in-place resize [^semconv]

Kubernetes container CPU and memory limit and request metrics use UpDownCounters. For in-place resizing, 1.41.0 updates the CPU limit and request metrics and splits memory limits and requests into desired and current measurements. [Resize metrics](https://github.com/open-telemetry/semantic-conventions/issues/3558)

### Kubernetes node filesystem inodes [^aug-stable]

Semantic Conventions 1.44.0 defines `k8s.node.filesystem.inode.count` and `k8s.node.filesystem.inode.free` for the node root filesystem. Both are opt-in metrics in the Collector 0.159.0 Kubelet Stats receiver.

### Kubernetes service metrics [^semconv]

The Kubernetes service entity has `k8s.service.endpoint.count`, dimensioned by `k8s.service.endpoint.condition`, `k8s.service.endpoint.address_type`, and `k8s.service.endpoint.zone`, and `k8s.service.load_balancer.ingress.count`. Service attributes include `k8s.service.traffic_distribution` and `k8s.service.publish_not_ready_addresses`.

### Kubernetes volume and ephemeral storage [^semconv]

Use `k8s.persistentvolume` and `k8s.persistentvolumeclaim` entities with `.status.phase` and `.storage.capacity` metrics on each and `k8s.persistentvolumeclaim.storage.request` for the claim's requested capacity. On `k8s.container.ephemeral_storage.usage`, `k8s.container.ephemeral_storage.fs_type` distinguishes `rootfs` from `logs`.

### StatefulSet availability [^semconv-11]

`k8s.statefulset.pod.available` counts targeted replica Pods that have been ready for at least `minReadySeconds`.


## Processes, hosts, and runtimes

### Go runtime metrics [^semconv]

Go conventions add opt-in `go.cpu.time`, `go.memory.gc.cycles`, and the `go.memory.gc.pause.duration` histogram. CPU and memory metrics can use wildcard values for `go.cpu.detailed_state` and `go.memory.detailed_type`, respectively.

### Host and scope identity [^semconv-11]

Use `host.id` to identify a host entity and follow the specified priority for cloud, machine-ID, and user-configured sources. Use `otel.scope.name` as required identifying metadata and `webengine.name` as identifying metadata, with their respective version attributes recommended for description. [Host ID source priority](https://github.com/open-telemetry/semantic-conventions/issues/3897)

### JVM executor metrics [^semconv-11]

The development conventions keep executor identities fixed for each registration and allow user-configured names for unnamed executors. They define how to count completed tasks and rejected submissions. [Executor conventions](https://github.com/open-telemetry/semantic-conventions/issues/3956)

### JVM file descriptors [^semconv-11]

`jvm.file_descriptor.count` and `jvm.file_descriptor.limit` reach Release Candidate. Collect them on Unix-like systems using `UnixOperatingSystemMXBean`.

### Process and executable entities [^semconv]

The `process` entity requires `process.pid` and `process.creation.time` for identity and makes descriptive attributes optional. The separate `process.executable` entity uses `process.executable.build_id.htlhash` for identity and treats its `build_id.go`, `build_id.gnu`, `path`, and `name` fields as descriptive. Process conventions reached Release Candidate in 1.43.0.

### Process and system metrics [^aug-stable]

Semantic Conventions 1.44.0 adds `process.disk.operations`, `process.memory.utilization`, and `process.signals_pending`. The new `system.process.limit` reports the OS limit on concurrent tasks or threads.

### Process metric dimensions [^semconv]

Replace `process.context_switch_type` with `process.context_switch.type`, `system.process.status` with `process.state`, and both `system.paging.type` and `process.paging.fault_type` with `system.paging.fault.type`. In place of `process.open_file_descriptor.count`, use `process.unix.file_descriptor.count` on Unix or `process.windows.handle.count` on Windows.

### System CPU, memory, and network metrics [^semconv]

The `cpu.logical_number` dimension on `system.cpu.time` and `system.cpu.utilization` is opt-in. Migrate `*.linux.memory` to `*.memory.linux` and `system.memory.shared` to `system.memory.linux.shared`. Use `system.network.connection.count`, `system.network.packet.count`, and `system.network.packet.dropped` in place of `system.network.connections`, `system.network.packets`, and `system.network.dropped`.

### System device dimension [^semconv-11]

Use `system.device.name` in place of the deprecated `system.device`. Attributes used by hostmetrics system metrics reach Release Candidate. [Hostmetrics promotion](https://github.com/open-telemetry/semantic-conventions/issues/1804)

### System memory states [^semconv-11]

`system.memory.state` defines `used` and `available` and deprecates `free`, `buffers`, and `cached`. On Linux, use `MemAvailable` for `available` and compute `used` so the two sum to `system.memory.limit`.

### V8 heap metrics [^semconv]

Move the per-space preallocated size from `v8js.memory.heap.limit` to `v8js.memory.heap.space.size` using `v8.getHeapSpaceStatistics()`. The new `v8js.memory.heap.limit` is an UpDownCounter for the absolute limit from `v8.getHeapStatistics().heap_size_limit`, and the old `v8js.heap.space.available_size` and `v8js.heap.space.physical_size` names gain the `v8js.memory.heap.space.` prefix.

### V8 heap space names [^semconv-11]

The registry expands the well-known `v8js.heap.space.name` values to cover current V8 heap spaces. `map_space` is reported only by Node.js 19 and earlier.


## Registry and ecosystem migrations

### CI/CD and version control stability [^semconv]

In 1.43.0, CI/CD spans, metrics, logs, attributes, and entities and version control attributes, entities, and metrics reach Release Candidate. Keep `cicd.pipeline.task.run.id` unique within each pipeline run.

### End-user attributes [^semconv-11]

`enduser.id` and `enduser.pseudo.id` are deprecated in the main registry in favor of the [client-side conventions](https://github.com/open-telemetry/semantic-conventions-client-side).

### OpenTracing reference type [^semconv-11]

The semantic conventions deprecate `opentracing.ref_type`.

### Unbounded registry attributes [^semconv-11]

The registry supports an annotation for attributes with unbounded values and defines the `*_ref` convention for reference attributes.

```yaml
annotations:
  value:
    unbounded_size: true
```

### z/OS conventions [^semconv-11]

The main registry removes z/OS entities and deprecates z/OS attributes in favor of the [mainframe conventions](https://github.com/open-telemetry/semantic-conventions-mainframe).


## SDK self-observability and event metadata

### Event payloads and exporter metadata [^semconv]

Put structured event data in attributes, including complex attributes, and use the body for a display message. Non-OTLP exporters can carry `EventName` as `otel.event.name` and the instrumentation scope schema URL as `otel.scope.schema_url`.

### SDK exporter retries [^semconv]

Count items once per export operation, after the final attempt completes. Record one `otel.sdk.exporter.operation.duration` measurement covering every attempt and backoff, and omit `error.type` on exporter inflight metrics.

### SDK internal metrics [^semconv-11]

`error.type` is conditionally required on `otel.sdk.processor.{span,log}.processed` and `otel.sdk.exporter.{span,log,metric_data_point}.exported`. Count records in `otel.sdk.log.created` at intake on an enabled logger, before filtering individual records.

### SDK processor metric timing [^aug-stable]

Record `otel.sdk.processor.span.processed` and `otel.sdk.processor.log.processed` at handoff to the exporter regardless of the export outcome. For records dropped after shutdown, `already_shutdown` is the `error.type` value, and the SDK specification governs when the processor drops records.

### SDK span counters [^semconv]

Replace `otel.sdk.span.ended` with `otel.sdk.span.started`, which can distinguish parent span origins. For `otel.sdk.span.live`, use only `RECORD_ONLY` or `RECORD_AND_SAMPLE` as `otel.span.sampling_result`.

### pprof conversion metadata [^semconv]

Preserve the default sample type and sample-type order on the instrumentation scope using `pprof.scope.default_sample_type` and `pprof.scope.sample_type_order` when converting profiles.

## Source batch attributions

[^aug-stable]: `2026-08-stable`.
[^semconv]: `semantic-conventions`.
[^semconv-11]: `2026-11-open-telemetry-semantic-conventions-release-notes`.
