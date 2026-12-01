# Feature Lockfiles

## CLI lockfile behavior and commands

### Inspecting locked Feature versions

The CLI names the Feature lockfile `.devcontainer-lock.json`. Run `devcontainer outdated` to see which locked Features have newer versions. [CLI README](https://github.com/devcontainers/cli/blob/main/README.md#context)

### Default Feature lockfiles (source batch: `cli-2026`)

Starting in CLI 0.87.0, `build` and `up` generate Feature lockfiles by default. Use `--no-lockfile` to skip generation or `--frozen-lockfile` to fail if the lockfile is missing or would change.

```sh
devcontainer build --no-lockfile
devcontainer up --frozen-lockfile
```

The old `--experimental-lockfile` and `--experimental-frozen-lockfile` flags still work and emit deprecation warnings.

### Additional Features and lockfiles

Starting in CLI 0.86.1, Features passed with `--additional-features` are excluded from the generated lockfile.

### Upgrade dry run

The `upgrade` command regenerates the Feature lockfile starting in CLI 0.52.0. Starting in 0.53.0, use `--dry-run` to preview the upgrade. [PR #645](https://github.com/devcontainers/cli/pull/645) · [PR #679](https://github.com/devcontainers/cli/pull/679)

```sh
devcontainer upgrade --dry-run
```

## Original proposal: records and artifact references

### Feature lockfile records (source batch: `lockfile-stable`)

The original proposal places `devcontainer-lock.json` alongside `devcontainer.json` and uses a top-level `features` object keyed by lowercased Feature references, including any tag or digest. Each entry stores the full package `version`, a `resolved` artifact reference, and `integrity` as `sha256:` followed by the hexadecimal SHA-256 checksum.

### Artifact references in the lockfile

OCI entries use a fully qualified `@sha256:` reference in `resolved`, while HTTPS tarball entries keep the download URL in `resolved` and pin its contents with `integrity`. The lockfile omits local Features and deprecated release-based Features.

### Feature dependency records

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
