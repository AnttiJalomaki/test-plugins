# Networking

## Host and installation DNS

### Encrypted DNS on hosts and during installation (10.0)

DNS over TLS is a Technology Preview. On installed hosts, NetworkManager can use the `dnsconfd` DNS plugin to configure the local Unbound resolver, and early boot requires kernel arguments for the DoT server. For Anaconda, specify the DoT server on the kernel command line and pass any custom CA as Base64 ASCII in a Kickstart `%certificate` section with `--dir` and `--filename`. Put the installation source in Kickstart when the stage2 hostname requires that CA, because `inst.repo=` or `inst.stage2=` can trigger resolution before Kickstart is read.

### Host DNS over TLS support (10.1)

System-wide DNS over TLS is generally available on installed hosts and during installation. IdM-integrated DoT has its own Technology Preview support status.

### Resolver and traceroute support (10.0)

`systemd-resolved` is fully supported, with its DNSSEC validation still a Technology Preview. `traceroute` now prefers IPv6 when available.

## NetworkManager and Nmstate interface configuration

### Per-profile IPv4 forwarding (10.1)

Set `ipv4.forwarding` in a NetworkManager connection profile to control forwarding on that interface, or configure per-interface forwarding with Nmstate. The NetworkManager default `auto` enables it when a shared connection is active and uses the kernel default otherwise.

### Nmstate device matching and routes (10.1)

Nmstate can match interface settings by PCI address and use the profile name in `next-hop-interface` for a connection bound by MAC address. Routes accept `mtu` and `quickack`, and Nmstate can also manage interface FEC modes and VLAN ingress and egress priority maps.

### Nmstate bonding options (10.1)

Use `lacp_active` for periodic LACPDU transmission in 802.3ad bonds. Use `ns_ip6_target` to list IPv6 monitoring peers when `arp_interval` is greater than zero.

### Nmstate interface alternative names (10.2)

Use `alt-names` under a Nmstate interface to add or remove alternative names that management tools can use to identify it.

```yaml
interfaces:
  - name: enp1s0
    alt-names:
      - name: LAN
      - name: internal-LAN
        state: absent
```

### NetworkManager boot, delegation, and VPN settings (10.1)

`nm-initrd-generator` now applies NVMe Boot Firmware Table network configuration in place of dracut's `95nvmf` module. Downstream interfaces can use fixed IPv6 delegated subnet IDs, and setting `no-nm-default=true` on a Libreswan VPN profile selects Libreswan's native defaults.

### Early-boot DHCP client ID (10.2)

Set `rd.net.dhcp.client-id` on the kernel command line when the DHCP server requires a client ID during initramfs networking.

### HSR and PRP support (10.2)

The `hsr` kernel module is fully supported for HSR and PRP. Set NetworkManager's `hsr.interlink` to configure an HSR RedBox, and account for untagged supervision frames when adding VLANs over HSR or PRP links.

## Firewall migration and interface hooks

### Networking package deprecations (10.0-update-2)

RHEL 10 deprecates `iptables-nft-services`, `ipset`, `ipset-devel`, `ipset-libs`, and `ipset-service`. Migrate IP sets to native nftables sets because `ipset` receives only critical fixes during the RHEL 10 lifecycle.

### Strict forwarding in firewalld (10.0)

Set `StrictForwardPorts=yes` in `firewalld.conf` to require that forwarded ports be authorized in firewalld. The default is `no`. With strict mode, container-published ports require explicit firewalld forwarding.

### Dynamic nftables interface hooks (10.2)

Flowtables and `netdev` chains accept interface names before devices exist and bind when matching interfaces appear. Use suffix wildcards such as `"veth*"` to match groups of interface names and `nft list hooks` to see active hooks.

## IPsec and token-backed DNS or Wi-Fi

### Libreswan connection settings (10.0)

Libreswan 5.2 ignores `keyingtries` and `dpd*` and accepts `ipsec-interface-managed=no` for network namespaces. Legacy IKE peer authentication with `authby=rsa-sha1`, or a peer lacking RFC 7427 support that negotiates RSA/SHA-1, requires an NSS crypto-policy exception for SHA-1 signatures.

### IPsec defaults and on-demand profiles (10.2)

Set `nm-auto-defaults: false` in the Nmstate VPN configuration to use Libreswan defaults. The NetworkManager Libreswan plugin's `nm-connect-mode=ondemand` setting leaves a profile listening for incoming connections if the initial attempt to reach the peer fails.

### BIND and Wi-Fi with PKCS #11 providers (10.1)

`named` and the `dnssec` utilities can access hardware or software token keys for DNSSEC through OpenSSL providers. `wpa_supplicant` now uses `pkcs11-provider` to restore EAP-TLS with certificates and keys referenced by PKCS #11 URIs.

## Transport security and socket namespaces

### Kernel TLS 1.3 rekeying (10.1)

The kTLS Technology Preview supports TLS 1.3 rekeying with a compatible userspace TLS library. TLS 1.2 renegotiation remains unsupported in kTLS, and NIC offload remains limited to TLS 1.2.

### AF_VSOCK network namespaces (10.2)

`net.vsock.ns_mode` reports whether a namespace shares system-wide CID allocation (`global`) or uses private CIDs and namespace-local communication (`local`). Set `net.vsock.child_ns_mode=local` in the parent before creating children that need isolation, since the first write locks the setting and local namespaces can create only local descendants.

## Routing tools and device recovery

### iproute2 configuration and selectors (10.1)

The package restores `.rpmsave` custom settings in `/etc/iproute2/` on update while keeping defaults in `/usr/share/iproute2/`. The rebase adds `ip monitor maddress`, DSCP and flow-label selectors in `ip rule`, and 16-bit multipath weights in `ip nexthop`.

### Automatic reset of Intel i40e virtual functions (10.0)

For an interface named `eth0`, run `ethtool --set-priv-flags eth0 mdd-auto-reset-vf on` to let the PF driver reset a VF after a malicious-driver detection event.
