# Policies, Security, and Capabilities

## Configure TLS from Gateways to backends

### BackendTLSPolicy availability and identity validation

`BackendTLSPolicy` is generally available in the Standard channel for TLS
from the Gateway to backends (1.4.0).

Support for `subjectAltNames` moved from Core to Extended in 1.3.0; verify
controller support before relying on this field for backend certificate
validation. When `BackendTLSPolicy` specifies `subjectAltNames`, validation
of those names takes precedence over hostname validation (1.4.0).

`BackendTLSPolicy` subject alternative names and TLS options are in the
Standard channel, as is `TLSRouteMixedMode`
(`2026-10-kubernetes-sigs-gateway-api-release-notes`).

Additional route types can use `BackendTLSPolicy` to configure TLS from the
Gateway to the backend (1.6.0).

### References and certificate authorities

Check the policy's `ResolvedRefs` condition to see whether it could resolve
its references (1.4.0).

`BackendTLSPolicy` accepts implementation-specific strings in
`wellKnownCACertificates`; use a value supported by your controller (1.5.0).

The API raises the certificate authority reference limit from 8 to 16
(1.6.0).

### Gateway-wide backend TLS and client certificates

Gateway-wide backend TLS configuration lives in `GatewayTLSConfig` under
the Gateway's `spec.tls`; update code that constructs Gateways accordingly
(1.4.0).

Use the Standard channel to select the client certificate a Gateway
presents when originating TLS connections to backends. Check the Gateway's
`ResolvedRefs` condition for invalid Gateway-level backend TLS configuration
(1.5.0).

## Validate incoming client certificates

A Gateway can use the Standard channel to validate client certificates for
incoming connections whose TLS terminates at the Gateway. Inspect listener
conditions for the reason when the client certificate validation
configuration is invalid (1.5.0).

## Use experimental shared trust bundles

With `ClusterTrustBundle` feature support, reference a shared trust bundle
through `caCertificateRefs` in `BackendTLSPolicy` or Gateway frontend TLS
validation (`2026-10-kubernetes-sigs-gateway-api-release-notes`).

```yaml
caCertificateRefs:
  - group: certificates.k8s.io
    kind: ClusterTrustBundle
    name: edge-ca
```

## Configure experimental authorization and authentication

`HTTPRoute` can delegate request authorization to an external service. The
experimental configuration covers gRPC authorization services as well
(1.4.0).

The Experimental channel adds Gateway-wide authentication alongside
per-`HTTPRoute` authentication (1.5.0). See
[listener filters](gateways-listeners-and-status.md) for experimental
external authentication or payload processing before route selection.

## Configure experimental retry budgets

An `XBackendTrafficPolicy` retry budget limits retries across all endpoints
of a destination Service. Use `budget.percent` to cap retries relative to
active requests and `budget.interval` to set the window for counting
requests (1.3.0).

```yaml
budget:
  percent: 20
  interval: 10s
```

## Migrate experimental backend session persistence

### Earlier policy and field changes

Move backend session persistence configuration from `BackendLBPolicy` to
`XBackendTrafficPolicy` (1.3.0).

Session persistence permits `cookieConfig` only when `type` is `Cookie`
(1.5.0). Remove `idleTimeout` from manifests using the experimental session
persistence API (1.6.0).

### EndpointSelector persistence

The following migration is from
`2026-10-kubernetes-sigs-gateway-api-release-notes` and is Experimental:

- Move route-inline or `BackendTrafficPolicy` session persistence to an
  `XBackend` of type `EndpointSelector`.
- Rename `cookieConfig` to `cookie`.
- Move `sessionName` to `cookie.name` (optional, Extended) or `header.name`
  (required for header persistence, Core).
- Cookies default to `Path=/`. Set `cookie.path` (Extended) to retain a
  route-specific path.

```yaml
type: Cookie
cookie:
  name: orders-session
  path: /orders
```

## Configure experimental XBackend destinations

### Select endpoints

Use the `EndpointSelector` backend type to route to in-cluster Pods
selected by label. The API validates label keys in
`endpointSelector.matchLabels`
(`2026-10-kubernetes-sigs-gateway-api-release-notes`).

```yaml
endpointSelector:
  matchLabels:
    app: orders
```

### Migrate ports and choose protocols

For `XBackend`, rename `spec.port.port` to `spec.port.number`, remove
`spec.port.name`, and omit `backendRef.port` on references to an `XBackend`.
Use `WSS` for WebSockets over TLS. Protocol validation requires TLS for
`HTTP2` and requires TLS to be disabled for `H2C`
(`2026-10-kubernetes-sigs-gateway-api-release-notes`).
