# Build configuration

## Rust toolchain (0.13.0)

smoltcp now requires Rust 1.91 or later and uses Rust Edition 2024.

## heapless dependency (0.13.0)

smoltcp now uses `heapless` v0.9.

## Ethernet feature for TunTapInterface (0.13.0)

`TunTapInterface` no longer enables `medium-ethernet` automatically.
Enable `medium-ethernet` explicitly if using the interface with Ethernet.

## IPv6 multicast without Ethernet (0.13.0)

IPv6 and multicast support can now be built with Ethernet disabled.

## DNS without UDP sockets (0.13.0)

`socket-dns` can now be enabled with `socket-udp` disabled.
