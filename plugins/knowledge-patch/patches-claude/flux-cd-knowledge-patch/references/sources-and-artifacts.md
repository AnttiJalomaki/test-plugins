# Sources and Artifacts

## OCI APIs, registry access, and tag encoding

### OCIRepository v1 and stable artifact interfaces

(2.6.0)

Migrate OCIRepository manifests from `source.toolkit.fluxcd.io/v1beta2` to `source.toolkit.fluxcd.io/v1` by changing `apiVersion`. The `flux build artifact`, `flux push artifact`, `flux pull artifact`, `flux tag artifact`, `flux diff artifact`, and `flux list artifacts` commands are stable, as are the config media type `application/vnd.cncf.flux.config.v1+json` and content media type `application/vnd.cncf.flux.content.v1.tar+gzip`.

### Strict registry provider validation

(2.6.0)

OCIRepository and ImageRepository now reject registry URLs that fail validation for the configured `spec.provider`, even when an image pull Secret is configured. For automatic OIDC authentication, choose the matching `aws`, `azure`, or `gcp` provider. For public access or image pull Secret authentication, omit `spec.provider` or set it to `generic`.

### Registry authentication at private addresses and after redirects

(2026-11-fluxcd-flux2-release-notes)

Source-controller can authenticate to registries whose token service uses a private address. Authentication also works when a registry redirects from HTTP to HTTPS on the same host.

### GCP sovereign cloud registries

(2.9.4)

Flux 2.8.8 added GCP sovereign cloud artifact registry support to source-controller and image-reflector-controller.

### OCI Helm tags with build metadata

(2.9.4)

Flux 2.8.8 added support for Helm's OCI tag encoding in OCIRepository. A version such as `1.2.3+build.1` uses the registry tag `1.2.3_build.1`.

## Source authentication and Git checkout

### GCS static credentials

(2.9.4)

Static authentication for Google Cloud Storage Bucket sources now requires a service account key.

### GitRepository sparse checkout

(2.6.0)

Set `spec.sparseCheckout` on a GitRepository v1 object to check out only the listed directories.

```yaml
spec:
  sparseCheckout:
    - clusters/production
    - infrastructure
```

### Mutual TLS for GitRepository

(2.6.0)

GitRepository v1 supports mutual TLS authentication for HTTPS Git remotes.

### Relative symlinks in Git sources

(2026-11-fluxcd-flux2-release-notes)

When a new Git revision removes a relative symlink, source-controller preserves the target file if it still exists in that revision.

## Commit signatures and artifact verification

### SSH Git commit signatures

(2.9.0)

Source-controller can verify SSH commit signatures through GitRepository `spec.verify`. Image automation can sign commits with an SSH key through ImageUpdateAutomation `spec.git.commit.signingKey`, and `flux bootstrap` can sign the manifest commits it pushes with an SSH key.

### Cosign 3 verification

(2.8.0)

Flux supports Cosign 3 signatures when verifying OCI artifacts and container images.

### Private Sigstore trust roots

(2.9.0)

Configure a custom Sigstore trusted root for keyless verification of OCI artifacts and container images signed through a private Sigstore deployment.

### OCI Helm chart verification

(2.9.4)

Source-controller verifies OCI Helm charts by their resolved digest, including when a chart is selected by tag.

## ArtifactGenerator composition and discovery

### ArtifactGenerator and ExternalArtifact

(2.7.0)

Add `--components-extra=source-watcher` to `flux bootstrap` or `flux install` to enable ArtifactGenerator. Alias GitRepository, OCIRepository, or Bucket inputs in `spec.sources`, then use `spec.artifacts[].copy` to compose each output or split a repository by path. Each output is an ExternalArtifact with its own revision that a Kustomization can use via `spec.sourceRef` or a HelmRelease via `spec.chartRef`.

```yaml
apiVersion: source.extensions.fluxcd.io/v1beta1
kind: ArtifactGenerator
metadata:
  name: podinfo
  namespace: apps
spec:
  sources:
    - alias: chart
      kind: OCIRepository
      name: podinfo-chart
    - alias: repo
      kind: GitRepository
      name: podinfo-values
  artifacts:
    - name: podinfo-composite
      originRevision: "@chart"
      copy:
        - from: "@chart/"
          to: "@artifact/"
        - from: "@repo/charts/podinfo/values-prod.yaml"
          to: "@artifact/podinfo/values.yaml"
          strategy: Merge
```

Use `strategy: Overwrite` to replace an existing destination file. To give services independent revisions, declare an output per service and copy a path such as `@repo/deploy/frontend/**` to `@artifact/`.

Inspect generators with `flux get artifact generator`, `flux export artifact generator`, `flux tree artifact generator`, or `flux events --for ArtifactGenerator/<name>`.

### Helm chart extraction with ArtifactGenerator

(2.8.0)

ArtifactGenerator can extract Helm charts and modify their contents when building an artifact.

### ArtifactGenerator directory discovery

(2.9.0)

Set `spec.pathPattern` to generate one ExternalArtifact per matching directory. Named captures can be substituted into artifact names, labels, and copy paths.

```yaml
spec:
  sources:
    - alias: repo
      kind: GitRepository
      name: monorepo
  pathPattern: "@repo/apps/{app}/envs/{env}"
  artifacts:
    - name: "{app}-{env}"
      copy:
        - from: "@repo/apps/{app}/envs/{env}/**"
          to: "@artifact/"
```

### Cross-namespace artifacts and tenant namespaces

(2026-10-fluxcd-flux2-release-notes)

ArtifactGenerator can produce ExternalArtifacts across namespace boundaries and supports provisioning tenant namespaces.

### ArtifactGenerator extraction and glob limits

(2.9.4)

Source-watcher confines tarball extraction to its destination and caps glob expansion. Narrow ArtifactGenerator copy patterns if a broad glob hits the expansion limit.

### Source-watcher manifest distribution

(2.9.4)

The Flux 2.9 release `install.yaml` includes source-watcher. The OCI `flux-manifests` artifact also includes it starting in 2.9.3.

### ArtifactGenerator lifecycle commands

(2026-10-fluxcd-flux2-release-notes)

Use `flux suspend artifact generator apps`, `flux resume artifact generator apps`, or `flux reconcile artifact generator apps` to manage reconciliation of the `apps` ArtifactGenerator.

## Artifact packaging

### Resolving symlinks in artifacts

(2.9.4)

Pass `--resolve-symlinks` to `flux build artifact` or `flux push artifact` to include symlink targets when packaging the artifact.

### Artifact symlink resolution in read-only directories

(2026-11-fluxcd-flux2-release-notes)

Artifact packaging with `--resolve-symlinks` now works with read-only directories.

### Extra artifact ignore paths

(2026-10-fluxcd-flux2-release-notes)

Pass `--add-ignore-paths='*.tmp'` to an artifact packaging command to exclude additional paths from the artifact.

### Credentials in artifact source URLs

(2026-11-fluxcd-flux2-release-notes)

`flux push artifact` strips embedded credentials from the source URL recorded for the artifact.
