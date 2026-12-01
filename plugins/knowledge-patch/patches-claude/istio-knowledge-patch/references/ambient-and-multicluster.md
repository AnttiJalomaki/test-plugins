# Ambient mesh and multicluster

## DNS capture and enrollment

### Ambient DNS capture overrides

(1.25.0) `cni.ambient.dnsCapture` now defaults to `true` for new ambient pods. Set it to `false` or use `compatibilityVersion=1.24` to restore the previous default, and set the pod annotation `ambient.istio.io/dns-capture: "false"` or `"true"` to override the global setting for TCP and UDP port 53.

### DNS traffic exclusions

(upgrade-1.25) TCP and UDP DNS traffic honor pod-level exclusions such as `traffic.sidecar.istio.io/excludeOutboundIPRanges` and `traffic.sidecar.istio.io/excludeOutboundPorts`. This behavior dates to the 1.23 release series.

### ExternalName resolution in ambient mode

(1.25.0) Kubernetes `ExternalName` Services now resolve when ambient DNS proxying is enabled.

### Custom ambient enablement labels

(1.27.0) Ambient enrollment now supports customizing the labels that identify workloads for enrollment.

### Inbound ambient capture bypass

(1.29.0) On an ambient pod, `ambient.istio.io/bypass-inbound-capture: "true"` now bypasses capture for inbound passthrough connections while keeping inbound HBONE working.

## Waypoint selection, policies, and lifecycle

### Waypoint policy defaults through GatewayClass

(1.25.0) Policies in the mesh root namespace can target the `istio-waypoint` GatewayClass to supply defaults for waypoints. Use this attachment in the policy spec.

```yaml
targetRefs:
- group: gateway.networking.k8s.io
  kind: GatewayClass
  name: istio-waypoint
```

### Namespace-level ingress waypoint selection

(1.25.0) Set `istio.io/ingress-use-waypoint=true` on a namespace to opt its waypoint-bound services into waypoint processing for ingress traffic.

### TCPRoute on waypoints

(1.26.0) Ambient waypoint proxies now support Gateway API `TCPRoute` resources.

### Waypoint termination grace period

(1.28.0) Generated waypoint Deployments now use the Kubernetes default termination grace period of 30 seconds. The previous hard-coded value was 2 seconds.

### WorkloadEntry waypoint binding status

(1.30.0) Check the `WaypointBound` condition on a `WorkloadEntry` to see whether it is attached to its waypoint or whether binding failed.

### Routes and policies for agentgateway canaries

(2026-09-istio-release-notes) In 1.31.1, an agentgateway waypoint referenced only by a service's `istio.io/use-waypoint-canary` label receives the routes and policies attached to that service.

### Namespace visibility for canary waypoints

(2026-09-istio-release-notes) In 1.31.1, a `ServiceEntry` with `serviceEntryVisibility` set to `NAMESPACE` can use a canary waypoint only in its own namespace. The primary waypoint follows the same rule.

## Ambient service discovery and egress

### Ambient WorkloadEntry addresses

(1.26.0) Ambient mode now accepts fully qualified domain names as `WorkloadEntry` addresses.

### Named Service ports for WorkloadEntries

(1.28.0) Ztunnel now uses a `WorkloadEntry` port map when resolving a named port for a Kubernetes Service.

### Ambient ServiceEntry passthrough

(1.28.0) Ambient mode now handles a `ServiceEntry` with `resolution: NONE` as passthrough. It uses the client's original destination address as the backend.

### CIDR ServiceEntries in ambient mode

(1.30.0) Add a CIDR such as `10.0.0.0/24` to a `ServiceEntry`’s `spec.addresses` to route matching destinations through ztunnel. When ranges overlap, ztunnel uses the longest matching prefix.

### Canonical services in ztunnel

(1.29.0) For name resolution, ztunnel prefers a Workload Discovery service in the client's namespace. Otherwise it uses the canonical service for that hostname, which comes from a Kubernetes `Service` if one exists or the oldest matching `ServiceEntry`.

### Wildcard DNS resolution for ambient egress

(1.28.0) A `ServiceEntry` can pair a wildcard host such as `*.example.com` with `resolution: DYNAMIC_DNS`. In 1.28 this works for HTTP traffic in ambient mode through a waypoint configured as an egress gateway.

### Wildcard DNS routing for TLS

(1.29.0) A wildcard `ServiceEntry` with `DYNAMIC_DNS` can now route TLS by SNI while leaving the connection encrypted. This alpha feature requires `ENABLE_WILDCARD_HOST_SERVICE_ENTRIES_FOR_TLS=true` and should be used with trusted clients because they supply the SNI.

```yaml
spec:
  hosts:
  - "*.example.com"
  location: MESH_EXTERNAL
  ports:
  - number: 443
    name: tls
    protocol: TLS
  resolution: DYNAMIC_DNS
```

### Dynamic DNS in IPv6-only clusters

(2026-09-istio-release-notes) In 1.31.1, `ALLOW_ANY_DYNAMIC_DNS` traffic works in IPv6-only clusters because Envoy can reach the local DNS proxy over IPv6.

## Multicluster discovery and cross-network routing

### Ambient multicluster service scope

(1.27.0) Use the alpha `ServiceScope` support in `MeshConfig` to make individual services or services in a namespace local or global. Selectors in `serviceScopeConfigs` control which services and workloads the data plane discovers, including what waypoints and east-west gateways expose. Local services are discoverable within their own cluster, and global services are discoverable across clusters.

### Waypoint routing across networks

(1.28.0) Ambient waypoints can now route to remote networks in a multicluster mesh.

### Ambient ingress across networks

(1.29.0) Set `AMBIENT_ENABLE_MULTI_NETWORK_INGRESS=true` on Istiod to let ingress gateways route to exposed backends in remote networks of an ambient multicluster mesh. It defaults to `false`.

### East-west gateway listeners for ambient and sidecar traffic

(1.30.0) With `AMBIENT_ENABLE_MULTI_NETWORK=true`, an east-west gateway can expose ports other than HBONE using Gateway API TLS passthrough listeners.

(2026-11-istio-release-notes) In 1.31.4 and 1.32.0, enable `AMBIENT_ENABLE_MULTI_NETWORK=true` to let a Gateway of class `istio-east-west` serve sidecar multi-network traffic alongside HBONE. Use a TLS passthrough listener on port `15443`, or set the listener option `gateway.istio.io/listener-protocol: auto-passthrough` on another port.

### HBONE HTTP/2 flow-control windows

(1.30.0) Set `PILOT_HBONE_INITIAL_STREAM_WINDOW_SIZE` and `PILOT_HBONE_INITIAL_CONNECTION_WINDOW_SIZE` on Istiod to tune the initial HTTP/2 flow-control windows of HBONE CONNECT upstream clusters for waypoints and east-west gateways.

### Filesystem-backed multicluster kubeconfigs

(1.30.0) Set `PILOT_MULTICLUSTER_KUBECONFIG_PATH` on Istiod to watch a mounted directory for `.yaml` and `.yml` kubeconfigs and update remote cluster registrations as they change. This setting takes precedence over `LOCAL_CLUSTER_SECRET_WATCHER`.

### Local sidecar injection in remote clusters

(1.27.0) With the remote profile, a worker cluster can run its own Istiod for sidecar injection while the primary cluster still serves xDS. Use these Helm values for the worker and set `remotePilotAddress` to the primary discovery address.

```yaml
profile: remote
istiodRemote:
  enabledLocalInjectorIstiod: true
global:
  remotePilotAddress: "192.0.2.10"
```
