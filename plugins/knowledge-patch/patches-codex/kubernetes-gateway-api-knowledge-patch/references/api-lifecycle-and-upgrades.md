# API Lifecycle and Upgrades

## CRD upgrade admission

### Safe-upgrade admission policy

(1.5.0)

The `safe-upgrades.gateway.networking.k8s.io` ValidatingAdmissionPolicy blocks switching installed Standard CRDs to Experimental CRDs and downgrading to a release before 1.5. Delete the policy before deliberately performing either operation.

```sh
kubectl delete validatingadmissionpolicy safe-upgrades.gateway.networking.k8s.io
```

### Safe-upgrade admission checks

(1.6.0)

The safe-upgrade admission policy now also blocks installation of monthly releases and older releases. Upgrades of already installed Experimental CRDs are allowed.

## Standard kinds and API versions

### `TLSRoute` reaches Standard

(1.5.0)

Use `apiVersion: gateway.networking.k8s.io/v1` for `TLSRoute` and run Kubernetes 1.31 or later for its CEL validation. The 1.5 Experimental bundle drops `v1alpha2`, and `v1alpha3` is deprecated.

### `TCPRoute` and `UDPRoute` reach GA

(1.6.0)

Use `apiVersion: gateway.networking.k8s.io/v1` for both kinds. The `v1alpha2` versions are deprecated and will be removed in a future release.

### `ReferenceGrant` moves to `v1`

(1.5.0)

Update `ReferenceGrant` manifests to `apiVersion: gateway.networking.k8s.io/v1`.

### `ReferenceGrant.spec` is required

(1.6.0)

Include `spec` when generating a `ReferenceGrant` because admission now rejects manifests that omit it.

### Experimental resource names and API group

(1.3.0)

`XListenerSet` and `XBackendTrafficPolicy` use the `gateway.networking.x-k8s.io` API group and can coexist with Standard resources. Moving to future Standard kinds requires recreating the objects with the Standard kind and API group.

### `ListenerSet` reaches Standard

(1.5.0)

Migrate `XListenerSet` objects to the Standard `ListenerSet` kind in the `gateway.networking.k8s.io` API group. The 1.5 Experimental bundle drops `XListenerSet`.

### Resource names

(1.6.0)

Use RFC 1035-compliant names for Gateway API resources.

## Session persistence migrations and validation

### `BackendLBPolicy` replacement

(1.3.0)

Move backend session persistence configuration from `BackendLBPolicy` to `XBackendTrafficPolicy`.

### Session persistence cookie validation

(1.5.0)

Session persistence permits `cookieConfig` only when `type` is `Cookie`.

### Session persistence idle timeout removed

(1.6.0)

Remove `idleTimeout` from manifests that use the experimental session persistence API.

### Experimental backend session persistence

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Move route-inline or `BackendTrafficPolicy` session persistence to an `XBackend` of type `EndpointSelector`. Rename `cookieConfig` to `cookie` and move `sessionName` to `cookie.name` (optional, Extended) or `header.name` (required for header persistence, Core). Cookies now default to `Path=/`. Set `cookie.path` (Extended) to retain a route-specific path.

```yaml
type: Cookie
cookie:
  name: orders-session
  path: /orders
```

## Typed clients, Go APIs, and schemas

### CORS typed client migration

(1.4.0)

Update typed clients that construct experimental CORS filters using the `TrueField` enum. The API now uses a boolean for `allowCredentials`.

### `ListenerStatus.supportedKinds` serialization

(1.5.0)

The Go API now serializes an explicitly empty `supportedKinds` slice as `[]`. A nil slice is omitted.

### Go consumer changes and OpenAPI schemas

(2026-10-kubernetes-sigs-gateway-api-release-notes)

The main and conformance Go modules declare `go 1.27.0` and use Kubernetes v0.37 dependencies. `ForwardBodyConfig.MaxSize` is now `int32`, previously `uint16`. Check references to the renamed ancestor-reference field in generated `BackendAncestorStatus` Go types when updating callers. Release artifacts now include OpenAPI v2 schemas.
