# Patch files and edit commands

## Patch file contents

### Empty patches as placeholders

In 5.7.0, a referenced patch file containing only blank lines or YAML comments
is accepted as a no-op, so it can serve as a placeholder.

### Multiple strategic-merge deletes in one file

Attribution: `5.7.0-update-2`.

A single strategic-merge patch file can contain multiple `$patch: delete`
documents without causing `kustomize build` to panic.

### Programmatic patch options

In 5.8.0, the API adds `PatchArgs` for populating patch options programmatically.

## Label editing

### Force flag compatibility

In 5.6.0, `kustomize edit add labels` handles `-f` the same way as
`kustomize edit add commonLabels`, so scripts can keep the flag when switching
commands.

### Multiple labels without selectors

In 5.8.0, `kustomize edit add labels --without-selector` can add multiple labels
in a single invocation without raising a duplicate-key error.

## Transformer configurations and components

### Register a transformer configuration file

Attribution: `2026-09-kubernetes-sigs-kustomize-release-notes`.

Kustomize v5.8.2 adds `kustomize edit add configuration` to register a transformer
configuration file under `configurations` in `kustomization.yaml`.

```sh
kustomize edit add configuration transformer-config.yaml
```

### Remove a component by its listed path

Attribution: `2026-09-kubernetes-sigs-kustomize-release-notes`.

Use `kustomize edit remove component` with the component path listed under
`components` in `kustomization.yaml`.

```sh
kustomize edit remove component ../components/metrics
```

## Fetched OpenAPI schemas

Attribution: `2026-09-kubernetes-sigs-kustomize-release-notes`.

Kustomize now reports an error when it fetches an OpenAPI schema in a format
other than JSON. Serve remote schemas as JSON when referencing them through
`openapi.path`.

## Build version reporting

Attribution: `5.7.0-update-2`.

When the build-time version flag and Go dependency metadata provide no version,
`kustomize version` falls back to the main module version embedded in the binary
(`BuildInfo.Main.Version`).

## Upgrading Kustomize embedded in kubectl

Attribution: `2026-10-kubernetes-sigs-kustomize-release-notes`.

Kustomize v5.8.3 removes dependencies and compressed blobs that interfered with
upgrading the version embedded in `kubectl`.
