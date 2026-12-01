# Policies, Status, and Conformance

## Traffic policies, mesh configuration, and tracing

### Experimental `XBackendTrafficPolicy` retry budgets

(1.3.0)

A retry budget limits retries across all endpoints of a destination Service. Use `budget.percent` to cap retries relative to active requests and `budget.interval` to set the window for counting requests.

```yaml
budget:
  percent: 20
  interval: 10s
```

### Experimental `Mesh` resource

(1.4.0)

Use `Mesh` for mesh-wide configuration and read its status to discover which features the mesh implementation supports.

### Experimental Gateway tracing

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Use `XTelemetryPolicy` to configure distributed tracing for Gateways. The Standardized Attribute Dictionary (GEP-5253) defines shared traffic attributes based on OpenTelemetry semantic conventions for use by this policy.

## Capabilities and resource status

### `GatewayClass` supported features reach Standard

(1.4.0)

Controllers can now advertise implementation capabilities through `GatewayClass.status.supportedFeatures` in the Standard channel.

### `BackendTLSPolicy` reference status

(1.4.0)

Check the policy's new `ResolvedRefs` condition to see whether it could resolve its references.

### Gateway attachment counts

(1.5.0)

`Gateway.status.attachedListenerSets` counts `ListenerSet` objects that successfully attached to the Gateway. A Gateway listener’s `attachedRoutes` count includes only accepted routes.

### `ListenerSet` programming status

(1.5.0)

A `ListenerSet` can report `ListenersNotValid` as the reason for its `Programmed` condition.

### Listener conflict status

(1.6.0)

A listener without a conflict can omit the `Conflicted` condition. When reading listener status, accept an absent condition as well as an explicit `Conflicted=False`.

## Conformance feature selection

### Conformance feature inference

(1.4.0)

The conformance suite can infer supported features from `GatewayClass` status, where it ignores mesh features. A new flag runs the mesh suite and infers supported features from `Mesh.status`.

### TCP and UDP conformance

(1.6.0)

Use the `GATEWAY-UDP` profile to run UDP conformance tests. The suite adds the `SupportTCPRoute` feature and enables the TCP/UDP echo server in `echo-basic` through `UDP_ECHO_SERVER`.

### Conformance feature selection

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Remove `HTTPRouteBackendRequestRedirect` from feature selections. The suite adds `GRPCRouteRequestHeaderModifier` and provisional coverage of `HTTPRouteBackendURLRewrite` for `URLRewrite` at the `HTTPBackendRef` level. From v1.6.3, stable `TCPRoute` and `UDPRoute` tests run without the provisional flag.

## Conformance clients and execution

### Custom gRPC conformance clients

(1.6.0)

`GRPCRouteWeight` uses a custom client supplied through `Options.GRPCClient` for its sampling requests. The request helper leaves injected clients open so callers can reuse and close them.

### Conformance client configuration

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Set `ConformanceOptions.WebSocketDialer` to inject a dialer. The suite uses `websocket.Dial` by default. The gRPC `DefaultClient` now supports concurrent `SendRPC` calls and can be reused after `Close`.

### Conformance polling interval

(1.5.0)

The conformance suite polls more frequently by default. Use `DefaultPollInterval` to override the interval.

### Suite-level conformance test parallelism

(2026-09-kubernetes-sigs-gateway-api-release-notes)

The conformance suite can disable parallel test execution for an entire run.

### Conformance status and harness validation

(2026-10-kubernetes-sigs-gateway-api-release-notes)

`RouteMustHaveParents` now checks `observedGeneration` on the status it just read, so stale route status can fail conformance. A cross-namespace `certificateRef` to a missing Secret is expected to report `RefNotPermitted`. Conformance report `Implementation.URL` must now be a well-formed HTTP(S) URL, and a manifest missing from all configured filesystems produces an error.
