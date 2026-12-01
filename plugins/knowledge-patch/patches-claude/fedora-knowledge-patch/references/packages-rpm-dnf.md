# Package Management, RPM, and Base-System Packaging

## DNF transaction state, plugins, and software centers

### DNF5 transaction state (Fedora 41)

DNF5 shares the RPM database with DNF4 but keeps its own history and package install reasons. Its first transaction attempts to import install reasons from DNF4, so use one version for routine package changes to keep autoremove accurate and invoke `dnf4` explicitly when you need an old plugin.

### DNF5 automatic updates and transaction hooks (Fedora 41)

`dnf5-plugin-automatic` replaces `dnf-automatic` on upgrade. Use the DNF5 Actions plugin to run external commands before or after a transaction, including hooks previously handled by the DNF4 Snapper plugin. [Actions plugin examples](https://dnf5.readthedocs.io/en/latest/libdnf5_plugins/actions.8.html)

### DNF5 repository key expiry (Fedora 42)

A libdnf5 plugin enabled by default checks for expired repository signing keys before transactions. Interactive DNF5 runs prompt before removing each outdated key.

### PackageKit uses DNF5 (Fedora 44)

PackageKit now uses the libdnf5 backend, extending the DNF5 transition to PackageKit-based software centers. [PackageKit change](https://fedoraproject.org/wiki/Changes/PackageKit-DNF5)

## Repository queries and package manager availability

### Cross-distribution repository queries (Fedora 41)

Install `fedora-repoquery` to query Fedora, EPEL, ELN, and CentOS Stream repositories from one tool. Run `fedora-repoquery --help` for the supported targets.

### Nix is available from Fedora (Fedora 44)

Fedora now packages the Nix package manager as `nix`. [Nix package](https://fedoraproject.org/wiki/Changes/Nix_package_tool)

## RPM package formats, verification, and queries

### RPM 6 defaults and package format (Fedora 43)

Fedora 43 ships RPM 6 with v4 package generation and the legacy signature verification policy. Opt in to v6 for builds that need 64-bit file sizes, and test older consumers since verification and installation require RPM 4.14 or newer and have limitations. [Fedora defaults](https://fedoraproject.org/wiki/Changes/RPM-6.0) · [Format compatibility](https://rpm.org/releases/6.0.0#compatibility-notes)

```sh
rpmbuild --define '_rpmformat 6' -ba package.spec
```

### RPM verification of old packages (Fedora 43)

RPM 6 can query and extract v3 packages, with installation support removed. V4 packages built before RPM 4.14 can fail verification because they use obsolete digests. For packages with a strong signature, set `%_pkgverify_level` to `signature` to verify the signature alone. [RPM compatibility](https://rpm.org/releases/6.0.0#compatibility-notes)

### RPM query changes (Fedora 43)

Use `rpm -qp --qf '%{RPMFORMAT}\n' package.rpm` to distinguish formats 3, 4, and 6. RPM 6 adds the `OPENPGP` query tag and `--filemime` for per-file MIME information, and drops the `--pkgid` and `--hdrid` query switches. [Query changes](https://rpm.org/releases/6.0.0#general-use) · [Removed options](https://rpm.org/releases/6.0.0#other)

## RPM keyrings and signatures

### RPM keyring management (Fedora 43)

Use `rpmkeys --list`, `--export`, and `--delete` with full fingerprints where a key selector is required, and update parsers that expect short IDs in verification output. `rpmkeys --import KEYFILE` also refreshes an existing key and its stored handle, accepts piped input, and is the supported interface in place of manipulating `gpg-pubkey` pseudo-packages. [Fedora key handling](https://fedoraproject.org/wiki/Changes/RPM-6.0) · [RPM 6 changes](https://rpm.org/releases/6.0.0#general-use)

### RPM multiple signatures (Fedora 43)

`rpmsign --addsign` retains existing signatures, with multiple signatures supported by default on v6 packages and via `--rpmv6` on v4 packages. Use `rpmsign --resign` to replace all signatures with one. [Signing changes](https://rpm.org/releases/6.0.0#general-use)

```sh
rpmsign --addsign --rpmv6 package.rpm
```

### RPM signing configuration (Fedora 43)

Set `%_openpgp_sign_id` for the signing key and `%_openpgp_sign` to `gpg` or `sq` for the signing backend. Update custom `%__gpg_sign_cmd` overrides for the new parametric signing macros, and use `rpm-setup-autosign` or set `%_openpgp_autosign_id` to sign packages during local builds. [RPM 6 signing](https://rpm.org/releases/6.0.0#other) · [Automatic signing](https://rpm.org/releases/6.0.0#packaging)

## RPM accounts, scriptlets, and APIs

### RPM creates accounts from `sysusers.d` (Fedora 42)

Ship `sysusers.d` snippets in the RPM payload to declare system users and groups. Fedora 42 uses RPM’s built-in account creation in place of package-specific account creation scriptlets. [RPM account configuration](https://web.archive.org/web/20251209014623/https://github.com/rpm-software-management/rpm/blob/master/docs/manual/users_and_groups.md#users-and-groups)

### RPM scriptlet behavior (Fedora 43)

Scriptlet errors now affect the transaction result, and failures in `%triggerprein` or `%triggerun` fail the associated install or erase operation. Replace calls in the Lua `posix.fork()` family before rebuilding scriptlets with RPM 6, which disables those calls in newly built packages. [Transaction changes](https://rpm.org/releases/6.0.0#general-use) · [Lua compatibility](https://rpm.org/releases/6.0.0#compatibility-notes)

### librpm keyring and verification APIs (Fedora 43)

Use `rpmKeyringInitIterator()`, `rpmKeyringLookupKey()`, and `rpmKeyringModify()` for keyring access and `rpmtxnImportPubkey()` or `rpmtxnDeletePubkey()` for the persistent transaction key store. Set per-package verification with `rpmteSetVfyLevel()` in C or `te.SetVfyLevel()` in the Python bindings. [RPM API changes](https://rpm.org/releases/6.0.0#api-changes)

## Build interfaces, dependencies, and output files

### RPM 4.20 packaging interfaces (Fedora 41)

RPM 4.20 supports declarative build systems, spec-local dependency generators, arguments for file-trigger scriptlets, and the `m` directive in sysusers configuration.

### Separate dtrace build dependency (Fedora 41)

`/usr/bin/dtrace` moved out of `systemtap-sdt-devel`. If an RPM build invokes the tool, add `BuildRequires: /usr/bin/dtrace` to its spec.

### Package-specific compiler flags (Fedora 43)

Set a spec-local `%_pkg_extra_*flags` macro to append flags to Fedora’s defaults for that package. [Build flags change](https://fedoraproject.org/wiki/Changes/Package-specific_RPM_Macros_For_Build_Flags)

```spec
%global _pkg_extra_cflags -Wextra
```

### Static library debuginfo (Fedora 43)

Fedora RPM builds now preserve usable debuginfo in static archives by default. Remove any explicit stripping of `.a` files if the linked code needs to remain debuggable. [Static library change](https://fedoraproject.org/wiki/Changes/StaticLibraryPreserveDebuginfo)

### RPM builds hardlink identical files by default (Fedora 44)

Fedora's post-build macros hardlink identical files under `/usr` in the package build tree. Account for shared inodes in tools that inspect or modify the packaged files. [RPM hardlinking change](https://fedoraproject.org/wiki/Changes/Hardlink_identical_files_in_packages_by_default)

## Executable paths and package splits

### `/usr/bin` and `/usr/sbin` merge (Fedora 42)

Fresh installs link `/usr/sbin` to `/usr/bin` and `/usr/local/sbin` to `/usr/local/bin`, and the default `PATH` drops `/usr/sbin` after the merge. RPM maps `%{_sbindir}` to `%{_bindir}`, so fix specs that install to a hard-coded `/usr/sbin` but use `%{_sbindir}` in `%files`, and check for unconverted files if an upgrade reports that the merge is pending. [Change page](https://fedoraproject.org/wiki/Changes/Unify_bin_and_sbin#How_To_Test)

### GnuPG package split (Fedora 43)

Fedora splits the former `gnupg2` contents into core tools and separate RPMs for optional utilities. For builds and deployments that use an optional executable, depend on the RPM that now supplies it. [GnuPG packaging change](https://fedoraproject.org/wiki/Changes/Modular_GnuPG_Packaging)
