# Namespaces and Helm

## Namespace inheritance in child kustomizations

Kustomize 5.8.0 can fail to propagate namespaces to child kustomizations.
If your builds depend on that inheritance, wait for a patch release before
upgrading.

Kustomize 5.8.1 restores namespace propagation to child kustomizations, so builds
that rely on namespace inheritance can upgrade to 5.8.1.

## Pass the kustomization namespace to charts

In 5.8.0, the kustomization's top-level `namespace` now passes through to
`helmCharts`. Chart entries can omit their own `namespace` when they should use
the kustomization's namespace.

## Pull prerelease chart versions

In 5.7.0, set `version: devel` on a `helmCharts` entry to let Helm consider
prerelease chart versions when pulling the chart.

## Render charts with Helm v3 or Helm v4

In 5.8.1, Kustomize can render charts declared in `helmCharts` with either
Helm v3 or Helm v4.
