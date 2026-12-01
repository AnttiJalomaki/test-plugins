# Helm Charts

## Consider prerelease chart versions

Since 5.7.0, set `version: devel` on a `helmCharts` entry to let Helm consider
prerelease chart versions when pulling the chart.

## Use the kustomization's namespace

Since 5.8.0, the kustomization's top-level `namespace` passes through to
`helmCharts`. Chart entries can omit their own `namespace` when they should
use the kustomization's namespace.

## Render with Helm v3 or v4

Since 5.8.1, Kustomize can render charts declared in `helmCharts` with either
Helm v3 or Helm v4.
