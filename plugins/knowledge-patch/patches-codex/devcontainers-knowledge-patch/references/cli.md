# CLI Compatibility and Operations

## Installation and host environment

### CLI install script (source batch: `cli-2026`)

CLI 0.83.0 adds a script for installing the CLI. [PR #1142](https://github.com/devcontainers/cli/pull/1142)

### Standalone installer runtime and options

The install script bundles Node.js and supports Linux and macOS on x64 and arm64. The default executable directory is `$HOME/.devcontainers/bin`. [CLI README](https://github.com/devcontainers/cli/blob/main/README.md#install-script)

```sh
curl -fsSLo install.sh https://raw.githubusercontent.com/devcontainers/cli/main/scripts/install.sh
sh install.sh
export PATH="$HOME/.devcontainers/bin:$PATH"

# Choose an option as needed.
sh install.sh --version 0.82.0
sh install.sh --prefix "$HOME/.local/devcontainers"
sh install.sh --update
sh install.sh --uninstall
```

### Relative symlinks in the install script (source batch: `2026-10-devcontainers-cli-release-notes`)

Starting in CLI 0.90.0, the install script resolves relative symlink targets from the directory containing the link. [PR #1244](https://github.com/devcontainers/cli/pull/1244)

### Prerequisites for npm installation

Install Python and a C/C++ toolchain before running `npm install -g @devcontainers/cli`. The npm installation compiles a dependency.

### Running the CLI from a source checkout

From the repository root, install the dependencies and compile with Yarn, then invoke the local CLI with Node.js.

```sh
yarn
yarn compile
node devcontainer.js --help
```

### Non-writable home directories (source batch: `cli-0.74.0`)

The Dev Container CLI ignores `HOME` when it points to a non-writable directory, allowing commands to run in restricted environments with a read-only home directory.

## Workspace selection and command execution

### Current directory as the default workspace

Starting in CLI 0.82.0, Dev Container commands use the current directory when no workspace folder is specified.

### Git worktree common-folder mount

CLI 0.81.0 adds an option to mount a Git worktree’s shared Git directory into the container. [PR #1127](https://github.com/devcontainers/cli/pull/1127)

### Windows drive-letter case

CLI 0.86.0 lowercases Windows drive letters to match VS Code.

### WSLc support

CLI 0.88.0 adds support for WSLc. [PR #1249](https://github.com/devcontainers/cli/pull/1249)

### Environment applied by exec

`devcontainer exec` runs the command in the running dev container with `userEnvProbe`, `remoteUser`, and `remoteEnv` applied.

```sh
devcontainer exec --workspace-folder . env
```

### Container teardown commands

The CLI lists `devcontainer stop` and `devcontainer down` as planned commands. [CLI README](https://github.com/devcontainers/cli/blob/main/README.md#context)

### Global Docker CLI arguments (source batch: `2026-11-devcontainers-cli-release-notes`)

Starting in CLI 0.91.0, use `--docker-arg` to pass global options to the Docker CLI. [PR #1304](https://github.com/devcontainers/cli/pull/1304)

```sh
devcontainer up --workspace-folder . --docker-arg=--debug
```

## Registry authentication and inspection

### Opt-in OCI authentication hardening

CLI 0.89.0 adds `--oci-auth-hardening` to opt in to stricter OCI registry authentication. It supports trusted cross-origin authentication host mappings and diagnostics for assessing registry compatibility before rollout. [PR #1278](https://github.com/devcontainers/cli/pull/1278)

### OCI authentication diagnostics in failed `up` results

CLI 0.91.0 includes OCI authentication diagnostics in failed `devcontainer up` results. For blocked lookups, the diagnostics report the lookup kind and the reason it was blocked. [PR #1361](https://github.com/devcontainers/cli/pull/1361)

### Registry credential precedence

Starting in CLI 0.39.0, the CLI checks these credential sources in order when fetching OCI Features and Templates.

1. `DEVCONTAINERS_OCI_AUTH`
2. The Docker credential helper configured for the registry
3. The Docker credential store configured in Docker’s config file
4. Credentials stored directly in Docker’s config file
5. The platform’s default credential helper
6. `GITHUB_TOKEN` [PR #482](https://github.com/devcontainers/cli/pull/482)

### Anonymous retry for expired OCI credentials

Starting in CLI 0.42.0, the CLI retries the OCI bearer-token request anonymously when credentials appear to have expired. [PR #515](https://github.com/devcontainers/cli/pull/515)

### OCI registry reauthentication (source batch: `cli-2025`)

Starting in CLI 0.73.0, the CLI reauthenticates with an OCI registry after an HTTP 403 response.

### Registry inspection of tagged and digest-pinned images

Starting in CLI 0.90.0, registry inspection accepts valid image references containing both a tag and a digest (`image:tag@digest`). [PR #1311](https://github.com/devcontainers/cli/pull/1311)

## Build cache, image names, and Dockerfiles

### Build cache controls on up

CLI 0.61.0 accepts `--cache-from` and `--cache-to` on `devcontainer up` for importing and exporting the build cache. Starting in 0.59.0, `--build-no-cache` also disables the cache for the Feature build. [PR #813](https://github.com/devcontainers/cli/pull/813) · [PR #790](https://github.com/devcontainers/cli/pull/790)

```sh
devcontainer up --cache-to type=local,dest=/tmp/devcontainer-cache
```

### Explicit image names suppress the generated name

Starting in CLI 0.61.0, passing `--image-name` suppresses the automatically generated image name. Scripts that supply a name should use that name to refer to the build output. [PR #812](https://github.com/devcontainers/cli/pull/812)

### Inline cache for Feature builds

Starting in CLI 0.83.0, the build path that adds container Features uses `BUILDKIT_INLINE_CACHE` to enable BuildKit’s inline cache.

### Buildx platform variables in Dockerfiles

Starting in CLI 0.85.0, the CLI substitutes Buildx’s global build- and target-platform variables when resolving the Dockerfile’s base image and user.

### Docker Engine’s bundled Dockerfile frontend

On Docker Engine 23.0.0 and newer, CLI 0.80.3 skips downloading and injecting `dockerfile:1.4` because the engine already ships that frontend version or a newer one.

### Hidden Dockerfile syntax workaround

CLI 0.56.1 adds the hidden `--omit-syntax-directive` flag as a workaround for user namespace remapping issues. It strips `#syntax` directives from intermediate Dockerfiles, including directives supplied by the user. [PR #728](https://github.com/devcontainers/cli/pull/728)

## Container engine and base-image compatibility

### Podman user namespaces and ID mappings

CLI 0.77.0 resolves conflicts between Podman’s `--userns` option and explicit `--uidmap` or `--gidmap` mappings. It omits `--userns=keep-id` when Podman runs as root.

### Podman SELinux labeling

Starting in CLI 0.80.0, the CLI uses `label=disable` for Podman containers in place of the `z` mount flag.

### Debian `latest` compatibility

CLI 0.80.1 handles container setup on Debian `latest` images after they dropped `adduser` and `addgroup`.

### Docker 29 start events

CLI 0.80.2 handles Docker Engine 29.0.0 container `start` events, which omit deprecated fields that earlier CLI releases expected.

## Diagnostics, publishing output, and setup

### Published tags output key

Starting in CLI 0.53.0, read `publishedTags` in the output of `features info`, `features publish`, and `templates publish`. Earlier versions used `publishedVersions` for that key. [PR #670](https://github.com/devcontainers/cli/pull/670)

### Lifecycle script failure output

Starting in CLI 0.73.0, the CLI logs the output of a lifecycle script when it fails.

### Executable dotfiles installer

Starting in CLI 0.49.0, the CLI sets the execute bit on the dotfiles install script before running it. [PR #541](https://github.com/devcontainers/cli/pull/541)

### Request body size

CLI 0.83.0 removes its request-body size limit.
