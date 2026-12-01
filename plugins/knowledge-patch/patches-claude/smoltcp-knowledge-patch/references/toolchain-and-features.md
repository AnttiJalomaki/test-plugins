# Toolchain and feature configuration

## Rust and dependency requirements

Since 0.13.0, smoltcp requires Rust 1.91 or later and uses Rust Edition 2024.
It also uses `heapless` v0.9.

## Ethernet with `TunTapInterface`

Since 0.13.0, `TunTapInterface` no longer enables `medium-ethernet`
automatically. Enable `medium-ethernet` explicitly if using the interface
with Ethernet.

## Disable the routing table

Enable `iface_max_route_count-0` to disable the routing table entirely
(since 0.13.0).

## IPv6 and multicast without Ethernet

IPv6 and multicast support can be built with Ethernet disabled
(since 0.13.0).

## DNS without UDP sockets

`socket-dns` can be enabled with `socket-udp` disabled (since 0.13.0).
