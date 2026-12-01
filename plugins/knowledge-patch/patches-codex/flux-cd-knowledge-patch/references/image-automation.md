# Image automation

## API, storage, and push compatibility

### Stable image automation APIs

Source batch: `2.7.0`.

Use `image.toolkit.fluxcd.io/v1` for `ImageRepository`, `ImagePolicy`, and `ImageUpdateAutomation`. Replace removed image-reflector `autologin` flags with `ImageRepository.spec.provider` and migrate commit templates that use `.Updated` or `.Changed.ImageResult` to `.Changed.FileChanges` for per-file changes, `.Changed.Objects` for per-object changes, or `.Changed.Changes` for a flat list.

### ImageRepository tag storage

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Flux 2.10 defaults to the Flux artifact storage backend for the `ImageRepository` tag database. Switching backends wipes the local tag database and triggers a rescan of every ImageRepository on its first reconciliation. Set `--feature-gates=FluxStorage=false` on image-reflector-controller to keep BadgerDB.

### Image automation push refspecs

Source batch: `2.9.4`.

ImageUpdateAutomation rejects force updates and deletions in `spec.git.push.refspec`. Remove the leading `+` from refspecs that request a force update and remove deletion refspecs such as `:refs/heads/old`.

## Policy evaluation and generated updates

### Image automation digest pinning

Source batch: `2.6.0`.

Set `spec.digestReflectionPolicy: Always` on an ImagePolicy to track changes to the selected tag's digest. ImageUpdateAutomation can write a combined `<registry>/<name>:<tag>@<digest>` reference or update a separate digest field using the `:digest` marker.

```yaml
spec:
  values:
    image:
      digest: "sha256:ec01190000000000000000000000000000000000000000000000000000000000" # {"$imagepolicy": "flux-system:my-app:digest"}
```

### Pausing and reconciling image policies

Source batch: `2.7.0`.

Set `ImagePolicy.spec.suspend: true` to pause policy evaluation. The CLI adds `flux reconcile image policy`, `flux suspend image policy`, and `flux resume image policy`.

### Image update batching and push retries

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Set `ImageUpdateAutomation.spec.policyChangeDelay` to batch image policy changes into one update. The CLI exposes the same setting as `--policy-change-delay=1m` on `flux create image update`, and the controller retries rejected Git pushes.

```yaml
spec:
  policyChangeDelay: 1m
```

### Image update commit summaries

Source batch: `2026-10-fluxcd-flux2-release-notes`.

Use `{{ .Changed.Summary }}` in `ImageUpdateAutomation.spec.git.commit.messageTemplate` to summarize the changes in the generated commit message.

## Checkout and push branches

### Sparse checkout for image automation

Source batch: `2.7.0`.

Set `--feature-gates=GitSparseCheckout=true` on image-automation-controller to enable sparse checkout for image updates.

### Relative symlink targets on image automation push branches

Source batch: `2026-11-fluxcd-flux2-release-notes`.

Image-automation-controller can check out its push branch even when that branch deletes the target of a relative symlink.
