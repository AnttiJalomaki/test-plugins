# Compatibility, Builds, and Administration

## System V compatibility

### System V control and compatibility units

(258) Replace `init 3` and dependencies on `runlevel3.target` with native target operations such as `systemctl isolate multi-user.target`. V258 removes `/dev/initctl`, `initctl`, `telinit`, `runlevel`, and the numbered runlevel targets, and stops recording runlevel transitions in utmp and wtmp.

(259) V259 deprecates System V service scripts ahead of the announced v260 removal of `systemd-sysv-generator`, `systemd-sysv-install`, and `systemd-rc-local-generator`. Migrate init scripts and `rc.local` jobs to native unit files before upgrading to v260.

(260) The packaged `rc-local.service` is gone. Build with `-Dcompat-sysv-interfaces=yes` to install the restored numbered runlevel targets and the `legacy.conf` tmpfiles rules.

## Kernel and library requirements

### Recommended kernel baseline is 5.4 (257-release-notes)

V257 sets the `old-kernel` taint on kernels older than 5.4. Expect reduced testing on those kernels while they remain supported.

### Planned v260 dependency minimums (259-release-notes)

V259 announces planned v260 minimums of Linux 5.10 (5.14 recommended), glibc 2.34, libxcrypt 4.4.0, util-linux 2.37, elfutils 0.177, OpenSSL 3.0.0, cryptsetup 2.4.0, libseccomp 2.4.0, and Python 3.9.0. Builds that use glibc's `libcrypt` need to switch to libxcrypt for v260.

### Build and runtime requirements (260)

Builds with IDN support now need libidn2. Remove the deleted `-Dintegration-tests=` and `-Dcryptolib=` switches from build recipes and retire the deprecated `-Dlibidn=`, `-Drc-local=`, `-Dsysvinit-path=`, and `-Dsysvrcnd-path=` switches. Linux 6.6 is the baseline for full functionality.

### Resolved and importd require OpenSSL for cryptography (258-release-notes)

OpenSSL is now the sole supported cryptographic backend for `systemd-resolved` and `systemd-importd`. Update builds that select GnuTLS for `-Ddns-over-tls=` or another backend through `-Dcryptolib=`. Both selectors are deprecated in the affected forms.

### Musl builds have limited feature support (259)

Use `-Dlibc=musl` to build experimental musl support. This build lacks NSS-dependent features such as `nss-systemd`, `nss-resolve`, `DynamicUser=`, homed, userdbd, nsresourced, and unprivileged nspawn.

### Importd uses libarchive for tar extraction (259-release-notes)

`systemd-importd` now uses libarchive for tar extraction as well as tar creation, replacing the GNU tar dependency for its tar handling.

## Build recipes and executable packaging

### Obsolete build options were removed (258-release-notes)

Remove `-Dsplit-usr=`, `-Drootlibdir=`, `-Drootprefix=`, `-Ddefault-hierarchy=`, and `-Dnscd=` from distribution build recipes for v258.

### Package upgrades can keep the pinned executor usable (257-release-notes)

Build with `-Dlink-executor-shared=false` if live package upgrades can remove the old `libsystemd-shared` before PID 1 is reexecuted. The partially static executor that PID 1 still holds can then start without that versioned library.

### Meson options for multicall and standalone builds (2026-09-systemd-systemd-release-notes)

Replace `-Dbuild-executor-shared=single` with `-Dsystemd-multicall-binary=true` and recreate build directories configured with the old options. `-Dstandalone-binaries=` now takes a comma-separated list of patterns selecting the `.standalone` binaries to install.

### Static PID 1 and built-in unit files (2026-09-systemd-systemd-release-notes)

Build a single statically linked PID 1 and executor with `--default-library=static --prefer-static -Dbuild-static=true -Dsystemd-multicall-binary=true`. Static builds read passwd and group files directly, and PID 1 can boot a minimal container using built-in units when unit files are absent, with on-disk files and masks taking precedence.

### Initrd packaging must account for dlopen dependencies (256)

Systemd now loads libkmod, liblz4, libzstd, liblzma, and libgcrypt at runtime. Use its ELF dlopen metadata when resolving package dependencies, especially when building an initrd that needs libkmod.

### More systemd dependencies are loaded on demand (259)

Audit, PAM, libacl, libblkid, libseccomp, libselinux, and libmount now use runtime loading. PAM modules still need PAM, PID 1 still needs libmount, and systemd drops its libcap dependency entirely. Inspect weak dependencies with `systemd-analyze dlopen-metadata /usr/lib/systemd/systemd`.

### Standalone sysusers and tmpfiles can use libmount (260-release-notes)

Install libmount alongside the standalone `systemd-sysusers` and `systemd-tmpfiles` binaries to enable functionality that depends on it. The standalone builds can now load libmount at runtime.

## Configuration lookup and drop-ins

### Main configuration files use layered lookup (256)

For daemons such as logind, the first main file found wins. The search order is `/etc/systemd/`, `/run/systemd/`, `/usr/local/lib/systemd/`, then `/usr/lib/systemd/`. Kernel-install uses the corresponding `kernel/` paths and now supports drop-ins, as does `udev.conf`.

### A drop-in can be disabled with an .ignore suffix (259)

Most systemd configuration loaders ignore drop-ins ending in `.ignore`. For example, rename `90-local.conf` to `90-local.conf.ignore` to disable the file.

### Packages must arrange their own legacy lock directory (258-release-notes)

Support for `/run/lock/` is deprecated and slated for removal in v259. Services can put locks in their `RuntimeDirectory=`, and packages that still require `/run/lock/` can create it through their own tmpfiles configuration.

## Machine identity and release metadata

### OS releases can identify experimental builds (257-release-notes)

Set `RELEASE_TYPE=experimental` in `/etc/os-release` and use `EXPERIMENT=` and `EXPERIMENT_URL=` to describe and link to the experiment. Other release types include `development`, `stable`, and `lts`.

### Display names can use FANCY_NAME (260)

Set `FANCY_NAME=` in `os-release` for a versionless display name that may contain ANSI sequences and non-ASCII glyphs. The service manager, hostnamed, and `hostnamectl` prefer it over `PRETTY_NAME=`.

### Firmware can supply the machine ID (257)

Pass `systemd.machine_id=firmware` on the kernel command line to initialize the machine ID from the SMBIOS or Device Tree system UUID, including on physical machines.

### Hostname templates use the machine ID (258-release-notes)

Put `worker-????-????` in `/etc/hostname` to expand the question marks to stable hexadecimal digits derived from the machine ID. This allows a common image to assign different hostnames to machines with different IDs.

### Hostname templates can use a stable word (2026-09-systemd-systemd-release-notes)

A `$` wildcard in `/etc/hostname`, as in `node-$`, selects a word from a word list by hashing, giving the machine a stable, readable hostname.

### Machine tags can drive unit and network configuration (2026-09-systemd-systemd-release-notes)

Tags can be `key=value` pairs with one value per key. Use `[Match]` with `MachineTag=role=edge` in `.link`, `.network`, or `.netdev` files, or `ConditionMachineTag=role=*` in a unit to match any value for `role`. Add or remove tags atomically with `hostnamectl tags +role=edge -old-tag`, or set `SYSTEMD_MACHINE_TAG=` from udev to tag systems based on detected hardware early in boot.

## First-boot and offline provisioning

### First-boot credentials work with prompts disabled (256-release-notes)

Pass `systemd.firstboot=no` on the kernel command line to suppress interactive first-boot questions while still applying first-boot configuration supplied through credentials.

### First-boot keymap prompts can depend on the console (259)

`systemd-firstboot --prompt-keymap-auto` asks for a keymap only on a local virtual console. `systemd-firstboot.service` now uses this mode.

### Interactive first-boot tools mute console messages (259-release-notes)

`systemd-firstboot` and `homectl` temporarily mute kernel and PID 1 console messages during interactive boot-time setup. Pass `--mute-console=no` to leave those messages visible.

### First boot can provision without prompts (2026-09-systemd-systemd-release-notes)

Pass `systemd.firstboot=headless` to suppress prompts while allowing automatic setup such as selecting the only installed locale or applying settings supplied as credentials.

### Offline image tools use the target SELinux policy (2026-09-systemd-systemd-release-notes)

With `--root=` or `--image=`, systemd-firstboot, systemd-sysusers, systemd-tmpfiles, and related tools label paths using the target tree's SELinux policy. If the target's `/etc/selinux/config` sets `SELINUXTYPE=`, include that policy in the target tree.

## Interactive authorization

### Interactive Polkit authorization (260-release-notes)

`systemd-sysext` and `varlinkctl` now support interactive Polkit authorization. A new Polkit policy also lets authorized unprivileged callers use `systemd-ask-password`.
