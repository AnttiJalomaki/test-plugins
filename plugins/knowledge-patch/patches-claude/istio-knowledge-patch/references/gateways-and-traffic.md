# Gateways, service discovery, and traffic policy

## Service identity, addresses, and DNS

### ServiceEntry address allocation and VIP ranges

Istiod defaults `PILOT_ENABLE_IP_AUTOALLOCATE` to `true` and populates `status.addresses` for `ServiceEntry` objects with no explicit addresses. Proxies use these addresses when DNS proxying is enabled; the older `proxyMetadata.ISTIO_META_DNS_AUTO_ALLOCATE` setting is deprecated (1.25.0).

Set the Istiod environment variables `PILOT_IP_AUTOALLOCATE_IPV4_PREFIX` and `PILOT_IP_AUTOALLOCATE_IPV6_PREFIX` to control the CIDR ranges for auto-allocated IPv4 and IPv6 VIPs (1.27.0).

### Sidecar selection for shared hostnames

(1.30.0) When a hostname appears in multiple namespaces, sidecar configuration now prefers a Kubernetes `Service` and falls back to the oldest matching non-Kubernetes service, such as a `ServiceEntry`.

(upgrade-1.30) To restore selection by the alphabetically first visible namespace for a shared hostname, set `PILOT_SIDECAR_PICK_BEST_SERVICE_NAMESPACE=false` on Istiod or use `compatibilityVersion` `1.28` or earlier.

### Routing absolute service names

(1.27.0) Outbound routing now matches service names with a trailing dot, such as `my-service.my-ns.svc.cluster.local.`, to the intended service.

### DNS proxy upstream selection

(1.25.0) The DNS proxy now selects an upstream resolver at random when forwarding a request.

### Envoy DNS resolver settings

(1.25.0) Set `PILOT_DNS_JITTER_DURATION` on Istiod to add jitter to periodic DNS resolution. Set `PILOT_DNS_CARES_UDP_MAX_QUERIES` on Istiod to configure `udp_max_queries` for Envoy’s default c-ares resolver, which defaults to 100.

### DNS proxy upstream timeout

(1.30.0) Set `DNS_FORWARD_TIMEOUT=10s` in the `istio-proxy` container or set `DNS_FORWARD_TIMEOUT: "10s"` in mesh `proxyMetadata` to change how long the DNS proxy waits for an upstream resolver. The default is `5s`.

### Racing connections to DNS endpoints

(1.30.0) Set the `ServiceEntry` annotation `istio.io/connect-strategy: RACE_FIRST_TCP_CONNECT` to try addresses from multiple DNS A records and use the first successful TCP connection.

### DNS cluster failover priority

(1.30.0) DNS-backed clusters now honor failover priorities when selecting endpoints.

### Sidecar wildcard DNS routing

(1.30.0) Sidecars now support wildcard `ServiceEntry` hosts with `resolution: DYNAMIC_DNS` for both `MESH_INTERNAL` and `MESH_EXTERNAL`. Sidecars use the HTTP Host header or TLS SNI to select the upstream.

## Endpoint discovery and locality

### Service traffic distribution preferences and namespace defaults

(1.25.0) Sidecars and waypoints now honor `Service.spec.trafficDistribution` and the `networking.istio.io/traffic-distribution` annotation for preferring nearby endpoints, extending the existing ztunnel support.

(1.27.0) Kubernetes Services can use `spec.trafficDistribution: PreferSameNode` or `PreferSameZone` to prefer endpoints on the same node or in the same zone. Istio now ignores subzones when the Service uses `PreferClose`.

(1.30.0) Set the traffic distribution annotation on a namespace to supply a default for its Services. An explicit Service setting takes precedence.

### Locality label precedence

(1.29.0) When both locality labels are present, Istio uses `topology.istio.io/locality` in preference to `istio-locality`.

### Terminating endpoints and unhealthy endpoint discovery

(1.25.0) When `PILOT_SEND_UNHEALTHY_ENDPOINTS=true`, Istiod excludes terminating endpoints from the reported unhealthy endpoints during rollout or scale-down. The feature remains opt-in.

### Unhealthy endpoints in discovery responses

(2026-10-istio-release-notes) In 1.31.3, `PILOT_AUTO_SEND_UNHEALTHY_ENDPOINTS` (enabled by default) or `PILOT_SEND_UNHEALTHY_ENDPOINTS` can retain unready pods selected by a `ServiceEntry` and unhealthy health-checked `WorkloadEntry` resources selected by either a Kubernetes Service or a `ServiceEntry`. These endpoints can appear in discovery responses with unhealthy status.

### Proxy-to-pod lookup by IP

(1.27.0) Set `ENABLE_PROXY_FIND_POD_BY_IP=true` on Istiod to fall back to matching a proxy to its pod by IP when the name-and-namespace lookup fails.

### WDS push debounce control

(2026-10-istio-release-notes) In 1.31.2, `PILOT_ENABLE_WDS_DEBOUNCE` defaults to `true`. Set it to `false` on Istiod to let workload discovery pushes skip debouncing independently of endpoint discovery pushes.

## Gateway API resources and deployment

### Automated Gateway deployment customization

(1.26.0) Gateway API automated deployments can customize their generated `Service`, `Deployment`, `ServiceAccount`, `HorizontalPodAutoscaler`, and `PodDisruptionBudget`. This applies to Istio ingress and egress gateways and to ambient waypoints.

### Attachment to existing gateway deployments

(1.26.0) Set `ENABLE_GATEWAY_API_MANUAL_DEPLOYMENT=false` on istiod to disable automatic attachment of Gateway API resources to existing gateway deployments. The variable defaults to `true`.

### Gateway API metadata inheritance

(1.27.0) The `EnableGatewayAPICopyLabelsAnnotations` feature flag controls whether generated deployment resources inherit labels and annotations from the parent Gateway API resource. It defaults to enabled.

### Gateway deployment template validation

(1.29.0) The Gateway deployment controller now validates the kinds, names, and namespaces of Kubernetes objects rendered by deployment templates.

### Experimental agentgateway support

(1.30.0) Set `PILOT_ENABLE_AGENTGATEWAY=true` on Istiod to enable experimental agentgateway configuration through Gateway API resources.

### Experimental backend policies and stable BackendTLSPolicy

(1.26.0) Set `PILOT_ENABLE_ALPHA_GATEWAY_API=true` on istiod to enable initial support for `BackendTLSPolicy` and `XBackendTrafficPolicy`. Both are disabled by default.

(1.28.0) Istio now supports Gateway API v1.4, including `BackendTLSPolicy` at `gateway.networking.k8s.io/v1`.

### Port-specific backend TLS

(1.28.0) Set `sectionName: https` in a `BackendTLSPolicy` target reference to apply TLS settings to the Service port named `https`.

### Backend TLS for ServiceEntries

(1.28.0) A `BackendTLSPolicy` can apply upstream TLS settings to an external service by setting the target reference's `group` to `networking.istio.io` and its `kind` to `ServiceEntry`.

### Gateway API XBackend

(2026-11-istio-release-notes) Istio 1.32.0 adds experimental support for the Gateway API `XBackend` resource to specify how clients connect to a destination.

### TLSRoute termination and stable TLS listeners

(1.30.0) `TLSRoute` now supports TLS termination and mixed mode. With Gateway API v1.5.0, `protocol: TLS` listeners are accepted without setting `PILOT_ENABLE_ALPHA_GATEWAY_API`.

### HTTPRoute rules without backends

(1.30.0) An `HTTPRoute` rule with no backend references now returns HTTP 404 when it needs a backend. A rule whose backend references all have zero weight returns HTTP 500.

### Gateway API listener attachment status

(1.30.0) `Gateway` status now counts attached `ListenerSet` resources in `AttachedListenerSets`. A `ListenerSet` reports the number of attached routes for each of its listeners.

### ListenerSet status when every listener is invalid

(2026-09-istio-release-notes) In 1.30.5, a `ListenerSet` with no valid listeners reports both `Accepted` and `Programmed` as `False` with reason `ListenersNotValid`.

### Gateway namespace isolation

(2026-10-istio-release-notes) In 1.29.9 and 1.30.6, set `PILOT_ENABLE_STRICT_GATEWAY_MERGING=true` on Istiod to limit Istio `Gateway` resources merged into a managed Gateway API proxy to the proxy's namespace. The setting defaults to `false` and applies to managed Gateway API deployments.

## Inference routing

### Inference Extension enablement

Set `SUPPORT_GATEWAY_API_INFERENCE_EXTENSION=true` on Istiod to opt into Gateway API Inference Extension support in 1.27.0.

In 1.29.0, the beta extension remains disabled by default; set `ENABLE_GATEWAY_API_INFERENCE_EXTENSION=true` on Istiod to enable it.

### InferencePool pickers on HTTPRoutes

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, each weighted `InferencePool` `backendRef` in an `HTTPRoute` rule uses its own endpoint picker, so an unavailable pool affects only its weighted share. Routes on the same gateway can reuse `rules[].name`, and an individual rule can use both an inference picker and a CORS filter.

## Retry, load balancing, and connection policy

### Retry host selection and backoff

(1.26.0) Set the Retry API's `retry_ignore_previous_hosts` option to control whether retries avoid hosts that were already tried. The Retry API also accepts a backoff interval.

### DestinationRule retry budgets and inheritance

`DestinationRule` supports a retry budget to limit concurrent retries against an upstream (1.27.0). An omitted `retryBudget.percent` defaults to 20%; subset traffic policies inherit a top-level retry budget and can override it with their own `retryBudget` (1.30.0).

### Default sidecar inbound retries

(2026-11-istio-release-notes) In 1.32.0, set `meshConfig.defaultInboundHttpRetryPolicy` to configure the default retry policy on inbound sidecar HTTP routes. Set `defaultInboundHttpRetryPolicy: {}` to disable those default retries.

### Consistent-hash cookie attributes

(1.28.0) A `DestinationRule` can set attributes such as `SameSite`, `Secure`, and `HttpOnly` on cookies generated by its consistent-hash load balancer.

### Backend utilization load balancing

(2026-11-istio-release-notes) In 1.32.0, the `DestinationRule` load balancing policy `backendUtilization` uses backend-reported ORCA load to shift requests away from busier endpoints.

### Outlier detection by HTTP status and failure rate

(2026-11-istio-release-notes) In 1.32.0, `DestinationRule.spec.trafficPolicy.outlierDetection` accepts `outlierDetectionHttpErrorCodes` to choose which HTTP status codes count as errors and `failurePercentageThreshold` to eject hosts based on their failure rate.

### Connection acceptance per socket event

(1.26.0) The maximum number of connections accepted per socket event now defaults to one. Set `MAX_CONNECTIONS_PER_SOCKET_EVENT_LOOP=0` to restore the previous behavior.

### Global downstream connection limits and precedence

(1.29.0) Set `ISTIO_META_GLOBAL_DOWNSTREAM_MAX_CONNECTIONS` in the proxy's `proxyMetadata` to cap downstream connections across listeners. The deprecated Envoy runtime flag `overload.global_downstream_max_connections` remains honored, with proxy metadata taking precedence when both are set.

```yaml
proxyMetadata:
  ISTIO_META_GLOBAL_DOWNSTREAM_MAX_CONNECTIONS: "10000"
```

(2026-10-istio-release-notes) In 1.31.2, `ProxyConfig.connectionSettings.globalDownstreamConnectionLimit` sets the global downstream connection limit and takes precedence over `ISTIO_META_GLOBAL_DOWNSTREAM_MAX_CONNECTIONS` and the deprecated `overload.global_downstream_max_connections` runtime flag.

```yaml
connectionSettings:
  globalDownstreamConnectionLimit: 10000
```

### Gateway transport socket connection timeout

(1.30.0) Set `PILOT_GATEWAY_TRANSPORT_SOCKET_CONNECT_TIMEOUT` on Istiod to control the transport socket handshake timeout on gateway listeners. It defaults to `15s`, and `0s` disables it.

### Proxyless gRPC traffic policies

(1.29.0) Proxyless gRPC clients now support `loadBalancer.simple: LEAST_REQUEST` and the `connectionPool.http.http2MaxRequests` circuit breaker under `DestinationRule.spec.trafficPolicy`.

### Mirrored request hostname suffix

(1.28.0) `DISABLE_SHADOW_HOST_SUFFIX` controls whether the hostname in mirrored requests carries the shadow suffix. The release notes list its default as `true`.

### Wildcard listeners for headless TCP Services

(2026-11-istio-release-notes) In 1.32.0, headless TCP Services can opt in to a single wildcard listener shared across their pod IPs.

## Proxy configuration and extensions

### Virtual-interface traffic rerouting

(1.25.0) Set a pod annotation such as `istio.io/reroute-virtual-interfaces: "eth1,eth2"` to treat inbound traffic on those interfaces as outbound in sidecar or ambient mode. This replaces the deprecated `traffic.sidecar.istio.io/kubevirtInterfaces` annotation.

### Root-namespace ProxyConfig selectors

(2026-11-istio-release-notes) In 1.32.0, a `ProxyConfig` in the mesh root namespace can use a workload selector to match workloads across all namespaces.

### X-Forwarded proxy headers

(1.28.0) The `ProxyConfig.proxyHeaders` settings now support `X-Forwarded` headers.

### EnvoyFilter virtual-host matching

(1.26.0) An `EnvoyFilter` can now select a `VirtualHost` by domain name.

### EnvoyFilter listener-filter merges

(1.27.0) An `EnvoyFilter` config patch can now use `applyTo: LISTENER_FILTER` with `patch.operation: MERGE` to update an existing listener filter.

### GatewayClass-targeted EnvoyFilters

(1.28.0) Root-namespace `EnvoyFilter` resources targeting a `GatewayClass` in the `gateway.networking.k8s.io` group now propagate to the selected gateways.

### EnvoyFilter transport socket matching

(2026-11-istio-release-notes) In 1.32.0, use `transportSocket` in an `EnvoyFilter` filter-chain match to target chains by their transport socket, such as chains that terminate TLS.

### Gateway clusters referenced by EnvoyFilter

(2026-10-istio-release-notes) In 1.30.6 and 1.31.2, when `PILOT_FILTER_GATEWAY_CLUSTER_CONFIG` is enabled, gateway clusters for Services listed in an `EnvoyFilter`'s `envoyfilter.istio.io/referenced-services` annotation survive incremental CDS updates.

### Lua TrafficExtension API

(1.30.0) The `TrafficExtension` API in the extensions package supports Lua-based proxy extensions.

### Fail-closed Wasm image fetches

(1.25.0) If fetching a `WasmPlugin` image fails with `failStrategy: FAIL_CLOSE`, the proxy installs a deny-all RBAC filter.

### Wasm VM recovery

(1.27.0) A Wasm VM can now be configured to reload on the next request after it fails.

### Wasm download size limit

(1.30.0) Set `ISTIO_WASM_MAX_BINARY_SIZE_BYTES` to configure the Wasm binary size limit. The limit also applies to the decompressed size of gzip binaries downloaded over HTTP.

### Wasm OCI registry transport

(2026-10-istio-release-notes) In 1.29.9, 1.30.6, and 1.31.2, a Wasm OCI image fetch can retry over plaintext HTTP only if the registry is explicitly allowed in `WASM_INSECURE_REGISTRIES`. Registries outside that allowlist need working HTTPS.
