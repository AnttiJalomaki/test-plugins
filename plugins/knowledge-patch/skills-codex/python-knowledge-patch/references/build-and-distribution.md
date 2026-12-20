# Build and distribution

## Interpreter build options

### System libmpdecimal by default

Version boundary: Changed in 3.13.0b1

`configure` now defaults `--with-system-libmpdec` to `yes` and uses `pkg-config` to find the dependencies for the `decimal` extension when that option is enabled.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Emscripten builds for Node.js and browsers

Version boundary: Removed in 3.14.0a2

Drop `--with-emscripten-target` from configure commands. A single Emscripten build can run in both Node.js and browsers.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Mimalloc build default

Version boundary: Changed in 3.13

CPython bundles a modified version of mimalloc and enables it by default on supported platforms. Free-threaded builds require it, while other builds can omit it.

Source: <https://www.python.org/downloads/release/python-31315/>

### Frame pointers in native builds

Version boundary: Changed in 3.15

CPython now enables frame pointers where supported, passes the compiler flags through `sysconfig`, and offers `--without-frame-pointers` to opt out. Custom native build systems should preserve these flags, or enable equivalent options when building code without the Python compiler flags, to keep native stack unwinding intact.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Explicit bundled libmpdecimal selection

Version boundary: Changed in 3.15

Source builds no longer fall back implicitly to bundled `libmpdec`. Pass `--without-system-libmpdec` or `--with-system-libmpdec=no` to select the bundled copy.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Custom errors for missing standard-library modules

Version boundary: Added in 3.15.0a3

Distributors can pass `--with-missing-stdlib-config=FILE` to `configure` to supply a JSON file with custom error messages for missing standard-library modules.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Statically linking the interpreter in a shared build

Version boundary: Added in 3.15.0b1

With `--enable-shared`, pass `--enable-static-libpython-for-interpreter` to link libpython statically into the interpreter and still build the shared libpython for other programs.

```sh
./configure --enable-shared --enable-static-libpython-for-interpreter
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Selecting libffi on macOS

Version boundary: Changed in 3.15.2

macOS builds honor `LIBFFI_CFLAGS` and `LIBFFI_LIBS` even when the SDK provides `libffi`, so `ctypes` can be built against a different `libffi`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Experimental JIT

### Building the experimental JIT for runtime opt-in

Version boundary: Added in 3.13

Build CPython with `./configure --enable-experimental-jit=yes-off` to include the experimental JIT with a default of off, then set `PYTHON_JIT=1` to enable it at runtime. On Windows, use `PCbuild/build.bat --experimental-jit` to enable the experimental JIT or `--experimental-jit-interpreter` to enable the Tier 2 interpreter.

Source: <https://docs.python.org/3/3.13.html>

### Experimental JIT in release binaries

Version boundary: Added in 3.14

Official macOS and Windows release binaries include the experimental JIT compiler.

Source: <https://www.python.org/downloads/release/python-3147/>

### LLVM dependency for JIT builds

Version boundary: Changed in 3.15

Building CPython with the JIT enabled now requires LLVM 21 for stencil generation. Running the resulting Python does not require LLVM to be installed.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Build metadata and installation prefixes

### POSIX pkg-config names for CPython build variants

Version boundary: Changed in 3.13

On POSIX, CPython's pkg-config filenames now include ABI flags. For example, the free-threaded build generates `python-3.13t.pc` and the debug build generates `python-3.13d.pc`.

Source: <https://docs.python.org/3/3.13.html>

### Installed build metadata

Version boundary: Added in 3.14.0a6

Python installs the PEP 739 `build-details.json` in the platform-independent standard library directory, where build tools can locate it.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Static library paths in build metadata

Version boundary: Changed in 3.15.1

`build-details.json` reports the corrected `libpython.static` path for `--enable-shared` builds. Framework builds omit the static library entry because they install no static library.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Relative paths in generated build metadata

Version boundary: Changed in 3.15.2

When given both `--relative-paths` and `--config-file-path`, `Tools/build/generate-build-details.py` now writes the correct paths to `build-details.json` regardless of the working directory.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Installation prefixes in POSIX `python3-config`

Version boundary: Changed in 3.15.2

The shell version of `python3-config`, used on POSIX platforms except macOS, now handles installation prefixes containing spaces or characters special to the shell or `sed`. It exits with status `1` if it cannot determine the prefix.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Installers and release artifacts

### Release artifact signatures

Version boundary: Removed in 3.14

Python release artifacts from 3.14 onward omit PGP signatures. Sigstore is recommended for verification.

Source: <https://www.python.org/downloads/release/python-3147/>

### Official Android packages

Version boundary: Added in 3.14

Python publishes official Android embeddable packages. The 3.14.7 files list includes downloads for `aarch64` and `x86_64`.

Source: <https://www.python.org/downloads/release/python-3147/>

### Windows install manager transition

Version boundary: unversioned, documented as of 2026-08-05

The Windows install manager is available from the Windows Store or its download page, and the traditional installer remains available throughout 3.14 and 3.15. The downloadable JSON manifest lists the installable packages, file URLs, and hashes for the release and is optional when installing the latest release.

```powershell
py install 3.14
```

Source: <https://www.python.org/downloads/release/python-3147/>

### Free-threading support in macOS installers

Version boundary: Changed in 3.15.0

The official macOS binaries now install free-threading support by default.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Virtual environments

### POSIX virtual environment library layout

Version boundary: Changed in 3.15

On POSIX, `venv` creates a separate `platlib` directory as needed when `sys.platlibdir` differs from `lib`. This replaces the `lib64 -> lib` symlink and separates pure Python modules from platform-specific modules.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Virtual environments with a separate base executable

Version boundary: Changed in 3.15.2

When the base executable resolves outside the installation specified by `home` in `pyvenv.cfg`, Python finds the standard library from `home` and extension modules from the resolved executable’s installation.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
