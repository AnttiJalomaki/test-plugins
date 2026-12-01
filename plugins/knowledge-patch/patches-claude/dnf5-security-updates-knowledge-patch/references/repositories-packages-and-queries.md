# Repositories, Packages, and Queries

## Defining repositories and persistent overrides

### Repository definition order

The default `reposdir` search order is `/etc/yum.repos.d/`, `/etc/distro.repos.d/`, then `/usr/share/dnf5/repos.d/`. When a repository ID is defined more than once, DNF5 uses the first definition and logs an error for subsequent definitions.

### Repository drop-in overrides

Files in `/usr/share/dnf5/repos.override.d/` and `/etc/dnf/repos.override.d/` modify existing repositories after loading their definitions. DNF5 sorts the override filenames together, keeps the `/etc` file for each duplicate filename, and applies the last matching setting. For example, put this in `/etc/dnf/repos.override.d/90-internal.repo` to update all matching repository IDs.

```ini
[internal-*]
skip_if_unavailable = false
```

### Invalid repository IDs

An invalid repository ID now fails both `--disable-repo=REPO_ID` and repository-scoped overrides such as `--setopt=REPO_ID.enabled=0`. Check IDs in scripts that used either option with optional repositories.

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

### Persistent repository enable and disable[^v5400]

In 5.4.1.0, `dnf5 config-manager enable updates` persists the enabled state of the `updates` repository. Use `dnf5 config-manager disable updates` to disable it.

### Configuring repositories created by plugins[^november-notes]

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

### COPR base URL substitution[^v5300]

COPR repository base URL templates can use `$distname`. DNF5 substitutes the distribution name when expanding the URL.

### Source and debuginfo repository IDs

For a binary repository named `foo`, use `foo-source` and `foo-debuginfo`. For `foo-rpms`, DNF5 expects `foo-source-rpms` and `foo-debug-rpms`.

## Filtering by repository and vendor

### Selecting packages by installation repository[^v52160][^v5400]

Use `--installed-from-repo=<repo-id>` to select packages by their recorded installation repository. It is supported by `repoquery`, `list`, `info`, `do`, `swap`, `upgrade`, `downgrade`, `distro-sync`, `reinstall`, and `remove`.

```sh
dnf5 repoquery --installed --installed-from-repo=updates
```

In 5.4.2.1, `dnf5 list --installed-from-repo=updates` implies `--installed`.

### Source repository selection[^v52160]

`--from-repo` enables and validates the named repositories. For `upgrade` and `distro-sync`, the option restricts package selection only when you supply package arguments.

```sh
sudo dnf5 upgrade --from-repo=updates bash
```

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

### Download repository and vendor filters

`download --from-repo` enables the named repositories and restricts where explicitly requested packages or provides are looked up. With `--resolve`, dependencies can come from any enabled repository. `--from-vendor` also filters explicit requests and bypasses their vendor-change checks, while dependency resolution still applies vendor-change policies when `allow_vendor_change=0`. Vendor lists accept globs and can escape embedded spaces with `\`.

```sh
dnf5 download --from-repo=updates --resolve bash
```

### Repository and vendor filters during upgrades

With `upgrade --from-repo`, dependencies can come from any enabled repository. `upgrade --from-vendor` bypasses vendor-change checks for explicitly requested packages, while dependencies can still be subject to vendor-change policy.

## Downloading and synchronizing packages

### Source RPM options

Use `dnf5 download --srpm --destdir=./rpms bash` with `download` and `dnf5 repoquery --sourcerpm bash` with `repoquery`. Both previously used `--source`, and `download` now accepts only `--destdir` for its destination.

### Downloading debug artifacts[^v5400]

Use `dnf5 download --debuginfo bash` to get debuginfo and `dnf5 download --debugsource bash` to get debug source.

### Downloading from source and debug repositories

`download --srpm`, `--debuginfo`, and `--debugsource` each enable the corresponding repositories for all enabled binary repositories.

### Download mirror URLs

`download --url --allmirrors` prints the available mirror URLs for each package as a space-separated list. Repeat `--urlprotocol` to allow multiple protocols from `http`, `https`, `ftp`, and `file`, as in `dnf5 download --url --allmirrors --urlprotocol=https --urlprotocol=http bash`.

### Per-mirror download limit[^v5300]

Set `max_downloads_per_mirror` to cap concurrent downloads from each mirror.

```sh
dnf5 --setopt=max_downloads_per_mirror=2 upgrade
```

### Reposync comps metadata

Replace `reposync --downloadcomps` with `dnf5 reposync --download-metadata`. This downloads all available repository metadata, including comps.

### Reposync build-time filter and status[^v5400]

In 5.4.3.0, `dnf5 reposync --min-buildtime 2026-02-17` filters packages by minimum build date. The command exits nonzero if any package fails to download.

### Reposync version limit[^november-notes]

Starting in 5.4.7.0, `reposync --latest-limit=N` limits the sync to the N newest versions of each package.

```sh
dnf5 reposync --latest-limit=2
```

### Repomanage plugin

The `repomanage` command plugin is available starting with DNF5 5.2.17.0.

## Searching packages and dependencies

### Field-specific search[^v5300]

Use `--name-only` or `--summary-only` to restrict `dnf5 search` to a package name or summary.

```sh
dnf5 search --name-only kernel
dnf5 search --summary-only 'web server'
```

### Query aliases across the Fedora transition[^november-notes]

For the Fedora 41 transition, replace `whatprovides` with `dnf5 provides /usr/bin/bash` for a file lookup. The standalone `list-updateinfo` command was removed, while `dnf5 updateinfo list` still works through the `updateinfo` alias.

5.4.7.0 restores `whatprovides` as an alias for `provides`. For example, `dnf5 whatprovides /usr/bin/bash` looks up packages that provide that file.

### Available package listings

An explicit `list --available` or `info --available` can include versions that are already installed. In `list` output, installed packages with no recorded repository show `<unknown>` in the repository column.

### Query diagnostics[^september-notes]

In 5.4.5.0, `dnf5 search`, `list`, `provides`, and `repoquery` report when no repositories are enabled. `list` also reports package specs that match nothing.

### System summary command[^september-notes]

Starting in 5.4.5.0, `dnf5 status` prints summary statistics for the system.

### JSON output for package and health checks[^v5400]

`dnf5 check-upgrade --json` and `dnf5 list --json` provide machine-readable output. 5.4.1.0 adds JSON output for `needs-restarting` and `repoclosure` and documents `--json` for `repo`.

### Repository JSON fields

`dnf5 repo list --json` returns an array with `id`, `name`, and boolean `is_enabled` on each object. `dnf5 repo info --all --json` returns an array that also includes disabled repositories and adds fields such as `repo_file_path`, `base_url` (an array of URLs with variables expanded), `gpg_key` (an array), `available_pkgs`, `pkgs`, and `size` (bytes).

### Repoquery dependency providers

Pass the relationship directly to `--providers-of`. For example, replace `repoquery --resolve --requires glibc` with `dnf5 repoquery --providers-of=requires glibc`.

### Repoquery dependency traversal

`--recursive` works with `--whatrequires` to follow reverse requirements and with `--providers-of=requires` to follow providers of requirements, repeating until the result stops growing. `--available`, `--installed`, and `--arch` constrain providers and packages added during traversal. `--exactdeps` works with `--whatrequires` or `--whatdepends` to match the supplied capability directly.

```sh
dnf5 repoquery --installed --whatrequires=bash --recursive
dnf5 repoquery --providers-of=requires --recursive bash
```

### File and dependency checks

Pass file paths as a comma-separated list to `repoquery --file`, and use `dnf5 check --dependencies` in place of `repoquery --unsatisfied`. Pass package specs to `repoclosure` as positional arguments in place of `--pkg`.

### Dependency tree command[^november-notes]

5.4.7.0 adds the `dnf5 deptree` command plugin for viewing package dependency trees.

### Repoquery install reasons

`repoquery --userinstalled` returns explicitly requested packages, packages installed through comps groups or module profiles, and packages with an unknown reason. Configured excludes can affect this set, and `%{reason}` reports the exact install reason.

```sh
dnf5 repoquery --userinstalled --queryformat '%{name} %{reason}\n'
```

### Repoquery source package records

`dnf5 repoquery --srpm bash` enables source repositories and returns the source package records corresponding to the filtered result. The `--sourcerpm` formatting switch prints the source RPM names recorded on the selected packages.

### Repoquery formatting and repository origin

Use an explicit newline in custom formats, as in `dnf5 repoquery --qf '%{name}\n' bash`. The `size` format tag was removed because it had different meanings for installed and available packages.

The default output uses `%{full_nevra}`, including epoch zero. Attribute switches such as `--requires` and `--files` are mutually exclusive with other formatting options and emit sorted, deduplicated lines. In a custom format, `%{repoid}` is the repository containing the package and `%{from_repo}` is its recorded installation origin, which is empty for available packages.

## Refreshing metadata and managing caches

### Repository metadata expiration[^v5300]

Repository metadata expires as soon as its age reaches `metadata_expire`, including at exact equality.

### Metadata expiry and read-only commands

With `check_config_file_age=true` (the default), a configuration file newer than its cached repository metadata can trigger expiry. Some commands, including `group list`, can use expired metadata, so run `dnf5 --refresh group list` when you need current results.

### Repository metadata cache age[^november-notes]

5.4.7.0 adds repository metadata cache age to DNF5's output. The reported age is updated after a repository refresh.

### Refresh with a custom cache[^november-notes]

5.4.8.0 fixes repository metadata refresh when `cachedir` is set to a non-default path.

### Unavailable repositories

`skip_if_unavailable=true` lets DNF5 continue after disabling a repository it cannot synchronize. The upstream default is `false` and distributions can override it. Combine the setting with `--refresh` to check repository accessibility even when metadata is cached.

### Makecache scheduling and refresh

Replace `makecache --timer` and `metadata_timer_sync` with `OnUnitInactiveSec` in `dnf5-makecache.timer` and `ConditionACPower` in `dnf5-makecache.service`. Use `dnf5 --refresh makecache` when you need to force a refresh.

### Separate user and system caches

The default user cache is `~/.cache/libdnf5` and the default `system_cachedir` is `/var/cache/libdnf5`. DNF5 copies metadata to the user cache when it is empty or invalid.

### Cache-only configuration

`cacheonly` takes `all`, `metadata`, or `none`. For example, use `dnf5 --setopt=cacheonly=metadata upgrade` to allow RPM downloads while using cached metadata.

### Optional repository metadata

`optional_metadata_types` defaults to `comps,updateinfo`. Add `filelists` when a workflow needs file-list metadata, as in `dnf5 --setopt=optional_metadata_types=comps,updateinfo,filelists repoquery --file=/usr/bin/bash`.

### Delta RPM configuration

`deltarpm`, `deltarpm_percentage`, and `retries` are deprecated. The old `retries` setting controlled package re-downloads after delta RPM errors.

## Locking package versions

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

[^v52160]: Source batch: 5.2.16.0. Specific release qualifications are retained in the guidance.
[^v5300]: Source batch: 5.3.0.0. Specific release qualifications are retained in the guidance.
[^v5400]: Source batch: 5.4.0.0. Specific release qualifications are retained in the guidance.
[^september-notes]: Source batch: 2026-09-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
[^november-notes]: Source batch: 2026-11-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
