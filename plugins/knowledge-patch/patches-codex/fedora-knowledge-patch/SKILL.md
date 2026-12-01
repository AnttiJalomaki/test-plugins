---
name: fedora-knowledge-patch
description: Fedora Linux
version: "44"
license: MIT
metadata:
  author: Nevaberry
---


# Fedora Linux compatibility guidance

Load this skill when upgrading Fedora systems, maintaining RPM specs,
provisioning images, or adapting services and automation to Fedora changes.
Use the topic references for complete guidance and release-specific conditions.

> [!CAUTION]
> Prerelease guidance may change before stable release. The proposed Podman
> migration concerns Podman 6.0, targeted for Fedora Linux 45.
>
> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

## Reference index

| Reference | Topics |
| --- | --- |
| [Package management](references/packages-rpm-dnf.md) | DNF state and plugins, RPM formats, keys, signing, scriptlets, filesystem layout |
| [Networking and security](references/networking-security-identity.md) | Network profiles, SHA-1, CA trust, FIPS, SSSD, SSH, PAM |
| [Languages and packaging](references/languages-toolchains-packaging.md) | Build macros, CMake, toolchains, runtimes, bindings, testing, dependency declarations |
| [Storage and services](references/storage-databases-services.md) | Database streams, Valkey, Directory Server, Traffic Server, OpenDMARC, VDO, Stratis |
| [Installation and boot](references/installation-boot-images.md) | Anaconda, Kickstart, disk labels, live media, boot loaders, initramfs |
| [Atomic, Cloud, and containers](references/atomic-cloud-containers.md) | Image builds, composefs, OCI updates, authorization, Cloud provisioning, proposed Podman migration |
| [Orchestration and observability](references/orchestration-virtualization-observability.md) | Kubernetes, Helm, Ansible, virtualization, eBPF, runtime monitors, debugging, CI |
| [Desktops and hardware](references/desktop-hardware-apps.md) | Wayland sessions, desktop defaults, input, cameras, compute hardware, printing, gaming |

## Removed interfaces and upgrade prerequisites

- Fedora 41 removes the legacy NetworkManager ifcfg components. If automatic
  migration was disabled on Fedora 39 or 40, convert remaining profiles in
  `/etc/sysconfig/network-scripts` to NetworkManager keyfiles before upgrading.
- Removing `network-scripts` removes `network.service`, `ifup`, and `ifdown`.
  Use `nmcli connection up PROFILE` / `nmcli connection down PROFILE` for
  NetworkManager, or `networkctl up IFACE` / `networkctl down IFACE` for systemd-networkd.
- Replace SSH configurations invoking `sss_ssh_knownhostsproxy` with
  `sss_ssh_knownhosts` through `KnownHostsCommand`.
- Fedora 42 removes `pam_ssh_agent_auth`; review PAM and sudo references to
  `pam_ssh_agent_auth.so` before upgrading.
- Fedora 43 removes `gnome-session-xsession` and `gnome-classic-session-xsession`;
  upgrades move those users to GNOME on Wayland. GDM can still launch X11 sessions
  for other desktops.
- Migrate Berkeley DB instances to LMDB before upgrading to Fedora 43's
  `389-ds-base` 3.1.3.
- Before updating an Atomic Desktop that relies on `.pkla`, migrate local
  policies to JavaScript `.rules` files. Fedora 44 also removes FUSE 2 from the
  Atomic Desktop base image; check AppImages and other dependent applications.

## Crypto policy, trust paths, and FIPS

The OpenSSL default policy blocks both creation and verification of SHA-1
signatures. For legacy interoperability, the Copr `crypto-policies-extra` tool's
`runcp FEDORA40 command args` applies the older policy to one process;
`sudo update-crypto-policies --set FEDORA40` selects it system-wide.

Fedora 44 removes legacy CA trust paths, including `/etc/pki/tls/cert.pem`
and the old bundle files under `/etc/pki/tls/certs/`, with their `/etc/ssl` aliases.
Use the TLS library's default trust store or
`/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` when a PEM path is required.
An administrator can temporarily restore old paths with
`sudo update-ca-trust extract --rhbz2387674`; restoration lasts until the next
`ca-certificates` update or reinstall.

Fedora 42 removes `fips-mode-setup`. Provision a new system with `fips=1` on
the Anaconda kernel command line, or use the Image Builder customization in
the security reference. For bootc builds, install `crypto-policies-scripts`,
run `update-crypto-policies --no-reload --set FIPS`, and put
`kargs = ["fips=1"]` in a TOML file under `/usr/lib/bootc/kargs.d/`.
Booting with `fips=1` applies the FIPS policy, including on upgraded systems.
For test systems switched after installation, a separate `/boot` also requires
`boot=UUID=<boot-partition-uuid>`; existing LUKS and SSH keys can retain earlier choices.

## DNF state and RPM compatibility

DNF5 shares the RPM database with DNF4 but keeps separate history and install
reasons. Its first transaction attempts to import reasons from DNF4. Use one
version for routine package changes to keep autoremove accurate; invoke `dnf4`
explicitly for an old plugin. `dnf5-plugin-automatic` replaces `dnf-automatic`.
Use the DNF5 Actions plugin for external commands before or after transactions,
including hooks previously handled by the DNF4 Snapper plugin.

Fedora 43's RPM 6 defaults to v4 package generation and legacy signature
verification. Opt in to v6 for 64-bit file sizes and test older consumers:
verification and installation require RPM 4.14 or newer and have limitations.
RPM 6 can query and extract v3 packages but cannot install them.

Use `rpmkeys --list`, `--export`, and `--delete` with full fingerprints where a
selector is required. `rpmkeys --import KEYFILE` refreshes existing keys and
their stored handles, accepts piped input, and replaces manipulating
`gpg-pubkey` pseudo-packages. `rpmsign --addsign` retains existing signatures;
`rpmsign --resign` replaces all signatures with one. See the package reference
for v4/v6 multiple-signature options and signing configuration.

RPM 6 scriptlet errors affect transaction results; failures in `%triggerprein`
or `%triggerun` fail the associated install or erase operation. Replace the
Lua `posix.fork()` family before rebuilding scriptlets, since RPM 6 disables
those calls in newly built packages.

## Build-system and dependency migrations

- Fedora 44's `%cmake` generates Ninja build files by default; update spec steps
  that invoke `make` directly. Use `cmake` and `%cmake*`; `/usr/bin/cmake3` is
  removed, while `cmake3` remains an RPM provide and `%cmake3` aliases remain.
  `/usr/bin/cmake4` is a symlink with no corresponding RPM provide or macro family.
- For projects relying on pre-3.5 CMake policy compatibility, update affected
  declarations, including CMake files shipped in development packages.
  `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` can temporarily unblock a build.
- Move deprecated `%py3_build`, `%py3_install`, `%py3_build_wheel`, and `%py_*`
  equivalents to `%pyproject_*` build and install macros. Drop `pytest-runner`
  from `setup_requires`, declare RPM test dependencies, and invoke `pytest`
  directly in `%check` after the removal of `setup.py test` in setuptools 74.
- Port external `python-mock` dependencies to `unittest.mock`; port test suites
  that depend on the retired `python-nose`, which has no drop-in replacement.
- Java library RPMs may omit a runtime dependency. Declare it explicitly when
  an RPM launches Java. Fedora 44 removes `java-21-openjdk`; update build
  requirements and provision a separate Java 21 distribution if still needed.
- When generating bindings with LLVM 22, Fedora Rust packages need bindgen
  0.72.1 or later. Update crate constraints that pin an older release.
- Fedora 42 fresh installs link `/usr/sbin` to `/usr/bin`; RPM maps `%{_sbindir}` to
  `%{_bindir}`. Fix specs installing to hard-coded `/usr/sbin` while using
  `%{_sbindir}` in `%files`; check unconverted files if an upgrade reports a pending merge.

## Database streams and service upgrades

Fedora 44's unversioned `mariadb-server` selects 11.8. The OS upgrade preserves
the installed MariaDB stream: an existing 10.11 installation stays on 10.11.
Keep `mariadb10.11-server` to stay on that stream and perform the database
upgrade explicitly when switching streams.

Fedora 43 moves the PostgreSQL server and `libpq` default from 16 to 18;
plan a major-version data migration when switching an existing server.
Select MySQL streams explicitly with names such as `mysql8.0-server` or
`mysql8.4-server`. Replace removed `community-mysql*` names with current names
such as `mysql-server`.

`valkey-compat` replaces `redis` and migrates common configurations and data.
Valkey units provide Redis aliases such as `redis.service`; check custom
configurations and unit overrides when verifying the migration.

## Installation, boot, and image operations

Anaconda's remote graphical installer uses RDP. Use
`inst.rdp inst.rdp.username=USER inst.rdp.password=PASSWORD` and remove
`inst.vnc`, `inst.vncpassword`, `inst.vncconnect`, and the `vnc` Kickstart command.
Remove module-stream selections from Kickstarts used with Fedora 43.
New x86 UEFI installs require GPT. On fresh Fedora 44 installations, explicitly
configure wired interfaces that need persistent NetworkManager profiles.

Use DNF5 during bootable container builds and `rpm-ostree` for local package
changes on a running OSTree system. CoreOS and IoT use read-only composefs
roots from Fedora 41; Atomic Desktops use them from Fedora 42. Move root-image
customizations into the image build.

The legacy CoreOS endpoint `ostree.fedoraproject.org` stops receiving updates
with Fedora 43; complete the OCI transition on nodes still tracking it.
New Fedora 42-based CoreOS installations pull from `quay.io/fedora/fedora-coreos`
and continue using `rpm-ostree` to apply updates.

Fedora 44 begins decoupling GRUB and shim transactions from deployed boot-loader
files. Check the deployed boot loader separately from its installed RPM version.
For `zipl` or `systemd-boot`, continue using that boot loader's update procedure.
New Fedora Cloud images place `/boot` in a Btrfs subvolume; update tooling that
expects a separate block partition.

## Orchestration and everyday package selection

- Choose the Kubernetes minor series required by the cluster, with matching
  CRI-O and CRI-Tools choices. For example, `kubernetes1.30-client` supplies the
  Kubernetes 1.30 client.
- Fedora 44's `helm` installs Helm 4. If charts or automation still require
  Helm 3 behavior, install `helm3` and call `helm3` explicitly.
- Ansible 13 includes ansible-core 2.20 and the stricter Jinja templating from
  2.19, which can expose previously ignored errors. Core 2.20 deprecates
  `INJECT_FACTS_AS_VARS` and drops Python 3.8 support on managed nodes.
- Select default `/usr/bin/node` and `/usr/bin/npm` commands through the
  corresponding `nodejsXX-bin` and `nodejsXX-npm-bin` RPMs.
- Install `fedora-repoquery` to query Fedora, EPEL, ELN, and CentOS Stream;
  use `fedora-repoquery --help` for supported targets.
- Use `stratis filesystem schedule-revert` to queue a snapshot to replace its
  originating filesystem, or `stratis filesystem cancel-revert` to cancel.
  Reversion takes effect the next time the pool starts.
- If weak dependencies were skipped, install `ntsync-autoload` and reboot to
  load the NTSYNC module automatically.
