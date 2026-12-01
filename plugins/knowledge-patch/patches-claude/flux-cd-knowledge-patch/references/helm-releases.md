# Helm Releases

## Apply defaults and chart CRDs

### Helm 4 apply and health check defaults

(2.8.0)

Flux ships Helm 4 with server-side apply for new HelmReleases, explicit opt-in to server-side apply for existing releases, and kstatus health checks by default for all releases. Enable the helm-controller `UseHelm3Defaults` feature gate to restore the previous defaults.

### Helm force replacement with server-side apply

(2.9.4)

Since Flux 2.8.6, helm-controller ignores force replacement when server-side apply is enabled for the release.

### Non-CRD objects in Helm chart CRD directories

(2.9.4)

Since Flux 2.8.8, helm-controller applies non-CRD objects in a chart's `crds/` directory without forcing the apply.

### Helm CRDs under the Create policy

(2026-10-fluxcd-flux2-release-notes)

In Flux 2.9.6, HelmRelease upgrades using server-side apply stop reapplying chart CRDs under the `Create` policy.

## Rendering and values

### Helm post-render strategy default

(2.9.0)

HelmReleases now default to `combined`, which includes chart hooks in post-rendering. Explicitly select `nohooks` before upgrading if hooks must remain outside post-rendering.

### Literal Helm values references

(2.9.0)

Use literal mode in HelmRelease `spec.valuesFrom` to pass an entire ConfigMap or Secret key as a string, with the semantics of `helm install --set-literal`. This preserves content such as an `application.properties` file as a single chart value.

### Disable OCI Helm chart digest tracking

(2.6.0)

Enable the helm-controller `DisableChartDigestTracking` feature gate to stop appending OCI chart digests to chart versions. This keeps the original chart version available to charts that use it in resource labels.

## Health, retries, and inventory

### Helm release retry strategy

(2.7.0)

HelmRelease supports the `RetryOnFailure` strategy for retrying failed release operations.

### CEL health checks for Helm resources

(2.8.0)

A HelmRelease can use CEL health check expressions to define readiness for resources deployed by its chart.

### HelmRelease resource inventory

(2.8.0)

Inspect `.status.inventory` on a HelmRelease to see the Kubernetes resources it manages.

## Artifact downloads and release storage

### Helm artifact download timeout

(2.9.4)

Flux 2.8.8 made the helm-controller HTTP timeout for fetching artifacts configurable so a stalled download can time out.

### Helm release storage namespace in the CLI

(2.7.0)

Pass `--storage-namespace` to `flux create hr` to choose where Helm stores the release records.
