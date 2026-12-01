# Build and distribution

## Installing and verifying distributions

### Windows install manager (3.13.15-3.14.7)

Get the Python install manager from the Windows Store or its download page, then run `py install 3.14` to install Python 3.14. The traditional installer remains available through the 3.15 series, and the optional JSON release manifest lists the installable packages with their URLs and hashes.

### Minimum macOS versions (3.13.15-3.14.7)

The official macOS installers require 10.13 (High Sierra) or later for Python 3.13.15 and 10.15 or later for Python 3.14.7.

### Android embeddable packages (3.13.15-3.14.7)

Python 3.14.7 publishes official Android embeddable packages for `aarch64` and `x86_64`.

### Free-threaded support in the macOS installer (2026-10-python-release-notes-1)

The official Python 3.15 macOS installer now installs free-threading support by default.

### Release artifact signatures (3.13.15-3.14.7)

Use Sigstore to verify Python release artifacts starting with 3.14, when PGP signatures are discontinued under PEP 761. Python 3.13.15 publishes both Sigstore bundles and PGP signatures.

## Building and enabling the experimental JIT

### Experimental JIT in release binaries (3.13.15-3.14.7)

Official Python 3.14 release binaries for macOS and Windows include the experimental JIT compiler.

### Building the experimental JIT on Windows (whatsnew-3.13)

Run `PCbuild\build.bat --experimental-jit` to build with the JIT. Use `PCbuild\build.bat --experimental-jit-interpreter` to build with the tier 2 interpreter alone.

### JIT build dependency (whatsnew-3.15)

Building CPython with the JIT enabled now requires LLVM 21 for stencil generation.

### Supplying LLVM for JIT builds (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Set `LLVM_TOOLS_INSTALL_DIR` to the directory containing the LLVM tools when building the JIT against a custom LLVM installation. Apple Clang is rejected because its distribution lacks tools required by the build.

## Selecting build dependencies

### CPython source-build prerequisites (whatsnew-3.13)

Building the `sqlite3` extension requires SQLite 3.15.2 or newer. Regenerating `configure` requires Autoconf 2.71 and `aclocal` 1.16.5.

### System mpdecimal in source builds (3.13.0)

`configure` now defaults to `--with-system-libmpdec` and uses `pkg-config` to detect the external dependency for `_decimal`. Use `./configure --without-system-libmpdec` to select the bundled copy in 3.13.

### Bundled mpdecimal selection (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Source builds no longer fall back implicitly to bundled libmpdec. If you want to build with the bundled copy, configure with `./configure --without-system-libmpdec`.

### Selecting libffi on macOS (2026-10-python-release-notes-2)

Set `LIBFFI_CFLAGS` and `LIBFFI_LIBS` to build `ctypes` against a different libffi on macOS, even when the SDK provides libffi.

## Configuring compiler and allocator options

### Compiler safety settings in source builds (whatsnew-3.14)

CPython enables a set of compiler safety options by default. Configure with `--enable-slower-safety` for the larger set or `--disable-safety` to turn the defaults off.

### Disabling sanitizers at configure time (2026-10-python-release-notes-2)

Both `--with-<name>-sanitizer=no` and `--without-<name>-sanitizer` now disable the named sanitizer.

### Frame pointers in source builds (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

GCC-compatible CPython builds enable frame pointers by default on supported platforms. Use `./configure --without-frame-pointers` to opt out.

### Huge pages for pymalloc (whatsnew-3.15)

Configure CPython with `--with-pymalloc-hugepages`, or use `build.bat --pymalloc-hugepages` on Windows. Set `PYTHON_PYMALLOC_HUGEPAGES=1` at runtime to request huge pages for 2 MiB arenas, with regular-page fallback.

## Configuring interpreter linkage and startup

### Static interpreter linkage with shared libpython (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Use `./configure --enable-shared --enable-static-libpython-for-interpreter` to link libpython statically into the interpreter executable while also building a shared libpython for other programs.

### Trace-reference build compatibility (3.13.0)

A CPython build configured with `--with-trace-refs` is now ABI-compatible with ordinary release and debug builds and supports the Limited API.

### Source-tree discovery (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`pybuilddir.txt` is now the sole landmark CPython uses to recognize a source-tree run. A custom build or staging layout that relied on `Modules/Setup.local` needs `pybuilddir.txt`.

### Pre-site imports on debug builds (3.13.0)

Run `PYTHON_PRESITE=package.module python` on a CPython debug build to import a module before `site` runs.

### Distributor messages for missing standard-library modules (whatsnew-3.15)

Build with `--with-missing-stdlib-config=FILE` to provide a JSON file of custom error messages for modules that are absent or packaged separately.

## Virtual environments and bootstrapping

### POSIX virtual-environment library layout (whatsnew-3.15)

`venv` now creates a separate platform-specific library directory on POSIX systems where `sys.platlibdir` differs from `lib`. Tools that inspect a virtual environment should query its `purelib` and `platlib` paths separately.

### Virtual environments with a base executable outside `home` (2026-10-python-release-notes-2)

If the base executable resolves outside the installation named by `home` in `pyvenv.cfg`, Python finds the standard library through `home` and extension modules through the resolved executable’s installation.

### Bundled pip lookup (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`ensurepip` no longer searches the current directory for `pip-*.whl` files. Use the Python installation's configured wheel source when bootstrapping pip.

## Locating and generating build metadata

### Build metadata location (whatsnew-3.14)

Read `build-details.json` from the target installation’s platform-independent standard library directory to inspect build details without running the target interpreter. On a running installation, `sysconfig.get_path('stdlib')` identifies that directory.

### Static library paths in build metadata (2026-10-python-release-notes-1)

When a `--enable-shared` build installs a static archive, `build-details.json` now points `libpython.static` at that archive. Framework builds omit the field.

### Framework library paths in build metadata (2026-10-python-release-notes-2)

On macOS and iOS framework builds, `build-details.json` now points `libpython.dynamic` at the framework’s library.

### Relative paths in generated build metadata (2026-10-python-release-notes-2)

When `Tools/build/generate-build-details.py` combines `--relative-paths` with `--config-file-path`, the resulting `build-details.json` paths now resolve correctly when the script runs from another working directory.

### Installation prefixes in POSIX `python3-config` (2026-10-python-release-notes-2)

The shell implementation of `python3-config` now reports the correct `--prefix`, `--includes`, and `--ldflags` for installation paths with spaces or characters special to the shell or `sed`. It exits with status 1 if it cannot determine the prefix.
