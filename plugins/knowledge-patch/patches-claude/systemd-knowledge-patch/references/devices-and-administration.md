# Devices and Administrative Tools

## Udev rules and interfaces

### Udev test commands are read-only
Version boundary: Changed in v256

`udevadm test` and `udevadm test-builtin` no longer write sysfs attributes, sysctls, or the udev database. For example, `udevadm test-builtin net_setup_link /sys/class/net/eth0` reports the matching `.link` file without changing the interface settings.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Case-insensitive udev attribute matches
Version boundary: Added in v257

Prefix the quoted match value with `i` for case-insensitive matching. For example, `ATTR{manufacturer}==i"example", ENV{ID_EXAMPLE_DEVICE}="1"` sets the property for any capitalization of the manufacturer value.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### sd-device monitors can use an external event loop
Version boundary: Added in v257

Use `sd_device_monitor_get_fd()`, `sd_device_monitor_get_events()`, and `sd_device_monitor_get_timeout()` to integrate a device monitor into another event loop, and `sd_device_monitor_receive()` to consume events.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Udev access rules must cover device changes
Version boundary: Changed in v258

Logind now triggers `change` events and udev applies the ACLs. Set `TAG+="uaccess"` on both `add` and `change` events in a rules file numbered below 73. The release recommends matching every action except removal, for example `ACTION!="remove", SUBSYSTEM=="hidraw", TAG+="uaccess"`.

Source: systemd-v258-news.md

### Device ownership is restricted to system identities
Version boundary: Changed in v258

Udev ignores non-system users and groups in `OWNER=` and `GROUP=`, and networkd refuses them in `User=` and `Group=` for TUN/TAP `.netdev` files. Use `udevadm verify` or `udevadm test` to check existing rules.

Source: systemd-v258-news.md

### Udev rules can dump an event as JSON
Version boundary: Added in v259

Use `OPTIONS="dump-json"` in a udev rule to emit the event state at that point, in a format similar to `udevadm test --json=short`.

```udev
SUBSYSTEM=="block", OPTIONS="dump-json"
```

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Non-system device owners work again with warnings
Version boundary: Changed in v260

Udev again accepts non-system users and groups in `OWNER=` and `GROUP=`, and networkd again accepts them in `User=` and `Group=` for TUN/TAP `.netdev` files. Both log warnings because this support is deprecated, discouraged, and scheduled for removal in a future release.

Source: systemd-v260-news.md

### Udev identifies internal and external devices
Version boundary: Added in v260

`ID_INTEGRATION` replaces `ID_INPUT_JOYSTICK_INTEGRATION` and applies to devices with `ID_BUS` set. For USB, a port with `removable` set to `fixed` gives `internal`, and `removable` or `unknown` gives `external`.

Source: systemd-v260-news.md

### Device removal takes precedence in udevadm wait
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

With `udevadm wait --removed`, waiting for removal takes precedence over waiting for device initialization.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Udev rules can match confidential virtualization
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

Udev rules accept `CONST{cvm}` as a match key for confidential virtualization.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Udev's control socket uses Varlink only
Version boundary: Removed in v262

`udevadm` always uses Varlink. `/run/udev/control` is a symlink to the Varlink socket and no longer accepts requests using the legacy protocol.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Device nodes and persistent names

### Persistent disk paths combine physical path and filesystem identity
Version boundary: Added in v256

Udev creates paths such as `/dev/disk/by-path/<path>/by-uuid/<uuid>` and `/dev/disk/by-path/<path>/by-label/<label>`. The physical path distinguishes devices with identical filesystem identifiers, such as a disk and its clone.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### NVMe symlinks without a namespace ID
Version boundary: Changed in v257

A `/dev/disk/by-id/nvme-*` symlink without a namespace identifier now points only to namespace 1 and is omitted if that namespace is absent. Use the symlinks that encode the namespace for stable references on multi-namespace devices.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Serial port device units require resources
Version boundary: Changed in v257

A serial port now appears as a `.device` unit only if it has an assigned I/O port or memory. A unit that depends on a serial device can no longer rely on a placeholder port appearing.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### X11 input drivers take over special-key remapping
Version boundary: Changed in v257

The X11 input drivers now handle the microphone-mute and touchpad-key remapping that systemd plans to remove from its keyboard hwdb in v258. To preserve the F20–F23 mappings for X11 applications that depend on them, update `xf86-input-evdev` to at least 2.11.0 and `xf86-input-libinput` to at least 1.5.0 before upgrading to systemd v258 or later.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Terminal devices default to mode 0600
Version boundary: Changed in v258

TTY and PTY device nodes default to mode `0600`, which makes `mesg n` the default. Packagers can restore the old default with the Meson option `-Dtty-mode=0620`.

Source: systemd-v258-news.md

### Udev exposes image partitions by designator
Version boundary: Added in v258

The `dissect_image` udev builtin identifies Discoverable Disk Image partitions by their role. New udev rules use it to create partition symlinks in `/dev/disk/by-designator/`.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Udev identifies virtual block device subsystems
Version boundary: Added in v259

Match `ID_BLOCK_SUBSYSTEM` in udev rules to distinguish virtual block devices such as loopback, device mapper, MD, and zram. Udev sets it only for block devices without a regular bus.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Udev creates GPIO symlinks by ID
Version boundary: Added in v259

GPIO devices now get udev-generated symlinks under `/dev/gpio/by-id/`.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### PTP device nodes allow unprivileged reads
Version boundary: Changed in v260

Udev now sets `/dev/ptp*` to mode `0664`, allowing unprivileged read-only access. Stable kernels should include the PTP permission fix that keeps clock changes write-restricted, present in Linux 6.15 and backported in 6.12.68, 6.6.122, 6.1.162, 5.15.199, and 5.10.249.

Source: systemd-v260-news.md

### Lower minimum backlight brightness at boot
Version boundary: Changed in v260

When restoring saved backlight brightness at boot, systemd now clamps it to a minimum of 1% (previously 5%). The clamp applies only during boot.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Virtual console font scaling
Version boundary: Added in v262

Set `FONT_SCALE=200%` in the vconsole configuration, or supply `vconsole.font_scale=200%` on the kernel command line or the `vconsole.font_scale` credential. Factors and percentages are accepted. Values round to the nearest supported scale, currently 100% or 200%.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Tmpfiles and offline roots

### Tmpfiles purge can delete pre-existing data
Version boundary: Added in v256

`systemd-tmpfiles --purge` can remove existing data at paths in the loaded tmpfiles rules, even if tmpfiles never created the data. In v256 the option can run against the global configuration. V256.1 requires explicit input. `systemd-tmpfiles --purge --dry-run ./app.conf` previews the effect for one file.

Source: systemd-lwn-v256-release.md

### Tmpfiles purge requires an opt-in flag
Version boundary: Changed in v257

`systemd-tmpfiles --purge` now acts only on rules marked with `$`. To make an existing directory rule eligible for purging, use a type such as `d$ /var/lib/example 0750 root root -`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Tmpfiles symlinks that require an existing target
Version boundary: Added in v257

Use `L? /run/example - - - - /usr/share/example` to create a symlink only when `/usr/share/example` exists. Tmpfiles skips the rule when the target is absent.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### The legacy lock directory is deprecated
Version boundary: Deprecated in v258

Systemd schedules its support for `/run/lock/` for removal in v259. Software that still needs that path can ship a `tmpfiles.d` rule to create it. Services should store locks in a directory allocated by `RuntimeDirectory=`, and programs run directly by users should use `$XDG_RUNTIME_DIR`.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Tmpfiles rejects unused argument fields
Version boundary: Changed in v262

A nonempty argument on a line type that has no use for that field now causes tmpfiles configuration rejection. Audit shipped snippets that previously only generated a warning.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Tmpfiles ages apply to removal entries during cleaning
Version boundary: Changed in v262

`systemd-tmpfiles --clean` now honors the age field on `r` and `R` entries.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Tmpfiles data-directory specifier
Version boundary: Added in v262

`%D` expands to `/usr/share` in system mode and to `$XDG_DATA_HOME` in user mode.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Offline-root helpers label files using the target SELinux policy
Version boundary: Changed in v262

With `--root=` or `--image=`, tools such as `systemd-firstboot`, `systemd-sysusers`, and `systemd-tmpfiles` use the target's SELinux policy and look up labels without the alternate-root prefix. If the target's `/etc/selinux/config` specifies `SELINUXTYPE=`, that policy must be present in the target.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Sysctl

### Sysctl can verify writes by reading values back
Version boundary: Added in v262

`systemd-sysctl --verify` treats failed readbacks and mismatched values as write failures. Verification is off by default because kernels can normalize values. For exact checks, the notes call for `--strict` and targeted configuration.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysctl runtime snippets can be saved and removed
Version boundary: Added in v262

`systemd-sysctl --save=FILENAME` writes loaded settings into a snippet under `/run/sysctl.d/` before applying them. `--revert=FILENAME` removes the named runtime snippet before reading the remaining configuration.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
