# Languages, Toolchains, and Packaging Workflows

## Build-system macros and common RPM build changes

### CMake generator, executable names, and policy compatibility

**44:**

Fedora's `%cmake` macro now generates Ninja build files by default. Update spec steps that invoke `make` directly on the generated build tree. [Generator change](https://fedoraproject.org/wiki/Changes/CMake_ninja_default)

**44:**

Use `cmake` and the `%cmake*` macros in specs. Fedora removes `/usr/bin/cmake3`, retains `cmake3` as an RPM provide and the `%cmake3` macro aliases, and ships `/usr/bin/cmake4` as a symlink without a corresponding RPM provide or macro family. [CMake packaging](https://fedoraproject.org/wiki/Changes/CMake4.0#Detailed_Description)

For projects that relied on pre-3.5 policy compatibility, update affected declarations throughout the build, including CMake files shipped in development packages. `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` can temporarily unblock a build. [CMake migration](https://fedoraproject.org/wiki/Changes/CMake4.0#Migration)

```cmake
cmake_minimum_required(VERSION 3.12...4.0)
```

### Package-specific compiler flags (43)

Set a spec-local `%_pkg_extra_*flags` macro to append flags to Fedora’s defaults for that package. [Build flags change](https://fedoraproject.org/wiki/Changes/Package-specific_RPM_Macros_For_Build_Flags)

```spec
%global _pkg_extra_cflags -Wextra
```

### Static library debuginfo (43)

Fedora RPM builds now preserve usable debuginfo in static archives by default. Remove any explicit stripping of `.a` files if the linked code needs to remain debuggable. [Static library change](https://fedoraproject.org/wiki/Changes/StaticLibraryPreserveDebuginfo)

### Separate dtrace build dependency (41)

`/usr/bin/dtrace` moved out of `systemtap-sdt-devel`. If an RPM build invokes the tool, add `BuildRequires: /usr/bin/dtrace` to its spec.

### acpica-tools drops s390x (41-update-2)

Fedora 41 removes big-endian support from `acpica-tools` and drops its s390x build. Update s390x package dependencies and build jobs that require these ACPI utilities. [Change set](https://fedoraproject.org/wiki/Releases/41/ChangeSet#acpica-tools:_Remove_Big_Endian_Support)

## Native toolchains and library compatibility

### LLVM compatibility packages (41)

With LLVM 19 as the default, packages that still need version 18 can use `clang18`, `llvm18`, `lld18`, `compiler-rt18`, and `libomp18`. Fedora 40's LLVM 17 compatibility packages are retired.

### LLVM 20 installation layout (42)

LLVM 20 package files move under `/usr/lib64/llvm20/` on 64-bit systems, with binary and library symlinks in the usual `/usr` locations. Use the `llvm19` compatibility package for consumers tied to the previous library sonames.

### LLVM 22 across the toolchain (44-update-2)

Fedora 44 moves the LLVM suite to version 22, including Clang and LLD. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#LLVM_22)

### GNU toolchain versions (44-update-2)

The Fedora 44 toolchain change specifies GCC 16.1, binutils 2.46, glibc 2.43, and GDB 16.3. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#GNU_Toolchain_Update_(gcc_16.1,_binutils_2.46,_glibc_2.43,_gdb_16.3))

### Boost 1.90.0 for C++ builds (44-update-2)

Fedora 44 ships Boost 1.90.0 as its system Boost release. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#Boost_1.90_upgrade)

### TagLib 2 breaks API and ABI compatibility (44)

Fedora replaces TagLib 1.13 with 2.x. Port code that uses the changed API and rebuild consumers against the new library. [TagLib change](https://fedoraproject.org/wiki/Changes/TagLib2)

### cmark 0.31 (44-update-2)

Fedora 44 updates the `cmark` package and library to version 0.31.1 or later. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#cmark_0.31)

### OpenSSL ENGINE build compatibility (41)

Fedora 41 disables building packages that use the OpenSSL ENGINE API while preserving its binary ABI. Port build-time ENGINE dependencies to OpenSSL providers.

## Java runtimes and build dependencies

### Java runtime dependencies (41)

Java library RPMs may now omit a runtime dependency. If your RPM launches Java, declare the runtime dependency explicitly.

### Legacy OpenJDK packages move to Temurin (42)

Fedora retires `java-1.8.0-openjdk`, `java-11-openjdk`, and `java-17-openjdk` and adjusts generic `java` and `java-devel` RPM dependencies for multiple JDK providers. To keep a legacy JDK or JRE, install `adoptium-temurin-java-repository` and the matching `temurin-8-jdk`, `temurin-11-jdk`, or `temurin-17-jdk`, using the corresponding `-jre` package for a runtime only.

### Java 25 and version-specific build dependencies (43)

Fedora prefers `java-25-openjdk` and drops the single system JDK model. Builds that still need Java 21 can select `java-21-openjdk` for the corresponding toolchain. [Java packaging change](https://fedoraproject.org/wiki/Changes/Java25AndNoMoreSystemJdk)

### Fedora removes OpenJDK 21 (44)

`java-21-openjdk` leaves Fedora in release 44. Update build requirements and provision a separate Java 21 distribution for workloads that still need that major release. [OpenJDK 21 removal](https://fedoraproject.org/wiki/Changes/Java21RemovedEarlierThenScheduled)

## Python runtimes, test suites, and RPM macros

### CPython 2.7 removal (41)

Fedora 41 retires `python2.7`, leaving PyPy as the packaged Python 2 implementation. RPMs that build against or invoke CPython 2.7 need to migrate to Python 3.

### Python 3.8 retirement (42)

Fedora 42 removes `python3.8` without a replacement package. The `python3.6` compatibility package remains available for testing software that targets EL 8.

### Pytest 8 for Fedora package builds (41-update-2)

Fedora 41 ships pytest 8. Check test suites and plugins for deprecated APIs that pytest 8 removed when switching to the system pytest. [Change set](https://fedoraproject.org/wiki/Releases/41/ChangeSet#Pytest_8)

### Setuptools test command and `pytest-runner` (42)

`python3-setuptools` 74 removes `setup.py test` from Fedora package builds, and `python3-pytest-runner` is deprecated. Drop `pytest-runner` from `setup_requires` and declare test dependencies for the RPM build, then invoke `pytest` directly in `%check`. [Python packaging guidelines](https://web.archive.org/web/20260203010849/https://docs.fedoraproject.org/en-US/packaging-guidelines/Python/#_test_dependencies_2)

### Legacy Python build macros deprecated (43)

Fedora deprecates `%py3_build`, `%py3_install`, and `%py3_build_wheel` and their `%py_*` equivalents. Move spec files from the legacy `setup.py` workflow to the `%pyproject_*` build and install macros. [Python packaging change](https://fedoraproject.org/wiki/Changes/DeprecateSetuppyMacros)

### python-nose retirement (43)

Fedora 43 removes `python-nose` without a drop-in replacement. Port test suites that depend on nose before rebuilding them against the system Python. [Package retirement](https://fedoraproject.org/wiki/Changes/RetirePythonNose)

### Fedora retires python-mock (44)

Port Fedora packages that require the external `python-mock` package to the Python standard library's `unittest.mock`. [Mock retirement](https://fedoraproject.org/wiki/Changes/RemovePythonMockUsage)

## Django stream selection

### Versioned Django packages and the unversioned default

**42:**

Fedora 42 starts with Django 5.1 under the unsuffixed `python3-django` name. Other major streams use source and binary RPM suffixes for the major version only, following the `python-django5` and `python3-django5` patterns.

**44:**

The unversioned Django package moves from 5.x to 6.x. Review deployments and RPM dependencies that assumed the default was Django 5. [Django change](https://fedoraproject.org/wiki/Changes/Django_6.x)

## Rust bindings and packaged crates

### Rust Python bindings require newer PyO3 (42)

Fedora retires the PyO3 0.19, 0.20, and 0.21 packages. Build packaged Rust-backed Python extensions with PyO3 0.22 or later.

### Older zbus and zvariant crates retired (42)

Fedora 42 retires zbus 1 and zvariant 2 packages. Port Fedora packages that depend on those versions to a supported series such as zbus 4 or 5.

### Rust GTK binding deprecation and retirement

**42:**

The Fedora `gtk3-rs` packages are deprecated, which prevents adding new Fedora packages that depend on them.

**43:**

Fedora 43 retires the GTK 3 bindings (`gtk3-rs`), `gtk-rs-core` 0.18, and `gtk4-rs` 0.7. Update packaged applications that depend on these binding versions. [Package retirements](https://fedoraproject.org/wiki/Changes/Retire_gtk3-rs,_gtk-rs-core_v0.18,_and_gtk4-rs_v0.7)

### Rust bindgen compatibility with LLVM 22 (44)

Fedora's Rust packages need bindgen 0.72.1 or later when generating bindings with LLVM 22. Update crate constraints that pin an older bindgen release. [Bindgen change](https://fedoraproject.org/wiki/Changes/Bump_Minimum_Rust_Bindgen_To_v0.72)

### Rust coreutils and Nushell crate versions (44-update-2)

The Fedora 44 change targets `rust-coreutils` and its associated crates at 0.5.x, up from 0.0.27, and `rust-nu` at 0.109.2 or newer, up from 0.99.1. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#Upgrade_uutils-coreutils_to_0.5_and_nushell_to_0.109.2+)

## JavaScript and PHP runtimes

### Node.js 20 compatibility (41)

The default `node` is Node.js 22. Applications that need Node.js 20 can depend on `nodejs20` and invoke `/usr/bin/node20` explicitly.

### Node.js command links use swappable RPMs (44)

Choose the default `/usr/bin/node` and `/usr/bin/npm` through the corresponding `nodejsXX-bin` and `nodejsXX-npm-bin` RPMs. Switch the selected packages when automation needs a different default version. [Node.js package selection](https://fedoraproject.org/wiki/Changes/NodejsAlternativesSystem)

### PHP builds require 64-bit targets (41-update-2)

Fedora 41 drops 32-bit PHP builds. PHP deployments and RPM builds that need the Fedora PHP packages require a 64-bit target. [Change set](https://fedoraproject.org/wiki/Releases/41/ChangeSet#PHP_64-bit_only)

### PHP 8.5 as the system PHP (44-update-2)

The Fedora 44 PHP stack moves to 8.5.x. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#PHP_8.5)

## Go, Ruby, Tcl/Tk, R, and Haskell packaging

### Vendored dependencies for Go RPMs (43)

The Fedora 43 Go packaging change specifies vendoring as the preferred default for Go applications. Go Vendor Tools generates reproducible vendor archives and a combined SPDX expression for their dependencies. [Go packaging change](https://fedoraproject.org/wiki/Changes/GolangPackagesVendoredByDefault)

### Go 1.26 in `golang` (44-update-2)

Fedora 44's `golang` package supplies Go 1.26 to builds that use the system compiler. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#Golang_1.26)

### ruby-build packages split by implementation (44)

Install the matching subpackage, such as `ruby-build-jruby` or `ruby-build-truffleruby`, when you need the build dependencies for that Ruby implementation. [ruby-build split](https://fedoraproject.org/wiki/Changes/SplitRubyBuild)

### Ruby 4.0 replaces Ruby 3.4 (44-update-2)

The system Ruby moves from 3.4 in Fedora 43 to 4.0 in Fedora 44. Use Ruby 4.0 when building and testing packages against Fedora 44's Ruby. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#Ruby_4.0)

### Tcl/Tk 8 compatibility packages (42)

Fedora’s default Tcl and Tk move to the incompatible version 9 series. Use the `tcl8` and `tk8` compatibility packages for software that still needs version 8.

### R packaging gains RPM macros (44)

Fedora's updated R packaging guidelines provide RPM macros to automate steps previously handled by package-specific spec code. Use the new guidelines when maintaining R RPMs. [R packaging change](https://fedoraproject.org/wiki/Changes/Adopt_new_R_Packaging_Guidelines)

### Haskell profiling libraries are restricted by architecture (44)

The GHC 9.10 and Stackage LTS 24 update limits packaged Haskell profiling libraries to `x86_64` and `aarch64`, with GHC's own profiling libraries excepted. [Haskell packaging](https://fedoraproject.org/wiki/Changes/Haskell_GHC_9.10_and_Stackage_24)

## GNOME Shell extension packaging

### GNOME Shell extension RPM dependency generator (42)

Use `gnome-shell-extension-rpm-macros` when packaging a GNOME Shell extension. The generator reads compatibility from `metadata.json` and emits the corresponding GNOME Shell version dependencies, so update the declared versions when porting extensions.
