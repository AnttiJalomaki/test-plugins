# Images, builds, and artifacts

## Build contexts and options

### Squashing builds with layers disabled
Version boundary: Changed in 5.2.0

`podman build --squash --layers=false .` is now a valid combination.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Base image and stage label inheritance
Version boundary: Added in 5.5.0

`podman build` inherits labels from base images and base stages by default. Use `podman build --inherit-labels=false .` to disable that inheritance.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Remote build contexts
Version boundary: Added in 5.6.0

`podman build --build-context` is available through the remote client.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Cache mounts in non-root builds
Version boundary: Changed in 5.6.2

`podman build` fixes a permissions failure in Containerfiles that use a non-root user and cache mounts.

Source: <https://github.com/containers/podman/releases/tag/v5.6.2>

### Environment-backed secrets in remote builds
Version boundary: Changed in 5.8.0

In remote builds, `podman build` now reads the variable specified by `env=VAR` in a `--secret` argument from the client environment.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Build context isolation
Version boundary: Changed in 5.8.3

This release fixes CVE-2026-44517, which could expose files outside the build context when a Dockerfile used `ADD` or `COPY` with a malicious Git repository or tar archive.

Source: <https://github.com/containers/podman/releases/tag/v5.8.3>

### Process-substitution build context
Version boundary: Changed in 6.0.0

Passing a Containerfile by process substitution uses an empty temporary build context, as in `podman build -f <(printf 'FROM scratch\n')`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Empty build ignore files
Version boundary: Changed in 6.2.0

Passing an empty file explicitly, as in `podman build --ignorefile ./empty.ignore .`, disables ignore rules for the build even when the context contains a `.dockerignore` or `.containerignore`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Remote image build temporary directory
Version boundary: Changed in 6.2.1

For remote image builds, the Podman service uses the server-configured temporary directory.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.1>

## Image pulls, pushes, and signing

### Partial pulls of chunked images
Version boundary: Changed in 5.4.0

Partial pulls of `zstd:chunked` images require the layer's DiffID in the image's OCI configuration, and the layer contents must match it.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Registry credentials and certificate settings
Version boundary: Added in 5.7.0

`podman run` and `podman create` accept `--creds` and `--cert-dir` for registry image pulls. For VM image pulls, `podman machine init --tls-verify` controls whether the registry must present a trusted TLS certificate and defaults to `true`.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Optional Sequoia-PGP image signing
Version boundary: Added in 5.7.0

Podman builds with optional Sequoia-PGP support can use `--sign-by-sq-fingerprint FINGERPRINT` to sign images with a Sequoia-PGP key.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### TLS details and image trust policy
Version boundary: Added in 6.0.0

Where supported, pass `--tls-details=./tls-details.yaml` to customize TLS settings with a file in the `containers-tls-details.yaml(5)` format. The `podman image trust` commands accept `--signature-policy`, which is mandatory for `podman image trust set`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Manifest push retries
Version boundary: Added in 6.1.0

Set `--retry` and `--retry-delay` on `podman manifest push` to retry failed pushes automatically. For example, `podman manifest push --retry=3 --retry-delay=2s app docker://quay.io/example/app:latest`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Image digest and signature validation
Version boundary: Changed in 5.8.10 and 6.2.0

Podman fixes CVE-2026-111361 in container image digest and signature validation.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.10>, <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Single-platform image pushes
Version boundary: Added in 6.2.0

Use `podman push --platform=linux/arm64 registry.example.com/team/app:latest` to push only the selected platform's manifest from a manifest list. The Compat image push endpoint supports the same selection through the `platform` query parameter.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Signing options on remote pushes
Version boundary: Changed in 6.2.0

The remote client now fails `podman push`, `podman artifact push`, and `podman manifest push` when passed `--sign-by` or `--sign-by-sigstore-private-key`. Earlier versions could complete the push unsigned.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Archive handling and image transfer

### Image imports with compression other than gzip
Version boundary: Changed in 5.4.2

`podman import` can import images using compression formats beyond gzip.

Source: <https://github.com/containers/podman/releases/tag/v5.4.2>

### Saving images to directories from a Linux remote client
Version boundary: Changed in 5.8.4

The remote Podman client on Linux can save images using either `podman save -f oci-dir` or `podman save -f docker-dir`.

Source: <https://github.com/containers/podman/releases/tag/v5.8.4>

### Image listing and transfer
Version boundary: Added in 6.0.0

`podman image list --format json` includes `Repository` and `Tag` fields for each image. `podman image scp --format` selects the archive format used for the transfer.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Image copies with @ in usernames
Version boundary: Changed in 6.1.0

`podman image scp` accepts usernames containing `@`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Tar extraction outside the destination
Version boundary: Changed in 6.1.1

Podman fixes CVE-2026-17106, which could let a crafted tar archive write outside the extraction directory.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.1>

### Host file protection during image and volume imports
Version boundary: Changed in 5.8.7 and 6.1.2

Podman fixes CVE-2025-11395 in `podman load` and `podman volume import`. Importing a crafted image or volume archive could overwrite files on the host.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.7>, <https://github.com/podman-container-tools/podman/releases/tag/v6.1.2>

### Compression for image transfers
Version boundary: Added in 6.2.0

Set `--compression-format` and `--compression-level` on `podman image scp` to control compression during the transfer.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Artifact commands and mounts

### OCI artifact preview
Version boundary: Added in 5.4.0

The early `podman artifact` preview provides `add`, `inspect`, `ls`, `pull`, `push`, and `rm` for OCI artifacts. The CLI is provisional and support is incomplete.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Accessing OCI artifact contents
Version boundary: Added in 5.5.0

`podman run`, `podman create`, and `podman pod create` accept `--mount type=artifact` to mount an OCI artifact into a container. Use `podman artifact extract` to copy some or all of an artifact's contents to disk.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Files added to OCI artifacts
Version boundary: Added in 5.5.0

Use `podman artifact add --append` to add files to an existing artifact. The `--file-type` option sets the MIME type of the file being added.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Stable OCI artifact commands and remote access
Version boundary: Changed in 5.6.0

The `podman artifact` command suite is considered stable and is available through the remote client and REST API bindings.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Artifact mount filenames
Version boundary: Changed in 5.6.0

For `podman create`, `podman run`, and `podman pod create`, an artifact mount accepts `name=` to set the filename inside the container, for example `--mount type=artifact,source=localhost/settings,destination=/mnt,name=config.json` when `/mnt` already exists as a directory in the image. If an artifact contains a single blob and the destination path does not exist in the image, Podman mounts the blob as a file at that path.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Artifact timestamps and scriptable output
Version boundary: Added in 5.7.0

Podman sets the `org.opencontainers.image.created` annotation by default on new artifacts, and `podman artifact list` shows their creation time. Use `podman artifact list --format '{{.VirtualSize}} {{.CreatedAt}}'` to get sizes in integer bytes and creation times as RFC3339 timestamps.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>
