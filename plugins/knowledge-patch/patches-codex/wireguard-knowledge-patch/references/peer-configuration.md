# Peer configuration and synchronization

## Repeated `AllowedIPs` entries in a peer configuration

Within a single `[Peer]` block, repeated `AllowedIPs` entries contribute to
the same list.

```ini
AllowedIPs = 192.0.2.0/24
AllowedIPs = 2001:db8:1::/64
```

## Incremental AllowedIPs updates on Linux

In `wg set`, prefix any CIDR in the peer's `allowed-ips` list with `+` or `-`
to make the entire update incremental. Entries with `+` or no prefix are added
if absent, and entries with `-` are removed if present. A list with no prefixes
replaces the peer's existing AllowedIPs. (1.0.20250521)

```sh
wg set wg0 peer "$peer_public_key" allowed-ips +192.0.2.0/24,-198.51.100.0/24,203.0.113.0/24
```

## Incremental AllowedIPs on Windows and FreeBSD

The changes after `v1.0.20260223` add incremental `AllowedIPs` updates to the
Windows backend and let `wg` pass the update flags to the FreeBSD kernel.
On FreeBSD, use a kernel that supports those flags.

## Removing a peer's preshared key with `wg syncconf`

If a peer remains in the configuration, deleting its `PresharedKey` entry and
running `wg syncconf` clears the live key in place. (1.0.20260223)

```bash
wg syncconf wg0 <(wg-quick strip wg0)
```

## Removing a peer's persistent keepalive with `wg syncconf`

Starting with `v1.0.20260223`, removing `PersistentKeepalive` from a peer's
configuration and reapplying the file with `wg syncconf` disables keepalives
for that peer. The peer stays configured.

## Endpoint DNS resolution retries

`WG_ENDPOINT_RESOLUTION_RETRIES` sets the retry count for each peer's endpoint
hostname. `wg` retries non-permanent resolution failures with an increasing
delay, defaults to 15 retries, and accepts `infinity` for unlimited retries.

```sh
WG_ENDPOINT_RESOLUTION_RETRIES=3 wg set wg0 peer "$peer_public_key" endpoint vpn.example.net:51820
```

## Bash version for `reresolve-dns`

The `reresolve-dns` helper reads the current time from `EPOCHSECONDS`.
Run it with a Bash version that provides that variable.

## Key visibility in `wg show`

Formatted `wg show` output prints private and preshared keys as `(hidden)`
unless `WG_HIDE_KEYS=never`. The tab-separated `wg show wg0 dump` includes
private and preshared key values, so treat its output as secret.

## ANSI color in `wg` output

Set `WG_COLOR_MODE=always` to force ANSI colors or `WG_COLOR_MODE=never` to
disable them. With `auto`, an unset value, or an unrecognized value, `wg` uses
color only when writing to a terminal.

```sh
WG_COLOR_MODE=never wg show
```

## Per-interface debug logs on OpenBSD and FreeBSD

Run `ifconfig wg0 debug` to enable WireGuard debug messages for `wg0`, then
read them with `dmesg`.

## Verbose logging for userspace implementations

Userspace WireGuard implementations conventionally enable verbose logging
when started with `LOG_LEVEL=verbose` in their environment.

## Minimum Windows version for `wg`

The `wg` command on `master` after `v1.0.20260223` requires Windows 10 or later.

## Disabled Windows adapters in `wg` listings

`wg` omits disabled WireGuard adapters from Windows interface listings.
Enable the adapter before looking for it with `wg show interfaces`.

## Windows privilege handling in `wg`

`wg` no longer performs its own elevation on Windows. Run commands that need
administrator privileges from an elevated shell.

## Peer endpoint type in the embeddable C library

The embeddable library exposes a named `wg_endpoint` union, so C callers can
declare endpoint storage independently of a peer structure.
