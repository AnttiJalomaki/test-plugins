---
name: rhel-knowledge-patch
description: RHEL
version: "10.2"
license: MIT
metadata:
  author: Nevaberry
---


# RHEL compatibility guidance

Use this skill when installing, upgrading, configuring, automating, or
troubleshooting RHEL. Load the relevant topic reference for complete syntax,
defaults, migration conditions, and support boundaries. Release-specific
guidance in the references retains its attribution and preview status.

## Reference index

| Reference | Topics |
| --- | --- |
| [Compatibility, lifecycle, and support](references/compatibility-lifecycle-and-support.md) | Leapp paths, hardware requirements, registration, EUS, Satellite cloning, release errata and kernels |
| [Installation and image mode](references/installation-and-image-mode.md) | Anaconda, Kickstart, RDP, Flatpak, Image Builder, bootc, partitioning, soft reboots |
| [Packages, runtimes, and development](references/packages-runtimes-and-development.md) | DNF, RPM, repository metadata, compilers, debugging, language stacks, databases |
| [Security and compliance](references/security-and-compliance.md) | FIPS, crypto policies, providers, certificates, OpenSSH, SELinux, Audit, fapolicyd, Clevis, Keylime |
| [Networking](references/networking.md) | DNS over TLS, NetworkManager, Nmstate, routing, IPsec, nftables, firewalld, AF_VSOCK |
| [Kernel, storage, and hardware](references/kernel-storage-and-hardware.md) | Kernel options, crash dumps, NVMe, multipath, LVM, RAID, XFS, snapshots, drivers |
| [Identity and directory services](references/identity-and-directory-services.md) | IdM, Directory Server, SSSD, authselect, Kerberos, Active Directory, Samba |
| [Clustering and system roles](references/clustering-and-system-roles.md) | pcs, Pacemaker, fencing, resource agents, HA exports, Ansible role inputs |
| [System services and operations](references/system-services-and-operations.md) | systemd, mail, printing, time, logs, recovery media, sos, metrics, Cockpit, MCP |
| [Virtualization and cloud](references/virtualization-and-cloud.md) | Cloud networking, guest boot, migration, libvirt, firmware, confidential virtualization |
| [Containers](references/containers.md) | Podman, runtime and database migration, Containerfiles, networking, Quadlet, OCI artifacts, signatures |

## Upgrade blockers and removed interfaces

For a 9.8-to-10.2 Leapp upgrade, supported platforms are x86-64-v3,
ARMv8.0-A, POWER10 or later, and IBM z15 or LinuxONE III or later.
RHEL 10.0 also requires POWER10 or later on little-endian `ppc64le`,
including its supported upgrade from RHEL 9.6. A RHEL 8 system needs two
major-version upgrades with RHEL 9 as the intermediate release.

RHEL 10 cannot mount XFS V4 filesystems. Back up files, create an XFS V5
filesystem, and restore the files. Migrate NVMe over RDMA or Fibre Channel
from DM Multipath to native multipathing before an upgrade; native NVMe
multipathing is always enabled and `nvme_core.multipath` was removed.

RHEL 10 removes i686 multilib linking. Rebuild applications built with an
older TBB for the shipped library. On `ppc64le`, the IEEE 128-bit
`long double` ABI is incompatible with RHEL 8 and older builds.

The Resilient Storage Add-On, including GFS2, is unsupported on RHEL 10
hosts. A RHEL 10 control node can still use the `gfs2` role to configure
GFS2 and associated Pacemaker resources on a RHEL 9 cluster.

## Installer and package migrations

RHEL 10 distributes no modular AppStream content. Use `dnf install` with
RPM package names and replace module references in Kickstart `%packages`.
Convert existing `teamd` configurations to bonds before upgrading because
`teamd` and `libteam` were removed.

- Replace `auth` and `authconfig` with `authselect`.
- Replace `timezone --isUtc` with `timezone --utc`; move NTP configuration
  to `timesource --ntp-server` or `timesource --ntp-disable`.
- Replace `%packages` options `--excludeWeakdeps` and `--instLangs` with
  `--exclude-weakdeps` and `--inst-langs`.
- Replace `network --teamslaves` and `--teamconfig` with `--bondslaves` and
  `--bondopts` when converting teams to bonds.
- Remove `logging --level` and `%anaconda`, including `pwpolicy`; use
  Anaconda configuration or boot arguments for installer settings.

Use `inst.rdp` with `inst.rdp.username` and `inst.rdp.password` for remote
graphical installation; `inst.vnc`, `inst.vncpassword`, and `inst.vncconnect`
were removed. On 10.2, Kickstart can use
`rdp --username installer --password <password>`; both options are optional.
The 10.1 `boot.iso` no longer includes `gdisk`; use `parted` for GPT operations
in scripts running directly from that ISO.

`subscription-manager status` reports registration status only. With
`rhc connect`, content access, analytics, and remote management default on;
select features with `--enable-feature` and `--disable-feature` and inspect
enablement with `--format json`.

## Security and identity migrations

Set `fips=1` on the kernel command line during installation and read
`/proc/sys/crypto/fips_enabled` for runtime status. `fips-mode-setup` and
`/etc/system-fips` were removed. For bootable container images, install
`crypto-policies-scripts`, run `update-crypto-policies --no-reload --set FIPS`,
and include `kargs = ["fips=1"]` in a file under `/usr/lib/bootc/kargs.d/` when
building a bootable disk image. For Anaconda, also pass `fips=1` at installer
boot. Perform that build on a host with FIPS disabled: the policy command
can fail on a FIPS-enabled Podman build host.

Install `pkcs11-provider` in place of `openssl-pkcs11`. OpenSSL keeps ENGINE
symbols for existing binaries but removes `engine.h` and defines
`OPENSSL_NO_ENGINE` for builds. Application support varies: in 10.0,
Nginx lacks provider-based PKCS #11 and TPM support; 10.1 restores
`wpa_supplicant` EAP-TLS with PKCS #11 URIs through `pkcs11-provider`.

OpenSSL 3.5 replaces deprecated `oqsprovider` and `liboqs` for new deployments.
Convert private keys generated in the old pre-standard format with
`openssl pkcs8 -in old-private.pem -nocrypt -topk8 -out standard-private.pem`.
In 10.2, `FUTURE` permits only hybrid ML-KEM key exchange: hosts using it
cannot reach the RHEL CDN, and Java clients cannot connect to TLS servers
using that policy.

Apply `RHBA-2026:3809` before changing an NSS database password when the
database contains ML-DSA keys. Seeds lost during earlier password changes
are unrecoverable. RPM and DNF accept a package with at least one valid,
trusted signature and zero invalid signatures even when another signature
is `NOTTRUSTED`.

Move manual PAM and `/etc/nsswitch.conf` changes into a custom authselect
profile or run `authselect opt-out`; the next managed `authselect` call can
overwrite manual edits without a force flag. New Directory Server instances
require LMDB; migrate existing BDB instances by LDIF export/import into a new
LMDB instance or by replication.

## Container, cluster, and service migrations

RHEL 10 uses `crun` and removes `runc`. Change Podman's configured
`network_backend = "cni"` to `"netavark"` or unset it, then recreate CNI-backed
containers and networks. Rootless Podman defaults to `pasta`;
`slirp4netns` is deprecated.

Podman 5.8 attempts BoltDB-to-SQLite migration on reboot. If it cannot
complete, use `podman system migrate --migrate-db` before moving to Podman 6,
which drops BoltDB support. `podman pod inspect` returns a JSON array even
for one pod; read `.[0]` in single-pod scripts.

Inspect the CIB's `validate-with` using `pcs cluster cib` before upgrading.
Use `Promoted` and `Unpromoted` instead of `master` and `slave`, and run
`pcs cluster cib-upgrade` to split legacy multi-rule location constraints.
In 10.2, stop running unmanaged resources before `pcs resource delete`;
`--no-stop` replaces deprecated `--force` use for skipping resource stopping.

Convert Postfix Berkeley DB maps such as `hash:` to LMDB before relying on
them after an upgrade. Migrate ISC DHCP servers to Kea and use NetworkManager's
internal DHCP client in place of `dhclient`. Migrate deprecated `ftp`, `lftp`,
and `vsftpd` workflows to OpenSSH `sftp` or WebDAV.

## Package and application troubleshooting

For a transaction unable to resolve a package's file-path dependency, retry
with `--setopt=optional_metadata_types=filelists` or add `filelists` to
`optional_metadata_types` in `/etc/dnf/dnf.conf`. DNF otherwise skips filelists
by default and loads it automatically for file-related arguments.

`exclude_from_weak_autodetect` defaults to `true`: DNF, PackageKit, and
microdnf install newly recommended packages on upgrade while leaving
previously unmet weak dependencies alone. Set
`exclude_from_weak_autodetect=False` in `/etc/dnf/dnf.conf` for prior behavior.

PostgreSQL 18 new clusters enable data-page checksums by default; match source
and target settings before `pg_upgrade`. Remove `innodb_defragment` for
MariaDB 11.8 and account for the SELinux enforcement issue blocking Galera
replication after a 10.11-to-11.8 upgrade.

The `nodejs22` and `nodejs24` builds inherit host FIPS mode and crypto policy
through system OpenSSL. Remove `--enable-fips` and `--force-fips` from launchers;
either flag causes the process to exit with an error.

## Image, network, and storage operations

Use `bootc upgrade --download-only` to stage an update that stays inactive
across reboots; `bootc upgrade --from-downloaded` selects that exact staged
update without checking the registry again. A soft reboot can switch to a
staged image-mode deployment if available; use a full reboot for kernel,
kpatch, or firmware initialization changes.

The Image Builder web console app and `image-builder-cli` can create bootable
containers and disk images; the CLI can create stateless PXE images running
in RAM. `bootc-image-builder` is deprecated but remains supported for the
RHEL 10 lifecycle. With composefs enabled on the generic base, set the root
filesystem size in the image because `cloud-init` can skip growing it.

Set `StrictForwardPorts=yes` in `firewalld.conf` to require authorization of
forwarded ports. The default is `no`; strict mode requires explicit firewalld
forwarding for container-published ports. Migrate IP sets to native nftables
sets because deprecated `ipset` receives only critical fixes during RHEL 10.

On x86_64, `kdumpctl setup-crypttab` passes the LUKS volume key to the crash
kernel for writing `vmcore` to encrypted storage. `lvconvert --repair /dev/VG/LV`
can reintegrate temporarily missing RAID4, RAID5, or RAID6 devices after they
reappear. Unmount the filesystem and deactivate the volume before repairing it.

## Identity, automation, and preview boundaries

After deploying renewed Directory Server certificates, run
`dsconf <instance> config refresh-certs` to activate them for new TLS
connections. Existing connections generally stay open, but clients may close
them if the CA changed. Export and reapply SSH public keys for users and ID
overrides separately from `ipa-migrate`; use `ipa user-mod --sshpubkey` for users.

For Ansible SSH-password connections, explicitly install `sshpass` on the
control node; the `ansible-core` RPM does not pull it in. For new cluster
automation, use `pcs status wait` followed by `pcs status query resource`
commands to wait for the CIB to settle and check resource state, replacing
most uses of per-command `--wait`.

Host and installation DNS over TLS is generally available in 10.1;
IdM-integrated DoT has its own Technology Preview status. The `io_uring`
interface is supported in 10.2 and was a Technology Preview in 10.0.
The bootc Kickstart command is a Technology Preview limited to standard mount
layouts on one storage device. The RHEL MCP server is a Developer Preview
exposing troubleshooting context, including logs and performance data.
