# Nixpkgs Packaging

Read each entry with its release or state-version condition. Batch labels attribute the guidance; historical migrations retain their original release context.

## Platforms, compilers, hardening, and cross compilation

### Android SDK and NDK defaults (25.11)

*Batch: nixpkgs-release-notes.*

Android builds default to SDK 35 and NDK 27. Update Android package compositions that still request the removed NDK versions 21–26.

### Android SDK repository overrides (21.05)

*Batch: nixos-release-notes-part-005.*

Remove `includeDocs` and `lldbVersions` from androidenv arguments. LLDB comes with the NDK, `repoJson` and `repoXmls` can supply older or custom package metadata, and `extraLicenses` accepts additional SDK licenses.

### Compiler hardening flags (25.11–26.05)

*Batch: nixpkgs-release-notes.*

Nixpkgs 25.11 added the hardening flags `strictflexarrays1`, `strictflexarrays3`, `glibcxxassertions`, `libcxxhardeningfast`, and `libcxxhardeningextensive`. In 26.05, `libcxxhardeningfast` remains enabled by default and `libcxxhardeningextensive` becomes opt-in.

### CUDA toolkit and setup hooks (24.05)

*Batch: nixos-release-notes-part-003.*

The `cudaPackages.cudatoolkit` wrapper now exposes a subset of the split CUDA redistributables. Use `cudatoolkit-legacy-runfile` for the old full package, `pkgs.autoAddDriverRunpath` for the deprecated CUDA runpath hooks, and `pkgs.autoFixElfFiles` for the deprecated CUDA-scoped ELF fixup hook.

### CUDA toolkit availability (25.11)

*Batch: nixpkgs-release-notes.*

CUDA releases older than 12.6 and `cudaPackages.cudatoolkit-legacy-runfile` were removed. Update affected builds to a supported CUDA package set.

### Darwin deployment floor and libc++

*Batch: nixos-25.11.*

Nixpkgs now requires macOS 14.0 or later and defaults to SDK 14.4. Darwin builds use the system libc++, so set a newer deployment target when using C++ library features unavailable at the default target.

### Darwin platform floor and build triple

*Batch: nixos-25.05.*

Nixpkgs requires macOS 11.3 or later and drops 32-bit Darwin support. `aarch64-darwin` remains the Nix system name, while its `config` triple changes to `arm64-apple-darwin`.

### Darwin SDK layout (24.11)

*Batch: nixos-release-notes-part-002.*

Nixpkgs moved to an Xcode-style build environment with SDKs for macOS 10.12 through 15. Migrate packages that depend on the older SDK layout using the new Darwin packaging instructions. [Nixpkgs Darwin manual](https://nixos.org/manual/nixpkgs/stable/#sec-darwin)

### Default kernel and compiler versions

*Batch: nixos-25.05.*

The default kernel moves from 6.6 to 6.12, GCC from 13 to 14, and LLVM to 19 across platforms. The default Haskell package set uses GHC 9.8 and Stackage LTS 23.

### Final Intel Darwin release

*Batch: nixos-26.05.*

Nixpkgs 26.05 is the final release supporting `x86_64-darwin` builds and binaries. To suppress its deprecation warning in a flake, import Nixpkgs explicitly with the flag set, or set the same flag under `nixpkgs.config` in nix-darwin.

```nix
import nixpkgs {
  system = "x86_64-darwin";
  config.allowDeprecatedx86_64Darwin = true;
}
```

### GCC and LLVM availability (25.11)

*Batch: nixpkgs-release-notes.*

LLVM defaults to version 21, and Nixpkgs removed GCC 9–12 and LLVM 12–17.

### GHC's LLVM toolchain (25.11)

*Batch: nixpkgs-release-notes.*

Use `haskellPackages.ghc.llvmPackages` when you need the toolchain associated with GHC, since the package set no longer exposes `llvmPackages` directly. Use `forceLlvmCodegenBackend` for a Haskell package that requires LLVM code generation, and the appropriate `pkgs.llvmPackages` for ordinary LLVM library dependencies.

### glibc executable-stack requirements

*Batch: nixos-26.05.*

glibc 2.42 refuses to load a shared library that needs an executable stack when the process has no executable stack. For libraries with an incorrect flag, rebuild with `env.NIX_LDFLAGS = "-z,noexecstack";` or clear it in a binary-only library with `patchelf --clear-execstack binary-only.so`. Use `GLIBC_TUNABLES=glibc.rtld.execstack=2` only for an individual program that genuinely needs an executable stack.

### Haskell Language Server compiler support (21.11)

*Batch: nixos-release-notes-part-005.*

The dynamically linked Haskell Language Server package ships support for the default GHC only. When targeting more compiler series, use an override such as `pkgs.haskell-language-server.override { supportedGhcVersions = [ "90" "92" ]; }`.

### JAX CUDA plugins (25.05)

*Batch: nixos-release-notes-part-002.*

`python3Packages.jax` now pulls in `jaxlib` directly. For CUDA support, add a plugin such as `python3Packages.jax-cuda12-plugin` in place of selecting a CUDA build of `jaxlib`.

### LoongArch64 native build baseline

*Batch: nixos-25.11.*

The native LoongArch64 baseline is `la64v1.0` with LSX. Use `pkgsCross.loongarch64-linux-embedded` for chips without LSX, such as the 2K0300.

### Minimum evaluator version (24.11)

*Batch: nixos-release-notes-part-002.*

Nixpkgs requires Nix 2.3.17 or newer to support zstd-compressed binary artifacts.

### MPI package selection (21.05)

*Batch: nixos-release-notes-part-005.*

Optional MPI support is enabled with `useMpi` in place of supplying a non-null `mpi` argument. Open MPI is the shared default, so an overlay such as `final: prev: { mpi = prev.mpich; }` selects MPICH for packages that use that default.

### Nix 2.0 evaluator minimum (19.03)

*Batch: nixos-release-notes-part-006.*

Nixpkgs requires Nix 2.0 to evaluate. On 17.09, first switch to `nix.package = pkgs.nixStable2;` and rebuild as root before upgrading the channel. On systems pinned to `pkgs.nix1`, remove the pin or select Nix 2.0.

### Nixpkgs evaluator minimum

*Batch: nixos-25.11.*

Nixpkgs 25.11 requires Nix 2.18 or later to evaluate. The `nixVersions.nix_2_3` package was removed.

### Nixpkgs hardening flag defaults (24.05)

*Batch: nixos-release-notes-part-003.*

Set `defaultHardeningFlags` on the stdenv's `bintools-wrapper` or use the `withDefaultHardeningFlags` stdenv adapter to change its defaults. The new flags `zerocallusedregs` and `trivialautovarinit` enable `-fzero-call-used-regs=used-gpr` and `-ftrivial-auto-var-init=pattern`, respectively.

### Nixpkgs toolchain defaults

*Batch: nixos-26.05.*

The defaults are GCC 15, Node.js 24 LTS and Ruby 3.4. The separate `nodejs_latest` alias points to `nodejs_26`.

### PIE hardening flag removal

*Batch: nixos-25.11.*

Remove `"pie"` from hardening flag lists because compilers now provide PIE by default. For a build that still requires PIE to be disabled, pass `-no-pie` in `CFLAGS`.

### Platform attributes in cross builds (18.09)

*Batch: nixos-release-notes-part-006.*

`stdenv.system` and the Nixpkgs `system` attribute now identify the host platform. Use `stdenv.buildPlatform.system` for the system executing the build, and take the build, host and target platform records from `stdenv` in place of the deprecated top-level attributes.

### Platform compatibility predicates (22.11)

*Batch: nixos-release-notes-part-004.*

Use `buildPlatform.canExecute hostPlatform` when deciding whether host binaries can run on the build platform, since `lib.systems.elaborate` no longer exposes `isCompatible`. The lower-level `lib.systems.parse.isCompatible` also now rejects architectures with different endianness.

### PowerPC64 glibc ABI (25.11)

*Batch: nixpkgs-release-notes.*

`powerpc64-linux` defaults to glibc ELFv1. To target ELFv2 explicitly, use the `powerpc64-unknown-linux-gnuabielfv2` target triple or the `ppc64-elfv2` platform example.

### Propagated build inputs across platforms (18.03)

*Batch: nixos-release-notes-part-006.*

Propagation now preserves dependency roles across cross builds. Review old `propagatedNativeBuildInputs` for libraries that belong in `propagatedBuildInputs`, and move dependencies targeting the target platform directly to `depsTargetTargetPropagated` where appropriate.

### ROCm 6 package set removal (26.05)

*Batch: nixos-release-notes-part-001.*

`rocmPackages_6` was removed and `rocmPackages` now provides ROCm 7. Check out-of-tree packages for obsolete hipBLAS calls and compile-time warp-size assumptions before moving them to the new set.

## Derivation attributes, hooks, outputs, and checks

### Adding attributes to derivations (18.03)

*Batch: nixos-release-notes-part-006.*

Replace `lib.addPassthru drv passthru` with `lib.extendDerivation true passthru drv` in expressions that attach extra attributes to a derivation.

### Bash nounset in stdenv (20.03)

*Batch: nixos-release-notes-part-005.*

`stdenv` leaves `set -u` enabled in package Bash code. Initialize variables in custom build phases and hooks or give optional values an explicit default such as `${optionalFlag:-}`.

### Broken symlink checks in package outputs

*Batch: nixos-25.05.*

The new build hook catches dangling or self-referential symlinks. Fix the links or set `dontCheckForBrokenSymlinks = true;` in `mkDerivation` for a package that intentionally ships them.

### Build and host dependencies for package checks (23.05)

*Batch: nixos-release-notes-part-004.*

Move executables used by tests to `nativeCheckInputs` for `doCheck` and `nativeInstallCheckInputs` for `doInstallCheck`. Use `checkInputs` and `installCheckInputs` for libraries linked into test binaries.

### Cross derivation attributes and stdenv overrides (17.03)

*Batch: nixos-release-notes-part-006.*

Remove `.nativeDrv` and `.crossDrv` from old expressions. A package evaluated in a cross package set is already cross-compiled. Functions passed to `stdenv.overrides` now take the `self` and `super` package sets.

### Debug outputs and reference constraints

*Batch: nixos-25.11.*

When using `separateDebugInfo` with `allowedReferences`, `allowedRequisites`, `disallowedReferences`, or `disallowedRequisites`, set `__structuredAttrs = true;`. The reference constraints are disabled for the resulting `debug` output.

### Debug source lookup (25.11)

*Batch: nixpkgs-release-notes.*

With `separateDebugInfo = true;`, the build-ID entries in `$debug/lib/debug/.build-id` now include `.executable` and `.source` symlinks for the original binary and source. The `.sourceoverlay` symlink leads to a tree containing only files patched during the build.

### Derivation environment attributes

*Batch: nixos-25.11.*

`stdenv.mkDerivation` and its wrapper builders require `env` to be an attribute set. To export an environment variable literally named `env`, put it in that set as `env.env = "value";`.

### Fixed-point buildEnv arguments

*Batch: nixos-25.11.*

`buildEnv` accepts a `finalAttrs: { ... }` function and exposes the input paths as `passthru.paths`. Pass extra `stdenv.mkDerivation` arguments through `derivationArgs` and migrate away from the deprecated custom `<env-pkg>.override`.

### Flat derivation input lists

*Batch: nixos-26.05.*

Nested lists in `mkDerivation` build and runtime inputs are deprecated. Concatenate conditional lists instead, for example `nativeBuildInputs = [ pkg-config ] ++ lib.optionals withDocs [ sphinx ];`.

### JetBrains plugin derivations (26.05)

*Batch: nixpkgs-release-notes.*

Nixpkgs removed its JetBrains IDE plugin packages. Pass plugin derivations, such as those packaged outside Nixpkgs, to `jetbrains.plugins.addPlugins` in place of plugin names or IDs.

### Lazy derivations with multiple outputs (24.05)

*Batch: nixos-release-notes-part-003.*

Pass an `outputs` list to `lib.lazyDerivation` to expose multiple outputs without immediately evaluating the wrapped derivation, for example `lib.lazyDerivation { derivation = pkg; outputs = [ "out" "dev" ]; }`.

### Program selection in package version checks (25.11)

*Batch: nixpkgs-release-notes.*

`meta.mainProgram` now determines `NIX_MAIN_PROGRAM` and can trigger a rebuild when changed. Check packages using `versionCheckHook` if `meta.mainProgram` and `pname` differ, because the hook may now check a different executable.

### Python derivation overrides (24.11)

*Batch: nixos-release-notes-part-002.*

On a direct `buildPythonPackage` result, use `overridePythonAttrs` in place of `.override` or `lib.overrideDerivation` in place of `.overrideDerivation`. Packages instantiated through `callPackage` retain the override methods provided by `callPackage`.

### ShellCheck tester names (25.05)

*Batch: nixpkgs-release-notes.*

Supply `name` explicitly when calling `pkgs.testers.shellcheck`. Omitting it warns in 25.05 and will become an error in a later release.

### Structured `buildEnv` attributes

*Batch: nixos-26.05.*

Environments constructed with `buildEnv` now use only structured derivation attributes. Custom build logic attached to an environment must handle structured attributes.

### Temporary build paths in output symlinks

*Batch: nixos-25.11.*

The `no-broken-symlink` hook now fails builds whose outputs contain symlinks pointing into `$TMPDIR`. Install the targets into a persistent output before creating the links.

### The stdenv stripHash helper (17.03)

*Batch: nixos-release-notes-part-006.*

`stripHash` now writes the stripped store-path name to stdout. Capture the result with `name=$(stripHash "$path")` in place of reading the former `strippedName` variable.

## Language builders: Python

### Playwright package selection (25.05)

*Batch: nixos-release-notes-part-002.*

`pkgs.playwright` now refers to the upstream Playwright package. Select the Python launcher with `pkgs.python3Packages.toPythonApplication pkgs.python3Packages.playwright`.

### Pygame implementation on Python 3.14 (26.05)

*Batch: nixpkgs-release-notes.*

Starting with Python 3.14, `python3Packages.pygame` selects `pygame-ce`. Use `python3Packages.pygame-original` to select the original implementation explicitly.

### Python build flags and structured attributes

*Batch: nixos-25.05.*

`buildPythonPackage`, `buildPythonApplication`, and their hooks support `__structuredAttrs`. Use `pytestFlags` and `unittestFlags` for literal arguments. The legacy `*FlagsArray` options still undergo shell expansion, but `disabledTests`, `disabledTestPaths`, `setupPyBuildFlags`, and `setupPyGlobalFlags` no longer do.

### Python interpreter variants (25.11)

*Batch: nixpkgs-release-notes.*

Replace `python3Full` and its versioned variants with the corresponding regular interpreter. Bluetooth support is enabled there, and Tkinter is available separately from the interpreter's package set, for example `pkgs.python3.withPackages (ps: [ ps.tkinter ])`.

### Python package build defaults (19.03)

*Batch: nixos-release-notes-part-006.*

`buildPythonPackage` enables `strictDeps` and sets `LANG=C.UTF-8`. Put build-time executables in `nativeBuildInputs` and remove `glibcLocales` if it was included solely to supply a Unicode locale.

### Python package formats and stdenv overrides

*Batch: nixos-25.11.*

Declare the build format explicitly in `buildPythonPackage` and `buildPythonApplication`. For a setuptools project using a PEP 517 build, set `pyproject = true;` and `build-system = [ setuptools ];`. To select a custom stdenv, override the builder itself with `buildPythonPackage.override { stdenv = customStdenv; }` before passing package arguments.

### Python pytest argument removal

*Batch: nixos-26.05.*

`buildPythonPackage` and `buildPythonApplication` now reject a populated `pytestFlagsArray`. Migrate to `pytestFlags` and the `enabled*` or `disabled*` options for tests, paths and marks. Set `pytestFlagsArray = null;` or `pytestFlagsArray = [ ];` in an override to clear an inherited value.

### Python stestr tests (26.05)

*Batch: nixpkgs-release-notes.*

Add `stestrCheckHook` to a Python derivation's `nativeCheckInputs` to run `stestr run` during checks. Exclude cases with `disabledTests` or `disabledTestsRegex`.

## Language builders: Haskell

### Cabal line endings during patches (25.11)

*Batch: nixpkgs-release-notes.*

`haskellPackages.mkDerivation` normalizes Cabal files to Unix line endings before `patchPhase`. Set `dontConvertCabalFileToUnix = true;` if a patch expects CRLF input.

### GHC for cross-compiling packages (22.05)

*Batch: nixos-release-notes-part-004.*

When a cross-compiled derivation uses `pkgs.callPackage`, take `buildPackages.ghc` to get a compiler that runs on the build platform and targets the host. `pkgs.ghc` now runs on the host platform and compiles for the target, while `haskellPackages.callPackage` still supplies the build-platform compiler.

### Haskell build introspection (25.11)

*Batch: nixpkgs-release-notes.*

Replace `ghcInfo` from `haskell.lib` or `haskell.lib.compose` by comparing the platforms on `stdenv` and selecting the native compiler from `buildHaskellPackages`. Read the derivation's `doCheck` attribute to replace `controlPhases`.

### Haskell JavaScript backend

*Batch: nixos-25.11.*

The default `haskellPackages` set now uses GHC 9.10 and Stackage LTS 24. Replace the removed `haskell.compiler.ghcjs` and `haskell.compiler.ghcjs810` compilers with GHC's JavaScript backend through `pkgsCross.ghcjs`.

### Haskell LTS package-set aliases (16.09)

*Batch: nixos-release-notes-part-006.*

The old `haskell.packages.lts-x_y` attributes remain as compatibility names, but their contents track a package set based on the latest LTS at release time. Pin a suitable Nixpkgs revision when a build needs the package versions of a particular historical snapshot.

### Haskell shell completions (25.11)

*Batch: nixpkgs-release-notes.*

Replace the removed `haskell.lib.addOptparseApplicativeCompletionScripts` with `haskellPackages.generateOptparseApplicativeCompletions`.

### Multiple Haskell test targets (25.05)

*Batch: nixos-release-notes-part-002.*

In `haskellPackages.mkDerivation`, replace `testTarget = "foo bar";` with `testTargets = [ "foo" "bar" ];`.

### Overriding GHC wrappers (22.05)

*Batch: nixos-release-notes-part-004.*

Apply overrides to the wrapper function before passing the package selection. The LLVM flag is now `useLLVM`, as in `(ghc.withPackages.override { useLLVM = true; }) (p: [ p.text ])`.

## Language builders: Go and Rust

### Cargo vendoring hashes (19.09)

*Batch: nixos-release-notes-part-006.*

`cargo-vendor` starts honoring the include lists in dependency manifests, which can change the vendored output. Recompute `cargoSha256` for out-of-tree `rustPlatform.buildRustPackage` expressions that fail the fixed-output hash check after upgrading.

### Go builder compatibility removal

*Batch: nixos-25.11.*

Top-level `CGO_ENABLED` in `buildGoModule` now fails evaluation. Overrides that drop `passthru.overrideModAttrs` now emit a warning.

### Go builder environment and vendoring

*Batch: nixos-25.05.*

Use `env.CGO_ENABLED = 0;` to disable CGO in `buildGoModule`. The old top-level `CGO_ENABLED` warns, and top-level `GOOS` and `GOARCH` now error. Set `goSum = ./go.sum;` to make changes to that file trigger dependency rebuilds. The builder also accepts a `finalAttrs: { ... }` function, and `buildGoModule` replaces the removed `buildGoPackage`.

### Go vendoring and builder defaults (20.09)

*Batch: nixos-release-notes-part-005.*

Regenerate dependency hashes when replacing `buildGoModule.modSha256` with `vendorSha256` because the fetched dependencies are now stored as a vendor tree. `buildGoModule` defaults `doCheck` to `true`, and `buildGoPackage` defaults to `$out` in place of `$bin`.

### Go vendoring overrides (24.11)

*Batch: nixos-release-notes-part-002.*

Use `overrideAttrs` to change `vendorHash` in a `buildGoModule` derivation. Read `goModules` and `vendorHash` directly from the derivation because they moved out of `passthru`.

### Rust build phases and cross targets (20.09–21.05)

*Batch: nixos-release-notes-part-005.*

`buildRustPackage` tests in release mode from 20.09. In 21.05 mixed-language packages can use `rustPlatform.cargoSetupHook`, `cargoBuildHook`, `cargoCheckHook`, or `cargoInstallHook` for individual phases. Drop the old `target` argument because the target follows the C/C++ toolchain, and use `dontUseCargoParallelTests = true;` to disable test parallelism in place of `cargoParallelTestThreads`.

### Rust dependency hashes after upgrading

*Batch: nixos-25.05.*

`rustPlatform.buildRustPackage` now defaults to `fetchCargoVendor`, so regenerate `cargoHash` when upgrading from the old `fetchCargoTarball` output. Set `useFetchCargoVendor = true;` in packages that also target 24.11 to use the new format there. Replace any remaining `cargoSha256` arguments with `cargoHash`.

## Language builders: JavaScript and other ecosystems

### .NET dependency lockfiles (24.11)

*Batch: nixos-release-notes-part-002.*

Run `buildDotnetModule`'s `fetch-deps` script to generate a JSON dependency lockfile. Existing Nix lockfiles are still accepted but deprecated.

### .NET distribution paths (24.11)

*Batch: nixos-release-notes-part-002.*

Use `${pkgs.dotnet-sdk.unwrapped}/share/dotnet` for `DOTNET_ROOT`. The outer package contains the command wrapper and build hooks.

### Bazel dependency hashes (20.09–21.11)

*Batch: nixos-release-notes-part-005.*

Regenerate `buildBazelPackage` dependency hashes for the change from recursive to flat hashing in 20.09. For the configured fetch change in 21.11, regenerate the fetch hash again or set `fetchConfigured = false;`.

### Electron header layout (25.05)

*Batch: nixpkgs-release-notes.*

`electron.headers` is an extracted directory. Update builds that previously unpacked it as a tarball.

### Factor application builds (25.05)

*Batch: nixpkgs-release-notes.*

The Factor package scope moved from `factor-lang-scope` to `factorPackages`. Use `factorPackages.buildFactorApplication` to package a Factor program as an executable.

### Node package set and Yarn 1 tooling

*Batch: nixos-26.05.*

Use surviving packages at `pkgs.<name>` in place of `pkgs.nodePackages.<name>` because `nodePackages` and `node2nix` have been removed. For Yarn 1 builds, use `yarnConfigHook`, `yarnBuildHook` and `yarnInstallHook` in place of the removed `yarn2nix` tooling.

### Node.js wrapper outputs

*Batch: nixos-26.05.*

`nodejs` now combines `nodejs-slim`, its `npm` output and its `corepack` output. Move references to underlying attributes and outputs to `nodejs-slim`, for example `nodejs-slim.libv8`. Install `nodejs-slim.corepack` explicitly when using the slim package alone and needing Corepack.

### Npm workspace dependency fetching

*Batch: nixos-26.05.*

Set `npmDepsFetcherVersion = 2;` in `buildNpmPackage` or `fetcherVersion = 2;` in a direct `fetchNpmDeps` call to enable packument caching for npm workspaces.

### PHP extensions and build flags (20.09)

*Batch: nixos-release-notes-part-005.*

Select extensions through `php.withExtensions` or `php.buildEnv` and set build flags such as `embedSupport` and `apxs2Support` directly on `php.override` in place of `config.php` flags.

```nix
pkgs.php.withExtensions ({ all, ... }: with all; [ imagick opcache pdo pdo_mysql ])
```

### Pnpm dependency fetcher migration

*Batch: nixos-26.05.*

Replace `pnpm.fetchDeps` and `pnpm.configHook` with the top-level `fetchPnpmDeps` and `pnpmConfigHook`. For fetcher versions 1 or 2, set `fetcherVersion = 3;` and regenerate the dependency hash before the older formats are removed in 26.11.

### Strict dependencies in buildDunePackage (23.05)

*Batch: nixos-release-notes-part-004.*

`buildDunePackage` enables `strictDeps` by default. Put build tools such as `findlib` and `menhir` in `nativeBuildInputs` and PPX libraries that Dune builds in `buildInputs`.

### Structured attributes in Emacs Lisp builds (25.05)

*Batch: nixos-release-notes-part-002.*

Emacs Lisp builders such as `emacs.pkgs.melpaBuild` now enable `__structuredAttrs` by default. Move environment variables into the derivation's `env` attribute set.

## Fetching sources and dependency caches

### Compression for generated binary caches

*Batch: nixos-25.05.*

`mkBinaryCache` now defaults to `zstd`. Set `compression = "xz";` to keep generating XZ-compressed caches.

### Fetcher configuration defaults

*Batch: nixos-25.11.*

Set `config.rewriteURL` or `config.hashedMirrors` when importing Nixpkgs to customize `fetchurl` downloads. Use `config.gitConfig` or `config.gitConfigFile` for the default Git configuration and `config.npmRegistryOverrides` or `config.npmRegistryOverridesString` for the default `fetchNpmDeps` registry overrides.

### Git configuration ignored by `nix-prefetch-git` (23.11)

*Batch: nixos-release-notes-part-003.*

`nix-prefetch-git` ignores user and global Git configuration, so give it a repository URL that works without local URL rewrite rules.

### Git fetches limited to a subdirectory

*Batch: nixos-25.11.*

Pass `rootDir` to `fetchgit` or `--root-dir` to `nix-prefetch-git` to retain only a subdirectory of the repository. The prefetch command also accepts `--no-add-path` for use with a read-only store.

### Literal `requireFile` messages

*Batch: nixos-26.05.*

`requireFile` treats `message` and `url` arguments literally. Remove Bash here-document escaping previously added to keep text such as `$PWD` literal.

### Per-fetch Git and npm configuration (25.11)

*Batch: nixpkgs-release-notes.*

Set `gitConfigFile = ./gitconfig;` on an individual `fetchgit` call to set its `GIT_CONFIG_GLOBAL`. An individual `fetchNpmDeps` call can set `npmRegistryOverridesString` to choose its own registry overrides.

### Savannah fetcher deprecation (26.05)

*Batch: nixpkgs-release-notes.*

Migrate `fetchFromSavannah` calls to `fetchgit` for repositories or an applicable Savannah release mirror for tarballs.

### Sparse fetchgit checkouts (22.11)

*Batch: nixos-release-notes-part-004.*

Pass a list such as `sparseCheckout = [ "src" "docs" ];` in place of a multiline string. Cone mode is now the default, with the deprecated `nonConeMode = true;` available for existing non-cone patterns.

### Torrent source layout (25.11)

*Batch: nixpkgs-release-notes.*

The `rqbit` backend of `fetchtorrent` again flattens the extra directory level to match the `transmission` backend. Set `flatten = true;` to use the restored layout without a warning, or temporarily set `flatten = false;` if the build expects the subdirectory introduced in 24.11.

## Nixpkgs library, module types, and configuration

### Command-line rendering helpers (25.11)

*Batch: nixpkgs-release-notes.*

Replace `lib.cli.toGNUCommandLine` and `lib.cli.toGNUCommandLineShell` with `lib.cli.toCommandLineGNU` and `lib.cli.toCommandLineShellGNU`, respectively. The general renderers are `lib.cli.toCommandLine` and `lib.cli.toCommandLineShell`.

### Directory-based package scopes

*Batch: nixos-25.05.*

`lib.packagesFromDirectoryRecursive` can now construct nested scopes matching the source directory tree and rejects unknown arguments.

### Extending option types across modules (17.03)

*Batch: nixos-release-notes-part-006.*

Extensible types such as `lib.types.enum` allow separate declarations of the same option to contribute allowed values. This lets a module add an enum choice without editing the original option declaration.

```nix
{ lib, ... }: {
  options.example.backend = lib.mkOption {
    type = lib.types.enum [ "extra" ];
  };
}
```

### Freeform module type checking

*Batch: nixos-25.11.*

Using `types.either` directly as a `freeformType` could silently accept mismatched values. The same issue affects `oneOf`, `number`, and `numbers.*`. For a freeform attribute set whose individual values may have either of two types, wrap the union in `attrsOf`.

```nix
freeformType = lib.types.attrsOf (lib.types.either lib.types.str lib.types.int);
```

### INI list merging (24.11)

*Batch: nixos-release-notes-part-002.*

With `listsAsDuplicateKeys` or `listToValue` enabled, `pkgs.formats.ini` and `pkgs.formats.iniWithGlobalSection` no longer merge scalar definitions into lists by default. Set `atomsCoercedToLists = true;` to retain that behavior.

### Library helpers for options and paths

*Batch: nixos-25.11.*

Replace `lib.types.string` with `lib.types.str`, `lib.options.mkPackageOptionMD` with `lib.options.mkPackageOption`, and `lib.literalExample` with `lib.literalExpression` for Nix code or `lib.literalMD` for prose. Move `pathType`, `pathIsDirectory`, and `pathIsRegularFile` from `lib.sources` to `lib.filesystem`.

### Linux kernel modules output

*Batch: nixos-25.11.*

All Nixpkgs Linux kernel packages now ship their in-tree modules in the `modules` output. Update builders that copy modules from the kernel derivation to use that output, for example `pkgs.linuxPackages.kernel.modules`.

### Module helper names (25.11)

*Batch: nixpkgs-release-notes.*

Use `lib.modules.defaultOverridePriority` in place of the removed `lib.modules.defaultPriority`. Replace obsolete `lib.options.mkAliasOptionModuleMD` calls with `lib.options.mkAliasOptionModule`.

### Module imports with an extra argument (24.11)

*Batch: nixos-release-notes-part-002.*

Use `imports = [ (lib.importApply ./module.nix { name = "example"; }) ];` when the module file is a function that takes an extra positional argument before the normal module argument set.

### Neovim wrapper configuration

*Batch: nixos-26.05.*

Nixpkgs Neovim disables the Python and Ruby providers by default and puts provider configuration and Lua dependency paths in generated initialization. For a Lua dependency used in a startup command, use `nvim -c "lua require'mymodule'"` after init loads. If you set `wrapRc = false;`, arrange to load the generated init to keep its Lua paths.

### Nixpkgs configuration functions receive `lib`

*Batch: nixos-26.05.*

Use the `lib` argument directly in the Nixpkgs `config` function or `nixpkgs.config` instead of accessing it through the package-set fixed point. To support 25.11 too, use `{ pkgs, lib ? pkgs.lib, ... }: { ... }`.

### Nixpkgs overlay file discovery (17.09)

*Batch: nixos-release-notes-part-006.*

The `<nixpkgs-overlays>` entry can point to an overlay file as well as a directory. For per-user discovery, use `~/.config/nixpkgs/overlays.nix` in place of the `~/.config/nixpkgs/overlays` directory.

### Nixpkgs per-user configuration location (17.03)

*Batch: nixos-release-notes-part-006.*

Per-user configuration moved to `~/.config/nixpkgs`. The old `~/.nixpkgs/config.nix` remains a compatibility location for `config.nix`.

### Option declaration positions (23.11)

*Batch: nixos-release-notes-part-003.*

Read `options.<path>.declarationPositions` from a module's `options` argument to get `{ file, line, column }` records for its declarations. For example, inspect `options.environment.systemPackages.declarationPositions` to locate the source of the option itself.

### Paths as submodule values (20.03)

*Batch: nixos-release-notes-part-005.*

`types.submodule` and `types.submoduleWith` now accept paths to modules. Reorder `types.either (types.submodule ...) types.path` to put `types.path` first if path values must retain their literal meaning.

### Removal of list-or-attribute-set options (20.03–20.09)

*Batch: nixos-release-notes-part-005.*

`types.loaOf` was deprecated in 20.03 and removed in 20.09 in favor of `attrsOf`. Convert old list definitions that identify entries with `name` to attribute sets, for example `users.users.alice.isNormalUser = true;`.

### Removed attribute-set helpers (25.11)

*Batch: nixpkgs-release-notes.*

Use `lib.attrsets.cartesianProduct` for `cartesianProductOfSets`, `lib.attrsets.zipAttrsWithNames` for `zipWithNames`, and `lib.attrsets.zipAttrsWith` for `zip`. Replace `lib.mapAttrsFlatten` with `lib.attrsets.mapAttrsToList`.

### Strict initial accumulators in Nixpkgs folds (23.11)

*Batch: nixos-release-notes-part-003.*

`lib.lists.foldl'` and `lib.attrsets.foldlAttrs` now evaluate their initial accumulator before folding. Use `lib.lists.foldl` or `builtins.foldl'` if the code depended on the lazier initial accumulator in the old list implementation.

### String coercion predicates

*Batch: nixos-25.11.*

Replace the removed `lib.strings.isCoercibleToString` with `lib.strings.isStringLike` for string-like values. Use `lib.strings.isConvertibleWithToString` when the predicate also needs to accept null, numbers, booleans, or lists of those.

### Submodules in option declarations (19.03)

*Batch: nixos-release-notes-part-006.*

Replace `types.optionSet` and the separate `options` argument to `lib.mkOption` with `types.submodule` on the option's `type`.

```nix
options.example = lib.mkOption {
  type = lib.types.submodule {
    options.label = lib.mkOption { type = lib.types.str; };
  };
};
```

## Application packages, wrappers, and integrations

### AppImage wrapper executable names (24.05)

*Batch: nixos-release-notes-part-003.*

`appimageTools.wrapAppImage` now uses `$out/bin/${pname}` for the executable. Update downstream wrappers that reference the previous filename containing `${version}`.

### Apptainer and Singularity helper search paths (24.05)

*Batch: nixos-release-notes-part-003.*

The packages search `systemBinPaths` first, then upstream FHS paths, then the package inputs in `defaultPathInputs`, and use `systemBinPaths` to replace the deprecated `newuidmapPath` and `newgidmapPath` arguments. On NixOS, `programs.singularity.systemBinPaths` includes `/run/wrappers/bin` even for an empty list, and the old `programs.singularity.enableFakeroot` setting has no effect.

### Apptainer and Singularity vendoring overrides (25.05)

*Batch: nixpkgs-release-notes.*

Set `vendorHash` and related vendoring attributes through the package's `overrideAttrs`. The old arguments passed through `apptainer.override` or `singularity.override` are deprecated.

### Desktop entries with makeDesktopItem (22.05)

*Batch: nixos-release-notes-part-004.*

Rename `mimeType` to `mimeTypes`, use lists of strings for it and fields such as `categories`, rename `extraDesktopEntries` to `extraConfig`, and remove `extraEntries`. Supply desktop actions as the `actions` attribute set to generate the `Actions` line.

```nix
pkgs.makeDesktopItem {
  name = "viewer";
  desktopName = "Viewer";
  exec = "viewer %f";
  mimeTypes = [ "image/png" ];
  categories = [ "Graphics" ];
}
```

### Desktop packages move to top level

*Batch: nixos-26.05.*

Use top-level MATE, Xfce and Xorg packages instead of the old scopes, for example `pkgs.caja` and `pkgs.xfce4-whiskermenu-plugin`. Replace `xfce.mkXfceDerivation` with `stdenv.mkDerivation`, adding `pkg-config`, `xfce4-dev-tools` and `wrapGAppsHook3` to `nativeBuildInputs` and `"--enable-maintainer-mode"` to `configureFlags`.

### Docker image tags and digests (18.09)

*Batch: nixos-release-notes-part-006.*

`dockerTools.buildImage` defaults `tag` to `null`, which uses the Nix output hash as the image tag. `dockerTools.pullImage` now pins the registry image by digest, so refresh the fetched image's `sha256` when migrating a tag-based expression.

### GNU Radio package overrides (26.05)

*Batch: nixpkgs-release-notes.*

Pass `packageOverrides` to the GNU Radio derivation to customize dependencies in its `.pkgs` package set.

```nix
pkgs.gnuradioMinimal.override {
  packageOverrides = final: prev: {
    osmosdr = prev.osmosdr.override { airspy = null; };
  };
}
```

### HTTP/3 package variants (25.11)

*Batch: nixpkgs-release-notes.*

HTTP/3 is built into the standard `nginx`, `openresty`, `angie`, and `tengine` packages. Replace the removed `nginxQuic` and `angieQuic` flavors with `nginx` and `angie`.

### Jellyfin database migration (25.11)

*Batch: nixpkgs-release-notes.*

Upgrade an existing instance to Jellyfin 10.10.7 before starting 10.11. Back up the data and configuration directories and allow the database migration to finish uninterrupted, which can take several hours. [Jellyfin 10.11 release notes](https://jellyfin.org/posts/jellyfin-release-10.11.0/)

### k3s air-gap image attributes (25.11)

*Batch: nixpkgs-release-notes.*

`k3s.imagesList` was removed, and `k3s.airgapImages` became `k3s.airgap-images`. In the same package, replace `airgapImagesAmd64`, `airgapImagesArm64`, and `airgapImagesArm` with `airgap-images-amd64-tar-zst`, `airgap-images-arm64-tar-zst`, and `airgap-images-arm-tar-zst`, respectively.

### kbd utility outputs (25.11)

*Batch: nixpkgs-release-notes.*

Use `pkgs.kbd.scripts` for `unicode_start` and `unicode_stop`. Use `pkgs.kbdVlock` in place of the old `pkgs.kbd.vlock` output.

### Lima guest agents and mounts (25.11–26.05)

*Batch: nixpkgs-release-notes.*

Use `pkgs.lima.override { withAdditionalGuestAgents = true; }` for guests of a different architecture, since 25.11 packages only the host architecture's guest agent by default. In 26.05, Lima 2 stops mounting `/tmp/lima` by default, so declare that mount explicitly if needed.

### Linux manual page outputs (26.05)

*Batch: nixpkgs-release-notes.*

Installing `pkgs.man-pages` selects its `man` output. Install `pkgs.man-pages.out` explicitly if you need utilities such as `mansect` or `pdfman`.

### MariaDB default package (25.11)

*Batch: nixpkgs-release-notes.*

`pkgs.mariadb` selects `mariadb_114` in place of `mariadb_1011`. If an existing instance follows that alias, account for the 10.11-to-11.4 database upgrade. [MariaDB upgrade notes](https://mariadb.com/kb/en/upgrading-from-mariadb-10-11-to-mariadb-11-4/)

### MinIO package removal (26.05)

*Batch: nixpkgs-release-notes.*

`minio_legacy_fs` was removed in 26.05. Before `minio` is removed in 26.11, move existing data to a supported S3-compatible service using a client such as `rclone`.

### mpv scripts and wrapper (26.05)

*Batch: nixpkgs-release-notes.*

The `scripts` and `wrapper` attributes on `mpv-unwrapped` were removed. Select scripts from `pkgs.mpvScripts` and attach them with `pkgs.mpv.override { scripts = [ pkgs.mpvScripts.mpris ]; }`.

### Nix formatter package names

*Batch: nixos-25.11.*

Use `pkgs.nixfmt` for the stabilized formatter in place of the deprecated `pkgs.nixfmt-rfc-style`. Use `pkgs.nixfmt-classic` to keep the previous formatter.

### nvim-treesitter compatibility package (26.05)

*Batch: nixpkgs-release-notes.*

`vimPlugins.nvim-treesitter` now tracks the incompatible `main` rewrite. Select `vimPlugins.nvim-treesitter-legacy` to keep a configuration written for the older API.

### PostgreSQL build-time `pg_config`

*Batch: nixos-25.05.*

Add `postgresql.pg_config` or `libpq.pg_config` explicitly to `nativeBuildInputs` for builds that invoke `pg_config`. The executable now lives in a separate package so it can also run on the build platform when cross-compiling.

### PostgreSQL procedural language extensions

*Batch: nixos-25.05.*

Add PL/Python, PL/Perl, or PL/Tcl through `postgresql.withPackages`, for example `postgresql.withPackages (ps: [ ps.plpython3 ])`. The corresponding extension packages are `plpython3`, `plperl`, and `pltcl`.

### RetroArch core selection (21.11)

*Batch: nixos-release-notes-part-005.*

`retroArchCores` and global core selection via `nixpkgs.config.retroarch` were removed. Select the cores when constructing the package or use `pkgs.retroarchFull` for the full set.

```nix
pkgs.retroarch.override { cores = with pkgs.libretro; [ snes9x ]; }
```

### RetroArch core selection API (25.05)

*Batch: nixpkgs-release-notes.*

Replace the old `retroarch.override { cores = ...; }` call with `retroarch.withCores`. Use `wrapRetroArch` when you also need to customize settings.

```nix
pkgs.retroarch.withCores (cores: [ cores.snes9x ])
```

### Shell file installation (25.11)

*Batch: nixpkgs-release-notes.*

The `installShellFiles` hook accepts man pages on standard input, with `--name` setting the destination filename. `installShellCompletion` also supports Nushell completions.

```sh
printf '.TH FOO 1\n' | installManPage --name foo.1
```

### Stateless command lookup database

*Batch: nixos-26.05.*

`command-not-found` is enabled by default when the Nixpkgs source contains `programs.sqlite`, as channel tarballs do. This mode uses the database from the source directly.

### System Mesa and package build inputs

*Batch: nixos-25.05.*

Use `hardware.graphics.package` to select the system Mesa driver package without rebuilding dependents. Packages needing GBM or DRI should use `libgbm` or `dri-pkgconfig-stub`, respectively. Applications built against pre-25.05 Mesa can still have compatibility problems with a different system Mesa.

### TPM2 PKCS#11 Feature API (25.05)

*Batch: nixpkgs-release-notes.*

For the Feature API backend, use `tpm2-pkcs11-fapi` or set `TPM2_PKCS11_BACKEND=fapi` with the regular package. The `tpm2-pkcs11-esapi` variant supports ESAPI only.

### TPM2 resource manager selection (25.05)

*Batch: nixpkgs-release-notes.*

`tpm2-pkcs11` defaults to the kernel resource manager. Use `tpm2-pkcs11.abrmd` for daemon support, or set `security.tpm2.abrmd` for the NixOS module to select it.

### Varnish to Vinyl Cache migration (26.05)

*Batch: nixpkgs-release-notes.*

For the renamed upstream project, use the `vinyl-cache` package and the `services.vinyl-cache` module, and check the version 9 upgrade notes before reusing a VCL configuration. The `varnish` attribute selects Varnish 8, whose support ends before the 26.05 release cycle does. [Vinyl Cache 9 upgrade notes](https://vinyl-cache.org/docs/9.0/whats-new/upgrading-9.0.html)

### Versioned kernel attributes on stable (19.09)

*Batch: nixos-release-notes-part-006.*

Stable releases retain version-specific package attributes for LTS kernels. Choose `pkgs.linux_latest` or `pkgs.linux_testing` for non-LTS kernels, whose versions can advance during the stable release.

### VS Code extension builder (25.05)

*Batch: nixpkgs-release-notes.*

Pass `pname` explicitly to `vscode-utils.buildVscodeExtension`, which now requires it.

### WoW64 prefix compatibility (26.05)

*Batch: nixos-release-notes-part-001.*

`opentrack`, `slushload`, `synthesia`, `vtfedit`, `winbox`, `wineasio`, and `yabridge` now use `wineWow64Packages`. Back up data from the old prefixes and regenerate them for the new Wine layout.
