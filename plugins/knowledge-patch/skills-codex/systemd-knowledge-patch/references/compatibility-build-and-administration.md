# Compatibility, Builds, and Administration

## Kernel and dependency baselines

### Recommended kernel baseline is Linux 5.4
Version boundary: Changed in v257

Systemd recommends Linux 5.4 or newer. Older kernels receive limited testing and cause systemd to set the `old-kernel` taint flag.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Linux 5.4 is the minimum supported kernel
Version boundary: Changed in v258

The minimum kernel is now Linux 5.4, and the recommended baseline rises to Linux 5.7.

Source: systemd-v258-news.md

### Resolved and importd require OpenSSL as their cryptography backend
Version boundary: Changed in v258

OpenSSL is the sole supported cryptography backend for `systemd-resolved` and `systemd-importd`. The `-Ddns-over-tls=gnutls` and `-Dcryptolib=` Meson settings are deprecated and slated for removal.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Higher dependency minimums are planned
Version boundary: Changed in v260

The v259 notes list planned v260 minimums of Linux 5.10 (5.14 recommended), glibc 2.34, libxcrypt 4.4.0, util-linux 2.37, elfutils 0.177, OpenSSL 3.0.0, cryptsetup 2.4.0, libseccomp 2.4.0, and Python 3.9.0. The plan also drops support for glibc's own libcrypt.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Linux 6.6 for full functionality
Version boundary: Changed in v260

Linux 6.6 is the kernel baseline for full functionality.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

## Build and packaging options

### Packaging runtime-loaded libraries
Version boundary: Changed in v256

Systemd loads `liblz4`, `libzstd`, `liblzma`, `libkmod`, and `libgcrypt` via `dlopen()`. ELF dependency resolution alone may omit them, and a missing `libkmod` can affect boot with dracut 101 or older. Systemd binaries publish the library names in ELF notes described by `docs/ELF_DLOPEN_METADATA.md` for packaging tools.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Executor build option for live upgrades
Version boundary: Added in v257

Build with `-Dlink-executor-shared=false` to make `systemd-executor` independent of the versioned `libsystemd-shared` library. This lets the executor pinned by a running PID 1 continue to start processes after an upgrade removes the old library.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### More systemd libraries load on demand
Version boundary: Changed in v259

Systemd drops its `libcap` linkage and now loads Linux audit support, PAM, `libacl`, `libblkid`, `libseccomp`, `libselinux`, and `libmount` through `dlopen()`. Running the service manager still requires `libmount`, and `pam_systemd`, `pam_systemd_home`, and `pam_systemd_loadkey` still require PAM. Inspect runtime dependency metadata with `systemd-analyze dlopen-metadata /path/to/binary`.

Source: systemd-v259-news.md

### Incomplete musl support is opt-in at build time
Version boundary: Added in v259

Build with Meson `-Dlibc=musl` to opt in to incomplete musl support, which comes with no promise of continued support. This build lacks NSS-dependent features including `nss-systemd`, `nss-resolve`, `DynamicUser=`, homed, userdbd, unprivileged nspawn, and nsresourced, and the usual memory-pressure behavior for long-running systemd services has no effect.

Source: systemd-v259-news.md

### Build options and the IDN library
Version boundary: Changed in v260

Meson no longer accepts `-Dintegration-tests=` or `-Dcryptolib=`. IDN support now requires libidn2, and the `-Dlibidn=` option is deprecated and will be dropped in a future release.

Source: systemd-v260-news.md

### Standalone sysusers and tmpfiles can use libmount
Version boundary: Changed in v260

The standalone `systemd-sysusers` and `systemd-tmpfiles` binaries can now use features that require libmount if the library is installed.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Obsolete Meson options
Version boundary: Removed in v262

Build definitions must drop `-Dlibiptc=`, `-Dlibidn=`, `-Drc-local=`, `-Dsysvinit-path=`, and `-Dsysvrcnd-path=`.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Static and multicall build options
Version boundary: Changed in v262

Replace `-Dbuild-executor-shared=single` with `-Dsystemd-multicall-binary=true` and recreate existing Meson build directories that used the old options. `-Dstandalone-binaries=` takes comma-separated patterns of binaries whose `.standalone` variants should be installed. Boolean values still map to the previous defaults but are deprecated.

To build one statically linked PID 1 and executor, configure Meson with `--default-library=static --prefer-static -Dbuild-static=true -Dsystemd-multicall-binary=true`. This configuration uses simplified passwd/group lookup without NSS or runtime loading of optional libraries.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Legacy boot and service compatibility

### Legacy runlevel controls are gone
Version boundary: Removed in v258

Systemd removes `/dev/initctl`, `initctl`, `runlevel`, `telinit`, and `runlevel[0-6].target`. This also removes state changes via commands such as `init 3` and runlevel records in utmp/wtmp. SysV service scripts are still supported in v258 and are deprecated in favor of native units.

Source: systemd-v258-news.md

### Boot-time filesystem check sentinel files are gone
Version boundary: Removed in v258

`/forcefsck` and `/fastboot` no longer control fsck, and `/forcequotacheck` no longer controls quotacheck. Use the kernel options `fsck.mode=` and `quotacheck.mode=` or the same-named credentials.

Source: systemd-v258-news.md

### System V service script removal is scheduled
Version boundary: Removed in v260

The v259 notes announce that v260 will remove `systemd-rc-local-generator`, `systemd-sysv-generator`, and `systemd-sysv-install`, the hook for `systemctl enable`, `disable`, and `is-enabled`. They call for replacing legacy System V service scripts with native unit files.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### The shipped rc-local service is gone
Version boundary: Removed in v260

Systemd removes `rc-local.service`. The Meson options `-Drc-local=`, `-Dsysvinit-path=`, and `-Dsysvrcnd-path=` are deprecated and will be dropped in a future release.

Source: systemd-v260-news.md

### Runlevel targets return as a build-time option
Version boundary: Changed in v260

Build with `-Dcompat-sysv-interfaces=yes` to install `runlevel[0-6].target` and the tmpfiles configuration `legacy.conf`.

Source: systemd-v260-news.md

## Configuration, installation, and first boot

### Main configuration files use directory precedence
Version boundary: Changed in v256

Programs such as `systemd-logind` now take the first main configuration file found under `/etc/systemd/`, `/run/systemd/`, `/usr/local/lib/systemd/`, then `/usr/lib/systemd/`. `kernel-install` uses the corresponding `kernel/` directories and now supports drop-ins.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### First-boot provisioning without prompts
Version boundary: Added in v256

Pass `systemd.firstboot=no` on the kernel command line to disable first-boot prompts while allowing configuration from credentials to proceed.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Machine IDs from firmware on physical systems
Version boundary: Changed in v257

Pass `systemd.machine_id=firmware` on the kernel command line to initialize the machine ID from the SMBIOS or Device Tree system UUID. The explicit setting enables this on physical systems as well as VMs.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Clock initialization considers three timestamps
Version boundary: Changed in v257

PID 1 and `systemd-timesyncd` use the latest time indicated by the compiled-in epoch, `/usr/lib/clock-epoch`, and `/var/lib/systemd/timesync/clock` as the minimum system time.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### OS release metadata describes release maturity
Version boundary: Added in v257

Set `RELEASE_TYPE=` in `/etc/os-release` to a value such as `development`, `stable`, `lts`, or `experimental`. Experimental builds can supply a human-readable description in `EXPERIMENT=` and a link in `EXPERIMENT_URL=`.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Hostname templates use digits derived from the machine ID
Version boundary: Added in v258

An `/etc/hostname` value such as `worker-????-????` is filled in with hexadecimal digits derived from the machine ID. This lets a shared system image generate a predictable hostname per machine.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### First boot prompts for a keymap only on a local virtual console
Version boundary: Changed in v259

`systemd-firstboot.service` now uses `--prompt-keymap-auto`. This prompts for a keymap only on a real local VT, so provisioning on a serial port, hypervisor console, or SSH terminal skips that prompt.

Source: systemd-v259-news.md

### Interactive first boot temporarily mutes console output
Version boundary: Changed in v259

While the interactive provisioning UI is active, `systemd-firstboot` and `homectl` temporarily mute kernel and PID 1 console output. Both tools accept `--mute-console=no` to keep that output visible.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### The .ignore suffix disables configuration drop-ins
Version boundary: Changed in v259

Systemd now ignores configuration drop-ins ending in `.ignore` in most places. The suffix is independent of the package manager.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### OS names can include terminal formatting
Version boundary: Added in v260

In `os-release`, `FANCY_NAME=` may contain ANSI sequences and non-ASCII Unicode glyphs and must omit the version. The system manager, `systemd-hostnamed`, and `hostnamectl` prefer it over `PRETTY_NAME=`.

Source: systemd-v260-news.md

### Automatic color with an explicit palette
Version boundary: Added in v260

Set `SYSTEMD_COLORS=auto-16`, `SYSTEMD_COLORS=auto-256`, or `SYSTEMD_COLORS=auto-24bit` to use the specified palette on a non-dumb TTY. With any other output, these values behave like `SYSTEMD_COLORS=no`.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Hostnames can use deterministic words
Version boundary: Added in v262

A `$` wildcard in a hostname template selects a word from a word list using a hash, giving a stable generated name. For example, `node-$` in `/etc/hostname` gives a word-based name with the `node-` prefix.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### First boot can provision without any prompts
Version boundary: Added in v262

Set `systemd.firstboot=headless` on the kernel command line to suppress all interactive prompts while still allowing noninteractive auto-configuration, such as selecting the only installed locale or applying settings from credentials.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Offline-root helpers label files using the target SELinux policy
Version boundary: Changed in v262

With `--root=` or `--image=`, tools such as `systemd-firstboot`, `systemd-sysusers`, and `systemd-tmpfiles` use the target's SELinux policy and look up labels without the alternate-root prefix. If the target's `/etc/selinux/config` specifies `SELINUXTYPE=`, that policy must be present in the target.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Virtual console font scaling
Version boundary: Added in v262

Set `FONT_SCALE=200%` in the vconsole configuration, or supply `vconsole.font_scale=200%` on the kernel command line or the `vconsole.font_scale` credential. Factors and percentages are accepted. Values round to the nearest supported scale, currently 100% or 200%.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### CLI metadata can be queried as JSON
Version boundary: Added in v262

Command-line tools with `--help` also provide `--introspect-cli` to expose verbs and options as JSON. This interface is experimental and its schema is likely to change before stabilization.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Varlink API for OS installer frontends
Version boundary: Added in v262

The socket-activated `io.systemd.SysInstall` API runs installations with progress notifications, accepts credentials and locale, keymap, and timezone choices, and lists candidate block devices with fit and sizing information.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
