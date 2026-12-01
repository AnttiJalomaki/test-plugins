---
name: centos-stream-knowledge-patch
description: CentOS Stream
version: "10.0"
license: MIT
metadata:
  author: Nevaberry
---


# CentOS Stream compatibility guidance

Load this skill when installing, upgrading, packaging, or administering CentOS
Stream, or working with the RHEL-specific workflows in the references.
Use the product and release labels beside each reference item to select the
applicable guidance. The quick references below highlight migration changes
and common operations; the topic files contain the full details and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Platform, installation, and upgrades](references/platform-installation-upgrades.md) | Leapp, processor requirements, Anaconda, Kickstart, Secure Boot, control nodes |
| [Containers and image mode](references/containers-image-mode.md) | Podman, Quadlet, image signatures, Image Builder, bootc, Edge, OSTree |
| [Networking](references/networking.md) | NetworkManager, Nmstate, routing, IPsec, firewall, DNS, interface drivers |
| [Packages, runtimes, and development](references/packages-runtimes-development.md) | DNF, RPM, AppStream lifecycles, runtimes, compilers, linking, diagnostics |
| [Security, identity, and cryptography](references/security-identity-crypto.md) | FIPS, TLS, SSH, SELinux, PAM, SSSD, IdM, Directory Server |
| [Services, HA, observability, and desktop](references/services-ha-observability-desktop.md) | Clusters, databases, web and mail services, PCP, metrics, clocks, Cockpit, desktop |
| [Storage, kernel, and hardware](references/storage-kernel-hardware.md) | Filesystems, encryption, snapshots, NVMe, multipath, kdump, recovery, kernel controls |
| [Virtualization](references/virtualization.md) | Machine types, guest graphics, secrets, passt, Hyper-V, migration, SCSI reservations |
| [Project ecosystem](references/project-ecosystem.md) | Maintenance window, repository hosting, RDO release format |

## Breaking changes and deprecations

### Package selection and repository behavior

CentOS Stream 10 selects alternate software versions by RPM package name;
update provisioning scripts that use `dnf module` to select versions.
For RHEL 9.8, install `postgresql:18`, `mariadb:11.8`, or `ruby:4.0` with
`dnf module install STREAM`; Python 3.14 ships as the `python3.14` RPM stack.

On RHEL 10.2, a direct local RPM file argument bypasses DNF `versionlock`.
To enforce locks on local packages, index the directory with `createrepo_c`,
enable it as a repository, and install by package name.
For EUS repositories, set `releasever` to a specific EUS minor release, such
as `10.2` in `/etc/dnf/vars/releasever`, then disable the standard repository
IDs and enable their EUS counterparts. The default major-only release yields
a 404 for EUS metadata.

### Containers and image provisioning

RHEL 10 removes `runc` and defaults to `crun`. Run
`podman system migrate --new-runtime=crun` to switch existing containers.
Remove and recreate CNI-backed containers, and unset `network_backend` or set
`network_backend = "netavark"` in `containers.conf`. Rootless networking
defaults to `pasta`, and `slirp4netns` is deprecated.

On RHEL 10.2, use Image Builder in the web console or `image-builder-cli` to
create bootable containers and disk images, replacing the deprecated
`bootc-image-builder`. Use bootable container images for RHEL 10 Edge
artifacts and revise provisioning flows that depended on the removed Ignition.

Podman 5.8.2 attempts the BoltDB-to-SQLite migration at reboot, including when
Quadlets are present. You can run `podman system migrate --migrate-db` explicitly
before Podman 6 removes BoltDB support. Enable `podman-restart.service`
to restart containers with the `unless-stopped` policy after a reboot.

### Filesystems and storage

RHEL 10 removes the Resilient Storage Add-On, including GFS2 support. Migrate
data off GFS2 before upgrading and update provisioning that obtained `sbd`
from the Resilient Storage or High Availability repository to use AppStream.
RHEL 10 always enables native NVMe multipath and removes `nvme_core.multipath`.
Migrate NVMe over RDMA or Fibre Channel away from DM Multipath before upgrading.

RHEL 10 removes XFS v4 mounting support. Back up data while it is still
mountable, create an XFS v5 filesystem, and restore the data. `mkfs.xfs`
requires at least 300 MB; use ext4 for smaller filesystems.

### Authentication and cryptography

RHEL 10 removes `fips-mode-setup` and `/etc/system-fips`. Pass `fips=1` on the
installer kernel command line and check `/proc/sys/crypto/fips_enabled` for
the running mode.
PAM requires `authselect`, and `authselect-libs` owns `/etc/nsswitch.conf`
and the managed PAM stacks. Direct edits are overwritten without prompting
when a managed profile is reapplied; use a custom profile or `authselect opt-out`.

For RHEL 10 TLS policy migration, `DEFAULT` disables static RSA TLS key
exchange; a custom subpolicy or `LEGACY` can restore it. The `SHA1` subpolicy
was removed. Legacy peers that need SHA-1 in OpenSSL TLS require both `LEGACY`
and an application cipher string or custom policy with `@SECLEVEL=0`.

On RHEL 10.2, `FUTURE` permits only hybrid ML-KEM key exchange. TLS connections
to the distribution CDN fail under this policy, as do Java TLS connections
that lack a shared hybrid group.
The `nodejs22` and `nodejs24` builds follow system OpenSSL and crypto policy;
enable system FIPS mode during RHEL installation. Either `--enable-fips` or
`--force-fips` makes these builds exit with an error.

### Network and installer migration

For RHEL 10 adoption, convert ifcfg profiles under `/etc/sysconfig/network-scripts/`
to keyfiles under `/etc/NetworkManager/system-connections/` before upgrading.
Replace network teams with bonds and update scripts that depend on
`NetworkManager-initscripts-updown`. Set `dhcp=internal` if the configuration
selected the removed `dhclient`.

Use `inst.rdp` with optional `inst.rdp.username` and `inst.rdp.password` for
remote graphical installation. Replace `inst.gpt` with `inst.disklabel=gpt`;
remove `inst.nompath`, `dmraid`, `nodmraid`, `inst.xdriver`, and `inst.usefbx`
from RHEL 10 boot entries.
RHEL 10 removes the Anaconda Security Policy spoke and the
`%addon com_redhat_oscap` Kickstart section. Use Kickstart hardening or
Image Builder for hardened installations.

### Package builds and binary compatibility

GCC on RHEL 10 uses IEEE binary128 for `long double` on Power. Rebuild older
libraries and their consumers together when their binary interfaces pass
`long double` values; RHEL 8 and earlier used the incompatible double-double ABI.

For RPM builds in RHEL 10, every `%patch` invocation must specify patch numbers,
for example `%patch -P1 -P2` or `%patch 1 2`. Use `%autopatch 1 4 6` to apply
only those patches, and migrate away from the deprecated `%patchN` spelling.
Successful builds remove `%_builddir` by default; pass `rpmbuild --noclean`
when tooling needs the build tree afterward.

### Databases, services, and guests

RHEL 10 removes `libdb` and defaults Postfix to LMDB. Convert existing
Berkeley DB maps before upgrading, including maps referenced with `hash:`.
For PostgreSQL 18, page checksums are enabled by default. When upgrading a
cluster without checksums, either enable them on the source first or initialize
the upgrade target with checksums disabled to match.
On RHEL 10.2, enforcing SELinux blocks Galera replication after a MariaDB
upgrade from 10.11 to 11.8.

Before moving a guest that uses `pc-i440fx-rhel7.6` to a RHEL 10 host, inspect
it with `virsh dumpxml VM` and use `virsh edit VM` to select
`pc-i440fx-rhel10.0` where available. The old type cannot boot on RHEL 10,
and the i440fx family is deprecated.

## Common workflows and new controls

### In-place RHEL upgrades

The supported Leapp source for RHEL 10.2 is RHEL 9.8 on x86-64-v3,
ARMv8.0-A, POWER10 or later, or Z z15 or LinuxONE III or later. Upgrade
RHEL 8 through RHEL 9 first. Use the `analysis`, `remediate`, and `upgrade`
Ansible roles to automate the phases.

For RHEL 9.8, Leapp supports RHEL 8.10 on x86-64-v2, ARMv8.0-A,
POWER9 or later, and Z z14 or LinuxONE II or later, including SAP HANA systems.
Upgrade RHEL 7 through RHEL 8 first.

### Installation and bootable container updates

On RHEL 10.2, Anaconda defaults to 2 GiB for `/boot`, up from 1 GiB,
and can reuse a smaller existing partition. A UEFI boot-container installation
requires both an EFI System Partition and a separate `/boot` in addition
to the root filesystem.
The `bootc` Kickstart command is a Technology Preview that provisions the image
and sets up the boot loader. Use a standard single-device partition layout.

```kickstart
bootc --source-imgref=docker://registry.example.com/os/host:10.2 --target-imgref=registry.example.com/os/host:10.2
```

`bootc upgrade --download-only` stages the update and locks finalization
across reboots. Run `bootc upgrade --from-downloaded` to apply the staged
version without checking for a newer image, or `bootc upgrade` to check the
registry as well.

### Network administration

On RHEL 10.2, a flowtable or netdev base chain can name absent interfaces or
use a suffix wildcard. Hooks start inactive until a matching device appears;
`nft list hooks` shows their current bindings.
The predefined firewalld `gateway` policy set supplies masquerading,
connection tracking helpers, and forwarding between firewalld zones.

On RHEL 9.8, changes to `sriov.vfs` can take effect with connection reapply
as long as the total number of virtual functions stays the same.
The default `ip monitor` invocation can fail when subscribing to multicast
address events. Specify a valid category, such as `ip monitor link`, and
avoid `maddress`.

### Encryption and identity operations

On RHEL 10.2, `clevis-pin-tpm2` validates JSON field names at encryption time
and rejects unknown fields. Check provisioning templates for typos such as
`pcrs_ids` and use `pcr_ids`.
On x86_64, run `kdumpctl setup-crypttab` to arrange for the crash kernel to
reuse the LUKS volume key when saving `vmcore` to encrypted storage.

After deploying renewed Directory Server certificates on RHEL 10.2, run
`dsconf INSTANCE config refresh-certs` to use them for new TLS connections
without restarting `dirsrv`. If the CA changes, existing LDAPS clients can
disconnect with `SERVER_DOWN`.
On RHEL 9.8, `ipa-migrate` omits SSH public keys from user accounts and ID
overrides. Export them from the source with `ipa user-find --all` or
`ldapsearch` and reapply them to the corresponding entries on the destination.

### Metrics and package verification

On RHEL 10.2, `pmdaopentelemetry` ingests OTLP JSON into PCP from endpoints,
files, or scripts, and `pcp2opentelemetry` exports live or archived PCP metrics.
Request `/metrics` from `pmproxy` with `Accept: application/json` to get
OpenTelemetry `resourceMetrics`.

RPM and DNF on RHEL 10.2 tolerate signatures classified as `NOTTRUSTED` if
at least one signature is valid and trusted and none is invalid. With Sequoia,
remove keys disallowed by system crypto policy from a certificate bundle
before importing it, since those keys can abort the import.
