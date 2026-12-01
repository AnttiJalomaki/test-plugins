# Upgrades, Packages, and Release Lifecycle

## Snap channels

### Release upgrades reset seeded snap channels (Ubuntu 24.10)

Upgrading refreshes seeded snaps to the 24.10 channels even if another channel was selected manually, and installs newly seeded snaps. For example, `firefox` and `thunderbird` move to `stable/ubuntu-24.10`, and `core24` tracks `latest/stable`.

## APT repositories, dependency resolution, and snapshots

### APT 3.0 solver and key management (Ubuntu 25.04)

APT invokes the new solver if the classic solver fails to resolve dependencies, and commands such as `apt show` and `apt list` now page output. Replace uses of the removed `apt-key` in provisioning scripts with repository-specific keyrings as documented in `apt-secure(8)`.

### APT solver and diagnostic commands (Ubuntu 25.10)

APT 3.1 defaults to the new dependency solver. Use `apt why PACKAGE` to see why it installed a package and `apt why-not PACKAGE` to see why it could not install one.

### APT repository package filters (Ubuntu 25.10)

`Include` allows only the listed packages from a repository, and `Exclude` prevents the listed packages from being sourced there. For example, add `Include: example-agent` to an existing deb822 `.sources` stanza to restrict that source to `example-agent`.

### Retrieve older package versions from snapshots (server-administration)

Use the Ubuntu package snapshot service to retrieve a package version that is no longer available from the current archive. [Package snapshot guide](https://documentation.ubuntu.com/server/how-to/software/snapshot-service/#snapshot-service)

## Package seeds and kernel packages

### Install unminimize on minimal images (Ubuntu 24.10)

If the `unminimize` command is absent from a minimal image, install the dedicated package with `sudo apt install unminimize` before running it.

### Ubuntu Server seed removals (Ubuntu 25.10)

`wget`, `screen`, `byobu`, `cloud-guest-utils`, and `dirmngr` leave the default server seed. Declare these dependencies explicitly in image builds and provisioning scripts that need them, including `byobu`, which moved to Universe. For simple downloads, the included `curl` package supplies `wcurl`, as in `wcurl "$URL"`.

### Low-latency kernel packaging (Ubuntu 25.04)

Replace `linux-lowlatency` with `linux-generic` and `lowlatency-kernel`. The latter configures the GRUB kernel command line for low-latency operation.

### Kernel module packaging (Ubuntu 25.10)

All kernel modules now ship in `linux-modules-<version>-<flavor>`. Update image builds and provisioning scripts that explicitly install the deprecated `linux-modules-extra-*` packages.

### Kernel SBOMs (2026-12-ubuntu-documentation)

On amd64 and arm64, the matching `linux-buildinfo-*` package installs the source, build, and output SPDX SBOMs as `sbom-{source,build,output}.spdx.json.zst` under `/usr/lib/linux/<version>-<flavour>/`.

## Commands, login accounting, and service startup

### Original sudo binaries and LDAP packaging (Ubuntu 25.10)

With `sudo-rs` as the default provider, the original sudo binaries have a `.ws` suffix, as in `sudo.ws`. The `sudo-ldap` package was removed. Use LDAP authentication through PAM.

### Login accounting and FreeRADIUS (Ubuntu 25.04)

Ubuntu builds systemd without utmp support, so its tmpfiles configuration no longer creates `/run/utmp` and `who` is affected on the release build. Update scripts that depend on the removed `last` or FreeRADIUS `radlast` commands.

### Rust implementations of cp, mv, and rm (2026-12-ubuntu-documentation)

The default `cp`, `mv`, and `rm` are now provided by Rust `uutils`, completing the coreutils transition. [Switching coreutils implementations](https://documentation.ubuntu.com/release-notes/26.04/summary-for-lts-users/#resolute-rust-coreutils)

### System V startup script removal (2026-12-ubuntu-documentation)

Convert local `/etc/init.d` scripts to native systemd units before upgrading to Ubuntu 26.10 because `systemd-sysv-generator` has been removed.

## Maintenance and kernel security

### Livepatch on Arm (Ubuntu 26.04)

Ubuntu 26.04 LTS supports Livepatch on Arm systems, so supported kernel security fixes can be applied without an immediate reboot.

### Maintenance coverage by edition (Ubuntu 26.04)

Ubuntu Desktop, Server, Cloud, WSL, and Core have five years of standard maintenance through April 2031. The other official flavors have three years of maintenance.
