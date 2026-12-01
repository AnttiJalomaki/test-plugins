# Build, packages, and tools

## Package configuration and dependencies

### Package names and fingerprints

Batch: `0.14.0-update-2`.

In `build.zig.zon`, package names must be bare Zig identifiers and both name and version are limited to 32 bytes. Keep the toolchain-generated `fingerprint` across releases of a package. For a fork of a maintained upstream, remove the field and run `zig build` to obtain a new fingerprint.

### Minimal project initialization

Batch: `0.15.1`.

`zig init --minimal` (or `-m`) creates `build.zig.zon` and adds a stub `build.zig` if one is absent.

### ZIP dependencies

Batch: `0.13.0-update-2`.

Package dependency URLs in `build.zig.zon` can point to ZIP archives.

### Named paths from dependencies

Batch: `0.14.0-update-2`.

Expose a source or generated `LazyPath` with `b.addNamedLazyPath` and retrieve it with `Dependency.namedLazyPath`.

```zig
// Dependency's build script
b.addNamedLazyPath("schema", b.path("schema.json"));
// Consumer's build script
const schema = b.dependency("tool", .{}).namedLazyPath("schema");
```

## Build steps and installed artifacts

### Installing build headers

Batch: `0.14.0-update-2`.

Pass a `LazyPath` to `Compile.installHeader`, `Compile.installHeadersDirectory`, and `b.addInstallHeaderFile`. Call `artifact.installConfigHeader(config_h)` to use the config header's `include_path`, or `artifact.installHeader(config_h.getOutput(), "foo.h")` to set a different subpath. If you need the compiler-emitted header installed, set `install_artifact.emitted_h = artifact.getEmittedH()` explicitly.

### Windows DLL installation

Batch: `0.13.0-update-2`.

`b.installArtifact` places Windows DLLs beside executables under `<prefix>/bin/`, where the Windows loader looks for them. Import libraries go under `<prefix>/lib/`.

### Build steps that modify files

Batch: `0.14.0-update-2`.

Use `b.addUpdateSourceFiles()` for a step that writes back to the source tree. Migrate directory removal to a `LazyPath`, for example `b.addRemoveDirTree(.{ .cwd_relative = tmp_path })`.

### Build steps that inherit stderr

Batch: `0.13.0-update-2`.

With `run_step.stdio = .inherit`, the build runner takes a global lock so only one subprocess at a time owns stdout and stderr. The step always runs when it appears in the build graph and fails if the subprocess crashes or exits with a nonzero status.

### Test object files

Batch: `0.15.1`.

Use `zig test-obj src/root.zig` or set `.emit_object = true` in `b.addTest` to produce a linkable object. In this mode the build runner does not communicate with the test runner, and the default runner reports failures over stderr.

## Watch mode, diagnostics, and timing

### Watch debounce

Batch: `0.14.0-update-2`.

`zig build --watch` waits 50 ms by default after detecting a file change. Set a different delay with `--debounce <ms>`.

### macOS watch mode

Batch: `0.15.1`.

`zig build --watch` now works with typical editors on macOS through the File System Events API.

### Build web interface and timing

Batch: `0.15.1`.

`zig build --webui` keeps the build process alive and exposes build steps and a manual rebuild control. Add `--time-report` for per-step timing and compile-step breakdowns by phase, file, and declaration.

### Incremental diagnostics without emitting a binary

Batch: `0.15.1`.

Incremental compilation remains experimental. For diagnostics-only builds, use `-fincremental -fno-emit-bin`, or `zig build --watch -fincremental -Dno-bin` if the build script exposes `-Dno-bin`.

### Incremental builds that emit binaries on x86-64 Linux

Batch: `2026-10-zig-release-notes`.

With the ELF linker's incremental support in Zig 0.17.0, most projects targeting `x86_64-linux` can use `zig build -fincremental --watch` to rebuild binaries incrementally as source files change.

## IDE build integration

### Build Server Protocol

Batch: `2026-10-zig-release-notes`.

Run `zig build --listen=-` to serve the configured build graph to IDEs and other tools. Clients can inspect steps, configured options, and dependencies (the list of exposed module names is still pending), request specific steps, and receive step start and completion events with errors and generated files.

### ZLS compatibility

Batch: `2026-10-zig-release-notes`.

The split of build configuration and execution into separate processes breaks ZLS compatibility with Zig 0.17.0.

## Object copying and terminal output

### Single-section objcopy

Batch: `0.13.0-update-2`.

`Step.ObjCopy` now takes one section name to keep. Repeated `-j` options to `zig objcopy` keep only the last section named.

### Objcopy support regression

Batch: `0.15.1`.

Some previously supported `zig objcopy` operations now return an `unimplemented` error.

### Forced color in redirected output

Batch: `0.13.0-update-2`.

Replace `YES_COLOR` with `CLICOLOR_FORCE=1` to force color when output is redirected. `zig env` now reports `CLICOLOR_FORCE`.
