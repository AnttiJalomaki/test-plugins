---
name: centos-stream-knowledge-patch
description: CentOS Stream
version: "10.0"
license: MIT
metadata:
  author: Nevaberry
---


# CentOS Stream knowledge patch

Load this skill when installing, upgrading, packaging, or administering CentOS Stream,
or when working with the RHEL-specific compatibility guidance indexed below.
Use the topic references for complete commands, conditions, and product qualifications.

## Reference index

| Reference | Topics |
| --- | --- |
| [Platform, installation, and upgrades](references/platform-installation-upgrades.md) | Leapp, hardware requirements, Anaconda, Kickstart, Secure Boot, control nodes |
| [Containers and image mode](references/containers-image-mode.md) | Podman, Quadlet, Image Builder, bootc, Edge, OSTree, container images |
| [Networking](references/networking.md) | NetworkManager, Nmstate, IPsec, routing, firewalls, DNS, sockets, NICs |
| [Packages, runtimes, and development](references/packages-runtimes-development.md) | AppStream, DNF, RPM, signing, compilers, ABI, glibc, diagnostics |
| [Security, identity, and cryptography](references/security-identity-crypto.md) | FIPS, TLS, SSH, SELinux, authentication, IdM, SSSD, Directory Server |
| [Services, HA, observability, and desktop](references/services-ha-observability-desktop.md) | Databases, web services, Pacemaker, PCP, Grafana, time, Cockpit, printing |
| [Storage, kernel, and hardware](references/storage-kernel-hardware.md) | Filesystems, LUKS, NVMe, multipath, snapshots, crash dumps, kernel tuning |
| [Virtualization](references/virtualization.md) | Guest compatibility, libvirt, secrets, Hyper-V, live migration, SCSI reservations |
| [Project ecosystem](references/project-ecosystem.md) | Distribution and AppStream maintenance, Pagure, RDO |

## Breaking changes and deprecations

### Package selection and installation

- On CentOS Stream 10, select alternate software versions by RPM package name and
  update provisioning scripts that use `dnf module` to select versions.
- For RHEL 10 remote graphical installation, use `inst.rdp`, optionally with
  `inst.rdp.username` and `inst.rdp.password`. Replace `inst.gpt` with `inst.disklabel=gpt`.
- In RHEL 10 Kickstart, replace `auth` or `authconfig` with `authselect` and
  `--isUtc` with `timezone --utc`. Use `timesource --ntp-server ntp.example.org`
  or `timesource --ntp-disable` in place of the old NTP options.
- RHEL 10 removes the Anaconda Security Policy spoke and `%addon com_redhat_oscap`.
  Use Kickstart hardening or Image Builder for hardened installations.
- For RHEL 10 adoption, install `cockpit-image-builder` in place of `cockpit-composer`; select `qcow2`
  for OpenStack instead of the removed on-premises `openstack` image type.
  Public images use predictable interface names; audit assumptions about `eth0`.

### Filesystems and network provisioning

- Before upgrading to RHEL 10, migrate data off GFS2. The Resilient Storage Add-On,
  including GFS2 support, is removed. Update provisioning that obtained `sbd`
  from the Resilient Storage or High Availability repository to use AppStream.
- RHEL 10 cannot mount XFS v4. Back up while it is mountable, create XFS v5, and
  restore the data. `mkfs.xfs` requires at least 300 MB; use ext4 below that size.
- RHEL 10 always enables native NVMe multipath and removes `nvme_core.multipath`.
  Migrate NVMe over RDMA or Fibre Channel away from DM Multipath before upgrading.
- For RHEL 10 adoption, convert ifcfg profiles under `/etc/sysconfig/network-scripts/`
  to keyfiles under `/etc/NetworkManager/system-connections/` before upgrading.
  Replace teams with bonds and set `dhcp=internal` if configuration selected `dhclient`.
- RHEL 10 removes `nscd`: install and enable `systemd-resolved` for DNS caching,
  or use SSSD for other name-service caching.

### Container migrations

- RHEL 10 removes `runc` and defaults to `crun`. Switch existing containers with
  `podman system migrate --new-runtime=crun`.
- For RHEL 10 adoption, remove and recreate CNI-backed containers; unset `network_backend` or set
  `network_backend = "netavark"` in `containers.conf`. Rootless networking defaults
  to `pasta`, and `slirp4netns` is deprecated.
- On RHEL 10.2, Podman 5.8.2 attempts BoltDB-to-SQLite migration at reboot, including with Quadlets.
  You can run `podman system migrate --migrate-db` explicitly before Podman 6 removes BoltDB support.
  Enable `podman-restart.service` for `unless-stopped` containers to restart after reboot.
- Use bootable container images for RHEL 10 Edge artifacts and revise provisioning
  flows that depended on the removed Ignition.

### Cryptography and identity

- RHEL 10 removes `fips-mode-setup` and `/etc/system-fips`. Pass `fips=1` on the
  installer kernel command line; check `/proc/sys/crypto/fips_enabled` for running mode.
- In RHEL 10, `DEFAULT` disables static RSA TLS key exchange; a custom subpolicy
  or `LEGACY` can restore it. The `SHA1` subpolicy is removed. Legacy OpenSSL TLS peers
  needing SHA-1 require both `LEGACY` and an application cipher string or custom
  policy with `@SECLEVEL=0`.
- In RHEL 10.2, `FUTURE` permits only hybrid ML-KEM key exchange. TLS connections
  to the distribution CDN fail, as do Java TLS connections without a shared hybrid group.
- For RHEL 10 adoption, keep PAM/NSS changes in a custom `authselect` profile or
  take ownership with `authselect opt-out`; reapplying a managed profile overwrites
  direct edits without prompting.
- RHEL 10 removes the SSSD files provider. For local accounts needing smart-card
  authentication or session recording, use the SSSD proxy provider.
- A RHEL 10 replica in FIPS mode cannot join a deployment whose Kerberos master
  key uses AES HMAC-SHA1. Domains initialized on RHEL 8.6 or earlier can retain
  that key after server upgrades.
- On RHEL 9.8, `ipa-migrate` omits SSH public keys from users and ID overrides. Export with
  `ipa user-find --all` or `ldapsearch` and reapply to corresponding destination entries.

### Services, clusters, and guests

- RHEL 10 defaults Postfix to LMDB and removes `libdb`; convert Berkeley DB maps
  before upgrading, including maps referenced with `hash:`.
- On RHEL 10.2, MariaDB 11.8 is installed as `mariadb11.8-server`, defaults to
  `utf8mb4`, and drops `innodb_defragment`. Enforcing SELinux blocks Galera
  replication after an upgrade from 10.11 to 11.8.
- On RHEL 10.2, PostgreSQL 18 enables page checksums by default. For an upgrade from a cluster
  without checksums, enable them on the source first or initialize the target with
  checksums disabled to match.
- RHEL 10 removes the standalone `pcsd` web UI; install `cockpit-ha-cluster`.
  Use `pcs cluster cib-upgrade` for configurations with multiple top-level location rules.
- Before moving a `pc-i440fx-rhel7.6` guest to RHEL 10, inspect it with
  `virsh dumpxml VM`; use `virsh edit VM` to select `pc-i440fx-rhel10.0` where available.
  The old type cannot boot on RHEL 10, and the i440fx family is deprecated.
- For RHEL 10 adoption, the SSH-based Cockpit host switcher is deprecated and disabled by default.
  Use direct web-console login or the Cockpit Client Flatpak, or temporarily retain
  it with `AllowMultiHost=yes` in `[WebService]` in `cockpit.conf`.

## Package and build operations

### Repository access and signatures

- For RHEL 10.2 EUS repositories, set `releasever` to a specific EUS minor release
  in `/etc/dnf/vars/releasever`, disable standard repository IDs, and enable their
  EUS counterparts. A major-only release yields a 404 for EUS metadata.
- On RHEL 10.2, a direct local RPM file argument bypasses DNF `versionlock`. To enforce locks,
  index the directory with `createrepo_c`, enable it as a repository, and install by name.
- On RHEL 10, if a package's filepath dependency fails to resolve, retry with
  `dnf --setopt=optional_metadata_types=filelists install PACKAGE`, or configure
  `optional_metadata_types=filelists` in `/etc/dnf/dnf.conf`.
- On RHEL 10.2, RPM and DNF tolerate `NOTTRUSTED` signatures if at least one signature is
  valid and trusted and none is invalid. With Sequoia, keys disallowed by system
  crypto policy can abort certificate-bundle import; remove them before importing.

### RPM and compiler compatibility

- On RHEL 10, every `%patch` invocation must specify patch numbers, such as `%patch -P1 -P2`
  or `%patch 1 2`. `%autopatch 1 4 6` applies only those patches; `%patchN` is deprecated.
- On RHEL 10, successful RPM builds remove `%_builddir` by default. Pass `rpmbuild --noclean`
  when tooling needs the build tree afterward.
- On RHEL 10 Power, GCC uses IEEE binary128 for `long double`. Rebuild older
  libraries and consumers together when their binary interfaces pass these values;
  RHEL 8 and earlier used the incompatible double-double ABI.
- For LLVM 21 on RHEL 10.2, replace `nocapture` with `captures(none)`. Emit instructions for removed
  constant expressions such as `mul`, and use `callbr` for inline assembly with labels.

## Frequently used installation and administration features

### Upgrade paths and image updates

- Leapp supports an in-place upgrade to RHEL 10.2 from RHEL 9.8 on x86-64-v3, ARMv8.0-A, POWER10 or later,
  or Z z15 or LinuxONE III or later. Upgrade RHEL 8 through RHEL 9 first.
  The `analysis`, `remediate`, and `upgrade` Ansible roles automate the phases.
- Leapp supports an in-place upgrade to RHEL 9.8 from RHEL 8.10 on x86-64-v2, ARMv8.0-A, POWER9 or later,
  and Z z14 or LinuxONE II or later, including SAP HANA systems.
  Upgrade RHEL 7 through RHEL 8 first.
- On RHEL 10.2, Image Builder in the web console or `image-builder-cli` creates
  bootable containers and disk images, replacing deprecated `bootc-image-builder`.
  The CLI also builds stateless PXE images for nodes running entirely in RAM.
- On RHEL 10.2, `bootc upgrade --download-only` stages an update and locks finalization across
  reboots. `bootc upgrade --from-downloaded` applies it without checking for a newer
  image; `bootc upgrade` also checks the registry.
- The RHEL 10.2 `bootc` Kickstart command is a Technology Preview that provisions
  the image and sets up the boot loader. Use a standard single-device partition layout.

### Security and storage controls

- In RHEL 10.2, set `CanonicalMatchUser yes` in `sshd_config` to match account-database
  names for `Match User`, so AD aliases and capitalization follow the same restrictions.
- On RHEL 10.2, set `GSSAPIDelegatedCredentials no` in `sshd_config` to reject delegated credentials;
  the server defaults to `yes`.
- On RHEL 10.2, `clevis-pin-tpm2` rejects unknown JSON field names at encryption time.
  Correct provisioning typos such as `pcrs_ids` to `pcr_ids`.
- On RHEL 10.2, `restorecon -c PATH` relabels, prints the count, and returns zero only when it
  relabels at least one file. Use `setfiles -A` when memory is constrained and skipping
  hard-link context conflict tracking is acceptable.
- On RHEL 10.2 x86_64, run `kdumpctl setup-crypttab` so the crash kernel can reuse
  the LUKS volume key when saving `vmcore` to encrypted storage.
- On RHEL 9.8, `kdump` cannot start on AArch64 with Secure Boot enabled and also
  fails on Azure confidential VMs with UKI enabled through `kernel-uki-virt` and
  `kernel-modules-core`.

### Networking, observability, and lifecycle

- On RHEL 10.2, nftables flowtables and netdev base chains can name absent interfaces
  or use a suffix wildcard. Hooks stay inactive until a matching device appears;
  `nft list hooks` shows current bindings.
- On RHEL 10.2, `pmdaopentelemetry` ingests OTLP JSON into PCP; `pcp2opentelemetry` exports live
  or archived metrics. Request `/metrics` from `pmproxy` with
  `Accept: application/json` for OpenTelemetry `resourceMetrics`.
- On RHEL 10.2, renewed Directory Server certificates can be activated for new TLS connections
  with `dsconf INSTANCE config refresh-certs`, without restarting `dirsrv`.
  If the CA changes, existing LDAPS clients can disconnect with `SERVER_DOWN`.
- Some CentOS Stream 10 AppStream packages end maintenance before the distribution.
  Check runtime and database dates in the
  [RHEL 10 Application Stream lifecycle schedule](https://access.redhat.com/support/policy/updates/rhel-app-streams-life-cycle).
