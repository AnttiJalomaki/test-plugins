# Networking, Services, and Gateway API

## Service discovery, EndpointSlices, and external routing

### Endpoints deprecation and EndpointSlice backend resolution

*Attribution: 1.33-guide.*

Reads and writes of `v1` Endpoints now warn. Discover all `discovery.k8s.io/v1` EndpointSlices for a Service with `kubectl get endpointslice -l kubernetes.io/service-name=myservice`, and when generating slices, group endpoints by address family and port set and represent unready endpoints with `endpoints[].conditions.ready: false`.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

For an aggregated API whose Service backends are configured by hand, create EndpointSlices for that Service. Kube-apiserver now resolves its backend from EndpointSlices.

*Attribution: 2026-08-kubernetes-release-notes-2.*

The Service `proxy` subresource now resolves backends through EndpointSlices. If you manage Endpoints manually and have disabled EndpointSlice mirroring, provide EndpointSlices for those Services to keep proxy requests working.

### Service externalIPs deprecation

*Attribution: 1.36.*

`Service.spec.externalIPs` emits deprecation warnings starting in v1.36, with removal planned for v1.43. Migrate to a LoadBalancer or NodePort Service or use Gateway API for external routing.

### Topology hints and traffic distribution preferences

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

EndpointSlice `hints` are stable and `service.kubernetes.io/topology-mode` is deprecated but still honored. For new Service configurations, use `spec.trafficDistribution: PreferClose` on v1.33.

*Attribution: 1.34-guide.*

`PreferSameTrafficDistribution` is enabled by default. Replace deprecated `spec.trafficDistribution: PreferClose` with its alias `PreferSameZone`, or use `PreferSameNode` to prefer node-local endpoints with fallback to remote endpoints.

### Service names can start with a digit

*Attribution: 1.36.0.*

The beta `RelaxedServiceNameValidation` gate is on by default, so a DNS-label Service name such as `3scale-proxy` is now accepted.

### Additional Service CIDRs

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

With the stable multi-CIDR allocator, administrators can add Service ranges using `ServiceCIDR` objects. Use a `ValidatingAdmissionPolicy` if the cluster needs to limit these objects to approved ranges or retain a single range.

### ServiceCIDR status requires the status subresource

*Attribution: changelog-1.36-part-001.*

Send status updates to the `servicecidrs/status` subresource. The main resource discards incoming status changes by default. Set `ServiceCIDRStatusFieldWiping=false` on kube-apiserver to temporarily restore the old behavior.

### Service IP allocator dual-write defaults

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The beta `DisableAllocatorDualWrite` gate defaults to `false`. Set `DisableAllocatorDualWrite=true` to opt out of writing to both allocation stores.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

The multi-CIDR Service allocator is locked on. `DisableAllocatorDualWrite` now defaults to `true`, so the allocator stops writing to both allocation stores by default.

### Node eligibility for external load balancers

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

The cloud-provider integration honors `node.kubernetes.io/exclude-from-external-load-balancers: "false"` as an explicit indication that a node is eligible for external load balancers.

### Kube-proxy picks up the cached Node zone

*Attribution: 2026-11-kubernetes-release-notes.*

Topology-aware routing now uses the configured Node zone when an already-running informer replays its cached Node, without a kube-proxy restart.

## Kube-proxy backends and connection tracking

### Kube-proxy mode and nftables defaults

*Attribution: 1.35-guide.*

Kube-proxy v1.35 warns at startup when configured for `ipvs`. The recommended replacement on Linux is `nftables` mode.

*Attribution: 2026-08-kubernetes-release-notes-1.*

An empty proxy mode now produces a warning ahead of the planned move to nftables as the Linux default. Kubeadm explicitly sets `mode: iptables` in `KubeProxyConfiguration` when the configuration or its mode is omitted.

*Attribution: 2026-08-kubernetes-release-notes-1.*

The beta `NFTablesNetlink` gate is on by default for the nftables backend. Set `NFTablesNetlink=false` to restore rule and chain listing through the `nft` executable.

### Pod access to external Service IPs in nftables mode

*Attribution: 1.33.0.*

With v1.33.6 kube-proxy in nftables mode, a Pod can reach the external IPs of a LoadBalancer Service with `externalTrafficPolicy: Local` from a node without a local endpoint. Kube-proxy can forward that Pod traffic to an endpoint on another node.

### nftables local traffic detection

*Attribution: 1.34.0.*

Kube-proxy v1.34.2 fixes node-local traffic detection in nftables mode when the detector matches by interface name.

### Periodic kube-proxy rule checks

*Attribution: 1.34.0.*

The IPVS and winkernel backends in v1.34.4 again recheck all their rules periodically, including when no Service or EndpointSlice has changed.

### Windows kube-proxy keeps dual-stack load balancers separate

*Attribution: 1.33.0.*

With v1.33.8, the Windows winkernel backend tracks load balancers separately for IPv4 and IPv6. Use this version or later for correct `PreferDualStack` and `RequireDualStack` Service behavior on Windows nodes.

### Windows Service backend ports

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Windows kube-proxy uses the port advertised by the EndpointSlice for internal traffic. For manually managed EndpointSlices, set the backend port the Pods actually serve.

### nftables priority for Services without endpoints

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

In nftables mode, kube-proxy rejects or drops traffic to a Service without endpoints in filter chains at priority `0`. Account for that priority when ordering custom nftables chains.

### nftables kernel version check

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Kube-proxy requires a nonempty value to skip the nftables kernel version check. Set `KUBE_PROXY_NFTABLES_SKIP_KERNEL_VERSION_CHECK=1` if you intend to skip it.

### Conntrack sizing and existing limits

*Attribution: changelog-1.36-part-001.*

The automatic calculation of `nf_conntrack_max` now tops out at 1,048,576 entries. The cap can affect large-core nodes that previously received a higher limit.

*Attribution: 2026-10-kubernetes-release-notes.*

Kube-proxy accepts an existing `nf_conntrack_max` above its computed target. This avoids a sysctl write permission error on nodes that already have a higher limit.

## Pod DNS and networking

### Windows host networking removal

*Attribution: 1.33-guide.*

V1.33 removes alpha host-network support for ordinary Windows Pods. Windows HostProcess containers can still use the host network.

### A dot can lead the DNS search list

*Attribution: 1.34-guide.*

Use a literal `"."` as the first entry in `spec.dnsConfig.searches` to try names as written before appending the cluster's search domains.

### Underscores in Pod DNS search domains

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The beta `RelaxedDNSSearchValidation` gate allows underscores in `spec.dnsConfig.searches` entries such as `dev_team.example`.

### Pod hostname overrides

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Enable `HostnameOverride` and set `spec.hostnameOverride: worker-7.example.com` to give a Pod a hostname that is an RFC 1123 DNS subdomain.

> **Prerelease (`kubernetes-1.35.0-changelog-1.35-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-002.*

The beta `HostnameOverride` gate is on by default, so Pods can set `spec.hostnameOverride` without enabling it explicitly.

## Ingress migration with Ingress2Gateway

### Ingress NGINX retirement

*Attribution: 1.36.*

Ingress NGINX reached end of support on March 24, 2026, ending security fixes and other updates.

### Install Ingress2Gateway

*Attribution: 1.0.*

Install the pinned Go release with `go install github.com/kubernetes-sigs/ingress2gateway@v1.0.0`, or use `brew install ingress2gateway`. The v1.0.0 release also provides downloadable binaries.

### Convert Ingress-NGINX manifests

*Attribution: 1.0.*

Use `ingress2gateway print --providers=ingress-nginx` to generate Gateway API YAML from a comma-separated list of manifest files or from live resources in one namespace or across the cluster.

```sh
ingress2gateway print --providers=ingress-nginx --input-file ingress.yaml,other-ingress.yaml > gwapi.yaml
ingress2gateway print --providers=ingress-nginx --namespace my-api > gwapi.yaml
ingress2gateway print --providers=ingress-nginx --all-namespaces > gwapi.yaml
```

### Ingress-NGINX annotation coverage

*Attribution: 1.0.*

Ingress2Gateway 1.0 supports over 30 Ingress-NGINX annotations, including CORS, backend TLS, regex matching, and path rewrites. For example, `nginx.ingress.kubernetes.io/enable-cors: "true"` generates an `HTTPRoute` filter of type `CORS`.

### Review conversion diagnostics

*Attribution: 1.0.*

Read the diagnostics alongside the generated YAML. They flag unsupported annotations and best-effort translations and identify the affected object when available. For example, `nginx.ingress.kubernetes.io/configuration-snippet` is unsupported and its behavior needs to be evaluated separately for the destination controller.

### Emit controller-specific body size configuration

*Attribution: 1.0.*

The standard emitter leaves `nginx.ingress.kubernetes.io/proxy-body-size` untranslated. Use `--emitter agentgateway`, `--emitter envoy-gateway`, or `--emitter kgateway` with `ingress2gateway print` to generate extensions for the selected controller and check the resulting body size limit.

### Case-insensitive regex path conversion

*Attribution: 1.0.*

For an Ingress-NGINX regex path such as `/users/(\d+)`, the converter emits an `HTTPRoute` match with a case-insensitive pattern and a trailing wildcard to preserve prefix matching. Review the pattern if the route should be case-sensitive or should reject trailing characters.

```yaml
matches:
  - path:
      type: RegularExpression
      value: '(?i)/users/(\d+).*'
```

### Best-effort proxy timeout conversion

*Attribution: 1.0.*

The converter approximates the TCP-level `nginx.ingress.kubernetes.io/proxy-read-timeout` and `nginx.ingress.kubernetes.io/proxy-send-timeout` settings with `HTTPRoute.spec.rules[].timeouts.request`. For example, setting both annotations to `"1"` in the source Ingress yielded `request: 10s`, so verify and adjust the generated HTTP request timeout.

### Generated HTTP-to-HTTPS redirects

*Attribution: 1.0.*

To reproduce Ingress-NGINX's default HTTPS redirect behavior for a TLS-enabled Ingress, the converter can generate a port 80 listener and an `HTTPRoute` with a `RequestRedirect` filter that uses HTTPS and status code `308`. For HTTPS-only service, remove both the port 80 listener and the redirect route.

### URL normalization

*Attribution: 1.0.*

Standard Gateway API has no setting for URL normalization. Check how the selected implementation normalizes URLs and test any paths that depend on the old behavior.

## Gateway API installation, capabilities, and attachment

### Gateway API installation

*Attribution: gateway-api-updates.*

Gateway API v1.3 and v1.4 can be installed on Kubernetes 1.26 or later. Install the Experimental channel CRDs when using experimental resources or fields and check that your controller supports the feature.

### Experimental resource names and migration

*Attribution: gateway-api-updates.*

Starting in v1.3, new experimental kinds use an `X` prefix and the `gateway.networking.x-k8s.io` API group. When a kind graduates, recreate its objects using the Standard kind and the `gateway.networking.k8s.io` group.

### GatewayClass feature discovery

*Attribution: gateway-api-updates.*

In v1.4, read `GatewayClass.status.supportedFeatures` to check a controller's declared capabilities. Controllers implementing `SupportedFeatures` must publish the list before or when they accept the GatewayClass. The conformance suite uses the list to select gateway tests, while mesh tests use profiles or explicit feature flags.

### Delegated Gateway listeners

*Attribution: gateway-api-updates.*

An experimental `gateway.networking.x-k8s.io/v1alpha1` `XListenerSet` attaches its `spec.listeners` to the Gateway named in `spec.parentRef`, allowing delegation across namespaces and more than 64 combined listeners. The Gateway's `spec.allowedListeners` controls eligible namespaces with `Same`, `All`, `None`, or `Selector`.

An HTTPRoute can select a delegated listener with `group: gateway.networking.x-k8s.io`, `kind: XListenerSet`, the set's name, and the listener name as `sectionName` in `spec.parentRefs`. The combined listener list follows the same port, protocol, and hostname compatibility rules as a single Gateway. Direct Gateway listeners take precedence, followed by sets in creation order, with timestamp ties ordered alphabetically by namespace and listener name.

### Policy attachment to named route rules

*Attribution: gateway-api-updates.*

In v1.4, set an optional name such as `name: admin` on a route's `spec.rules[]` entry. A policy that supports rule-level attachment can target the route and set `sectionName: admin` in its target reference.

### Mesh configuration and feature discovery

*Attribution: gateway-api-updates.*

The v1.4 Experimental `gateway.networking.x-k8s.io/v1alpha1` `XMesh` is cluster-scoped and selects its implementation with `spec.controllerName`. Check its `Accepted` condition and `status.supportedFeatures`. A mesh controller is expected to create a default XMesh at startup if none matches its controller name.

### Default Gateway attachment

*Attribution: gateway-api-updates.*

With the v1.4 Experimental channel, set `Gateway.spec.defaultScope: All` to opt a Gateway in and `HTTPRoute.spec.useDefaultGateways: All` to attach a route to all eligible default Gateways. Inspect `status.parents` for the attachments. The same route can explicitly reference a Service in `spec.parentRefs` for mesh traffic.

### GRPCRoute requires a spec

*Attribution: gateway-api-updates.*

In v1.4, the GRPCRoute CRD rejects manifests that omit the top-level `spec` field. Include it in templates and any automation that creates a route before populating it.

## Gateway traffic policy, TLS, and authentication

### Partial request mirroring

*Attribution: gateway-api-updates.*

With the v1.3 Standard channel, set either an integer `percent: 42` or `fraction: {numerator: 5, denominator: 1000}` under an HTTPRoute rule's `requestMirror` filter configuration to mirror only that share of traffic to its `backendRef`.

### Service retry budgets

*Attribution: gateway-api-updates.*

The experimental `gateway.networking.x-k8s.io/v1alpha1` `XBackendTrafficPolicy` replaces `BackendLBPolicy` and can limit retries across all endpoints of a destination Service. This policy spec fragment caps retries at 20% of active requests over 10 seconds, with a minimum allowance of three retries per second.

```yaml
retryConstraint:
  budget: {percent: 20, interval: 10s}
  minRetryRate: {count: 3, interval: 1s}
```

### Backend TLS and certificate identity

*Attribution: gateway-api-updates.*

In v1.4, `gateway.networking.k8s.io/v1` `BackendTLSPolicy` configures TLS to a backend, with `targetRefs[].sectionName` selecting a named Service port. Set either `validation.caCertificateRefs` for up to eight PEM CA bundles or `validation.wellKnownCACertificates: System` for implementation-provided trust roots. The required `hostname` supplies SNI and is also the certificate identity when `subjectAltNames` is omitted. When SANs are configured, validation uses those Hostname or URI entries for identity.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: BackendTLSPolicy
metadata:
  name: auth-upstream-tls
spec:
  targetRefs:
  - group: ""
    kind: Service
    name: auth
    sectionName: https
  validation:
    hostname: auth.internal.example.com
    wellKnownCACertificates: System
    subjectAltNames:
    - type: Hostname
      hostname: auth.example.com
```

### External authentication for HTTPRoute

*Attribution: gateway-api-updates.*

The v1.4 Experimental `ExternalAuth` filter calls an HTTP or gRPC service before forwarding the request. An HTTP auth service returns 200 to allow the request or 403 to deny it. This example shows the filter on an HTTPRoute rule.

```yaml
filters:
- type: ExternalAuth
  externalAuth:
    protocol: HTTP
    backendRef:
      name: auth-service
      port: 8080
    http:
      allowedHeaders: [X-Request-ID]
```

### Gateway frontend client certificate validation

*Attribution: gateway-api-updates.*

In the v1.4 Experimental channel, configure the Gateway-wide client certificate validation policy in `spec.tls.default`. Each `spec.tls.perPort[]` entry sets a `port` and a `tls` override shared by all HTTPS listeners on that port.

### CORS credentials validation

*Attribution: gateway-api-updates.*

In the v1.4 Experimental HTTPRoute CRD, set `spec.rules[].filters[].cors.allowCredentials` to a YAML Boolean, such as `allowCredentials: true`. Replace quoted values such as `"true"` before upgrading.
