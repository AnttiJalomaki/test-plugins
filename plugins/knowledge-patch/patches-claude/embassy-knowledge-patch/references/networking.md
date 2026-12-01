# Network stack and socket integration

Version numbers below refer to `embassy-net` unless another crate or dependency is named explicitly.

## Stack handles, configuration, and traits

### Network stack handle and runner

In `embassy-net` 0.5, `Stack` and `DnsSocket` lose their driver type parameter. `Stack` is `Copy` and can be passed by value, so sharing it across tasks requires only one `StaticCell`. Drive the network loop with `Runner::run()`.

### Standard IP address types

`embassy-net` 0.5 switches from smoltcp's custom IP address types to `core::net` types. Update conversions and function signatures that pass addresses across the stack boundary.

### Network configuration on host targets

`embassy-net` 0.6 removes its `std` Cargo feature. Its `Config` constructors also become `const`, so a network configuration can be built in a constant initializer.

### Networking trait compatibility

`embassy-net` 0.8.0 moves to `embedded-io` 0.7 and `embedded-nal` 0.9. Use the matching trait versions in integrations with its socket and client implementations.

## UDP and in-place packet I/O

### UDP packet metadata and in-place I/O

In `embassy-net` 0.5, UDP sends take and receives return `UdpMetadata`, which includes the remote endpoint. Use `recv_from_with` and `send_to_with` to read or fill the queued packet buffer directly.

### Oversized UDP sends

Since `embassy-net` 0.7, a UDP send that exceeds the socket's buffer capacity fails instead of waiting indefinitely for capacity it can never acquire.

### Variable-length UDP and ICMP sends

In `embassy-net` 0.9.0, the `UdpSocket::send_to_with` and `IcmpSocket::send_to_with` callbacks report the number of bytes written. Pass an upper bound as `max_size` and return the actual payload length from the callback.

## Raw sockets, DNS, TCP, and ping

### Raw socket constructor

`embassy-net` adds raw sockets in 0.5. Starting in 0.9.0, omit the driver type argument from `RawSocket::new`.

### Multicast DNS feature

Enable the `mdns` Cargo feature for multicast DNS support in `embassy-net` 0.5 and later.

### DHCP DNS server limit

Since `embassy-net` 0.5, a DHCP reply that supplies more DNS servers than the configured maximum is accepted with a truncated server list.

### TCP client timeouts and flush

`embassy-net` 0.5 supports setting a TCP timeout through its `embedded-nal` client. Calling `flush()` after closing the socket can wait for the FIN acknowledgment, and closing with pending data no longer causes `flush()` to hang indefinitely.

### ICMP sockets and ping

`embassy-net` 0.7 adds ICMP sockets and a ping utility with a configurable `rate_limit`.
