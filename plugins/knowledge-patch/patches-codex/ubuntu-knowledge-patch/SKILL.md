---
name: ubuntu-knowledge-patch
description: Ubuntu
version: "26.10"
license: MIT
metadata:
  author: Nevaberry
---


# Ubuntu Knowledge Patch

Load this skill for Ubuntu upgrades, package migrations, installation and boot,
cloud provisioning, networking, identity, services, virtualization, and hardware
compatibility. Use the quick references below for common changes and the topic
files for full conditions, examples, and release-specific behavior.

## Topic index

| Reference | Topics |
| --- | --- |
| [Upgrades and packaging](references/upgrades-packaging.md) | APT, snap channels, server seeds, kernel packages, core utilities, maintenance |
| [Installation and boot](references/installation-boot.md) | systemd startup, initramfs, autoinstall, TPM encryption, GRUB, RAID, iPXE |
| [Networking and security](references/networking-security.md) | Netplan, DHCP, Chrony, SSH, AppArmor, SSSD, authd, ADSys, certificates, VPNs |
| [Services and data](references/services-data.md) | Apache, HAProxy, databases, mail, Samba, Squid, PHP-FPM, backups, clusters, diagnostics |
| [Cloud and containers](references/cloud-containers.md) | Cloud images, cloud-init, Azure, Google Cloud, Docker, runc, LXD, WSL |
| [Virtualization and platforms](references/virtualization-platforms.md) | libvirt, QEMU, OVS, OVN, FRRouting, Raspberry Pi, RISC-V, IBM Z |
| [Desktop and graphics](references/desktop-experience.md) | GNOME, remote access, Insights, Myna, video acceleration, NVIDIA, ROCm, Pi Desktop |

## Breaking changes and upgrade preparation

### Startup scripts, kernel packages, and initramfs

Convert local `/etc/init.d` scripts to native systemd units before upgrading to
Ubuntu 26.10 because `systemd-sysv-generator` has been removed. In Ubuntu 25.10,
all kernel modules ship in `linux-modules-<version>-<flavor>`; update image builds
and provisioning scripts that explicitly install deprecated `linux-modules-extra-*`.
Ubuntu Desktop defaults to Dracut; Ubuntu Server and Raspberry Pi Desktop images
continue to use `initramfs-tools`, which remains available for switching back.

### TPM encryption and boot configuration

On systems with TPM-backed full-disk encryption, `snapd` manages boot configuration.
Running `update-grub` after conventional GRUB customizations can leave the system
unbootable. Subiquity applies new `/boot` requirements ahead of signed GRUB:
review encrypted `/boot`, RAID-5/6, Apple partition tables, and Btrfs, HFS+, XFS,
or ZFS filesystems for `/boot` before future upgrades because the bootloader is
expected to drop support for these layouts.

Ubuntu Desktop 26.10 and 26.04.1 can install with TPM-backed encryption without a
hardware root of trust if the TPM-backed key also has a PIN or passphrase.
At the 26.10 release, systems using TPM-backed encryption could not upgrade from
26.04 LTS. Subiquity's `running-in-vm` exception can currently fail with an installer
error. See [installation and boot](references/installation-boot.md) for requirements.

### MySQL authentication before an upgrade

The Ubuntu upgrader blocks migration to MySQL 9.7 LTS while accounts or server
configuration use `mysql_native_password`. Convert affected accounts and remove
any `mysql_native_password=ON` setting under `[mysqld]` in
`/etc/mysql/mysql.conf.d/mysqld.cnf` before upgrading.

```sql
ALTER USER 'user'@'host' IDENTIFIED WITH caching_sha2_password BY 'password';
```

### OpenSSH variants and residual configuration

Fresh Ubuntu 26.10 installations use standard OpenSSH builds without GSSAPI or
Kerberos. Use `openssh-server-gssapi` and `openssh-client-gssapi` where needed;
they replace the standard counterparts and are selected automatically on upgrade
when Kerberos or GSSAPI use is detected.

When switching variants, a removed package can appear as `rc` in `dpkg` output.
Leave residual configuration in place until the package being purged includes
the fix: purging the removed variant can delete files required by the active
client or server. OpenSSH 10 also removes DSA support, and version checks using
`OpenSSH_1*` now match the 10.0 banner.

### Database, queue, and mail migrations

Complete migrations that depend on `valkey-redis-compat` before upgrading to
Ubuntu 25.10, where that package was removed following the move to Redis 8.0.
Migrate Mnesia deployments and classic queues using v1 storage before RabbitMQ
4.3.2; review removed partition-handling strategies and Erlang pins because that
release uses Erlang 29.

Convert and review Dovecot 2.3 configuration before upgrading to 2.4, which changes
syntax and renames settings. Dovecot 2.4.4 drops `login` from default
`auth_mechanisms`; add it for clients that require LOGIN. Migrate Postfix Berkeley
DB `hash:` and `btree:` maps to other supported formats because their use now
produces warnings. See [services and data](references/services-data.md).

### HAProxy configuration and defaults

Remove `program` sections and resolve duplicate `frontend`, `backend`, `listen`,
`defaults`, and `log-forward` names, duplicate server names within a backend, and
multiple `-m` match types in an ACL. Update `http-send-name-header` directives
targeting `connection`, `content-length`, `host`, or `transfer-encoding`; plan to
replace deprecated `master-worker`, `dispatch`, and `option transparent` directives.
HAProxy 3.4 defaults to `balance random` and `cpu-policy performance`; HTTP
backends enable `option abortonclose` by default. Set `balance roundrobin` where
a backend needs the previous balancing policy.

### OpenSSL and libvirt access migrations

OpenSSL 4 adds Encrypted Client Hello and removes engines. Migrate configurations
using the `pkcs11` engine to the provider shipped by `libengine-pkcs11-openssl`
under `ossl-modules/`.

Migrate group-based libvirt socket access to polkit using the package's `NEWS`
instructions. A systemd oneshot service provisions keys for new encrypted
secrets; plan a separate migration for existing plaintext secrets.

### Virtualization and container compatibility

QEMU 11 removes `qemu-system` and `qemu-user` builds for armhf and i386, and
libvirt drops its QEMU driver on 32-bit architectures. Replace
`qemu-system-microblazeel` with `qemu-system-microblaze -M endianness=little`.
Ubuntu's QEMU 10.1 drops x86 machine types through 2.5 and s390x types through
4.1; switch affected guests to a supported machine type before moving to 25.10.

Docker 26.1.3 removes `aufs`, legacy `overlay`, and `devicemapper` storage drivers
and V1 registry support. Check the daemon's storage driver and registry
dependencies before upgrading. For scripts needing short container IDs among
DNS names, read `DNSNames` from `docker inspect` network endpoint data;
`Aliases` now contains only explicitly configured network aliases.

### Package dependencies and GPU compatibility

Replace removed `apt-key` uses with repository-specific keyrings as documented
in `apt-secure(8)`. Ubuntu 25.10 removes `wget`, `screen`, `byobu`,
`cloud-guest-utils`, and `dirmngr` from the default server seed; declare these
dependencies explicitly where needed. Declare `pollinate` if required on Ubuntu
26.10 cloud images and `xxd` if required on minimal images.

The NVIDIA 595 and 610 series, including server variants, upgrade to 615 through
transitional DKMS and prebuilt module packages. The 615 series requires Turing
or newer GPUs and ships open kernel modules via `nvidia-driver-615-open` and
`nvidia-driver-615-server-open`; the 580 series offers both module variants.

## Frequently used configuration and features

### APT diagnostics and repository selection

APT 3.1 defaults to the new dependency solver. Use `apt why PACKAGE` to see why
APT installed a package and `apt why-not PACKAGE` to see why it could not install
one. `Include` permits only listed packages from a repository; `Exclude` prevents
listed packages from being sourced there. For example, add
`Include: example-agent` to an existing deb822 `.sources` stanza to restrict that
source to `example-agent`. Use the Ubuntu package snapshot service to retrieve
a package version no longer in the current archive; the guide is linked in
[upgrades and packaging](references/upgrades-packaging.md).

### Offline autoinstall and cloud-init datasource declarations

To continue installing from local media when the APT mirror is inaccessible,
set this in the autoinstall configuration:

```yaml
apt:
  fallback: offline-install
```

cloud-init 25.3 disables itself on non-x86 systems unless early boot declares a
known datasource through DMI, kernel parameters, filesystem configuration, or
environment files. Custom images should declare the datasource so provisioning
can install SSH keys and apply other instance configuration.

### Network readiness and search domains

Netplan 1.1 configures `systemd-networkd-wait-online` to wait for link-local
addresses and one routable interface. For Raspberry Pi server provisioning
needing connectivity at first boot, set `optional: false` on at least one
interface in `network-config` on the boot partition. On Pi server images affected
by the first-boot `wlan0` issue, run `sudo netplan apply` after boot and use
another connection for cloud-init tasks needing first-boot network access.

Ubuntu 24.10 no longer applies DHCP search domains by default; restore them with
`UseDomains=true` in the applicable `systemd-networkd` configuration. Ubuntu
25.04 cloud images enable them with that setting in
`/etc/systemd/networkd.conf.d/50-cloudimg-settings.conf`.

### Chrony and Network Time Security

New Ubuntu 25.10 installations use Chrony in place of `systemd-timesyncd`. On an
upgraded system, migrate with
`sudo apt-mark auto systemd-timesyncd && sudo apt install chrony`.
The NTS default sources require TCP 4460 for key exchange and UDP 123 for NTP.
If the network cannot reach the NTS service, switch to the listed plain NTP
servers in `/etc/chrony/sources.d/ubuntu-ntp-pools.sources` or restore the previous
source file. See [networking and security](references/networking-security.md).

### Identity and cloud provisioning

The new authd Entra ID flow supports password and MFA sign-in across the desktop,
terminal, SSH, and Polkit, or passwordless sign-in with FIDO2 keys, Microsoft
Authenticator, or Temporary Access Passes. ADSys can enroll machine certificates
directly against Active Directory Certificate Services over LDAP and MS-ICPR.
Add `--online` to `adsysctl certificate verify` for a best-effort revocation check.

cloud-init's NetworkManager renderer supports `route-metric`; Azure provisioning
can disable `set-name` and use the experimental `skip_ready_report` option.
OpenNebula supports `SEARCH_DOMAIN` and `ETHx_ROUTES`, and cloud-init 26.2 runs
Jinja user-data rendering in a sandbox.

### Desktop access and local dictation

GNOME 51 Remote Desktop supports remote smartcards and Kerberos authentication;
Remote Login supports SSH servers using socket activation. Use a password for
initial GNOME sign-in; fingerprint authentication is limited to unlocking an
existing session. GNOME Settings drops support for joining WEP networks.
Myna is an optional technology preview for local speech-to-text on Ubuntu
Desktop: hold its configurable push-to-talk key to dictate into the focused app.
The system-level Ubuntu Insights opt-out overrides individual opt-ins to system
report collection; set it in Settings or through the CLI with sufficient privileges.
