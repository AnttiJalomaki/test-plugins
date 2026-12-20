# Networking

## Connections, interfaces, and routing

### Network team migration before upgrade
Version boundary: Removed in 10.0

The `teamd` service and `libteam` library were removed. Migrate existing network teams to bonds on RHEL 9 before upgrading.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Activation checks in the network system role
Version boundary: Added in 10.0

Set `network_connections[].ip.wait_ip` to `any`, `ipv4`, `ipv6`, or `ipv4+ipv6` to declare which stacks must be configured before the connection counts as activated. Set `autoconnect_retries` on the connection to control NetworkManager’s automatic retries.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### IPv4 forwarding in connection profiles
Version boundary: Added in 10.1

NetworkManager connection profiles can control IPv4 forwarding per interface through `ipv4.forwarding`. The default `auto` enables forwarding when a shared connection is active and uses the kernel default otherwise. Nmstate also supports per-interface IPv4 forwarding.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Nmstate routes through MAC-bound profiles
Version boundary: Added in 10.1

For a connection bound to an interface by MAC address, set a route's `next-hop-interface` to the connection profile name. The route can then be configured without knowing the kernel interface name.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Nmstate bond monitoring options
Version boundary: Added in 10.1

In an Nmstate bond, `lacp_active` controls periodic transmission of LACP frames and is available only in `802.3ad` mode. Set `ns_ip6_target` to a list of IPv6 monitoring peers when `arp_interval` is greater than zero.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Alternative interface names in Nmstate
Version boundary: Added in 10.2

Specify `alt-names` on an interface to manage its alternative names. For example:

```yaml
interfaces:
  - name: enp1s0
    alt-names:
      - name: LAN
      - name: internal-LAN
        state: absent
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### HSR and PRP support
Version boundary: Changed in 10.2

The `hsr` kernel module is fully supported for HSR and PRP, and NetworkManager uses `hsr.interlink` for the interlink interface name on an HSR RedBox. You can create VLANs on HSR and PRP interfaces, and supervision frames remain untagged.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Early-boot DHCP client ID
Version boundary: Added in 10.2

Set `rd.net.dhcp.client-id=<client-id>` on the kernel command line to supply the client ID during early boot.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### TCP maximum retransmission timeout
Version boundary: Added in 10.2

Use the `tcp_rto_max_ms` sysctl to lower the default maximum TCP retransmission timeout of 120,000 ms. Use the `TCP_RTO_MAX_MS` socket option for a per-socket value, which takes precedence over the sysctl.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Name resolution and DNS over TLS

### systemd-resolved support
Version boundary: Changed in 10.0

`systemd-resolved` is fully supported for local name resolution. DNSSEC validation in `systemd-resolved` remains a Technology Preview.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Encrypted DNS during installation
Version boundary: Added in 10.0

System-wide DNS over TLS is a Technology Preview. On a new installation, specify the DoT resolver on the kernel command line and use Kickstart’s `%certificate` section with `--dir` and `--filename` to import a custom CA into both the installer and the target. For a remote install that needs that CA for DNS, define the source in Kickstart because `inst.repo=` or `inst.stage2=` can trigger a lookup before the certificate is imported.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Encrypted DNS on existing hosts
Version boundary: Changed in 10.1

System-wide DNS over TLS is generally available. To enable it on an existing installation, configure NetworkManager to use its `dnsconfd` DNS plugin, which manages the local Unbound resolver, and use kernel arguments to configure encrypted DNS during early boot. An existing installation can also use a custom CA bundle.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## VPN and Wi-Fi authentication

### Libreswan defaults in NetworkManager profiles
Version boundary: Added in 10.1

Set `no-nm-default=true` in a NetworkManager Libreswan VPN profile to use native Libreswan defaults. This supports configurations such as subnet-to-subnet tunnels that need those defaults.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Nmstate defaults for Libreswan
Version boundary: Added in 10.2

Set `nm-auto-defaults: false` in Nmstate's Libreswan configuration to let Libreswan supply its own defaults. The default `true` keeps NetworkManager's injected settings.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### On-demand NetworkManager IPsec
Version boundary: Added in 10.2

Set `nm-connect-mode` to `ondemand` in a NetworkManager Libreswan connection profile to keep the tunnel listening for incoming connections after an initial attempt fails.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### PKCS #11 credentials for wpa_supplicant
Version boundary: Changed in 10.1

`wpa_supplicant` now depends on `pkcs11-provider` to load X.509 certificates and keys identified by PKCS #11 URIs. This restores EAP-TLS and its variants with credentials stored on PKCS #11 tokens.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Firewall rules and sets

### Legacy firewall packages
Version boundary: Deprecated in 10.0

`iptables-nft-services`, `ipset`, `ipset-devel`, `ipset-libs`, and `ipset-service` are deprecated. The `ipset` utility receives only critical bug fixes during the RHEL 10 lifecycle, and nftables sets are the documented alternative.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### firewalld destination NAT
Version boundary: Added in 10.0

`StrictForwardPorts` defaults to `no`. With `StrictForwardPorts=yes`, firewalld permits only the forward ports explicitly configured in firewalld, so ports published solely by a container runtime are blocked.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Dynamic nftables interface hooks
Version boundary: Changed in 10.2

Flowtable and netdev chain hooks can bind to names or suffix wildcards even if no matching interface exists at rule load time, then activate when one appears. Run `nft list hooks` to inspect active hooks.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### IPv6 ipsets in the firewall system role
Version boundary: Added in 10.2

Use IPv6 addresses in `ipset_entries` for `hash:ip` or `hash:net` sets, with additional options in `ipset_options`. Keep IPv4, IPv6, and MAC addresses in separate `ipset_entries` lists.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>
