# Edit Commands

## Keep the force flag when switching label commands

Since 5.6.0, `kustomize edit add labels` handles `-f` the same way as
`kustomize edit add commonLabels`, so scripts can keep the flag when
switching commands.

## Add multiple labels without selectors

Since 5.8.0, `kustomize edit add labels --without-selector` can add multiple
labels in a single invocation without raising a duplicate-key error.

## Register a transformer configuration

Kustomize v5.8.2 adds `kustomize edit add configuration` to register a
transformer configuration file under `configurations` in
`kustomization.yaml` (2026-09-kubernetes-sigs-kustomize-release-notes).

```sh
kustomize edit add configuration transformer-config.yaml
```

## Remove a component

Use `kustomize edit remove component` with the component path listed under
`components` in `kustomization.yaml`
(2026-09-kubernetes-sigs-kustomize-release-notes).

```sh
kustomize edit remove component ../components/metrics
```
