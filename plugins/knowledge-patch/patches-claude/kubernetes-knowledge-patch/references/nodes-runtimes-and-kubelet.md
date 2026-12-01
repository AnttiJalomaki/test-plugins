# Nodes, Runtimes, and Kubelet

## Kubelet startup, runtime compatibility, and removed flags

### Node kube-proxy version field removal

(`1.33-guide`)

Node `.status.nodeInfo.kubeProxyVersion` has been removed. Inventory and upgrade checks that read the field need to obtain the version from the kube-proxy deployment.

### CRI cgroup driver discovery and support schedule

**CRI cgroup driver discovery is stable** (`1.34-guide`)

Use a runtime that reports its cgroup driver through CRI. The kubelet's `cgroupDriver` config field is deprecated, and the v1.34 release identifies v1.35 as the last release supporting containerd 1.x. The `kubelet_cri_losing_support` metric identifies nodes using runtimes approaching the end of support.

**Legacy container runtimes get one more release** (`1.36.0`)

The kubelet keeps its deprecated configuration flags and cgroup-driver fallback through v1.36. Kubeadm's `ContainerRuntimeVersion` preflight check warns if the runtime lacks the CRI `RuntimeConfig` RPC before v1.37, when containerd 1.7 support is due to end.

**Kubelet cgroup driver fallback removal moves to v1.38** (`1.34.10`)

The deprecated kubelet cgroup driver settings and the fallback for runtimes that cannot report their cgroup driver through CRI are scheduled for removal in v1.38. This keeps containerd 1.7 supported through v1.37.

### Linux kubelets require cgroup v2 by default

(`1.35-guide`)

A v1.35 kubelet fails to start by default on a cgroup v1 node. Switch affected Linux hosts to cgroup v2 before upgrading their kubelets.

### Static Pod admission

(`kubernetes-1.34.0-changelog-1.34-part-001`)

Kubelet now rejects static Pods that reference API objects such as ConfigMaps or Secrets. Check static manifests before upgrading, since an invalid reference can now prevent the Pod from starting.

### Kubelet flag removals

(`kubernetes-1.34.0-changelog-1.34-part-001`)

Remove `--cloud-config` and `--register-schedulable` from kubelet startup arguments. The `streamingConnectionIdleTimeout` field in `KubeletConfiguration` is deprecated.

### Removed kubelet sandbox-image flag

(`kubernetes-1.35.0-changelog-1.35-part-001`)

Remove `--pod-infra-container-image` from kubelet startup arguments before upgrading, or the kubelet can fail to start. For kubeadm, also remove it from kubelet extra arguments because `init` and `join` can carry the setting into the kubelet environment file.

### Removed cAdvisor flags and application metrics

(`2026-08-kubernetes-release-notes-1`)

Remove `--application-metrics-count-limit`, `--boot-id-file`, `--container-hints`, `--containerd`, `--containerd-namespace`, `--enable-load-reader`, `--event-storage-age-limit`, `--event-storage-event-limit`, `--global-housekeeping-interval`, `--log-cadvisor-usage`, `--machine-id-file`, `--storage-driver-user`, `--storage-driver-password`, `--storage-driver-host`, `--storage-driver-db`, `--storage-driver-table`, `--storage-driver-secure`, and `--storage-driver-buffer-duration` to avoid kubelet startup failure. Update consumers of `/stats/summary` and `/metrics/cadvisor` because kubelet drops `userDefinedMetrics`, `container_application_*`, and `container_tasks_state`.

## User namespaces and subordinate IDs

### Linux user namespaces are enabled by default

(`1.33-guide`)

A Pod opts in with `spec.hostUsers: false` on Linux nodes with a compatible runtime such as containerd 2.0+ or CRI-O and idmapped mount support on the filesystems used for its volumes and kubelet Pod storage. Projected volumes, including the default ServiceAccount token mount, along with Secret, ConfigMap, and downward API volumes use `tmpfs`, which gained idmapped mount support in Linux 6.3.

### Host networking with Pod user namespaces

(`changelog-1.36-part-001`)

Enable `UserNamespacesHostNetworkSupport` and `NodeDeclaredFeatures` to use host networking with a Pod user namespace. The container runtime must also advertise `UserNamespacesHostNetwork` for the runtime handler.

### Per-Pod subordinate ID configuration

**Subordinate IDs per Pod** (`kubernetes-1.33.0-changelog-1.33-part-001`)

Use `KubeletConfiguration.subidsPerPod` to set the number of subordinate IDs allocated to each Pod that uses a user namespace.

**Kubelet user namespace ID counts** (`kubernetes-1.35.0-changelog-1.35-part-001`)

Kubelet now honors `userNamespaces.idsPerPod`. Review any existing override because earlier kubelets ignored it.

### Subordinate ID range and existing Pod mapping upgrade checks

**Kubelet subordinate ID ranges** (`2026-11-kubernetes-release-notes`)

For Pods that use user namespaces, kubelet v1.37.3 lowers the default ID range's upper end by one `idsPerPod` block. It uses the default range if the `kubelet` user exists and `getsubids` is unavailable.

Before upgrading, check the `kubelet` entries in `/etc/subuid` and `/etc/subgid`. Kubelet refuses to start if the configured range ends at or beyond `4294967295`. For example, with the default block size of 65,536, change `kubelet:65536:4294901760` to `kubelet:65536:4294836224`.

**Existing Pod mappings can block a kubelet upgrade** (`2026-11-kubernetes-release-notes`)

The upgraded kubelet refuses to start if a Pod directory still records the invalid top ID block. Before upgrading, delete affected Pods stuck in `ContainerCreating` with a `FailedCreatePodSandBox` event, or drain the node.

## CPU, memory, topology, and eviction

### Raise the Topology Manager NUMA limit

(`1.35-guide`)

For hosts with more than eight NUMA nodes, set `topologyManagerPolicyOptions.max-allowable-numa-nodes` in the kubelet configuration, for example to the string `"12"`. The option is stable in v1.35.

### MemoryQoS protection and throttling

**Tiered cgroup v2 memory protection** (`1.36.0`)

Kubelet configuration adds `memoryReservationPolicy` for `MemoryQoS`. With tiered protection, kubelet uses `memory.min` for Guaranteed Pods and `memory.low` for Burstable Pods.

**MemoryQoS throttling default** (`2026-08-kubernetes-release-notes-1`)

With beta `MemoryQoS`, `memoryThrottlingFactor` defaults to nil. Set it explicitly to get a `memory.high` throttle.

**BestEffort container memory throttling** (`2026-08-kubernetes-release-notes-2`)

BestEffort containers now participate in `MemoryQoS` throttling through cgroup v2 `memory.high`.

### Default eviction thresholds

(`kubernetes-1.33.0-changelog-1.33-part-001`)

Set `mergeDefaultEvictionSettings: true` in the kubelet configuration to inherit omitted signals in `evictionHard`, `evictionSoft`, `evictionSoftGracePeriod`, and `evictionMinimumReclaim`. Explicitly configured signals take precedence.

### CPU quota for exclusive CPUs

(`kubernetes-1.33.0-changelog-1.33-part-001`)

With the static CPU Manager policy, containers in Guaranteed Pods with integer CPU requests get exclusive CPUs without a CFS quota by default. Set `DisableCPUQuotaWithExclusiveCPUs=false` to restore quota enforcement.

### Strict reserved CPU isolation is stable

(`kubernetes-1.35.0-changelog-1.35-part-002`)

The static CPU Manager policy option `strict-cpu-reservation` is now stable. Enabling it keeps CPUs reserved for system use out of workload CPU assignments.

### CPU weight conversion on cgroup v2

(`project-news`)

The revised conversion from cgroup v1 CPU shares can give workloads different cgroup v2 `cpu.weight` values for the same CPU requests. When comparing CPU allocation across systems that use different versions of the conversion, check the effective weights.

### Hugepage-aware kubelet eviction

(`2026-08-kubernetes-release-notes-1`)

Kubelet excludes hugepage-reserved RAM when calculating `memory.available`. The default-on `HugepageAwareEviction` gate can be set to `false` to restore the previous calculation.

## Image credentials and registry authentication

### Cached-image credential verification

**Image-pull verification for cached images** (`1.33-guide`)

The alpha credential-verification feature can require kubelet to check new registry credentials even for cached images used with `IfNotPresent` or `Never`.

**Cached-image credential verification is enabled by default** (`1.35-guide`)

V1.35 enables `KubeletEnsureSecretPulledImages` by default, so an image already on the node can still require valid pull credentials. Set `imagePullCredentialsVerificationPolicy` in the kubelet configuration to control the enforcement policy.

**Cached image credentials across restarts** (`kubernetes-1.33.0-changelog-1.33-part-001`)

Kubelet persists records of successful image-pull credentials across restarts and reboots. When verification is required and there is no matching record, a Pod using `IfNotPresent` can trigger another pull, and a Pod using `Never` can fail to start.

### ServiceAccount identity for image credential providers

**ServiceAccount tokens for image credential providers** (`1.33-guide`)

The kubelet image credential provider can now fetch a Pod's ServiceAccount token so a configured provider can use workload identity for registry authentication.

**Image credential provider cache type** (`kubernetes-1.34.0-changelog-1.34-part-001`)

When configuring a kubelet credential provider to use ServiceAccount tokens, set `tokenAttributes.cacheType` to `ServiceAccount` or `Token` in the v1 provider configuration. Kubelet image verification can reuse a successful pull for Pods with the same ServiceAccount UID, name, and namespace for that account's lifetime.

### Familiar image names match the kubelet verification allowlist

(`changelog-1.36-part-002`)

`preloadedImagesVerificationAllowlist` now matches familiar image names such as `alpine` when the Pod and kubelet configuration use the same name.

### Image credential provider configuration directory

(`kubernetes-1.34.0-changelog-1.34-part-001`)

`--image-credential-provider-config` accepts a directory. Kubelet merges its `.json`, `.yaml`, and `.yml` files in lexicographical order.

## Node status, readiness, shutdown, and relisting

### Graceful Windows node shutdown

(`1.34-guide`)

The Windows kubelet's beta shutdown handling is enabled by default. On a shutdown notification it starts normal Pod termination and honors configured lifecycle hooks and grace periods.

### Node feature declarations (alpha)

(`1.35-guide`)

With node feature declarations enabled, read `Node.status.declaredFeatures` to check which Kubernetes features a node supports before placing feature-dependent Pods in a mixed-version cluster.

### Kubelet preserves container readiness across restarts

(`1.35-guide`)

When the v1.35 kubelet starts, it restores the state of running containers from the runtime. Healthy Pods can stay ready and continue serving traffic during a kubelet restart.

### Sandbox readiness can precede image pulls

(`changelog-1.36-part-001`)

The kubelet sets `PodReadyToStartContainers` to `True` as soon as the Pod sandbox is created. The condition can be true while images are still being pulled.

### On-demand kubelet relisting is opt-in

(`changelog-1.36-part-002`)

`PLEGOnDemandRelist` is beta and off by default. Enable it on the kubelet to opt in to on-demand Pod relisting.

### PodResources lists active Pods

(`kubernetes-1.34.0-changelog-1.34-part-001`)

The kubelet PodResources `List` call reports only active Pods. Set `KubeletPodResourcesListUseActivePods=false` to restore the previous listing behavior.

### First kubelet node status report

(`kubernetes-1.34.0-changelog-1.34-part-002`)

After startup, the first node status update can arrive up to half of `nodeStatusReportFrequency` earlier or later than its regular schedule. Allow for that jitter when checking startup timing.

### Node event UIDs

(`2026-08-kubernetes-release-notes-2`)

After the Node registers, kubelet populates `involvedObject.uid` on Node events when it can. It caches the resolved UID until restart, even if the Node is deleted and recreated.

## Node configuration, logs, probes, and CRI

### Node log queries are stable

(`1.36`)

The `NodeLogQuery` feature gate is enabled by default. To query system logs through the kubelet, set `enableSystemLogQuery: true` in its configuration.

### CRI KeyValue JSON compatibility

(`1.34.10`)

The CRI API restores the pre-v1.34 JSON encoding of the `value` field in `KeyValue`.

### Kubelet reloads its client CA list

(`changelog-1.36-part-001`)

With the default-enabled `ReloadKubeletClientCAFile` gate, replacing the file configured by `--client-ca-file` updates the certificate authorities that the running kubelet advertises to TLS clients.

### CRI adds streaming inventory and stats calls

(`changelog-1.36-part-001`)

The CRI RuntimeService adds `StreamPodSandboxes`, `StreamContainers`, `StreamContainerStats`, `StreamPodSandboxStats`, and `StreamPodSandboxMetrics`. The ImageService adds `StreamImages`.

### CRI client construction changes

(`changelog-1.36-part-001`)

Pass a context when initializing the CRI client. Construct `LogOptions` directly because `NewLogOptions` has been removed.

### Exec probe timeouts are mandatory

(`kubernetes-1.35.0-changelog-1.35-part-002`)

`ExecProbeTimeout` is locked on. Remove any `ExecProbeTimeout=false` override from kubelet configuration. Exec probes enforce their configured `timeoutSeconds`.

### Termination grace period override gate is locked

(`kubernetes-1.35.0-changelog-1.35-part-002`)

Remove any override that disables `AllowOverwriteTerminationGracePeriodSeconds` from the kubelet's feature-gate settings.

### Kubelet event rate of zero

(`2026-08-kubernetes-release-notes-1`)

`eventRecordQPS: 0` now disables rate limiting for kubelet events. Set an explicit nonzero rate, such as `eventRecordQPS: 50`, to retain a limit.

### Kubelet startup logs include effective configuration

(`2026-08-kubernetes-release-notes-1`)

Kubelet logs its effective configuration at startup. Restrict RBAC access to `nodes/logs` to trusted users.

### New probe transports

(`2026-08-kubernetes-release-notes-1`)

The `httpGet.protocol` field supports cleartext HTTP/2 for liveness, readiness, and startup probes. Kubelet also supports TLS for gRPC probes behind a feature gate.

### Default Pod sysctls and user namespaces

**Default Pod sysctls on Linux** (`2026-08-kubernetes-release-notes-1`)

Enable the default-off alpha `DefaultPodSysctls` gate and set the corresponding kubelet configuration field to supply default Pod sysctls. The safe list now also includes `net.ipv4.tcp_slow_start_after_idle` and `net.ipv4.tcp_notsent_lowat`.

**Default Pod sysctls and user namespaces** (`2026-08-kubernetes-release-notes-2`)

For `DefaultPodSysctls`, kubelet treats an omitted `spec.hostUsers` as `true` when evaluating `user.*` sysctls.

### Pod checkpoint and restore

(`2026-08-kubernetes-release-notes-1`)

CRI runtimes can implement the `CheckpointPod` and `RestorePod` RPCs on the `v1` RuntimeService to checkpoint and restore entire Pods.
