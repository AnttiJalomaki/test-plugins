# Languages, Toolchains, and Packaging Workflows

## Python upgrades, builds, and tests

### User-installed pip packages after the Python 3.13 upgrade
Version boundary: Changed in Fedora 41

After upgrading from Fedora 40, use the old Python 3.12 interpreter to export the pinned package list and reinstall it for the new default interpreter.

```sh
sudo dnf install python3.12
python3.12 -m ensurepip --user
python3.12 -m pip freeze > installed.txt
python3 -m pip install --user -r installed.txt
```

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/developers/#_notes_on_migrating_user_installed_pip_packages>

### Python 2.7 package retirement
Version boundary: Removed in Fedora 41

Fedora retires `python2.7` without a replacement package. PyPy is the only remaining Python 2 implementation, and RPMs that require `python2.7` at build time or runtime must address that dependency to stay in Fedora.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Retire_Python_2.7>

### Pytest 8 compatibility
Version boundary: Changed in Fedora 41

Fedora upgrades its packaged pytest to version 8, which removes deprecated functions and can break test suites that worked with earlier releases.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Pytest_8>

### Setuptools test command
Version boundary: Removed in Fedora 42

Fedora's `python3-setuptools` update to 74 removes `setup.py test`. Package builds that invoked it must use another runner, such as `unittest` or `pytest`.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#setuptools-74>

### pytest-runner package
Version boundary: Deprecated in Fedora 42

Packages using `python3-pytest-runner` are encouraged to invoke `pytest` directly. When migrating, remove `pytest-runner` from `setup_requires` and move test dependencies out of `tests_require` into Fedora's test dependency declarations.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#deprecate-python-pytest-runner>

### Python 3.8 package retirement
Version boundary: Removed in Fedora 42

The `python3.8` package is retired without a replacement. Fedora retains `python3.6` for developers targeting RHEL 8.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#retire-python-3-8>

### Legacy Python RPM build macros
Version boundary: Deprecated in Fedora 43

Fedora deprecates `%py3_build`, `%py3_install`, `%py3_build_wheel`, and their `%py_*` variants. Python RPMs should use a `pyproject.toml` build and the corresponding `%pyproject` macros.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Deprecate_RPM_Macros_for_setup.py-based_Python_Builds>

### python-nose retirement
Version boundary: Removed in Fedora 43

Fedora retires the `python-nose` package without a replacement. Builds that still depend on it need to move to another test runner to keep running tests.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Retire_python-nose>

### python-async-timeout deprecation
Version boundary: Deprecated in Fedora 43

Fedora deprecates the `python3-async-timeout` package and says packages should use the standard-library `asyncio.Timeout` available since Python 3.11.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Deprecate_python-async-timeout>

### Fedora packages using Python Mock
Version boundary: Changed in Fedora 44

Fedora 44 calls for removing remaining uses of the deprecated `python-mock` package from Fedora packages, with the goal of retiring it.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

## Django package streams

### Versioned Django packages
Version boundary: Changed in Fedora 42

Django 5.1 ships as `python3-django`. Fedora uses one source RPM per Django major version and reserves unsuffixed binary names for the major first shipped with a Fedora release. Other streams use major-only suffixes such as `python3-django5`.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#django-5>

### Default Django stream
Version boundary: Changed in Fedora 44

The distribution's default Django stack moves from 5.x to 6.x.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Django_6.x>

## Django fallback for add-ons

> **Prerelease (`44-update-3`):** This guidance may change before stable release.

### Django 5 fallback for add-ons
Version boundary: Changed in Fedora 44

Users with Django add-ons that are still incompatible with Django 6.0 should be able to switch to `python3-django5`.

Source: <https://fedoramagazine.org/announcing-fedora-linux-44-beta/>

## Java and Maven packages and builds

### Java library runtime dependencies
Version boundary: Changed in Fedora 41

Java library RPMs may omit their JRE requirement, so installing a library can leave the Java runtime uninstalled.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Drop_Mandatory_Requires_on_JRE>

### Legacy OpenJDK packages
Version boundary: Removed in Fedora 42

Fedora retires `java-1.8.0-openjdk`, `java-11-openjdk`, and `java-17-openjdk`. Users who still need those releases should install `adoptium-temurin-java-repository` to enable the third-party repository, then install the matching `temurin-8-jdk`, `temurin-11-jdk`, or `temurin-17-jdk` package, or its `-jre` counterpart.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#third-party-legacy-jdks>

### OpenJDK selection for package builds
Version boundary: Changed in Fedora 43

Fedora drops the single system JDK for package builds. The preferred build JDK is `java-25-openjdk`, with packages that fail to build against it moving to `java-21-openjdk`.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#java-25-openjdk_as_preferred_JDK_in_F43_and_removal_of_concept_of_system_JDK>

### Parallel Maven 4 installation
Version boundary: Added in Fedora 43

Apache Maven 4 is available as a parallel-installable alternative to Maven 3.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Maven_4>

### OpenJDK 21 packages
Version boundary: Removed in Fedora 44

Fedora removes `java-21-openjdk` a release earlier than originally scheduled.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#java-21-openjdk_removal_sooner_then_originally_scheduled>

## Node.js, PHP, Tcl/Tk, and Ruby packages

### Node.js 20 compatibility package
Version boundary: Changed in Fedora 41

The default `/usr/bin/node` is Node.js 22. Applications that still require Node.js 20 need to depend on `nodejs20` and invoke `/usr/bin/node20`.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/developers/#nodejs-22>

### Node.js symlinks managed by RPMs
Version boundary: Changed in Fedora 44

Select the versions behind `/usr/bin/node` and `/usr/bin/npm` by swapping the corresponding `nodejsXX-bin` and `nodejsXX-npm-bin` RPMs. These packages take over management of the symlinks.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Use_of_swappable_-bin_packages_for_managing_NodeJS_symlinks>

### PHP requires 64-bit build targets
Version boundary: Removed in Fedora 41

Fedora drops support for 32-bit PHP builds.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#PHP_64-bit_only>

### Tcl/Tk 8 compatibility packages
Version boundary: Changed in Fedora 42

Tcl/Tk 9 becomes the default and introduces major incompatibilities. Applications that still require version 8 can use `tcl8` and `tk8`.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#tcl-tk-9>

### Build dependencies for alternate Ruby implementations
Version boundary: Changed in Fedora 44

`ruby-build` splits implementation-specific build dependencies into subpackages such as `ruby-build-jruby` and `ruby-build-truffleruby`. Select the subpackage for the implementation you build.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Split_ruby-build>

## Rust dependencies and bindings

### PyO3 versions for Rust Python extensions
Version boundary: Removed in Fedora 42

Fedora retires the PyO3 0.19 through 0.21 packages. Fedora packages with native Python extensions written in Rust now build against PyO3 0.22 or later.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#retire-py03>

### zbus and zvariant compatibility crates
Version boundary: Removed in Fedora 42

Fedora retires the packages for `zbus` 1 and `zvariant` 2. Dependent RPMs must move to supported versions such as `zbus` 4 or 5 or be retired.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#retire-zbus-1>

### Rust GTK 3 bindings
Version boundary: Deprecated in Fedora 42

The `gtk3-rs` packages are deprecated, preventing new Fedora packages from depending on them. Removal is planned for a later release.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#deprecate-gtk3-rs>

### Older Rust GTK bindings
Version boundary: Removed in Fedora 43

Fedora retires the RPMs for `gtk3-rs`, `gtk-rs-core` 0.18, and `gtk4-rs` 0.7.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Retire_gtk3-rs,_gtk-rs-core_v0.18,_and_gtk4-rs_v0.7>

### Rust bindgen compatibility with LLVM 22
Version boundary: Changed in Fedora 44

Fedora moves packages that depend on the Rust `bindgen` crate to the 0.72 series or newer. Use at least 0.72.1 for compatibility with LLVM 22.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Bump_Minimum_Rust_Bindgen_to_v0.72>

## Compilers and build tooling

### LLVM 18 compatibility packages
Version boundary: Changed in Fedora 41

Fedora moves the default LLVM suite to 19 and adds `clang18`, `llvm18`, `lld18`, `compiler-rt18`, and `libomp18` for packages that still need version 18. The version 17 compatibility packages are retired.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/developers/#llvm-19>

### LLVM 20 layout and compatibility packages
Version boundary: Changed in Fedora 42

LLVM packages use the install prefix `/usr/lib64/llvm$VERSION/` and provide symlinks in the standard `/usr` locations. The update changes library SONAMEs, with `llvm19` provided for version 19 dependencies, and moves `llvm-bolt`, `polly`, `libcxx`, and `mlir` into the `llvm` source RPM.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#llvm-20>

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

### YASM deprecation
Version boundary: Deprecated in Fedora 43

Fedora deprecates YASM and calls for building packages with NASM.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Deprecate_YASM>

### CMake policy compatibility and RPM names
Version boundary: Changed in Fedora 44

Fedora upgrades from CMake 3.31 to 4.2, which rejects `cmake_minimum_required` declarations with only a lower bound below 3.5. Update all affected declarations to cover a tested policy range.

```cmake
cmake_minimum_required(VERSION 3.12...4.0)
```

`-DCMAKE_POLICY_VERSION_MINIMUM=3.5` can unblock builds temporarily and can hide failures in CMake files shipped by `-devel` packages. Specs can use `%cmake` or the `%cmake3*` aliases, and the RPM provides are `cmake` and `cmake3`. Fedora removes `/usr/bin/cmake3` and provides `/usr/bin/cmake4` as a temporary symlink to `/usr/bin/cmake`.

Source: <https://fedoraproject.org/wiki/Changes/CMake4.0>

### Ninja default for the RPM CMake macro
Version boundary: Changed in Fedora 44

Fedora's `%cmake` RPM macro now generates Ninja build files by default in place of Makefiles.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#CMake:_Use_ninja_generator_by_default>

### TagLib API and ABI
Version boundary: Changed in Fedora 44

Fedora moves `taglib` from 1.13 to 2.x, with both API and ABI breaks. Dependent packages need to be rebuilt or ported for the new version.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#TagLib_2>

## Go, R, and Haskell packaging

### Vendored dependencies for Go RPMs
Version boundary: Changed in Fedora 43

The Fedora 43 ChangeSet specifies vendored dependencies as the preferred default for Go application builds. It calls for Go Vendor Tools to make reproducible vendor archives, scan dependency licenses, and generate a cumulative SPDX expression.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Golang_Packages_Vendored_By_Default>

### RPM macros for R packages
Version boundary: Added in Fedora 44

Fedora's revised R packaging guidelines introduce RPM macros to automate work previously handled in individual package specs.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

### Haskell profiling libraries by architecture
Version boundary: Changed in Fedora 44

The move to GHC 9.10 and Stackage LTS 24 also calls for building Haskell profiling libraries only on `x86_64` and `aarch64`, with `ghc` itself exempt from that restriction.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

## TeX Live packaging

> **Prerelease (`44-update-3`):** This guidance may change before stable release.

### TeX Live 2025 packaging
Version boundary: Changed in Fedora 44

Fedora splits the single `texlive` RPM spec into packages for upstream TeX Live collections and schemes. Each collection packages its direct component dependencies as subpackages.

Source: <https://fedoramagazine.org/announcing-fedora-linux-44-beta/>
