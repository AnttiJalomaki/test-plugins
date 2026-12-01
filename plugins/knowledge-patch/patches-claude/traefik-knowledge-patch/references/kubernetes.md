# Kubernetes and Gateway API

## Gateway provider installation and API requirements

### Gateway API CRD upgrade

*Attribution: 2026-11-traefik-traefik-release-notes.*

Upgrade the Gateway API CRDs to at least v1.7.0 before running the Kubernetes Gateway provider in 3.8.0. The provider reads `TCPRoute` through its `v1` API. [Migration guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/#v380) · [Minimum CRD version](https://github.com/traefik/traefik/pull/14190) · [TCPRoute API](https://github.com/traefik/traefik/pull/13626)

### Kubernetes Gateway provider graduation

*Attribution: 3.1.0.*

Enable the provider under `providers.kubernetesGateway` and remove the old `experimental.kubernetesGateway` flag. Update the installed Gateway API CRDs to v1.1.0.

```yaml
providers:
  kubernetesGateway: {}
```

### Kubernetes upgrade manifests

*Attribution: 3.2.0.*

Update the Gateway API CRDs to v1.2.0 and apply the corresponding Gateway provider RBAC. If you use the Kubernetes CRD provider, update its CRDs too. [3.1 to 3.2 migration guide](https://doc.traefik.io/traefik/v3.2/migration/v3/#v31-to-v32)

### Gateway API v1.3

*Attribution: 3.5.0.*

The Kubernetes Gateway provider supports Gateway API v1.3.0. Use the v1.3.0 Gateway API CRDs when deploying this API version. [Gateway API support](https://github.com/traefik/traefik/pull/11719) · [Migration guide](https://doc.traefik.io/traefik/migration/v3/#v350)

### Gateway API v1.4

*Attribution: 3.6.0.*

Use Gateway API v1.4.0 CRDs with the Kubernetes Gateway provider. `BackendTLSPolicy` and `GatewayClass.status.supportedFeatures` graduate to the Standard channel in this version. [Gateway API v1.4.0](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.4.0)

### Gateway API v1.5.1

*Attribution: 3.7.0.*

Update the installed Gateway API CRDs to v1.5.1. A listener can list multiple certificates in `tls.certificateRefs` for SNI-based selection, and a `BackendTLSPolicy` can use a `Secret` in `validation.caCertificateRefs` for backend CA trust. [Gateway API upgrade](https://github.com/traefik/traefik/pull/12768) · [Listener certificates](https://github.com/traefik/traefik/pull/12590) · [Backend CA secrets](https://github.com/traefik/traefik/pull/12927)

### Gateway API v1.6.1

*Attribution: 3.7.10.*

The Kubernetes Gateway provider now uses Gateway API v1.6.1. Update the installed Gateway API CRDs to match when upgrading the provider. [Gateway API update](https://github.com/traefik/traefik/pull/13589)

### Gateway API Experimental Channel CRDs

*Attribution: 3.7.11.*

Install the Experimental Channel CRD bundle for Gateway API v1.6.1 when upgrading the Kubernetes Gateway provider. [CRD requirement](https://github.com/traefik/traefik/pull/13634) · [Migration clarification](https://github.com/traefik/traefik/pull/13628)

### Gateway API versions

*Attribution: 2026-10-traefik-traefik-release-notes.*

The Kubernetes Gateway provider uses Gateway API v1.6.2 in 3.7.14 and v1.6.3 in 3.7.15. Check the installed Gateway API CRD version when upgrading. [v1.6.2 update](https://github.com/traefik/traefik/pull/13984) · [v1.6.3 update](https://github.com/traefik/traefik/pull/14017)

## Gateway configuration and listeners

### Gateway configuration

*Attribution: 2026-10-traefik-traefik-release-notes.*

Starting in 3.7.14, the Kubernetes Gateway provider supports configuring Gateways. [Gateway configuration](https://github.com/traefik/traefik/pull/13819)

### GatewayClass selection

*Attribution: 2026-11-traefik-traefik-release-notes.*

Set `providers.kubernetesGateway.gatewayClass: traefik` to scope the provider to the GatewayClass named `traefik`. [GatewayClass option](https://github.com/traefik/traefik/pull/14029)

### Gateway ListenerSets

*Attribution: 2026-11-traefik-traefik-release-notes.*

Use a `ListenerSet` to attach additional listeners to a Gateway that allows them. This lets listener definitions live alongside the workloads that own them. [ListenerSet support](https://github.com/traefik/traefik/pull/12909)

### Gateway listener filters

*Attribution: 2026-11-traefik-traefik-release-notes.*

Version 3.8 supports Gateway API filters at the listener level, so policies common to the listener can be configured there. [Listener filters](https://github.com/traefik/traefik/pull/14320)

### Gateway listener isolation

*Attribution: 2026-11-traefik-traefik-release-notes.*

Version 3.8 isolates Gateway API listeners. Route attachment to a listener limits which listener can serve that route, including when listeners share an entry point. [Listener isolation](https://github.com/traefik/traefik/pull/13738)

### TLSRoute listeners sharing an entry point

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, `TLSRoute` router names remain distinct across listeners that share an entry point. Check generated names after upgrading if tooling refers to those routers by name. [Listener naming](https://github.com/traefik/traefik/pull/13959)

## Route matching, filters, and priorities

### HTTPRoute match conditions

*Attribution: 3.1.0.*

HTTPRoute rules support method and query parameter matches, as well as `RegularExpression` path matches. This match selects GET requests with `view=summary` on versioned report paths.

```yaml
matches:
  - method: GET
    path:
      type: RegularExpression
      value: '^/v[0-9]+/reports$'
    queryParams:
      - name: view
        value: summary
```

### gRPC routes

*Attribution: 3.2.0.*

The Kubernetes Gateway provider accepts `GRPCRoute` resources to route gRPC traffic through a Gateway listener.

### HTTPRoute destination-port matching

*Attribution: 3.2.0.*

The Gateway provider takes the destination port into account when matching requests to HTTPRoutes.

### HTTPRoute priorities

*Attribution: 3.1.0.*

The Gateway provider computes priorities for overlapping HTTPRoute matches.

### Gateway API TLSRoute priority

*Attribution: 3.4.0.*

The Gateway provider sets rule priorities for TLSRoutes, which affects selection when TLS routes overlap. [TLSRoute rule priority](https://github.com/traefik/traefik/pull/11443)

### Gateway route conflicts

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, the Gateway provider skips creating routers shadowed by an earlier router, prevents `TLSRoute` routers from shadowing `TCPRoute` routers, and corrects conflicts between `HTTPRoute` and `GRPCRoute`. [Shadowed routers](https://github.com/traefik/traefik/pull/13946) · [TCP and TLS routes](https://github.com/traefik/traefik/pull/13953) · [HTTP and gRPC routes](https://github.com/traefik/traefik/pull/13421)

### HTTPRoute URL rewriting

*Attribution: 3.1.0.*

Use a `URLRewrite` filter to change the path sent to the backend within an HTTPRoute rule.

```yaml
filters:
  - type: URLRewrite
    urlRewrite:
      path:
        type: ReplaceFullPath
        replaceFullPath: /internal/reports
```

### HTTPRoute redirect scheme and port

*Attribution: 3.1.0.*

A `RequestRedirect` filter can set the destination scheme and port.

```yaml
filters:
  - type: RequestRedirect
    requestRedirect:
      scheme: https
      port: 8443
```

### Gateway redirect and Host handling

*Attribution: 3.7.0.*

In 3.7.6, `RequestRedirect` derives the scheme from the request when the filter omits `scheme`, and `RequestHeaderModifier` can change the upstream `Host`. [Redirect scheme](https://github.com/traefik/traefik/pull/13347) · [Host modification](https://github.com/traefik/traefik/pull/12805)

### Encoded paths in Gateway API filters

*Attribution: 3.7.11.*

The Kubernetes Gateway provider preserves encoded path segments when applying `URLRewrite` and `RequestRedirect` filters. This keeps the original encoding in rewritten paths and redirect locations. [Encoded path handling](https://github.com/traefik/traefik/pull/13641)

### Gateway response-header filters

*Attribution: 3.2.0.*

Add a `ResponseHeaderModifier` filter to an HTTPRoute rule to set, add, or remove response headers.

```yaml
filters:
  - type: ResponseHeaderModifier
    responseHeaderModifier:
      set:
        - name: X-Route
          value: reports
```

### HTTPRoute backend timeout

*Attribution: 2026-11-traefik-traefik-release-notes.*

Use `timeouts: {backendRequest: 2s}` in an `HTTPRoute` rule to bound an individual request to a backend. [Backend request timeout](https://github.com/traefik/traefik/pull/14130)

### HTTPRoute retries

*Attribution: 2026-11-traefik-traefik-release-notes.*

Configure retries directly on an `HTTPRoute` rule. For example, `retry: {attempts: 2, codes: [502, 503]}` enables retries for the selected response codes. [HTTPRoute retry](https://github.com/traefik/traefik/pull/14127)

### HTTPRoute request mirroring

*Attribution: 2026-11-traefik-traefik-release-notes.*

Add a `RequestMirror` filter to send a copy of matching requests to a shadow backend. [RequestMirror support](https://github.com/traefik/traefik/pull/14123)

```yaml
filters:
  - type: RequestMirror
    requestMirror:
      backendRef:
        name: shadow
        port: 8080
```

### HTTPRoute CORS

*Attribution: 2026-11-traefik-traefik-release-notes.*

Use a `CORS` filter to set a rule's cross-origin policy. [HTTPRoute CORS filter](https://github.com/traefik/traefik/pull/13437)

```yaml
filters:
  - type: CORS
    cors:
      allowOrigins: [https://app.example.com]
      allowMethods: [GET]
```

## Gateway backends, namespaces, and TLS

### Cross-namespace HTTPRoute backends

*Attribution: 3.1.0.*

An HTTPRoute can set `backendRefs[].namespace` to reference a Service in another namespace. Authorize the reference with a `ReferenceGrant` in the Service's namespace.

### Gateway backend reference scope

*Attribution: 3.7.0.*

Version 3.7.5 rejects cross-provider `backendRefs` that specify `namespace`. In 3.7.7, an `ExtensionRef` filter on a backend resolves in the owning HTTPRoute's namespace, including when the backend is elsewhere. [Backend references](https://github.com/traefik/traefik/pull/13322) · [ExtensionRef filters](https://github.com/traefik/traefik/pull/13462)

### Gateway backend protocol selection

*Attribution: 3.2.0.*

Set the Kubernetes Service port's `appProtocol` to choose the upstream protocol for an `HTTPRoute` or `GRPCRoute` backend. For example, use `appProtocol: https` for an HTTPS backend.

### HTTPRoute backend scheme default

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.15, an `HTTPRoute` backend uses HTTP when the Service port omits `appProtocol`. Set the port's `appProtocol` explicitly when the backend requires another protocol. [Backend scheme default](https://github.com/traefik/traefik/pull/13935)

### Gateway native service load balancing

*Attribution: 3.2.0.*

Set `providers.kubernetesGateway.nativeLBByDefault: true` to send traffic to Kubernetes Service cluster IPs by default and let Kubernetes select the backend Pods.

### Gateway backend TLS policy

*Attribution: 3.2.0.*

Attach a `BackendTLSPolicy` to a backend Service to configure TLS and certificate validation for the Gateway's connection to that Service.

### Backend TLS for TLSRoute and GRPCRoute

*Attribution: 2026-11-traefik-traefik-release-notes.*

`BackendTLSPolicy` can configure TLS validation for `TLSRoute` and gRPC backends in 3.8. The policy's ancestor status for these routes uses the associated Gateway's namespace. [TLSRoute backends](https://github.com/traefik/traefik/pull/13332) · [gRPC backends](https://github.com/traefik/traefik/pull/13265) · [Policy ancestor status](https://github.com/traefik/traefik/pull/13966)

### Gateway frontend client certificates

*Attribution: 2026-11-traefik-traefik-release-notes.*

Configure frontend client certificate validation on a Gateway to authenticate connecting clients with mutual TLS. [Client certificate validation](https://github.com/traefik/traefik/pull/14129)

### Gateway backend client certificates

*Attribution: 2026-11-traefik-traefik-release-notes.*

Configure a Gateway backend client certificate when the upstream service requires the Gateway itself to authenticate with mutual TLS. [Backend client certificate](https://github.com/traefik/traefik/pull/14119)

### Gateway CA bundles

*Attribution: 2026-11-traefik-traefik-release-notes.*

The Gateway provider accepts `ClusterTrustBundle` CA certificate references, allowing trust roots to be shared through a cluster-scoped Kubernetes resource. [ClusterTrustBundle support](https://github.com/traefik/traefik/pull/13410)

### BackendTLSPolicy ancestor namespace

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, the provider reports the ancestor of a `BackendTLSPolicy` in the namespace of the associated Gateway. [Policy ancestor status](https://github.com/traefik/traefik/pull/13964)

## Gateway status and diagnosis

### HTTPRoute attachment status

*Attribution: 3.1.0.*

Inspect `status.parents` on an HTTPRoute for the Gateway provider's attachment and invalid-route conditions.

### GatewayClass supported features

*Attribution: 3.2.0.*

Inspect `status.supportedFeatures` on the GatewayClass to see which Gateway API features the controller reports.

### Gateway route status ownership

*Attribution: 3.7.0.*

Starting in 3.7.6, the controller updates route parent status only for Gateways it manages. [Managed Gateway statuses](https://github.com/traefik/traefik/pull/13397)

### Gateway status conditions

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.17, Traefik preserves Gateway status conditions owned by other controllers when it updates a Gateway's status. [Status updates](https://github.com/traefik/traefik/pull/14128)

### Gateway API status timing

*Attribution: 2026-11-traefik-traefik-release-notes.*

The provider updates Gateway API statuses once it has built the routing configuration. [Status update timing](https://github.com/traefik/traefik/pull/13327)

### Gateway configuration error logs

*Attribution: 2026-10-traefik-traefik-release-notes.*

The Gateway provider reports user configuration errors at debug level in 3.7.17. Enable debug logging to see those messages while diagnosing configuration. [Log level change](https://github.com/traefik/traefik/pull/14159)

## Service discovery and Ingress status

### EndpointSlice service discovery

*Attribution: 3.1.0.*

The Kubernetes Ingress, CRD, and Gateway providers discover backends through EndpointSlices. Update custom RBAC to allow the controller to list and watch `endpointslices` in the `discovery.k8s.io` API group.

### NodePort backends on internal node addresses

*Attribution: 3.1.0.*

For a NodePort Service, set `nodePortLB: true` on the IngressRoute service reference or add `traefik.ingress.kubernetes.io/service.nodeportlb: "true"` to the Service used by an Ingress. This routes to the nodes' internal IPs on the NodePort.

### ExternalName health checks

*Attribution: 3.1.0.*

Configure an active probe on an IngressRoute service entry that refers to an ExternalName Service, for example with `healthCheck.path: /healthz`.

### Kubernetes serving endpoints

*Attribution: 3.3.0.*

The Kubernetes Ingress and CRD providers can keep routing existing sticky sessions to serving endpoints during termination while ready endpoints handle new sessions.

### Kubernetes Ingress status

*Attribution: 3.4.0.*

The Kubernetes Ingress provider can publish Ingress status from a ClusterIP or NodePort Service selected through `providers.kubernetesIngress.ingressEndpoint.publishedService`. [Ingress status support](https://github.com/traefik/traefik/pull/11100)

### ExternalName Services for Ingress status

*Attribution: 3.6.0.*

The Kubernetes Ingress provider accepts a Service of type `ExternalName` in `providers.kubernetesIngress.ingressEndpoint.publishedService` for publishing Ingress status. [ExternalName publishing](https://github.com/traefik/traefik/pull/12065)

### Ingress status node IPs

*Attribution: 2026-11-traefik-traefik-release-notes.*

Set `reportNodeInternalIPs: true` in the Kubernetes Ingress provider configuration to publish node internal IP addresses in Ingress status. [Ingress status option](https://github.com/traefik/traefik/pull/12920)

### Kubernetes Ingress path prefixes

*Attribution: 3.5.0.*

The Kubernetes Ingress provider supports segment-based matching for `pathType: Prefix`. A path of `/reports` matches that path and paths starting with `/reports/`. [Ingress prefix matching](https://github.com/traefik/traefik/pull/11203)

## CRD configuration, generated names, and reference restrictions

### Optional IngressRoute rule kind

*Attribution: 3.3.0.*

An IngressRoute can omit `spec.routes[].kind` from its route entries. The entry is treated as a `Rule`.

### Kubernetes Ingress CRD validation

*Attribution: 3.4.0.*

The updated Ingress CRD schemas change CEL validation and tighten the accepted HTTP status-code patterns. [CEL validation](https://github.com/traefik/traefik/pull/11311) · [Status-code validation](https://github.com/traefik/traefik/pull/11670)

### Kubernetes CRD load-balancing strategy

*Attribution: 3.4.0.*

The Kubernetes CRD schema no longer supplies a default load-balancing strategy. Specify the strategy explicitly if the resource needs to select one. [CRD schema change](https://github.com/traefik/traefik/pull/11701)

### Kubernetes CRD ingress classes

*Attribution: 3.7.0.*

Set `spec.ingressClassName` on routing CRDs to select their ingress class. Update the installed CRDs before using the field. [Ingress class field](https://github.com/traefik/traefik/pull/12313)

### Kubernetes ServersTransport forwarding timeouts

*Attribution: 2026-11-traefik-traefik-release-notes.*

Version 3.8 extends the forwarding timeouts available in the Kubernetes `ServersTransport` CRD. Update the installed Traefik CRDs before using the added fields. [ServersTransport forwarding timeouts](https://github.com/traefik/traefik/pull/12716)

### Kubernetes CRD service reference checks

*Attribution: 2.11.54; releases.*

In 2.11.54, 3.6.25, and 3.7.10, the Kubernetes CRD provider corrects the check for cross-namespace service references. This can change which existing service references the provider accepts after an upgrade.

[Namespace check fix](https://github.com/traefik/traefik/pull/13573)

### Kubernetes cross-provider reference namespaces

*Attribution: 2026-11-traefik-traefik-release-notes.*

The Kubernetes Ingress, CRD, and Gateway providers expose `crossProviderNamespaces` to restrict the namespaces from which cross-provider references can originate. For example, set `crossProviderNamespaces: [edge]` in the relevant provider's configuration to allow them from `edge`. [Cross-provider namespace option](https://github.com/traefik/traefik/pull/13094)

### Ingress service middleware namespace restrictions

*Attribution: 3.7.11.*

The Kubernetes Ingress provider now enforces its cross-provider namespace restriction on service-level middleware references. [Namespace enforcement](https://github.com/traefik/traefik/pull/13670)

### Kubernetes CRD generated names

*Attribution: 2.11.55; releases.*

In 2.11.55 and 3.7.11, the Kubernetes CRD provider scopes generated Service names to their parent and adds a safe naming option to avoid collisions. If your configuration or tooling uses generated names, verify them after upgrading or enabling safe naming.

[Generated name collisions](https://github.com/traefik/traefik/pull/13656) · [Parent-scoped names](https://github.com/traefik/traefik/pull/13668) · [Safe naming option](https://github.com/traefik/traefik/pull/13689)

### Kubernetes CRD failover service names

*Attribution: 3.7.11.*

Generated failover services take their names from the referenced Kubernetes Services. Check generated names after upgrading if tooling uses them to look up services. [Failover service naming](https://github.com/traefik/traefik/pull/13677)

### Failover service safe naming

*Attribution: 2026-11-traefik-traefik-release-notes.*

The CRD provider's `safeNaming` option also affects failover `TraefikService` resources. Check their resulting names when referencing them from another provider. [Failover scope](https://github.com/traefik/traefik/pull/14262) · [Cross-provider references](https://github.com/traefik/traefik/pull/13768)

### Gateway API generated service names

*Attribution: 3.7.9.*

The Gateway API provider changed its generated service names. If your configuration refers to those names, check the generated names after upgrading and update the references. [Migration note](https://github.com/traefik/traefik/pull/13541)

### Gateway API generated router names

*Attribution: 3.6.25; releases.*

In 3.6.25 and 3.7.10, the Kubernetes Gateway API provider avoids collisions between generated router names. If your tooling looks up routers by name, verify those names after upgrading.

[Router naming fix](https://github.com/traefik/traefik/pull/13580)

### Kubernetes Errors middleware request headers

*Attribution: 3.7.11; 2.11.53; 3.6.24.*

The CRD schema gained `Middleware.spec.errors.errorRequestHeaders` in 3.7.8. Update the installed CRDs before setting this field on a Kubernetes Middleware. On the v2.11 line, update the installed Kubernetes CRDs to 2.11.53 before using the field; on the v3.6 line, update them to 3.6.24 before setting it.

[CRD schema fix](https://github.com/traefik/traefik/pull/13498)

## Ingress NGINX setup and annotations

### Experimental Ingress NGINX provider

*Attribution: 3.5.0.*

The experimental provider reads existing `ingress-nginx` Ingress resources, so you can reuse manifests during a controller migration. Check that the provider supports the annotations your manifests use. [Provider support](https://github.com/traefik/traefik/pull/11844) · [Annotation support](https://github.com/traefik/traefik/pull/11920)

### Ingress NGINX provider graduation

*Attribution: 3.7.0.*

Enable `providers.kubernetesIngressNginx` directly and remove the experimental flag. Include ConfigMap access if you maintain the provider's RBAC. [Migration guide](https://doc.traefik.io/traefik/migrate/nginx-to-traefik/) · [ConfigMap RBAC](https://github.com/traefik/traefik/pull/12557)

### Ingress NGINX snippets

*Attribution: 3.7.0.*

The provider parses `configuration-snippet`, `server-snippet`, and `auth-snippet` as an allowlisted subset of NGINX directives. Header manipulation, rewrites, and selected variables can carry over, so audit snippets before migrating. [Annotation reference](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/ingress-nginx/)

### Ingress NGINX routing annotations

*Attribution: 3.7.0.*

Existing Ingresses can use canary routing, `rewrite-target`, `app-root`, `auth-signin`, `proxy-next-upstream` controls, and per-Ingress entry point selection. The provider's `ipAllowListStrategy` applies to both `allowlist-source-range` and `whitelist-source-range`. [Annotation reference](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/ingress-nginx/) · [Source IP strategy](https://github.com/traefik/traefik/pull/12932)

### Ingress NGINX custom response headers

*Attribution: 3.7.0.*

The `nginx.ingress.kubernetes.io/custom-headers` annotation references a ConfigMap of response headers. Configure the provider's global allowed response headers and allow cross-namespace resources if the ConfigMap is in another namespace. [Custom headers](https://github.com/traefik/traefik/pull/12414) · [Provider controls](https://github.com/traefik/traefik/pull/12680)

### Ingress NGINX default backend

*Attribution: 3.7.11.*

Authentication, custom response headers, custom error pages, and SSL redirects now apply to an Ingress's default backend. [Default backend middleware](https://github.com/traefik/traefik/pull/13575)

### Ingress NGINX default entry points

*Attribution: 3.7.11.*

When an Ingress uses the provider's default entry points, selection honors `entryPoints.<name>.asDefault` and excludes internal entry points. [Default entry point selection](https://github.com/traefik/traefik/pull/13629)

### Ingress NGINX HTTP entry point

*Attribution: 2026-11-traefik-traefik-release-notes.*

Set `disableHTTPEntryPoint: true` in the Ingress NGINX provider configuration to disable its HTTP entry point. [HTTP entry point option](https://github.com/traefik/traefik/pull/13354)

### Ingress NGINX rate-limit allowlist

*Attribution: 2026-11-traefik-traefik-release-notes.*

Use the `nginx.ingress.kubernetes.io/limit-allowlist` annotation to exempt specified client addresses or CIDRs from rate limiting. [Rate-limit allowlist](https://github.com/traefik/traefik/pull/12918)

### Ingress NGINX prefix locations

*Attribution: 2026-11-traefik-traefik-release-notes.*

In 3.7.20 and 3.8.0, `server-snippet` supports the `^~` location modifier, as in `location ^~ /assets/`. [Location modifier](https://github.com/traefik/traefik/pull/13904)

## Ingress NGINX paths, redirects, and response policy

### Ingress NGINX regex redirects

*Attribution: 3.7.9.*

The Ingress NGINX provider now handles redirects correctly when the `use-regex` annotation is enabled. [Redirect fix](https://github.com/traefik/traefik/pull/13476)

### Ingress NGINX rewrite targets

*Attribution: 3.7.11.*

Starting in 3.7.8, the Ingress NGINX provider sanitizes the rewritten target path before forwarding the request. [Rewrite sanitization](https://github.com/traefik/traefik/pull/13506)

### Ingress NGINX app-root variables

*Attribution: 3.7.11.*

Starting in 3.7.7, the Ingress NGINX provider interpolates NGINX variables in `app-root` redirects. [App-root interpolation](https://github.com/traefik/traefik/pull/13398)

### Kubernetes www redirects

*Attribution: 3.7.12.*

The Kubernetes Ingress and Ingress NGINX providers now handle `www` redirects when the request host includes a non-numeric port. [Redirect fix](https://github.com/traefik/traefik/pull/13708)

### Ingress NGINX HTTPS redirects with TLS passthrough

*Attribution: 3.7.13.*

With both `ssl-passthrough` and `force-ssl-redirect` enabled, the Ingress NGINX provider creates an HTTP router to redirect requests to HTTPS. [Redirect router](https://github.com/traefik/traefik/pull/13457)

### Ingress NGINX HTTP routing with SSL passthrough

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, the Ingress NGINX provider uses its regular Ingress HTTP routing logic to build the HTTP router for an Ingress with `ssl-passthrough`. [HTTP router construction](https://github.com/traefik/traefik/pull/13915)

### Ingress NGINX trailing capture groups

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, the trailing capture group in an `ImplementationSpecific` Ingress path is optional, so the path can match without that group. [Path matching](https://github.com/traefik/traefik/pull/13455)

### Ingress NGINX wildcard CORS origins

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, the Ingress NGINX provider supports wildcard origins in the `nginx.ingress.kubernetes.io/cors-allow-origin` annotation. [CORS origins](https://github.com/traefik/traefik/pull/13726)

### Ingress NGINX CORS and redirects

*Attribution: 2026-11-traefik-traefik-release-notes.*

Starting in 3.7.18, the provider applies CORS handling before redirect annotations. [Middleware ordering](https://github.com/traefik/traefik/pull/14093)

### Ingress NGINX upstream host and authentication

*Attribution: 2026-11-traefik-traefik-release-notes.*

In 3.7.20 and 3.8.0, the provider applies the `upstream-vhost` host override after authentication, so the override takes effect for the backend request. [Upstream host ordering](https://github.com/traefik/traefik/pull/13787)

## Ingress NGINX names, authentication, and affinity

### Ingress NGINX generated names

*Attribution: 2026-10-traefik-traefik-release-notes.*

The Ingress NGINX provider stops normalizing resource names in 3.7.14 and avoids generated name collisions across namespaces in 3.7.17. Check generated names after upgrading if other providers or tooling reference them. [Resource names](https://github.com/traefik/traefik/pull/13922) · [Namespace collisions](https://github.com/traefik/traefik/pull/14140)

### Ingress NGINX authentication secrets

*Attribution: 3.7.0.*

Starting in 3.7.5, the Ingress NGINX provider skips an Ingress when it cannot resolve the `auth-secret` reference. [Auth-secret resolution](https://github.com/traefik/traefik/pull/13323)

### Ingress NGINX client authentication

*Attribution: 3.7.11.*

The Ingress NGINX provider deduplicates client-authentication TLS options across Ingresses that share a host. [Shared-host TLS options](https://github.com/traefik/traefik/pull/13638)

### Ingress NGINX TLS option names

*Attribution: 3.7.12.*

The Ingress NGINX provider now avoids generated TLS option name collisions between Ingresses in different namespaces. [TLS option naming fix](https://github.com/traefik/traefik/pull/13721)

### Ingress NGINX Basic and Digest credentials

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, the Ingress NGINX provider removes the `Authorization` request header when using Basic or Digest authentication. Backends behind those routes no longer receive that header. [Header handling](https://github.com/traefik/traefik/pull/13631)

### Ingress NGINX client authentication

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.15, `auth-tls` client authentication applies to the whole host, including paths from other Ingresses for that host. The release also corrects the cross-namespace check for TLS options shared through `auth-tls-secret`. [Host-wide authentication](https://github.com/traefik/traefik/pull/14057) · [Shared TLS options](https://github.com/traefik/traefik/pull/14066)

### Ingress NGINX client TLS headers

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.14, the Ingress NGINX HTTP router sets the `Ssl-Client-*` request headers. [Client TLS headers](https://github.com/traefik/traefik/pull/13912)

### Ingress NGINX client certificates without a host

*Attribution: 2026-11-traefik-traefik-release-notes.*

Starting in 3.7.18, `auth-tls` annotations on hostless Ingresses apply to the default TLS option. The release also corrects `Ssl-Client-*` header handling when multiple Ingresses share a host. [Hostless client authentication](https://github.com/traefik/traefik/pull/14224) · [Shared host headers](https://github.com/traefik/traefik/pull/14160)

### Kubernetes middleware Secret references

*Attribution: 2026-10-traefik-traefik-release-notes.*

In 3.7.17, the Kubernetes CRD, Ingress, and Ingress NGINX providers resolve Secret references when building authentication middleware. [Secret resolution](https://github.com/traefik/traefik/pull/14083)

### Ingress NGINX sticky cookie expiration

*Attribution: 3.7.13.*

The Ingress NGINX provider now calculates the sticky-session cookie expiration per request. [Cookie expiration](https://github.com/traefik/traefik/pull/13496)

### Ingress NGINX sticky cookie domain

*Attribution: 3.7.13.*

A configured sticky-session cookie domain such as `.example.com` keeps its leading dot in the outgoing cookie's `Domain` attribute. [Cookie domain handling](https://github.com/traefik/traefik/pull/13456)
