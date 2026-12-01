# `wg-quick` configuration and Linux networking

## Configuration search paths

When given an interface name, `wg-quick` checks `/etc/wireguard/INTERFACE.conf`
first, then any distribution-specific search paths (1.0.20260223-guide).
For example, `wg-quick up wg0` checks `/etc/wireguard/wg0.conf` before any
distribution-provided locations.

## Interface names

`wg-quick` accepts interface names matching `[a-zA-Z0-9_=+.-]{1,15}`, so a
configuration file named `vpn+lab.conf` is valid for the interface `vpn+lab`.

On Linux, `wg-quick up` supplies the interface name through `ip link add dev`
(1.0.20250521), so names matching `ip link` keywords can be used in
`wg-quick` configurations.

## Private keys loaded by `PreUp`

During `wg-quick up`, the tool applies the file with `wg addconf` after running
`PreUp` (1.0.20260223). A private key loaded by the hook stays in place when
the file omits `PrivateKey`.

```ini
[Interface]
PreUp = wg set %i private-key /etc/wireguard/%i.key
```

## Hash characters in lifecycle hooks

The shell interprets `#` in `PreUp`, `PostUp`, `PreDown`, and `PostDown`
(1.0.20260223). Quoted or escaped hashes reach the command as literal
characters, and shell comments still work.

```ini
[Interface]
PostUp = printf '%s\n' 'wg#ready' # Log the interface status
```

## Repeated DNS settings

`wg-quick` accepts multiple `DNS` lines in `[Interface]`. IP addresses supply
DNS servers and hostnames supply DNS search domains.

```ini
[Interface]
DNS = 192.0.2.53
DNS = vpn.example.net
```

## Linux DNS registration through a symlinked `resolvconf`

On Linux, `wg-quick` registers `DNS=` settings under the plain interface name
when the `resolvconf` executable is a symlink (1.0.20260223). A stale
`/etc/resolvconf/interface-order` file can no longer introduce a legacy
interface prefix after a migration to the systemd resolver.

## OpenBSD DNS through `resolvd`

On OpenBSD, `wg-quick` uses `resolvd(8)` to apply DNS settings for the tunnel.

## Automatic MTU on Linux

When `wg-quick` selects an MTU automatically, it bases the tunnel MTU on the
smallest MTU it finds (1.0.20260223). This lets a lower-MTU path determine the
tunnel setting when paths differ.

## Conditional IPv4 `src_valid_mark` writes

During IPv4 default-route setup, Linux `wg-quick` writes
`net.ipv4.conf.all.src_valid_mark=1` only if the current value differs
(1.0.20260223). This step can succeed in a network namespace that blocks sysctl
writes when the setting is already `1` there.

## DHCP with an `iptables` kill switch

DHCP clients using `PF_PACKET` sockets can still send traffic when the
`wg-quick` example kill switch is active because those sockets bypass
Netfilter and its `OUTPUT` rules.
