# Interface and IP behavior

## IPv6 SLAAC (0.13.0)

Enable the `slaac` Cargo feature to use IPv6 Stateless Address Autoconfiguration.
Use `slaac_updated_at` to check when the SLAAC addresses were last updated.

## Disable the routing table (0.13.0)

Enable `iface_max_route_count-0` to disable the routing table entirely.

## Queued socket output during polling (0.13.0)

A single `Interface::poll` can drain queued socket output that previously had
to wait for another poll.

## Local-address checks with AnyIP (0.13.0)

Local-address checks now honor the interface's `any_ip` setting.

## IPv6 packets requiring fragmentation (0.13.0)

smoltcp now logs and drops IPv6 packets that require fragmentation.
