# Java Channel and Configuration APIs

## Platform and build compatibility

### Android API level 24 minimum

_(2026-09-grpc-grpc-java-release-notes)_

gRPC-Java 1.84.0 requires Android API level 24 (Android 7.0 Nougat) or later.

### Context Supplier overload and JDK baseline

_(2026-09-grpc-grpc-java-release-notes)_

gRPC-Java's `Context` now targets JDK 8 and adds an overload that accepts a `Supplier`.

### Protobuf Edition 2026 support

_(2026-09-grpc-grpc-java-release-notes)_

The gRPC-Java compiler plugin supports `EDITION_2026` when built against Protobuf 7.35.0 (v35.0) or later.

### Bazel protoc toolchain selection

_(2026-10-grpc-grpc-java-release-notes)_

In gRPC-Java 1.85.0, `java_grpc_library` and `java_lite_grpc_library` use the same `protoc` binary and options as `java_proto_library`, as selected through Protobuf's `proto_lang_toolchain`.

### Bazel builds with JDK 25

_(2026-11-grpc-grpc-java-release-notes)_

The gRPC-Java Bazel `WORKSPACE` supports JDK 25 builds with `rules_java` 9.1.0.

## Channel construction and name resolution

### RFC 3986 parsing by default

_(java-1.83.0)_

gRPC-Java now enables RFC 3986 URI parsing by default.

### Per-channel name resolver registries

_(java-1.83.0)_

The new gRPC-Java `Grpc.newChannelBuilder` overload accepts a `NameResolverRegistry`. Supply a registry at channel creation to control name resolution independently of the global registry.

### xDS control-plane connection sharing reverted

_(java-1.83.0)_

gRPC-Java reverted the control-plane connection sharing that 1.81.0 introduced across xDS channels. With many targets, a shared connection could hit `MAX_CONCURRENT_STREAMS`, blocking resource loading for new targets and leaving their channels waiting for name resolution.

### Initial name resolution deadline diagnostics

_(java-1.83.0)_

When an RPC deadline expires before initial name resolution completes, gRPC-Java includes `name_resolver` in the `DEADLINE_EXCEEDED` description.

### Child channel configuration and chaining

_(java-1.83.0)_

Use gRPC-Java's `ChildChannelConfigurer` to customize child channels created dynamically by load balancers, for example by adding interceptors or changing credentials.

_(2026-09-grpc-grpc-java-release-notes)_

Repeated `childChannelConfigurator()` calls on gRPC-Java's `ManagedChannelImplBuilder` or `XdsServerBuilder` register multiple configurators. The builder preserves and runs them all when it creates child channels.

### xDS server addresses and LDS resource names

_(2026-09-grpc-grpc-java-release-notes)_

gRPC-Java's `XdsServerBuilder` supports creation with `SocketAddress` values and accepts custom Listener Discovery Service (LDS) resource name resolvers.

### Pick First Leaf by default

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java now uses Pick First Leaf for `pick_first`. It implements the pick-first improvements in gRFC A62 and the dual-stack Happy Eyeballs behavior in gRFC A61.

## Service configuration and server call events

### Numeric values in the default service config

_(java-1.83.0)_

gRPC-Java's `defaultServiceConfig()` accepts Java `Number` values and normalizes them to `Double`. You can pass values that JSON parsers return as `Integer`, such as a retry policy's `maxAttempts` of `4`.

### Retry throttling validation

_(2026-11-grpc-grpc-java-release-notes)_

gRPC-Java reports a configuration error if `retryThrottling` omits `maxTokens` or `tokenRatio`.

```json
{
  "retryThrottling": {
    "maxTokens": 10,
    "tokenRatio": 0.1
  }
}
```

### Custom server call events

_(2026-10-grpc-grpc-java-release-notes)_

In gRPC-Java 1.85.0, call `ServerCall.triggerEvent` to deliver a custom event to the server call listener's `onEvent` callback.
