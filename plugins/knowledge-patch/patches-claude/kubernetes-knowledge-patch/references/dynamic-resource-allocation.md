# Dynamic Resource Allocation

## API, storage, and upgrade compatibility

### DRA API serving, storage, and downgrade boundaries

**DRA beta API and driver upgrades** (`1.33-guide`)

DRA adds `resource.k8s.io/v1beta2` and allows users with the namespaced `edit` role to use DRA. With `DynamicResourceAllocation` enabled, drivers deployed as DaemonSets can roll out updates while retaining their ResourceSlices, and kubelet gives unregistered drivers a 30-second cleanup grace period.

**Stable DRA API** (`1.34-guide`)

The API server serves `resource.k8s.io/v1` by default for `DeviceClass`, `ResourceClaim`, `ResourceClaimTemplate`, and `ResourceSlice`.

**The core DRA API is always on** (`1.35-guide`)

V1.35 locks the core `DynamicResourceAllocation` feature on after its v1.34 graduation.

**DRA beta API migration** (`kubernetes-1.33.0-changelog-1.33-part-001`)

Migrate clients from `resource.k8s.io/v1beta1` to `resource.k8s.io/v1beta2` for v1.33 clusters. The first beta is deprecated in v1.33 and slated for removal in v1.36.

**DRA storage version and downgrade boundary** (`kubernetes-1.35.0-changelog-1.35-part-001`)

`resource.k8s.io/v1` is now the DRA storage version. A cluster using the v1.35 storage version cannot downgrade to v1.33.

### DRA objects stored before v1.32

(`kubernetes-1.34.0-changelog-1.34-part-001`)

Before upgrading to v1.34, delete DRA ResourceClaims, ResourceClaimTemplates, DeviceClasses, and ResourceSlices that may have been stored by Kubernetes older than v1.32. Recreate them as needed on v1.32 or later. `DeviceTaintRule` is the only type left in `resource.k8s.io/v1alpha3`.

### DRA admission for static and mirror Pods

(`1.33.0`)

Kube-apiserver v1.33.2 fixes CVE-2025-4563 by validating DRA authorization at mirror Pod creation when `DynamicResourceAllocation` is enabled. The v1.33.2 kubelet also disallows ResourceClaim references in static Pod specs.

### ResourceClaim status permissions

(`1.36.0`)

With `DRAResourceClaimGranularStatusAuthorization` enabled, give schedulers and controllers `update` or `patch` on `resourceclaims/binding`. Give drivers the appropriate `associated-node:update`, `arbitrary-node:update`, or corresponding patch verb on `resourceclaims/driver`, with `resourceNames` limited to the specific driver.

### DeviceTaintRule gates, API enablement, and eviction status

**DRA taint-rule gate and eviction status** (`kubernetes-1.35.0-changelog-1.35-part-001`)

`DRADeviceTaintRules` controls `DeviceTaintRule` support independently of `DRADeviceTaints`, which still permits taints on ResourceSlices. Check the rule's `EvictionInProgress` condition to see whether Pods still need to be evicted.

**API enablement for DRA DeviceTaintRules** (`changelog-1.36-part-002`)

For `DeviceTaintRule` in `resource.k8s.io/v1beta2`, configure kube-apiserver with `--runtime-config=resource.k8s.io/v1beta2=true` and enable `DRADeviceTaintRules`.

### DRA partitionable device upgrade cleanup

(`kubernetes-1.35.0-changelog-1.35-part-001`)

Delete ResourceSlices using alpha partitionable devices before upgrading or downgrading between v1.34 and v1.35. V1.35 also excludes devices from incomplete pools when allocating claims.

## Claim permissions and administration

### Admin-access namespace labels and rolling upgrades

(`1.33-guide`, `kubernetes-1.33.0-changelog-1.33-part-001`)

In v1.33, with `DynamicResourceAllocation` and alpha `DRAAdminAccess` enabled, `adminAccess` on a ResourceClaim or ResourceClaimTemplate requires both permission to create the object and the namespace label `resource.k8s.io/admin-access: "true"`. This access can be used to manage devices that are already allocated.

**DRA admin-access namespace label** (`1.35-guide`)

On v1.35, label namespaces `resource.kubernetes.io/admin-access: "true"` to allow users with claim creation permissions to request `adminAccess`. This label took effect in v1.34.

**DRA admin-access rollout** (`kubernetes-1.34.0-changelog-1.34-part-001`)

`DRAAdminAccess` defaults to enabled in v1.34. During a rolling upgrade, keep the old alpha namespace label alongside the v1.34 label until the rollback window closes.

### DRA claim sharing and downgrade

(`kubernetes-1.33.0-changelog-1.33-part-001`)

V1.33 raises the number of Pods that can share a ResourceClaim from 32 to 256. Before downgrading to v1.32.0, reduce affected claims to at most 32 entries in `status.reservedFor` so they can still be updated.

### Configuration references in claim status

**DRA configuration references in claim status** (`1.34.0`)

Starting in v1.34.2, `FromClass` configuration entries in ResourceClaim status identify the device requests they apply to.

**DRA claim config status for all requests** (`2026-08-kubernetes-release-notes-2`)

An empty `requests` list in a ResourceClaim's allocation configuration status now means the configuration applies to every request.

## Selecting devices and expressing requests

### Prioritized device alternatives

**DRA prioritized device requests** (`1.33-guide`)

Enable `DynamicResourceAllocation` and alpha `DRAPrioritizedList` to set `firstAvailable` on a device request. The scheduler tries the alternatives in order, for example one high-end GPU followed by a request for two smaller GPUs.

**DRA prioritized requests are enabled by default** (`1.34-guide`)

`DRAPrioritizedList` is enabled by default in v1.34. ResourceClaims and ResourceClaimTemplates can use `firstAvailable` without enabling the gate explicitly.

**DRA prioritized requests are locked on** (`2026-08-kubernetes-release-notes-2`)

Remove any `DRAPrioritizedList=false` override before upgrading. The gate is locked on.

### Per-claim device limits and oversized alternatives

**DRA device limit per claim** (`1.33.0`)

The v1.33.0 scheduler caps allocations at 16 devices per ResourceClaim. V1.33.1 restores the limit to 32, so upgrade the scheduler before deploying workloads that require 17 to 32 devices in a single claim.

**DRA fallback for oversized device requests** (`2026-09-kubernetes-release-notes`)

Kube-scheduler v1.37.1 names the offending request when rejecting a `ResourceClaim` request that exceeds the per-claim device limit. An oversized `firstAvailable` alternative can fall through to a smaller one.

### DRA requests for all devices

(`kubernetes-1.33.0-changelog-1.33-part-001`)

A DRA request with allocation mode `All` now requires at least one matching device on the node. Nodes with zero matches are ineligible.

### DRA devices as extended resources

**DRA devices as extended resources (alpha)** (`1.34-guide`)

Administrators can expose DRA-managed devices as extended resources so existing manifests can request them through container resources.

**Request a DeviceClass through extended resources (alpha)** (`1.35-guide`)

With `DRAExtendedResource` enabled on the API server, scheduler, and kubelet, use `deviceclass.resource.kubernetes.io/<class-name>` as a container extended resource to request a count of devices from any DeviceClass. A DeviceClass can also set `spec.extendedResourceName` to map an existing resource name, which lets a cluster use a device plugin on some nodes and DRA on others.

### Quotas for DRA device requests

(`kubernetes-1.35.0-changelog-1.35-part-001`)

With `DRAExtendedResource` enabled, set `requests.deviceclass.resource.k8s.io/<class>` in `ResourceQuota.spec.hard` to cap a class's worst-case device count. A class mapped to an extended resource also consumes `requests.<extended-resource-name>` quota.

### DRA consumable device capacity (alpha)

(`1.34-guide`)

With `DRAConsumableCapacity` enabled, drivers can advertise capacity that the scheduler divides across multiple device requests or ResourceClaims.

### Workload claims and list-valued device attributes

**DRA workload claims and device attributes (alpha)** (`1.36`)

Alpha DRA adds native ResourceClaim support at workload level and support for list-valued device attributes. Containers can receive resource attributes through the downward API.

**DRA selectors and constraints for list-valued attributes** (`changelog-1.36-part-001`)

With the alpha `DRAListTypeAttributes` gate, a device can publish up to 48 attribute values across its scalar and list attributes. Scalars act as singleton sets. `matchAttribute` requires a value common to all selected devices, and `distinctAttribute` also requires the consumable-capacity feature and checks for pairwise disjoint sets.

Use `device.attributes["dra.example.com"].model.includes("model-a")` in a CEL device selector that needs to work with either scalar or list values.

### DRA derived device attributes

(`2026-08-kubernetes-release-notes-1`)

ResourceClaims can define virtual device attributes using CEL expressions and use them in device constraints. This lets a claim match devices across drivers whose published attribute names or formats differ.

### Device consumption of node resources

**DRA devices can consume node resources (alpha)** (`1.36.0`)

Enable `DRANodeAllocatableResources` to let a driver declare CPU or memory consumption alongside device allocation through `ResourceSlice.spec.devices[].nodeAllocatableResourceMappings`.

**DRA node resource allocation modes** (`2026-08-kubernetes-release-notes-1`)

The alpha `DRANodeAllocatableResources` API distinguishes direct allocations of CPU, memory, or hugepages from host overhead allocations. Overhead claims can be shared across Pods, and Pods using DRA claims can resize ordinary resource requests and limits in place.

## Device partitions, counters, and allocation

### Partitionable devices and shared counters

**DRA overlapping device partitions** (`1.33-guide`)

With `DynamicResourceAllocation` and alpha `DRAPartitionableDevices` enabled, drivers can advertise overlapping logical partitions of a physical device. The scheduler prevents simultaneous allocation of conflicting partitions, allowing the driver to partition the device on demand.

**Partitionable DRA devices across ResourceSlices (alpha)** (`1.35-guide`)

Publish `spec.sharedCounters` in a separate ResourceSlice from the devices, then reference each shared counter set by name in the devices' `consumesCounters` entries. V1.35 permits devices in multiple slices of the same pool to consume the same counters.

### DRA beta features enabled by default

(`1.36`)

V1.36 enables partitionable devices, consumable capacity, device taints and tolerations, device binding conditions, and DRA integration with extended resources by default.

### Shared counters with multi-allocatable DRA devices

(`1.36.0`)

Use kube-scheduler v1.36.2 or later when combining partitionable devices that use shared counters with consumable device capacity. Earlier v1.36 schedulers could assign mutually exclusive partitions to different Pods in this configuration.

### False exhaustion of DRA shared counters

(`1.36.3`)

Kube-scheduler v1.36.3 fixes shared-counter accounting that could leave Pods pending even when a node had enough capacity. This affected the default feature configuration, including cases where the scheduler rejected a candidate device or allocated another share of a device.

### DRA shared counters are isolated by driver

(`changelog-1.36-part-001`)

Upgrade kube-scheduler to v1.36.4 if two DRA drivers on a node publish a pool with the same name. The allocator now keeps their shared-counter definitions independent, preventing incorrect allocation decisions for those pools.

### DRA shared-counter compatibility groups

(`2026-08-kubernetes-release-notes-1`)

With the default-off alpha `DRADeviceCompatibilityGroups` gate enabled, declare matching `compatibilityGroups` on ResourceSlice `consumesCounters` entries. The scheduler only co-allocates devices drawing from the same counter set if their groups intersect.

### Exclusive DRA device allocation

(`1.34.0`)

Kube-scheduler v1.34.4 fixes a race that could allocate the same exclusive device to two ResourceClaims. DRA drivers should check for conflicting allocations during `NodePrepareResources`.

### DRA scheduler filter timeout

(`kubernetes-1.34.0-changelog-1.34-part-001`)

The DRA scheduler plugin stops a filter attempt after 10 seconds by default. Override `FilterTimeout` in its plugin configuration or set it to `0` to disable the timeout.

### DRA allocation timeouts surface as scheduling failures

(`changelog-1.36-part-001`)

The scheduler reports DRA allocation timeouts as Pod scheduling failures and retries with per-Pod exponential backoff.

### DRA pool names influence allocation order

(`changelog-1.36-part-001`)

The allocator sorts ResourceSlices and pools lexicographically. Choose pool names in the order you want the scheduler to consider them.

## Device taints, readiness, and eviction

### DRA device taints

(`1.33-guide`)

Enable `DynamicResourceAllocation` and alpha `DRADeviceTaints` to mark individual devices unavailable. Depending on the taint effect and tolerations, this can block new allocations or evict Pods using the device.

### Previewing device eviction and changing taint effects

**Preview DRA device taint evictions (alpha)** (`1.35-guide`)

Create an alpha `DeviceTaintRule` with `effect: None` and use `kubectl describe devicetaintrules preview-device-eviction` to see how many Pods a `NoExecute` taint would evict. Switch the effect to `NoExecute` to start eviction, or recreate the dry-run rule to refresh the estimate.

```yaml
apiVersion: resource.k8s.io/v1alpha3
kind: DeviceTaintRule
metadata:
  name: preview-device-eviction
spec:
  deviceSelector:
    driver: dra.example.com
    pool: worker-1
    device: gpu-0
  taint:
    key: dra.example.com/maintenance
    effect: None
```

**Changing a device taint effect renews its timestamp** (`changelog-1.36-part-001`)

Changing the effect in a `DeviceTaintRule` now updates the taint's `timeAdded`. This applies when switching a preview rule from `None` to `NoExecute`.

### Device readiness and binding timeouts

**DRA device readiness can delay Pod binding (alpha)** (`1.34-guide`)

Device binding conditions let external controllers report when devices are ready. The scheduler waits for the required conditions in PreBind before binding the Pod to the node.

**DRA device binding timeout** (`kubernetes-1.35.0-changelog-1.35-part-001`)

Set `bindingTimeout` in the scheduler's `DynamicResources` plugin configuration to bound the PreBind wait for device readiness. The default is 10 minutes when both `DRADeviceBindingConditions` and `DRAResourceClaimDeviceStatus` are enabled.

### DRA device taint rule updates

(`1.36.3`)

With `DRADeviceTaintRules` enabled, kube-scheduler v1.36.3 applies updates to `DeviceTaintRule` objects reliably and fixes a panic when `ResourceSlice` objects change while rules exist.

### DRA request tolerations

(`kubernetes-1.35.0-changelog-1.35-part-002`)

With `DRADeviceTaints` disabled, the API server drops tolerations from both exact requests and `firstAvailable` alternatives. With the feature enabled, a Pod that tolerates a device's `NoExecute` taint is no longer immediately evicted because its toleration was lost during scheduling.

### DeviceTaintRule selector scope

(`2026-09-kubernetes-release-notes`)

In v1.37.1, a `DeviceTaintRule` with `spec.deviceSelector` omitted matches zero devices. To target every DRA device in the cluster, set an explicit empty selector in the rule.

```yaml
spec:
  deviceSelector: {}
```

### DRA device taint eviction for extended resources

(`2026-10-kubernetes-release-notes`)

A `DeviceTaintRule` with effect `NoExecute` now evicts affected Pods that use DRA-backed extended resources through `status.extendedResourceClaimStatus`.

## Workload claims and pool availability

### DRA claim reservations cover an entire PodGroup

(`changelog-1.36-part-001`)

One PodGroup reservation lets more than 256 Pods share a ResourceClaim. A ResourceClaimTemplate referenced by the group creates a single claim shared by that group's Pods.

### Workload claim opt-in and PodGroup templates

**DRA workload claims remain opt-in** (`2026-08-kubernetes-release-notes-1`)

Workload ResourceClaims are beta and still require explicit opt-in via `DRAWorkloadResourceClaims`.

**DRA claim templates for PodGroup members** (`2026-08-kubernetes-release-notes-2`)

For a Pod that belongs to a PodGroup, the ResourceClaim controller now creates claims from templates referenced by that Pod only if `DRAWorkloadResourceClaims` is enabled.

### Pool availability queries and accounting

**Query DRA pool availability before scheduling** (`changelog-1.36-part-001`)

Enable the alpha `DRAResourcePoolStatus` gate to use the `v1alpha1` `ResourcePoolStatusRequest` API. External schedulers can query available devices across pools before submitting workloads.

**DRA pool availability accounting** (`2026-08-kubernetes-release-notes-1`)

`ResourcePoolStatusRequest` now counts each device once, excludes admin access from its accounting, and treats tainted devices as unavailable. Optional fields describe partition and shareable availability.

### Filter DRA ResourceSlices by pool

(`2026-08-kubernetes-release-notes-1`)

Use `kubectl get resourceslices --field-selector spec.pool.name=worker-1` to list ResourceSlices for a given pool.

## Driver implementation, node preparation, and health

### Driver-reported device status

(`1.33-guide`)

DRA drivers can report status for each allocated device in its ResourceClaim, including standardized network interface data. This reporting is beta in v1.33.

### PodResources reports DRA allocations by default

(`1.34-guide`)

Node agents can use the kubelet's PodResources API to discover devices allocated to local Pods through DRA.

### Allocated device health in Pod status

**DRA device health in Pod status (alpha)** (`1.34-guide`)

Enable `ResourceHealthStatus` and use a DRA driver that implements the `DRAResourceHealth` gRPC service to see the health of allocated devices in the Pod's status.

**Allocated device health in Pod status** (`1.36`)

`kubectl describe pod my-pod` can now show `Unhealthy` or `Unknown` for allocated devices from either device plugins or DRA. The beta field for automated readers is `.status.containerStatuses[].allocatedResourcesStatus`.

### DRA Pods with partially prepared claims

(`1.35.0`)

On v1.35.1, the kubelet can start Pods that reference multiple ResourceClaims even if one claim has already been prepared.

### DRA drivers must explicitly publish to all nodes

(`changelog-1.36-part-001`)

The ResourceSlice controller supports `ReconcilePoolWithName` for node-owned pools that need wider visibility. Use a node selector for a subset of nodes or explicitly set `allNodes: true` for cluster-wide availability because the implicit all-nodes default has been removed.

### Device metadata through CDI

**DRA device metadata through CDI** (`changelog-1.36-part-001`)

The DRA `kubeletplugin` framework can opt in to publishing device metadata through Pod CDI mounts using CDI spec v0.5.0. In v1.36.1 the metadata reader skips unrecognized versions and reports a decode error for malformed objects or files.

**DRA device metadata versions** (`2026-08-kubernetes-release-notes-1`)

Drivers that enable beta DRA metadata must explicitly select which API versions to write. CDI spec selection is now dynamic.

### DRA ResourceSlice publishing signature

(`kubernetes-1.33.0-changelog-1.33-part-001`)

Pass `resourceslice.DriverResources` to `resourceslice.PublishResources()` in code built against the v1.33 library. The helper previously accepted `Resources`.

### DRA kubelet plugin protocol

(`kubernetes-1.34.0-changelog-1.34-part-001`)

The kubelet DRA gRPC API graduates to `v1`, deprecates `v1beta1`, and removes `v1alpha4`. Build drivers with the v1.34 `k8s.io/dynamic-resource-allocation/kubeletplugin` helper to support both `v1` and `v1beta1` during node upgrades.

### DRA plugin protobuf bindings

(`kubernetes-1.35.0-changelog-1.35-part-002`)

The Go package `k8s.io/kubelet/pkg/apis/dra` removes its deprecated gogo protobuf definitions. Use its bindings generated for `google.golang.org/protobuf`.

### DRA optional node operations

(`2026-08-kubernetes-release-notes-1`)

Enable alpha `DRAOptionalNodeOperations` to use the `SkipNodeOperations` field on ResourceSlice and ResourceClaim when an allocation needs no node-side preparation or cleanup.

### DRA driver health interface

(`2026-08-kubernetes-release-notes-1`)

Implement `WatchHealthStatus` on `k8s.io/dynamic-resource-allocation/kubeletplugin.DRAPlugin` for the stable `v1` health API. Drivers without health support can return `ErrHealthNotSupported` or configure `HealthService(false)`. The helper serves both versions by default for older kubelets, and v1.40 is slated to remove `v1alpha1`.
