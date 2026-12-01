# Feature Lockfiles and CLI

## Feature lockfile operations

### Default Feature lockfiles

Source: `cli-2026`.

Starting in CLI 0.87.0, `build` and `up` generate Feature lockfiles by default. Use `--no-lockfile` to skip generation or `--frozen-lockfile` to fail if the lockfile is missing or would change.

```sh
devcontainer build --no-lockfile
devcontainer up --frozen-lockfile
```

The old `--experimental-lockfile` and `--experimental-frozen-lockfile` flags still work and emit deprecation warnings.

### Inspecting locked Feature versions

Source: `cli-current`.

The CLI names the Feature lockfile `.devcontainer-lock.json`. Run `devcontainer outdated` to see which locked Features have newer versions. [CLI README](https://github.com/devcontainers/cli/blob/main/README.md#context)

### Upgrade dry run

Source: `cli-changelog`.

The `upgrade` command regenerates the Feature lockfile starting in CLI 0.52.0. Starting in 0.53.0, use `--dry-run` to preview the upgrade. [PR #645](https://github.com/devcontainers/cli/pull/645) · [PR #679](https://github.com/devcontainers/cli/pull/679)

```sh
devcontainer upgrade --dry-run
```

### Additional Features and lockfiles

Source: `cli-2026`.

Starting in CLI 0.86.1, Features passed with `--additional-features` are excluded from the generated lockfile.

## Original lockfile proposal

### Feature lockfile records

Source: `lockfile-stable`.

The original proposal places `devcontainer-lock.json` alongside `devcontainer.json` and uses a top-level `features` object keyed by lowercased Feature references, including any tag or digest. Each entry stores the full package `version`, a `resolved` artifact reference, and `integrity` as `sha256:` followed by the hexadecimal SHA-256 checksum.

### Artifact references in the lockfile

Source: `lockfile-stable`.

OCI entries use a fully qualified `@sha256:` reference in `resolved`, while HTTPS tarball entries keep the download URL in `resolved` and pin its contents with `integrity`. The lockfile omits local Features and deprecated release-based Features.

### Feature dependency records

Source: `lockfile-stable`.

A record's optional `dependsOn` array contains the lowercased keys from the Feature's `dependsOn` map in `devcontainer-feature.json`, including any version or digest suffix. Every listed dependency has its own record in `features`, and an empty array can be omitted.

```json
{
  "features": {
    "ghcr.io/codspace/dependson/a": {
      "version": "1.2.1",
      "resolved": "ghcr.io/codspace/dependson/a@sha256:932027ef71da186210e6ceb3294c3459caaf6b548d2b547d5d26be3fc4b2264a",
      "integrity": "sha256:932027ef71da186210e6ceb3294c3459caaf6b548d2b547d5d26be3fc4b2264a",
      "dependsOn": ["ghcr.io/codspace/dependson/e:2"]
    },
    "ghcr.io/codspace/dependson/e:2": {
      "version": "2.3.4",
      "resolved": "ghcr.io/codspace/dependson/e@sha256:9f36f159c70f8bebff57f341904b030733adb17ef12a5d58d4b3d89b2a6c7d5a",
      "integrity": "sha256:9f36f159c70f8bebff57f341904b030733adb17ef12a5d58d4b3d89b2a6c7d5a"
    }
  }
}
```

## Installing and running the CLI

### Standalone CLI installer

Source: `cli-2026`.

CLI 0.83.0 adds a script for installing the CLI. [PR #1142](https://github.com/devcontainers/cli/pull/1142)

Source: `cli-current`.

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

Source: `2026-10-devcontainers-cli-release-notes`.

Starting in CLI 0.90.0, the install script resolves relative symlink targets from the directory containing the link. [PR #1244](https://github.com/devcontainers/cli/pull/1244)

### Prerequisites for npm installation

Source: `cli-current-usage`.

Install Python and a C/C++ toolchain before running `npm install -g @devcontainers/cli`. The npm installation compiles a dependency.

### Running the CLI from a source checkout

Source: `cli-current-usage`.

From the repository root, install the dependencies and compile with Yarn, then invoke the local CLI with Node.js.

```sh
yarn
yarn compile
node devcontainer.js --help
```

## Building images and controlling caches

### Explicit image names suppress the generated name

Source: `cli-changelog`.

Starting in CLI 0.61.0, passing `--image-name` suppresses the automatically generated image name. Scripts that supply a name should use that name to refer to the build output. [PR #812](https://github.com/devcontainers/cli/pull/812)

### Build cache controls on up

Source: `cli-changelog`.

CLI 0.61.0 accepts `--cache-from` and `--cache-to` on `devcontainer up` for importing and exporting the build cache. Starting in 0.59.0, `--build-no-cache` also disables the cache for the Feature build. [PR #813](https://github.com/devcontainers/cli/pull/813) · [PR #790](https://github.com/devcontainers/cli/pull/790)

```sh
devcontainer up --cache-to type=local,dest=/tmp/devcontainer-cache
```

### Inline cache for Feature builds

Source: `cli-2026`.

Starting in CLI 0.83.0, the build path that adds container Features uses `BUILDKIT_INLINE_CACHE` to enable BuildKit’s inline cache.

### Buildx platform variables in Dockerfiles

Source: `cli-2026`.

Starting in CLI 0.85.0, the CLI substitutes Buildx’s global build- and target-platform variables when resolving the Dockerfile’s base image and user.

### Docker Engine’s bundled Dockerfile frontend

Source: `cli-2025`.

On Docker Engine 23.0.0 and newer, CLI 0.80.3 skips downloading and injecting `dockerfile:1.4` because the engine already ships that frontend version or a newer one.

### Hidden Dockerfile syntax workaround

Source: `cli-changelog`.

CLI 0.56.1 adds the hidden `--omit-syntax-directive` flag as a workaround for user namespace remapping issues. It strips `#syntax` directives from intermediate Dockerfiles, including directives supplied by the user. [PR #728](https://github.com/devcontainers/cli/pull/728)

## OCI registry authentication and inspection

### Opt-in OCI authentication hardening

Source: `cli-changelog`.

CLI 0.89.0 adds `--oci-auth-hardening` to opt in to stricter OCI registry authentication. It supports trusted cross-origin authentication host mappings and diagnostics for assessing registry compatibility before rollout. [PR #1278](https://github.com/devcontainers/cli/pull/1278)

### OCI authentication diagnostics in failed `up` results

Source: `2026-11-devcontainers-cli-release-notes`.

CLI 0.91.0 includes OCI authentication diagnostics in failed `devcontainer up` results. For blocked lookups, the diagnostics report the lookup kind and the reason it was blocked. [PR #1361](https://github.com/devcontainers/cli/pull/1361)

### Registry credential precedence

Source: `cli-changelog`.

Starting in CLI 0.39.0, the CLI checks these credential sources in order when fetching OCI Features and Templates.

1. `DEVCONTAINERS_OCI_AUTH`
2. The Docker credential helper configured for the registry
3. The Docker credential store configured in Docker’s config file
4. Credentials stored directly in Docker’s config file
5. The platform’s default credential helper
6. `GITHUB_TOKEN` [PR #482](https://github.com/devcontainers/cli/pull/482)

### Anonymous retry for expired OCI credentials

Source: `cli-changelog`.

Starting in CLI 0.42.0, the CLI retries the OCI bearer-token request anonymously when credentials appear to have expired. [PR #515](https://github.com/devcontainers/cli/pull/515)

### OCI registry reauthentication

Source: `cli-2025`.

Starting in CLI 0.73.0, the CLI reauthenticates with an OCI registry after an HTTP 403 response.

### Registry inspection of tagged and digest-pinned images

Source: `2026-10-devcontainers-cli-release-notes`.

Starting in CLI 0.90.0, registry inspection accepts valid image references containing both a tag and a digest (`image:tag@digest`). [PR #1311](https://github.com/devcontainers/cli/pull/1311)

## CLI arguments, output, and command availability

### Global Docker CLI arguments

Source: `2026-11-devcontainers-cli-release-notes`.

Starting in CLI 0.91.0, use `--docker-arg` to pass global options to the Docker CLI. [PR #1304](https://github.com/devcontainers/cli/pull/1304)

```sh
devcontainer up --workspace-folder . --docker-arg=--debug
```

### Published tags output key

Source: `cli-changelog`.

Starting in CLI 0.53.0, read `publishedTags` in the output of `features info`, `features publish`, and `templates publish`. Earlier versions used `publishedVersions` for that key. [PR #670](https://github.com/devcontainers/cli/pull/670)

### Request body size

Source: `cli-2026`.

CLI 0.83.0 removes its request-body size limit.

### Container teardown commands

Source: `cli-current`.

The CLI lists `devcontainer stop` and `devcontainer down` as planned commands. [CLI README](https://github.com/devcontainers/cli/blob/main/README.md#context)
