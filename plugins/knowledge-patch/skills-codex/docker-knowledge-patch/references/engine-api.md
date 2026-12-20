# Engine API Compatibility and Deprecations

## API versioning, transport, and errors

### Minimum daemon API version
Version boundary: Changed in 29.3.0

The daemon lowers its minimum API version to v1.40 (Docker 19.03), after raising it to v1.44 in 29.0.0.

Source: <https://docs.docker.com/engine/release-notes/#2930>

### Daemon CORS header setting
Version boundary: Deprecated in 27.0.1

The daemon flag `--api-cors-header` and the `api-cors-header` setting in `daemon.json` will be removed in the next major release.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Daemon CORS header setting
Version boundary: Removed in 28.0.0

The daemon removes `--api-cors-header` and the `api-cors-header` field in `daemon.json`.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Legacy gRPC and session endpoints
Version boundary: Deprecated in Engine API v1.53

`POST /grpc` and `POST /session` are deprecated and will be removed in a future API version.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Native gRPC on the API socket
Version boundary: Added in 29.2.0

The daemon accepts native gRPC connections on its listening socket.

Source: <https://docs.docker.com/engine/release-notes/#2920>

### OpenAPI 3.2 for the Engine API
Version boundary: Changed in 29.10.0

Engine API v1.57 uses OpenAPI 3.2 as the source format in `api/openapi.yaml` and still publishes a generated Swagger 2.0 spec in `api/swagger.yaml` for existing tooling. The transition copy at `api/docs/v1.57-swagger.yaml` is pinned to v1.57, and tooling that uses per-version Swagger 2.0 files should switch to the OpenAPI 3.2 specifications because future API versions won't get per-version Swagger copies.

Source: <https://docs.docker.com/engine/release-notes/29/>

### HTTP status codes in JSON streaming errors
Version boundary: Changed in 29.10.0

JSON streaming errors include HTTP status codes so Engine API clients can classify failures reported within a stream.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Image inspection and transfer

### VirtualSize in image API responses
Version boundary: Removed in 25.0.0

The Engine API removes `VirtualSize` from the responses to `GET /images/json` and `GET /images/{id}/json`.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Missing creation timestamps in image inspect
Version boundary: Changed in 26.0.0

When the image config lacks `Created`, `GET /images/{id}/json` omits the field. For API v1.43 and earlier, the response fills it with `0001-01-01T00:00:00Z`.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Non-standard fields in image inspect
Version boundary: Deprecated in 27.0.1

The image inspect response's `Config` deprecates `Hostname`, `Domainname`, `AttachStdin`, `AttachStdout`, `AttachStderr`, `Tty`, `OpenStdin`, `StdinOnce`, `Image`, `NetworkDisabled`, `MacAddress`, and `StopTimeout`. These fields are outside the image configuration and will be removed in future API versions.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Image manifests and descriptors in the Engine API
Version boundary: Added in 28.0.0

`GET /images/{name}/json` exposes image-index entries such as platform manifests and build attestations in `Manifests`. With a multi-platform image store, image list and inspect populate `Descriptor` for the image target, and container list and inspect populate `ImageManifestDescriptor` for the platform manifest used to create the container.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Image size with the containerd image store
Version boundary: Changed in 29.8.0

With the containerd image store, `Size` in `GET /images/{name}/json` includes unpacked snapshot usage. This aligns the size reported by `docker image inspect` with `docker image ls`.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Image inspection by platform
Version boundary: Added in Engine API v1.49

`GET /images/{name}/json` accepts a JSON-encoded OCI platform as the `platform` query parameter. `platform` and `manifests` are mutually exclusive.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Multiple platforms in image save and load requests
Version boundary: Added in Engine API v1.52

Repeat the `platform` query parameter on `GET /images/{name}/get` or `POST /images/load` to select multiple variants in the same request. Each value is a JSON-encoded OCI platform object.

```http
GET /v1.52/images/app/get?platform=%7B%22os%22%3A%22linux%22%2C%22architecture%22%3A%22amd64%22%7D&platform=%7B%22os%22%3A%22linux%22%2C%22architecture%22%3A%22arm64%22%7D HTTP/1.1
Host: localhost
```

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Empty fields in image inspection
Version boundary: Changed in Engine API v1.52

`GET /images/{name}/json` omits unset `Config.Cmd`, `Entrypoint`, `Env`, `Labels`, `OnBuild`, `User`, `Volumes`, and `WorkingDir`. It also omits empty top-level `Parent`, `Comment`, `DockerVersion`, and `Author` fields.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Image identity in inspect and list responses
Version boundary: Added in Engine API v1.53

`GET /images/{name}/json` includes an `Identity` field with trusted identity and origin information. Starting in v1.54, the `identity` query parameter on `GET /images/json` includes manifest summaries that may contain a per-manifest `Identity` field.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Image attestation API
Version boundary: Added in Engine API v1.55

Use `GET /images/{name}/attestations` to list an image's in-toto attestation statements. Repeat `type` to filter by predicate type URI, supply at most one `platform` to override the daemon host platform, and set `statement=true` to include the verbatim statement body alongside its descriptor and predicate type.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

## Container mounts and resource fields

### Read-only mount defaults for older API clients
Version boundary: Changed in 26.0.0

For API versions below v1.44, read-only mounts default to non-recursive mode, which applies the read-only setting only to the top-level mount.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### OOM score adjustment for Swarm services
Version boundary: Added in 27.0.1

The Engine API accepts `OomScoreAdj` in `POST /services/create` and `POST /services/{id}/update`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Tmpfs mount options in the Engine API
Version boundary: Added in 27.0.1

`POST /containers/create` and `POST /services/create` accept an `Options` field in `TmpfsOptions`. For container creation, this is `HostConfig.Mounts[].TmpfsOptions.Options`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Writable cgroups on container creation
Version boundary: Added in 28.0.0

To mount a container's cgroups writable, pass `writable-cgroups=true` in `HostConfig.SecurityOpt` in the body of `POST /containers/create`.

```json
{
  "Image": "alpine",
  "HostConfig": {
    "SecurityOpt": ["writable-cgroups=true"]
  }
}
```

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### TCP kernel-memory limit field
Version boundary: Removed in Engine API v1.52

`KernelMemoryTCP` is omitted from container inspect and `GET /info`, and container updates ignore it. Older API versions still accept it on update, but it may have no effect depending on the kernel and OCI runtime.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Swap and swappiness in Swarm service resources
Version boundary: Added in Engine API v1.52

Swarm service creation and updates accept `SwapBytes` and `MemorySwappiness` in resource requirements. The service and task list and inspect responses also return these fields.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Per-device I/O limits on container update
Version boundary: Changed in Engine API v1.55

`POST /containers/{id}/update` applies `BlkioWeightDevice`, `BlkioDeviceReadBps`, `BlkioDeviceWriteBps`, `BlkioDeviceReadIOps`, and `BlkioDeviceWriteIOps`. Omit a field or pass `null` to preserve its rules, or pass `[]` to clear the rules for that resource type.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

## Network request and response fields

### Bridge netfilter status fields
Version boundary: Deprecated in 28.0.0

The `BridgeNfIptables` and `BridgeNfIp6tables` fields of `GET /info` always report `false` and will be omitted in API v1.49.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Duplicate network names
Version boundary: Changed in Engine API v1.44

`POST /networks/create` always rejects duplicate names, so `CheckDuplicate` is deprecated. The behavior applies to every requested API version on a daemon that supports v1.44.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Container short IDs in network aliases
Version boundary: Removed in Engine API v1.45

Container inspect's per-network `Aliases` contains only the aliases supplied at creation. Use `DNSNames` when you need the short container ID or the other names the container takes on that network.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Container-wide MAC address on creation
Version boundary: Removed in Engine API v1.52

`POST /containers/create` no longer sets a container-wide address from `Config.MacAddress`, so set the address in the per-network endpoint settings. `POST /networks/{id}/connect` applies `EndpointSettings.MacAddress` starting in v1.54, after ignoring the field introduced in v1.44.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Empty port-binding lists
Version boundary: Deprecated in Engine API v1.52

`POST /containers/create` warns when a `PortBindings` list is empty because filling it at container start with a binding whose `HostIP` and `HostPort` are empty is deprecated. A future API version will drop empty lists altogether.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Top-level fields in container network inspection
Version boundary: Removed in Engine API v1.52

`GET /containers/{id}/json` drops the deprecated top-level `NetworkSettings` fields, including `Bridge`, `IPAddress`, `Gateway`, and `MacAddress`. Read per-network addresses and gateways from `NetworkSettings.Networks`.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

## Events, listings, and resource usage

### Image creation events for untagged builds
Version boundary: Changed in 27.0.1

`GET /events` emits an image `create` event when an image is built, including when the build leaves the image untagged.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Filter containers by annotation
Version boundary: Added in 29.8.0

Use the `annotation` filter with `docker ps` or the Engine API's `GET /containers/json` to select containers by their annotations.

```sh
docker ps --filter 'annotation=com.example.role=worker'
```

Source: <https://docs.docker.com/engine/release-notes/29/>

### Container listings with unavailable sizes
Version boundary: Changed in 29.9.1

`docker ps -s` and Engine API container listings requested with sizes can return the list even when the size of one container cannot be computed.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Event stream media types
Version boundary: Added in Engine API v1.52

`GET /events` negotiates `application/x-ndjson` or `application/json-seq` through the `Accept` header. API v1.53 adds `application/jsonl`.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Legacy fields in the event stream
Version boundary: Removed in Engine API v1.52

`GET /events` stops emitting the legacy `status`, `id`, and `from` fields, which clients could still receive after their original removal in v1.22.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Restart information in container exit events
Version boundary: Added in 29.10.0

The `restarting` attribute on container `die` events indicates whether the container is going to restart.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Restart attribute presence and value
Version boundary: Added in Engine API v1.57

For container `die` events, `restarting`, when present, is the string `"true"` and covers both policy-driven and manual restarts. The Engine omits it when no restart is planned, including during daemon shutdown. An announced restart can still be canceled or fail.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Disk usage response and verbose mode
Version boundary: Changed in Engine API v1.52

`GET /system/df` returns `ImagesUsage`, `ContainersUsage`, `VolumesUsage`, and `BuildCacheUsage` summaries, with `?verbose=1` for details. API v1.52 also returns the legacy `LayersSize`, `Images`, `Containers`, `Volumes`, and `BuildCache` fields and leaves them unpopulated when `verbose` is used, while v1.53 omits them.

Source: <https://docs.docker.com/reference/api/engine/version-history/>

### Containerd configuration in daemon info
Version boundary: Added in 27.0.1

`GET /info` returns a `Containerd` field with the containerd API socket location and the namespaces the daemon uses for containers and plugins.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Build-prune space parameters
Version boundary: Changed in 28.0.0

`POST /build/prune` renames the `keep-bytes` query parameter to `reserved-space` and adds `max-used-space` and `min-free-space`.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>
