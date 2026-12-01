# API Lifecycle and Upgrades

## Migrate resource APIs

### TLS routes and ReferenceGrants

`TLSRoute` is Standard in 1.5.0. Use
`apiVersion: gateway.networking.k8s.io/v1` and Kubernetes 1.31 or later for its
CEL validation. The 1.5 Experimental bundle drops `v1alpha2`; `v1alpha3` is
deprecated. Update `ReferenceGrant` manifests to
`apiVersion: gateway.networking.k8s.io/v1` as well. See
[route validation](routes-filters-and-validation.md) for the earlier
`v1alpha3` requirements and the later hostname and rule limits.

### TCP and UDP routes

`TCPRoute` and `UDPRoute` reach GA in 1.6.0. Use
`apiVersion: gateway.networking.k8s.io/v1` for both. Their `v1alpha2` versions
are deprecated and will be removed in a future release.

### Experimental resource identities and ListenerSet migration

In 1.3.0, `XListenerSet` and `XBackendTrafficPolicy` use the
`gateway.networking.x-k8s.io` API group and can coexist with Standard
resources. Moving to future Standard kinds requires recreating the objects
with the Standard kind and API group.

In 1.5.0, migrate `XListenerSet` objects to the Standard `ListenerSet` kind in
the `gateway.networking.k8s.io` API group. The 1.5 Experimental bundle drops
`XListenerSet`.

## Work with safe-upgrade admission checks

In 1.5.0, the `safe-upgrades.gateway.networking.k8s.io`
ValidatingAdmissionPolicy blocks switching installed Standard CRDs to
Experimental CRDs and downgrading to a release before 1.5. Delete the policy
before deliberately performing either operation:

```sh
kubectl delete validatingadmissionpolicy safe-upgrades.gateway.networking.k8s.io
```

In 1.6.0, the policy also blocks installation of monthly releases and older
releases. Upgrades of already installed Experimental CRDs are allowed.

## Update Go consumers and schema tooling

### Gateway construction and listener serialization

Gateway-wide backend TLS configuration moves to `GatewayTLSConfig` in
1.4.0. Update code constructing Gateways to set it under `Gateway.spec.tls`.

In 1.5.0, the Go API serializes an explicitly empty
`ListenerStatus.supportedKinds` slice as `[]`; a nil slice is omitted.

### Module requirements, types, and artifacts

The following changes are attributed to
`2026-10-kubernetes-sigs-gateway-api-release-notes`:

- The main and conformance Go modules declare `go 1.27.0` and use Kubernetes
  v0.37 dependencies.
- `ForwardBodyConfig.MaxSize` is now `int32`, previously `uint16`.
- Check references to the renamed ancestor-reference field in generated
  `BackendAncestorStatus` Go types when updating callers.
- Release artifacts include OpenAPI v2 schemas.

See [CORS client migration](routes-filters-and-validation.md) for the
`TrueField` enum to boolean change.

## Select conformance features and execution settings

### Discover implementation capabilities

In 1.4.0, the conformance suite can infer supported features from
`GatewayClass` status, ignoring mesh features there. A new flag runs the
mesh suite and infers supported features from `Mesh.status`.

### Polling and parallelism

The suite polls more frequently by default in 1.5.0. Use
`DefaultPollInterval` to override the interval.

The suite can disable parallel test execution for an entire run
(`2026-09-kubernetes-sigs-gateway-api-release-notes`).

### TCP and UDP coverage

In 1.6.0, use the `GATEWAY-UDP` profile for UDP conformance tests. The suite
adds `SupportTCPRoute` and enables the TCP/UDP echo server in `echo-basic`
through `UDP_ECHO_SERVER`.

From v1.6.3, stable `TCPRoute` and `UDPRoute` tests run without the provisional
flag (`2026-10-kubernetes-sigs-gateway-api-release-notes`).

### HTTP and gRPC feature selections

For `2026-10-kubernetes-sigs-gateway-api-release-notes`:

- Use `HTTPRouteRetryCodes` and `HTTPRouteRetryConnectionError` in place of
  the removed `HTTPRouteRetry` and `HTTPRouteRetryBackendTimeout` features.
- Remove `HTTPRouteBackendRequestRedirect` from feature selections.
- The suite adds `GRPCRouteRequestHeaderModifier` and provisional coverage
  of `HTTPRouteBackendURLRewrite` for `URLRewrite` at the `HTTPBackendRef`
  level.

## Configure and reuse conformance clients

In 1.6.0, `GRPCRouteWeight` uses a custom client supplied through
`Options.GRPCClient` for sampling requests. The request helper leaves
injected clients open so callers can reuse and close them.

In `2026-10-kubernetes-sigs-gateway-api-release-notes`, set
`ConformanceOptions.WebSocketDialer` to inject a dialer. The suite uses
`websocket.Dial` by default. The gRPC `DefaultClient` supports concurrent
`SendRPC` calls and can be reused after `Close`.

## Interpret conformance status and harness failures

The following checks are from
`2026-10-kubernetes-sigs-gateway-api-release-notes`:

- `RouteMustHaveParents` checks `observedGeneration` on the status it just
  read, so stale route status can fail conformance.
- A cross-namespace `certificateRef` to a missing Secret is expected to
  report `RefNotPermitted`.
- Conformance report `Implementation.URL` must be a well-formed HTTP(S) URL.
- A manifest missing from all configured filesystems produces an error.
