# Sources, authentication, and artifacts

## Registry sources and authentication

### OCIRepository v1 and stable artifact interfaces

Source batch: `2.6.0`.

Migrate OCIRepository manifests from `source.toolkit.fluxcd.io/v1beta2` to `source.toolkit.fluxcd.io/v1` by changing `apiVersion`. The `flux build artifact`, `flux push artifact`, `flux pull artifact`, `flux tag artifact`, `flux diff artifact`, and `flux list artifacts` commands are stable, as are the config media type `application/vnd.cncf.flux.config.v1+json` and content media type `application/vnd.cncf.flux.content.v1.tar+gzip`.

### Strict registry provider validation

Source batch: `2.6.0`.

OCIRepository and ImageRepository now reject registry URLs that fail validation for the configured `spec.provider`, even when an image pull Secret is configured. For automatic OIDC authentication, choose the matching `aws`, `azure`, or `gcp` provider. For public access or image pull Secret authentication, omit `spec.provider` or set it to `generic`.

### GCS static credentials

Source batch: `2.9.4`.

Static authentication for Google Cloud Storage Bucket sources now requires a service account key.

### GCP sovereign cloud registries

Source batch: `2.9.4`.

Flux 2.8.8 added GCP sovereign cloud artifact registry support to source-controller and image-reflector-controller.

### Registry authentication at private addresses and after redirects

Source batch: `2026-11-fluxcd-flux2-release-notes`.

Source-controller can authenticate to registries whose token service uses a private address. Authentication also works when a registry redirects from HTTP to HTTPS on the same host.

### OCI Helm tags with build metadata

Source batch: `2.9.4`.

Flux 2.8.8 added support for Helm's OCI tag encoding in OCIRepository. A version such as `1.2.3+build.1` uses the registry tag `1.2.3_build.1`.

## Object identity and remote clusters

### Object-level workload identity

Source batch: `2.6.0`.

Enable the opt-in `ObjectLevelWorkloadIdentity` feature gate on the relevant controllers to use per-object cloud identities. Kustomization can use them for SOPS decryption through KMS, and OCIRepository and ImageRepository can use them for registry access.

### Object identity and token permissions

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Flux 2.10 always enables object identity and retires the `ObjectLevelWorkloadIdentity` feature gate. If a controller relies on the default Flux RBAC to create ServiceAccount tokens, bind a ClusterRole granting `create` on `serviceaccounts/token` to that controller's ServiceAccount before upgrading. [Required RBAC](https://github.com/fluxcd/flux2/pull/6139)

### Workload identity for additional sources and providers

Source batch: `2.7.0`.

Set `Bucket.spec.serviceAccountName` for per-object authentication to S3, Azure Blob Storage, or Google Cloud Storage, or `GitRepository.spec.serviceAccountName` for Azure DevOps. Image automation can also authenticate to Azure DevOps with workload identity, and `Provider.spec.serviceAccountName` selects the per-object identity for Azure DevOps, Azure Event Hubs, and Google Pub/Sub notifications.

### Workload identity for remote clusters

Source batch: `2.7.0`.

Set `spec.kubeConfig.configMapRef.name` on a Kustomization or HelmRelease to reference the authentication configuration for a remote EKS, AKS, or GKE cluster. Flux can authenticate to the remote cluster using a workload identity on the hub cluster.

### Remote cluster token audiences

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Remote cluster authentication via `spec.kubeConfig.configMapRef` uses object identity. In the referenced ConfigMap's `data`, rename `audiences` to `credential.auth.fluxcd.io/audiences` and keep the configured audience value.

### Credential annotation changes on reconciliation

Source batch: `2026-11-fluxcd-flux2-release-notes`.

In Flux 2.10.1, controller reconciliation picks up changes to the ServiceAccount annotations `credential.auth.fluxcd.io/username` and `gcp.auth.fluxcd.io/workload-identity-provider` on the next reconcile.

### Default ServiceAccounts for providers

Source batch: `2026-11-fluxcd-flux2-release-notes`.

Source-controller, image-reflector-controller, and image-automation-controller look up the default ServiceAccount only for authentication providers that use one.

### SPIFFE mTLS between controllers

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Flux 2.10 adds SPIFFE-based mutual TLS for inter-controller traffic and an HTTPS port on controller Services. [Inter-controller mTLS](https://github.com/fluxcd/flux2/pull/6127)

## Git authentication, checkout, and signatures

### GitHub App installation authentication

Source batch: `2.5.0`.

Source and image automation can authenticate to GitHub through an app installation. Select `--provider=github` when creating the Git source with `flux create source git` and set the GitRepository's `spec.secretRef.name` to the generated Secret.

```sh
flux create secret githubapp github-auth   --app-id=1   --app-installation-id=2   --app-private-key=/path/to/private-key.pem
```

### GitHub App installation lookup

Source batch: `2.8.0`.

Flux can discover the GitHub App installation ID from the Git repository's owner.

### GitHub App client ID in generated Secrets

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Pass `--app-client-id` to `flux create secret githubapp` to include the app's client ID in the generated Secret.

### Mutual TLS for GitRepository

Source batch: `2.6.0`.

GitRepository v1 supports mutual TLS authentication for HTTPS Git remotes.

### Mutual TLS for GitHub App authentication

Source batch: `2.7.0`.

GitRepository supports mutual TLS when authenticating with a GitHub App.

### CodeCommit workload identity

Source batch: `2.9.0`.

Flux can use workload identity for CodeCommit GitRepository authentication and can bootstrap directly onto CodeCommit.

### SSH Git commit signatures

Source batch: `2.9.0`.

Source-controller can verify SSH commit signatures through GitRepository `spec.verify`. Image automation can sign commits with an SSH key through ImageUpdateAutomation `spec.git.commit.signingKey`, and `flux bootstrap` can sign the manifest commits it pushes with an SSH key.

### GitRepository sparse checkout

Source batch: `2.6.0`.

Set `spec.sparseCheckout` on a GitRepository v1 object to check out only the listed directories.

```yaml
spec:
  sparseCheckout:
    - clusters/production
    - infrastructure
```

### Relative symlinks in Git sources

Source batch: `2026-11-fluxcd-flux2-release-notes`.

When a new Git revision removes a relative symlink, source-controller preserves the target file if it still exists in that revision.

## Artifact and image verification

### Cosign 3 verification

Source batch: `2.8.0`.

Flux supports Cosign 3 signatures when verifying OCI artifacts and container images.

### Private Sigstore trust roots

Source batch: `2.9.0`.

Configure a custom Sigstore trusted root for keyless verification of OCI artifacts and container images signed through a private Sigstore deployment.

### OCI Helm chart verification

Source batch: `2.9.4`.

Source-controller verifies OCI Helm charts by their resolved digest, including when a chart is selected by tag.

## Artifact composition and discovery

### ArtifactGenerator and ExternalArtifact

Source batch: `2.7.0`.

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

Source batch: `2.8.0`.

ArtifactGenerator can extract Helm charts and modify their contents when building an artifact.

### ArtifactGenerator directory discovery

Source batch: `2.9.0`.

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

Source batch: `2026-10-fluxcd-flux2-release-notes`.

ArtifactGenerator can produce ExternalArtifacts across namespace boundaries and supports provisioning tenant namespaces.

### ArtifactGenerator extraction and glob limits

Source batch: `2.9.4`.

Source-watcher confines tarball extraction to its destination and caps glob expansion. Narrow ArtifactGenerator copy patterns if a broad glob hits the expansion limit.

### Source-watcher manifest distribution

Source batch: `2.9.4`.

The Flux 2.9 release `install.yaml` includes source-watcher. The OCI `flux-manifests` artifact also includes it starting in 2.9.3.
