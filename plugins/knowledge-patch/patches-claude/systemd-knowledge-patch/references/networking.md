# Network Configuration

## Forwarding, neighbor proxying, NAT, and removed settings

### Networkd separates global and per-link forwarding (256)

Replace `IPForward=` with `IPv4Forwarding=` and `IPv6Forwarding=`. Set them in `networkd.conf` for global forwarding and in a `.network` file for a specific link. `IPv6SendRA=` and `IPMasquerade=` now imply per-link forwarding, so enable the required global settings explicitly when migrating a router.

### Private-VLAN proxy ARP (256-release-notes)

In a `.network` file, set `IPv4ProxyARPPrivateVLAN=yes` under `[Network]` to enable the kernel's private-VLAN proxy ARP mode.

### ProxyNeighbor takes IPv4 and IPv6 addresses (2026-09-systemd-systemd-release-notes)

Use `ProxyNeighbor=` in `[Network]` to add addresses to the kernel neighbor proxy table. The older `IPv6ProxyNDPAddress=` spelling is a deprecated alias.

### Networkd and nspawn NAT require nftables (259)

Networkd and nspawn now create NAT rules only through nftables. Hosts relying on the iptables/libiptc backend need nftables support, and the Meson option `-Dlibiptc=` is deprecated.

### Networkd ignores TTLPropagate (256-release-notes)

The implementation of `TTLPropagate=` was removed in v256. Existing configurations that rely on the setting need to account for it being ignored.

## Bridge VLAN membership and stacked devices

### Networkd reconciles bridge VLAN membership (256)

Once a link has a valid `[BridgeVLAN]` setting in its `.network` file, networkd removes VLAN IDs absent from that configuration. Include manually provisioned VLANs that must survive reconfiguration.

### Stacked netdev settings accept lists (2026-09-systemd-systemd-release-notes)

`.network` assignments such as `VLAN=blue green` now accept whitespace-separated names. An empty assignment clears the accumulated names for that setting. This works for `IPoIB=`, `IPVLAN=`, `IPVTAP=`, `MACsec=`, `MACVLAN=`, `MACVTAP=`, `Tunnel=`, `VLAN=`, `VXLAN=`, and `Xfrm=`.

## Configuration preservation and reload behavior

### KeepConfiguration preserves more than DHCPv4 (257)

Replace `KeepConfiguration=dhcp` and `KeepConfiguration=dhcp-on-stop` with `dynamic` and `dynamic-on-stop`, respectively. They cover DHCPv4, DHCPv6, IPv6 router discovery, and IPv4 link-local addressing with address conflict detection. A networkd restart preserves these dynamic configurations regardless of the setting.

### Network reload applies more settings in place (257)

`networkctl reload` applies traffic-control changes without clearing the existing configuration and updates existing netdevs where the kernel permits it. To change a creation-only setting such as a VLAN ID, remove the existing device before reloading.

### Network configuration can reload without touching existing links (2026-09-systemd-systemd-release-notes)

Run `networkctl reload --no-reconfigure` to read `.network` and `.netdev` files without reconfiguring links. This requires networkd's new `io.systemd.Network.Reload()` Varlink method, which accepts `{"reconfigureLinks": false}`.

## Interface naming and MAC address preservation

### Predictable interface names can filter sysfs inputs (256)

Use the hwdb property `ID_NET_NAME_ALLOW=0` with `ID_NET_NAME_ALLOW_<sysfsattr>=1` for each permitted attribute to keep new kernel sysfs attributes from unexpectedly changing interface names.

### Network links gain MAC-based alternative names (257)

The default `99-default.link` includes `mac` in `AlternativeNamesPolicy=`, so interfaces with hardware-assigned MAC addresses gain a MAC-based alternative name.

### Udev names Wi-Fi interfaces on Device Tree systems (259-release-notes)

The `net_id` builtin can now generate predictable interface names for Wi-Fi devices on Device Tree systems.

### Predictable names for MCTP interfaces (260-release-notes)

Udev can generate predictable names for MCTP network interfaces using the `mc` prefix.

### Networkd preserves userspace MAC assignments (258.10-261.2)

When deciding whether to generate a MAC address, networkd preserves an address already set by userspace.

## Device ownership properties

### Udev can signal network device ownership (256)

A `.link` file can set or modify udev properties with `Property=`, `ImportProperty=`, and `UnsetProperty=`. Networkd-specific files shipped with systemd tag their devices with `ID_NET_MANAGED_BY=io.systemd.Network` so other managers that honor the property can leave those links to networkd.

## DHCP and router-advertisement domain policy

### Shared domain policy for DHCP and router advertisements (256-release-notes)

Set `UseDomains=` under `[Network]` in a `.network` file to configure one policy across `[DHCPv4]`, `[DHCPv6]`, and `[IPv6AcceptRA]`. For example, `UseDomains=route` uses the learned domains for DNS routing.

### Networkd passes encrypted DNS discovery to resolved (257-release-notes)

Networkd now forwards RFC 9463 DNR information to systemd-resolved for automatic DNS-over-TLS configuration.

### Wait-online can include DNS configuration (258-release-notes)

Run `systemd-networkd-wait-online --dns` to include DNS configuration in the readiness check. The tool uses systemd-resolved's `SubscribeDNSConfiguration()` Varlink monitor call to observe DNS configuration changes.

## DHCP leases and IPv4 address detection

### DHCP server leases can persist in runtime storage (258-release-notes)

Set `PersistLeases=runtime` under `[DHCPServer]` in a `.network` file to save and reload bound leases from runtime storage. This preserves leases across service restarts for the current boot.

### Networkd can advertise DHCP domains and static lease names (259)

Use `EmitDomain=yes` with `Domain=lab.example` in `[DHCPServer]` to advertise a domain to clients. Set `Hostname=printer` in a `[DHCPServerStaticLease]` entry to give that client a hostname.

### Networkd shortens IPv4 duplicate address detection (258)

IPv4 duplicate address detection now waits 200 ms by default, down from seven seconds. Use `IPv4DuplicateAddressDetectionTimeoutSec=` if a network needs a different probe window.

## IPv6 address labels and delegated tunnel endpoints

### Networkd can set system-wide IPv6 address labels (257-release-notes)

Add an `[IPv6AddressLabel]` section in `networkd.conf` with `Prefix=2001:db8:1::/48` and `Label=42` to set an address-selection label for that prefix.

### Tunnel endpoints can follow delegated IPv6 prefixes (258-release-notes)

In a tunnel `.netdev`, set `Local=dhcp_pd` under `[Tunnel]` to derive the tunnel's local address from DHCP prefix delegation.

## LLDP identity

### LLDP uses a derived chassis ID (258)

Networkd now advertises a deterministic hash-derived chassis ID, so existing LLDP inventory matches may need updating. Set `SYSTEMD_LLDP_SEND_MACHINE_ID=1` in the networkd service environment to restore the previous identifier.

## Multipath routing and Ethernet offloads

### Multipath routes can be bound to interfaces (260-release-notes)

`MultiPathRoute=` in a `.network` file now supports interface-bound equal-cost multipath routes.

### Ethernet offload settings in link files (260-release-notes)

Set `ScatterGather=yes` in `[Link]` to enable scatter-gather. The section also gained `ScatterGatherFragmentList=`, `TCPECNSegmentationOffload=`, `TCPMangleIdSegmentationOffload=`, `GenericReceiveOffloadList=`, and `GenericReceiveOffloadUDPForwarding=`.

## Cellular modem connections

### Networkd can connect cellular modems (260)

Add `[MobileNetwork]` with `APN=internet` to the modem link's `.network` file to request a connection through ModemManager's Simple Connect protocol. The section also supports authentication, PIN, roaming, IP family, operator, and route settings.

## Configuration selection, link state, and JSON inspection

### Networkctl can select configuration files by link (257-release-notes)

With an interface selector such as `@eth0:all`, `networkctl cat` shows all configuration associated with the link. Use `@eth0:netdev` with `networkctl cat` or `networkctl edit` to select its `.netdev` file.

### Networkd exposes interface properties through Describe (259-release-notes)

Call networkd's `Describe()` method to retrieve network interface properties programmatically.

### Network link state changes over Varlink (260-release-notes)

Call `io.systemd.Network.Link.Up()` or `io.systemd.Network.Link.Down()` to bring a link up or down through networkd. `networkctl up` and `networkctl down` now use those methods.

### Networkd reports formatted IP addresses (260-release-notes)

Networkd's Varlink and JSON output includes human-readable IP address strings alongside the existing integer arrays.
