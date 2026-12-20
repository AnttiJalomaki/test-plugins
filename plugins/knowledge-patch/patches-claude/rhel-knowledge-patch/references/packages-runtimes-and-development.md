# Packages, Runtimes, and Development

## Registration and repository metadata

### Feature selection during registration
Version boundary: Added in 10.0

Use `rhc connect --enable-feature` and `--disable-feature` to select registration features. Content, analytics, and remote management are enabled by default, their dependencies are enforced, and `--format json` reports feature enablement.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### DNF filelists metadata
Version boundary: Changed in 10.0

DNF skips filelists by default and loads them when a command needs them or includes a file-related argument. A dependency on a file can still fail to resolve. Add `--setopt=optional_metadata_types=filelists` to that transaction or `optional_metadata_types=filelists` to `/etc/dnf/dnf.conf` to restore automatic downloads.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Repository metadata produced by createrepo_c
Version boundary: Changed in 10.0

`createrepo_c` now defaults to zstd compression, emits group metadata only once in compressed form, and makes SQLite metadata opt-in through `--database` or `sqliterepo_c`. For RHEL 7 YUM clients that need group metadata, use `modifyrepo_c` to produce the old layout.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Entitlement clock skew in DNF output
Version boundary: Changed in 10.1

When `subscription-manager` detects a time difference greater than two seconds from the entitlement server, a DNF transaction prints a clock-skew message to stdout. `/var/log/rhsm/rhsm.log` records it at `DEBUG`, rising to `WARNING` above 15 minutes.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### DNF Automatic release selection with EPEL
Version boundary: Changed in 10.1

With EPEL enabled, DNF Automatic now resolves the EPEL metalink using the system’s RHEL major and minor release. It previously could select packages for an unreleased minor version.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Package transactions and the RPM database

### Weak dependencies on package upgrades
Version boundary: Changed in 10.0

`exclude_from_weak_autodetect` now defaults to `true` in `/etc/dnf/dnf.conf`. DNF, PackageKit, and microdnf install newly recommended packages on upgrade while leaving previously unmet weak dependencies uninstalled.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### RPM database location for system snapshots
Version boundary: Changed in 10.0

The RPM database moved from `/var/lib/rpm` to `/usr/lib/sysimage/rpm`. A system snapshot that includes `/usr` now includes the RPM database for rollback.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### DNF removal by exact RPM name
Version boundary: Changed in 10.0

`dnf remove-n NAME` matches only RPM package names. A package that declares `NAME` only in `Provides` is left installed, including on repeated runs.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### DNF removal commands with no matches
Version boundary: Changed in 10.0

`dnf remove --duplicates` and `dnf remove --oldinstallonly` now exit with status `0` and leave stderr empty when there are no duplicate packages or older install-only packages, respectively.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

## RPM builds, signing, and verification

### Multilib RPM build configuration
Version boundary: Deprecated in 10.0

`multilib-rpm-config` will be removed in RHEL 11. Use native RPM build tools to create RPM packages.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### RPM dependency generators defined in a spec file
Version boundary: Added in 10.1

Set `%_local_file_attrs` to a colon-separated list of local attribute names and define their generator macros in the spec. The attributes apply while that spec is built.

```spec
Source1: foobar.sh
%define _local_file_attrs foobar
%define __foobar_path .*
%define __foobar_provides %{SOURCE1}
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Original package digests in the RPM database
Version boundary: Added in 10.1

RPM records SHA-256 and SHA-512 digests of the complete RPM file at installation. Query the recorded values to compare an installed package with a candidate RPM file. The `%_pkgverify_digests` macro controls which digest types RPM records.

```sh
rpm -q --qf '[%{packagedigestalgos:hashalgo} %{packagedigests}\n]' bash
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### RPM signing with Sequoia PGP
Version boundary: Added in 10.1

Signing RPMs with Sequoia PGP is a Technology Preview. Install the two packages and copy the supplied macro file to switch RPM signing from GnuPG to Sequoia.

```sh
dnf install rpm-sign sequoia-sq
cp /usr/share/doc/rpm/macros.rpmsign-sequoia /etc/rpm/
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Ansible rpm_key and the OpenPGP v6 release key
Version boundary: Changed in 10.1

The release key at `/etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release` uses OpenPGP v6 with a post-quantum public key. Ansible's `rpm_key` module fails on this key because its GnuPG tools cannot handle that format and key type.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Verification of RPMs with multiple signatures
Version boundary: Changed in 10.2

A signature whose algorithm is disallowed by system policy is classified as `NOTTRUSTED`. RPM and DNF can accept a package with such signatures when it also has at least one valid trusted signature and none are invalid.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Compilers and development tools

### IBM Power long double ABI
Version boundary: Changed in 10.0

GCC defaults to IEEE 128-bit `long double` on IBM Power Systems. This ABI is incompatible with the IBM double-double ABI used by RHEL 8 and earlier.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### GCC Toolset 15 activation
Version boundary: Changed in 10.1

Run `gcc-toolset-15-env gcc --version` to run a command in the toolset environment, or invoke `gcc-toolset-15-env` without arguments to open a shell. `scl enable` cannot activate Toolset 15.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### LLVM target removals
Version boundary: Removed in 10.1

The RHEL `llvm` package drops its 32-bit ARM and MIPS backends. Builds that need them should use an earlier package version or an alternative target.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Scheduler attribute functions in glibc
Version boundary: Added in 10.1

`<sched.h>` exposes `sched_setattr` and `sched_getattr` through glibc. Applications can configure policies such as `SCHED_DEADLINE` through the C library.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Language runtimes

### Node.js 24 package and binary names
Version boundary: Added in 10.1

The `nodejs24` RPM is a Technology Preview. It installs `/usr/bin/node-24`, `/usr/bin/npm-24`, and `/usr/bin/npx-24`. Use the versioned paths in scripts and shebangs. The separate container images are `registry.redhat.io/rhel10/nodejs-24` and `registry.redhat.io/rhel10/nodejs-24-minimal`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### FIPS flags in RHEL's Node.js packages
Version boundary: unversioned, documented as of 2026-05-20

The RHEL `nodejs22` and `nodejs24` packages follow system FIPS mode and system-wide crypto policies. Both `--enable-fips` and `--force-fips` cause the process to exit with an error regardless of the system's FIPS state.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### IBM Semeru Java 21 package
Version boundary: Added in 10.0

Install `java-21-ibm-semeru-certified-jdk-devel` from the Supplementary repository for IBM Semeru Java 21. OpenJDK is available in AppStream.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

## Database packages

### MariaDB 11.8 installation and upgrade
Version boundary: Added in 10.2

Install `mariadb11.8-server` for the new stream. MariaDB 11.8 defaults to `utf8mb4`, removes `innodb_defragment`, and warns on the old `mysql`, `mysqldump`, and `mysqladmin` command names. In a Galera cluster upgraded from 10.11, SELinux enforcing mode currently prevents replication, and the release notes give no workaround that keeps enforcing mode enabled.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### PostgreSQL 18 page checksums
Version boundary: Added in 10.2

PostgreSQL 18 is available and enables data-page checksums by default. When upgrading an instance whose checksums are disabled, you must enable checksums before upgrading or disable them during the upgrade.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Editor selection

### vi command selection
Version boundary: Changed in 10.2

When both `vim-minimal` and `vim-enhanced` are installed, `vi` launches the minimal editor. Run `vim` to start the enhanced editor.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>
