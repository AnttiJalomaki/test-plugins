# Network Configuration

## Forwarding, routing, and bridge configuration

### Networkd separates IPv4 and IPv6 forwarding
Version boundary: Deprecated in v256

Replace `.network` `IPForward=` with `IPv4Forwarding=` and `IPv6Forwarding=`. The new settings apply per link in `.network` files and globally in `networkd.conf`. `IPv6SendRA=` and `IPMasquerade=` now imply only the corresponding per-link setting. A router migrating from v255 can set both `IPv4Forwarding=yes` and `IPv6Forwarding=yes` in `networkd.conf`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Networkd removes unlisted bridge VLANs
Version boundary: Changed in v256

When a bridge or bridge port's `.network` file contains at least one valid `[BridgeVLAN]` setting, networkd removes every assigned VLAN ID that the file omits. This includes VLANs assigned outside networkd.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Networkd ignores TTLPropagate
Version boundary: Changed in v256

Networkd now ignores `TTLPropagate=`. The implementation that applied the setting was removed.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Bridge multicast entries can use MAC addresses
Version boundary: Added in v257

In a bridge’s `.network` file, `MulticastGroupAddress=` now accepts Layer 2 multicast groups such as `MulticastGroupAddress=01:00:5e:00:00:01`, in addition to IP multicast groups.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Networkd and nspawn require nftables for NAT
Version boundary: Removed in v259

`systemd-networkd` and `systemd-nspawn` can create NAT rules only through nftables. Support through the iptables/libiptc APIs is gone, and the `-Dlibiptc=` Meson option is deprecated.

Source: systemd-v259-news.md

### Interface-bound multipath routes
Version boundary: Added in v260

Networkd's `MultiPathRoute=` now supports interface-bound equal-cost multipath (ECMP) routes.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Networkd neighbor proxies support IPv4 as well as IPv6
Version boundary: Changed in v262

Use `ProxyNeighbor=192.0.2.15` in a `.network` file's `[Network]` section to add an IPv4 proxy neighbor. `ProxyNeighbor=` also accepts IPv6 addresses. `IPv6ProxyNDPAddress=` remains accepted as a deprecated alias.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Link identity and Ethernet settings

### MAC-derived alternative interface names
Version boundary: Changed in v257

The shipped `99-default.link` now includes `mac` in `AlternativeNamesPolicy=`. Interfaces with a hardware-assigned MAC address can therefore receive a MAC-derived alternative name by default.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Firmware can supply network interface names
Version boundary: Changed in v257

Udev uses the `firmware_node/sun` sysfs attribute, when available, to derive `ID_NET_NAME_SLOT`. It also looks for Device Tree aliases on the interface device itself as well as on its parent.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Networkd derives its LLDP chassis ID
Version boundary: Changed in v258

Networkd sends a stable chassis ID derived from the machine ID. Set `SYSTEMD_LLDP_SEND_MACHINE_ID=1` in the networkd service environment to restore the previous chassis ID for deployments that depend on it.

Source: systemd-v258-news.md

### Ethernet offload settings in link files
Version boundary: Added in v260

The `[Link]` section of a `.link` file accepts `ScatterGather=`, `ScatterGatherFragmentList=`, `TCPECNSegmentationOffload=`, `TCPMangleIdSegmentationOffload=`, `GenericReceiveOffloadList=`, and `GenericReceiveOffloadUDPForwarding=`.

```ini
[Match]
OriginalName=enp2s0

[Link]
ScatterGather=yes
```

Source: <https://github.com/systemd/systemd/releases/tag/v260>

## Addressing, DHCP, and online checks

### Keeping dynamic network configuration
Version boundary: Changed in v257

Replace `KeepConfiguration=dhcp` with `KeepConfiguration=dynamic` and `KeepConfiguration=dhcp-on-stop` with `KeepConfiguration=dynamic-on-stop` in `.network` files. The settings now cover DHCPv4, DHCPv6, IPv6 Neighbor Discovery, and IPv4 link-local configuration with address conflict detection. A networkd restart preserves that dynamic configuration regardless of the setting.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Global IPv6 address labels in networkd.conf
Version boundary: Added in v257

Set address labels globally in a `[IPv6AddressLabel]` section of `networkd.conf` using `Prefix=` and `Label=`.

```ini
[IPv6AddressLabel]
Prefix=fd00:1234::/48
Label=42
```

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Networkd shortens IPv4 duplicate address detection
Version boundary: Changed in v258

The default IPv4 duplicate address detection timeout falls from 7 seconds to 200 milliseconds. Set `IPv4DuplicateAddressDetectionTimeoutSec=7s` to retain the former timeout.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### DHCP servers can keep leases in runtime storage
Version boundary: Added in v258

Set `PersistLeases=runtime` in the `[DHCPServer]` section of a `.network` file to save and load bound leases in runtime storage.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Wait-online can require DNS configuration
Version boundary: Added in v258

Pass `--dns` to `systemd-networkd-wait-online` to also wait until DNS configuration is established in `systemd-resolved`.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Networkd's DHCP server can advertise domains and static lease names
Version boundary: Added in v259

Set `EmitDomain=yes` and `Domain=example.org` in the DHCP server configuration to advertise a domain to clients. A static lease can separately specify the client's `Hostname=`.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### IMDS network mode defaults to unlocked
Version boundary: unversioned, documented as of 2026-07-23

The documented default IMDS network mode is `unlocked`.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>

## Runtime reconfiguration and link management

### Reloading settings on existing virtual interfaces
Version boundary: Changed in v257

`networkctl reload` now applies changed `.netdev` settings to existing interfaces where possible. To change a creation-only setting such as a VLAN ID, remove the existing interface before reloading or restarting networkd.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Traffic control can be updated in place
Version boundary: Changed in v257

Edit the traffic-control settings in a link’s `.network` file and run `networkctl reload` to apply changes without first clearing the existing configuration.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Networkd can connect cellular modems
Version boundary: Added in v260

Configure a `[MobileNetwork]` section to have networkd establish a cellular broadband connection through ModemManager’s Simple Connect protocol. Settings include `APN=`, `AllowedAuthenticationMechanisms=`, `User=`, `Password=`, `IPFamily=`, `AllowRoaming=`, `PIN=`, `OperatorId=`, `RouteMetric=`, and `UseGateway=`.

```ini
[MobileNetwork]
APN=internet
```

Source: systemd-v260-news.md

### Network link state changes through Varlink
Version boundary: Added in v260

Networkd exposes the Varlink methods `io.systemd.Network.Link.Up()` and `io.systemd.Network.Link.Down()`. The `networkctl up` and `networkctl down` commands now use those methods in place of sending RTNL messages directly.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Networkd can reload files without reconfiguring links
Version boundary: Added in v262

`networkctl reload --no-reconfigure` reloads `.network` and `.netdev` files without changing existing links. This requires networkd's new `io.systemd.Network.Reload()` Varlink method with the optional `reconfigureLinks` parameter. Plain reload can fall back to the older service method.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Stacked netdev declarations accept lists
Version boundary: Changed in v262

In `.network` files, `IPoIB=`, `IPVLAN=`, `IPVTAP=`, `MACsec=`, `MACVLAN=`, `MACVTAP=`, `Tunnel=`, `VLAN=`, `VXLAN=`, and `Xfrm=` now take whitespace-separated names, for example `VLAN=vlan10 vlan20`. An empty assignment clears previously assigned devices.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
