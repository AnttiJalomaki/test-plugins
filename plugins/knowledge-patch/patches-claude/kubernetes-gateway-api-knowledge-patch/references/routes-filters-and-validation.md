# Routes, Filters, and Validation

## Satisfy resource and rule admission requirements

Use RFC 1035-compliant names for Gateway API resources (1.6.0).

Admission rejects a `GRPCRoute` that omits `spec`; include it when generating
route manifests (1.4.0). Include `spec` when generating a `ReferenceGrant`,
because admission rejects manifests that omit it (1.6.0).

`HTTPRoute.spec.rules` must contain at least one entry (1.5.0).

### Named HTTP rules and matches

The Standard channel accepts `name` on both `HTTPRoute` rules and individual
matches (1.4.0):

```yaml
spec:
  rules:
    - name: orders
      matches:
        - name: orders-path
          path:
            type: PathPrefix
            value: /orders
      backendRefs:
        - name: orders
          port: 8080
```

Standard admission requires names to be unique within `spec.rules` on each
`HTTPRoute` and `GRPCRoute`
(`2026-10-kubernetes-sigs-gateway-api-release-notes`).

### gRPC match limit

Each `GRPCRoute` rule supports up to 64 entries in `matches`, up from 8
(1.3.0).

## Migrate and size TLS routes

### Earlier v1alpha3 validation

When migrating a `TLSRoute` to `v1alpha3`, set `spec.hostnames` and keep
`spec.rules` to one entry (1.4.0):

```yaml
apiVersion: gateway.networking.k8s.io/v1alpha3
kind: TLSRoute
metadata:
  name: app-tls
spec:
  parentRefs:
    - name: edge
      sectionName: tls
  hostnames: [app.example.com]
  rules:
    - backendRefs:
        - name: app
          port: 443
```

For the Standard API and deprecated versions, see
[API lifecycle](api-lifecycle-and-upgrades.md).

### Expanded hostname and rule limits

A `TLSRoute` can contain up to 4,096 entries each in `spec.hostnames` and
`spec.rules` (1.6.0). Before deploying manifests near those limits in
production, validate representative manifests against your API server,
etcd, and Gateway controller.

## Configure HTTP retries

### Standard retry behavior

`retry.codes`, `retry.attempts`, and `retry.backoff` are in the Standard
channel in Gateway API 1.7.0. Attempts default to `1`, and `0` disables
retries for the rule. [Gateway API 1.7.0 release notes](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0)

```yaml
retry:
  attempts: 0
```

`backoff` sets the base interval for an implementation-specific backoff
strategy, including jitter. Retry connection errors only when the request
can safely be retried.

### Validation and earlier minimum-attempt requirement

Within an `HTTPRoute` rule, list each status code only once in `retry.codes`
(1.6.0):

```yaml
retry:
  codes: [502, 503]
  attempts: 2
```

Gateway API 1.6.0 required at least `1` when `retry.attempts` was set.
Version 1.7.0 lowered the minimum to `0` and set the default to `1`.
[Gateway API 1.6 changelog](https://github.com/kubernetes-sigs/gateway-api/blob/v1.6.1/CHANGELOG/1.6-CHANGELOG.md) · [Gateway API 1.7.0 release notes](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0)

For conformance, use `HTTPRouteRetryCodes` and
`HTTPRouteRetryConnectionError` in place of the removed `HTTPRouteRetry`
and `HTTPRouteRetryBackendTimeout` features
(`2026-10-kubernetes-sigs-gateway-api-release-notes`).

## Configure CORS and migrate typed clients

Controllers supporting the experimental `CORS` rule filter accept a boolean
in `cors.allowCredentials`. When `cors.allowMethods` contains `"*"`, it must
be the only entry (1.3.0):

```yaml
allowCredentials: false
allowMethods: ["*"]
```

Update typed clients constructing experimental CORS filters with the
`TrueField` enum: the API uses a boolean for `allowCredentials` (1.4.0).

`CORS` reaches the Standard channel in 1.5.0. CEL validation rejects
unsupported values in the host portion of allowed origins.

`HTTPRoute` validation rejects multiple `CORS` entries in one rule's
`filters` list. Combine the settings in a single filter (1.6.0).

## Mirror a percentage of requests

Percentage-based mirroring for `HTTPRoute` and `GRPCRoute` is in the Standard
channel as an Extended feature (1.3.0). With Experimental CRDs installed,
check `GatewayClass.status.supportedFeatures` for
`HTTPRouteRequestPercentageMirror`.

## Use Extended redirect status codes

`HTTPRequestRedirectFilter.statusCode` values `303`, `307`, and `308` are
Extended conformance. Check controller support before using these values
in an `HTTPRoute` redirect
(`2026-09-kubernetes-sigs-gateway-api-release-notes`).

## Check route attachment and hostname precedence

See [Gateways, listeners, and status](gateways-listeners-and-status.md) for
TLS listener restrictions on `TCPRoute`, default `ListenerSet` route
namespaces, accepted-route counts, coexistence of `HTTPRoute` and
`GRPCRoute` on a hostname, and original route hostname specificity under
`GatewayRouteHostnameIntersectionPrecedence`.
