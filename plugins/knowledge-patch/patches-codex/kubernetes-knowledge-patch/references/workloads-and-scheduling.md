# Workloads, Lifecycle, and Scheduling

## Container and Pod resources, resize, and status

### In-place container resize, status, and memory policy

*Attribution: 1.33-guide.*

The default-enabled `InPlacePodVerticalScaling` beta lets you edit CPU and memory requests and limits for running app containers and native sidecars through `resize` with kubectl v1.32 or newer. Compare desired `spec.containers[].resources` with actual `status.containerStatuses[].resources` and migrate readers of `status.resize` to `PodResizePending` (`Deferred` or `Infeasible`) and `PodResizeInProgress` (which can report `Error`).

```sh
kubectl edit pod mypod --subresource resize
```

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

On v1.33, set `resizePolicy: [{resourceName: memory, restartPolicy: RestartContainer}]` on a container at creation if you need to decrease its memory limit later. The resize policy is immutable, and containers with swap enabled also require this memory policy to use in-place resize.

*Attribution: 1.34-guide.*

The in-place resize beta now supports decreasing container memory allocations on a running Pod.

*Attribution: 1.35-guide.*

V1.35 makes container resize stable and retries `Deferred` requests by Pod priority, then QoS class, then longest wait. Memory limit decreases use a best-effort usage check to reduce the risk of an OOM kill, and resizing the Pod-level resource budget requires a separate alpha feature gate.

### Pod resource budgets, resize, and resource managers

*Attribution: 1.34-guide.*

Set the Pod's shared resource budget in `spec.resources`. In v1.34, the HorizontalPodAutoscaler also supports Pod-level resource requests.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Windows rejects Pods using `spec.resources`. On Linux in v1.34, a Pod-level budget prevents the CPU and Memory managers from contributing Topology Manager hints or providing CPU or memory alignment for the Pod.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

A Downward API `resourceFieldRef` now uses the Pod-level limit when the corresponding container limit is absent. Node allocatable remains the final fallback.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Read `status.resources` for the resources set in the Pod cgroup and `status.allocatedResources` for the requested Pod budget recorded in status. Resize requests are limited to CPU and memory.

*Attribution: 1.36.0.*

The beta `InPlacePodLevelResourcesVerticalScaling` gate is on by default. For a Pod with `spec.resources` configured, update that budget through the `resize` subresource, for example with `kubectl edit pod mypod --subresource resize`.

*Attribution: changelog-1.36-part-001.*

The kubelet's Topology, CPU, and Memory managers now account for `spec.resources`. A Guaranteed Pod can combine containers eligible for exclusive resources with containers using a shared allocation from the Pod budget.

*Attribution: 2026-08-kubernetes-release-notes-1.*

`PodLevelResourceManagers` is disabled by default in v1.37. Check the kubelet gate if workloads rely on the CPU, Memory, and Topology Managers accounting for the Pod's resource budget.

### Memory resize with the static Memory Manager

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Resizing memory for a Guaranteed Pod on a node with the static Memory Manager policy requires `InPlacePodVerticalScalingExclusiveMemory=true`. The gate defaults to `false`.

### Resize running regular init containers

*Attribution: 1.36.0.*

The resize subresource also accepts resource changes for running non-sidecar init containers. Their resize policy cannot use `RestartContainer`.

### Admission and runtime rejection of resize

*Attribution: changelog-1.36-part-001.*

Handle an immediate error from the resize request if it exceeds the assigned node's allocatable capacity or the node OS lacks resize support. In these cases admission rejects the request before an `Infeasible` status can be recorded.

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

The container runtime or an NRI plugin can reject Pod-level resource changes during in-place resize.

### Deferred in-place resize preemption

*Attribution: 2026-08-kubernetes-release-notes-1.*

Enable the alpha `InPlacePodVerticalScalingSchedulerPreemption` gate to let the scheduler preempt lower-priority Pods to make room for a higher-priority Pod's deferred in-place resize.

### Track which Pod generation was processed

*Attribution: 1.35-guide.*

A Pod spec update increments `metadata.generation`. Compare it with `status.observedGeneration` to see which spec the kubelet processed, and with each `status.conditions[].observedGeneration` to check whether that condition reflects the current spec.

## Container lifecycle, environment, and eviction

### Native sidecar shutdown order

*Attribution: 1.33-guide.*

Kubelet stops native sidecars after app containers, in reverse order of their entries in `spec.initContainers`. App containers can consume the entire Pod termination grace period, so tooling should allow for nonzero sidecar exit codes during Pod termination.

### Native sidecar rollback gate

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

V1.33 provides the temporary `LegacySidecarContainers=true` setting to restore the legacy code path. It defaults to `false` and is specific to v1.33.

### Custom container stop signals

*Attribution: 1.33-guide.*

Enable alpha `ContainerStopSignals`, set the Pod OS with `spec.os.name: linux`, and use `lifecycle.stopSignal: SIGUSR1` on a container to override its termination signal. Without an override, kubelet uses the image's stop signal if set, then the runtime default.

### Per-container and whole-Pod restart rules

*Attribution: 1.34-guide.*

Enable `ContainerRestartRules` to set a container's own `restartPolicy` and use `restartPolicyRules` to override it for selected exit codes.

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

The beta `ContainerRestartRules` gate is on by default. Kubelet also stops probing terminated containers that have no matching restart policy or rule.

*Attribution: changelog-1.36-part-001.*

`RestartAllContainersOnContainerExits` is beta and on by default in v1.36. A rule using the `RestartAllContainers` action can restart the Pod's containers in place, and the kubelet retains their previous logs.

### Environment values from runtime files

*Attribution: 1.34-guide.*

With `EnvFiles` enabled, an init container can write environment values into a file for kubelet to load when starting a later container.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

`EnvFiles` is beta and enabled by default. Write values in single quotes using the supported shell subset, for example `APP_MODE='production'` in the file consumed by kubelet.

### Literal dollar signs before multibyte characters

*Attribution: 1.35.0.*

V1.35.1 fixes a Pod startup failure triggered by an environment variable value containing a literal `$` immediately followed by a multibyte character. This container configuration works with the fix.

```yaml
env:
  - name: LABEL
    value: '$é'
```

### Exec probe timeouts are mandatory

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

`ExecProbeTimeout` is locked on. Remove any `ExecProbeTimeout=false` override from kubelet configuration. Exec probes enforce their configured `timeoutSeconds`.

### Termination grace period override gate is locked

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

Remove any override that disables `AllowOverwriteTerminationGracePeriodSeconds` from the kubelet's feature-gate settings.

### New probe transports

*Attribution: 2026-08-kubernetes-release-notes-1.*

The `httpGet.protocol` field supports cleartext HTTP/2 for liveness, readiness, and startup probes. Kubelet also supports TLS for gRPC probes behind a feature gate.

### Coordinated Pod eviction

*Attribution: 2026-08-kubernetes-release-notes-1.*

`Pod.spec.evictionResponders` works with `EvictionRequest` and `Eviction` resources so requesters and responders can coordinate graceful Pod eviction.

### Removed Pod disruption condition gate

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Remove `PodDisruptionConditions` from component feature-gate settings. The feature gate has been removed after graduation.

### Locked and removed workload feature gates

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Remove explicit `SidecarContainers` overrides because the gate is locked on and scheduled for removal in v1.36. Remove `AppArmor`, `AppArmorFields`, `JobPodFailurePolicy`, and `PDBUnhealthyPodEvictionPolicy` from feature-gate settings because those gates have already been removed.

## Jobs, StatefulSets, Deployments, and autoscaling

### Indexed Job failure handling

*Attribution: 1.33-guide.*

Use `spec.backoffLimitPerIndex` to budget retries independently, or a `podFailurePolicy` rule with `action: FailIndex` to fail a matching index immediately. The controller lists failed indexes in `status.failedIndexes` and terminates the Job early when their count exceeds `spec.maxFailedIndexes`.

### Indexed Job success criteria

*Attribution: 1.33-guide.*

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

### Resource edits on suspended Jobs

*Attribution: 1.35-guide.*

Enable `MutablePodResourcesForSuspendedJobs`, set the Job's `spec.suspend` to `true`, and edit requests or limits in its Pod template. Resume the same Job to run with the revised resources and retain its completion history.

*Attribution: 1.36.*

The beta `MutablePodResourcesForSuspendedJobs` gate is on by default in v1.36. For a Job that was running, wait for its Pods to terminate after suspension before changing container requests or limits.

### Scheduling edits on suspended Jobs

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Enable the alpha `MutableSchedulingDirectivesForSuspendedJobs` gate to edit Pod template scheduling directives on a suspended Job. With the gate enabled, the Job controller also clears `.status.startTime` on suspension.

*Attribution: 1.36.0.*

`MutableSchedulingDirectivesForSuspendedJobs` is enabled by default in v1.36. Use v1.36.2 or later to change the Pod template's node selector, affinity, or tolerations even before the Job controller records the suspension condition.

### Job reconciliation after name reuse

*Attribution: 2026-10-kubernetes-release-notes.*

A Job recreated under the same name now reconciles even if the deleted Job still had pending Pod expectations.

### StatefulSet rolling-update availability budgets

*Attribution: 1.35-guide.*

The beta `spec.updateStrategy.rollingUpdate.maxUnavailable` field is available by default in v1.35 and accepts a positive integer or a percentage. It defaults to `1`, and `spec.podManagementPolicy: Parallel` lets a rolling update make use of a wider budget.

*Attribution: 1.36.0.*

V1.36 disables `MaxUnavailableStatefulSet` by default after a regression in parallel Pod management. Check the gate on kube-controller-manager if your rollout uses `spec.updateStrategy.rollingUpdate.maxUnavailable`.

*Attribution: 2026-08-kubernetes-release-notes-1.*

`MaxUnavailableStatefulSet` is enabled by default again in v1.37, so rolling updates can use `spec.updateStrategy.rollingUpdate.maxUnavailable` without a gate override.

### StatefulSet Recreate updates

*Attribution: 2026-08-kubernetes-release-notes-1.*

Set `spec.updateStrategy.type: Recreate` to delete every Pod and wait for complete termination before creating the new revision. The StatefulSet follows its `podManagementPolicy` when creating replacements.

### StatefulSet revisions across upgrades

*Attribution: 1.34.0.*

The default-enabled `StatefulSetSemanticRevisionComparison` gate in kube-controller-manager v1.34.2 prevents an unnecessary rollout of existing StatefulSets during a v1.33-to-v1.34 control-plane upgrade.

### StatefulSet service name validation

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

When supplied on a new StatefulSet, `spec.serviceName` must pass DNS-1123 validation. The field is optional. Recreate an older StatefulSet with a valid value if its invalid service name prevents Pod creation.

### Count terminating Deployment and ReplicaSet Pods

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Enable `DeploymentReplicaSetTerminatingReplicas=true` to read the number of terminating Pods from `.status.terminatingReplicas` on Deployments and ReplicaSets.

### Per-direction HPA tolerance

*Attribution: 1.35-guide.*

V1.35 enables configurable HPA tolerance by default. For example, `spec.behavior.scaleUp.tolerance: 0.05` configures a 5% scale-up tolerance for this HPA.

### Missing HPA container metrics

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

For missing samples, an HPA using `ContainerResource` now applies the same calculation rules as an HPA using `Resource` metrics.

### HorizontalPodAutoscaler scale-to-zero default

*Attribution: 2026-08-kubernetes-release-notes-1.*

The HPA feature for autoscaling to and from zero replicas is enabled by default in v1.37.

## Pod placement, taints, topology, and scheduler behavior

### Scheduling reserves native sidecar host ports

*Attribution: 1.33.0.*

Starting in v1.33.6, the scheduler's NodePorts plugin accounts for `hostPort` on restartable init containers. Those ports can prevent placement of another Pod that requests a conflicting host port on the same node.

### Untolerated taint diagnostics

*Attribution: 1.34.0.*

Starting in v1.34.2, Pod status messages for scheduling failures omit the keys and values of untolerated taints. Inspect the candidate Nodes' `spec.taints` to find the missing tolerations.

### Pod nomination and scheduler ownership

*Attribution: 1.34-guide.*

With `NominatedNodeNameForExpectation` enabled, the scheduler can set `status.nominatedNodeName` for a Pod it intends to bind. Autoscalers can account for that pending placement.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

The default-enabled `ClearingNominatedNodeNameAfterBinding` gate clears a Pod's nomination after binding, and the scheduler clears it after scheduling or binding failures. External autoscalers should avoid overwriting `status.nominatedNodeName`.

### Node topology labels on Pods

*Attribution: 1.35-guide.*

V1.35 copies available node region and zone labels onto Pods. To expose the zone as an environment variable, set the downward API `valueFrom.fieldRef.fieldPath` to `metadata.labels['topology.kubernetes.io/zone']`.

### Node selector values are validated at Pod creation

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The API server now validates the `values` in Pod `NodeSelectorRequirement` entries when creating Pods. Check node affinity in workload templates if replacement Pods are rejected.

### Topology spread selector merging

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

`MatchLabelKeysInPodTopologySpreadSelectorMerge` is enabled by default and merges `matchLabelKeys` into `topologySpreadConstraints[].labelSelector` at admission. Schedule affected Pods created on v1.32 while still on v1.33 before completing the upgrade to v1.34.

### Numeric taint tolerations

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

In a numeric toleration, `Gt` and `Lt` compare the taint value against the toleration's threshold. For example, this toleration matches a `priority` taint whose numeric value exceeds 4.

```yaml
tolerations:
  - key: priority
    operator: Gt
    value: "4"
    effect: NoSchedule
```

### Asynchronous scheduler API calls and throttling

*Attribution: 1.34.0.*

Kube-scheduler v1.34.2 disables `SchedulerAsyncAPICalls` because its interaction with asynchronous preemption can degrade scheduling under high API-server load.

*Attribution: 1.35.0.*

API client throttling can slow down scheduling in v1.35.0. Kube-scheduler v1.35.1 disables the `SchedulerAsyncAPICalls` feature gate to fix this regression.

### Balanced resource scoring accounts for existing workloads

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

`NodeResourcesBalancedAllocation` now considers resource balance both before and after the candidate Pod is added. Existing scheduler profiles can rank nodes differently with the same plugin weights.

### Storage capacity scoring

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Replace `VolumeCapacityPriority` with the opt-in alpha `StorageCapacityScoring` gate. The new scoring behavior prefers the node with the most allocatable storage capacity.

## Workload-aware scheduling and PodGroups

### Workload and PodGroup API migration

*Attribution: 1.36.*

The Job controller integrates with the revised `Workload` API and the separate `PodGroup` API. The new gang-scheduling cycle requires the entire group to be schedulable before proceeding with binding.

*Attribution: 1.36.0.*

Use `scheduling.k8s.io/v1alpha2` for the revised Workload and PodGroup types. The `v1alpha1` Workload API is removed, and the scheduler reports group placement through the PodGroup's `PodGroupScheduled` condition.

*Attribution: 2026-08-kubernetes-release-notes-1.*

Remove all `scheduling.k8s.io/v1alpha2` objects before upgrading from v1.36 to v1.37. Use `scheduling.k8s.io/v1beta1` for Workload and PodGroup, update `disruptionMode` from an enum to a struct, replace `podGroupTemplateRef` with `workloadRef` on PodGroups, and watch `PodGroupInitiallyScheduled` for first placement.

*Attribution: 2026-08-kubernetes-release-notes-1.*

Replace `GangScheduling` and `WorkloadAwarePreemption` overrides with `GenericWorkload` for core workload-aware scheduling.

### Topology-aware PodGroup placement (alpha)

*Attribution: 1.36.0.*

Enable `TopologyAwareWorkloadScheduling` to give PodGroups placement constraints. Custom scheduler plugins can generate and score candidate group placements through `PlacementGenerate` and `PlacementScore`.

### PodGroup preemption

*Attribution: changelog-1.36-part-001.*

Enable `WorkloadAwarePreemption` for the scheduler to consider preemption for the whole PodGroup when it cannot place the group. The Workload and PodGroup APIs expose `disruptionMode`, `priorityClassName`, and `priority` for these decisions.

### PodGroup admission and deletion protection

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

A PodGroup that references a Workload must refer to an existing Workload and match its declared `PodGroupTemplate`. PodGroups also gain deletion protection.

### Workload permissions in default roles

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

The default `admin` ClusterRole gains read and write permissions for Workloads. The `edit` role gains write permissions and `view` gains read permissions.

### CompositePodGroup API

*Attribution: 2026-08-kubernetes-release-notes-1.*

Enable the `CompositePodGroup` gate to use `scheduling.k8s.io/v1alpha3` CompositePodGroups. The API supports `disruptionMode` and `preemptionPolicy` for workload-aware preemption.

### PodGroup scheduling updates

*Attribution: 2026-08-kubernetes-release-notes-1.*

You can update `minCount` on a PodGroup or PodGroupTemplate after creation. Template edits apply to future PodGroups, and the scheduler requires member Pod priorities to match the group's priority.

### PodGroup scheduler plugin preemption

*Attribution: 2026-08-kubernetes-release-notes-1.*

Use `PodGroupPostFilter` to handle an unschedulable PodGroup. During a group scheduling cycle, the scheduler skips per-Pod `PostFilter` and runs `PodGroupPostFilter` if the group as a whole is unschedulable.

## Scheduler plugin interfaces

### Scheduler toleration update action

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Custom scheduler plugins must replace the event action `UpdatePodTolerations` with `UpdatePodToleration`.

### Node information in scheduler score plugins

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Update custom `ScorePlugin` implementations to accept a `*framework.NodeInfo` in the node argument of `Score`. Use the supplied node information when computing the score.

### PreFilter and PreBind plugin compatibility

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Custom `PreFilter` plugins now receive the node information list as an argument. Implement `PreBindPreFlight` on custom `PreBindPlugin`s. Returning `Skip` from that method skips the plugin's `PreBind` call.

*Attribution: 1.36.0.*

Update custom `PreBindPreFlight` implementations to return a `PreBindPreFlightResult` alongside their status. Return a result with `AllowParallel: true` to opt in to parallel execution, or return a nil result to keep sequential execution.

### Scheduler framework imports

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001, kubernetes-1.35.0-changelog-1.35-part-001.*

In v1.34, import moved framework types, including `NodeInfo`, `CycleState`, `Status`, and `ClusterEvent`, from `k8s.io/kube-scheduler/framework`. Use `NodeInfo` accessors in place of direct field access, and update plugin signatures to use the new `CycleState` interface. In v1.35, import plugin interfaces such as `FilterPlugin`, `ScorePlugin`, and `Handle` from the same package; it also provides the `Parallelizer` interface, while the concrete type remains in the Kubernetes scheduler implementation.

### Scheduler workload plugin type rename

*Attribution: changelog-1.36-part-001.*

Update custom plugins that use `Handle.WorkloadManager` to use `PodGroupState`, the new name for `PodGroupInfo`.

### PostFilter plugins report preempted Pods

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Populate the list of preempted Pods in `PostFilterResult` when a custom scheduler plugin's `PostFilter` method preempts Pods. A nil result indicates that the plugin preempted no Pods.

### Scheduler score constants

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

Replace the deprecated `MinNodeScore` and `MaxNodeScore` constants with `MinScore` and `MaxScore` in custom scheduler plugins.
