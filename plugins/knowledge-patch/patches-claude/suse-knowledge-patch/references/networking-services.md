# Networking and Network Services

## Network configuration and hostnames

### NetworkManager and interface naming

*Leap 16.0 (leap-16.0-guide).*

NetworkManager is the sole network configuration stack, and systemd predictable interface names replace the Leap 15 naming scheme. Use `systemd.link` files for custom interface naming.

### Network teaming removal

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES 16.0 removed network teaming (`teamd`). Use NetworkManager bonding for link aggregation.

### Virtualization bridge setup

*Leap 16.0 (leap-16.0-guide).*

`virt-bridge-setup` replaces YaST's automatic bridge creation for simple IPv4 configurations. Run it locally just after installation, before customizing networking, and create bridges with VLANs or bonds manually.

### Hostnames with domain suffixes

*SLES 16.0 (sles-16-release-notes).*

SLES 16.0 applies the contents of `/etc/hostname` verbatim, including any domain suffix that earlier releases stripped. Keep the unqualified hostname there and use DNS or `/etc/hosts` for the FQDN.

## Firewall packages and compatibility

### Firewall tools in Minimal images

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES Minimal images now include both `iptables` and `nftables`.

### Optional firewalld 1.3.4 line

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Repositories carry a legacy 1.3.4 package alongside 2.x, so deployments that need the older series can keep receiving its updates. To return to 2.x, run `zypper removelock 'firewalld >= 2'`, refresh and update, then check the configuration and restart the service.

```sh
zypper refresh
zypper install --oldpackage --allow-downgrade 'firewalld < 2'
zypper addlock 'firewalld >= 2'
systemctl restart firewalld.service
```

## Routing, DNS, DHCP, and VPN

### FRRouting migration

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The `frr` package is available as the replacement for Quagga. Most existing routing configuration carries over, including the `vtysh` shell.

### Quagga package removal

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 GA removes `quagga` and `quagga-devel`. Switch routing deployments that still install those RPMs to `frr` before migrating.

### BIND 9.18

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The upgrade from BIND 9.16 to 9.18 adds DNS over TLS and HTTPS and removes some configuration options. Review existing `named` configurations before upgrading. [BIND migration notes](https://kb.isc.org/docs/changes-to-be-aware-of-when-moving-from-bind-916-to-918)

### BIND 9.20 at GA

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 GA ships `bind` 9.20.3, so validate existing `named` configuration against the 9.20 line when upgrading from SP6. GA package changes: `sources/_index-package-changes-15-sp7.md`

### Kea DHCP

*SLES 15 SP7 (sles-15-sp7-release-notes).*

Install `kea` to move DHCP service off the end-of-life `dhcpd` implementation.

### OpenVPN data-channel offload packages

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 GA adds `openvpn-dco` and the `ovpn-dco` kernel package for OpenVPN deployments using data-channel offload.

## Protocol and service migrations

### DCCP and UDP-Lite deprecations

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES 16.0 deprecates the DCCP and UDP-Lite transport protocols.

### NFS transport support

*Leap 16.0 (leap-16.0-guide); SLES 15 SP6 (sles-15-sp6-release-notes).*

Leap 16.0 and SLES 15 SP6 support NFS over TLS for storage traffic. SP6 limits NFSv4 over IPv6 support to clients. NFSv2 is deprecated in SLE 15 and the notes announce its removal in SLE 16.

### Dovecot configuration migration

*Leap 16.0 (leap-16.0-guide).*

Leap 16.0 ships Dovecot 2.4, which requires manually converting configurations from earlier versions. [Dovecot upgrade guide](https://doc.dovecot.org/2.4.0/installation/upgrade/2.3-to-2.4.html)

### Legacy ntp package

*SLES 15 SP7 (sles-15-sp7-release-notes).*

`ntp` moves to the Legacy Module in SP7 and is scheduled for removal in SLES 16.0. Use `chrony` to carry time synchronization forward.

### Deprecated s390x network drivers

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 deprecates `netiucv` and `lcs` ahead of their removal in SLES 16. Audit host network definitions for either driver before a major-version upgrade.
