# Upgrades, Packages, and Release Lifecycle

## Release upgrades and maintenance

### Seeded snap channels on release upgrade
Version boundary: Changed in Ubuntu 24.10

The release upgrader installs newly seeded snaps and switches existing seeded snaps to the release’s designated channels regardless of what they previously tracked. For example, Firefox is moved to `stable/ubuntu-24.10` and `desktop-security-center` is installed or refreshed on `1/stable/ubuntu-24.10`.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Direct upgrade starting points
Version boundary: Added in 26.04

Direct upgrades to 26.04 start from Ubuntu 24.04 LTS or 25.10. Users of older LTS or interim releases must first upgrade to one of these releases.

Source: <https://documentation.ubuntu.com/release-notes/26.04/>

### Automatic upgrade rollout
Version boundary: Added in 26.04

Ubuntu 25.10 users will be offered an automatic upgrade to 26.04. Ubuntu 24.04 LTS users will be offered it when 26.04.1 is released, which the release announcement scheduled for August 4, 2026.

Source: <https://discourse.ubuntu.com/t/ubuntu-26-04-resolute-raccoon-lts-released/80833>

### Maintenance coverage by edition
Version boundary: Added in 26.04

Ubuntu Desktop, Server, Cloud, WSL, and Core receive five years of maintenance updates for 26.04. The other official flavors receive three years of support.

Source: <https://discourse.ubuntu.com/t/ubuntu-26-04-resolute-raccoon-lts-released/80833>

## APT and package selection

### `unminimize` package split
Version boundary: Changed in Ubuntu 24.10

The `unminimize` command is no longer present by default in every minimal image. Install its dedicated package with `apt-get install -y unminimize` when needed.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### APT solver and key management
Version boundary: Changed in Ubuntu 25.04 with APT 3.0

APT automatically tries the new dependency solver when the classic solver finds no solution, to solve the request or give more context about the failure. APT removes `apt-key` and verifies signatures directly with `gpgv`. Packages and scripts that manage keys may need changes described in `apt-secure(8)`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### APT dependency resolution
Version boundary: Changed in Ubuntu 25.10 with APT 3.1.6

The new dependency solver is now the default. Use `apt why` and `apt why-not` to see why it installed or could not install a package.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### APT repository package filters
Version boundary: Added in Ubuntu 25.10 with APT 3.1.6

An `Include` directive limits a repository to the named packages, and an `Exclude` directive omits the named packages from that repository.

```deb822
Include: example-package
```

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Ubuntu Server package defaults
Version boundary: Changed in Ubuntu 25.10

The Server seed drops `screen`, `byobu`, `cloud-guest-utils`, and `dirmngr`, with `screen` staying in Main and `byobu` moving to Universe. The release upgrader still depends on `screen`, and `cloud-guest-utils` and `dirmngr` are expected to be pulled in by other packages such as `cloud-init-base` and `gpg`, respectively.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### wget removed from the Server seed
Version boundary: Changed in Ubuntu 25.10

`wget` remains in Main and can be installed for scripts that need its specialized behavior. For simple downloads, use `wcurl` from the included `curl` package.

```sh
wcurl "$URL"
```

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

## Kernel packaging and build metadata

### Kernel package changes
Version boundary: Changed in Ubuntu 25.04

The `linux-lowlatency` binary package is retired. Its replacement combines `linux-generic` with `lowlatency-kernel`, which sets the GRUB kernel command line for low-latency operation. The BPF tooling and `linux-perf` also ship in separate packages that are independent of the kernel version.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Kernel module packaging
Version boundary: Deprecated in Ubuntu 25.10

The `linux-modules-extra-*` packages are deprecated. All kernel modules now ship in `linux-modules-<version>-<flavor>`.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Kernel software bills of materials
Version boundary: Added in Ubuntu 26.10

For amd64 and arm64 kernels, each `linux-buildinfo-*` package installs `sbom-source.spdx.json.zst`, `sbom-build.spdx.json.zst`, and `sbom-output.spdx.json.zst` under `/usr/lib/linux/<version>-<flavour>/`.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Languages and core utilities

### Ruby 3.3 compatibility
Version boundary: Changed in Ubuntu 24.10

The new default Ruby 3.3 accepts at most two arguments to `Regexp.new` and deprecates calls to `it` without arguments in blocks with no ordinary parameters. `RUBY_GC_HEAP_INIT_SLOTS` is deprecated and has no effect, so use `RUBY_GC_HEAP_{0,1,2,3,4}_INIT_SLOTS` instead.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Zig and alternate toolchains
Version boundary: Added in Ubuntu 25.10

Zig is packaged in Ubuntu for the first time and defaults to 0.14.1. LLVM 21 and Rust 1.88 are available alongside the respective defaults, LLVM 20 and Rust 1.85.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### .NET 10 availability
Version boundary: Added in Ubuntu 25.10

The release includes the .NET 10 RC1 SDK and runtimes, with the final release planned as a package update. At release, the .NET snap provides .NET 10 on `latest/beta`, with promotion to `latest/stable` planned upon general availability.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Default Rust core utilities
Version boundary: Changed in Ubuntu 26.10

`cp`, `mv`, and `rm` join the other default utilities in the Rust-based `uutils` implementation.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Ubuntu Server documentation

### Ubuntu Server documentation move
Version boundary: unversioned, documented as of 2026-12-21

The Ubuntu Server documentation will move to the Ubuntu OS documentation in early 2027. After December 12, all updates to Server content will appear in the Ubuntu OS documentation. Update bookmarks and links to <https://ubuntu.com/os/docs/latest/>.

Source: <https://documentation.ubuntu.com/server/>
