# Feature Authoring

## Feature identifiers and options

### Feature identifier casing

Source: `features-spec`.

The Feature spec treats identifiers in `devcontainer.json` as case-insensitive and calls for normalizing them to lowercase.

### Feature publisher redirect

Source: `0.79.0`.

The Dev Container CLI redirects Feature references from `devcontainers-contrib` to `devcontainers-extra`. Existing `devcontainer.json` files can keep using the old publisher name.

### Installer option names and values

Source: `feature-authoring`.

Option IDs become environment variables in `install.sh` after replacing punctuation with underscores, collapsing a leading run of digits and underscores to one underscore, and uppercasing the result. Unset options use their manifest defaults, booleans arrive as the strings `true` and `false`, and string options can take either free-form suggestions via `proposals` or a fixed set of choices via `enum`.

```json
{
  "options": {
    "9-mode": {
      "type": "string",
      "proposals": ["fast", "small"],
      "default": "fast"
    }
  }
}
```

With this default, the installer receives `_MODE=fast`.

### String shorthand for the version option

Source: `feature-authoring`.

A string-valued Feature entry in `devcontainer.json` supplies the Feature's `version` option. In this example, `:1` selects the Feature package tag and `"3.10"` is the value the installer receives in `VERSION`.

```json
{
  "features": {
    "ghcr.io/devcontainers/features/python:1": "3.10"
  }
}
```

## Installer execution and resource names

### Feature installer invocation

Source: `features-spec`.

Build tools should set the execute bit on `install.sh` and invoke it directly so the script's shebang selects the interpreter.

### Container environment during installation

Source: `feature-authoring`.

A Feature's `containerEnv` values become Dockerfile `ENV` instructions before its installer runs, so `install.sh` can read those values during the image build.

### Target user and home directory

Source: `feature-authoring`.

The root installer receives `_CONTAINER_USER` and `_CONTAINER_USER_HOME` for the container account and `_REMOTE_USER` and `_REMOTE_USER_HOME` for the development account. With no configured `remoteUser`, both pairs describe the container account.

### Stable per-container resource names

Source: `feature-authoring`.

Use `${devcontainerId}` in eligible string values of `entrypoint`, `mounts`, and `customizations` to name resources after the build. The alphanumeric ID is unique on the host and stable across rebuilds, and prebuilt images need to keep it out of build inputs.

```json
{
  "mounts": [
    {
      "source": "dind-var-lib-docker-${devcontainerId}",
      "target": "/var/lib/docker",
      "type": "volume"
    }
  ]
}
```

## Dependencies and installation order

### Required Feature dependencies

Source: `feature-authoring`.

`dependsOn` recursively schedules required Features with the specified options and honors OCI tag or digest pins, with a creation failure if any dependency cannot be installed. For a locally authored Feature, resolve relative dependency paths from the directory containing the active `devcontainer.json`.

```json
{
  "dependsOn": {
    "ghcr.io/devcontainers/features/python:1": {"version": "3.10"},
    "./features/shared": {}
  }
}
```

### HTTPS tarball dependencies

Source: `feature-dependencies`.

A `dependsOn` key can be the direct HTTPS URL of a packaged Feature tarball. Deprecated release-based identifiers are unsupported, and tools may reject or ignore `dependsOn` when it contains one.

```json
{
  "dependsOn": {
    "https://example.com/features/devcontainer-feature-tools.tgz": {}
  }
}
```

### Ordering after an optional Feature

Source: `feature-authoring`.

`installsAfter` takes unversioned IDs and matches them by canonical name, including renamed Features. It applies only to Features already queued through configuration or hard dependencies, and a cycle among applicable ordering constraints should fail resolution.

```json
{
  "installsAfter": ["ghcr.io/devcontainers/features/python"]
}
```

### User install-order priorities

Source: `feature-authoring`.

In `devcontainer.json`, `overrideFeatureInstallOrder` gives earlier unversioned IDs higher priority across all matching instances whose hard and applicable soft dependencies are satisfied. An ID absent from the resolved installation set may cause resolution to fail.

```json
{
  "features": {
    "ghcr.io/devcontainers/features/python:1": {}
  },
  "overrideFeatureInstallOrder": ["ghcr.io/devcontainers/features/python"]
}
```

### Stable order within an installation round

Source: `feature-dependencies`.

Each round installs all ready Features at the highest priority, ordered lexicographically by fully qualified resource name with any OCI tag or digest removed for this comparison. Ties are broken by tag from oldest to newest (`latest` last), then by number of explicitly supplied options (most first), then by option keys and values (lexicographically), and finally by canonical name (the digest-qualified ID for OCI).

### When a Feature runs more than once

Source: `feature-authoring`.

OCI references deduplicate when their manifest digests and executed option values match, while direct HTTPS tarball references compare the archive contents and executed option values. Local Features are treated as distinct, and one published Feature can run more than once with different options, so its installer needs to tolerate repeated changes to shared state such as `PATH`.

### OCI dependency metadata

Source: `feature-authoring`.

Published OCI manifests carry the complete `devcontainer-feature.json` serialized as the string annotation `dev.containers.metadata`. If it is absent, a tool must download and extract the package to read the dependency declarations.

### Dependency resolution on recreation

Source: `feature-authoring`.

Both directly selected Features and their resolved dependencies are stored in image metadata. Resuming the container or creating one from the existing image reuses that resolution, so recreate from `devcontainer.json` without reusing the resolved image to refresh the dependency graph.

## Lifecycle and customization contributions

### Feature lifecycle hook order

Source: `feature-authoring`.

For each hook, Feature contributions run from the project workspace in Feature installation order, before the matching hook in `devcontainer.json`. All commands in one Feature's object-form hook finish before the next Feature or the user's hook begins.

### Feature customization merges

Source: `features-spec`.

Within each `customizations` namespace in `devcontainer-feature.json`, the Feature spec takes the union of arrays and replaces other values.

## Publishing and testing Features

### Feature renames within a namespace

Source: `feature-authoring`.

Rename the source folder and manifest `id` together, add the former ID to `legacyIds`, then bump the existing version sequence and republish. Publishing skips an existing exact version and refreshes the major and minor tags for a new release.

```json
{
  "id": "docker-outside-of-docker",
  "version": "2.0.2",
  "name": "Docker (Docker Outside of Docker)",
  "legacyIds": ["docker-from-docker"]
}
```

### Duplicate Feature tests

Source: `cli-changelog`.

CLI 0.46.0 adds a duplicate mode to `devcontainer features test` to check whether a Feature tolerates repeated installation. [PR #553](https://github.com/devcontainers/cli/pull/553)

### Retaining Feature test containers

Source: `cli-changelog`.

Starting in CLI 0.39.0, `devcontainer features test` removes its test containers automatically. Pass `--preserve-test-containers` to keep them for debugging. [PR #450](https://github.com/devcontainers/cli/pull/450)
