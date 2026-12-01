# Nodes, Runtimes, and Kubelet

## Runtime compatibility, startup flags, and static Pods

### CRI cgroup-driver discovery and runtime support schedule

*Attribution: 1.34-guide.*

CRI cgroup driver discovery is stable in v1.34. Use a runtime that reports its cgroup driver through CRI. The kubelet's `cgroupDriver` config field is deprecated. The `kubelet_cri_losing_support` metric identifies nodes using runtimes approaching the end of support. The v1.34 release identified v1.35 as the last release supporting containerd 1.x.

*Attribution: 1.36.0.*

The v1.36 guidance kept the deprecated kubelet configuration flags and cgroup-driver fallback through v1.36. Kubeadm's `ContainerRuntimeVersion` preflight check warns if the runtime lacks the CRI `RuntimeConfig` RPC. That guidance scheduled the end of containerd 1.7 support for v1.37.

*Attribution: 1.34.10.*

The deprecated kubelet cgroup driver settings and the fallback for runtimes that cannot report their cgroup driver through CRI are scheduled for removal in v1.38. This keeps containerd 1.7 supported through v1.37.

### CRI KeyValue JSON compatibility

*Attribution: 1.34.10.*

The CRI API restores the pre-v1.34 JSON encoding of the `value` field in `KeyValue`.

### CRI adds streaming inventory and stats calls

*Attribution: changelog-1.36-part-001.*

The CRI RuntimeService adds `StreamPodSandboxes`, `StreamContainers`, `StreamContainerStats`, `StreamPodSandboxStats`, and `StreamPodSandboxMetrics`. The ImageService adds `StreamImages`.

### CRI client construction changes

*Attribution: changelog-1.36-part-001.*

Pass a context when initializing the CRI client. Construct `LogOptions` directly because `NewLogOptions` has been removed.

### Pod checkpoint and restore

*Attribution: 2026-08-kubernetes-release-notes-1.*

CRI runtimes can implement the `CheckpointPod` and `RestorePod` RPCs on the `v1` RuntimeService to checkpoint and restore entire Pods.

### Static Pod admission

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Kubelet now rejects static Pods that reference API objects such as ConfigMaps or Secrets. Check static manifests before upgrading, since an invalid reference can now prevent the Pod from starting.

### Kubelet flag removals

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Remove `--cloud-config` and `--register-schedulable` from kubelet startup arguments. The `streamingConnectionIdleTimeout` field in `KubeletConfiguration` is deprecated.

### Removed kubelet sandbox-image flag

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Remove `--pod-infra-container-image` from kubelet startup arguments before upgrading, or the kubelet can fail to start. For kubeadm, also remove it from kubelet extra arguments because `init` and `join` can carry the setting into the kubelet environment file.

### Removed cAdvisor flags and application metrics

*Attribution: 2026-08-kubernetes-release-notes-1.*

Remove `--application-metrics-count-limit`, `--boot-id-file`, `--container-hints`, `--containerd`, `--containerd-namespace`, `--enable-load-reader`, `--event-storage-age-limit`, `--event-storage-event-limit`, `--global-housekeeping-interval`, `--log-cadvisor-usage`, `--machine-id-file`, `--storage-driver-user`, `--storage-driver-password`, `--storage-driver-host`, `--storage-driver-db`, `--storage-driver-table`, `--storage-driver-secure`, and `--storage-driver-buffer-duration` to avoid kubelet startup failure. Update consumers of `/stats/summary` and `/metrics/cadvisor` because kubelet drops `userDefinedMetrics`, `container_application_*`, and `container_tasks_state`.

### Node kube-proxy version field removal

*Attribution: 1.33-guide.*

Node `.status.nodeInfo.kubeProxyVersion` has been removed. Inventory and upgrade checks that read the field need to obtain the version from the kube-proxy deployment.

## User namespaces and subordinate ID allocation

### Linux user namespaces are enabled by default

*Attribution: 1.33-guide.*

A Pod opts in with `spec.hostUsers: false` on Linux nodes with a compatible runtime such as containerd 2.0+ or CRI-O and idmapped mount support on the filesystems used for its volumes and kubelet Pod storage. Projected volumes, including the default ServiceAccount token mount, along with Secret, ConfigMap, and downward API volumes use `tmpfs`, which gained idmapped mount support in Linux 6.3.

### User namespace ID counts and upgrade-blocking ranges

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Use `KubeletConfiguration.subidsPerPod` to set the number of subordinate IDs allocated to each Pod that uses a user namespace.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Kubelet now honors `userNamespaces.idsPerPod`. Review any existing override because earlier kubelets ignored it.

*Attribution: 2026-11-kubernetes-release-notes.*

For Pods that use user namespaces, kubelet v1.37.3 lowers the default ID range's upper end by one `idsPerPod` block. It uses the default range if the `kubelet` user exists and `getsubids` is unavailable.

Before upgrading, check the `kubelet` entries in `/etc/subuid` and `/etc/subgid`. Kubelet refuses to start if the configured range ends at or beyond `4294967295`. For example, with the default block size of 65,536, change `kubelet:65536:4294901760` to `kubelet:65536:4294836224`.

*Attribution: 2026-11-kubernetes-release-notes.*

The upgraded kubelet refuses to start if a Pod directory still records the invalid top ID block. Before upgrading, delete affected Pods stuck in `ContainerCreating` with a `FailedCreatePodSandBox` event, or drain the node.

### Host networking with Pod user namespaces

*Attribution: changelog-1.36-part-001.*

Enable `UserNamespacesHostNetworkSupport` and `NodeDeclaredFeatures` to use host networking with a Pod user namespace. The container runtime must also advertise `UserNamespacesHostNetwork` for the runtime handler.

## CPU, memory, topology, and eviction

### Linux kubelets require cgroup v2 by default

*Attribution: 1.35-guide.*

A v1.35 kubelet fails to start by default on a cgroup v1 node. Switch affected Linux hosts to cgroup v2 before upgrading their kubelets.

### Raise the Topology Manager NUMA limit

*Attribution: 1.35-guide.*

For hosts with more than eight NUMA nodes, set `topologyManagerPolicyOptions.max-allowable-numa-nodes` in the kubelet configuration, for example to the string `"12"`. The option is stable in v1.35.

### CPU quota for exclusive CPUs

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

With the static CPU Manager policy, containers in Guaranteed Pods with integer CPU requests get exclusive CPUs without a CFS quota by default. Set `DisableCPUQuotaWithExclusiveCPUs=false` to restore quota enforcement.

### Strict reserved CPU isolation is stable

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

The static CPU Manager policy option `strict-cpu-reservation` is now stable. Enabling it keeps CPUs reserved for system use out of workload CPU assignments.

### CPU weight conversion on cgroup v2

*Attribution: project-news.*

The revised conversion from cgroup v1 CPU shares can give workloads different cgroup v2 `cpu.weight` values for the same CPU requests. When comparing CPU allocation across systems that use different versions of the conversion, check the effective weights.

### MemoryQoS protection and throttling

*Attribution: 1.36.0.*

Kubelet configuration adds `memoryReservationPolicy` for `MemoryQoS`. With tiered protection, kubelet uses `memory.min` for Guaranteed Pods and `memory.low` for Burstable Pods.

*Attribution: 2026-08-kubernetes-release-notes-1.*

With beta `MemoryQoS`, `memoryThrottlingFactor` defaults to nil. Set it explicitly to get a `memory.high` throttle.

*Attribution: 2026-08-kubernetes-release-notes-2.*

BestEffort containers now participate in `MemoryQoS` throttling through cgroup v2 `memory.high`.

### Default eviction thresholds

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Set `mergeDefaultEvictionSettings: true` in the kubelet configuration to inherit omitted signals in `evictionHard`, `evictionSoft`, `evictionSoftGracePeriod`, and `evictionMinimumReclaim`. Explicitly configured signals take precedence.

### Hugepage-aware kubelet eviction

*Attribution: 2026-08-kubernetes-release-notes-1.*

Kubelet excludes hugepage-reserved RAM when calculating `memory.available`. The default-on `HugepageAwareEviction` gate can be set to `false` to restore the previous calculation.

### Default Pod sysctls

*Attribution: 2026-08-kubernetes-release-notes-1.*

Enable the default-off alpha `DefaultPodSysctls` gate and set the corresponding kubelet configuration field to supply default Pod sysctls. The safe list now also includes `net.ipv4.tcp_slow_start_after_idle` and `net.ipv4.tcp_notsent_lowat`.

*Attribution: 2026-08-kubernetes-release-notes-2.*

For `DefaultPodSysctls`, kubelet treats an omitted `spec.hostUsers` as `true` when evaluating `user.*` sysctls.

## Image credentials and registry authentication

### Cached-image credential verification

*Attribution: 1.33-guide.*

The alpha credential-verification feature can require kubelet to check new registry credentials even for cached images used with `IfNotPresent` or `Never`.

*Attribution: 1.35-guide.*

V1.35 enables `KubeletEnsureSecretPulledImages` by default, so an image already on the node can still require valid pull credentials. Set `imagePullCredentialsVerificationPolicy` in the kubelet configuration to control the enforcement policy.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Kubelet persists records of successful image-pull credentials across restarts and reboots. When verification is required and there is no matching record, a Pod using `IfNotPresent` can trigger another pull, and a Pod using `Never` can fail to start.

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

`preloadedImagesVerificationAllowlist` now matches familiar image names such as `alpine` when the Pod and kubelet configuration use the same name.

### ServiceAccount tokens and image credential providers

*Attribution: 1.33-guide.*

The kubelet image credential provider can now fetch a Pod's ServiceAccount token so a configured provider can use workload identity for registry authentication.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

When configuring a kubelet credential provider to use ServiceAccount tokens, set `tokenAttributes.cacheType` to `ServiceAccount` or `Token` in the v1 provider configuration. Kubelet image verification can reuse a successful pull for Pods with the same ServiceAccount UID, name, and namespace for that account's lifetime.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

`--image-credential-provider-config` accepts a directory. Kubelet merges its `.json`, `.yaml`, and `.yml` files in lexicographical order.

## Kubelet lifecycle, node features, and status

### Graceful Windows node shutdown

*Attribution: 1.34-guide.*

The Windows kubelet's beta shutdown handling is enabled by default. On a shutdown notification it starts normal Pod termination and honors configured lifecycle hooks and grace periods.

### Kubelet preserves container readiness across restarts

*Attribution: 1.35-guide.*

When the v1.35 kubelet starts, it restores the state of running containers from the runtime. Healthy Pods can stay ready and continue serving traffic during a kubelet restart.

### Node feature declarations (alpha)

*Attribution: 1.35-guide.*

With node feature declarations enabled, read `Node.status.declaredFeatures` to check which Kubernetes features a node supports before placing feature-dependent Pods in a mixed-version cluster.

### Sandbox readiness can precede image pulls

*Attribution: changelog-1.36-part-001.*

The kubelet sets `PodReadyToStartContainers` to `True` as soon as the Pod sandbox is created. The condition can be true while images are still being pulled.

### On-demand kubelet relisting is opt-in

> **Prerelease (`changelog-1.36-part-002`):** This guidance may change before stable release.

*Attribution: changelog-1.36-part-002.*

`PLEGOnDemandRelist` is beta and off by default. Enable it on the kubelet to opt in to on-demand Pod relisting.

### PodResources lists active Pods

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

The kubelet PodResources `List` call reports only active Pods. Set `KubeletPodResourcesListUseActivePods=false` to restore the previous listing behavior.

### First kubelet node status report

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

After startup, the first node status update can arrive up to half of `nodeStatusReportFrequency` earlier or later than its regular schedule. Allow for that jitter when checking startup timing.

### Node event UIDs

*Attribution: 2026-08-kubernetes-release-notes-2.*

After the Node registers, kubelet populates `involvedObject.uid` on Node events when it can. It caches the resolved UID until restart, even if the Node is deleted and recreated.
