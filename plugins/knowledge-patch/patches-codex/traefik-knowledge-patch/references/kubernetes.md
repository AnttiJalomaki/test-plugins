# Kubernetes and Gateway API

## Provider activation and API manifests

### Kubernetes Gateway provider graduation (batch 3.1.0)

Enable the provider under `providers.kubernetesGateway` and remove the old `experimental.kubernetesGateway` flag. Update the installed Gateway API CRDs to v1.1.0.

```yaml
providers:
  kubernetesGateway: {}
```

### Kubernetes upgrade manifests (batch 3.2.0)

Update the Gateway API CRDs to v1.2.0 and apply the corresponding Gateway provider RBAC. If you use the Kubernetes CRD provider, update its CRDs too. [3.1 to 3.2 migration guide](https://doc.traefik.io/traefik/v3.2/migration/v3/#v31-to-v32)

### Gateway API v1.3 (batch 3.5.0)

The Kubernetes Gateway provider supports Gateway API v1.3.0. Use the v1.3.0 Gateway API CRDs when deploying this API version. [Gateway API support](https://github.com/traefik/traefik/pull/11719) · [Migration guide](https://doc.traefik.io/traefik/migration/v3/#v350)

### Gateway API v1.4 (batch 3.6.0)

Use Gateway API v1.4.0 CRDs with the Kubernetes Gateway provider. `BackendTLSPolicy` and `GatewayClass.status.supportedFeatures` graduate to the Standard channel in this version. [Gateway API v1.4.0](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.4.0)

### Gateway API v1.5.1 (batch 3.7.0)

Update the installed Gateway API CRDs to v1.5.1. A listener can list multiple certificates in `tls.certificateRefs` for SNI-based selection, and a `BackendTLSPolicy` can use a `Secret` in `validation.caCertificateRefs` for backend CA trust. [Gateway API upgrade](https://github.com/traefik/traefik/pull/12768) · [Listener certificates](https://github.com/traefik/traefik/pull/12590) · [Backend CA secrets](https://github.com/traefik/traefik/pull/12927)

### Gateway API CRDs and Experimental Channel bundle (batch 3.7.10; batch 3.7.11)

The Kubernetes Gateway provider uses Gateway API v1.6.1 in 3.7.10; update the installed Gateway API CRDs to match when upgrading. For 3.7.11, install the Experimental Channel CRD bundle for Gateway API v1.6.1.

[Gateway API update](https://github.com/traefik/traefik/pull/13589) · [CRD requirement](https://github.com/traefik/traefik/pull/13634) · [Migration clarification](https://github.com/traefik/traefik/pull/13628)

### Gateway API versions (October release notes[^october])

The Kubernetes Gateway provider uses Gateway API v1.6.2 in 3.7.14 and v1.6.3 in 3.7.15. Check the installed Gateway API CRD version when upgrading. [v1.6.2 update](https://github.com/traefik/traefik/pull/13984) · [v1.6.3 update](https://github.com/traefik/traefik/pull/14017)

### Gateway API CRD upgrade (November release notes[^november])

Upgrade the Gateway API CRDs to at least v1.7.0 before running the Kubernetes Gateway provider in 3.8.0. The provider reads `TCPRoute` through its `v1` API. [Migration guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/#v380) · [Minimum CRD version](https://github.com/traefik/traefik/pull/14190) · [TCPRoute API](https://github.com/traefik/traefik/pull/13626)

## Gateway listeners, selection, and status

### Gateway configuration (October release notes[^october])

Starting in 3.7.14, the Kubernetes Gateway provider supports configuring Gateways. [Gateway configuration](https://github.com/traefik/traefik/pull/13819)

### GatewayClass selection (November release notes[^november])

Set `providers.kubernetesGateway.gatewayClass: traefik` to scope the provider to the GatewayClass named `traefik`. [GatewayClass option](https://github.com/traefik/traefik/pull/14029)

### Gateway listener isolation (November release notes[^november])

Version 3.8 isolates Gateway API listeners. Route attachment to a listener limits which listener can serve that route, including when listeners share an entry point. [Listener isolation](https://github.com/traefik/traefik/pull/13738)

### Gateway ListenerSets (November release notes[^november])

Use a `ListenerSet` to attach additional listeners to a Gateway that allows them. This lets listener definitions live alongside the workloads that own them. [ListenerSet support](https://github.com/traefik/traefik/pull/12909)

### Gateway listener filters (November release notes[^november])

Version 3.8 supports Gateway API filters at the listener level, so policies common to the listener can be configured there. [Listener filters](https://github.com/traefik/traefik/pull/14320)

### GatewayClass supported features (batch 3.2.0)

Inspect `status.supportedFeatures` on the GatewayClass to see which Gateway API features the controller reports.

### HTTPRoute attachment status (batch 3.1.0)

Inspect `status.parents` on an HTTPRoute for the Gateway provider's attachment and invalid-route conditions.

### Gateway route status ownership (batch 3.7.0)

Starting in 3.7.6, the controller updates route parent status only for Gateways it manages. [Managed Gateway statuses](https://github.com/traefik/traefik/pull/13397)

### Gateway status conditions (October release notes[^october])

In 3.7.17, Traefik preserves Gateway status conditions owned by other controllers when it updates a Gateway's status. [Status updates](https://github.com/traefik/traefik/pull/14128)

### Gateway API status timing (November release notes[^november])

The provider updates Gateway API statuses once it has built the routing configuration. [Status update timing](https://github.com/traefik/traefik/pull/13327)

### Gateway configuration error logs (October release notes[^october])

The Gateway provider reports user configuration errors at debug level in 3.7.17. Enable debug logging to see those messages while diagnosing configuration. [Log level change](https://github.com/traefik/traefik/pull/14159)

## Gateway route matching and filters

### HTTPRoute match conditions (batch 3.1.0)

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

### gRPC routes (batch 3.2.0)

The Kubernetes Gateway provider accepts `GRPCRoute` resources to route gRPC traffic through a Gateway listener.

### HTTPRoute destination-port matching (batch 3.2.0)

The Gateway provider takes the destination port into account when matching requests to HTTPRoutes.

### HTTPRoute priorities (batch 3.1.0)

The Gateway provider computes priorities for overlapping HTTPRoute matches.

### Gateway API TLSRoute priority (batch 3.4.0)

The Gateway provider sets rule priorities for TLSRoutes, which affects selection when TLS routes overlap. [TLSRoute rule priority](https://github.com/traefik/traefik/pull/11443)

### Gateway route conflicts (October release notes[^october])

In 3.7.14, the Gateway provider skips creating routers shadowed by an earlier router, prevents `TLSRoute` routers from shadowing `TCPRoute` routers, and corrects conflicts between `HTTPRoute` and `GRPCRoute`. [Shadowed routers](https://github.com/traefik/traefik/pull/13946) · [TCP and TLS routes](https://github.com/traefik/traefik/pull/13953) · [HTTP and gRPC routes](https://github.com/traefik/traefik/pull/13421)

### HTTPRoute URL rewriting (batch 3.1.0)

Use a `URLRewrite` filter to change the path sent to the backend within an HTTPRoute rule.

```yaml
filters:
  - type: URLRewrite
    urlRewrite:
      path:
        type: ReplaceFullPath
        replaceFullPath: /internal/reports
```

### HTTPRoute redirect scheme and port (batch 3.1.0)

A `RequestRedirect` filter can set the destination scheme and port.

```yaml
filters:
  - type: RequestRedirect
    requestRedirect:
      scheme: https
      port: 8443
```

### Gateway redirect and Host handling (batch 3.7.0)

In 3.7.6, `RequestRedirect` derives the scheme from the request when the filter omits `scheme`, and `RequestHeaderModifier` can change the upstream `Host`. [Redirect scheme](https://github.com/traefik/traefik/pull/13347) · [Host modification](https://github.com/traefik/traefik/pull/12805)

### Encoded paths in Gateway API filters (batch 3.7.11)

The Kubernetes Gateway provider preserves encoded path segments when applying `URLRewrite` and `RequestRedirect` filters. This keeps the original encoding in rewritten paths and redirect locations. [Encoded path handling](https://github.com/traefik/traefik/pull/13641)

### Gateway response-header filters (batch 3.2.0)

Add a `ResponseHeaderModifier` filter to an HTTPRoute rule to set, add, or remove response headers.

```yaml
filters:
  - type: ResponseHeaderModifier
    responseHeaderModifier:
      set:
        - name: X-Route
          value: reports
```

### HTTPRoute backend timeout (November release notes[^november])

Use `timeouts: {backendRequest: 2s}` in an `HTTPRoute` rule to bound an individual request to a backend. [Backend request timeout](https://github.com/traefik/traefik/pull/14130)

### HTTPRoute retries (November release notes[^november])

Configure retries directly on an `HTTPRoute` rule. For example, `retry: {attempts: 2, codes: [502, 503]}` enables retries for the selected response codes. [HTTPRoute retry](https://github.com/traefik/traefik/pull/14127)

### HTTPRoute request mirroring (November release notes[^november])

Add a `RequestMirror` filter to send a copy of matching requests to a shadow backend. [RequestMirror support](https://github.com/traefik/traefik/pull/14123)

```yaml
filters:
  - type: RequestMirror
    requestMirror:
      backendRef:
        name: shadow
        port: 8080
```

### HTTPRoute CORS (November release notes[^november])

Use a `CORS` filter to set a rule's cross-origin policy. [HTTPRoute CORS filter](https://github.com/traefik/traefik/pull/13437)

```yaml
filters:
  - type: CORS
    cors:
      allowOrigins: [https://app.example.com]
      allowMethods: [GET]
```

## Gateway backends, TLS, and reference scope

### Cross-namespace HTTPRoute backends (batch 3.1.0)

An HTTPRoute can set `backendRefs[].namespace` to reference a Service in another namespace. Authorize the reference with a `ReferenceGrant` in the Service's namespace.

### Gateway backend reference scope (batch 3.7.0)

Version 3.7.5 rejects cross-provider `backendRefs` that specify `namespace`. In 3.7.7, an `ExtensionRef` filter on a backend resolves in the owning HTTPRoute's namespace, including when the backend is elsewhere. [Backend references](https://github.com/traefik/traefik/pull/13322) · [ExtensionRef filters](https://github.com/traefik/traefik/pull/13462)

### Gateway backend protocol selection (batch 3.2.0)

Set the Kubernetes Service port's `appProtocol` to choose the upstream protocol for an `HTTPRoute` or `GRPCRoute` backend. For example, use `appProtocol: https` for an HTTPS backend.

### HTTPRoute backend scheme default (October release notes[^october])

In 3.7.15, an `HTTPRoute` backend uses HTTP when the Service port omits `appProtocol`. Set the port's `appProtocol` explicitly when the backend requires another protocol. [Backend scheme default](https://github.com/traefik/traefik/pull/13935)

### Gateway native service load balancing (batch 3.2.0)

Set `providers.kubernetesGateway.nativeLBByDefault: true` to send traffic to Kubernetes Service cluster IPs by default and let Kubernetes select the backend Pods.

### Gateway backend TLS policy (batch 3.2.0)

Attach a `BackendTLSPolicy` to a backend Service to configure TLS and certificate validation for the Gateway's connection to that Service.

### BackendTLSPolicy ancestor namespace (October release notes[^october])

In 3.7.14, the provider reports the ancestor of a `BackendTLSPolicy` in the namespace of the associated Gateway. [Policy ancestor status](https://github.com/traefik/traefik/pull/13964)

### Backend TLS for TLSRoute and GRPCRoute (November release notes[^november])

`BackendTLSPolicy` can configure TLS validation for `TLSRoute` and gRPC backends in 3.8. The policy's ancestor status for these routes uses the associated Gateway's namespace. [TLSRoute backends](https://github.com/traefik/traefik/pull/13332) · [gRPC backends](https://github.com/traefik/traefik/pull/13265) · [Policy ancestor status](https://github.com/traefik/traefik/pull/13966)

### Gateway frontend client certificates (November release notes[^november])

Configure frontend client certificate validation on a Gateway to authenticate connecting clients with mutual TLS. [Client certificate validation](https://github.com/traefik/traefik/pull/14129)

### Gateway backend client certificates (November release notes[^november])

Configure a Gateway backend client certificate when the upstream service requires the Gateway itself to authenticate with mutual TLS. [Backend client certificate](https://github.com/traefik/traefik/pull/14119)

### Gateway CA bundles (November release notes[^november])

The Gateway provider accepts `ClusterTrustBundle` CA certificate references, allowing trust roots to be shared through a cluster-scoped Kubernetes resource. [ClusterTrustBundle support](https://github.com/traefik/traefik/pull/13410)

## Discovery, service health, and Ingress status

### EndpointSlice service discovery (batch 3.1.0)

The Kubernetes Ingress, CRD, and Gateway providers discover backends through EndpointSlices. Update custom RBAC to allow the controller to list and watch `endpointslices` in the `discovery.k8s.io` API group.

### NodePort backends on internal node addresses (batch 3.1.0)

For a NodePort Service, set `nodePortLB: true` on the IngressRoute service reference or add `traefik.ingress.kubernetes.io/service.nodeportlb: "true"` to the Service used by an Ingress. This routes to the nodes' internal IPs on the NodePort.

### ExternalName health checks (batch 3.1.0)

Configure an active probe on an IngressRoute service entry that refers to an ExternalName Service, for example with `healthCheck.path: /healthz`.

### Kubernetes serving endpoints (batch 3.3.0)

The Kubernetes Ingress and CRD providers can keep routing existing sticky sessions to serving endpoints during termination while ready endpoints handle new sessions.

### Kubernetes Ingress status (batch 3.4.0)

The Kubernetes Ingress provider can publish Ingress status from a ClusterIP or NodePort Service selected through `providers.kubernetesIngress.ingressEndpoint.publishedService`. [Ingress status support](https://github.com/traefik/traefik/pull/11100)

### ExternalName Services for Ingress status (batch 3.6.0)

The Kubernetes Ingress provider accepts a Service of type `ExternalName` in `providers.kubernetesIngress.ingressEndpoint.publishedService` for publishing Ingress status. [ExternalName publishing](https://github.com/traefik/traefik/pull/12065)

### Ingress status node IPs (November release notes[^november])

Set `reportNodeInternalIPs: true` in the Kubernetes Ingress provider configuration to publish node internal IP addresses in Ingress status. [Ingress status option](https://github.com/traefik/traefik/pull/12920)

## CRD schemas and cross-provider references

### Kubernetes Ingress CRD validation (batch 3.4.0)

The updated Ingress CRD schemas change CEL validation and tighten the accepted HTTP status-code patterns. [CEL validation](https://github.com/traefik/traefik/pull/11311) · [Status-code validation](https://github.com/traefik/traefik/pull/11670)

### Kubernetes CRD load-balancing strategy (batch 3.4.0)

The Kubernetes CRD schema no longer supplies a default load-balancing strategy. Specify the strategy explicitly if the resource needs to select one. [CRD schema change](https://github.com/traefik/traefik/pull/11701)

### Optional IngressRoute rule kind (batch 3.3.0)

An IngressRoute can omit `spec.routes[].kind` from its route entries. The entry is treated as a `Rule`.

### Kubernetes CRD ingress classes (batch 3.7.0)

Set `spec.ingressClassName` on routing CRDs to select their ingress class. Update the installed CRDs before using the field. [Ingress class field](https://github.com/traefik/traefik/pull/12313)

### Kubernetes CRD service reference checks (batch 2.11.54; release notes)

In 2.11.54, 3.6.25, and 3.7.10, the Kubernetes CRD provider corrects the check for cross-namespace service references. This can change which existing service references the provider accepts after an upgrade.

[Namespace check fix](https://github.com/traefik/traefik/pull/13573)

### Ingress service middleware namespace restrictions (batch 3.7.11)

The Kubernetes Ingress provider now enforces its cross-provider namespace restriction on service-level middleware references. [Namespace enforcement](https://github.com/traefik/traefik/pull/13670)

### Kubernetes cross-provider reference namespaces (November release notes[^november])

The Kubernetes Ingress, CRD, and Gateway providers expose `crossProviderNamespaces` to restrict the namespaces from which cross-provider references can originate. For example, set `crossProviderNamespaces: [edge]` in the relevant provider's configuration to allow them from `edge`. [Cross-provider namespace option](https://github.com/traefik/traefik/pull/13094)

### Kubernetes Errors middleware request headers (batch 3.7.11; batch 2.11.53; batch 3.6.24)

The CRD schema gained `Middleware.spec.errors.errorRequestHeaders` in 3.7.8; update the installed CRDs before setting this field on a Kubernetes Middleware. On the v2.11 line, update the installed Kubernetes CRDs to 2.11.53 before using the field. On the v3.6 line, update them to 3.6.24 before setting it.

[CRD schema fix](https://github.com/traefik/traefik/pull/13498)

### Kubernetes ServersTransport forwarding timeouts (November release notes[^november])

Version 3.8 extends the forwarding timeouts available in the Kubernetes `ServersTransport` CRD. Update the installed Traefik CRDs before using the added fields. [ServersTransport forwarding timeouts](https://github.com/traefik/traefik/pull/12716)

### Root CAs from Kubernetes ConfigMaps (batch 3.4.0)

The Kubernetes CRD provider can use root CA certificates from ConfigMaps to verify backend TLS certificates. [ConfigMap support](https://github.com/traefik/traefik/pull/11475)

### Kubernetes middleware Secret references (October release notes[^october])

In 3.7.17, the Kubernetes CRD, Ingress, and Ingress NGINX providers resolve Secret references when building authentication middleware. [Secret resolution](https://github.com/traefik/traefik/pull/14083)

### Kubernetes ConfigMap references in plugins (November release notes[^november])

The CRD provider resolves `urn:k8s:configmap:` references in plugin configuration. Use them to source plugin configuration values from a ConfigMap. [Plugin ConfigMap references](https://github.com/traefik/traefik/pull/14118)

## Generated resource names

### Gateway API generated service names (batch 3.7.9)

The Gateway API provider changed its generated service names. If your configuration refers to those names, check the generated names after upgrading and update the references. [Migration note](https://github.com/traefik/traefik/pull/13541)

### Gateway API generated router names (batch 3.6.25; release notes)

In 3.6.25 and 3.7.10, the Kubernetes Gateway API provider avoids collisions between generated router names. If your tooling looks up routers by name, verify those names after upgrading.

[Router naming fix](https://github.com/traefik/traefik/pull/13580)

### TLSRoute listeners sharing an entry point (October release notes[^october])

In 3.7.14, `TLSRoute` router names remain distinct across listeners that share an entry point. Check generated names after upgrading if tooling refers to those routers by name. [Listener naming](https://github.com/traefik/traefik/pull/13959)

### Kubernetes CRD generated names (batch 2.11.55; release notes)

In 2.11.55 and 3.7.11, the Kubernetes CRD provider scopes generated Service names to their parent and adds a safe naming option to avoid collisions. If your configuration or tooling uses generated names, verify them after upgrading or enabling safe naming.

[Generated name collisions](https://github.com/traefik/traefik/pull/13656) · [Parent-scoped names](https://github.com/traefik/traefik/pull/13668) · [Safe naming option](https://github.com/traefik/traefik/pull/13689)

### Kubernetes CRD failover service names (batch 3.7.11)

Generated failover services take their names from the referenced Kubernetes Services. Check generated names after upgrading if tooling uses them to look up services. [Failover service naming](https://github.com/traefik/traefik/pull/13677)

### Failover service safe naming (November release notes[^november])

The CRD provider's `safeNaming` option also affects failover `TraefikService` resources. Check their resulting names when referencing them from another provider. [Failover scope](https://github.com/traefik/traefik/pull/14262) · [Cross-provider references](https://github.com/traefik/traefik/pull/13768)

### Ingress NGINX generated names (October release notes[^october])

The Ingress NGINX provider stops normalizing resource names in 3.7.14 and avoids generated name collisions across namespaces in 3.7.17. Check generated names after upgrading if other providers or tooling reference them. [Resource names](https://github.com/traefik/traefik/pull/13922) · [Namespace collisions](https://github.com/traefik/traefik/pull/14140)

### Ingress NGINX TLS option names (batch 3.7.12)

The Ingress NGINX provider now avoids generated TLS option name collisions between Ingresses in different namespaces. [TLS option naming fix](https://github.com/traefik/traefik/pull/13721)

## Ingress NGINX activation and migration

### Experimental Ingress NGINX provider (batch 3.5.0)

The experimental provider reads existing `ingress-nginx` Ingress resources, so you can reuse manifests during a controller migration. Check that the provider supports the annotations your manifests use. [Provider support](https://github.com/traefik/traefik/pull/11844) · [Annotation support](https://github.com/traefik/traefik/pull/11920)

### Ingress NGINX provider graduation (batch 3.7.0)

Enable `providers.kubernetesIngressNginx` directly and remove the experimental flag. Include ConfigMap access if you maintain the provider's RBAC. [Migration guide](https://doc.traefik.io/traefik/migrate/nginx-to-traefik/) · [ConfigMap RBAC](https://github.com/traefik/traefik/pull/12557)

### Ingress NGINX snippets (batch 3.7.0)

The provider parses `configuration-snippet`, `server-snippet`, and `auth-snippet` as an allowlisted subset of NGINX directives. Header manipulation, rewrites, and selected variables can carry over, so audit snippets before migrating. [Annotation reference](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/ingress-nginx/)

### Ingress NGINX routing annotations (batch 3.7.0)

Existing Ingresses can use canary routing, `rewrite-target`, `app-root`, `auth-signin`, `proxy-next-upstream` controls, and per-Ingress entry point selection. The provider's `ipAllowListStrategy` applies to both `allowlist-source-range` and `whitelist-source-range`. [Annotation reference](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/ingress-nginx/) · [Source IP strategy](https://github.com/traefik/traefik/pull/12932)

### Ingress NGINX custom response headers (batch 3.7.0)

The `nginx.ingress.kubernetes.io/custom-headers` annotation references a ConfigMap of response headers. Configure the provider's global allowed response headers and allow cross-namespace resources if the ConfigMap is in another namespace. [Custom headers](https://github.com/traefik/traefik/pull/12414) · [Provider controls](https://github.com/traefik/traefik/pull/12680)

### Ingress NGINX default entry points (batch 3.7.11)

When an Ingress uses the provider's default entry points, selection honors `entryPoints.<name>.asDefault` and excludes internal entry points. [Default entry point selection](https://github.com/traefik/traefik/pull/13629)

### Ingress NGINX HTTP entry point (November release notes[^november])

Set `disableHTTPEntryPoint: true` in the Ingress NGINX provider configuration to disable its HTTP entry point. [HTTP entry point option](https://github.com/traefik/traefik/pull/13354)

### Ingress NGINX default backend (batch 3.7.11)

Authentication, custom response headers, custom error pages, and SSL redirects now apply to an Ingress's default backend. [Default backend middleware](https://github.com/traefik/traefik/pull/13575)

## Ingress paths, rewrites, redirects, and CORS

### Kubernetes Ingress path prefixes (batch 3.5.0)

The Kubernetes Ingress provider supports segment-based matching for `pathType: Prefix`. A path of `/reports` matches that path and paths starting with `/reports/`. [Ingress prefix matching](https://github.com/traefik/traefik/pull/11203)

### Ingress NGINX regex redirects (batch 3.7.9)

The Ingress NGINX provider now handles redirects correctly when the `use-regex` annotation is enabled. [Redirect fix](https://github.com/traefik/traefik/pull/13476)

### Ingress NGINX rewrite targets (batch 3.7.11)

Starting in 3.7.8, the Ingress NGINX provider sanitizes the rewritten target path before forwarding the request. [Rewrite sanitization](https://github.com/traefik/traefik/pull/13506)

### Ingress NGINX app-root variables (batch 3.7.11)

Starting in 3.7.7, the Ingress NGINX provider interpolates NGINX variables in `app-root` redirects. [App-root interpolation](https://github.com/traefik/traefik/pull/13398)

### Kubernetes www redirects (batch 3.7.12)

The Kubernetes Ingress and Ingress NGINX providers now handle `www` redirects when the request host includes a non-numeric port. [Redirect fix](https://github.com/traefik/traefik/pull/13708)

### Ingress NGINX HTTPS redirects with TLS passthrough (batch 3.7.13)

With both `ssl-passthrough` and `force-ssl-redirect` enabled, the Ingress NGINX provider creates an HTTP router to redirect requests to HTTPS. [Redirect router](https://github.com/traefik/traefik/pull/13457)

### Ingress NGINX HTTP routing with SSL passthrough (October release notes[^october])

In 3.7.14, the Ingress NGINX provider uses its regular Ingress HTTP routing logic to build the HTTP router for an Ingress with `ssl-passthrough`. [HTTP router construction](https://github.com/traefik/traefik/pull/13915)

### Ingress NGINX trailing capture groups (October release notes[^october])

In 3.7.14, the trailing capture group in an `ImplementationSpecific` Ingress path is optional, so the path can match without that group. [Path matching](https://github.com/traefik/traefik/pull/13455)

### Ingress NGINX prefix locations (November release notes[^november])

In 3.7.20 and 3.8.0, `server-snippet` supports the `^~` location modifier, as in `location ^~ /assets/`. [Location modifier](https://github.com/traefik/traefik/pull/13904)

### Ingress NGINX wildcard CORS origins (October release notes[^october])

In 3.7.14, the Ingress NGINX provider supports wildcard origins in the `nginx.ingress.kubernetes.io/cors-allow-origin` annotation. [CORS origins](https://github.com/traefik/traefik/pull/13726)

### Ingress NGINX CORS and redirects (November release notes[^november])

Starting in 3.7.18, the provider applies CORS handling before redirect annotations. [Middleware ordering](https://github.com/traefik/traefik/pull/14093)

### Ingress NGINX upstream host and authentication (November release notes[^november])

In 3.7.20 and 3.8.0, the provider applies the `upstream-vhost` host override after authentication, so the override takes effect for the backend request. [Upstream host ordering](https://github.com/traefik/traefik/pull/13787)

## Ingress NGINX authentication and affinity

### Ingress NGINX authentication secrets (batch 3.7.0)

Starting in 3.7.5, the Ingress NGINX provider skips an Ingress when it cannot resolve the `auth-secret` reference. [Auth-secret resolution](https://github.com/traefik/traefik/pull/13323)

### Ingress NGINX client authentication (batch 3.7.11)

The Ingress NGINX provider deduplicates client-authentication TLS options across Ingresses that share a host. [Shared-host TLS options](https://github.com/traefik/traefik/pull/13638)

### Ingress NGINX client authentication (October release notes[^october])

In 3.7.15, `auth-tls` client authentication applies to the whole host, including paths from other Ingresses for that host. The release also corrects the cross-namespace check for TLS options shared through `auth-tls-secret`. [Host-wide authentication](https://github.com/traefik/traefik/pull/14057) · [Shared TLS options](https://github.com/traefik/traefik/pull/14066)

### Ingress NGINX client TLS headers (October release notes[^october])

In 3.7.14, the Ingress NGINX HTTP router sets the `Ssl-Client-*` request headers. [Client TLS headers](https://github.com/traefik/traefik/pull/13912)

### Ingress NGINX client certificates without a host (November release notes[^november])

Starting in 3.7.18, `auth-tls` annotations on hostless Ingresses apply to the default TLS option. The release also corrects `Ssl-Client-*` header handling when multiple Ingresses share a host. [Hostless client authentication](https://github.com/traefik/traefik/pull/14224) · [Shared host headers](https://github.com/traefik/traefik/pull/14160)

### Ingress NGINX Basic and Digest credentials (October release notes[^october])

In 3.7.14, the Ingress NGINX provider removes the `Authorization` request header when using Basic or Digest authentication. Backends behind those routes no longer receive that header. [Header handling](https://github.com/traefik/traefik/pull/13631)

### Ingress NGINX rate-limit allowlist (November release notes[^november])

Use the `nginx.ingress.kubernetes.io/limit-allowlist` annotation to exempt specified client addresses or CIDRs from rate limiting. [Rate-limit allowlist](https://github.com/traefik/traefik/pull/12918)

### Ingress NGINX sticky cookie expiration (batch 3.7.13)

The Ingress NGINX provider now calculates the sticky-session cookie expiration per request. [Cookie expiration](https://github.com/traefik/traefik/pull/13496)

### Ingress NGINX sticky cookie domain (batch 3.7.13)

A configured sticky-session cookie domain such as `.example.com` keeps its leading dot in the outgoing cookie's `Domain` attribute. [Cookie domain handling](https://github.com/traefik/traefik/pull/13456)

[^october]: Source batch: 2026-10-traefik-traefik-release-notes.

[^november]: Source batch: 2026-11-traefik-traefik-release-notes.
