# Repositories, Packages, and Queries

## Persistent and temporary repositories

### Persistent repository edits and configuration dumps

Use `dnf5 config-manager addrepo` in place of `--add-repo` and `dnf5 config-manager setopt updates.enabled=0` in place of `--save --setopt` for repository edits, which are written to drop-in overrides. Run `dnf5 --dump-main-config`, `dnf5 --dump-repo-config=updates`, or `dnf5 --dump-variables` to inspect the effective values.

### Repository file creation

`dnf5 config-manager addrepo --from-repofile=URL_OR_PATH` validates and copies a `.repo` file into the first `reposdir`. For a settings-based definition, pass a nonempty `baseurl`, `mirrorlist`, or `metalink` with `--set`. DNF5 derives the ID from the URL unless you pass `--id`.

`--save-filename` sets the basename and DNF5 adds `.repo` if needed. `--add-or-replace` updates the destination file by repository ID, `--overwrite` replaces the whole file, and creation rejects IDs defined in another file.

```sh
sudo dnf5 config-manager addrepo --id=internal --set=baseurl=https://example.com/rpms/ --set=enabled=0
```

### Config-manager override targets

Repository `setopt`, `enable`, and `disable` write per-repository sections to `/etc/dnf/repos.override.d/99-config_manager.repo`, expanding globs against the repositories configured at the time. Use `sudo dnf5 config-manager unsetopt '*-debuginfo.skip_if_unavailable'` to remove those entries. Earlier layers can still supply the setting. Unqualified `setopt` and `unsetopt` edit the main file, normally `/etc/dnf/dnf.conf`.

### Persistent repository enable and disable

Release-note attribution: `5.4.0.0`.

In 5.4.1.0, `dnf5 config-manager enable updates` persists the enabled state of the `updates` repository. Use `dnf5 config-manager disable updates` to disable it.

### Configuring repositories created by plugins

Starting in 5.4.7.0, `dnf5 config-manager setopt` can set options for repositories created by plugins.

### Persistent repository variables

`config-manager setvar` and `unsetvar` edit the last directory in `varsdir`, normally `/etc/dnf/vars`. That directory takes precedence over earlier ones, so `unsetvar` can reveal an earlier value.

```sh
sudo dnf5 config-manager setvar --create-missing-dir channel=testing
sudo dnf5 config-manager unsetvar channel
```

### Temporary repositories

`--repofrompath=ID,PATH` adds a repository for one run and substitutes variables in both fields before creating it. Repeat the flag to add more repositories, use `--setopt=ID.option=value` to adjust their settings, or use `--repo=ID` to restrict the available package set to the selected repository. `--repo` also accepts comma-separated IDs and quoted globs.

```sh
dnf5 --repofrompath=local,file:///srv/rpmrepo --repo=local repoquery bash
```

### Host configuration for an installroot

`--installroot` requires an absolute path. Pass `--use-host-config` to read configuration and variable definitions from the host when operating on that root.

### COPR installroot diagnostic

In 5.4.5.0, COPR prints a `--use-host-config` hint when no repositories are configured for an installroot.

### COPR base URL substitution

Release-note attribution: `5.3.0.0`.

COPR repository base URL templates can use `$distname`. DNF5 substitutes the distribution name when expanding the URL.

## Selecting repositories and package origins

### Recorded installation repositories

Release-note attribution: `5.2.16.0`, `5.4.0.0`.

Use `--installed-from-repo=<repo-id>` to select packages by their recorded installation repository. It is supported by `repoquery`, `list`, `info`, `do`, `swap`, `upgrade`, `downgrade`, `distro-sync`, `reinstall`, and `remove`.

```sh
dnf5 repoquery --installed --installed-from-repo=updates
```

In 5.4.2.1, `dnf5 list --installed-from-repo=updates` implies `--installed`.

### Repository-origin extras

For the old `repository-packages REPO_ID list --extras`, use `dnf5 repoquery --installed-from-repo=REPO_ID --extras`. Add `--info` to `repoquery` for the detailed form.

### Repository-specific reinstall

Replace `repository-packages REPO_ID reinstall-old` with `dnf5 reinstall --installed-from-repo=REPO_ID --from-repo=REPO_ID '*'`. To reproduce the broader `reinstall` fallback, retry with only `--from-repo` when you intend to include packages originally installed from other repositories.

### Retiring packages from a repository

Replace `repository-packages REPO_ID remove-or-distro-sync` with a sync followed by a separate removal. For `remove-or-reinstall`, use `dnf5 --disable-repo=oldrepo reinstall --installed-from-repo=oldrepo --skip-unavailable '*'` as the first step.

```sh
dnf5 --disable-repo=oldrepo distro-sync --installed-from-repo=oldrepo
dnf5 remove --installed-from-repo=oldrepo '*'
```

## Downloading packages and source artifacts

### Download repository and vendor filters

`download --from-repo` enables the named repositories and restricts where explicitly requested packages or provides are looked up. With `--resolve`, dependencies can come from any enabled repository. `--from-vendor` also filters explicit requests and bypasses their vendor-change checks, while dependency resolution still applies vendor-change policies when `allow_vendor_change=0`. Vendor lists accept globs and can escape embedded spaces with `\`.

```sh
dnf5 download --from-repo=updates --resolve bash
```

### Per-mirror download limit

Release-note attribution: `5.3.0.0`.

Set `max_downloads_per_mirror` to cap concurrent downloads from each mirror.

```sh
dnf5 --setopt=max_downloads_per_mirror=2 upgrade
```

### Source RPM options

Use `dnf5 download --srpm --destdir=./rpms bash` with `download` and `dnf5 repoquery --sourcerpm bash` with `repoquery`. Both previously used `--source`, and `download` now accepts only `--destdir` for its destination.

### Downloading debug artifacts

Release-note attribution: `5.4.0.0`.

Use `dnf5 download --debuginfo bash` to get debuginfo and `dnf5 download --debugsource bash` to get debug source.

### Downloading from source and debug repositories

`download --srpm`, `--debuginfo`, and `--debugsource` each enable the corresponding repositories for all enabled binary repositories.

### Source and debuginfo repository IDs

For a binary repository named `foo`, use `foo-source` and `foo-debuginfo`. For `foo-rpms`, DNF5 expects `foo-source-rpms` and `foo-debug-rpms`.

### Download mirror URLs

`download --url --allmirrors` prints the available mirror URLs for each package as a space-separated list. Repeat `--urlprotocol` to allow multiple protocols from `http`, `https`, `ftp`, and `file`, as in `dnf5 download --url --allmirrors --urlprotocol=https --urlprotocol=http bash`.

## Repository synchronization and maintenance

### Reposync comps metadata

Replace `reposync --downloadcomps` with `dnf5 reposync --download-metadata`. This downloads all available repository metadata, including comps.

### Reposync build-time filter and status

Release-note attribution: `5.4.0.0`.

In 5.4.3.0, `dnf5 reposync --min-buildtime 2026-02-17` filters packages by minimum build date. The command exits nonzero if any package fails to download.

### Reposync version limit

Starting in 5.4.7.0, `reposync --latest-limit=N` limits the sync to the N newest versions of each package.

```sh
dnf5 reposync --latest-limit=2
```

### Repomanage plugin

The `repomanage` command plugin is available starting with DNF5 5.2.17.0.

## Package queries and output

### Field-specific search

Release-note attribution: `5.3.0.0`.

Use `--name-only` or `--summary-only` to restrict `dnf5 search` to a package name or summary.

```sh
dnf5 search --name-only kernel
dnf5 search --summary-only 'web server'
```

### Available package listings

An explicit `list --available` or `info --available` can include versions that are already installed. In `list` output, installed packages with no recorded repository show `<unknown>` in the repository column.

### Query diagnostics

In 5.4.5.0, `dnf5 search`, `list`, `provides`, and `repoquery` report when no repositories are enabled. `list` also reports package specs that match nothing.

### Dependency tree command

5.4.7.0 adds the `dnf5 deptree` command plugin for viewing package dependency trees.

### Repoquery dependency providers

Pass the relationship directly to `--providers-of`. For example, replace `repoquery --resolve --requires glibc` with `dnf5 repoquery --providers-of=requires glibc`.

### Repoquery dependency traversal

`--recursive` works with `--whatrequires` to follow reverse requirements and with `--providers-of=requires` to follow providers of requirements, repeating until the result stops growing. `--available`, `--installed`, and `--arch` constrain providers and packages added during traversal. `--exactdeps` works with `--whatrequires` or `--whatdepends` to match the supplied capability directly.

```sh
dnf5 repoquery --installed --whatrequires=bash --recursive
dnf5 repoquery --providers-of=requires --recursive bash
```

### Repoquery install reasons

`repoquery --userinstalled` returns explicitly requested packages, packages installed through comps groups or module profiles, and packages with an unknown reason. Configured excludes can affect this set, and `%{reason}` reports the exact install reason.

```sh
dnf5 repoquery --userinstalled --queryformat '%{name} %{reason}\n'
```

### Repoquery source package records

`dnf5 repoquery --srpm bash` enables source repositories and returns the source package records corresponding to the filtered result. The `--sourcerpm` formatting switch prints the source RPM names recorded on the selected packages.

### Repoquery formatting

Use an explicit newline in custom formats, as in `dnf5 repoquery --qf '%{name}\n' bash`. The `size` format tag was removed because it had different meanings for installed and available packages.

The default output uses `%{full_nevra}`, including epoch zero. Attribute switches such as `--requires` and `--files` are mutually exclusive with other formatting options and emit sorted, deduplicated lines. In a custom format, `%{repoid}` is the repository containing the package and `%{from_repo}` is its recorded installation origin, which is empty for available packages.

### File and dependency checks

Pass file paths as a comma-separated list to `repoquery --file`, and use `dnf5 check --dependencies` in place of `repoquery --unsatisfied`. Pass package specs to `repoclosure` as positional arguments in place of `--pkg`.

### Repository JSON fields

`dnf5 repo list --json` returns an array with `id`, `name`, and boolean `is_enabled` on each object. `dnf5 repo info --all --json` returns an array that also includes disabled repositories and adds fields such as `repo_file_path`, `base_url` (an array of URLs with variables expanded), `gpg_key` (an array), `available_pkgs`, `pkgs`, and `size` (bytes).

### Repository metadata cache age

5.4.7.0 adds repository metadata cache age to DNF5's output. The reported age is updated after a repository refresh.

### System summary command

Starting in 5.4.5.0, `dnf5 status` prints summary statistics for the system.

### JSON output for package and health checks

Release-note attribution: `5.4.0.0`.

`dnf5 check-upgrade --json` and `dnf5 list --json` provide machine-readable output. 5.4.1.0 adds JSON output for `needs-restarting` and `repoclosure` and documents `--json` for `repo`.

## Version locks

### Versionlock package selection

`versionlock add` looks for matching installed NEVRAs first and falls back to all currently available matches. `versionlock exclude` blocks matching versions, and both forms affect transactions only, so `repoquery`, `list`, and `info` can still show excluded versions.

```sh
sudo dnf5 versionlock add acpi
sudo dnf5 versionlock exclude iftop-1.2.3-7.fc38
```

### Versionlock TOML conditions

`/etc/dnf/versionlock.toml` uses `version = "1.0"` and `[[packages]]` entries with shell-style name globs. Conditions within an entry are ANDed, and entries are ORed. A condition takes `epoch`, `evr`, or `arch` as its key and supports `<`, `<=`, `=`, `>=`, `>`, and `!=`. This example allows `3 <= EVR < 4` for `acpi`.

```toml
version = "1.0"

[[packages]]
name = "acpi"

[[packages.conditions]]
key = "evr"
comparator = ">="
value = "3"

[[packages.conditions]]
key = "evr"
comparator = "<"
value = "4"
```

## Build dependencies

### Position-sensitive build dependencies

`builddep --spec` and `--srpm` apply to arguments that follow them. Use `dnf5 builddep --spec pkg1.spec.in --srpm pkg2.src.rpm` to mix inputs in one invocation.

### Build dependency source repositories

Starting in 5.2.17.0, `builddep` accepts `--from-repo` to select the repositories for the requested source packages.

```sh
sudo dnf5 builddep --from-repo=fedora-source bash
```

Release-note attributions for this topic: `2026-09-rpm-software-management-dnf5-release-notes`, `2026-11-rpm-software-management-dnf5-release-notes`.
