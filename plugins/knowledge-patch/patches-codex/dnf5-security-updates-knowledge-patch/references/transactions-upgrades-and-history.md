# Transactions, Upgrades, and History

## Upgrade selection and resolution

### Repository and vendor selection during upgrades

Release-note attribution: `5.2.16.0`.

`--from-repo` enables and validates the named repositories. For `upgrade` and `distro-sync`, the option restricts package selection only when you supply package arguments.

```sh
sudo dnf5 upgrade --from-repo=updates bash
```

With `upgrade --from-repo`, dependencies can come from any enabled repository. `upgrade --from-vendor` bypasses vendor-change checks for explicitly requested packages, while dependencies can still be subject to vendor-change policy.

### Check-upgrade JSON

`dnf5 check-upgrade --json` returns an object keyed by CLI output section, with arrays of package records containing `name`, `arch`, `evr`, and `repository`. Records in the Obsoleting packages section also have an `obsoletes` array of package records. Exit status `100` indicates available updates and `0` indicates none.

### Upgrade download destination

On `upgrade`, setting `--destdir` also enables `--downloadonly`.

```sh
sudo dnf5 upgrade --destdir=./rpms bash
```

### Empty transactions

Starting in 5.4.5.0, DNF5 skips transaction execution when resolution yields an empty transaction.

### Obsoletes across architectures

Starting in 5.4.8.0, the solver compares versions of obsoleted packages across architectures when resolving replacements.

## Comps environments, groups, and reasons

### Environment transactions

Release-note attribution: `5.3.0.0`.

Use `dnf5 environment install`, `dnf5 environment remove`, and `dnf5 environment upgrade` to manage a comps environment by its spec.

```sh
sudo dnf5 environment install workstation-product-environment
```

### Comps group and environment selection

Release-note attribution: `5.4.0.0`.

A group upgrade upgrades all packages that belong to the group, and install operations skip groups and environments that are already installed. In 5.4.1.0, environment info lists default groups and environment install and upgrade include them.

### Upgrading comps definitions

`dnf5 upgrade` accepts `@<group-spec>` and `@<environment-spec>` to synchronize either kind of installed comps item with its available definition.

### Stored comps XML

Release-note attribution: `5.3.0.0`.

DNF5 stores group and environment XML in the `groups/` and `environments/` subdirectories, respectively.

### Package-free group marking

Replace `group mark install` and `group mark remove` with `group install --no-packages` and `group remove --no-packages`, respectively. For example, `dnf5 group install --no-packages development-tools` records the group as installed without installing packages.

### Changing package install reasons

Use `dnf5 mark user bash` in place of `mark install` and `dnf5 mark dependency bash` in place of `mark remove`. The new `mark weak` subcommand records a weak-dependency reason.

### Marking a package as a group member

Use `sudo dnf5 mark group xfce-desktop vim-enhanced` to associate an already installed package with a comps group. Operations such as `group remove` can then treat it as a group member.

### Package reasons and system state

Release-note attribution: `5.4.0.0`.

Changes to or from the group install reason now update DNF5's recorded package state. In 5.4.3.0, installing through DNF5 a package already installed directly with `rpm` also updates that state.

### Protected packages

Release-note attribution: `5.4.0.0`.

DNF5 treats protected packages as user-installed in every transaction. In 5.4.3.0, removal reports protected packages that depend on the target, and the repository-level `protected_packages` option is deprecated.

### Newly formed leaves

`--show-new-leaves` reports both newly installed leaf packages and installed packages that become leaves as a result of the transaction.

## Removal and install-only limits

### Removal matching

`remove` matches NEVRA or file provides. For a virtual capability, first identify its installed provider and then pass the package name to `remove`.

### Removing old package versions

Release-note attribution: `5.4.0.0`.

Use `sudo dnf5 remove --oldinstallonly` in 5.4.1.0 or later to remove old install-only packages. In 5.4.3.0, `sudo dnf5 remove --duplicates` removes older duplicate packages.

### Install-only package limits

Starting in 5.4.7.0, a transaction enforces `installonly_limit` for an install-only package only when that package is involved in the transaction. An unrelated transaction leaves excess versions installed.

## Locks and transaction checks

### System repository locking and revalidation

Release-note attribution: `5.4.0.0`.

The 5.4.0.0 notes describe holding the system repository lock from loading the system repository until exit. 5.4.1.0 reports details of the concurrent transaction on lock contention, and 5.4.2.1 moves the lock to `/var/lib/dnf/system-repo.lock`.

5.4.7.0 locks the system repository while loading it, then acquires the lock again and verifies the installed state when running a transaction. A change to that state between loading and execution can invalidate the prepared transaction.

### Lock bypass scope

`--skip-file-locks` skips file locks generally. Use `--setopt=skip_system_repo_lock=true` to bypass only the system repository lock, which unprivileged readers can also acquire.

### RPM test transactions

`--setopt=tsflags=test` downloads packages and runs RPM checks, including file-conflict checks, without installing packages. Signature verification during the test can permanently import OpenPGP keys.

## History inspection and timestamps

### State and history paths

`system_state_dir` defaults to `/usr/lib/sysimage/libdnf5`. The history database follows this path by default, and `transaction_history_dir` can set its location independently.

### History selectors and output

Use `dnf5 history list` for the transaction list and `dnf5 history info 42` for a specific transaction. Positional arguments are transaction IDs, so filter by package with `dnf5 history list --contains-pkgs=bash`. `history info` prints a separate section per selected transaction.

### Relative history selectors and ranges

Use `last-1` for the transaction before the most recent one or `4..8` for an inclusive range of IDs.

```sh
dnf5 history info last-1
dnf5 history list 4..8
```

### History JSON

Release-note attribution: `5.3.0.0`.

```sh
dnf5 history list --json
dnf5 history info --json 42
```

Both `history list --json` and `history info --json` return arrays, including `[]` for no matches, and share `id`, `start_time` and `end_time` (Unix seconds), `user_id`, `status`, and `releasever`. Read the command line from `command_line` in list output, which also has `altered_count`, or from `description` in info output, which adds `rpmdb_version_begin`, `rpmdb_version_end`, `user_name`, `comment`, and `packages` records with `nevra`, `action`, `reason`, and `repository`. Info includes `groups` or `environments` only if they changed.

### History item actions

In 5.4.7.0, the `dnf5 history list` table shows the item actions in each transaction, with a letter for install-reason changes.

### Reproducible transaction history

Release-note attribution: `5.4.0.0`.

Set `SOURCE_DATE_EPOCH` to a Unix timestamp to control transaction history timestamps and make the ordering of transaction packages and history package records deterministic.

## Saving, replaying, and reversing transactions

### Offline and stored transaction data

Release-note attribution: `5.3.0.0`, `5.4.0.0`.

In 5.2.17.0, all commands that compose a transaction support `--offline` and `--store`. Saving a transaction with `--store` overrides `keepcache` so its downloaded packages are retained.

```sh
sudo dnf5 install --store=./saved jq
```

Offline transactions stage their downloaded RPMs under `/var/lib/dnf`.

`--store` prefixes repository IDs in the serialized transaction. The system repository ID is exempt from prefixing.

In 5.4.1.0, offline transactions and transactions saved with `--store` can reuse packages already in the cache.

### Stored history directories

`dnf5 history store --output=./saved 42` writes the transaction JSON into a directory, with `./transaction` used if you omit `--output`. Replay takes the directory with `dnf5 replay ./saved`, which can also contain RPMs and comps data from a transaction saved with `--store`.

### Replay privileges

Starting in 5.2.17.0, `replay` requires privileges. Run it as root or use `sudo dnf5 replay ./saved`.

### Redoing interrupted transactions

`dnf5 history redo` takes one transaction and automatically applies `--ignore-extras` and `--ignore-installed`. It also reapplies the recorded install reasons to packages already installed, which is useful when finishing an interrupted transaction.

### Replay validation

`dnf5 replay` requires `transaction.json` in the saved directory and checks that the recorded actions can be reproduced against the installed packages and versions. `--ignore-extras` turns extra packages pulled into the transaction into warnings, and `--ignore-installed` does the same for installed-state mismatches. The latter can skip already installed packages, group and environment upgrades for items that are absent, or removals of absent items, potentially leaving an empty transaction.

### History undo tolerances

`dnf5 history undo` accepts the replay flags `--ignore-extras` and `--ignore-installed`, as in `dnf5 history undo --ignore-extras 42`.

### Skipping actions in replay and history

In `replay`, `--skip-unavailable` skips stored packages missing on the target and `--skip-broken` drops actions with unsolvable dependencies. `history undo`, `redo`, and `rollback` support `--skip-unavailable` for actions that cannot be performed, and `rollback` also accepts `--ignore-extras` and `--ignore-installed`.

## Offline upgrades, boot logs, and finish actions

### Staging a major release upgrade

`system-upgrade download` requires the target `--releasever`, uses it for all enabled repositories, and resolves the upgrade with `distro-sync` semantics by default. Pass `--no-downgrade` to keep newer installed versions. The staged upgrade uses the shared offline commands, including `offline status` to inspect it and `offline clean` to discard it and its cached packages.

```sh
sudo dnf5 --refresh upgrade
sudo dnf5 system-upgrade download --releasever=43
sudo dnf5 offline reboot
```

### Offline boot logs

`dnf5 offline log` lists boots where offline transactions were attempted. Select a boot with `--number`, as in `dnf5 offline log --number=-1` for the latest attempt.

### Offline reboot and poweroff

`dnf5 offline reboot --poweroff` reboots to apply the staged transaction, then powers off after success. A failed transaction still ends in a reboot. Set `DNF_SYSTEM_UPGRADE_NO_REBOOT` to suppress automatic reboots and poweroffs by DNF5.

### Offline reboot inhibitors

Starting in 5.4.7.0, `dnf5 offline reboot` waits for shutdown inhibitors and reports progress while waiting.

## Experimental manifests

### Experimental manifest commands

Release-note attribution: `5.3.0.0`.

The experimental manifest plugin has separate `dnf5 manifest new` and `dnf5 manifest resolve` subcommands. The plugin reports duplicate repository IDs and missing source RPMs as errors.

### Manifest input files

5.4.7.0 switches manifest inputs from the rpm-lockfile-prototype format to the libpkgmanifest input format. Use `packages.input.yaml` in place of `rpms.in.yaml`.

### Manifest repository and download options

Release-note attribution: `5.4.0.0`.

The manifest plugin accepts `--use-host-repos` to include repositories configured on the host. In 5.4.3.0, it downloads packages by checksum and accepts `--per-arch` to split downloads by base architecture.

### Manifest installation checksums

In 5.4.7.0, `manifest install` requires exact checksum matches, and manifests record checksums for installed packages when available. The plugin requires libpkgmanifest 0.5.10 or later for the `hdr_checksum` field.

### Missing manifest packages

In 5.4.7.0, `manifest download` and `manifest install` report all missing packages.

### Manifest resolution output

Starting in 5.4.6.0, `dnf5 manifest resolve` prints a transaction table.

Release-note attributions for this topic: `2026-09-rpm-software-management-dnf5-release-notes`, `2026-11-rpm-software-management-dnf5-release-notes`.
