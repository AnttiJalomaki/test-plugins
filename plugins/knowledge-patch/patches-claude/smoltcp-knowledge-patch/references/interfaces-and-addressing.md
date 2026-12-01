# Interfaces and addressing

## IPv6 Stateless Address Autoconfiguration

Enable the `slaac` Cargo feature to use IPv6 Stateless Address
Autoconfiguration (since 0.13.0). Use `slaac_updated_at` to check when
the SLAAC addresses were last updated.

## Queued output during polling

Since 0.13.0, a single `Interface::poll` can drain queued socket output
that previously had to wait for another poll.

## Local-address checks with AnyIP

Local-address checks honor the interface's `any_ip` setting (since 0.13.0).

## IPv6 packets requiring fragmentation

smoltcp logs and drops IPv6 packets that require fragmentation
(since 0.13.0).

## Removing a TCP socket's local address

Since 0.13.0, a TCP socket closes when its local IP address is no longer
assigned to the interface. Removing an interface address can therefore
close existing connections.
