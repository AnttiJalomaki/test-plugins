# Ambient, CNI, and Multicluster

## Traffic capture, enrollment, and CNI updates

### Ambient DNS capture overrides (1.25.0)

`cni.ambient.dnsCapture` now defaults to `true` for new ambient pods. Set it to `false` or use `compatibilityVersion=1.24` to restore the previous default, and set the pod annotation `ambient.istio.io/dns-capture: "false"` or `"true"` to override the global setting for TCP and UDP port 53.

### Existing ambient pods and startup reconciliation

(1.25.0; upgrade-1.25) Existing ambient pods acquire the new DNS capture rules when they restart. Startup reconciliation is off by default in 1.25.0 and updates in-pod iptables rules that differ from the current configuration for previously enrolled ambient pods. Enable in-place updates during an `istio-cni` upgrade with `--set cni.ambient.reconcileIptablesOnStartup=true`; on the standalone CNI Helm chart use `--set ambient.reconcileIptablesOnStartup=true`, or use `--set values.cni.ambient.reconcileIptablesOnStartup=true` with `istioctl install`.

(1.29.0) `cni.ambient.reconcileIptablesOnStartup` defaults to `true`, so upgrading the `istio-cni` DaemonSet updates the iptables or nftables rules of existing ambient pods in place. Set the value to `false` or use `compatibilityVersion=1.28` to opt out.

### DNS traffic exclusions (upgrade-1.25)

TCP and UDP DNS traffic honor pod-level exclusions such as `traffic.sidecar.istio.io/excludeOutboundIPRanges` and `traffic.sidecar.istio.io/excludeOutboundPorts`. This behavior dates to the 1.23 release series.

### Virtual-interface traffic rerouting (1.25.0)

Set a pod annotation such as `istio.io/reroute-virtual-interfaces: "eth1,eth2"` to treat inbound traffic on those interfaces as outbound in sidecar or ambient mode. This replaces the deprecated `traffic.sidecar.istio.io/kubevirtInterfaces` annotation.

### Safe in-place CNI upgrades (1.25.0)

The `istio-cni` node agent blocks new pods from starting on a node while the agent restarts or upgrades in place. Set `AMBIENT_DISABLE_SAFE_UPGRADE=true` on `istio-cni` to disable this default behavior.

### Istio-owned ambient CNI configuration (1.27.0)

With ambient mode and chained CNI enabled, set `cni.istioOwnedCNIConfig=true` in the istio-cni Helm values to generate a configuration that combines the primary CNI configuration and the Istio plugin, helping preserve traffic capture across node restarts. The file defaults to `02-istio-cni.conflist`. If needed, use `cni.istioOwnedCNIConfigFilename` to choose a name that sorts before the primary CNI configuration.

### Custom ambient enablement labels (1.27.0)

Ambient enrollment now supports customizing the labels that identify workloads for enrollment.

### Retry ambient enrollment detection (1.29.0)

Set `--set ambient.enableAmbientDetectionRetry=true` on the `istio-cni` Helm chart to retry transient failures when checking whether a pod is enrolled in ambient mode.

### Inbound ambient capture bypass (1.29.0)

On an ambient pod, `ambient.istio.io/bypass-inbound-capture: "true"` now bypasses capture for inbound passthrough connections while keeping inbound HBONE working.

### Namespace exclusions and existing ambient pods

(1.30.0; upgrade-1.30) The `istio-cni` agent honors `excludeNamespaces` along with the CNI plugin. Upgrading `istio-cni` unenrolls already-enrolled ambient pods in namespaces listed in `excludeNamespaces`.

### CNI cleanup after node-affinity changes (1.29.0)

Changing the `istio-cni` DaemonSet's `nodeAffinity` now cleans up the CNI configuration on nodes that stop matching.

### CNI Helm uninstall cleanup (2026-11-istio-release-notes)

In 1.30.8 and 1.31.4, uninstalling the `istio-cni` Helm chart removes the CNI configuration it owns and removes the Istio plugin entry when it was added to the primary CNI configuration.

## Host integration and packet redirection

### CNI host networking (1.26.0)

The CNI agent now enters the host network namespace when needed. To temporarily restore `hostNetwork` on the agent, pass `--set ambient.shareHostNetworkNamespace=true` to the `istio-cni` Helm chart.

### iptables backend selection (1.26.0)

Istio checks baseline kernel support when detecting iptables binaries. If both legacy and nft backends are available and neither has existing rules, it prefers nft.

### Native nftables traffic redirection

(1.27.0) Install with `istioctl install --set values.global.nativeNftables=true` to use native nftables for sidecar traffic redirection.

(1.28.0) Add `--set values.global.nativeNftables=true` to the ambient `istioctl install` command to use native nftables for traffic redirection.

### Override iptables binary detection (1.28.0)

Set `FORCE_IPTABLES_BINARY` to select a specific iptables binary and bypass automatic backend detection.

### CNI capabilities and AppArmor configuration

(1.25.0) The `istio-cni-node` DaemonSet requests `DAC_OVERRIDE` for access to files owned by non-root users and sets its AppArmor profile to `unconfined` through a pod annotation.

(1.30.0) Set `useAppArmorAnnotation: false` in the `istio-cni` Helm values to configure AppArmor through `securityContext.appArmorProfile`. The default `true` uses the deprecated Kubernetes AppArmor annotation.

### CNI configuration file permissions (1.30.0)

The CNI configuration file now defaults to mode `0600`. Set `values.cni.env.CNI_CONF_GROUP_READ=true` to give the file group read access with mode `0640`.

### Kubernetes user namespaces with Istio CNI (1.30.0)

Istio CNI supports pods with `spec.hostUsers: false` on nodes that provide the `nsenter` binary.

### Ambient health probes on EKS branch ENIs (1.30.0)

Istio CNI now routes kubelet probes over the veth pair for ambient pods using Security Groups for Pods on EKS. Set `AMBIENT_ENABLE_AWS_BRANCH_ENI_PROBE=false` on `istio-cni` to disable this default behavior.

## Waypoints and ambient service discovery

### Namespace-level ingress waypoint selection (1.25.0)

Set `istio.io/ingress-use-waypoint=true` on a namespace to opt its waypoint-bound services into waypoint processing for ingress traffic.

### TCPRoute on waypoints (1.26.0)

Ambient waypoint proxies now support Gateway API `TCPRoute` resources.

### Ambient WorkloadEntry addresses (1.26.0)

Ambient mode now accepts fully qualified domain names as `WorkloadEntry` addresses.

### Named Service ports for WorkloadEntries (1.28.0)

Ztunnel now uses a `WorkloadEntry` port map when resolving a named port for a Kubernetes Service.

### ServiceEntry passthrough and ztunnel upgrade behavior

(1.28.0) Ambient mode now handles a `ServiceEntry` with `resolution: NONE` as passthrough. It uses the client's original destination address as the backend.

(upgrade-1.28) Older ztunnel versions can NACK xDS updates carrying the new `PASSTHROUGH` service type for `ServiceEntry` resources with `resolution: NONE`. Until ztunnel is upgraded, a rejected update can leave the previous configuration in place or cause traffic for a newly added entry to pass through without waypoint selection.

### CIDR ServiceEntries in ambient mode (1.30.0)

Add a CIDR such as `10.0.0.0/24` to a `ServiceEntry`’s `spec.addresses` to route matching destinations through ztunnel. When ranges overlap, ztunnel uses the longest matching prefix.

### Canonical services in ztunnel (1.29.0)

For name resolution, ztunnel prefers a Workload Discovery service in the client's namespace. Otherwise it uses the canonical service for that hostname, which comes from a Kubernetes `Service` if one exists or the oldest matching `ServiceEntry`.

### Custom ztunnel DNS settings (1.30.0)

Set `dnsPolicy` and `dnsConfig` in the ztunnel Helm values to customize its pod DNS settings.

### WorkloadEntry waypoint binding status (1.30.0)

Check the `WaypointBound` condition on a `WorkloadEntry` to see whether it is attached to its waypoint or whether binding failed.

### Routes and policies for agentgateway canaries (2026-09-istio-release-notes)

In 1.31.1, an agentgateway waypoint referenced only by a service's `istio.io/use-waypoint-canary` label receives the routes and policies attached to that service.

### Namespace visibility for canary waypoints (2026-09-istio-release-notes)

In 1.31.1, a `ServiceEntry` with `serviceEntryVisibility` set to `NAMESPACE` can use a canary waypoint only in its own namespace. The primary waypoint follows the same rule.

## Multicluster discovery and gateway connectivity

### Ambient multicluster service scope (1.27.0)

Use the alpha `ServiceScope` support in `MeshConfig` to make individual services or services in a namespace local or global. Selectors in `serviceScopeConfigs` control which services and workloads the data plane discovers, including what waypoints and east-west gateways expose. Local services are discoverable within their own cluster, and global services are discoverable across clusters.

### Waypoint routing across networks (1.28.0)

Ambient waypoints can now route to remote networks in a multicluster mesh.

### Ambient ingress across networks (1.29.0)

Set `AMBIENT_ENABLE_MULTI_NETWORK_INGRESS=true` on Istiod to let ingress gateways route to exposed backends in remote networks of an ambient multicluster mesh. It defaults to `false`.

### Filesystem-backed multicluster kubeconfigs (1.30.0)

Set `PILOT_MULTICLUSTER_KUBECONFIG_PATH` on Istiod to watch a mounted directory for `.yaml` and `.yml` kubeconfigs and update remote cluster registrations as they change. This setting takes precedence over `LOCAL_CLUSTER_SECRET_WATCHER`.

### East-west gateways for HBONE and TLS passthrough

(1.30.0) With `AMBIENT_ENABLE_MULTI_NETWORK=true`, an east-west gateway can expose ports other than HBONE using Gateway API TLS passthrough listeners.

(2026-11-istio-release-notes) In 1.31.4 and 1.32.0, enable `AMBIENT_ENABLE_MULTI_NETWORK=true` to let a Gateway of class `istio-east-west` serve sidecar multi-network traffic alongside HBONE. Use a TLS passthrough listener on port `15443`, or set the listener option `gateway.istio.io/listener-protocol: auto-passthrough` on another port.

### HBONE HTTP/2 flow-control windows (1.30.0)

Set `PILOT_HBONE_INITIAL_STREAM_WINDOW_SIZE` and `PILOT_HBONE_INITIAL_CONNECTION_WINDOW_SIZE` on Istiod to tune the initial HTTP/2 flow-control windows of HBONE CONNECT upstream clusters for waypoints and east-west gateways.

## Ambient node readiness and taints

### Helm-managed node untaint controller (upgrade-1.30)

Setting `--set taint.enabled=true` on the `istiod` Helm chart now configures `PILOT_ENABLE_NODE_UNTAINT_CONTROLLERS` automatically.

### Ambient node readiness before removing taints (2026-10-istio-release-notes)

In 1.30.7 and 1.31.3, set `PILOT_NODE_UNTAINT_CHECK_ZTUNNEL=true` on Istiod to make the ambient node-untaint controller wait for both istio-cni and ztunnel to be ready before removing `cni.istio.io/not-ready`. The setting defaults to `false`.

### Istiod toleration for custom CNI taints (2026-11-istio-release-notes)

In 1.30.8 and 1.31.4, the `istiod` Helm deployment tolerates the CNI taint configured by `taint.name`, allowing it to schedule on nodes that still carry that taint.
