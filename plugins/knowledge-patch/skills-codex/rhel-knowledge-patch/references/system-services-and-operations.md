# System Services and Operations

## Reboots and scheduled jobs

### Soft reboots
Version boundary: Added in 10.1

A systemd soft reboot restarts userspace and, in image mode, switches to a staged image update if one exists. It applies certain userspace updates while leaving the running kernel, kpatch state, and firmware initialization untouched. Updated kernel modules can mismatch the running kernel after a soft reboot.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Login session class for cron jobs
Version boundary: Added in 10.2

Set `XDG_SESSION_CLASS=background-light` in a crontab to launch cron sessions without starting a `systemd --user` manager.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Mail and file transfer services

### Postfix map backend
Version boundary: Changed in 10.0

Postfix defaults to LMDB, and its previous Berkeley DB backend is unavailable. Convert existing Berkeley DB maps when upgrading.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### FTP packages
Version boundary: Deprecated in 10.0

`ftp`, `lftp`, and `vsftpd` are deprecated and will be removed in a future major release. The documented migration options are OpenSSH `sftp` and WebDAV served by Apache httpd.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

## Time synchronization

### Running ptp4l with reduced privileges
Version boundary: Added in 10.2

After updating the udev rules, reboot or retrigger udev for `/dev/ptp*` so the devices acquire the `clock` group, then add `user linuxptp` to `[global]` in `/etc/ptp4l.conf`. If you set `uds_address` or `uds_ro_address` explicitly, move those sockets under `/run/ptp`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Default chrony source on IBM Z
Version boundary: Changed in 10.2

On `s390x` the default chrony configuration uses the platform's Server Time Protocol reference clock.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Logging and diagnostic reports

### Rsyslog state files after log moves
Version boundary: Added in 10.1

Enable the `imfile` parameter `deleteStateOnFileMove` to clean up obsolete state files when monitored logs move or rotate. The release notes list both module-level and per-action settings.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### sos collect archive format
Version boundary: Changed in 10.1

With `sos` 4.10, `sos collect` writes an uncompressed `.tar` archive in place of its previous `.tar.xz` or `.tar.bz2` output.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Per-user SSH data in sos reports
Version boundary: Changed in 10.1

The `sos` SSH plugin now omits per-user `.ssh` configuration by default. Set `ssh.userconfs=on` to include it.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Monitoring and telemetry

### OpenTelemetry metrics in PCP
Version boundary: Added in 10.2

Use `pmdaopentelemetry` to ingest OTLP JSON from HTTP(S) endpoints, files, or executables. It manages the PCP metric namespace dynamically and supports regex rules for filtering metrics and labels.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Exporting PCP metrics as OpenTelemetry data
Version boundary: Added in 10.2

Send `Accept: application/json` to `pmproxy` at `/metrics` for OpenTelemetry `resourceMetrics` JSON. The default remains OpenMetrics text. `pcp2opentelemetry` exports live or archived PCP data in OpenTelemetry format.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Crash dumps and recovery images

### Crash-dump configuration for image mode
Version boundary: unversioned, documented as of 2025-11-11

Default image-mode installations omit `crashkernel=` and therefore do not produce crash dumps. Set the `crashkernel=` kernel argument when building or installing the image to enable dumps.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Kdump to encrypted storage
Version boundary: Added in 10.2

On x86_64, run `kdumpctl setup-crypttab` to opt in to passing the LUKS volume key to the crash kernel so it can write `vmcore` to a LUKS-encrypted volume.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### ReaR recovery image names
Version boundary: Changed in 10.0

The default `ISO_VOLID` is now `REAR-ISO`. On IBM Z, `OUTPUT=IPL` is deprecated in favor of `OUTPUT=RAMDISK`, which writes `kernel-$RAMDISK_SUFFIX` and `initramfs-$RAMDISK_SUFFIX.img`. Set `RAMDISK_SUFFIX` in `/etc/rear/local.conf` to override its hostname default.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### IBM Z IPL recovery filenames
Version boundary: Changed in 10.1

With the deprecated ReaR `OUTPUT=IPL` method on IBM Z, recovery scripts can again expect the RHEL 9 filenames `vmlinuz-$kernel_version` and `initrd.cgz`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### ReaR recovery images on ARM
Version boundary: Added in 10.1

Relax and Recover is available on `aarch64` as a Technology Preview. The preview provides ISO, USB, and PXE outputs.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Desktop applications and editors

### Firefox Flatpak application ID
Version boundary: Changed in 10.0

The Firefox Flatpak ID changed from `org.mozilla.Firefox` to `org.mozilla.firefox`. Use the lowercase ID for installation and launch.

```sh
flatpak install rhel org.mozilla.firefox
flatpak run org.mozilla.firefox
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### vi command selection
Version boundary: Changed in 10.2

When both `vim-minimal` and `vim-enhanced` are installed, `vi` launches the minimal editor. Run `vim` to start the enhanced editor.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>
