# Upgrades and Supported Platforms

## CRD and manifest migration

### Required CRD updates

(2.9.4)

Update the ArtifactGenerator and ImageUpdateAutomation CRDs together with their controllers when upgrading to Flux 2.9.4. Both CRD schemas changed.

### Repository manifest migration

(2.9.4)

The 2.9.4 CLI can migrate checked-in manifests to the Flux 2.9 APIs. Run `flux migrate -f ./manifests` on your repository's manifest directory.

## Removed API versions

Run `flux migrate` before upgrading the controllers and CRDs to move resources to stable APIs.

| Removal batch | APIs removed from the CRDs |
| --- | --- |
| 2.7.0 | `source.toolkit.fluxcd.io/v1beta1`, `kustomize.toolkit.fluxcd.io/v1beta1`, `helm.toolkit.fluxcd.io/v2beta1`, `image.toolkit.fluxcd.io/v1beta1`, `notification.toolkit.fluxcd.io/v1beta1` |
| 2.8.0 | `source.toolkit.fluxcd.io/v1beta2`, `kustomize.toolkit.fluxcd.io/v1beta2`, `helm.toolkit.fluxcd.io/v2beta2` |
| 2.9.0 | `image.toolkit.fluxcd.io/v1beta2`, `notification.toolkit.fluxcd.io/v1beta2` |

## Supported platforms and end of life

| Flux batch | Supported Kubernetes | Supported OpenShift | Flux release reaching end of life |
| --- | --- | --- | --- |
| 2.5.0 | 1.30 through 1.32 | 4.17 | 2.2 |
| 2.6.0 | 1.31 through 1.33 | 4.18 | 2.3 |
| 2.7.0 | 1.32 through 1.34 | 4.19 | 2.4 |
| 2.8.0 | 1.33 through 1.35 | 4.20 | 2.5 |
| 2.9.0 | 1.34 through 1.36 | 4.21 | 2.6 |

### Kubernetes support for Flux 2.10 (2026-10-fluxcd-flux2-release-notes)

Flux 2.10 supports Kubernetes 1.35 starting at 1.35.2, 1.36 starting at 1.36.1, and 1.37 starting at 1.37.0.
