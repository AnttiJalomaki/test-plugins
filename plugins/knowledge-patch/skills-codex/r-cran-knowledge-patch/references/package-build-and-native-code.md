# Package Builds and Native Code

## Native code and C++

### Default C++ standard and retired C++11/14 settings
Version boundary: Changed in R 4.6.0

Package builds default to C++20 where available and fall back to C++17 where available. Packages can request C++17 if essential, but C++11 or C++14 requests in `src/Makevars` now select the default, and the `CXX11` and `CXX14` families of `R CMD config` variables are defunct.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### C API removals and header changes
Version boundary: Removed in R 4.6.0

`VECTOR_PTR` and `Rf_isFrame` were removed, with `Rf_isDataFrame` replacing `Rf_isFrame`, and installed headers drop `DATAPTR` and the non-API `LOGICAL0`, `INTEGER0`, `REAL0`, `COMPLEX0`, and `RAW0` declarations. `R_ext/PrtUtil.h` is no longer installed, and packages using `R_ObjectTable` should include `R_ext/ObjectTable.h` in place of `R_ext/Callbacks.h`.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Warnings for non-API C entry points
Version boundary: Changed in R 4.6.0

`R CMD check` upgrades use of `R_nchar`, `R_tryWrap`, `Rf_GetOption`, `R_lsInternal`, `BODY`, `FORMALS`, `CLOENV`, `SET_TYPEOF`, `STRING_PTR`, `R_duplicate_attr`, `getConnection`, `R_data_class`, `SET_OBJECT`, `ATTRIB`, `SET_ATTRIB`, and `Rf_findVarInFrame3` to warnings. The upgrade also applies to the promise entry points `PRCODE`, `SET_PRCODE`, `PRENV`, `SET_PRENV`, `PRVALUE`, `SET_PRVALUE`, and `R_PromiseExpr`, and to `Rf_allocSExp`.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Native access to character data and ALTREP
Version boundary: Changed in R 4.6.0

The deprecated `CHARACTER_DATA` and `CHARACTER_POINTER` macros now return `const` pointers. Use `R_altrep_class_name` and `R_altrep_class_package` in place of `ALTREP_CLASS`, and use the new `DATAPTR_RW()` only when implementing ALTREP `Dataptr` methods.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Experimental C API for environment bindings
Version boundary: Added in R 4.6.0

Use `R_GetBindingType` to inspect a binding without forcing delayed or active bindings, and `R_MakeDelayedBinding`, `R_MakeForcedBinding`, or `R_MakeMissingBinding` to create bindings, with `R_GetDotType` and related functions for inspecting `...`. For most lookups, `R_getVar` and `R_getVarEx` can replace the non-API `Rf_findVar` and `Rf_findVarInFrame`, with the experimental binding API covering other cases.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Graphics device API version
Version boundary: Changed in R 4.6.0

`R_GE_version` is now 17, so packages that provide devices should be reinstalled. External devices can use `GEcreateDD()` and `GEfreeDD()` for `DevDesc` allocation and release, and on-screen devices should consider `R_eval_with_gd()` to protect a drawing callback from a device closure during evaluation.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Binary packages and tarballs

### Custom binary package types
Version boundary: Added in R 4.6.0

Use `type = "<system>.binary.<build>"` with `contrib.url()` for repositories laid out as `bin/<system>/<build>/contrib/<x.y>`, where `<system>` uses lowercase letters, `<build>` uses alphanumerics and dashes, and `<x.y>` omits the patch version. Distribution authors can set `R_PLATFORM_PKGTYPE` to override `.Platform$pkgType`, and when `.Platform$pkgType` is custom, `R CMD INSTALL --build` creates `<package>_<ver>_R_<system>-<build>.tar.xz` and tooling should also handle the supported `.tar.bz2`, `.tar.zst`, and `.tar.zstd` extensions.

```r
contrib.url("https://example.org", type = "linux.binary.example")
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Binary package build timestamps
Version boundary: Changed in R 4.6.0

R considers the `Built` timestamp when installing binaries, so repositories can supply a rebuilt binary without changing the package version. `installed.packages()` and `old.packages()` now expose the full `Built` field, and `R CMD INSTALL --built-timestamp` converts RFC 2822 timestamps with an offset to ISO UTC.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Package integrity manifests
Version boundary: Added in R 4.6.0

`R CMD build --sha256` adds a `SHA256` manifest containing file hashes, lengths, and paths. `R CMD INSTALL --build` generates it by default.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Signatures for tar-based packages
Version boundary: Added in R 4.6.0

Tar-based source and binary packages can carry a detached GnuPG signature of the entire `SHA256` manifest as `SHA256.sig`, which R verifies during installation. Signing and verification require `gpg` or the command named in `GPG`, with `R CMD INSTALL --build --sign` available for signing binary packages and verification checking `.gpg` keyrings in `R_HOME/etc/keyrings` before the user's GnuPG keyring, if present.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Tarball filenames in `R CMD check`
Version boundary: Changed in R 4.6.0

`R CMD check` reads a tarball's contents to identify the package, so the tarball may have an arbitrary filename.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Development checks and tags

### Development checks without recommended packages
Version boundary: Changed in R 4.6.2

When building R, you can run `make check-devel` in a build without the recommended packages.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Tag generation with Bash or BusyBox
Version boundary: Changed in R 4.6.2

On Unix-like systems, `R CMD rtags` now handles shell escaping correctly when `sh` is Bash or BusyBox.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>
