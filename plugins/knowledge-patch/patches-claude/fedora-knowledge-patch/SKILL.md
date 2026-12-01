---
name: fedora-knowledge-patch
description: Fedora Linux
version: "44"
license: MIT
metadata:
  author: Nevaberry
---


# Fedora Linux compatibility guidance

Load this skill when maintaining Fedora installations, images, RPM specs,
development toolchains, desktops, or deployment automation. Use the topic
references for complete commands, conditions, and release-specific guidance.

> [!CAUTION]
> Podman 6.0 guidance is prerelease and may change before stable release.

## Reference index

| Reference | Topics |
| --- | --- |
| [Package management and RPM](references/packages-rpm-dnf.md) | DNF state and plugins, RPM formats, signing, scriptlets, accounts, build output, executable paths |
| [Networking, security, and identity](references/networking-security-identity.md) | NetworkManager migration, trust bundles, SHA-1, FIPS, SSSD, PAM |
| [Installation, boot, and images](references/installation-boot-images.md) | Anaconda, partitioning, Kickstarts, boot loaders, initramfs, live media, compose metadata |
| [Atomic, Cloud, and containers](references/atomic-cloud-containers.md) | Image builds, composefs, authorization, CoreOS updates, Cloud layout, Podman migration |
| [Storage, databases, and services](references/storage-databases-services.md) | PostgreSQL, MySQL, MariaDB, Valkey, directory services, VDO, Stratis, OPAL2, Cockpit |
| [Languages, toolchains, and packaging](references/languages-toolchains-packaging.md) | CMake, compilers, language runtimes, bindings, test frameworks, RPM macros |
| [Orchestration, virtualization, and observability](references/orchestration-virtualization-observability.md) | Kubernetes, Helm, Ansible, QEMU, libvirt, CI, Koji, Debuginfod, eBPF, runtime verification |
| [Desktop, hardware, and applications](references/desktop-hardware-apps.md) | Sessions, input methods, power profiles, drivers, cameras, compute, printing, NTSYNC |

## Breaking changes and migration checks

### CA trust paths and SHA-1 signatures

Fedora 44 removes `/etc/pki/tls/cert.pem` and the legacy trust bundles under
`/etc/pki/tls/certs/`, including their `/etc/ssl` aliases. Use the TLS library's
default trust store or `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` when
a PEM path is required. An administrator can temporarily restore old paths
with `sudo update-ca-trust extract --rhbz2387674`; the restoration lasts until
the next `ca-certificates` update or reinstall.

Fedora 41's default policy blocks both creation and verification of SHA-1
signatures. The security reference retains the process-specific and system-wide
compatibility options.

### Network configuration and installer automation

Before upgrading to Fedora 41, convert remaining profiles in
`/etc/sysconfig/network-scripts` to NetworkManager keyfiles if automatic
migration was disabled on Fedora 39 or 40. Removing `network-scripts` also
removes `network.service`, `ifup`, and `ifdown`.

Fedora 42 remote graphical installation uses RDP. Use
`inst.rdp inst.rdp.username=USER inst.rdp.password=PASSWORD` and remove
`inst.vnc`, `inst.vncpassword`, `inst.vncconnect`, and the `vnc` Kickstart command.
Remove module-stream selections from Kickstarts used with Fedora 43.
For fresh Fedora 44 installs, explicitly configure each wired interface that
needs a persistent NetworkManager profile.

### Atomic image compatibility and CoreOS updates

Fedora 44 Atomic Desktops remove FUSE 2 binaries and libraries from the base
image; check AppImages and other applications that depend on them. Migrate
local `.pkla` policies to JavaScript `.rules` before updating an Atomic Desktop
that relies on them.

The legacy CoreOS repository at `ostree.fedoraproject.org` stops receiving
updates with Fedora 43. Complete the OCI transition on nodes still tracking
that endpoint to receive further releases.

### Java dependencies and Python build migrations

Java library RPMs may omit a runtime dependency; declare it explicitly if
the RPM launches Java. Fedora 43 prefers `java-25-openjdk` and drops the single
system JDK model. Fedora 44 removes `java-21-openjdk`; update build requirements
and provision a separate Java 21 distribution for workloads that still need it.

Fedora deprecates `%py3_build`, `%py3_install`, `%py3_build_wheel`, and their
`%py_*` equivalents. Move legacy `setup.py` specs to `%pyproject_*` build and
install macros. With `python3-setuptools` 74, drop `pytest-runner` from
`setup_requires`, declare RPM build test dependencies, and invoke `pytest`
directly in `%check`. Port external `python-mock` dependencies to `unittest.mock`.

### RPM formats, keyrings, and scriptlets

Fedora 43 ships RPM 6 with v4 package generation and the legacy signature
verification policy. Opt in to v6 when a build needs 64-bit file sizes;
verification and installation require RPM 4.14 or newer and have limitations.
Test older consumers. RPM 6 can query and extract v3 packages but cannot install them.

Use `rpmkeys --import KEYFILE` instead of manipulating `gpg-pubkey`
pseudo-packages. Where key selectors are required, use full fingerprints.
`rpmsign --addsign` retains existing signatures; `rpmsign --resign` replaces
them with one. The RPM reference covers v4 multiple-signature opt-in and signing macros.

Scriptlet errors affect the transaction result. Failures in `%triggerprein` or
`%triggerun` fail the associated install or erase operation. Replace Lua
`posix.fork()` family calls before rebuilding scriptlets with RPM 6.

### CMake and native-library builds

Fedora 44's `%cmake` macro generates Ninja build files by default; update spec
steps that invoke `make` directly on the generated tree. Use `cmake` and
`%cmake*` macros. `/usr/bin/cmake3` is removed, while the `cmake3` RPM provide
and `%cmake3` aliases remain. `/usr/bin/cmake4` is a symlink with no corresponding
RPM provide or macro family.

Update declarations that rely on pre-3.5 policy compatibility, including CMake
files shipped in development packages. `-DCMAKE_POLICY_VERSION_MINIMUM=3.5`
can temporarily unblock a build. Fedora Rust packages generating bindings
with LLVM 22 need bindgen 0.72.1 or later. Port TagLib consumers to the changed
2.x API and rebuild against the new library.

### Database streams and directory services

Fedora 43 moves the default PostgreSQL server and `libpq` stream from 16 to 18;
plan a major-version data migration when switching an existing server.
Select MySQL explicitly with names such as `mysql8.0-server` or `mysql8.4-server`.
Replace legacy `community-mysql*` dependencies with current names such as `mysql-server`.

On Fedora 44, unversioned `mariadb-server` selects 11.8. An OS upgrade preserves
the installed stream, including 10.11. Keep `mariadb10.11-server` to stay on
10.11 and perform the database upgrade explicitly when switching streams.
Migrate Berkeley DB instances to LMDB before upgrading to Fedora 43's
`389-ds-base` 3.1.3.

### Desktop sessions and automation

Fedora 43 removes `gnome-session-xsession` and `gnome-classic-session-xsession`
and moves their users to GNOME on Wayland. GDM runs on Wayland and can still
launch X11 sessions for other desktops. Budgie 10.10 also moves to Wayland.

Ansible 13 ships ansible-core 2.20 and adopts the stricter Jinja templating
introduced in 2.19, which can expose previously ignored playbook errors.
Core 2.20 deprecates `INJECT_FACTS_AS_VARS` and drops Python 3.8 on managed nodes.

## Podman migration prerequisites

### Container state

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

Podman 6.0, targeted for Fedora Linux 45, removes BoltDB and cannot use state
still stored in it. If using BoltDB, upgrade to Podman 5.8 and reboot to migrate
to SQLite before installing Podman 6.0.

### Rootless networking

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

Switch rootless configurations using `slirp4netns` to Pasta with Netavark before
upgrading. Remove `--network-cmd-path` from scripts and service definitions;
Podman 6.0 removes that option.

### Host cgroups

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

Podman 6.0 drops cgroups v1 support. Switch hosts still using it to cgroups v2
before upgrading.

### Container firewall backend

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

If Netavark is explicitly configured to use iptables, switch its firewall
backend to nftables before upgrading.

### Network order and remote-client configuration

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

The proposal changes Netavark to preserve network order for containers attached
to multiple networks. It reworks `containers.conf` to distinguish remote-client
and server settings and plans to unify parsing with `storage.conf`. Existing
`containers.conf` files, especially for Windows and macOS remote clients, may
need migration or splitting.

## Routine operations and new interfaces

### DNF and image-mode package changes

DNF5 shares DNF4's RPM database but keeps its own history and install reasons.
Its first transaction attempts to import DNF4 reasons. Use one version for
routine changes to keep autoremove accurate; invoke `dnf4` for an old plugin.
`dnf5-plugin-automatic` replaces `dnf-automatic` on upgrade. The DNF5 Actions
plugin runs external commands before or after a transaction, including former
DNF4 Snapper hooks. PackageKit uses the libdnf5 backend in Fedora 44.

Use DNF5 during bootable container builds and `rpm-ostree` for local package
changes on a running OSTree system. Customize read-only composefs roots during
image builds. Build Fedora CoreOS from its Containerfile with `podman build`.

### RPM accounts and compiler flags

Ship `sysusers.d` snippets in RPM payloads to declare system users and groups.
Fedora 42 uses RPM's built-in account creation instead of package-specific
account creation scriptlets. Append package-specific compiler flags with a
spec-local `%_pkg_extra_*flags` macro, for example:

```spec
%global _pkg_extra_cflags -Wextra
```

### Boot deployment and Cloud layout

Fedora 44 begins decoupling GRUB and shim transactions from deployed boot-loader
files in `/boot` and `/boot/efi`. Check the deployed boot loader separately from
its RPM version. Continue the respective update procedures for `zipl` and
`systemd-boot`. New Fedora Cloud images use a Btrfs subvolume for `/boot`;
update image tooling that expects a separate block partition.

### Parallel tools and optional support packages

For Helm 3 behavior, install the parallel `helm3` package and call `helm3`
explicitly; `helm` installs Helm 4 on Fedora 44. Select the default
`/usr/bin/node` and `/usr/bin/npm` through the corresponding `nodejsXX-bin`
and `nodejsXX-npm-bin` RPMs.

If weak dependencies were skipped, install `ntsync-autoload` and reboot to
autoload NTSYNC. `ibus-speech-to-text` offers local dictation; version 0.7.0
adds `pywhispercpp` alongside Vosk.
