# Packages, runtimes, and development

## Package selection and lifecycle

### Non-modular package selection (CentOS Stream 10)

CentOS Stream 10 ships DNF 4.20 and RPM 4.19. Select alternate software versions by RPM package name and update provisioning scripts that use `dnf module` to select versions.

### RHEL 9.8 application stream packaging (RHEL 9.8)

Install `postgresql:18`, `mariadb:11.8`, or `ruby:4.0` with `dnf module install STREAM`. Python 3.14 ships as the `python3.14` RPM stack.

### New application stream packages (RHEL 10.2)

Parallel stacks include `nodejs24`, `php8.4`, `python3.14`, and `ruby4.0`. The available registry images include `rhel10/postgresql-18`, `rhel10/mariadb-118`, `rhel10/php-84`, `rhel10/python-314-minimal`, and `rhel10/ruby-40`.

### Language and desktop development baselines (CentOS Stream 10)

The release baselines include Go 1.23, Rust 1.82, Ruby 3.3, Node.js 22, PHP 8.3, and OpenJDK 21. The Qt baseline is 6.7.

### Web server and database baselines (CentOS Stream 10)

The web server baselines are Apache HTTP Server 2.4.62 and nginx 1.26. The database and data store baselines are PostgreSQL 16, MariaDB 10.11, MySQL 8.4, and Valkey 7.2.

### AppStream package lifecycles (CentOS Stream 10)

Some CentOS Stream 10 AppStream packages reach end of maintenance before the distribution does. For a runtime or database, check the maintenance dates for its corresponding stream in the [RHEL 10 Application Stream lifecycle schedule](https://access.redhat.com/support/policy/updates/rhel-app-streams-life-cycle).

## DNF repositories, transactions, and signatures

### EUS repository release pin (RHEL 10.2)

For EUS repositories, set `releasever` to a specific EUS minor release, such as `10.2` in `/etc/dnf/vars/releasever`, then disable the standard repository IDs and enable their EUS counterparts. The default major-only release yields a 404 for EUS metadata.

### Local RPMs and DNF versionlock (RHEL 10.2)

A direct local RPM file argument bypasses DNF `versionlock`. To enforce locks on local packages, index the directory with `createrepo_c`, enable it as a repository, and install by package name.

### DNF filelists metadata (RHEL 10 adoption)

DNF skips filelists by default and loads them automatically for explicit file arguments. If a package's filepath dependency fails to resolve, retry with `dnf --setopt=optional_metadata_types=filelists install PACKAGE` or set `optional_metadata_types=filelists` in `/etc/dnf/dnf.conf`.

### DNF transaction hooks (RHEL 10 adoption)

Install `python3-dnf-plugin-pre-transaction-actions` to run commands at the start of an RPM transaction. The plugin configuration is documented in `dnf-pre-transaction-actions(8)`.

### RPM repository metadata generation (RHEL 10 adoption)

`createrepo_c` defaults to Zstandard compression for non-database metadata and skips generating SQLite databases. For older consumers that need gzip and SQLite, use `createrepo_c --general-compress-type=gzip --database /path/to/repo`.

### RPM signature additions (RHEL 10 adoption)

On RHEL 10.1 and later, `rpmsign --addsign` preserves existing signatures and rejects duplicate signatures. To enable the Technology Preview for signing with Sequoia, install `rpm-sign` and `sequoia-sq`, then copy `/usr/share/doc/rpm/macros.rpmsign-sequoia` to `/etc/rpm/`.

### RPM verification with multiple signatures (RHEL 10.2)

RPM and DNF tolerate signatures classified as `NOTTRUSTED` if at least one signature is valid and trusted and none is invalid. With Sequoia, remove keys disallowed by system crypto policy from a certificate bundle before importing it, since those keys can abort the import.

### Librepo credential handling (RHEL 9.8)

Use the `LRO_USERNAME` and `LRO_PASSWORD` handle options to pass credentials separately when a username contains a colon. Librepo 1.19 also drops the private `librepo/downloader_internal.h` header.

## RPM specification and build migration

### RPM patch selection (RHEL 10 adoption)

Every `%patch` invocation must specify patch numbers, for example `%patch -P1 -P2` or `%patch 1 2`. Use `%autopatch 1 4 6` to apply only those patches, and migrate away from the deprecated `%patchN` spelling.

### RPM build resources and cleanup (RHEL 10 adoption)

RPM considers available memory and address space when sizing build parallelism, with per-process and per-thread estimates controlled by `%_smp_tasksize_proc` and `%_smp_tasksize_thread`. Successful builds now remove `%_builddir` by default, so pass `rpmbuild --noclean` when tooling needs the build tree afterward.

### RPM ownership (RHEL 10 adoption)

With `rpm --root`, installation and verification resolve names through the target's `/etc/passwd` and `/etc/group`, independently of NSS. While building packages, `%defattr` user and group placeholders of `-` resolve to `root`, and source RPM contents have root ownership.

### RPM Lua macros (RHEL 10 adoption)

Parametric Lua macros receive arguments and options in local `arg` and `opt` tables, and Lua can call RPM macros through the global `macros` table. Compare parsed EVRs with expressions such as `rpm.ver("1.2-3") < rpm.ver("1.10-1")`.

### Expanded specifications in source RPMs (RHEL 10 adoption)

Query the specification that RPM parsed and expanded for a build using `rpm -qp --qf '%{spec}' package.src.rpm`.

### RPM removal transaction scriptlets (RHEL 10 adoption)

Use `%preuntrans` to run before a transaction that removes a package, or `%postuntrans` to run after that transaction. These complement the install-time transaction scriptlets.

## Runtime integration and database applications

### Node.js FIPS configuration (RHEL 10.2)

The `nodejs22` and `nodejs24` builds follow system OpenSSL and crypto policy, so enable system FIPS mode during RHEL installation. Either `--enable-fips` or `--force-fips` makes these builds exit with an error.

### OpenJDK 25 system integration (RHEL 9.8)

Install `maven-openjdk25` to select OpenJDK 25 as Maven's default runtime. The JDK follows system crypto policy and supports FIPS through NSS.

### SQLite sessions (RHEL 10 adoption)

RHEL 10 enables the SQLite Session extension in its packaged SQLite library. Applications can collect changesets, apply them to another database, and invert them to undo a group of changes.

### Perl driver for MySQL 8.4 (RHEL 9.8)

The `mysql:8.4` module now supplies `perl-DBD-MySQL` linked against `libmysqlclient`, resolving dependency conflicts when installing the driver with that stream.

### ANSI_X3.110-1983 codec packaging (RHEL 9.8)

Install `glibc-gconv-extra` when an application needs `ANSI_X3.110-1983` conversions, including in minimal images. The codec moved out of the main `glibc` package.

### Bulgarian and Croatian currency formatting (RHEL 10 adoption)

RHEL 10.2 changes the Bulgarian and Croatian glibc locales to use the euro symbol. Review formatting and parsing of existing data because the locale interfaces apply the change immediately.

## Compilers, linking, and diagnostics

### GCC long-double ABI on Power (RHEL 10 adoption)

GCC on RHEL 10 uses IEEE binary128 for `long double` on Power. Rebuild older libraries and their consumers together when their binary interfaces pass `long double` values, since RHEL 8 and earlier used the incompatible double-double ABI.

### LLVM cross-compilation targets (RHEL 10 adoption)

The RHEL 10.1 `llvm` package drops the 32-bit ARM and MIPS code-generation backends. Builds targeting them need a toolchain that still provides those backends.

### LLVM 21 IR migration (RHEL 10.2)

Replace `nocapture` with `captures(none)`, emit instructions for removed constant expressions such as `mul`, and use `callbr` for inline assembly with labels. LLVM 21 also accepts `atomicrmw fmaximum` and `atomicrmw fminimum`.

### GCC Toolset 15 packaging (RHEL 9.8)

GCC Toolset 15 provides GCC 15.2 and Binutils 2.44. The toolset drops `annobin` and `dwz`.

### Sized glibc origin lookup (RHEL 9.8)

Use the `RTLD_DI_ORIGIN_PATH` request with `dlinfo` when retrieving a shared object's origin and supplying the size of the destination buffer.

### Dynamic-linker TLS tracing (RHEL 9.8)

Use `LD_DEBUG=tls` to trace thread-local storage and thread control block events, or `LD_DEBUG=all,-tls` to enable the other debug categories.

### Valgrind file-descriptor diagnostics (RHEL 9.8)

Use `--track-fds=bad` to report invalid descriptor use such as double closes while ignoring descriptors left open at exit. `--modify-fds=yes` gives available standard descriptors priority and otherwise allocates the highest available descriptor. `--xml=yes` always uses protocol 6, and `vgstack PID` prints backtraces from a running Valgrind target.

### Environment Modules (RHEL 10.2)

Use `module spider` to search modulepaths that other modules enable recursively, with `--indepth` or `spider_output` to control results. Enable both `auto_handling` and `conflict_unload` to unload conflicting modules and their dependents automatically.
