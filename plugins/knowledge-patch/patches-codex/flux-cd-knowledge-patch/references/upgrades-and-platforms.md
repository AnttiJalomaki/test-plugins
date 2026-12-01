# Upgrades and platform support

## Stored API migration

Run `flux migrate` before upgrading controllers and CRDs to move resources to
stable APIs. The following APIs are removed from the CRDs:

| Source batch | Removed APIs |
| --- | --- |
| `2.7.0` | `source.toolkit.fluxcd.io/v1beta1`, `kustomize.toolkit.fluxcd.io/v1beta1`, `helm.toolkit.fluxcd.io/v2beta1`, `image.toolkit.fluxcd.io/v1beta1`, `notification.toolkit.fluxcd.io/v1beta1` |
| `2.8.0` | `source.toolkit.fluxcd.io/v1beta2`, `kustomize.toolkit.fluxcd.io/v1beta2`, `helm.toolkit.fluxcd.io/v2beta2` |
| `2.9.0` | `image.toolkit.fluxcd.io/v1beta2`, `notification.toolkit.fluxcd.io/v1beta2` |

## Repository, CRD, and managed-fields updates

### Repository manifest migration

Source batch: `2.9.4`.

The 2.9.4 CLI can migrate checked-in manifests to the Flux 2.9 APIs. Run `flux migrate -f ./manifests` on your repository's manifest directory.

### Required CRD updates

Source batch: `2.9.4`.

Update the ArtifactGenerator and ImageUpdateAutomation CRDs together with their controllers when upgrading to Flux 2.9.4. Both CRD schemas changed.

### Managed-fields API version migration

Source batch: `2.9.4`.

Flux 2.8.6 introduced the kustomize-controller flag `--feature-gates=MigrateAPIVersion=true` to migrate API versions recorded in resources' managed fields.

## Platform compatibility and end of life

| Source batch | Supported Kubernetes | Supported OpenShift | Flux release reaching end of life |
| --- | --- | --- | --- |
| `2.5.0` | 1.30 through 1.32 | 4.17 | 2.2 |
| `2.6.0` | 1.31 through 1.33 | 4.18 | 2.3 |
| `2.7.0` | 1.32 through 1.34 | 4.19 | 2.4 |
| `2.8.0` | 1.33 through 1.35 | 4.20 | 2.5 |
| `2.9.0` | 1.34 through 1.36 | 4.21 | 2.6 |

### Supported Kubernetes versions

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Flux 2.10 supports Kubernetes 1.35 starting at 1.35.2, 1.36 starting at 1.36.1, and 1.37 starting at 1.37.0.
