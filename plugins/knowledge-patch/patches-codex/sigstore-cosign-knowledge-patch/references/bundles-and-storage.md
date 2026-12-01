# Bundles and OCI storage

## Bundle and registry defaults

Cosign v3 defaults to the standardized protobuf bundle and stores container
signatures as OCI 1.1 referring artifacts. Workflows that need the legacy
bundle format can set `--new-bundle-format=false`. (Batch `3.1.2`.)

## Protobuf bundle command support

The `attach`, `clean`, `download`, `load`, `save`, and `tree` commands gained
protobuf bundle support in v3.0.3. The `sign` command can write the new bundle
with `--bundle` and uses `--upload` to control publishing it. (Batch `3.1.2`.)

## Bundle inspection and creation

Use `cosign bundle inspect` to examine a Sigstore bundle. (Batch `3.1.2`.)

Cosign v3.1.4 adds `cosign bundle create-from-container` to create a Sigstore
bundle from a container image.
(Batch `2026-10-sigstore-cosign-release-notes`.)

## Attestation downloads

`cosign download attestation` handles both legacy and new bundle formats.
It validates the predicate type when downloading an attestation in the new
bundle format. (Batch `3.1.2`.)

## Local images and bundle discovery

Since v3.0.5, `--local-image --new-bundle-format` works with both v2 and v3
signatures. (Batch `3.1.2`.)

Local bundle discovery during verification supports OCI image indexes.
(Batch `2026-10-sigstore-cosign-release-notes`.)

## OCI referrer discovery

OCI 1.1 signature referrer manifests include `artifactType`, so registry
clients can filter them by artifact type. (Batch `3.1.2`.)

Cosign writes OCI referrers for attestations attached to an image index so
registry clients can discover them.
(Batch `2026-10-sigstore-cosign-release-notes`.)

## Saving OCI layouts and loading bundles

`cosign save` preserves the manifest's `artifactType` in the saved layout's
`index.json`.
(Batch `2026-10-sigstore-cosign-release-notes`.)

`cosign load` uploads bundle layer blobs before publishing the manifest.
This lets registries that require referenced blobs to exist accept the
bundle. (Batch `2026-10-sigstore-cosign-release-notes`.)

## Attached signatures and attestation layers

Cosign trims trailing whitespace from signatures supplied to attach
operations through a file or standard input.
(Batch `2026-10-sigstore-cosign-release-notes`.)

OCI attestation layers carry the `org.opencontainers.image.title`
annotation. (Batch `2026-10-sigstore-cosign-release-notes`.)
