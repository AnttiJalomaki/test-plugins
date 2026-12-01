# Gateways, Listeners, and TLS

## Gateway addresses and infrastructure

### Automatic assignment of Gateway addresses

(1.3.0)

`Gateway.spec.addresses` now uses `GatewaySpecAddress` entries, where omitting `value` requests automatic assignment for the selected address type. Controllers without `GatewayEmptyAddress` support must report `Programmed=False` with reason `AddressNotAssigned` for an omitted value.

```yaml
spec:
  addresses:
    - type: IPAddress
```

### Experimental Gateway address routability

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Set `routability` per entry in `Gateway.spec.addresses` to request different scopes on the same Gateway. Omit it for the controller default, use `Cluster` for cluster scope, or use a domain-prefixed implementation-specific value. Check for `GatewayAddressRoutability` and `GatewayAddressRoutabilityCluster` support.

```yaml
spec:
  addresses:
    - type: IPAddress
      routability: Cluster
```

### Gateway infrastructure parameter errors

(1.3.0)

For a missing, malformed, or unsupported resource referenced by `Gateway.spec.infrastructure.parametersRef`, controllers should set `Accepted=False` with reason `InvalidParameters`. `GatewayInfrastructure` is classified as Standard in conformance.

### Gateway infrastructure annotation limit

(1.6.0)

`Gateway.spec.infrastructure.annotations` now allows up to 16 entries.

## Listener configuration and authentication

### Experimental `XListenerSet`

(1.3.0)

Use an `XListenerSet` to add listeners to an existing Gateway, including across namespaces when the Gateway permits it. Each listener must specify a `port`.

### TLS listener validation

(1.5.0)

Gateway and `ListenerSet` listeners with `protocol: TLS` now validate their TLS mode. Attach `TCPRoute` to listeners with `protocol: TCP` since TLS listeners no longer accept it.

### Experimental Gateway authentication

(1.5.0)

The Experimental channel adds Gateway-wide authentication alongside per-`HTTPRoute` authentication.

### Experimental pre-routing listener filters

(2026-10-kubernetes-sigs-gateway-api-release-notes)

With `GatewayListenerFilters` support, set `filters` on a `Gateway` or `ListenerSet` listener to apply external authentication or payload processing before route selection.

## Incoming TLS and connection reuse

### TLS connection coalescing

(1.3.0)

Gateway listener status can report `OverlappingTLSConfig` when TLS settings overlap in a way that can interfere with HTTP/2 connection reuse. Controllers are advised to return HTTP `421 Misdirected Request` when the hostname and SNI matching rules make a coalesced HTTPS request misdirected.

### Gateway client certificate validation reaches Standard

(1.5.0)

A Gateway can validate client certificates for incoming connections whose TLS terminates at the Gateway using the Standard channel. Inspect the listener conditions for the reason when the client certificate validation configuration is invalid.

## Backend TLS configuration and certificate identity

### `BackendTLSPolicy` reaches Standard

(1.4.0)

`BackendTLSPolicy` is generally available in the Standard channel for configuring TLS from the Gateway to backends.

### Gateway backend TLS configuration moves

(1.4.0)

Gateway-wide backend TLS configuration now lives in `GatewayTLSConfig`. Update code that constructs Gateways to set this configuration under the Gateway's `spec.tls`.

### Gateway client certificates for backend TLS reach Standard

(1.5.0)

Use the Standard channel to select the client certificate a Gateway presents when it originates TLS connections to backends. Check the Gateway’s `ResolvedRefs` condition for invalid Gateway-level backend TLS configuration.

### Backend TLS subject alternative names

(1.3.0)

`BackendTLSPolicy` support for `subjectAltNames` moved from Core to Extended, so verify controller support before relying on this field for backend certificate validation.

### Backend certificate identity validation

(1.4.0)

When `BackendTLSPolicy` specifies `subjectAltNames`, validation of those names takes precedence over hostname validation.

### Backend TLS options and mixed TLS routing reach Standard

(2026-10-kubernetes-sigs-gateway-api-release-notes)

`BackendTLSPolicy` subject alternative names and TLS options are now in the Standard channel, as is the `TLSRouteMixedMode` feature.

### Implementation-specific backend CAs

(1.5.0)

`BackendTLSPolicy` now accepts implementation-specific strings in `wellKnownCACertificates`. Use a value supported by your controller.

### Certificate authority reference limit

(1.6.0)

The API raises the certificate authority reference limit from 8 to 16.

### `BackendTLSPolicy` supports more route types

(1.6.0)

Additional route types can now use `BackendTLSPolicy` to configure TLS from the Gateway to the backend.

### Experimental `ClusterTrustBundle` references

(2026-10-kubernetes-sigs-gateway-api-release-notes)

With `ClusterTrustBundle` feature support, reference a shared trust bundle through `caCertificateRefs` in `BackendTLSPolicy` or Gateway frontend TLS validation.

```yaml
caCertificateRefs:
  - group: certificates.k8s.io
    kind: ClusterTrustBundle
    name: edge-ca
```
