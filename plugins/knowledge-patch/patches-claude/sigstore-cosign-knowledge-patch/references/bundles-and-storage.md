# Bundles and OCI storage

## Bundle and registry defaults

Source batch: `3.1.2`.

Cosign v3 defaults to the standardized protobuf bundle and stores container
signatures as OCI 1.1 referring artifacts. Workflows that need the legacy bundle
format can set `--new-bundle-format=false`.

The `attach`, `clean`, `download`, `load`, `save`, and `tree` commands gained
protobuf bundle support in v3.0.3. The `sign` command can write the new bundle
with `--bundle` and uses `--upload` to control publishing it.

## One artifact per bundle operation

Source batch: `2026-10-sigstore-cosign-release-notes`.

Pass one artifact per invocation when signing or attesting in bundle mode.
Run a separate invocation for each artifact.

## Inspecting a bundle

Source batch: `3.1.2`.

Use `cosign bundle inspect` to examine a Sigstore bundle.

## Creating a bundle from a container

Source batch: `2026-10-sigstore-cosign-release-notes`.

Cosign v3.1.4 adds `cosign bundle create-from-container` to create a Sigstore
bundle from a container image.

## Downloading attestations

Source batch: `3.1.2`.

`cosign download attestation` handles both legacy and new bundle formats.
It validates the predicate type when downloading an attestation in the new
bundle format.

## Local images and image indexes

Source batch: `3.1.2`.

Since v3.0.5, `--local-image --new-bundle-format` works with both v2 and v3
signatures.

Source batch: `2026-10-sigstore-cosign-release-notes`.

Local bundle discovery during verification supports OCI image indexes.

## OCI signature and attestation discovery

Source batch: `3.1.2`.

OCI 1.1 signature referrer manifests include `artifactType`, so registry clients
can filter them by artifact type.

Source batch: `2026-10-sigstore-cosign-release-notes`.

Cosign writes OCI referrers for attestations attached to an image index so
registry clients can discover them. OCI attestation layers carry the
`org.opencontainers.image.title` annotation.

## Saving OCI layouts and loading bundles

Source batch: `2026-10-sigstore-cosign-release-notes`.

`cosign save` preserves the manifest's `artifactType` in the saved layout's
`index.json`.

`cosign load` uploads bundle layer blobs before publishing the manifest.
This lets registries that require referenced blobs to exist accept the bundle.

## Whitespace in attached signatures

Source batch: `2026-10-sigstore-cosign-release-notes`.

Cosign trims trailing whitespace from signatures supplied to attach operations
through a file or standard input.
