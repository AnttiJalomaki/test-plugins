# Package Management, RPM, and Base-System Packaging

## Package managers and repositories

### DNF5 transaction history and DNF4 fallback
Version boundary: Changed in Fedora 41

With `dnf` now invoking DNF5, use `dnf4` from `python3-dnf` for legacy commands or plugins. DNF5 attempts to import install reasons on its first transaction and then maintains its own history and install reasons, so mixing the two tools can cause dependencies to escape autoremove.

Source: <https://fedoraproject.org/wiki/Changes/SwitchToDnf5>

### DNF5 automatic updates and transaction hooks
Version boundary: Changed in Fedora 41

`dnf5-plugin-automatic` replaces `dnf-automatic` on upgrade. To reproduce DNF4 Snapper hooks in DNF5, use the Actions plugin, which can run external commands before and after a transaction.

Source: <https://fedoraproject.org/wiki/Changes/SwitchToDnf5>

### Cross-release repository queries
Version boundary: Added in Fedora 41

Install `fedora-repoquery` to query Fedora, EPEL, ELN, and CentOS Stream package repositories from one system. Run `fedora-repoquery --help` for the repository selection options.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#repoquery-tool>

### Repository metadata for Fedora composes
Version boundary: Changed in Fedora 41

Fedora moves the systems that produce release composes to `createrepo_c` newer than 1.0 and changes repository metadata settings. The change targets Rawhide, Fedora 41, and subsequent releases, with most settings for Fedora 40 and earlier preserved.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Upgrade_systems_to_createrepo_c_1.0_and_change_repositories_metadata_settings>

### Expired DNF5 repository keys
Version boundary: Changed in Fedora 42

A libdnf5 plugin enabled by default checks for expired repository keys before transactions. Interactive sessions prompt for confirmation before removing each expired key, while noninteractive workflows require no change.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#dnf-expired-pgp-keys-management>

### PackageKit uses DNF5
Version boundary: Changed in Fedora 44

PackageKit clients now perform package operations through the DNF5 backend, which uses libdnf5.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#PackageKit-DNF5>

### Nix package manager
Version boundary: Added in Fedora 44

Fedora packages the Nix functional package manager.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Nix_package_tool>

## RPM compatibility and queries

### Fedora's RPM 6 defaults
Version boundary: Changed in Fedora 43

Fedora 43 defaults to v4 package generation and legacy signature-checking mode. Upstream RPM 6.0 defaults to building v6 packages and enforcing signature checks.

```sh
rpmbuild --define '_rpmformat 6' -ba example.spec
```

Source: <https://fedoraproject.org/wiki/Changes/RPM-6.0>, <https://rpm.org/releases/6.0.0#compatibility-notes>

### RPM v6 package compatibility
Version boundary: Added in RPM 6.0.0 (Fedora 43)

RPM v6 packages support 64-bit file sizes and per-file MIME information, and exclude external dependency generator mode. RPM 4.6 or later can query them, 4.12 or later can unpack them, and 4.14 or later can verify and install them with limitations.

Source: <https://rpm.org/releases/6.0.0#compatibility-notes>

### Older RPM package compatibility
Version boundary: Changed in RPM 6.0.0 (Fedora 43)

RPM 6 removes v3 installation support and retains the ability to query v3 packages with `rpm` and unpack them with `rpm2cpio`. Under upstream RPM 6 defaults, verification of v4 packages built with RPM older than 4.14 fails because they rely on obsolete MD5 and SHA-1 digests.

Source: <https://rpm.org/releases/6.0.0#compatibility-notes>

### RPM query interfaces
Version boundary: Changed in RPM 6.0.0 (Fedora 43)

RPM adds the `RPMFORMAT` and `OPENPGP` query tags, the `:hashalgo` formatter, and `--filemime` for per-file MIME information. It removes the `--pkgid` and `--hdrid` query switches.

```sh
rpm -qp --qf '%{RPMFORMAT}\n' example.rpm
```

Source: <https://rpm.org/releases/6.0.0>

## RPM signing and keystores

### RPM keyring commands
Version boundary: Changed in RPM 6.0.0 (Fedora 43)

Use `rpmkeys` or the librpm keyring API in place of manipulating `gpg-pubkey` pseudo-packages, which is deprecated. Update scripts to use full fingerprints with `rpmkeys`. The `--import` command updates existing keys and accepts piped input, `--export` exports keys, and `--rebuild` can migrate between keystore backends.

```sh
rpmkeys --import RPM-GPG-KEY-example
```

Source: <https://fedoraproject.org/wiki/Changes/RPM-6.0>, <https://rpm.org/releases/6.0.0>

### RPM signing and multiple signatures
Version boundary: Changed in RPM 6.0.0 (Fedora 43)

`rpmsign --addsign` preserves existing signatures and supports multiple signatures by default for v6 packages, or with `--rpmv6` for v4 packages. Use `rpmsign --resign` to replace all existing signatures with a new one.

```sh
rpmsign --addsign --rpmv6 example.rpm
```

Source: <https://rpm.org/releases/6.0.0>

### RPM signer and build-time signing configuration
Version boundary: Changed in RPM 6.0.0 (Fedora 43)

Select the signing key with `%_openpgp_sign_id`, which falls back to `%{?_gpg_name}`, and set `%_openpgp_sign` to `gpg` or `sq`, with the latter requiring `sequoia-sq` 1.0 or later. Defining `%_openpgp_autosign_id` enables signing at build time, and existing custom `%__gpg_sign_cmd` overrides no longer work as written.

```rpm-spec
# ~/.rpmmacros
%_openpgp_sign gpg
%_openpgp_sign_id Example Build Key
```

Source: <https://rpm.org/releases/6.0.0>, <https://fedoraproject.org/wiki/Changes/RPM-6.0>

### librpm keyring interfaces
Version boundary: Added in RPM 6.0.0 (Fedora 43)

Use `rpmtxnImportPubkey()`, `rpmtxnDeletePubkey()`, and `rpmtxnRebuildKeystore()` to operate on a transaction's persistent key store. Use `rpmKeyringLookupKey()` for lookup and `rpmKeyringInitIterator()`, `rpmKeyringIteratorNext()`, and `rpmKeyringIteratorFree()` to iterate over its keys.

Source: <https://rpm.org/releases/6.0.0>

### GnuPG subpackages
Version boundary: Changed in Fedora 43

Fedora splits the core GnuPG tools and optional utilities into separate RPMs. Dependencies that assumed the monolithic `gnupg2` package provided an optional utility need to account for the split.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Modular_GnuPG_packaging>

## RPM builds and dependencies

### RPM packaging interfaces
Version boundary: Added in Fedora 41

RPM 4.20 supports declarative build systems, spec-local dependency generators, file-trigger scriptlet arguments, and the sysusers `m` directive. Builds get a guaranteed per-build directory, and RPM exposes a public plugin API.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#rpm-4-20>

### RPM dependencies on the Git executable
Version boundary: Changed in Fedora 42

Packages that need only the `git` executable should depend on `git-core`.

Source: <https://fedoraproject.org/wiki/Releases/42/ChangeSet#Switch_to_git-core>, <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#switch-to-git-core>

### GNOME Shell extension RPM dependencies
Version boundary: Added in Fedora 42

The `gnome-shell-extension-rpm-macros` dependency generator reads the shell versions declared in an extension's `metadata.json` and generates the binary RPM's GNOME Shell requirements.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#gnome-extension-dependency-generator>

### Package-specific RPM compiler flags
Version boundary: Added in Fedora 43

The `_pkg_extra_*flags` macros let an RPM spec append package-specific flags to Fedora's defaults.

```rpm-spec
%global _pkg_extra_cflags -Wcast-align
```

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Package-specific_RPM_Macros_For_Build_Flags>

### Static library debuginfo
Version boundary: Changed in Fedora 43

Fedora no longer strips static libraries by default during RPM builds. The updated debugedit handles their debuginfo so it is available when debugging statically linked code.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Let's_Preserve_Debuginfo_in_Static_Libraries>

### Automatic hardlinking in RPM builds
Version boundary: Changed in Fedora 44

Fedora's RPM build macros now hardlink identical files under `/usr` by default in a post-build step.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Hardlink_identical_files_in_packages_by_default>

### acpica-tools drops s390x
Version boundary: Removed in Fedora 41

The `acpica-tools` package drops big-endian support and is no longer built for `s390x`.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#acpica-tools:_Remove_Big_Endian_Support>

## RPM transactions and system integration

### /usr/bin and /usr/sbin unification
Version boundary: Changed in Fedora 42

New installs link `/usr/sbin` to `/usr/bin` and `/usr/local/sbin` to `/usr/local/bin`, removing `/usr/sbin` from the default `PATH`. Upgrades can defer the merge if files under `/usr/sbin` are still provided by packages that have yet to move them.

RPM's `%{_sbindir}` now expands to `%{_bindir}`. Specs may keep the macro, but packages that hardcode installation into `/usr/sbin` and use `%{_sbindir}` in `%files` must align the paths.

Source: <https://fedoraproject.org/wiki/Changes/Unify_bin_and_sbin>

### RPM creates system accounts from sysusers.d
Version boundary: Changed in Fedora 42

Fedora uses RPM's built-in account creation from the `sysusers.d` snippets shipped in package payloads, replacing per-package user-creation scriptlets. The snippets can declare system users and groups.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#sysusers.d-rpm-support>, <https://fedoraproject.org/wiki/Releases/42/ChangeSet#RPM_Support_For_Systemd_Sysusers.d>

### RPM scriptlet and trigger failures
Version boundary: Changed in RPM 6.0.0 (Fedora 43)

Scriptlet errors now contribute to the transaction result code, and failing `%triggerprein` or `%triggerun` scripts fail the associated install or erase operation. Lua `posix.fork()` and related calls are disabled in packages built with RPM 6.0 or later and still work in packages built with RPM 4.20 or earlier.

Source: <https://rpm.org/releases/6.0.0>

### RPM passwd and group lookup paths
Version boundary: Changed in RPM 6.0.0 (Fedora 43)

`%_passwd_path` and `%_group_path` accept colon-separated file paths, so RPM can take NSS information from multiple files.

Source: <https://rpm.org/releases/6.0.0#compatibility-notes>
