# Images, Manifests, Archives, and Registries

## Listing, searching, and annotating images

### Filter image listings by creation time
Version boundary: Added in 25.0.0

Use `until` to list images created before a timestamp.

```sh
docker image ls --filter 'until=2024-01-19T00:00:00Z'
```

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Automated-build filter in image search
Version boundary: Changed in 26.0.0

Image search results always report `is_automated` as `false`. The `is-automated=true` filter returns no matches, and `is-automated=false` has no effect.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Image size with the containerd image store
Version boundary: Changed in 29.8.0

With the containerd image store, `Size` in `GET /images/{name}/json` includes unpacked snapshot usage. This aligns the size reported by `docker image inspect` with `docker image ls`.

Source: <https://docs.docker.com/engine/release-notes/29/>

### ARM64 image variant selection
Version boundary: Changed in 29.10.0

On ARM64 Linux hosts, Docker prefers the highest image variant supported by the host CPU.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Platform validation in manifest annotation
Version boundary: Changed in 29.10.0

`docker manifest annotate` accepts valid OS and architecture pairs outside its predefined list, such as `--os linux --arch loong64`.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Pulls, pushes, and registries

### Transfer all tags with the containerd image store
Version boundary: Added in 25.0.0

The containerd image store supports pulling and pushing all tags in a repository with `docker pull -a` and `docker push -a`.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Registry authentication with the containerd image store
Version boundary: Changed in 25.0.0

The containerd image store accepts registry tokens and uses the domain in the image reference as the default registry authentication domain.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Schema 1 pulls with the containerd image store
Version boundary: Added in 25.0.0

The containerd image store can pull legacy schema 1 images.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Push a single platform from the containerd image store
Version boundary: Added in 27.0.1

Use `docker image push --platform` to select one manifest from a multi-platform image in the containerd image store. The corresponding `platform` parameter on `POST /images/{name}/push` takes a JSON-encoded OCI platform and is experimental. It may change in future API versions.

```sh
docker image push --platform linux/arm64 registry.example.com/app:latest
```

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Configuration for non-distributable artifacts
Version boundary: Deprecated in 28.0.0

`--allow-nondistributable-artifacts` and its `daemon.json` equivalent now have no effect and log a deprecation warning. The `RegistryConfig.AllowNondistributableArtifactsCIDRs` and `RegistryConfig.AllowNondistributableArtifactsHostnames` fields in `GET /info` return `null` through API v1.48 and will be omitted starting in API v1.49.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Transfer limits with the containerd image store
Version boundary: Changed in 29.7.0

With the containerd image store, pulls and pushes honor the daemon-wide concurrent download and upload limits. To keep the previous unlimited startup behavior, set both limits to zero.

```json
{
  "max-concurrent-downloads": 0,
  "max-concurrent-uploads": 0
}
```

Source: <https://docs.docker.com/engine/release-notes/29/>

### Lazy pulls with the containerd image store
Version boundary: Added in 29.9.0

The `lazy-pull` daemon feature lets `docker pull` skip downloading layer content that the snapshotter already provides. It is enabled by default for `nydus`, `overlaybd`, `soci`, and `stargz`. The presence of an unpacked layer alone no longer causes a pull to omit blobs required for image export or push.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Revoked eMudhra intermediates and registry TLS
Version boundary: Changed in 29.9.2

The Go 1.26.10 runtime rejects chains containing the eight revoked eMudhra intermediates below. Image pulls and pushes fail TLS verification if the registry's chain relies on an affected TLS intermediate, so the registry needs a replacement chain that excludes it.

- `EM DV TLS CA - G3B` and `EM DV TLS CA - G3C` for domain-validated TLS
- `EM OV TLS CA - G3B` and `EM OV TLS CA - G3C` for organization-validated TLS
- `EM EV TLS CA - G3B` and `EM EV TLS CA - G3C` for extended-validation TLS
- `EM OV CS CA - G3B` and `EM OV CS CA - G3C` for code signing

Source: <https://docs.docker.com/engine/release-notes/29/>

### Loopback registry defaults
Version boundary: Changed in 29.10.0

Docker adds the loopback defaults (`127.0.0.0/8` and `::1/128`) only when neither `insecure-registries` nor `--insecure-registry` is set, so `"insecure-registries": []` in `daemon.json` disables all default insecure registries. With either option set, pulls and pushes to local registries using HTTP or untrusted TLS may fail unless you configure trusted TLS or explicitly list the required addresses, for example `"insecure-registries": ["localhost:5000"]` in `daemon.json`.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Containerd image store and isolation

### Prefixed short image IDs with the containerd image store
Version boundary: Added in 25.0.0

When referencing an image in the containerd image store, you can now use a truncated ID with the `sha256:` prefix, such as `sha256:0123456789ab` for a matching image.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Prometheus metrics for the containerd image store
Version boundary: Added in 26.0.0

The containerd image store reports Prometheus metrics.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Containerd image isolation with user namespace remapping
Version boundary: Changed in 26.0.0

With the containerd image store and `--userns-remap` enabled, Docker isolates images in separate containerd namespaces.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Containerd image store on fresh installs
Version boundary: Changed in 29.0.0

The containerd image store is the default for fresh installations. It is temporarily unavailable when `userns-remap` is enabled.

Source: <https://docs.docker.com/engine/release-notes/#2900>

## Save, load, and commit

### OCI-compliant image save archives
Version boundary: Changed in 25.0.0

The tarball produced by `docker image save` is OCI-compliant and can be consumed by tools that read OCI image archives.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Platform selection for image load, save, and history
Version boundary: Added in 28.0.0

`docker image load`, `docker image save`, and `docker image history` accept `--platform`. The API takes a JSON-encoded OCI platform as the `platform` parameter and loads or saves the full multi-platform image when the parameter is omitted. With the containerd image store, a load returns an error if it does not load the requested platform. The Go SDK methods `ImageHistory`, `ImageLoad`, and `ImageSave` now take variadic functional options.

```sh
docker image load --platform linux/arm64 -i app.tar
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Skipping the pause during container commit
Version boundary: Deprecated in Docker CLI v29.0

Use `--no-pause` in place of `--pause=false` to commit without pausing the container. `--pause` still works with a warning in v29.0 and will be removed in v30.0.

```sh
docker commit --no-pause my-container my-image
```

Source: <https://docs.docker.com/engine/deprecated/>

### Hard links in Windows container commits
Version boundary: Changed in 29.8.1

On Windows, `docker commit` preserves hard links in the resulting image layer, storing the contents of a file with multiple names once.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Image layers and file metadata

### Layer extraction on filesystems without extended attributes
Version boundary: Changed in 25.0.0

Unpacking an image layer fails if the destination filesystem cannot store the layer’s extended attributes.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Implicit parent directories in image layers
Version boundary: Changed in 29.7.1

Image pulls accept layer directories whose parents lack explicit directory entries.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Absolute hardlink targets in image layers
Version boundary: Changed in 29.7.2

Image pulls again accept layers with absolute hardlink targets, which some image builders produce.

Source: <https://docs.docker.com/engine/release-notes/29/>

### File permissions on older Linux kernels
Version boundary: Changed in 29.7.2

Image pulls and `docker cp` can apply file permissions on older Linux kernels in cases that failed in 29.7.0, including permissions on device nodes.

Source: <https://docs.docker.com/engine/release-notes/29/>
