# Networking

## Connection profiles and interface configuration

### Legacy NetworkManager profiles

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Convert ifcfg profiles under `/etc/sysconfig/network-scripts/` to keyfiles under `/etc/NetworkManager/system-connections/` before upgrading, and replace network teams with bonds. Update scripts that depend on `NetworkManager-initscripts-updown` and set `dhcp=internal` if a NetworkManager configuration selected the removed `dhclient`.

### Per-interface IPv4 forwarding

*RHEL 9.8.*

Set `ipv4.forwarding` in a NetworkManager connection profile to control forwarding on that interface. The default `auto` enables forwarding when any shared connection is active and uses the kernel default otherwise. Nmstate can also configure per-interface forwarding.

### Nmstate interface alternative names

*RHEL 10.2.*

Use `alt-names` under the interface to add or remove a name while keeping the primary interface name.

```yaml
interfaces:
  - name: enp1s0
    alt-names:
      - name: LAN
      - name: internal-LAN
        state: absent
```

### NetworkManager in-place SR-IOV updates

*RHEL 9.8.*

Changes to `sriov.vfs` can now take effect with connection reapply as long as the total number of virtual functions stays the same.

### NetworkManager certificate paths

*RHEL 9.8.*

Private connection profiles can reference only certificate paths the owning user can access. To require administrator authentication for system-wide profile changes by users outside `wheel`, create `/etc/polkit-1/rules.d/20-nm-non-root.rules` with this rule.

```javascript
polkit.addRule(function(action, subject) {
    if (action.id === "org.freedesktop.NetworkManager.settings.modify.system" &&
        !subject.isInGroup("wheel")) {
        return polkit.Result.AUTH_ADMIN_KEEP;
    }
});
```

## IPsec configuration and routing

### IPsec configuration API

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 removes the kernel `PF_KEYv2` API. Move applications that program kernel IPsec state through it to netlink.

### Native Libreswan defaults and on-demand IPsec

*RHEL 10.2.*

Set `nm-auto-defaults: false` in Nmstate to use Libreswan's defaults and `nm-connect-mode=ondemand` in the NetworkManager-libreswan profile to keep listening after an initial activation attempt fails. Use `libreswan-minimal` in containers that run without systemd.

### Multiple subnets in a NetworkManager IPsec tunnel

*RHEL 9.8.*

The NetworkManager Libreswan plugin can carry multiple local and remote subnets through one IPsec tunnel, corresponding to Libreswan's `leftsubnets` and `rightsubnets` options.

### FRRouting 10 package

*RHEL 9.8.*

Select FRRouting 10 with the AppStream package `frr10` and FRRouting 8 with `frr`.

### iproute network controls

*RHEL 9.8.*

The updated `iproute` accepts `extern_valid` in `ip neigh` and port and DSCP masks in `ip rule`, and reports bridge VLAN counters through `ip stats`. The package also provides `dpll` for monitoring and configuring digital phase-locked-loop devices and pins.

## Packet filtering and redundant networking

### Legacy packet filtering modules

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

The kernel modules for `iptables`, `ip6tables`, `ipset`, `ebtables`, and `arptables` now ship in `kernel-modules-extra`. Include that package in images that still depend on those modules.

### Dynamic nftables interface hooks

*RHEL 10.2.*

A flowtable or netdev base chain can name absent interfaces or use a suffix wildcard. Hooks start inactive until a matching device appears, and `nft list hooks` shows their current bindings.

### Firewalld policy sets

*RHEL 10.2.*

The predefined `gateway` policy set supplies masquerading, connection tracking helpers, and forwarding between firewalld zones.

### Firewall role IPv6 ipsets

*RHEL 9.8.*

The firewall system role accepts IPv6 in `ipset_entries` for `hash:ip` and `hash:net`, with extra settings in `ipset_options`. Keep IPv4, IPv6, and MAC addresses in separate lists.

### Supported HSR and PRP networking

*RHEL 10.2.*

The `hsr` kernel module is fully supported for HSR and PRP, and placing a VLAN interface above either leaves supervision frames untagged. Set NetworkManager's `hsr.interlink` to configure a Redundancy Box.

### FOU and GUE packaging

*RHEL 9.8.*

The `fou` and `fou6` modules ship in `kernel-modules-extra` for Foo-over-UDP and Generic UDP Encapsulation. Both modules are outside the distribution's support scope.

## Addressing, DNS, and monitoring

### Early-boot DHCP client ID

*RHEL 10.2.*

Set `rd.net.dhcp.client-id` on the kernel command line when the initramfs must present a specific DHCP client ID.

### Name-service caching

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 removes `nscd`. Install and enable `systemd-resolved` for DNS caching, or use SSSD for caching other name-service lookups.

### Unbound cache and default local zones

*RHEL 9.8.*

Use `unbound-control cache_lookup example.org` to inspect cached records for a domain. Unbound 1.24.2 serves `resolver.arpa` and `service.arpa` as local zones by default and adds status reporting for authoritative zones.

### IP address monitoring workaround

*RHEL 9.8.*

The default `ip monitor` invocation can fail when it tries to subscribe to multicast address events. Specify a valid category, such as `ip monitor link`, and avoid `maddress`.

## Socket behavior and namespaces

### TCP retransmission timeout ceiling

*RHEL 10.2.*

Set the `tcp_rto_max_ms` sysctl to lower the default 120000 ms maximum, or use `TCP_RTO_MAX_MS` for an individual socket. The socket option takes precedence.

### AF_VSOCK namespaces

*RHEL 10.2.*

The read-only `net.vsock.ns_mode` is set at namespace creation, with `global` sharing CIDs and connectivity among global namespaces and `local` restricting both to the current namespace. Write `local` to `net.vsock.child_ns_mode` to isolate future children, keeping in mind that the first write locks the setting and local namespaces can create only local children.

## Interface hardware and firmware drivers

### Onboard E8xx interface names

*RHEL 9.8.*

Add `ice.rh_phys_port_name=1 i40e.rh_phys_port_name=1` to the kernel command line to let udev distinguish ports by `phys_port_name` when firmware reports duplicate onboard device identifiers. This naming behavior is opt-in on RHEL 9.

### e1000e K1 power-state default

*RHEL 9.8.*

K1 is disabled by default on Meteor Lake and later systems and enabled on earlier platforms. Run `ethtool --set-priv-flags enp1s0 disable-k1 on` to disable K1 on an affected interface.

### iPXE firmware drivers

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 removes `ipxe-roms` and the iPXE binaries that include NIC drivers. Use `/usr/share/ipxe/ipxe-snponly-x86_64.efi` for UEFI or `/usr/share/ipxe/undionly.kpxe` for BIOS with a NIC driver supplied by the platform firmware.
