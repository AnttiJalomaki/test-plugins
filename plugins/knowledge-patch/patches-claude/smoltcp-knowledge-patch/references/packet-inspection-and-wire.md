# Packet inspection and wire APIs

## Custom packet inspection and printing

The public `Tracer` API changed to support custom packet inspection
and printing (since 0.13.0).

## Generic IP packet parsing

`IpRepr` supports parsing both IPv4 and IPv6 packets through the same
representation (since 0.13.0).

## Const CIDR initialization

`Cidr` values can be initialized in const contexts (since 0.13.0).

## Wire endpoint conversion

A wire `Endpoint` can be converted into a `core::net::SocketAddr`
(since 0.13.0).

```rust
let addr: core::net::SocketAddr = endpoint.into();
```
