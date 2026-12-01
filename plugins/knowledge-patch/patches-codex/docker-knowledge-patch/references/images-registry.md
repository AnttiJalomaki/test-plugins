# Images, Manifests, Archives, and Registries

## Registry compatibility and authentication

### Legacy registry formats and digest fallback removal (Engine 25.0.0; engine-api-and-deprecations)

The containerd image store can pull legacy schema 1 images in Engine 25.0.0.

Engine v28.2 removes Docker Image v1 and manifest v2 schema 1 support and stops retrying a failed pull by resolved digest using the tag. Publish OCI or manifest v2 schema 2 images on registries that support digest pulls.

### Registry authentication with the containerd image store (Engine 25.0.0)

The store supports registry tokens and defaults to the domain in the image reference when selecting registry authentication.

### Insecure loopback registries (2026-11-docker-release-notes)

Engine 29.10.0 defaults `127.0.0.0/8` and `::1/128` to insecure only when `insecure-registries` is omitted. When setting `insecure-registries` in `daemon.json` or passing `--insecure-registry`, explicitly list each local registry that needs HTTP or uses an untrusted TLS certificate, for example `{"insecure-registries":["localhost:5000"]}`. An empty list, `{"insecure-registries":[]}`, disables all default insecure registries.

### Registry TLS chains rejected in 29.9.2 (2026-10-docker-release-notes)

Engine 29.9.2 ships Go 1.26.10, which rejects certificate chains containing eight revoked intermediates. Each of `EM DV TLS CA`, `EM OV TLS CA`, `EM EV TLS CA`, and `EM OV CS CA` is affected with both the `- G3B` and `- G3C` suffixes. Registries using an affected TLS intermediate must serve a replacement chain for pulls and pushes to succeed.

## Containerd image store configuration and transfers

### Image namespaces with user namespace remapping (Engine 26.0.0)

The containerd image store uses separate containerd namespaces to isolate images when `--userns-remap` is enabled.

### Containerd image store and user namespace remapping (engine-release-history)

Engine 29.0 defaults to the containerd image store on fresh installs. Daemons using `userns-remap` are exempt because that release temporarily disables the containerd image store with remapping.

### All-tag transfers with the containerd image store (Engine 25.0.0)

With the containerd image store, `docker pull --all-tags` and `docker push --all-tags` transfer all tags for a repository.

### Abbreviated image IDs with the containerd image store (Engine 25.0.0)

The containerd image store accepts truncated image IDs with a `sha256:` prefix, such as `sha256:0123456789ab`. It rejects tags that resemble a digest.

### Prometheus metrics for the containerd image store (Engine 26.0.0)

The containerd image store now provides Prometheus metrics.

### Concurrent transfers with the containerd image store (Engine 29.7.0)

The containerd image store now honors daemon-wide concurrency limits on pulls and pushes. Set both limits to `0` in `daemon.json` to keep transfers unlimited.

```json
{"max-concurrent-downloads":0,"max-concurrent-uploads":0}
```

### Lazy pulls with the containerd image store (2026-10-docker-release-notes)

Engine 29.9.0 adds the `lazy-pull` daemon feature so `docker pull` can skip blobs already provided by the snapshotter. Lazy pulls default to enabled for `nydus`, `overlaybd`, `soci`, and `stargz`. Disable them in `daemon.json` to fetch the layer blobs needed for `docker save` or `docker push` even when unpacked layers already exist.

```json
{
  "features": {
    "lazy-pull": false
  }
}
```

## Platform selection, archives, and manifest annotations

### OCI image archives (Engine 25.0.0)

`docker image save` now produces an OCI-compliant tar archive that OCI-aware tools can read.

### Platform-specific image pushes (Engine 27.0.1)

With the containerd image store, `docker image push --platform` selects a single platform manifest from a multi-platform image. The experimental `platform` parameter on `POST /images/{name}/push` accepts a JSON-encoded OCI platform object.

```sh
docker image push --platform linux/amd64 registry.example.com/team/app:latest
```

### Platform selection for image archives and history (Engine 28.0.0)

`docker image history --platform linux/arm64 IMAGE` selects the history of one variant. `docker image load` and `docker image save` also accept `--platform`. The Engine API v1.48 history, load, and save operations take a JSON-encoded OCI platform object in the `platform` query parameter. With the containerd image store, a load returns an error if it cannot load the requested platform.

### Select multiple platforms for image save and load (engine-api-and-deprecations)

With API v1.52, repeat the `platform` query argument on `GET /images/{name}/get` and `POST /images/load`. Each argument is a JSON-encoded OCI platform object.

```sh
curl --unix-socket /var/run/docker.sock --get   --data-urlencode 'platform={"os":"linux","architecture":"amd64"}'   --data-urlencode 'platform={"os":"linux","architecture":"arm64"}'   --output image.tar http://localhost/v1.52/images/myimage:latest/get
```

### Multiple platforms in CLI image archives (engine-release-history)

CLI 29.0 accepts a comma-separated `--platform` list for image load and save, for example `docker image load --platform linux/amd64,linux/arm64 -i image.tar`.

### Inspect or delete selected image platforms (engine-api-and-deprecations)

Since API v1.49, `GET /images/{name}/json` accepts one JSON-encoded OCI `platform` object, mutually exclusive with `manifests`. With v1.50, `DELETE /images/{name}` accepts `platforms`, an array of JSON-encoded OCI platform objects, to scope content deletion.

### Image listings when only another platform is present (2026-11-docker-release-notes)

With the containerd image store in Engine 29.10.0, `docker image inspect` and `docker image ls` report multi-platform images even when only a variant for another platform has been pulled.

### Platform values in manifest annotations (2026-11-docker-release-notes)

CLI 29.10.0 accepts valid platform combinations outside the previous built-in list, for example `docker manifest annotate LIST MANIFEST --os linux --arch loong64`. Shell completion is available for `--os` and `--arch`.

### ARM64 image variant selection (2026-11-docker-release-notes)

On ARM64 Linux, Engine 29.10.0 prefers the highest image variant supported by the host CPU.

## Image listings and size reporting

### Timestamp filtering in image lists (Engine 25.0.0)

Use `until` to list images created before a timestamp.

```sh
docker image ls --filter 'until=2024-01-19T00:00:00Z'
```

### Automated-build image search metadata (Engine 25.0.0; Engine 26.0.0)

Engine 25.0.0 deprecates the `IsAutomated` response field and `docker search --filter is-automated=…`.

In Engine 26.0.0, image search always returns `is_automated=false`. The `is-automated=true` filter returns no matches, and `is-automated=false` has no effect on filtering.

### Image list output changes (engine-release-history)

CLI 29.0 uses a collapsed tree-style default view and sorts `--tree` output by name. Use `--all` to include untagged images and update JSON consumers or format templates that refer to the removed `VirtualSize` field.

### Image inspection size with containerd (2026-09-docker-release-notes)

In Engine 29.8.0, with the containerd image store, `Size` in `GET /images/{name}/json` includes unpacked snapshot usage. This aligns the reported size in `docker image inspect` with `docker image ls`.

## Layer extraction, archive fidelity, and Swarm fallback

### Extended attributes during image extraction (Engine 25.0.0)

Layer extraction fails if the destination filesystem cannot preserve the layer’s extended attributes. Use storage that supports the attributes on images you need to unpack.

### Local image fallback for Swarm tasks (Engine 29.7.0)

A Swarm task can start using an image already on its node if the registry pull fails.

### Image layers with implicit parent directories in 29.7.1 (Engine 29.7.0)

29.7.1 restores pulls of images whose layers omit explicit entries for parent directories.

### Image layers with absolute hardlinks in 29.7.2 (Engine 29.7.0)

29.7.2 restores pulls of images whose layers contain absolute hardlink targets.

### Archive permissions on older Linux kernels in 29.7.2 (Engine 29.7.0)

29.7.2 fixes failures when image pulls and `docker cp` apply file permissions on older Linux kernels, including failures on device nodes.

### Hard links in Windows container commits (2026-09-docker-release-notes)

Engine 29.8.1 preserves hard links when committing Windows containers, so a file with multiple names is stored once in the resulting image layer.
