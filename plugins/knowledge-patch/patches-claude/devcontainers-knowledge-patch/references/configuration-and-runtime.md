# Configuration and Runtime

## Configuration discovery and workspaces

### Configuration discovery order

Source: `core-configuration`.

Search the workspace source folder for `.devcontainer/devcontainer.json`, then `.devcontainer.json`, then `.devcontainer/<folder>/devcontainer.json` with one level of nesting. Multiple configurations may coexist, and tools can let users select one.

### Current directory as the default workspace

Source: `cli-2026`.

Starting in CLI 0.82.0, Dev Container commands use the current directory when no workspace folder is specified.

### Default workspace mount point

Source: `core-configuration`.

The specification gives `/workspace` as the default in-container mount point for source code.

### Git worktree common-folder mount

Source: `cli-2026`.

CLI 0.81.0 adds an option to mount a Git worktree’s shared Git directory into the container. [PR #1127](https://github.com/devcontainers/cli/pull/1127)

### Compose service selection

Source: `spec-reference`.

In a Compose configuration, `runServices` selects which services the tool starts and stops with the development environment.

### Windows drive-letter case

Source: `cli-2026`.

CLI 0.86.0 lowercases Windows drive letters to match VS Code.

## Image metadata and merging

### Image metadata input and CLI output

Source: `core-configuration`.

The `devcontainer.metadata` image label accepts a single JSON object. The spec cites limits of about 1.3 MB per Dockerfile and 65,000 characters per line for a Dockerfile `LABEL`, and a shared request-header limit of about 500 KB when passing labels on the command line.

```dockerfile
LABEL devcontainer.metadata="{\"waitFor\":\"postCreateCommand\"}"
```

Source: `cli-2026`.

Starting in CLI 0.86.0, the CLI writes `devcontainer.metadata` as a JSON array, even when it contains a single entry.

### Additive image metadata

Source: `core-configuration`.

At container creation, the local `devcontainer.json` is the final source in the merge, and string variables are substituted when their values are applied. Any `true` enables `init` or `privileged`, `capAdd` and `securityOpt` form deduplicated unions, and Feature entrypoints and contributions to the same container lifecycle hook are collected.

### Scalar image metadata overrides

Source: `spec-reference`.

The local `devcontainer.json` can override inherited `waitFor`, `containerUser`, `remoteUser`, `userEnvProbe`, `overrideCommand`, `shutdownAction`, and `updateRemoteUserUID` values. Each of these properties takes the last supplied value in the metadata merge.

### Metadata conflicts by property

Source: `core-configuration`.

Conflicting mounts use the last source, and `containerEnv` and `remoteEnv` use the last value per variable. `hostRequirements` takes the maximum per resource, and each tool defines how to merge its `customizations`.

### Port metadata replacement

Source: `core-configuration`.

A later `portsAttributes` entry replaces the entire attribute object for that port, and a later `otherPortsAttributes` value replaces the entire default attribute object. `forwardPorts` combines entries without duplicates and uses the last mapping when a mapping changes.

### Metadata snippets in derived images

Source: `spec-reference`.

When extending a prebuilt image, retain its existing `devcontainer.metadata` entries and append separate snippets for each added Feature and the new build's `devcontainer.json`.

### Omitting remote environment settings from metadata

Source: `cli-changelog`.

CLI 0.34.0 adds `--omit-config-remote-env-from-metadata` to exclude the configuration’s `remoteEnv` from the container metadata label. [PR #453](https://github.com/devcontainers/cli/pull/453)

## Users, environments, and lifecycle hooks

### Remote environment and shell probing

Source: `core-configuration`.

`remoteEnv` is applied after the image's `ENTRYPOINT` and can change during the container's lifetime. `userEnvProbe` collects variables using the configured shell type, then the tool merges them with the remote environment for injected processes.

### Environment applied by exec

Source: `cli-current-usage`.

`devcontainer exec` runs the command in the running dev container with `userEnvProbe`, `remoteUser`, and `remoteEnv` applied.

```sh
devcontainer exec --workspace-folder . env
```

### Linux UID and GID synchronization

Source: `core-configuration`.

With `updateRemoteUserUID` enabled and either `containerUser` or `remoteUser` specified, the tool can update the image before creating the container so the specified user's UID and GID match the local user's. On Linux, tools may skip this step when they use no bind mounts or when the container engine already translates the IDs.

### Creation readiness

Source: `core-configuration`.

`waitFor` blocks readiness through the selected creation hook and defaults to `updateContentCommand`. Tool setup can run while `postCreateCommand` is still in the background, so set `waitFor` to `postCreateCommand` if setup depends on that hook finishing.

```json
{
  "waitFor": "postCreateCommand"
}
```

### Resume order

Source: `core-configuration`.

On resume, the tool restarts the related containers and performs its own setup before running `postStartCommand` and `postAttachCommand`.

### Parallel lifecycle hook success

Source: `core-configuration`.

A lifecycle hook object runs its named commands in parallel. Every command must exit successfully for the hook to succeed.

```json
{
  "postCreateCommand": {
    "node": "npm ci",
    "python": ["python", "-m", "pip", "install", "-r", "requirements.txt"]
  }
}
```

### Lifecycle script failure output

Source: `cli-2025`.

Starting in CLI 0.73.0, the CLI logs the output of a lifecycle script when it fails.

### Executable dotfiles installer

Source: `cli-changelog`.

Starting in CLI 0.49.0, the CLI sets the execute bit on the dotfiles install script before running it. [PR #541](https://github.com/devcontainers/cli/pull/541)

## Host and container engine compatibility

### Non-writable home directories

Source: `cli-0.74.0`.

The Dev Container CLI ignores `HOME` when it points to a non-writable directory, allowing commands to run in restricted environments with a read-only home directory.

### Podman user namespaces and ID mappings

Source: `cli-2025`.

CLI 0.77.0 resolves conflicts between Podman’s `--userns` option and explicit `--uidmap` or `--gidmap` mappings. It omits `--userns=keep-id` when Podman runs as root.

### Podman SELinux labeling

Source: `cli-2025`.

Starting in CLI 0.80.0, the CLI uses `label=disable` for Podman containers in place of the `z` mount flag.

### Debian `latest` compatibility

Source: `cli-2025`.

CLI 0.80.1 handles container setup on Debian `latest` images after they dropped `adduser` and `addgroup`.

### Docker 29 start events

Source: `cli-2025`.

CLI 0.80.2 handles Docker Engine 29.0.0 container `start` events, which omit deprecated fields that earlier CLI releases expected.

### WSLc support

Source: `cli-2026`.

CLI 0.88.0 adds support for WSLc. [PR #1249](https://github.com/devcontainers/cli/pull/1249)
