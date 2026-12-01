# Workloads, Lifecycle, and Scheduling

## Resource budgets and in-place resize

### In-place Pod resize uses the resize subresource

(`1.33-guide`)

The default-enabled `InPlacePodVerticalScaling` beta lets you edit CPU and memory requests and limits for running app containers and native sidecars through `resize` with kubectl v1.32 or newer. Compare desired `spec.containers[].resources` with actual `status.containerStatuses[].resources` and migrate readers of `status.resize` to `PodResizePending` (`Deferred` or `Infeasible`) and `PodResizeInProgress` (which can report `Error`).

```sh
kubectl edit pod mypod --subresource resize
```

### Memory resize policies, support, and retry order

**In-place resize can decrease memory** (`1.34-guide`)

The in-place resize beta now supports decreasing container memory allocations on a running Pod.

**In-place resize retry order and memory checks** (`1.35-guide`)

V1.35 makes container resize stable and retries `Deferred` requests by Pod priority, then QoS class, then longest wait. Memory limit decreases use a best-effort usage check to reduce the risk of an OOM kill, and resizing the Pod-level resource budget requires a separate alpha feature gate.

**In-place memory resize policy** (`kubernetes-1.33.0-changelog-1.33-part-001`)

On v1.33, set `resizePolicy: [{resourceName: memory, restartPolicy: RestartContainer}]` on a container at creation if you need to decrease its memory limit later. The resize policy is immutable, and containers with swap enabled also require this memory policy to use in-place resize.

**Memory resize with the static Memory Manager** (`kubernetes-1.34.0-changelog-1.34-part-001`)

Resizing memory for a Guaranteed Pod on a node with the static Memory Manager policy requires `InPlacePodVerticalScalingExclusiveMemory=true`. The gate defaults to `false`.

### Pod resource budgets and resource-manager support

**Pod-level resource budgets are beta** (`1.34-guide`)

Set the Pod's shared resource budget in `spec.resources`. In v1.34, the HorizontalPodAutoscaler also supports Pod-level resource requests.

**Pod resource budgets and node support** (`kubernetes-1.34.0-changelog-1.34-part-001`)

Windows rejects Pods using `spec.resources`. On Linux in v1.34, a Pod-level budget prevents the CPU and Memory managers from contributing Topology Manager hints or providing CPU or memory alignment for the Pod.

**Downward API resource limit fallback** (`kubernetes-1.34.0-changelog-1.34-part-001`)

A Downward API `resourceFieldRef` now uses the Pod-level limit when the corresponding container limit is absent. Node allocatable remains the final fallback.

**Pod budgets can participate in topology and resource allocation** (`changelog-1.36-part-001`)

The kubelet's Topology, CPU, and Memory managers now account for `spec.resources`. A Guaranteed Pod can combine containers eligible for exclusive resources with containers using a shared allocation from the Pod budget.

**Pod-level resource manager default** (`2026-08-kubernetes-release-notes-1`)

`PodLevelResourceManagers` is disabled by default in v1.37. Check the kubelet gate if workloads rely on the CPU, Memory, and Topology Managers accounting for the Pod's resource budget.

### Pod-level resize and status fields

**Resize the Pod-level resource budget** (`1.36.0`)

The beta `InPlacePodLevelResourcesVerticalScaling` gate is on by default. For a Pod with `spec.resources` configured, update that budget through the `resize` subresource, for example with `kubectl edit pod mypod --subresource resize`.

**Pod-level resize status** (`kubernetes-1.35.0-changelog-1.35-part-001`)

Read `status.resources` for the resources set in the Pod cgroup and `status.allocatedResources` for the requested Pod budget recorded in status. Resize requests are limited to CPU and memory.

### Resize running regular init containers

(`1.36.0`)

The resize subresource also accepts resource changes for running non-sidecar init containers. Their resize policy cannot use `RestartContainer`.

### Pod resize can fail at admission

(`changelog-1.36-part-001`)

Handle an immediate error from the resize request if it exceeds the assigned node's allocatable capacity or the node OS lacks resize support. In these cases admission rejects the request before an `Infeasible` status can be recorded.

### Pod-level resize can be rejected by the runtime

(`changelog-1.36-part-002`)

The container runtime or an NRI plugin can reject Pod-level resource changes during in-place resize.

### Deferred in-place resize preemption

(`2026-08-kubernetes-release-notes-1`)

Enable the alpha `InPlacePodVerticalScalingSchedulerPreemption` gate to let the scheduler preempt lower-priority Pods to make room for a higher-priority Pod's deferred in-place resize.

## Container lifecycle and Pod status

### Native sidecar shutdown and rollback behavior

**Native sidecar shutdown order** (`1.33-guide`)

Kubelet stops native sidecars after app containers, in reverse order of their entries in `spec.initContainers`. App containers can consume the entire Pod termination grace period, so tooling should allow for nonzero sidecar exit codes during Pod termination.

**Native sidecar rollback gate** (`kubernetes-1.33.0-changelog-1.33-part-001`)

V1.33 provides the temporary `LegacySidecarContainers=true` setting to restore the legacy code path. It defaults to `false` and is specific to v1.33.

### Custom container stop signals

(`1.33-guide`)

Enable alpha `ContainerStopSignals`, set the Pod OS with `spec.os.name: linux`, and use `lifecycle.stopSignal: SIGUSR1` on a container to override its termination signal. Without an override, kubelet uses the image's stop signal if set, then the runtime default.

### Per-container restart rules

**Per-container restart rules (alpha)** (`1.34-guide`)

Enable `ContainerRestartRules` to set a container's own `restartPolicy` and use `restartPolicyRules` to override it for selected exit codes.

**Per-container restart rules are enabled by default** (`kubernetes-1.35.0-changelog-1.35-part-002`)

The beta `ContainerRestartRules` gate is on by default. Kubelet also stops probing terminated containers that have no matching restart policy or rule.

### Environment variables from runtime files

**Environment variables from runtime files (alpha)** (`1.34-guide`)

With `EnvFiles` enabled, an init container can write environment values into a file for kubelet to load when starting a later container.

**Runtime environment file syntax** (`kubernetes-1.35.0-changelog-1.35-part-001`)

`EnvFiles` is beta and enabled by default. Write values in single quotes using the supported shell subset, for example `APP_MODE='production'` in the file consumed by kubelet.

### Track which Pod generation was processed

(`1.35-guide`)

A Pod spec update increments `metadata.generation`. Compare it with `status.observedGeneration` to see which spec the kubelet processed, and with each `status.conditions[].observedGeneration` to check whether that condition reflects the current spec.

### Node topology labels on Pods

(`1.35-guide`)

V1.35 copies available node region and zone labels onto Pods. To expose the zone as an environment variable, set the downward API `valueFrom.fieldRef.fieldPath` to `metadata.labels['topology.kubernetes.io/zone']`.

### Literal dollar signs before multibyte characters

(`1.35.0`)

V1.35.1 fixes a Pod startup failure triggered by an environment variable value containing a literal `$` immediately followed by a multibyte character. This container configuration works with the fix.

```yaml
env:
  - name: LABEL
    value: '$é'
```

### Restart-all container rules are enabled by default

(`changelog-1.36-part-001`)

`RestartAllContainersOnContainerExits` is beta and on by default in v1.36. A rule using the `RestartAllContainers` action can restart the Pod's containers in place, and the kubelet retains their previous logs.

### Pod hostname overrides

**Pod hostname override** (`kubernetes-1.34.0-changelog-1.34-part-001`)

Enable `HostnameOverride` and set `spec.hostnameOverride: worker-7.example.com` to give a Pod a hostname that is an RFC 1123 DNS subdomain.

**Pod hostname overrides are enabled by default** (`kubernetes-1.35.0-changelog-1.35-part-002`)

The beta `HostnameOverride` gate is on by default, so Pods can set `spec.hostnameOverride` without enabling it explicitly.

### Coordinated Pod eviction

(`2026-08-kubernetes-release-notes-1`)

`Pod.spec.evictionResponders` works with `EvictionRequest` and `Eviction` resources so requesters and responders can coordinate graceful Pod eviction.

## Jobs, StatefulSets, Deployments, and autoscaling

### Indexed Job failure handling

(`1.33-guide`)

Use `spec.backoffLimitPerIndex` to budget retries independently, or a `podFailurePolicy` rule with `action: FailIndex` to fail a matching index immediately. The controller lists failed indexes in `status.failedIndexes` and terminates the Job early when their count exceeds `spec.maxFailedIndexes`.

### Indexed Job success criteria

(`1.33-guide`)

In `spec.successPolicy.rules`, combining `succeededIndexes` and `succeededCount` counts successes only within the listed indexes, so a leader's success can finish the Job. A matching rule yields `SuccessCriteriaMet` before remaining Pods are terminated and `Complete` is set.

```yaml
spec:
  completionMode: Indexed
  completions: 10
  successPolicy:
    rules:
    - succeededIndexes: "0"
      succeededCount: 1
```

### StatefulSet revisions across upgrades

(`1.34.0`)

The default-enabled `StatefulSetSemanticRevisionComparison` gate in kube-controller-manager v1.34.2 prevents an unnecessary rollout of existing StatefulSets during a v1.33-to-v1.34 control-plane upgrade.

### StatefulSet rollout availability budgets

**StatefulSet rollout availability budget** (`1.35-guide`)

The beta `spec.updateStrategy.rollingUpdate.maxUnavailable` field is available by default in v1.35 and accepts a positive integer or a percentage. It defaults to `1`, and `spec.podManagementPolicy: Parallel` lets a rolling update make use of a wider budget.

**StatefulSet availability budget is off by default** (`1.36.0`)

V1.36 disables `MaxUnavailableStatefulSet` by default after a regression in parallel Pod management. Check the gate on kube-controller-manager if your rollout uses `spec.updateStrategy.rollingUpdate.maxUnavailable`.

**StatefulSet availability budget default** (`2026-08-kubernetes-release-notes-1`)

`MaxUnavailableStatefulSet` is enabled by default again in v1.37, so rolling updates can use `spec.updateStrategy.rollingUpdate.maxUnavailable` without a gate override.

### Per-direction HPA tolerance

(`1.35-guide`)

V1.35 enables configurable HPA tolerance by default. For example, `spec.behavior.scaleUp.tolerance: 0.05` configures a 5% scale-up tolerance for this HPA.

### Editing resources on suspended Jobs

**Change container resources on a suspended Job (alpha)** (`1.35-guide`)

Enable `MutablePodResourcesForSuspendedJobs`, set the Job's `spec.suspend` to `true`, and edit requests or limits in its Pod template. Resume the same Job to run with the revised resources and retain its completion history.

**Suspended Job resource edits are enabled by default** (`1.36`)

The beta `MutablePodResourcesForSuspendedJobs` gate is on by default in v1.36. For a Job that was running, wait for its Pods to terminate after suspension before changing container requests or limits.

### Editing scheduling directives on suspended Jobs

**Edit scheduling directives on suspended Jobs** (`1.36.0`)

`MutableSchedulingDirectivesForSuspendedJobs` is enabled by default in v1.36. Use v1.36.2 or later to change the Pod template's node selector, affinity, or tolerations even before the Job controller records the suspension condition.

**Scheduling directives on suspended Jobs** (`kubernetes-1.35.0-changelog-1.35-part-001`)

Enable the alpha `MutableSchedulingDirectivesForSuspendedJobs` gate to edit Pod template scheduling directives on a suspended Job. With the gate enabled, the Job controller also clears `.status.startTime` on suspension.

### StatefulSet service name validation

(`kubernetes-1.33.0-changelog-1.33-part-001`)

When supplied on a new StatefulSet, `spec.serviceName` must pass DNS-1123 validation. The field is optional. Recreate an older StatefulSet with a valid value if its invalid service name prevents Pod creation.

### Count terminating Deployment and ReplicaSet Pods

(`kubernetes-1.33.0-changelog-1.33-part-002`)

Enable `DeploymentReplicaSetTerminatingReplicas=true` to read the number of terminating Pods from `.status.terminatingReplicas` on Deployments and ReplicaSets.

### Missing HPA container metrics

(`kubernetes-1.33.0-changelog-1.33-part-002`)

For missing samples, an HPA using `ContainerResource` now applies the same calculation rules as an HPA using `Resource` metrics.

### StatefulSet Recreate updates

(`2026-08-kubernetes-release-notes-1`)

Set `spec.updateStrategy.type: Recreate` to delete every Pod and wait for complete termination before creating the new revision. The StatefulSet follows its `podManagementPolicy` when creating replacements.

### HorizontalPodAutoscaler scale-to-zero default

(`2026-08-kubernetes-release-notes-1`)

The HPA feature for autoscaling to and from zero replicas is enabled by default in v1.37.

### Job reconciliation after name reuse

(`2026-10-kubernetes-release-notes`)

A Job recreated under the same name now reconciles even if the deleted Job still had pending Pod expectations.

## Placement, taints, and scheduling diagnostics

### Scheduling reserves native sidecar host ports

(`1.33.0`)

Starting in v1.33.6, the scheduler's NodePorts plugin accounts for `hostPort` on restartable init containers. Those ports can prevent placement of another Pod that requests a conflicting host port on the same node.

### Pod nomination and scheduler ownership

**Pod nomination can signal pending placement (alpha)** (`1.34-guide`)

With `NominatedNodeNameForExpectation` enabled, the scheduler can set `status.nominatedNodeName` for a Pod it intends to bind. Autoscalers can account for that pending placement.

**Scheduler ownership of Pod nomination** (`kubernetes-1.35.0-changelog-1.35-part-001`)

The default-enabled `ClearingNominatedNodeNameAfterBinding` gate clears a Pod's nomination after binding, and the scheduler clears it after scheduling or binding failures. External autoscalers should avoid overwriting `status.nominatedNodeName`.

### Asynchronous scheduler API calls and throttling

**Asynchronous scheduler API calls** (`1.34.0`)

Kube-scheduler v1.34.2 disables `SchedulerAsyncAPICalls` because its interaction with asynchronous preemption can degrade scheduling under high API-server load.

**Scheduler API throttling in v1.35.0** (`1.35.0`)

API client throttling can slow down scheduling in v1.35.0. Kube-scheduler v1.35.1 disables the `SchedulerAsyncAPICalls` feature gate to fix this regression.

### Untolerated taint diagnostics

(`1.34.0`)

Starting in v1.34.2, Pod status messages for scheduling failures omit the keys and values of untolerated taints. Inspect the candidate Nodes' `spec.taints` to find the missing tolerations.

### Balanced resource scoring accounts for existing workloads

(`changelog-1.36-part-002`)

`NodeResourcesBalancedAllocation` now considers resource balance both before and after the candidate Pod is added. Existing scheduler profiles can rank nodes differently with the same plugin weights.

### Storage capacity scoring

(`kubernetes-1.33.0-changelog-1.33-part-001`)

Replace `VolumeCapacityPriority` with the opt-in alpha `StorageCapacityScoring` gate. The new scoring behavior prefers the node with the most allocatable storage capacity.

### Node selector values are validated at Pod creation

(`kubernetes-1.33.0-changelog-1.33-part-002`)

The API server now validates the `values` in Pod `NodeSelectorRequirement` entries when creating Pods. Check node affinity in workload templates if replacement Pods are rejected.

### Topology spread selector merging

(`kubernetes-1.34.0-changelog-1.34-part-001`)

`MatchLabelKeysInPodTopologySpreadSelectorMerge` is enabled by default and merges `matchLabelKeys` into `topologySpreadConstraints[].labelSelector` at admission. Schedule affected Pods created on v1.32 while still on v1.33 before completing the upgrade to v1.34.

### Numeric taint tolerations

(`kubernetes-1.35.0-changelog-1.35-part-001`)

In a numeric toleration, `Gt` and `Lt` compare the taint value against the toleration's threshold. For example, this toleration matches a `priority` taint whose numeric value exceeds 4.

```yaml
tolerations:
  - key: priority
    operator: Gt
    value: "4"
    effect: NoSchedule
```

## Workload and PodGroup scheduling

### Workload and PodGroup APIs and migration

**Workload-aware Job scheduling (alpha)** (`1.36`)

The Job controller integrates with the revised `Workload` API and the separate `PodGroup` API. The new gang-scheduling cycle requires the entire group to be schedulable before proceeding with binding.

**Alpha Workload and PodGroup API version** (`1.36.0`)

Use `scheduling.k8s.io/v1alpha2` for the revised Workload and PodGroup types. The `v1alpha1` Workload API is removed, and the scheduler reports group placement through the PodGroup's `PodGroupScheduled` condition.

**Workload-aware scheduling API migration** (`2026-08-kubernetes-release-notes-1`)

Remove all `scheduling.k8s.io/v1alpha2` objects before upgrading from v1.36 to v1.37. Use `scheduling.k8s.io/v1beta1` for Workload and PodGroup, update `disruptionMode` from an enum to a struct, replace `podGroupTemplateRef` with `workloadRef` on PodGroups, and watch `PodGroupInitiallyScheduled` for first placement.

### Topology-aware PodGroup placement (alpha)

(`1.36.0`)

Enable `TopologyAwareWorkloadScheduling` to give PodGroups placement constraints. Custom scheduler plugins can generate and score candidate group placements through `PlacementGenerate` and `PlacementScore`.

### PodGroup preemption and core feature gates

**PodGroup preemption** (`changelog-1.36-part-001`)

Enable `WorkloadAwarePreemption` for the scheduler to consider preemption for the whole PodGroup when it cannot place the group. The Workload and PodGroup APIs expose `disruptionMode`, `priorityClassName`, and `priority` for these decisions.

**Core workload-aware scheduling gate** (`2026-08-kubernetes-release-notes-1`)

Replace `GangScheduling` and `WorkloadAwarePreemption` overrides with `GenericWorkload` for core workload-aware scheduling.

### PodGroup admission and deletion protection

(`changelog-1.36-part-002`)

A PodGroup that references a Workload must refer to an existing Workload and match its declared `PodGroupTemplate`. PodGroups also gain deletion protection.

### Workload permissions in default roles

(`changelog-1.36-part-002`)

The default `admin` ClusterRole gains read and write permissions for Workloads. The `edit` role gains write permissions and `view` gains read permissions.

### CompositePodGroup API

(`2026-08-kubernetes-release-notes-1`)

Enable the `CompositePodGroup` gate to use `scheduling.k8s.io/v1alpha3` CompositePodGroups. The API supports `disruptionMode` and `preemptionPolicy` for workload-aware preemption.

### PodGroup scheduling updates

(`2026-08-kubernetes-release-notes-1`)

You can update `minCount` on a PodGroup or PodGroupTemplate after creation. Template edits apply to future PodGroups, and the scheduler requires member Pod priorities to match the group's priority.

### PodGroup scheduler plugin preemption

(`2026-08-kubernetes-release-notes-1`)

Use `PodGroupPostFilter` to handle an unschedulable PodGroup. During a group scheduling cycle, the scheduler skips per-Pod `PostFilter` and runs `PodGroupPostFilter` if the group as a whole is unschedulable.

## Custom scheduler plugins

### PreFilter and PreBind plugin compatibility

**Scheduler PreBind plugin compatibility** (`1.36.0`)

Update custom `PreBindPreFlight` implementations to return a `PreBindPreFlightResult` alongside their status. Return a result with `AllowParallel: true` to opt in to parallel execution, or return a nil result to keep sequential execution.

**Scheduler plugin interface changes** (`kubernetes-1.34.0-changelog-1.34-part-001`)

Custom `PreFilter` plugins now receive the node information list as an argument. Implement `PreBindPreFlight` on custom `PreBindPlugin`s. Returning `Skip` from that method skips the plugin's `PreBind` call.

### Scheduler workload plugin type rename

(`changelog-1.36-part-001`)

Update custom plugins that use `Handle.WorkloadManager` to use `PodGroupState`, the new name for `PodGroupInfo`.

### PostFilter plugins report preempted Pods

(`changelog-1.36-part-002`)

Populate the list of preempted Pods in `PostFilterResult` when a custom scheduler plugin's `PostFilter` method preempts Pods. A nil result indicates that the plugin preempted no Pods.

### Scheduler score constants

(`changelog-1.36-part-002`)

Replace the deprecated `MinNodeScore` and `MaxNodeScore` constants with `MinScore` and `MaxScore` in custom scheduler plugins.

### Scheduler toleration update action

(`kubernetes-1.33.0-changelog-1.33-part-001`)

Custom scheduler plugins must replace the event action `UpdatePodTolerations` with `UpdatePodToleration`.

### Node information in scheduler score plugins

(`kubernetes-1.33.0-changelog-1.33-part-001`)

Update custom `ScorePlugin` implementations to accept a `*framework.NodeInfo` in the node argument of `Score`. Use the supplied node information when computing the score.

### Scheduler framework imports and interfaces

**Scheduler framework imports** (`kubernetes-1.34.0-changelog-1.34-part-001`)

Import the moved framework types, including `NodeInfo`, `CycleState`, `Status`, and `ClusterEvent`, from `k8s.io/kube-scheduler/framework`. Use the `NodeInfo` accessors where code previously accessed fields directly, and update plugin signatures to use the new `CycleState` interface.

**Scheduler plugin interface imports** (`kubernetes-1.35.0-changelog-1.35-part-001`)

Import plugin interfaces such as `FilterPlugin`, `ScorePlugin`, and `Handle` from `k8s.io/kube-scheduler/framework`. This package also provides the `Parallelizer` interface, while the concrete type remains in the Kubernetes scheduler implementation.

## Namespace deletion and retired workload gates

### Namespace deletion removes Pods first

(`1.34-guide`)

The namespace controller removes Pods before deleting other namespaced resources. NetworkPolicies therefore stay in place while the Pods are terminating.

### Locked and removed workload feature gates

(`kubernetes-1.33.0-changelog-1.33-part-002`)

Remove explicit `SidecarContainers` overrides because the gate is locked on and scheduled for removal in v1.36. Remove `AppArmor`, `AppArmorFields`, `JobPodFailurePolicy`, and `PDBUnhealthyPodEvictionPolicy` from feature-gate settings because those gates have already been removed.

### Separate taint eviction controller gate

(`kubernetes-1.34.0-changelog-1.34-part-002`)

`SeparateTaintEvictionController` is stable and enabled unconditionally. Remove any `false` override from the controller-manager's feature-gate settings.

### Removed Pod disruption condition gate

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Remove `PodDisruptionConditions` from component feature-gate settings. The feature gate has been removed after graduation.
