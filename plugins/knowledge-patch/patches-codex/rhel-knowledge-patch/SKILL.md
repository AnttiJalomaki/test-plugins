---
name: rhel-knowledge-patch
description: RHEL
version: "10.2"
license: MIT
metadata:
  author: Nevaberry
---


# RHEL Knowledge Patch

Load this skill when installing, upgrading, administering, developing for,
or troubleshooting RHEL. Start with the relevant topic reference for full
commands, configuration details, exceptions, and support status.

## Reference index

| Reference | Topics |
| --- | --- |
| [Compatibility, lifecycle, and support](references/compatibility-lifecycle-and-support.md) | Leapp paths, hardware requirements, registration, EUS, Satellite, release dates and kernels |
| [Installation and image mode](references/installation-and-image-mode.md) | Anaconda, Kickstart, RDP, Flatpak, Image Builder, bootc, partitioning and staged updates |
| [Packages, runtimes, and development](references/packages-runtimes-and-development.md) | DNF, RPM, repositories, compilers, language stacks and database upgrades |
| [Security and compliance](references/security-and-compliance.md) | FIPS, crypto policies, post-quantum migration, PKCS #11, SSH, SELinux, Audit, attestation and compliance |
| [Networking](references/networking.md) | DNS over TLS, NetworkManager, Nmstate, nftables, IPsec, routing and socket namespaces |
| [Kernel, storage, and hardware](references/kernel-storage-and-hardware.md) | Kernel options, crash dumps, multipath, NVMe, LVM, RAID, filesystems and snapshots |
| [Clustering and system roles](references/clustering-and-system-roles.md) | Pacemaker, pcs, fencing, resource agents and system-role configuration |
| [Identity and directory services](references/identity-and-directory-services.md) | authselect, SSSD, IdM, Active Directory, Directory Server, Kerberos and Samba |
| [System services and operations](references/system-services-and-operations.md) | Service replacements, Postfix, printing, time, ReaR, logs, metrics, sos and Cockpit |
| [Virtualization and cloud](references/virtualization-and-cloud.md) | Cloud networking, guest boot, migration, confidential guests, libvirt and passt |
| [Containers](references/containers.md) | Podman migrations, Containerfiles, Quadlet, image pulls, signatures and API compatibility |

## Upgrade and installation migrations

For a RHEL 8 system, perform two major-version upgrades with RHEL 9 as the
intermediate release. The Leapp path from 9.8 to 10.2 supports x86-64-v3,
ARMv8.0-A, POWER10 or later, and IBM z15 or LinuxONE III or later.
The `analysis`, `remediate`, and `upgrade` Ansible roles automate upgrade phases.

On RHEL 9.6, convert legacy `ifcfg` profiles created by `cloud-init` to
NetworkManager keyfiles before upgrading. Before rebooting an ESXi guest
during the 9.6 to 10.0 upgrade, remove `disable_vmware_customization` from
`/etc/cloud/cloud.cfg` to work around network configuration being rewritten.

RHEL 10 distributes no modular AppStream content. Use `dnf install` with
RPM package names and replace module references in Kickstart `%packages`.
Convert existing `teamd` configurations to bonds before upgrading;
`teamd` and `libteam` were removed.

Use `inst.rdp`, `inst.rdp.username`, and `inst.rdp.password` for remote
graphical installation. The `inst.vnc`, `inst.vncpassword`, and
`inst.vncconnect` boot options were removed.

In Kickstart, replace `auth` and `authconfig` with `authselect`,
`timezone --isUtc` with `timezone --utc`, and move NTP configuration to
`timesource --ntp-server` or `timesource --ntp-disable`.
Put `iscsi` before an `ignoredisk` command that references the attached disk.
Use `parted` for GPT operations from the RHEL 10.1 `boot.iso`, which no
longer includes `gdisk`.

## Security migrations and compatibility failures

Set `fips=1` on the kernel command line during installation and read
`/proc/sys/crypto/fips_enabled` for runtime status. The `fips-mode-setup`
command and `/etc/system-fips` indicator were removed.

Install `pkcs11-provider` in place of `openssl-pkcs11`. OpenSSL retains
ENGINE symbols for existing binaries but removes `engine.h` and defines
`OPENSSL_NO_ENGINE` for builds. Nginx lacks provider-based PKCS #11 and TPM
support in 10.0; `wpa_supplicant` restores PKCS #11 EAP-TLS through the
provider in 10.1.

For direct truststore consumers on 10.0, use `/etc/pki/ca-trust/extracted`.
The PEM bundles under `/etc/pki/tls` and `/etc/ssl` are available again on 10.2.
Set private SSH host keys to mode `0600` and remove dependencies on the
deleted `ssh_keys` group.

In 10.2, `FUTURE` permits only hybrid ML-KEM key exchange. Hosts using this
policy cannot reach the RHEL CDN, and Java clients cannot connect to TLS
servers using it. In 10.1, predefined policies enable post-quantum algorithms;
`update-crypto-policies --set DEFAULT:NO-PQ` opts out under the default policy.

Apply `RHBA-2026:3809` before changing an NSS database password when the
database contains ML-DSA keys. Seeds lost during earlier password changes
are unrecoverable. For OpenSSL private keys generated in the old pre-standard
format, use the conversion command in the security reference.

In 10.1, Ansible `rpm_key` fails on the OpenPGP v6 release key because its
GnuPG backend cannot read that key. In 10.2, RPM and DNF accept a package
with at least one valid, trusted signature and zero invalid signatures,
even when another signature is reported as `NOTTRUSTED`.

## Storage, kernel, and service removals

RHEL 10 cannot mount XFS V4 filesystems. Back up files, create an XFS V5
filesystem, and restore them. Avoid XFS `zoned` for RHEL deployments:
the kernel lacks the required realtime subvolume support, so mounts might fail.

Native NVMe multipathing is always enabled and `nvme_core.multipath` was
removed. Migrate NVMe over RDMA or Fibre Channel from DM Multipath to
native multipathing before an upgrade. Use `multipathd reconfigure all`
when every device needs reloading; normal reloads update only changed devices.

Use `kexec_file_load` in place of the removed `kexec_load` on all architectures.
For vmcore kernel-log extraction on kernels 5.10 and later, use
`makedumpfile --dump-dmesg vmcore dmesg.txt` in place of `crash --log`.
Replace `microcode.force_minrev=` with the `force_minrev` option of `microcode=`.

Migrate ISC DHCP servers to Kea and use NetworkManager's internal DHCP
client in place of `dhclient`. Convert Postfix Berkeley DB maps to LMDB.
RHEL 10 deprecates `ftp`, `lftp`, and `vsftpd` for a future major-release
removal; migrate file transfers to OpenSSH `sftp` or WebDAV.

## Identity and automation migrations

On an authselect-managed system, the next `authselect` call can overwrite
manual edits to `/etc/nsswitch.conf` and the shared PAM profiles without a
force flag. Move site changes into a custom profile or run `authselect opt-out`.
The SSSD `files` provider was
removed; use its proxy provider for local accounts requiring SSSD-managed
authentication or session recording.

New Directory Server instances require LMDB. Migrate BDB instances through
LDIF export/import into a new LMDB instance or through replication.
Export and reapply SSH public keys for users and ID overrides separately
from `ipa-migrate`; use `ipa user-mod --sshpubkey` for user entries.

Move the deprecated `sshd` system-role variable to `sshd_config`.
For Ansible SSH password authentication, install `sshpass` explicitly on
the control node; the `ansible-core` RPM does not pull it in.

In 10.2, stop running unmanaged resources before `pcs resource delete`.
Use `--no-stop` in place of the deprecated `--force` usage for skipping
resource stops. Inspect `validate-with` using `pcs cluster cib` before a
Pacemaker upgrade; the clustering reference details schema conversion.

## Container, runtime, and image-tool migrations

RHEL 10 uses `crun` and removes `runc`. Change Podman's configured
`network_backend = "cni"` to `"netavark"` or unset it, then recreate CNI-backed
containers and networks. Rootless Podman defaults to `pasta`;
`slirp4netns` is deprecated.

Podman 5.8 attempts to migrate BoltDB state to SQLite on reboot. If it
cannot complete, use `podman system migrate --migrate-db` before moving
to Podman 6, which drops BoltDB support.

`podman pod inspect` returns a JSON array even for one pod; update scripts
to read `.[0]` for a single pod. `RUN` changes under Containerfile `VOLUME`
paths persist by default. Use `--compat-volumes` with `podman build`,
`buildah build`, or `podman farm build` for the former behavior.

The `nodejs22` and `nodejs24` builds inherit host FIPS mode and crypto policy
through system OpenSSL. Remove `--enable-fips` and `--force-fips` from
launchers because either flag causes an error exit.
Match PostgreSQL source and target checksum settings before `pg_upgrade`:
new PostgreSQL 18 clusters enable data-page checksums by default.

In 10.2, the Image Builder web console app and `image-builder-cli` can
create bootable containers and disk images. `bootc-image-builder` is
deprecated and remains supported for the RHEL 10 lifecycle.

## Package and image operations

If DNF cannot resolve a package's file-path dependency, retry with
`--setopt=optional_metadata_types=filelists` or add `filelists` to
`optional_metadata_types` in `/etc/dnf/dnf.conf`.
Include `/usr/lib/sysimage/rpm` when snapshotting package state.

For bootc, `dnf install --transient make` performs a temporary transaction
without first unlocking `/usr`. Its `/usr` changes disappear at reboot,
and `/usr` remains read-only to other processes during the transaction.

Use `bootc upgrade --download-only` to stage an update that remains
inactive across reboots. Use `bootc upgrade --from-downloaded` to select
that exact update without checking the registry again.
A soft reboot can switch to a staged image-mode deployment; use a full
reboot for kernel, kpatch, or firmware initialization changes.

## Networking, observability, and guest operations

Set `StrictForwardPorts=yes` in `firewalld.conf` to require authorization
of forwarded ports; the default is `no`. In strict mode, container-published
ports require explicit firewalld forwarding.
Migrate IP sets to native nftables sets: `ipset` receives only critical
fixes during the RHEL 10 lifecycle.

On x86_64, `kdumpctl setup-crypttab` passes the LUKS volume key to the
crash kernel so it can write `vmcore` to encrypted storage.
After renewing Directory Server certificates, run
`dsconf <instance> config refresh-certs` to activate them for new TLS
connections. Existing connections are generally kept open, but clients
may close them if the CA changed.

`pmdaopentelemetry` ingests OTLP JSON from HTTP endpoints, files, or scripts;
`pcp2opentelemetry` exports live or archived metrics. Request `/metrics`
from `pmproxy` with `Accept: application/json` for `resourceMetrics` JSON.
Set `migrate_tls_priority` in `/etc/libvirt/qemu.conf` if the default TLS
priority causes live migration compatibility problems.

## Preview support boundaries

Host and installation DNS over TLS is generally available in 10.1;
IdM-integrated DoT retains its own Technology Preview status.
The `io_uring` interface is supported in 10.2 after its Technology Preview
status in 10.0. General-purpose kernel TLS and NVMe/TCP encryption with
TLS pre-shared keys have Technology Preview guidance in the references.

The bootc Kickstart command is a Technology Preview limited to standard
mount layouts on one storage device. Podman OCI artifacts and partial
pulls of `zstd:chunked` images are Technology Previews.
The RHEL MCP server is a Developer Preview exposing system troubleshooting
context, including logs and performance data, to MCP clients.
