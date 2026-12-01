# Upgrade and Namespace Propagation

## Child namespace inheritance

Kustomize 5.8.0 can fail to propagate namespaces to child kustomizations.
If your builds depend on that inheritance, wait for a patch release before
upgrading.

Kustomize 5.8.1 restores namespace propagation to child kustomizations, so
builds that rely on namespace inheritance can upgrade to this release.

## Fetched OpenAPI schemas must be JSON

Kustomize reports an error when it fetches an OpenAPI schema in a format
other than JSON. Serve remote schemas as JSON when referencing them through
`openapi.path` (2026-09-kubernetes-sigs-kustomize-release-notes).

## Version reporting for Go builds

When the build-time version flag and Go dependency metadata provide no
version, `kustomize version` falls back to the main module version embedded
in the binary (`BuildInfo.Main.Version`) (5.7.0-update-2).

## Upgrading Kustomize embedded in kubectl

Kustomize v5.8.3 removes dependencies and compressed blobs that interfered
with upgrading the version embedded in `kubectl`
(2026-10-kubernetes-sigs-kustomize-release-notes).
