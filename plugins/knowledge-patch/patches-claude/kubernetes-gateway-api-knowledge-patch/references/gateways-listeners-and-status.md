# Gateways, Listeners, and Status

## Request Gateway addresses

### Automatic assignment

In 1.3.0, `Gateway.spec.addresses` uses `GatewaySpecAddress` entries. Omitting
`value` requests automatic assignment for the selected address type.
Controllers without `GatewayEmptyAddress` support must report
`Programmed=False` with reason `AddressNotAssigned` for an omitted value.

```yaml
spec:
  addresses:
    - type: IPAddress
```

### Experimental address routability

Set `routability` per entry in `Gateway.spec.addresses` to request different
scopes on the same Gateway. Omit it for the controller default, use `Cluster`
for cluster scope, or use a domain-prefixed implementation-specific value.
Check for `GatewayAddressRoutability` and `GatewayAddressRoutabilityCluster`
support (`2026-10-kubernetes-sigs-gateway-api-release-notes`).

```yaml
spec:
  addresses:
    - type: IPAddress
      routability: Cluster
```

## Configure Gateway infrastructure

For a missing, malformed, or unsupported resource referenced by
`Gateway.spec.infrastructure.parametersRef`, controllers should set
`Accepted=False` with reason `InvalidParameters`. `GatewayInfrastructure`
is classified as Standard in conformance (1.3.0).

`Gateway.spec.infrastructure.annotations` allows up to 16 entries (1.6.0).

## Extend Gateway listeners and attach routes

### Listener resources

The experimental `XListenerSet` can add listeners to an existing Gateway,
including across namespaces when the Gateway permits it. Each listener
must specify a `port` (1.3.0). See
[API migration](api-lifecycle-and-upgrades.md) for migration to Standard
`ListenerSet` in 1.5.0.

A listener in a `ListenerSet` allows routes from the `ListenerSet`'s own
namespace by default (1.6.0).

### Experimental default Gateways

A default Gateway can attach eligible routes that omit an explicit
reference to that Gateway (1.4.0).

### TLS listener validation

Gateway and `ListenerSet` listeners with `protocol: TLS` validate their TLS
mode. Attach `TCPRoute` to listeners with `protocol: TCP`, since TLS
listeners no longer accept it (1.5.0).

### Experimental pre-routing filters

With `GatewayListenerFilters` support, set `filters` on a `Gateway` or
`ListenerSet` listener to apply external authentication or payload
processing before route selection
(`2026-10-kubernetes-sigs-gateway-api-release-notes`).

## Interpret listener and attachment status

### Attachment counts and programming failures

In 1.5.0, `Gateway.status.attachedListenerSets` counts `ListenerSet` objects
that successfully attached to the Gateway. A Gateway listener's
`attachedRoutes` includes only accepted routes.

A `ListenerSet` can report `ListenersNotValid` as the reason for its
`Programmed` condition (1.5.0).

### Optional conflict conditions

A listener without a conflict can omit `Conflicted`. When reading listener
status, accept an absent condition as well as an explicit `Conflicted=False`
(1.6.0).

### TLS connection coalescing

Gateway listener status can report `OverlappingTLSConfig` when TLS settings
overlap in a way that can interfere with HTTP/2 connection reuse.
Controllers are advised to return HTTP `421 Misdirected Request` when the
hostname and SNI matching rules make a coalesced HTTPS request misdirected
(1.3.0).

## Resolve overlapping route hostnames

Controllers that advertise `GatewayRouteHostnameIntersectionPrecedence`
rank overlapping `HTTPRoute`, `GRPCRoute`, and `TLSRoute` objects by their
original route hostname specificity when resolving precedence
(`2026-10-kubernetes-sigs-gateway-api-release-notes`).

Controllers can allow both `HTTPRoute` and `GRPCRoute` on the same hostname
or reject the combination. Check controller behavior before sharing a
hostname between them (1.6.0).

## Discover capabilities and configure tracing

`GatewayClass.status.supportedFeatures` is available in the Standard
channel for controllers to advertise implementation capabilities (1.4.0).

Use the experimental `Mesh` resource for mesh-wide configuration and read
its status to discover which features the mesh implementation supports
(1.4.0).

Use experimental `XTelemetryPolicy` to configure distributed tracing for
Gateways. The Standardized Attribute Dictionary (GEP-5253) defines shared
traffic attributes based on OpenTelemetry semantic conventions for use by
this policy (`2026-10-kubernetes-sigs-gateway-api-release-notes`).
