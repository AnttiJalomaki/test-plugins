# Subscriptions and Streaming Transport

## Subscription deduplication and lifetime

### Header exclusions for subscription deduplication

*Apollo Router; source batch: 2.3.0.*

Use `subscription.deduplication.ignored_headers` to exclude headers that can vary without changing the subscription's event data. Subscription deduplication defaults to enabled.

```yaml
subscription:
  enabled: true
  deduplication:
    ignored_headers:
      - x-transaction-id
```

### Shared WebSocket subscription lifetime

*Apollo Router; source batch: 2.5.0.*

In WebSocket passthrough mode, a deduplicated subgraph subscription stays open until the last client using it disconnects.

### Subscription reconnects after hot reload

*Apollo Router; source batch: 2.5.0.*

Once a reloaded schema or configuration is active, the Router closes existing subscriptions with `SUBSCRIPTION_SCHEMA_RELOAD` or `SUBSCRIPTION_CONFIG_RELOAD`, respectively. Clients can reconnect after either error to use the active schema and configuration.

### Self-hosted subscription requirements

*Apollo Router; source batch: 2.11.0.*

Self-hosted subscriptions are available on every GraphOS plan when the Router connects to GraphOS with an API key and a graph ref.

### Subscription deduplication can ignore JWT claims

*Apollo Router; source batch: 2.15.0.*

Set `ignore_auth_context: true` only for subgraphs whose subscription events are independent of JWT claims, so clients with different claims can share an upstream subscription. The option defaults to `false` and can be set globally under `all` and overridden under `subgraphs`.

```yaml
subscription:
  deduplication:
    all:
      enabled: true
    subgraphs:
      stocks:
        ignore_auth_context: true
```

### Maximum subscription lifetime

*Apollo Router; source batch: 2.15.0.*

Set `subscription.max_lifetime` to close subscriptions after a fixed duration with terminal error code `SUBSCRIPTION_MAX_LIFETIME_EXCEEDED`. Omit it for an unlimited lifetime.

```yaml
subscription:
  enabled: true
  max_lifetime: 10m
  mode:
    callback:
      public_url: "https://router.example.com/subscription/callback"
```

## WebSocket handshakes, headers, and errors

### WebSocket subscription handshake payloads

*Apollo Router; source batch: 2.4.0.*

The Router now returns valid GraphQL payloads during WebSocket subscription handshakes, including `data` where required.

### WebSocket connection errors without an ID

*Apollo Router; source batch: 2.7.0.*

A subgraph WebSocket `connection_error` message with a `payload` can omit `id`. The Router now forwards the underlying connection error to the subscribing client.

### WebSocket trace propagation

*Apollo Router; source batch: 2.11.0.*

The Router injects trace propagation headers into the initial HTTP upgrade request for subgraph WebSocket connections. Propagation is limited to the handshake.

### UTF-8 WebSocket header values

*Apollo Router; source batch: 2.14.0.*

WebSocket connections now accept UTF-8 header values containing non-ASCII characters.

## Multipart subscriptions and deferred responses

### Deferred fetches with renamed query roots

*Apollo Router; source batch: 2.4.0.*

Subgraph fetches for `@defer` now work when the subgraph uses a custom name for its root query type.

### Multipart subscription errors

*Apollo Router; source batch: 2.6.0.*

Multipart HTTP subscriptions now preserve the distinction between GraphQL errors and fatal transport errors. A GraphQL error followed immediately by the end of the subgraph subscription is serialized as a GraphQL error.

### Content length on GraphQL responses

*Apollo Router; source batch: 2.9.0.*

GraphQL responses with a known body size now include `Content-Length`.

### Multipart subscriptions through API Gateway

*Apollo Router; source batch: 2.13.0.*

Set the REST API integration's response transfer mode to streaming to serve HTTP multipart subscriptions through API Gateway.

## Multipart uploads and request compression

### Multipart uploads with Rhai

*Apollo Router; source batch: 2.4.0.*

The Router now preserves the request's `Content-Type` during multipart upload processing when a Rhai script runs.

### Subgraph compression headers in the debugger

*Apollo Router; source batch: 2.11.0.*

The Router automatically sends `accept-encoding` for `gzip`, `br`, and `deflate` on subgraph requests and sets `content-encoding` when request compression is configured under `traffic_shaping`. It adds both headers after the Connectors Debugger captures the request.

### Multipart operation-body timeout

*Apollo Router; source batch: 2.15.0.*

Set `operation_body_timeout` to cap the time spent reading the `operations` field of a multipart upload, returning HTTP 504 with code `GATEWAY_TIMEOUT` on expiry. Leave it unset to use the overall Router timeout for this read.

```yaml
preview_file_uploads:
  enabled: true
  protocols:
    multipart:
      enabled: true
      limits:
        operation_body_timeout: 5s
```
