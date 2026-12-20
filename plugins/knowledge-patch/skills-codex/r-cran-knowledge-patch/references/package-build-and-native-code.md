# Package Builds and Native Code

## Compiler selection and C interface migration

### C++ standard for package builds (r-4.6.0)

R selects C++20 by default when available, falls back to C++17, and requires one of the two for C++ support. Packages that need C++17 can set `CXX_STD = CXX17` in `src/Makevars`. Requests for C++11 or C++14 now use the default, and the `CXX11` and `CXX14` families of `R CMD config` variables are defunct.

### Removed or changed C interfaces (r-4.6.0)

Use `Rf_isDataFrame` in place of the removed `Rf_isFrame` and include `R_ext/ObjectTable.h` for `R_ObjectTable`. `R_ext/PrtUtil.h` is no longer installed, `VECTOR_PTR` is removed, and installed headers drop the declarations of `DATAPTR`, `LOGICAL0`, `INTEGER0`, `REAL0`, `COMPLEX0`, and `RAW0`. The deprecated `CHARACTER_DATA` and `CHARACTER_POINTER` macros now return const pointers. Additional entry points, including `FRAME`, `ENCLOS`, `OBJECT`, and `SET_BODY`, are hidden and their declarations have been removed.

### Non-API C checks (r-4.6.0)

`R CMD check` now warns on additional non-API calls, including `BODY`, `FORMALS`, `CLOENV`, `STRING_PTR`, `SET_TYPEOF`, `ATTRIB`, `SET_ATTRIB`, `Rf_findVarInFrame3`, the `PRCODE`/`PRENV`/`PRVALUE` accessors and setters, and `Rf_allocSExp`. Uses of non-API variables now receive a note.

## C access to objects, environments, and bindings

### ALTREP C access (r-4.6.0)

Use `R_altrep_class_name` and `R_altrep_class_package` to obtain ALTREP class and package symbols. Use `DATAPTR_RW()` only in ALTREP `Dataptr` implementations.

### C attribute access (r-4.6.0)

Use `R_getAttributes` for the C equivalent of `attributes()` or `R_mapAttrib` to iterate over attributes. The API also provides `R_getAttribCount`, `R_getAttribNames`, and `R_hasAttrib`.

### C environment lookup (r-4.6.0)

`R_getVar` and `R_getVarEx` cover most uses of `Rf_findVar` and `Rf_findVarInFrame`. `R_envSymbols` lists the symbols bound in an environment, and `R_getRegisteredNamespace` returns the registered namespace environment for a name or `R_NilValue`.

### Experimental C binding API (r-4.6.0)

Inspect a binding without forcing it using `R_GetBindingType`, and create delayed, forced, or missing bindings with `R_MakeDelayedBinding`, `R_MakeForcedBinding`, or `R_MakeMissingBinding`. Retrieve expressions with `R_ForcedBindingExpression` and `R_DelayedBindingExpression`, and the environment of a delayed binding with `R_DelayedBindingEnvironment`.

For `...` bindings in call environments, use `R_findDotsEnv`, `R_DotsExist`, `R_DotsLength`, `R_DotsNames`, and `R_DotsElt`. Inspect an argument's binding type with `R_GetDotType` and its saved expression or environment with `R_DotDelayedExpression`, `R_DotDelayedEnvironment`, or `R_DotForcedExpression`.

## Binary repositories, rebuilds, and integrity

### Custom binary package types (r-4.6.0)

R accepts `<system>.binary.<build>` as a package type, with lowercase letters in `system` and alphanumerics or dashes in `build`. For example, `type = "linux.binary.release"` uses the repository path `bin/linux/release/contrib/4.6`.

R distributors can set `R_PLATFORM_PKGTYPE` to select the native `.Platform$pkgType`. With a custom native type, `R CMD INSTALL --build` emits `<package>_<ver>_R_<system>-<build>.tar.xz`. Repository tooling should accept `.tar.bz2`, `.tar.xz`, `.tar.zst`, and `.tar.zstd` binaries.

### Binary rebuild timestamps (r-4.6.0)

Binary package updates consider the `Built` timestamp even when the version is identical. The `Built` column of `installed.packages()` and `old.packages()` now contains the full DESCRIPTION entry, and `R CMD INSTALL --built-timestamp` converts RFC 2822 timestamps with offsets to ISO UTC.

### Package integrity and signing (r-4.6.0)

`R CMD build --sha256` adds a `SHA256` manifest of file hashes, lengths, and paths. `R CMD INSTALL --build` generates it by default for binaries.

For tar-based source or binary packages, put a detached signature of the entire manifest in `SHA256.sig`, or build and sign a binary with `R CMD INSTALL --build --sign pkg.tar.gz`. Installation verifies signatures with `gpg` or the command selected by `GPG`, consulting `.gpg` keyrings in `R_HOME/etc/keyrings` before the user's keyring.

## Building R and packages

### Unix builds of R (r-4.6.0)

Building the manuals requires Texinfo 6.8 or later, and `make docs` now fails on base package documentation errors. Set `LIBR_LDFLAGS` to override the linker flags for `libR` independently of `LDFLAGS`.

### Development checks without recommended packages (2026-12-r-and-cran-documentation)

`make check-devel` now works on R builds that omit the recommended packages.

### Self-provided vignette engines (r-4.6.0)

`R CMD build` installs a package that provides its own vignette engine so the engine is available during the build.

### Tags generation under Bash or BusyBox (2026-12-r-and-cran-documentation)

On Unix-alikes, `R CMD rtags` now works when Bash or BusyBox provides `sh`.

## Graphics device integration

### Graphics device compatibility (r-4.6.0)

Reinstall packages that provide graphics devices for graphics engine version 17. External devices can allocate and free `DevDesc` with `GEcreateDD()` and `GEfreeDD()`. On-screen devices can call `R_eval_with_gd()` to keep a device open while evaluating R code during drawing.
