# Packages, Runtimes, and Development

## Application Streams and DNF transactions

### Non-modular Application Streams (10.0)

RHEL 10 distributes no modular AppStream content. Use `dnf install` with the RPM package name, and replace module references in Kickstart `%packages` sections as part of migrating away from the deprecated `module` command.

### DNF file lists are loaded on demand (10.0)

DNF skips filelists metadata by default and loads it automatically for file-related arguments. For a transaction that fails to resolve a package's file-path dependency, retry with `--setopt=optional_metadata_types=filelists` or add `filelists` to `optional_metadata_types` in `/etc/dnf/dnf.conf`.

### Weak dependency handling during upgrades (10.0)

`exclude_from_weak_autodetect` now defaults to `true`. DNF, PackageKit, and microdnf install newly recommended packages during an upgrade and leave previously unmet weak dependencies alone. Set `exclude_from_weak_autodetect=False` in `/etc/dnf/dnf.conf` to restore the prior behavior.

### DNF removal by RPM name (10.0-update-2)

`dnf remove-n <name>` now matches only RPM names, so a repeat run cannot select a package solely through its `Provides` metadata.

### DNF cleanup exit status (10.0-update-2)

`dnf remove --duplicates` and `dnf remove --oldinstallonly` each return exit status 0 and leave stderr empty when there are no eligible packages.

### DNF entitlement clock skew (10.1)

`subscription-manager` reports a clock difference greater than two seconds on DNF stdout and logs it to `/var/log/rhsm/rhsm.log` at `DEBUG`. Differences greater than 15 minutes are logged at `WARNING`.

## Repository generation and package state

### Repository metadata defaults (10.0)

`createrepo_c` now defaults to zstd compression and skips SQLite metadata unless requested with `--database` or generated separately with `sqliterepo_c`. It writes one compressed `group` metadata entry. Repositories serving RHEL 7 YUM clients can use `modifyrepo_c` to recreate the old group metadata layout.

### RPM database location (10.0)

The RPM database now resides at `/usr/lib/sysimage/rpm`. Include that path when snapshotting package state.

### Original RPM package digests (10.1)

RPM records SHA-256 and SHA-512 digests of the whole package when it is installed, so automation can compare the installed record with an RPM file. Use `%_pkgverify_digests` to select the recorded digest algorithms.

```sh
rpm -q --qf '[%{packagedigestalgos:hashalgo} %{packagedigests}\n]' bash
```

### RPM owner and group resolution (10.2)

RPM now uses NSS to resolve non-local owners and groups on the host. An alternate installation root uses only the target's local account files, and `%_passwd_path` or `%_group_path` can select local files explicitly.

### RPM verification with multiple signatures (10.2)

RPM and DNF accept a package with at least one valid, trusted signature and zero invalid signatures even when another signature is reported as `NOTTRUSTED`. A signature can be marked `NOTTRUSTED` when its algorithm is disabled by system crypto policy.

## RPM specs and build tooling

### Explicit patch numbers in RPM specs (10.0)

Replace a bare `%patch` with `%patch 0` or `%patch -P 0` to apply patch zero.

### RPM spec-local dependency generators (10.1)

Use `%_local_file_attrs` to register a colon-separated list of file attributes within an RPM spec. Define the matching generator and path macros in the same spec to use the attributes during the build.

```spec
Source1: foobar.sh
%define _local_file_attrs foobar
%define __foobar_path .*
%define __foobar_provides %{SOURCE1}
```

### Multilib RPM build package removal schedule (10.0-update-2)

`multilib-rpm-config` is deprecated in RHEL 10 and scheduled for removal in RHEL 11. Use native RPM build tools for new packaging workflows.

## Compiler, library, and debugger compatibility

### Compiler and library upgrade compatibility (10.0)

GCC targets x86-64-v3 by default on x86 and uses IEEE 128-bit `long double` on `ppc64le`, where that ABI is incompatible with RHEL 8 and older builds. RHEL 10 removes i686 multilib linking, and applications built with an older TBB must be rebuilt for the shipped TBB library.

### GCC Toolset 15 activation (10.1)

Run `gcc-toolset-15-env gcc --version` to execute a command in the toolset, or invoke `gcc-toolset-15-env` alone to open a shell. Toolset 15 uses this script in place of `scl enable` and drops its bundled Annobin and `dwz`.

### Compiler targets and glibc ABI (10.1)

LLVM 20 drops the 32-bit ARM and MIPS backends in RHEL. On `x86_64`, glibc now provides `GLIBC_ABI_GNU2_TLS` and `GLIBC_ABI_DT_X86_64_PLT`, and its `<sched.h>` now exposes `sched_setattr` and `sched_getattr` for advanced scheduling policies such as `SCHED_DEADLINE`.

### LLVM IR migration (10.2)

LLVM Toolset 21 uses `captures(none)` in place of `nocapture` and removes constant-expression forms such as `mul`. Use `callbr` for inline assembly with indirect labels, since ordinary inline assembly calls no longer accept label operands.

### Debugging tool interfaces (10.1)

`debuginfod` accepts `--listen-address` for a specific IPv4 or IPv6 bind address and `--cors` for web clients. Valgrind's `--modify-fds=high` with `--track-fds=yes` allocates high-numbered file descriptors first, and Helgrind's `--check-cond-signal-mutex=yes` restores the now-disabled-by-default warning for condition signals issued without a locked mutex.

### Go Toolset upgrade and ARM64 linker (10.0-update-2)

Advisory `RHSA-2025:10677` updates the RHEL 10 Go Toolset to 1.24.4. The toolset is a rolling Application Stream that supports only the latest version, and Go uses `ld.bfd` as its default linker on `aarch64`.

### GCC Toolset 13 build image (10.1-update-2)

The `gcc-toolset-13-toolchain` base image is deprecated and may be removed in a future release.

## Language runtimes and Java distributions

### Node.js 24 versioned executables (10.1)

Install the Technology Preview `nodejs24` RPM and use `/usr/bin/node-24`, `/usr/bin/npm-24`, and `/usr/bin/npx-24` in scripts. The `rhel10/nodejs-24` and `rhel10/nodejs-24-minimal` container images are also available.

### Node.js FIPS options (10.2)

The `nodejs22` and `nodejs24` builds use system OpenSSL and inherit host FIPS mode and crypto policy. Remove `--enable-fips` and `--force-fips` from launchers because either flag causes the process to exit with an error.

### Versioned language stacks (10.2)

RHEL 10.2 offers the `python3.14`, `ruby4.0`, and `php8.4` RPM stacks. The corresponding container images include `rhel10/python-314-minimal`, `rhel10/ruby-40`, and `rhel10/php-84`.

### Database and runtime availability (10.1)

RHEL 10.1 adds PostGIS for PostgreSQL and supplies .NET 10 LTS and OpenJDK 25 LTS.

### Semeru 21 JDK package (10.0-update-2)

Install `java-21-ibm-semeru-certified-jdk-devel` from the RHEL Supplementary repository to use Semeru 21.

## Database upgrades

### PostgreSQL 18 upgrade checksums (10.2)

PostgreSQL 18 is available as `postgresql18` and the `rhel10/postgresql-18` container image. New clusters enable data-page checksums by default, so match the source and target settings before running `pg_upgrade` on an older cluster.

### MariaDB 11.8 package and migration (10.2)

Install `mariadb11.8-server` for MariaDB 11.8, which defaults to `utf8mb4`. Remove `innodb_defragment` from existing configurations and account for the SELinux enforcement issue that blocks Galera replication after a 10.11 to 11.8 upgrade.
