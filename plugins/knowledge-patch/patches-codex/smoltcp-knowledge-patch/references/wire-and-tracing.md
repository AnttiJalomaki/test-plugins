# Wire APIs and tracing

## Custom Tracer packet handling (0.13.0)

The public `Tracer` API changed to support custom packet inspection and printing.

## Generic IP packet parsing (0.13.0)

`IpRepr` now supports parsing both IPv4 and IPv6 packets through the same
representation.

## Const CIDR initialization (0.13.0)

`Cidr` values can now be initialized in const contexts.

## Wire endpoint conversion (0.13.0)

A wire `Endpoint` can now be converted into a `core::net::SocketAddr`.

```rust
let addr: core::net::SocketAddr = endpoint.into();
```
