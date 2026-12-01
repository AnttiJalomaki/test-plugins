# Linux startup and routing

## Startup ordering through `wg-quick.target`

Enabling a `wg-quick@.service` instance links it into `wg-quick.target` and
orders its startup before the target. Use `Wants=` and `After=` in a dependent
unit to pull in the target and wait for the linked instances' start jobs to
finish. (1.0.20260223)

```ini
[Unit]
Wants=wg-quick.target
After=wg-quick.target
```

## Interface names that match `ip link` keywords

On Linux, `wg-quick up` supplies the interface name through `ip link add dev`,
so names that match `ip link` keywords can be used in `wg-quick`
configurations. (1.0.20250521)

## Automatic MTU on Linux

When `wg-quick` selects an MTU automatically, it bases the tunnel MTU on the
smallest MTU it finds. This lets a lower-MTU path determine the tunnel setting
when paths differ. (1.0.20260223)

## Conditional IPv4 `src_valid_mark` writes

During IPv4 default-route setup, Linux `wg-quick` writes
`net.ipv4.conf.all.src_valid_mark=1` only if the current value differs. This
step can succeed in a network namespace that blocks sysctl writes when the
setting is already `1` there. (1.0.20260223)

## DHCP with an `iptables` kill switch

DHCP clients using `PF_PACKET` sockets can still send traffic when the
`wg-quick` example kill switch is active because those sockets bypass
Netfilter and its `OUTPUT` rules.
