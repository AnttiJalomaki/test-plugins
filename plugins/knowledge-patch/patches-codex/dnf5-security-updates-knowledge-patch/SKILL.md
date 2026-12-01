---
name: dnf5-security-updates-knowledge-patch
description: DNF5
version: "5.4.8.0"
license: MIT
metadata:
  author: Nevaberry
---


# DNF5 Security Updates

Load this skill when migrating DNF4 workflows, selecting advisory updates,
configuring automatic updates, managing repositories or transactions, or
integrating DNF5 through D-Bus, libdnf5, plugins, and Ansible.

The references contain command examples, configuration behavior, API details,
and the Fedora, Rocky Linux, and RHEL distinctions relevant to these tasks.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migration and platform notes](references/migration-and-platform-notes.md) | CLI replacements, ABI compatibility, Fedora and RHEL behavior, packaging and builds |
| [Configuration, policies, and plugins](references/configuration-policies-and-plugins.md) | Configuration precedence, variables, vendor policies, caches, plugins, terminal output |
| [Repositories, packages, and queries](references/repositories-packages-and-queries.md) | Repository edits, origin filters, downloads, repoquery, versionlock, reposync |
| [Security and automatic updates](references/security-and-automatic-updates.md) | Advisory filters and JSON, minimal updates, timers, emitters, signatures, restart checks |
| [Transactions, upgrades, and history](references/transactions-upgrades-and-history.md) | Comps, reasons, locks, history, replay, offline upgrades, experimental manifests |
| [Automation, APIs, and Ansible](references/automation-apis-and-ansible.md) | D-Bus sessions and signals, libdnf5 APIs, native plugins, Ansible behavior |

## Compatibility changes and deprecations

Skip 5.4.3.0 when upgrading: it can crash applications built against 5.4.2.1 or
earlier, including PackageKit. 5.4.4.0 restores compatibility by removing
`libdnf5::base::Transaction::persistence`. The move from libdnf5 5.1 to 5.2 also
breaks API and ABI compatibility; port and rebuild applications targeting 5.1.

In 5.4.7.0, use `plugin_conf_dir`; `pluginconfpath` is deprecated. The libdnf5
plugin `rhsm` is renamed to `rhsm-container`; use the new name for selection.
`enabled` in `ConfigMain` is deprecated, as are `deltarpm`,
`deltarpm_percentage`, and `retries`. The repository-level `protected_packages`
option is deprecated in 5.4.3.0.

Use `DNF5_FORCE_COLUMNS` in place of `FORCE_COLUMNS` from 5.4.4.0.
5.4.5.0 removes the fallback; 5.4.6.0 fixes transaction-table handling of
`DNF5_FORCE_COLUMNS` and non-TTY output width.

For short option values, use `-x bash` rather than `-x=bash`, which passes the
pattern `=bash`. Invalid repository IDs fail both `--disable-repo=REPO_ID`
and repository-scoped overrides such as `--setopt=REPO_ID.enabled=0`.

Replace `strict=False` with `skip_broken=True` for unsolvable dependencies and
`skip_unavailable=True` for unavailable requests. The `upgrade` CLI drops
`--skip-broken`; use `--best` or `--no-best` for candidate selection. Upstream
`best` defaults to true. `upgrade`, `downgrade`, `distro-sync`, and `mark` fail
on arguments matching no installed package unless `--skip-unavailable` is used.

Use `--setopt` with `ip_resolve`, `obsoletes`, and `rpmverbosity` in place of
`-4`/`-6`, the global `--obsoletes`, and `--rpmverbosity`, respectively.
`--noautoremove` applies only to `remove`; other commands use
`--setopt=clean_requirements_on_remove=False`.

The `do` command replaces `shell`: pass actions as command-line arguments.
Use explicit advisory subcommands and replace `--sec-severity` with
`--advisory-severities`. Advisory positional specs select advisory IDs;
`--contains-pkgs` filters by package. `whatprovides` is restored as an alias
for `provides` in 5.4.7.0.

## Select security fixes and interpret advisory output

The default advisory `--available` scope selects advisories containing newer
versions of installed packages. `--updates` additionally requires an available
newer package; `--installed` selects equal or older versions, and `--all`
covers any version of installed packages.

```sh
dnf5 advisory list --updates --security
dnf5 check-upgrade --minimal --security
```

`upgrade --minimal` chooses the lowest available versions fixing advisories.
Without filters, it covers bugfix, enhancement, security, and new-package
advisories. Use `--security` or `--advisories=ID1,ID2` to narrow that selection.

Advisory type and severity filters combine with OR. For example,
`--security --advisory-severities=important` includes all security advisories
and any Important advisories within the availability scope. Severity values
are `critical`, `important`, `moderate`, `low`, and `none`.

`--contains-pkgs` accepts comma-separated package-name globs and matches only
installed packages. `--bzs` and `--cves` accept comma-separated IDs; install
or upgrade fails on an ID with no matching advisory unless
`--skip-unavailable` is supplied. `--with-bz` and `--with-cve` match reference
presence and put the reference ID first in advisory-list text output.

Advisory list JSON and info JSON have different key casing and shapes.
Both return `[]` for no matches and Unix timestamps for times. Advisory
commands suppress error messages in JSON mode. See the security reference
for the reference-related field changes and nested collections.

On RHEL 10, use `dnf upgrade-minimal --advisory=ID` for the smallest package
version change delivering a specific advisory's fix.

## Configure automatic security updates

`dnf5 automatic` reads packaged defaults from
`/usr/share/dnf5/dnf5-plugins/automatic.conf`, then overrides from
`/etc/dnf/automatic.conf`. Supply only changed settings; `[base]` overrides
DNF's main configuration for automatic runs.

```ini
[commands]
upgrade_type = security
apply_updates = True
```

The defaults are `download_updates = True` and `apply_updates = False`.
Enabling installation also enables downloading. Updates downloaded without
installation remain cached until the next successful DNF transaction.
`upgrade_type = default` selects all updates; `security` requires an issued
security advisory. From 5.4.3.0, `distro-sync` can downgrade to repository versions.

Upstream documents `dnf5-automatic.timer`. Fedora 41+ uses
`dnf-automatic.timer` for all modes and installs `dnf5-plugin-automatic` under
that package name or `dnf-automatic`. Rocky Linux 10 documents
`dnf-automatic` with `dnf-automatic.timer`.

RHEL 10 supplies `dnf-automatic-download.timer`,
`dnf-automatic-install.timer`, and `dnf-automatic-notifyonly.timer`.
Those timers override `download_updates` and `apply_updates` in `[commands]`.

For one-off notification-only or download-only runs, set both flags explicitly:

```sh
sudo dnf5 automatic --no-downloadupdates --no-installupdates
sudo dnf5 automatic --downloadupdates --no-installupdates
```

`reboot` defaults to `never`; `when-changed` reboots after any applied update
and `when-needed` after changes requiring a reboot. The default reboot command
waits five minutes. Automatic always reports failed operations through its
configured emitters; `send_error_messages` was removed.

## Repository selection and vendor policies

`--installed-from-repo=<repo-id>` selects by recorded installation repository.
In 5.4.2.1, `list --installed-from-repo=updates` implies `--installed`.
`--from-repo` enables and validates named repositories. For `upgrade` and
`distro-sync`, it restricts selection only when package arguments are supplied.
With `upgrade --from-repo`, dependencies can come from any enabled repository.

`upgrade --from-vendor` bypasses vendor-change checks for explicitly requested
packages; dependencies can still be subject to policy. `allow_vendor_change`
applies to upgrades; `downgrade` and `distro-sync` do not support it.

In 5.4.7.0, use `--with-vendor-policy=…`, `--clear-vendor-policies`, and
`--disable-vendor-policy-source=…` for per-run policy selection.
`--allow-vendor-change-to=…` and `--allow-vendor-change-from=…` allow changes
to or away from a specified vendor. `dnf5 --dump-vendor-policies` inspects
loaded policies. A policy's `repoid` checks an incoming candidate's repository
and an outgoing package's recorded installation repository.

Use `config-manager` for persistent repository changes; repository edits go
to drop-in overrides. `setopt` can configure plugin-created repositories from
5.4.7.0. `reposync --latest-limit=N` limits each package to its N newest
versions, and `dnf5 deptree` displays dependency trees from that release.

## Transactions, offline work, and restart checks

`check-upgrade --json` returns an object keyed by output section. Exit status
`100` means updates are available and `0` means none. DNF5 returns `2` for
argument parsing errors and generally `1` for command-processing errors.

`--store` retains downloaded packages regardless of `keepcache`; replay takes
a directory containing `transaction.json` and requires privileges from
5.2.17.0. `history redo` takes one transaction, automatically applies
`--ignore-extras` and `--ignore-installed`, and reapplies recorded install
reasons even to already installed packages.
See the transaction reference for replay validation and skip semantics.

`system-upgrade download` requires the target `--releasever`, applies it to
all enabled repositories, and defaults to `distro-sync` semantics.
`--no-downgrade` keeps newer installed versions. `offline status` inspects
staged work; `offline clean` discards it and its cached packages.

`offline reboot --poweroff` reboots to apply the transaction, then powers off
after success; a failed transaction still ends in a reboot. In 5.4.7.0,
`offline reboot` waits for shutdown inhibitors and reports waiting progress.

In 5.4.7.0, DNF5 locks the system repository while loading, then reacquires
the lock and verifies installed state during execution; changes can invalidate
the prepared transaction. `installonly_limit` is enforced only for an
install-only package involved in that transaction.

`needs-restarting` exits `1` for a reboot recommendation. With `--services`,
it exits `1` when a systemd unit needs restarting; both modes return `0`
when no action is recommended. `--processes` (`-p`) lists PID and command line;
`--exclude-services` omits processes managed by systemd services.

The experimental manifest plugin uses `packages.input.yaml` instead of
`rpms.in.yaml` in 5.4.7.0. `manifest install` requires exact checksums;
installed-package checksums are recorded when available. The plugin requires
libpkgmanifest 0.5.10 or later for `hdr_checksum`.

## Automation contracts

For D-Bus, queue jobs, call `Goal.resolve()`, then `Goal.do_transaction()`.
Resolution results are `0` for clean, `1` for resolved with information or
warnings, and `2` for failure. From 5.4.7.0, subsequent session calls must use
the same bus connection that opened the session.

Drain streamed package-query pipes while the daemon writes: a full pipe has
a 30-second timeout. Match the transfer ID to `write_to_fd_finished` for
completion. From 5.4.8.0, query errors can arrive through that signal; a
returned transfer ID alone does not establish success.

`ansible.builtin.dnf5` needs `python3-libdnf5` on the module host. Its security
and bugfix filters apply with `state: latest` and also constrain dependencies.
It supports check and diff modes, but not `async`; `lock_timeout` and
`validate_certs` are accepted no-ops. See the API reference for interpreter
selection, plugin controls, downgrade behavior, and result fields.
