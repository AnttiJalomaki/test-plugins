# Images, builds, and artifacts

Source-batch labels attribute the guidance below; explicit patch versions in the text retain their specific scope.

## Artifact availability and remote operations

### Artifact CLI availability and remote client support

*Source batch: 5.4.0.*

The preview `podman artifact` CLI provides `add`, `inspect`, `ls`, `pull`, `push`, and `rm`, with syntax still subject to change. In 5.4.1, `podman artifact pull` honors `--retry-delay`.

*Source batch: 5.6.0.*

Remote clients can now use the `podman artifact` commands, `podman volume import`, `podman volume export`, and `podman build --build-context`. The artifact CLI is stable and has REST bindings.

## Artifact creation, inspection, and removal

### Appending files to OCI artifacts

*Source batch: 5.5.0.*

Run `podman artifact add --append --file-type application/json localhost/config:v1 settings.json` to add a file to an existing artifact with an explicit MIME type.

### Replacing OCI artifacts

*Source batch: 5.7.0.*

Run `podman artifact add --replace localhost/config:v1 settings.json` to replace an existing artifact with the same name. Artifact creation can also override the `org.opencontainers.image.title` annotation.

### Removing OCI artifacts

*Source batch: 5.7.0.*

Run `podman artifact rm --ignore artifact1 artifact2` to remove multiple artifacts and tolerate missing names. Remote clients can also use `podman artifact rm --all`.

### Scriptable artifact metadata

*Source batch: 5.7.0.*

New artifacts store their creation time in `org.opencontainers.image.created`. Use `podman artifact list --format '{{.VirtualSize}} {{.CreatedAt}}'` to get size in integer bytes and creation time as an RFC3339 timestamp.

### Artifact inspection

*Source batch: 5.7.0.*

`podman artifact inspect --format FORMAT ARTIFACT` accepts a template for selecting output. The top-level `podman inspect` command now accepts artifacts too.

### Artifact listing for scripts

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

`podman artifact ls --quiet` emits artifact digests, and `podman artifact ls --format=json` emits JSON.

### Registry credentials for OCI artifacts

*Source batch: 5.8.0.*

Both `podman artifact pull` and `podman artifact push` now honor credentials supplied with `--authfile`.

## Artifact mounts

### OCI artifact mounts

*Source batch: 5.5.0.*

Use `--mount type=artifact` with `podman run`, `podman create`, or `podman pod create`. For example, `podman run --mount type=artifact,source=localhost/config:v1,target=/config IMAGE` exposes the artifact at `/config`.

### Artifact mount paths

*Source batch: 5.6.0.*

Use `name=settings.json` in `--mount type=artifact` to set the mounted filename. When the artifact has one blob and the target path is absent from the image, Podman mounts the blob as a file at that path. For example, `podman run --mount type=artifact,source=localhost/config:v1,target=/config.json IMAGE` can mount the blob directly at `/config.json`.

## Image builds, contexts, and cache

### Squashed builds with layers disabled

*Source batch: 5.2.0.*

`podman build --squash --layers=false -t localhost/app .` is now a valid combination.

### Pivot root during image builds

*Source batch: 5.4.0.*

`podman build` honors `no_pivot_root` in `containers.conf`.

### Base image label inheritance

*Source batch: 5.5.0.*

Use `podman build --inherit-labels=false .` to disable label inheritance from the base image or base stages. The default is `true`.

### Build cache mounts in 5.6.2

*Source batch: 5.6.0.*

Podman 5.6.2 fixes build permission errors when a Containerfile uses cache mounts with a non-root user.

### Build SBOM options

*Source batch: 5.7.0.*

`podman build` now honors SBOM options that earlier versions ignored.

### Environment-backed remote build secrets

*Source batch: 5.8.0.*

With `podman --remote build --secret id=api-key,env=API_KEY .`, set `API_KEY` in the client environment. The remote build now reads that value from the client.

### Process-substitution build context

*Source batch: 6.0.0.*

When the Containerfile comes from process substitution and no context is supplied, `podman build` uses an empty temporary context. For example, `podman build -f <(printf 'FROM scratch\n')` reads only the supplied Containerfile. Pass an explicit context if `COPY` needs local files.

### Empty build ignore files

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

An explicitly empty file passed to `podman build --ignorefile` disables ignore rules for that build, even if the context contains `.containerignore` or `.dockerignore`.

### Build context security in 5.8.3

*Source batch: 5.8.0.*

Podman 5.8.3 fixes CVE-2026-44517, which could expose files outside the build context when a build used an untrusted Git repository or tar archive.

### Pruning the build cache

*Source batch: 5.3.0.*

Add `--build-cache` to `podman image prune` or `podman buildx prune` to clear the build cache as part of pruning.

## Image pulls, pushes, signing, and trust

### Image pull policy

*Source batch: 5.6.0.*

Use `podman pull --policy=newer IMAGE` to pull only if the remote image is newer or there is no local copy.

### Partial pulls of chunked images

*Source batch: 5.4.0.*

Partial pulls of `zstd:chunked` images require the corresponding root filesystem layer DiffID in the OCI image config. The layer contents must match that DiffID.

### Registry authentication on container creation

*Source batch: 5.7.0.*

`podman run` and `podman create` now accept `--creds` and `--cert-dir` for registry authentication and certificates when pulling an image. For example, use `podman create --creds alice --cert-dir ./registry-certs registry.example.com/app:1`.

### Sequoia-PGP image signing

*Source batch: 5.7.0.*

On builds with Sequoia-PGP support, pass `--sign-by-sq-fingerprint FINGERPRINT` to sign an image with a Sequoia-PGP key.

### TLS profiles and image trust

*Source batch: 6.0.0.*

Commands that expose `--tls-details` accept a TLS settings file in the format documented by `containers-tls-details.yaml(5)`. The `podman image trust` commands accept `--signature-policy`, and `podman image trust set` requires it.

### Remote push signing

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Remote image, artifact, and manifest pushes now fail when given `--sign-by` or `--sign-by-sigstore-private-key`, preventing an unsigned push when signing was requested.

### Manifest push retries

*Source batch: 5.8.6-6.1.0.*

Set `--retry` and `--retry-delay` on `podman manifest push` to retry failed pushes. For example, run `podman manifest push --retry=3 --retry-delay=5s localhost/app:1 docker://registry.example.com/app:1`.

### Single-platform image pushes

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

To publish just one manifest from a multi-platform image, use `podman push --platform linux/arm64 localhost/app:1 docker://registry.example.com/app:1`. The Docker-compatible Image Push endpoint accepts the same selection through the `platform` query parameter.

## Image listings, imports, and transfers

### Repository sort order

*Source batch: 5.3.0.*

`podman images --sort=repository` uses the image tag to order entries with the same repository.

### Image listing and transfer

*Source batch: 6.0.0.*

In `podman image list --format json`, read `Repository` and `Tag` from each image entry. Use `podman image scp --format` to select the archive format for a transfer.

### Image transfers with usernames containing @

*Source batch: 5.8.6-6.1.0.*

`podman image scp` accepts remote usernames containing an `@` character.

### Compression during image transfers

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Use `podman image scp --compression-format FORMAT --compression-level LEVEL` with the source and destination to choose transfer compression.

### Remote directory image exports in 5.8.4

*Source batch: 5.8.0.*

The remote client on Linux can again save images with `podman save -f oci-dir` or `podman save -f docker-dir`.

### Compressed imports beyond gzip

*Source batch: 5.4.0.*

In 5.4.2, `podman import` again accepts archives compressed with supported algorithms beyond gzip.
