---
name: docker-knowledge-patch
description: Use when upgrading or checking version-specific behavior in Docker Engine, Compose, Buildx, BuildKit, the Dockerfile frontend, the Engine API, or the Go SDK.
---

# Docker knowledge patch

## Reference index

- [BuildKit and Dockerfile Frontend](references/buildkit-dockerfile.md)
- [Buildx, Bake, Imagetools, and Builders](references/buildx.md)
- [Docker Compose 5](references/compose.md)
- [Engine API Compatibility and Deprecations](references/engine-api.md)
- [Go SDK and Docker CLI Integration](references/go-sdk-cli.md)
- [Images, Manifests, Archives, and Registries](references/images-registry.md)
- [Networking, DNS, IPAM, and Firewalls](references/networking.md)
- [Engine Runtime, Daemon, and Platform](references/runtime.md)

## Breaking changes and deprecations

### Minimum daemon API version
Version boundary: Changed in 29.3.0

The daemon lowers its minimum API version to v1.40 (Docker 19.03), after raising it to v1.44 in 29.0.0.

Source: <https://docs.docker.com/engine/release-notes/#2930>

### Containerd image store on fresh installs
Version boundary: Changed in 29.0.0

The containerd image store is the default for fresh installations. It is temporarily unavailable when `userns-remap` is enabled.

Source: <https://docs.docker.com/engine/release-notes/#2900>

### Container open-file limits
Version boundary: Changed in 29.0.0

With the bundled containerd v2.1.5, containers use systemd's default `LimitNOFILE`, lowering `ulimit -n` from 1048576 to 1024. Use `docker run --ulimit` for individual containers or set `default-ulimits` in `/etc/docker/daemon.json`.

```json
{
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Soft": 1048576, "Hard": 1048576 }
  }
}
```

Source: <https://docs.docker.com/engine/release-notes/#2900>

### cgroup v1 support window
Version boundary: Deprecated in Docker Engine v29.0

At least one maintained Engine branch will support cgroup v1 until May 2029, though the latest release at that point may have dropped it. Check the `Cgroup Version` reported by `docker info`.

Source: <https://docs.docker.com/engine/deprecated/>

### Nonrecursive bind mount option
Version boundary: Removed in Docker Engine v29.0

`--mount` now rejects `bind-nonrecursive`. Use `bind-recursive=disabled` to exclude submounts.

```sh
docker run --mount type=bind,src=/srv/app,dst=/app,bind-recursive=disabled alpine
```

Source: <https://docs.docker.com/engine/deprecated/>

### Internal builder removal
Version boundary: Removed in 5.0.0

Compose removes its internal BuildKit builder and delegates builds to Docker Bake.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Builder alias commands are deprecated
Version boundary: Deprecated in 0.30.0

The `docker buildx install` and `docker buildx uninstall` commands are deprecated. Invoke `docker buildx` directly.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Go module migration
Version boundary: Deprecated in 29.0.0

Replace `github.com/docker/docker` with the supported public modules `github.com/moby/moby/client` and `github.com/moby/moby/api`. Engine release tags now use the `docker-` prefix, as in `docker-v29.0.0`.

Source: <https://docs.docker.com/engine/release-notes/#2900>

## Common workflows

### Multiple networks and per-network addresses on container creation
Version boundary: Added in 25.0.0

Repeat `--network` on `docker run` or `docker container create` to attach multiple networks at creation. The long form takes `mac-address` and `link-local-ip` for an individual attachment. With `frontend` and `backend` already created, run the following command.

```sh
docker run --network frontend --network name=backend,mac-address=02:42:ac:11:00:02,link-local-ip=169.254.10.20 alpine
```

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Default gateway priority for network attachments
Version boundary: Added in 28.0.0

The network with the highest `gw-priority` supplies the default gateway. Ties go to the network whose name sorts first lexicographically. With `docker run` or `docker container create`, use the long form of `--network`. With `docker network connect`, use `--gw-priority`. The Engine API exposes this setting per endpoint as `GwPriority`.

```sh
docker run --rm --network name=egress,gw-priority=1 --network appnet alpine ip route
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Mount an image or an image subdirectory
Version boundary: Added in 28.0.0

Use `--mount type=image` to mount the filesystem of another image in a container. The optional `image-subpath` selects a path within that image. The Engine API also accepts a mount of type `image` in `POST /containers/create`.

```sh
docker pull alpine
docker run --rm --mount type=image,source=alpine,target=/image-etc,image-subpath=etc alpine cat /image-etc/alpine-release
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Image mounts no longer experimental
Version boundary: Changed in 29.7.0

The `image` mount type is no longer experimental.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Create missing bind-mount source directories
Version boundary: Added in 29.3.0

Add `bind-create-src` to a bind mount specified with `--mount` to create the source directory if it is missing.

```sh
docker run --rm --mount type=bind,src=/srv/app-data,dst=/data,bind-create-src alpine ls /data
```

Source: <https://docs.docker.com/engine/release-notes/#2930>

### Platform selection for image load, save, and history
Version boundary: Added in 28.0.0

`docker image load`, `docker image save`, and `docker image history` accept `--platform`. The API takes a JSON-encoded OCI platform as the `platform` parameter and loads or saves the full multi-platform image when the parameter is omitted. With the containerd image store, a load returns an error if it does not load the requested platform. The Go SDK methods `ImageHistory`, `ImageLoad`, and `ImageSave` now take variadic functional options.

```sh
docker image load --platform linux/arm64 -i app.tar
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Wait for services during start
Version boundary: Added in 5.0.0

Use `docker compose start --wait` to wait for services to start before the command returns.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Bake variables on the command line
Version boundary: Added in 0.31.0

Use `docker buildx bake --var` to set a Bake variable directly. This example sets `TAG` when the Bake file declares that variable.

```sh
docker buildx bake --var TAG=1.2.3
```

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>
