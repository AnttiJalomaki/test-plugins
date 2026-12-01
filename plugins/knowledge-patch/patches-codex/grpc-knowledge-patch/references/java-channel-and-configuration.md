# Java Channel and Configuration APIs

## Channel creation and name resolution

### RFC 3986 parsing by default

Attribution: `java-1.83.0`.

gRPC-Java now enables RFC 3986 URI parsing by default.

### Per-channel name resolver registries

Attribution: `java-1.83.0`.

The new gRPC-Java `Grpc.newChannelBuilder` overload accepts a `NameResolverRegistry`. Supply a registry at channel creation to control name resolution independently of the global registry.

### xDS control-plane connection sharing reverted

Attribution: `java-1.83.0`.

gRPC-Java reverted the control-plane connection sharing that 1.81.0 introduced across xDS channels. With many targets, a shared connection could hit `MAX_CONCURRENT_STREAMS`, blocking resource loading for new targets and leaving their channels waiting for name resolution.

### Initial name resolution deadline diagnostics

Attribution: `java-1.83.0`.

When an RPC deadline expires before initial name resolution completes, gRPC-Java includes `name_resolver` in the `DEADLINE_EXCEEDED` description.

## Child channels and server builders

### Child channel configuration and chaining

Attribution: `java-1.83.0`.

Use gRPC-Java's `ChildChannelConfigurer` to customize child channels created dynamically by load balancers, for example by adding interceptors or changing credentials.

Attribution: `2026-09-grpc-grpc-java-release-notes`.

Repeated `childChannelConfigurator()` calls on gRPC-Java's `ManagedChannelImplBuilder` or `XdsServerBuilder` register multiple configurators. The builder preserves and runs them all when it creates child channels.

### xDS server addresses and LDS resource names

Attribution: `2026-09-grpc-grpc-java-release-notes`.

gRPC-Java's `XdsServerBuilder` supports creation with `SocketAddress` values and accepts custom Listener Discovery Service (LDS) resource name resolvers.

## Service configuration

### Numeric values in the default service config

Attribution: `java-1.83.0`.

gRPC-Java's `defaultServiceConfig()` accepts Java `Number` values and normalizes them to `Double`. You can pass values that JSON parsers return as `Integer`, such as a retry policy's `maxAttempts` of `4`.

### Retry throttling validation

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java reports a configuration error if `retryThrottling` omits `maxTokens` or `tokenRatio`.

```json
{
  "retryThrottling": {
    "maxTokens": 10,
    "tokenRatio": 0.1
  }
}
```

## Context and server call APIs

### Context Supplier overload and JDK baseline

Attribution: `2026-09-grpc-grpc-java-release-notes`.

gRPC-Java's `Context` now targets JDK 8 and adds an overload that accepts a `Supplier`.

### Custom server call events

Attribution: `2026-10-grpc-grpc-java-release-notes`.

In gRPC-Java 1.85.0, call `ServerCall.triggerEvent` to deliver a custom event to the server call listener's `onEvent` callback.

### Delayed request deserialization

Attribution: `2026-11-grpc-grpc-java-release-notes`.

For unary and server-streaming RPCs, the gRPC-Java server waits for the client to half-close before deserializing the request. If cancellation comes first, the server discards the buffered request bytes without deserializing them.

## Credentials and Binder policies

### Call credentials security level

Attribution: `2026-11-grpc-grpc-java-release-notes`.

gRPC-Java adds `CallCredentials.allowedSecurityLevel()` for querying the transport security level allowed by call credentials.

### Asynchronous Binder security policies

Attribution: `2026-09-grpc-grpc-java-release-notes`.

gRPC-Java Binder servers can now load their `SecurityPolicy` asynchronously.

### Context-based Binder permission policies

Attribution: `2026-10-grpc-grpc-java-release-notes`.

gRPC-Java 1.85.0 adds a `SecurityPolicies.hasPermissions` overload that takes an Android `Context`. The overload that takes a `PackageManager` is deprecated.

### Binder stream lifecycle callbacks

Attribution: `2026-11-grpc-grpc-java-release-notes`.

The gRPC-Java Binder transport delivers `closed()` to streams started after shutdown and suppresses `onReady()` notifications for closed inbound streams.
