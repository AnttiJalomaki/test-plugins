# `wg-quick` configuration and lifecycle

## Distribution-specific configuration search paths

When given an interface name, `wg-quick` checks
`/etc/wireguard/INTERFACE.conf` first, then any distribution-specific search
paths. For example, `wg-quick up wg0` checks `/etc/wireguard/wg0.conf` before
any distribution-provided locations. (1.0.20260223-guide)

## Interface name syntax in `wg-quick`

`wg-quick` accepts interface names matching `[a-zA-Z0-9_=+.-]{1,15}`, so a
configuration file named `vpn+lab.conf` is valid for the interface `vpn+lab`.

## Private keys loaded by `PreUp`

During `wg-quick up`, the tool applies the file with `wg addconf` after running
`PreUp`. A private key loaded by the hook stays in place when the file omits
`PrivateKey`. (1.0.20260223)

```ini
[Interface]
PreUp = wg set %i private-key /etc/wireguard/%i.key
```

## Hash characters in lifecycle hooks

The shell interprets `#` in `PreUp`, `PostUp`, `PreDown`, and `PostDown`.
Quoted or escaped hashes reach the command as literal characters, and shell
comments still work. (1.0.20260223)

```ini
[Interface]
PostUp = printf '%s\n' 'wg#ready' # Log the interface status
```

## Repeated `DNS` entries in `wg-quick`

`wg-quick` accepts multiple `DNS` lines in `[Interface]`. IP addresses supply
DNS servers and hostnames supply DNS search domains.

```ini
[Interface]
DNS = 192.0.2.53
DNS = vpn.example.net
```

## DNS registration through a symlinked `resolvconf`

On Linux, `wg-quick` registers `DNS=` settings under the plain interface name
when the `resolvconf` executable is a symlink. A stale
`/etc/resolvconf/interface-order` file can no longer introduce a legacy
interface prefix after a migration to the systemd resolver. (1.0.20260223)

## OpenBSD DNS through `resolvd`

On OpenBSD, `wg-quick` uses `resolvd(8)` to apply DNS settings for the tunnel.
