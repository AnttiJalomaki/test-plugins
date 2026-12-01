# Packages, build, and configuration

## Configuration syntax and tool settings

### Snake-case configuration keys (1.15.0)

In `gleam.toml`, use `[dev_dependencies]` for development dependencies and `tag_prefix` inside `[repository]`. The old spellings `dev-dependencies` and `tag-prefix` still work and are deprecated.

### TOML 1.1 project configuration (1.18.0)

Gleam commands now accept TOML 1.1 syntax in `gleam.toml`, including multiline inline tables.

```toml
javascript = {
  source_maps = true,
}
```

### Development tool configuration

Put file-based development tool settings under `tools.<tool_name>` in `gleam.toml`. Settings that vary between runs can come from environment variables or command-line arguments.

```toml
[tools.lustre.build]
minify = true
```

## Create, check, and upgrade a project

### Suggested names for new projects (1.8.0)

If a project name is invalid, `gleam new` suggests a valid name and asks whether to use it. For example, `gleam new type` offers `type_app` because `type` is reserved.

### Skip repository scaffolding

Use `gleam new --skip-github my_app` to omit the `.github/` files. Use `--skip-git` to also skip Git initialization and omit `.gitignore` and `.git/`.

### Fail a build on warnings

Run `gleam build --warnings-as-errors` to make compiler warnings fail the build in CI.

### Rewrite deprecated code

Run `gleam fix` in the project to rewrite deprecated Gleam code as part of an upgrade.

## Development entrypoints

### Development-only modules (1.11.0)

Modules in `dev/` can import `src/` modules and use development dependencies, and are excluded from production builds. For a package named `my_app`, run `gleam dev` to call `main` in `dev/my_app_dev.gleam`.

### Suppress development progress output (1.17.0)

Pass `--no-print-progress` to `gleam dev` to hide compilation and launch progress while keeping the program's output.

```sh
gleam dev --no-print-progress
```

## Dependency sources and scopes

### Git dependencies (1.9.0)

Use `git` and `ref` for a dependency in `gleam.toml`. The `ref` accepts a tag, branch, or commit SHA.

```toml
[dependencies]
gleam_stdlib = { git = "https://github.com/gleam-lang/stdlib.git", ref = "957b83b" }
```

### Git dependencies in repository subdirectories (1.18.0-update-2)

Set the optional `path` field in a Git dependency entry in `gleam.toml` when the package lives below the repository root.

```toml
[dependencies]
my_package = {
  git = "https://github.com/example/monorepo",
  ref = "main",
  path = "packages/my_package",
}
```

### Dependency interoperability and scopes

Hex packages built with rebar3 or Mix use the same version requirement syntax as Gleam packages. Development dependencies are excluded from the published package, and a dependency can appear in only one of `[dependencies]` and `[dev_dependencies]`.

## Inspect, resolve, and update dependencies

### Inspect the dependency tree (1.8.0)

Run `gleam deps tree` to see the project's dependency relationships and resolved versions. Use `--package` to show a dependency's subtree or `--invert` to trace every path from a dependency back to the project.

```sh
gleam deps tree
gleam deps tree --package package_c
gleam deps tree --invert package_b
```

### Dependency tree flag conflict (1.14.0)

`gleam deps tree` now fails if you pass both `--invert` and `--package`. Run each view separately if you need both.

### Dependency conflicts show constraint chains (1.12.0)

A failed dependency resolution identifies the package with no compatible version and traces each conflicting constraint through the dependencies that introduced it. The chains show which direct dependency or version range in `gleam.toml` led to the conflict.

### Major dependency update notifications (1.12.0)

`gleam update` and `gleam deps download` report available major versions alongside the currently resolved versions. To adopt a major version outside the declared range, update the constraint in `gleam.toml`.

### Dependency version changes in CLI output (1.13.0)

When dependency resolution adds, removes, or changes versions after a dependency edit or `gleam update`, the CLI reports the changes, including those to transitive packages.

### List outdated dependencies (1.14.0)

Run `gleam deps outdated` to compare current dependency versions with the latest releases in the package repository. The command can show newer major versions.

### Count outdated dependencies (1.17.0)

`gleam deps outdated` now prints how many packages have newer versions, including an explicit summary when all packages are current, such as `0 of 12 packages have newer versions available.`

## Hex authentication and registry access

### Hex authentication uses OAuth2 (1.15.0)

Gleam now authenticates to Hex exclusively through OAuth2 and revokes any locally stored legacy tokens on its first use with Hex after upgrading. The password that encrypts local Hex tokens must be at least eight characters long.

### Earlier Hex authentication workflow and encrypted credentials (1.7.0)

The first authenticated Hex operation prompts for account credentials and creates a long-lived API token. Gleam stores the token locally and encrypts it with a password you choose. Later authenticated operations prompt for that local password to unlock it.

### Custom CA certificates for Hex (1.9.0)

Set `GLEAM_CACERTS_PATH` to the path to your CA certificates before running Gleam to use them for requests to Hex.

### Authenticate Hex reads for higher rate limits (1.18.0-update-2)

Set `HEXPM_READ_API_KEY` to a Hex API key with read permissions to use the higher authenticated rate limits. Gleam uses this key only for read operations.

### Signed registry metadata for Hex dependencies (1.18.0)

Gleam uses the signature-verified Hex registry metadata for both a package's dependency requirements and the checksum it checks against the downloaded tarball.

### Reject invalid application names from Hex (2026-10-gleam-release-notes)

Starting with Gleam 1.19.2, the build tool rejects invalid application names returned by the Hex API.

## Publishing requirements and checks

### Module namespace checks during publishing (1.7.0)

`gleam publish` warns and asks for confirmation if modules pollute the shared top-level namespace. For a package named `pumpkin`, put its submodules under `src/pumpkin/` to reduce the chance of name collisions.

### Confirmation for `gleam_` package names (1.7.0)

Publishing a package whose name begins with the core team's `gleam_` prefix now requires typing a longer confirmation.

### Confirmation for `0.x` releases (1.7.0)

`gleam publish` asks for confirmation when the package version has major version `0`.

### `echo` checks when publishing (1.9.0)

`gleam publish` flags `echo` debug expressions left in a package.

### Modules without public definitions (1.14.0)

The compiler warns when a module has no public definitions. `gleam publish` rejects packages containing such modules.

### Publishing requires a package README (1.15.0)

`gleam publish` rejects a package with a missing README or the default README generated by `gleam new`. Supply your own README for the package documentation homepage.

### Detect a parent Git repository when publishing (1.17.0)

`gleam publish` detects the enclosing Git repository when the package being published lives in a subdirectory of a monorepo.

## Package ownership, retirement, and hosted docs

### Transfer Hex package ownership (1.13.0)

Use `gleam hex owner transfer` to transfer an existing Hex package to another account.

### Add a Hex package owner (1.16.0)

Use `gleam hex owner add` to add another account as a co-owner of a Hex package you own.

### Hex ownership command flags (1.18.0-update-2)

Pass the recipient's username with `--user` to `gleam hex owner transfer`. Pass the package name with `--package` to `gleam hex owner add`.

### Retire and restore Hex releases

Run `gleam hex retire <package> <version> <reason> [message]` to retire a release with a reason and an optional message. Use `gleam hex unretire my_app 1.2.0` to restore it.

### Remove hosted documentation

Run `gleam docs remove --package my_app --version 1.2.0` to remove the generated HTML docs for a specific release from HexDocs.

## Repository source links

### Repository tag prefixes for monorepos (1.12.0; 1.15.0)

Set `tag_prefix` in the `[repository]` table of `gleam.toml` to prepend a package-specific prefix to the default release tag used by generated source links. The original form, `tag-prefix = "widget-"`, still works but is deprecated in 1.15.0.

### Tangled source links (1.13.0)

Configure the repository in `gleam.toml` to link definitions in generated documentation to the Tangled source.

```toml
repository = { type = "tangled", user = "me", repo = "my_project" }
```

### Source links for hosted and self-hosted repositories

In `[repository]`, the `forgejo` and `gitea` types take `host`, `user`, and `repo`. Set `path` to a package directory relative to the repository root for monorepo source links, or use `type = "custom"` with `url` to generate a single repository link.

```toml
[repository]
type = "gitea"
host = "https://git.example.com"
user = "team"
repo = "services"
path = "packages/my_app"
```

## Generated documentation

### Search shortcuts in generated documentation (1.8.0)

Press `Cmd+K`, `Ctrl+K`, `s`, or `/` to focus the search field in generated HTML documentation.

### Search Gleam packages on HexDocs (1.9.0)

Generated HTML documentation includes an index that lets HexDocs search find functions and types within published Gleam packages.

### Type names in generated HTML documentation (1.11.0)

Generated signatures preserve source type-variable names such as `Dict(key, value)`. Imported types appear with module qualifiers, and hovering over a type such as `decode.Decoder` shows its full module path while clicking opens its documentation.

### Related links in package documentation

Set the top-level `links` array to display related sites in the generated docs and on Hex, for example `links = [{ title = "Guide", href = "https://example.com/guide" }]`.

### Extra documentation pages

Add a `[[documentation.pages]]` entry for each extra Markdown page. The `path` field names the generated HTML page and `source` points to the Markdown file in the project.

```toml
[[documentation.pages]]
title = "Deployment"
path = "deployment.html"
source = "docs/deployment.md"
```

### Internal module globs

The top-level `internal_modules` list matches module names and hides them from generated docs while leaving their public definitions importable. For a package named `my_app`, its default is `internal_modules = ["my_app/internal", "my_app/internal/*"]`.

## Exports and OTP application configuration

### Export package information as JSON (1.10.0)

Run `gleam export package-information` to write the package's information to a JSON file that another build tool can consume.

### Export a package interface

Run `gleam export package-interface --out interface.json` to write the project's modules, functions, and types to a JSON file for tooling.

### Export JavaScript and TypeScript preludes

Use `gleam export javascript-prelude` or `gleam export typescript-prelude` to obtain the corresponding prelude for interop tooling.

### Export a single-file BEAM program (1.17.0)

Run `gleam export escript` to validate the project's `main` function and bundle its compiled BEAM modules into one executable named after the project. The destination machine needs Erlang installed.

```sh
gleam export escript
./my_project
```

### Cross-platform Erlang shipments (1.10.0)

`gleam export erlang-shipment` includes both Windows and POSIX entrypoint scripts regardless of the build host. A shipment built on Windows can use its POSIX entrypoint when deployed to Linux.

### POSIX exit signals in Erlang shipments (1.11.0)

The POSIX launcher generated by `gleam export erlang-shipment` now lets the Erlang VM receive exit signals such as `SIGTERM`.

### OTP application startup

In `[erlang]`, set `application_start_module` to the Erlang module atom for the module implementing the OTP application behaviour. List additional OTP applications to start in `extra_applications`.

```toml
[erlang]
application_start_module = "my_app@application"
extra_applications = ["inets", "ssl"]
```

## Release artifacts

### Container image audit metadata (1.10.0)

The release container images include a software bill of materials (SBOM) and SLSA provenance for supply-chain audits.

### Windows ARM64 release binaries (1.11.0)

The release includes a precompiled executable for Windows ARM64.
