# Deno 2 Migration

## Configuration and command-line migration

### `node_modules` mode selection (2.0.0)

Deno only selects the default bring-your-own-`node_modules` mode from a `package.json` at the workspace root. Passing the bare `--node-modules-dir` flag selects `auto` mode, as in `deno run --node-modules-dir main.ts`.

### Cached remote modules (2.0.0)

The remote-module cache directory under `DENO_DIR` is named `remote`. Update tooling that looks for the former `deps` directory.

### Compiler option validation (2.0.0)

Deno rejects unsupported `compilerOptions`. Type checking now enables `noImplicitOverride` by default, so methods that override a base class method need the `override` modifier. The override check is skipped for remote modules.

### Extensionless files (2.0.0)

Deno treats an extensionless entry point as TypeScript by default. Use `deno run --ext=js ./script` to run it as JavaScript. Automatic `deno lint` and `deno fmt` discovery skips extensionless files.

### Local and global uninstall (2.0.0)

`deno uninstall` without `-g` acts as `deno remove` and removes a project dependency. Use `deno uninstall -g my-tool` to remove a globally installed command.

### Local import maps (2.0.0)

The `importMap` field in `deno.json` accepts local files only. Save a remote map alongside the config and set `"importMap": "./import_map.json"`.

### Placement of CLI flags (2.0.0)

Put subcommand flags after the subcommand. For example, `deno run --allow-read main.ts` is accepted. Putting `--allow-read` before `run` produces an error.

### Versioned CLI JSON output (2.0.0)

CLI `--json` output includes a `version` field. In `deno info --json` it is a top-level field, and the old `emit` and `map` fields are gone.

## Changed runtime declarations

### Stack trace limit type (2.3.0)

`Error.stackTraceLimit` is declared on `ErrorConstructor`. Code that used the removed `ErrorWithStackTraceLimit` interface can use the built-in declaration.

### Typed FFI pointers (2.0.0)

The `Deno.UnsafeFnPointer` constructor no longer accepts an untyped `Deno.PointerObject` through its deprecated overload. Use a pointer typed for the native function signature.
