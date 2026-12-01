# Routes, Filters, and Attachment

## Route shape, names, and limits

### Nonempty `HTTPRoute` rules

(1.5.0)

`HTTPRoute.spec.rules` must contain at least one entry.

### Named `HTTPRoute` rules and matches

(1.4.0)

The Standard channel now accepts `name` on both rules and individual matches.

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

### Unique route rule names

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Standard admission now requires names to be unique within `spec.rules` on each `HTTPRoute` and `GRPCRoute`.

### `GRPCRoute.spec` is required

(1.4.0)

Admission now rejects a `GRPCRoute` that omits `spec`. Include it when generating route manifests.

### `GRPCRoute` match limit

(1.3.0)

Each `GRPCRoute` rule now supports up to 64 entries in `matches`, up from 8.

### `TLSRoute` v1alpha3 validation

(1.4.0)

Set `spec.hostnames` when migrating a route to `v1alpha3`, and keep `spec.rules` to one entry.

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

### `TLSRoute` hostname and rule limits

(1.6.0)

A `TLSRoute` can now contain up to 4,096 entries each in `spec.hostnames` and `spec.rules`. Before deploying manifests near those limits in production, validate representative manifests against your API server, etcd, and Gateway controller.

## Attachment and hostname precedence

### Experimental default Gateways

(1.4.0)

A default Gateway can attach eligible routes that omit an explicit reference to that Gateway.

### Default namespace for `ListenerSet` routes

(1.6.0)

A listener in a `ListenerSet` allows routes from the `ListenerSet`’s own namespace by default.

### `HTTPRoute` and `GRPCRoute` on the same hostname

(1.6.0)

Controllers can now allow both kinds of route on the same hostname or reject the combination. Check controller behavior before sharing a hostname between them.

### Hostname precedence for overlapping routes

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Controllers that advertise `GatewayRouteHostnameIntersectionPrecedence` rank overlapping `HTTPRoute`, `GRPCRoute`, and `TLSRoute` objects by their original route hostname specificity when resolving precedence.

## HTTP retries and conformance features

### `HTTPRoute` retry validation

(1.6.0)

List each status code only once in `retry.codes`. In Gateway API 1.6.0, an explicit `retry.attempts` had to be at least `1`. [Gateway API 1.6 changelog](https://github.com/kubernetes-sigs/gateway-api/blob/v1.6.1/CHANGELOG/1.6-CHANGELOG.md)

```yaml
retry:
  codes: [502, 503]
  attempts: 2
```

### `HTTPRoute` retries reach Standard

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Gateway API 1.7.0 promoted `retry.codes`, `retry.attempts`, and `retry.backoff` to Standard, set the default number of attempts to `1`, and lowered the minimum to `0`. Set `0` to disable retries for the rule. [Gateway API 1.7.0 release notes](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.7.0)

```yaml
retry:
  attempts: 0
```

`backoff` sets the base interval for an implementation-specific backoff strategy, including jitter. For conformance, use `HTTPRouteRetryCodes` and `HTTPRouteRetryConnectionError` in place of the removed `HTTPRouteRetry` and `HTTPRouteRetryBackendTimeout` features. Retry connection errors only when the request can safely be retried.

## CORS filters and validation

### Experimental `HTTPRoute` CORS filter

(1.3.0)

Controllers that support the `CORS` rule filter accept a boolean in `cors.allowCredentials`. When `cors.allowMethods` contains `"*"`, it must be the only entry.

```yaml
allowCredentials: false
allowMethods: ["*"]
```

### `HTTPRoute` CORS reaches Standard

(1.5.0)

The `CORS` filter is now available in the Standard channel. CEL validation rejects unsupported values in the host portion of allowed origins.

### One CORS filter per rule

(1.6.0)

`HTTPRoute` validation rejects multiple `CORS` entries in the same rule’s `filters` list. Combine the settings in a single filter.

## Mirroring, redirects, and external authorization

### Percentage-based request mirroring

(1.3.0)

Percentage-based mirroring for `HTTPRoute` and `GRPCRoute` is now in the Standard channel as an Extended feature. With the Experimental CRDs installed, check `GatewayClass.status.supportedFeatures` for `HTTPRouteRequestPercentageMirror`.

### Extended HTTP redirect status codes

(2026-09-kubernetes-sigs-gateway-api-release-notes)

`HTTPRequestRedirectFilter.statusCode` values `303`, `307`, and `308` are Extended conformance. Check controller support before using these values in an `HTTPRoute` redirect.

### Experimental HTTP external authorization

(1.4.0)

`HTTPRoute` can delegate request authorization to an external service. The experimental configuration covers gRPC authorization services as well.

## Experimental backend selection, ports, and protocols

### Experimental `XBackend` endpoint selection

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Use the `EndpointSelector` backend type to route to in-cluster Pods selected by label. The API validates the label keys in `endpointSelector.matchLabels`.

```yaml
endpointSelector:
  matchLabels:
    app: orders
```

### Experimental `XBackend` ports and protocols

(2026-10-kubernetes-sigs-gateway-api-release-notes)

Rename `spec.port.port` to `spec.port.number`, remove `spec.port.name`, and omit `backendRef.port` on references to an `XBackend`. Use `WSS` for WebSockets over TLS. Protocol validation requires TLS for `HTTP2` and requires it to be disabled for `H2C`.
