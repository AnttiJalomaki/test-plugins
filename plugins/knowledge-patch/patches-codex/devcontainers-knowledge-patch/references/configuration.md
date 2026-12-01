# Configuration and Lifecycle

## Configuration discovery, workspace, and services

### Configuration discovery order

Search the workspace source folder for `.devcontainer/devcontainer.json`, then `.devcontainer.json`, then `.devcontainer/<folder>/devcontainer.json` with one level of nesting. Multiple configurations may coexist, and tools can let users select one.

### Default workspace mount point

The specification gives `/workspace` as the default in-container mount point for source code.

### Compose service selection

In a Compose configuration, `runServices` selects which services the tool starts and stops with the development environment.

## Image metadata representation and inheritance

### Image metadata label inputs and limits

The `devcontainer.metadata` image label accepts a single JSON object. The spec cites limits of about 1.3 MB per Dockerfile and 65,000 characters per line for a Dockerfile `LABEL`, and a shared request-header limit of about 500 KB when passing labels on the command line.

```dockerfile
LABEL devcontainer.metadata="{\"waitFor\":\"postCreateCommand\"}"
```

### Image metadata label shape (source batch: `cli-2026`)

Starting in CLI 0.86.0, the CLI writes `devcontainer.metadata` as a JSON array, even when it contains a single entry.

### Metadata snippets in derived images

When extending a prebuilt image, retain its existing `devcontainer.metadata` entries and append separate snippets for each added Feature and the new build's `devcontainer.json`.

### Omitting remote environment settings from metadata

CLI 0.34.0 adds `--omit-config-remote-env-from-metadata` to exclude the configuration’s `remoteEnv` from the container metadata label. [PR #453](https://github.com/devcontainers/cli/pull/453)

## Metadata merge rules

### Additive image metadata

At container creation, the local `devcontainer.json` is the final source in the merge, and string variables are substituted when their values are applied. Any `true` enables `init` or `privileged`, `capAdd` and `securityOpt` form deduplicated unions, and Feature entrypoints and contributions to the same container lifecycle hook are collected.

### Scalar image metadata overrides

The local `devcontainer.json` can override inherited `waitFor`, `containerUser`, `remoteUser`, `userEnvProbe`, `overrideCommand`, `shutdownAction`, and `updateRemoteUserUID` values. Each of these properties takes the last supplied value in the metadata merge.

### Metadata conflicts by property

Conflicting mounts use the last source, and `containerEnv` and `remoteEnv` use the last value per variable. `hostRequirements` takes the maximum per resource, and each tool defines how to merge its `customizations`.

### Port metadata replacement

A later `portsAttributes` entry replaces the entire attribute object for that port, and a later `otherPortsAttributes` value replaces the entire default attribute object. `forwardPorts` combines entries without duplicates and uses the last mapping when a mapping changes.

## Users and process environments

### Remote environment and shell probing

`remoteEnv` is applied after the image's `ENTRYPOINT` and can change during the container's lifetime. `userEnvProbe` collects variables using the configured shell type, then the tool merges them with the remote environment for injected processes.

### Linux UID and GID synchronization

With `updateRemoteUserUID` enabled and either `containerUser` or `remoteUser` specified, the tool can update the image before creating the container so the specified user's UID and GID match the local user's. On Linux, tools may skip this step when they use no bind mounts or when the container engine already translates the IDs.

## Lifecycle readiness and command ordering

### Creation readiness

`waitFor` blocks readiness through the selected creation hook and defaults to `updateContentCommand`. Tool setup can run while `postCreateCommand` is still in the background, so set `waitFor` to `postCreateCommand` if setup depends on that hook finishing.

```json
{
  "waitFor": "postCreateCommand"
}
```

### Resume order

On resume, the tool restarts the related containers and performs its own setup before running `postStartCommand` and `postAttachCommand`.

### Parallel lifecycle hook success

A lifecycle hook object runs its named commands in parallel. Every command must exit successfully for the hook to succeed.

```json
{
  "postCreateCommand": {
    "node": "npm ci",
    "python": ["python", "-m", "pip", "install", "-r", "requirements.txt"]
  }
}
```
