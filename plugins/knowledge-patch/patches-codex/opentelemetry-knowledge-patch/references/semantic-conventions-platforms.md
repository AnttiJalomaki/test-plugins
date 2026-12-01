# Semantic Conventions: Platforms, Runtimes, and Entities

## Resource and service identity

### Service identity[^b3]

Service conventions split namespace, service, and instance into three entities, and `service.instance.id` is stable as of 1.40.0. Replace `peer.service` with `service.peer.name` and use `service.peer.namespace` for the remote service's namespace.

### Deployment environment and service criticality[^b3]

The `deployment.environment.name` attribute is stable and has well-known values for production, staging, test, and development. The alpha `service.criticality` attribute accepts `critical`, `high`, `medium`, and `low`.

### Peer service identity[^b11]

Replace `service.peer.name` and `service.peer.namespace` with `server.service.name` and `server.service.namespace` when identifying the remote server, or `client.service.name` and `client.service.namespace` when identifying the remote client.

### Host and scope identity[^b11]

Use `host.id` to identify a host entity and follow the specified priority for cloud, machine-ID, and user-configured sources. Use `otel.scope.name` as required identifying metadata and `webengine.name` as identifying metadata, with their respective version attributes recommended for description. [Host ID source priority](https://github.com/open-telemetry/semantic-conventions/issues/3897)

### Service instance cost center[^b11]

Use `service.instance.cost_center.id` and `service.instance.cost_center.name` to record a service instance's cost center.

## Cloud platforms and browser entities

### Browser Web Vitals event schema[^b1]

Semantic Conventions 1.44.0 moves the `browser.web_vital` event's body fields into `browser.web_vital.name`, `browser.web_vital.value`, `browser.web_vital.delta`, and `browser.web_vital.id` attributes. Update event consumers to read those attributes.

### Cloud and host identity[^b1]

Semantic Conventions 1.44.0 recognizes Scaleway Cloud as a `cloud.provider` and adds `scaleway_cloud_compute` as a `cloud.platform` value. Use full command paths when gathering `host.id`.

### Browser document identity[^b3]

The `browser.document` entity carries the recommended `browser.document.url.full` attribute for the current document's absolute URL. Use that entity for document identity that changes on navigation while the `browser` entity describes the runtime for the SDK lifetime.

### Azure resource identity and log names[^b3]

Use `azure.resource_group.name` for the resource group and `cloud.account.id` for the subscription ID. Replace `az.service_request_id`, `az.namespace`, and the `az.resource.log` event with `azure.service.request.id`, `azure.resource_provider.namespace`, and `azure.resource.log`.

### Azure platform values[^b3]

The `cloud.platform` values use the dotted `azure.` prefix for `aks`, `app_service`, `container_apps`, `container_instances`, `functions`, and `vm`. Replace `azure_openshift` with `azure.open_shift`.

### Cloud resource entities[^b11]

Replace `aws.ecs` with `aws.ecs.task`, `aws.ecs.cluster`, and `aws.ecs.container`, each identified by its required ARN. Replace `gcp.gce` and `gcp.cloud_run` with `gcp.gce.instance` and `gcp.cloud_run.job.task`, and use separate `cloudfoundry.system` and `cloudfoundry.system.instance` entities for Cloud Foundry.

### Android and AWS log resource attributes[^b11]

Use the `android` attribute group for Android resource metadata and attach AWS log attributes as resource metadata. The corresponding Android and AWS log entities were removed.

### Azure resource log schema[^b11]

`azure.resource.log` moves to schema v2 and deprecates the description of its event body fields.

## Kubernetes and containers

### Kubernetes and container memory metrics[^b1]

In Semantic Conventions 1.44.0, `k8s.node`, `k8s.pod`, and `container` metrics ending in `.memory.paging.faults` now end in `.paging.faults`. For all three prefixes, `.memory.usage` becomes an UpDownCounter and reaches Release Candidate alongside `.memory.available`, `.memory.rss`, and `.memory.working_set`.

### Kubernetes node filesystem inodes[^b1]

Semantic Conventions 1.44.0 defines `k8s.node.filesystem.inode.count` and `k8s.node.filesystem.inode.free` for the node root filesystem. Both are opt-in metrics in the Collector 0.159.0 Kubelet Stats receiver.

### Kubernetes and container CPU usage[^b1]

Semantic Conventions 1.44.0 specifies CPU usage in cores for Kubernetes and container entities. Compute it as `(cpuTimeEnd - cpuTimeStart) / elapsedSeconds` with CPU time measured in seconds.

### Kubernetes allocatable and workload metrics[^b3]

Update selectors from `k8s.node.allocatable.{cpu,memory,ephemeral_storage,pods}` to `k8s.node.{cpu,memory,ephemeral_storage,pod}.allocatable`. Workload UpDownCounters move the counted object before the state, for example `k8s.daemonset.ready_nodes` becomes `k8s.daemonset.node.ready`, `k8s.cronjob.active_jobs` becomes `k8s.cronjob.job.active`, and `k8s.deployment.available_pods` and `k8s.hpa.current_pods` become `k8s.deployment.pod.available` and `k8s.hpa.pod.current`.

### Kubernetes in-place resize[^b3]

Kubernetes container CPU and memory limit and request metrics use UpDownCounters. For in-place resizing, 1.41.0 updates the CPU limit and request metrics and splits memory limits and requests into desired and current measurements. [Resize metrics](https://github.com/open-telemetry/semantic-conventions/issues/3558)

### Kubernetes volume and ephemeral storage[^b3]

Use `k8s.persistentvolume` and `k8s.persistentvolumeclaim` entities with `.status.phase` and `.storage.capacity` metrics on each and `k8s.persistentvolumeclaim.storage.request` for the claim's requested capacity. On `k8s.container.ephemeral_storage.usage`, `k8s.container.ephemeral_storage.fs_type` distinguishes `rootfs` from `logs`.

### Kubernetes service metrics[^b3]

The Kubernetes service entity has `k8s.service.endpoint.count`, dimensioned by `k8s.service.endpoint.condition`, `k8s.service.endpoint.address_type`, and `k8s.service.endpoint.zone`, and `k8s.service.load_balancer.ingress.count`. Service attributes include `k8s.service.traffic_distribution` and `k8s.service.publish_not_ready_addresses`.

### Kubernetes autoscaler targets[^b3]

Use `k8s.hpa.scaletargetref.{kind,name,api_version}` to identify the scaled resource and `k8s.hpa.metric.target.cpu.{value,average_value,average_utilization}` for the configured CPU target.

### Kubernetes Pod CPU resources[^b11]

Pod-level CPU metrics add `k8s.pod.cpu.{limit,request}.{desired,current,utilization}` for Kubernetes Pod-level resources. Container CPU request utilization can exceed 1.0 because the request is a scheduling reservation.

### Kubernetes Pod and container memory resources[^b11]

Pod-level memory metrics add `k8s.pod.memory.{limit,request}.{desired,current}`. The new `k8s.{pod,container}.memory.{limit,request}.utilization` metrics divide memory working set by the corresponding limit or request.

### Kubernetes and container metric stability[^b11]

The `container`, `k8s.pod`, and `k8s.node` metrics ending in `.uptime`, `.cpu.usage`, `.filesystem.*`, and `.paging.faults` reach Release Candidate, along with `k8s.{pod,node}.network.{io,errors}`. For uptime, use the corresponding Kubelet Stats Summary `StartTime` field.

### Container filesystem metrics from cAdvisor[^b11]

For container filesystem capacity and usage collected from cAdvisor, use `container_fs_limit_bytes` and `container_fs_usage_bytes` for `container.filesystem.capacity` and `container.filesystem.usage`, respectively.

### StatefulSet availability[^b11]

`k8s.statefulset.pod.available` counts targeted replica Pods that have been ready for at least `minReadySeconds`.

## Process and system metrics

### Process and system metrics[^b1]

Semantic Conventions 1.44.0 adds `process.disk.operations`, `process.memory.utilization`, and `process.signals_pending`. The new `system.process.limit` reports the OS limit on concurrent tasks or threads.

### Process and executable entities[^b3]

The `process` entity requires `process.pid` and `process.creation.time` for identity and makes descriptive attributes optional. The separate `process.executable` entity uses `process.executable.build_id.htlhash` for identity and treats its `build_id.go`, `build_id.gnu`, `path`, and `name` fields as descriptive. Process conventions reached Release Candidate in 1.43.0.

### Process metric dimensions[^b3]

Replace `process.context_switch_type` with `process.context_switch.type`, `system.process.status` with `process.state`, and both `system.paging.type` and `process.paging.fault_type` with `system.paging.fault.type`. In place of `process.open_file_descriptor.count`, use `process.unix.file_descriptor.count` on Unix or `process.windows.handle.count` on Windows.

### System CPU, memory, and network metrics[^b3]

The `cpu.logical_number` dimension on `system.cpu.time` and `system.cpu.utilization` is opt-in. Migrate `*.linux.memory` to `*.memory.linux` and `system.memory.shared` to `system.memory.linux.shared`. Use `system.network.connection.count`, `system.network.packet.count`, and `system.network.packet.dropped` in place of `system.network.connections`, `system.network.packets`, and `system.network.dropped`.

### Network metric direction[^b3]

`network.io.direction` describes traffic as it crosses the observing interface. It reaches Release Candidate in 1.43.0 alongside `disk.io.direction` and `system.paging.fault.type`.

### System device dimension[^b11]

Use `system.device.name` in place of the deprecated `system.device`. Attributes used by hostmetrics system metrics reach Release Candidate. [Hostmetrics promotion](https://github.com/open-telemetry/semantic-conventions/issues/1804)

### System memory states[^b11]

`system.memory.state` defines `used` and `available` and deprecates `free`, `buffers`, and `cached`. On Linux, use `MemAvailable` for `available` and compute `used` so the two sum to `system.memory.limit`.

## Runtime metrics

### V8 heap metrics[^b3]

Move the per-space preallocated size from `v8js.memory.heap.limit` to `v8js.memory.heap.space.size` using `v8.getHeapSpaceStatistics()`. The new `v8js.memory.heap.limit` is an UpDownCounter for the absolute limit from `v8.getHeapStatistics().heap_size_limit`, and the old `v8js.heap.space.available_size` and `v8js.heap.space.physical_size` names gain the `v8js.memory.heap.space.` prefix.

### Go runtime metrics[^b3]

Go conventions add opt-in `go.cpu.time`, `go.memory.gc.cycles`, and the `go.memory.gc.pause.duration` histogram. CPU and memory metrics can use wildcard values for `go.cpu.detailed_state` and `go.memory.detailed_type`, respectively.

### JVM file descriptors[^b11]

`jvm.file_descriptor.count` and `jvm.file_descriptor.limit` reach Release Candidate. Collect them on Unix-like systems using `UnixOperatingSystemMXBean`.

### JVM executor metrics[^b11]

The development conventions keep executor identities fixed for each registration and allow user-configured names for unnamed executors. They define how to count completed tasks and rejected submissions. [Executor conventions](https://github.com/open-telemetry/semantic-conventions/issues/3956)

### V8 heap space names[^b11]

The registry expands the well-known `v8js.heap.space.name` values to cover current V8 heap spaces. `map_space` is reported only by Node.js 19 and earlier.

## Registry and convention selection

### Declarative convention selection[^b3]

Semantic Conventions 1.41.0 defines declarative convention version selection. Instrumentation authors should reserve `experimental` for experimental conventions and keep incomplete implementations of stable versions outside that flag. [Version selection](https://github.com/open-telemetry/semantic-conventions/issues/3424)

### Unbounded registry attributes[^b11]

The registry supports an annotation for attributes with unbounded values and defines the `*_ref` convention for reference attributes.

```yaml
annotations:
  value:
    unbounded_size: true
```

## Event and profile metadata

### Event payloads and exporter metadata[^b3]

Put structured event data in attributes, including complex attributes, and use the body for a display message. Non-OTLP exporters can carry `EventName` as `otel.event.name` and the instrumentation scope schema URL as `otel.scope.schema_url`.

### pprof conversion metadata[^b3]

Preserve the default sample type and sample-type order on the instrumentation scope using `pprof.scope.default_sample_type` and `pprof.scope.sample_type_order` when converting profiles.

## Source attributions

[^b1]: `2026-08-stable`.
[^b3]: `semantic-conventions`.
[^b11]: `2026-11-open-telemetry-semantic-conventions-release-notes`.
