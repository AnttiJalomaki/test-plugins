# Security Advisories and Automatic Updates

## Advisory selection and minimal upgrades

### Advisory command migration

Use explicit subcommands such as `dnf5 advisory summary` or `dnf5 advisory list`, and replace `--sec-severity` with `--advisory-severities`. Positional specs select advisory IDs, so use `dnf5 advisory list --contains-pkgs=bash` to filter by package. `group list` and `group info` also accept `--contains-pkgs` for group membership.

### Advisory availability on the CLI

The default `--available` scope selects advisories containing newer versions of installed packages. Use `--updates` to also require a newer package version to be available, `--installed` for advisories containing versions equal to or older than the installed version, or `--all` for advisories covering any version of installed packages.

```sh
dnf5 advisory list --updates --security
```

### Package and severity filters

`--contains-pkgs` accepts comma-separated package-name globs and matches installed packages only. Advisory type and severity filters combine with OR, so the example includes all security advisories and any advisories rated Important within the default availability scope. The severity list accepts `critical`, `important`, `moderate`, `low`, and `none`.

```sh
dnf5 advisory list --security --advisory-severities=important
```

### Bugzilla and CVE references

Use `--bzs` with numeric Bugzilla IDs or `--cves` with CVE IDs. Both accept comma-separated lists, and install or upgrade fails if a supplied ID has no matching advisory unless you pass `--skip-unavailable`. To match any reference of a given kind, use `--with-bz` or `--with-cve`. In the text output of `advisory list`, these flags put the reference ID in the first column.

```sh
dnf5 advisory list --with-cve --contains-pkgs='kernel*'
```

### Minimum versions and advisory upgrade selection

`dnf5 upgrade --minimal` selects the lowest available package versions that fix advisories, and `check-upgrade --minimal` reports those versions. By default this covers bugfix, enhancement, security, and new-package advisories. Filters such as `--security` or `--advisories=ID1,ID2` narrow the advisories used to choose the minimum.

```sh
dnf5 check-upgrade --minimal --security
```

5.4.5.0 fixes a case where an advisory-filtered upgrade could omit an eligible update whose epoch-version-release (EVR) had a lower internal solver ID.

### Minimal upgrade for a specific RHEL 10 advisory

Use `dnf upgrade-minimal --advisory=ID` on RHEL 10 when applying a specific advisory with the smallest package version change that delivers the fix.

```sh
sudo dnf upgrade-minimal --advisory=RHSA-2019:0997
```

### Advisory JSON

Release-note attribution: `5.3.0.0`.

Advisory commands suppress error messages in JSON mode.

`advisory list --json` returns an array with `name`, `type`, `severity`, `nevra`, and `buildtime`. With `--with-cve` or `--with-bz`, the name, type, severity, and build time keys gain an `advisory_` prefix, and rows add a `references` array with `reference_id` and `reference_type`.

`advisory info --json` uses capitalized keys such as `Name`, `Severity`, and `Issued`. Its `references` entries use `Title`, `Id`, `Type`, and `Url`, and its `collections` object can contain `packages` (NEVRAs) and `modules` (NSVCAs). Both subcommands return `[]` for no matches and report standardized times as Unix timestamps.

```sh
dnf5 advisory list --json --with-cve
```

## Automatic update packages and timers

### Distribution packages and timers

Upstream DNF5 documents `dnf5-automatic.timer`. Fedora 41+ installs `dnf5-plugin-automatic` under either that package name or `dnf-automatic` and uses `dnf-automatic.timer` for all update modes. Rocky Linux 10 documents installing `dnf-automatic` and enabling `dnf-automatic.timer`.

```sh
sudo systemctl enable --now dnf-automatic.timer
```

### Dedicated DNF Automatic timers

The RHEL 10 `dnf-automatic` package provides `dnf-automatic-download.timer`, `dnf-automatic-install.timer`, and `dnf-automatic-notifyonly.timer` for download-only, download-and-install, and notification modes, respectively. These timers override `download_updates` and `apply_updates` in the `[commands]` section of `/etc/dnf/automatic.conf`.

```sh
sudo systemctl enable --now dnf-automatic-install.timer
```

## Automatic update configuration

### Configuration layers

`dnf5 automatic` reads defaults from `/usr/share/dnf5/dnf5-plugins/automatic.conf`, then applies overrides from `/etc/dnf/automatic.conf`. Supply only the settings you want to change and use `[base]` in that file to override DNF's main configuration for automatic runs.

### Update selection and distro-sync

Release-note attribution: `5.4.0.0`.

Under `[commands]`, `upgrade_type = default` selects all available updates, while `upgrade_type = security` selects updates with an issued security advisory. On DNF5 5.4.3.0 and later, use `upgrade_type = distro-sync` to synchronize to enabled repositories, allowing the transaction to downgrade packages to match repository versions.

```ini
[commands]
upgrade_type = security
apply_updates = True
```

### Download and installation modes

The timer follows `[commands]`. The defaults are `download_updates = True` and `apply_updates = False`, and enabling installation also enables downloading. Updates downloaded without installation stay cached until the next successful DNF transaction. For one-off runs, set both flags explicitly when you need notification-only or download-only behavior, or use `--installupdates` to force both downloading and installation.

```sh
# Notify only
sudo dnf5 automatic --no-downloadupdates --no-installupdates
# Download only
sudo dnf5 automatic --downloadupdates --no-installupdates
```

### Network checks and scheduling delays

Under `[commands]`, `network_online_timeout` defaults to 60 seconds and `0` skips network detection. `random_sleep` defaults to `0` seconds and only applies when the command receives `--timer`. The systemd timer adds its own random delay of up to one hour by default.

The DNF5 Automatic network availability check supports IPv6 starting in 5.4.7.0, so an IPv6-only connection can satisfy the network wait.

### Reboots after installation

Under `[commands]`, `reboot` defaults to `never`. Use `when-changed` to reboot after any applied update or `when-needed` for changes that require a reboot, such as a kernel or systemd update. The default `reboot_command` schedules a reboot in five minutes. Set `reboot_command = shutdown -r` to skip that delay.

## Automatic reports

### Automatic failure reports

The `[emitters]` setting `send_error_messages` was removed. DNF5 Automatic always reports failed operations through its configured emitters.

### Report destinations

Under `[emitters]`, `emit_via` accepts a space-separated list chosen from `stdio` (the default), `motd`, `command`, `command_email`, and `email`. `motd` writes to `/etc/motd.d/dnf5-automatic`, `system_name` overrides the hostname in reports, and `emit_no_updates = True` also reports successful runs that found or installed no updates.

### Reports sent to commands

In `[command]`, `command_format` defaults to `cat` and supports `{body}`. In `[command_email]`, the default command is `mail -Ssendwait -s {subject} -r {email_from} {email_to}`, where `{email_to}` expands to a space-separated list of recipients. Both use `stdin_format = {body}` by default.

```ini
[emitters]
emit_via = command

[command]
command_format = logger -t dnf5-automatic
stdin_format = {body}
```

### SMTP reports

Release-note attribution: `5.4.0.0`.

In 5.4.1.0, the Automatic email emitter fails if libcurl was built without SMTP support.

The `email` emitter reads SMTP credentials from `~/.netrc`. In `[email]`, `email_tls` accepts `no` (the default), `yes` for TLS on connect, and `starttls` for a TLS upgrade. On Fedora, `sudo dnf5 swap libcurl-minimal libcurl` installs a libcurl build with SMTP support.

```ini
[emitters]
emit_via = email

[email]
email_from = updates@example.org
email_to = ops@example.org
email_host = smtp.example.org
email_port = 587
email_tls = starttls
```

## Package signatures and local keys

### Package signature settings

`pkg_gpgcheck` is the preferred repository setting for package signatures, with `gpgcheck` kept as a compatibility spelling. Use `localpkg_gpgcheck` for RPM files passed directly on the command line. The `--no-gpgchecks` switch skips package signature checks only when RPM policy permits it.

### Package signature checking

Release-note attribution: `5.4.0.0`.

In 5.4.1.0, RPM transactions honor `localpkg_gpgcheck` and the `nocrypto` transaction flag per package, and callers can query a package's effective setting with `is_pkg_gpgcheck_enabled()`. 5.4.3.0 adds the `gpgcheck_policy` configuration option to control signature checking.

### Trusted local key imports

5.4.7.0 adds `auto_import_local_keys` to enable automatic key imports from trusted local directories. The build-time `AUTO_IMPORT_KEYS_DIR` option sets a directory for this feature, and DNF5 can trust multiple directories.

## Reboot, service, and process checks

### Reboot and service recommendations

`dnf5 needs-restarting` defaults to the old `--reboothint` behavior and also recommends a reboot when a package associated with a `reboot_suggested` advisory was installed or updated. With `--services`, recommendations depend on updates to the service's package or its dependencies since service start.

5.4.5.0 restores DNF4's restart-safety semantics when `dnf5 needs-restarting --services` selects units to report.

Starting in 5.4.6.0, administrators can configure extra packages for `dnf5 needs-restarting` to consider when recommending a reboot. Updates to those packages can then trigger a reboot recommendation.

### Process-level restart checks

Release-note attribution: `5.3.0.0`.

`dnf5 needs-restarting --processes` (`-p`) lists affected processes by PID and command line. Add `--exclude-services` to omit processes managed by systemd services.

```sh
dnf5 needs-restarting --processes --exclude-services
```

### Restart check exit status

`dnf5 needs-restarting` exits `1` for a reboot recommendation, and `--services` exits `1` when any systemd unit needs restarting. Both modes return `0` when no action is recommended.

### Restart check JSON fields

`needs-restarting --json` always returns a one-element array with `type: "reboot"`, boolean `reboot_required`, a `packages` array, and a `documentation` URL. With `--services`, it returns `type: "unit"` records with `unit`. With `--processes`, it returns `type: "process"` records with integer `pid`, array `cmdline`, and `package`. Both listing modes return `[]` when no restart is recommended.

Release-note attributions for this topic: `2026-09-rpm-software-management-dnf5-release-notes`, `2026-11-rpm-software-management-dnf5-release-notes`.
