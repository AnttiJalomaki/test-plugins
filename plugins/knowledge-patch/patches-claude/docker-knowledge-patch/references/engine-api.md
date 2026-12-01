# Engine API Compatibility and Deprecations

## Client compatibility and removed response fields

### Daemon minimum API and older clients (Engine/CLI 25.0.0 notes)

Engine 25.0.0 deprecates API versions below 1.24; clients targeting an API version below 1.24 should move to v1.24 or later.

Engine 29.0 raised the daemon minimum to API v1.44. Engine 29.3.0 lowers it to v1.40, restoring server-side compatibility with Docker 19.03 API clients.

### Removal of `VirtualSize` from image responses (Engine/CLI 25.0.0 notes)

Engine API v1.44 removes `VirtualSize` from both `GET /images/json` and `GET /images/{id}/json` responses.

### Deprecated and removed image configuration fields (Engine/CLI 27.0.1 notes)

Engine 27.0.1 deprecates the image-inspect `Config` fields `Hostname`, `Domainname`, `AttachStdin`, `AttachStdout`, `AttachStderr`, `Tty`, `OpenStdin`, `StdinOnce`, `Image`, `NetworkDisabled`, `MacAddress`, and `StopTimeout`; stop relying on them.

In API v1.50 and later, these container-only fields are absent even when using the same daemon that returns their zero values to older clients. API v1.45 also drops `Container` and `ContainerConfig` from image inspection, leaving `Config` as the image configuration.

### Optional fields in image and container inspection

API v1.52 omits unset image `Config.Cmd`, `Entrypoint`, `Env`, `Labels`, `OnBuild`, `User`, `Volumes`, and `WorkingDir`, and omits empty top-level `Parent`, `Comment`, `DockerVersion`, and `Author`. Container inspection also omits empty `Config.OnBuild`, so clients should treat absent fields as empty and allow for older API responses that include them.

### Missing image creation timestamps (Engine/CLI 26.0.0 notes)

When an image config lacks a creation timestamp, `GET /images/{id}/json` omits `Created` at API v1.44 and later. API v1.43 and earlier return `0001-01-01T00:00:00Z` in that case.

### Container addresses in network inspection data

API v1.52 removes the legacy top-level `NetworkSettings` address fields, including `IPAddress`, `Gateway`, and `MacAddress`, as well as `Bridge`, `HairpinMode`, and the link-local and secondary IP fields. Read per-network addresses in `NetworkSettings.Networks`.

### Container aliases and DNS names

From API v1.45, per-network `Aliases` in container inspect reflects the submitted aliases. Read `DNSNames`, introduced in v1.44, for the full list of DNS names on that network, including the container's short ID.

### Kernel memory settings removed from the API

API v1.42 ignores `KernelMemory` on container create and update, and the CLI drops `--kernel-memory` in v29.0. API v1.52 ignores `KernelMemoryTCP` on container update and removes it from container inspect and `GET /info`.

### Disk usage response migration

API v1.52 adds `ImagesUsage`, `ContainersUsage`, `VolumesUsage`, and `BuildCacheUsage` to `GET /system/df`, with `?verbose=1` for details. The legacy `LayersSize`, `Images`, `Containers`, `Volumes`, and `BuildCache` fields appear only in non-verbose v1.52 responses and disappear in v1.53.

### Daemon firewall and component information fields (Engine/CLI 28.0.0 notes)

In Engine 28.0.0, `GET /info` always reports `BridgeNfIptables` and `BridgeNfIp6tables` as `false`. Its release guidance slated API v1.49 to omit both fields, along with `Expected` from `ContainerdCommit`, `RuncCommit`, and `InitCommit`.

The API compatibility guidance identifies v1.50 as the version that omits `BridgeNfIptables` and `BridgeNfIp6tables`. `GET /info` exposes `FirewallBackend` in API v1.49.

### Non-distributable artifact configuration (Engine/CLI 28.0.0 notes)

`--allow-nondistributable-artifacts` and `allow-nondistributable-artifacts` in `daemon.json` now have no effect and produce a deprecation warning. The `AllowNondistributableArtifactsCIDRs` and `AllowNondistributableArtifactsHostnames` fields in `GET /info` are always `null` at API v1.48 and earlier for this daemon.

API v1.49 omits `RegistryConfig.AllowNondistributableArtifactsCIDRs` and `RegistryConfig.AllowNondistributableArtifactsHostnames` from `GET /info`.

### Deprecated gRPC and session endpoints

API v1.53 deprecates `POST /grpc` and `POST /session`. Integrations using these endpoints should account for their future removal.

### OpenAPI 3.2 and Engine API v1.57 (2026-11-docker-release-notes)

Engine 29.10.0 ships API v1.57 and uses OpenAPI 3.2 at `api/openapi.yaml` to generate the Swagger 2.0 compatibility spec at `api/swagger.yaml`. The final per-version Swagger 2.0 copy is `api/docs/v1.57-swagger.yaml`, so use OpenAPI 3.2 for tooling that needs specifications pinned to later API versions.

## Container creation, resources, and inspection

### Initial umask for Unix containers

API v1.56 accepts `HostConfig.Umask` on `POST /containers/create` and applies it to the entrypoint, exec processes, and health checks. Omit the field to inherit the runtime default.

### Update per-device block I/O settings on a live container

API v1.55 makes `POST /containers/{id}/update` honor `BlkioWeightDevice`, `BlkioDeviceReadBps`, `BlkioDeviceWriteBps`, `BlkioDeviceReadIOps`, and `BlkioDeviceWriteIOps`. Omit a field or send `null` to preserve its rules, or send an empty array such as `{"BlkioDeviceReadBps":[]}` to clear that resource's rules.

### Configure MAC addresses on network attachments

API v1.52 removes the container-wide `Config.MacAddress` from `POST /containers/create`, so set the address in the per-network endpoint settings. API v1.54 also applies `EndpointConfig.MacAddress` in `POST /networks/{id}/connect`, which previously ignored it.

```json
{"Container":"app","EndpointConfig":{"MacAddress":"02:42:ac:11:00:42"}}
```

### Set annotations during container creation

From API v1.43, pass `HostConfig.Annotations` to attach arbitrary key-value metadata to a container and pass it to the runtime at start.

### Container annotations in list results (Engine/CLI 27.0.1 notes)

Container list responses now include container annotations.

### Filter containers by annotation

API v1.56 adds an `annotation` filter to `GET /containers/json`. Pass a key to match any value or `key=value` for an exact match.

```sh
curl --unix-socket /var/run/docker.sock --get   --data-urlencode 'filters={"annotation":["com.example.team=ops"]}'   http://localhost/v1.56/containers/json
```

### Explicit port bindings for an ephemeral host port

API v1.52 warns on container creation when a `HostConfig.PortBindings` entry has an empty list. To preserve automatic host-port allocation when start-time backfilling is removed, pass an explicit binding, for example `{"80/tcp":[{"HostIp":"","HostPort":""}]}` as the value of `PortBindings`.

### Container stats platform field

API v1.52 adds `os_type` to `GET /containers/{id}/stats` so clients can select the right platform-specific interpretation.

### Match a locally cached platform at container creation

From API v1.41, `POST /containers/create?platform=linux/arm64` returns `404` if the requested image variant is missing locally. Without an explicit platform, the daemon can use a locally cached image for another platform and include a warning in the response.

## Image manifests, attestations, identities, and usage

### Read image attestations through the Engine API

`GET /v1.55/images/myimage:latest/attestations?statement=true` returns a JSON array of in-toto attestation entries with their verbatim statements. By default entries contain only the descriptor and predicate type, repeat `type` to select predicate type URIs, and use at most one `platform` value to select a variant instead of the daemon host's platform.

### Trusted image identity in inspection and listings

API v1.53 adds `Identity` with trusted identity and origin information to `GET /images/{name}/json`. On v1.54, `GET /images/json?identity=true` returns manifest summaries with `Identity` on individual manifests when available.

### Image descriptors and opt-in manifest summaries (Engine/CLI 28.0.0 notes)

Pass `manifests=true` to populate `Manifests` on `GET /images/json` from v1.47 or on image inspect from v1.48. In API v1.48, image inspection can return index entries such as platform variants and build attestations in `Manifests`.

With the containerd image store in Engine 28.0.0, image list and inspect return the target OCI `Descriptor`, and container list and inspect return `ImageManifestDescriptor` for the platform manifest used to create each container.

### Inspect or delete selected image platforms

Since API v1.49, `GET /images/{name}/json` accepts one JSON-encoded OCI `platform` object, mutually exclusive with `manifests`. With v1.50, `DELETE /images/{name}` accepts `platforms`, an array of JSON-encoded OCI platform objects, to scope content deletion.

### Count containers using each image

In API v1.51, `GET /images/json` populates `Containers` with the count of containers using each image, replacing the former `-1` sentinel.

### Untagged image list entries

From API v1.43, image listings use empty arrays for missing `RepoTags` and `RepoDigests`, replacing the literal `<none>:<none>` and `<none>@<none>` placeholders. In v1.44, read `Size` in place of `VirtualSize` in disk-usage image records as well.

### Selective disk usage and shared image size

From API v1.42, repeat `type` on `GET /system/df` to limit the calculation, for example `?type=image&type=build-cache`. Request `GET /images/json?shared-size=true` to populate `SharedSize` for each image.

### Build cache records with multiple parents

API v1.42 replaces each build cache record's `Parent` in `GET /system/df` with a `Parents` array of record IDs. This API version also removes the old top-level `BuilderSize` field.

### Builder cache pruning query migration and thresholds (Engine/CLI 28.0.0 notes)

Use `reserved-space` on `POST /build/prune` starting with Engine API v1.48. The legacy HTTP query key is `keep-storage`, which the API history lists for removal in v1.52. API v1.48 adds `max-used-space` and `min-free-space`.

For the Buildx CLI, `docker buildx prune --reserved-space 10gb --min-free-space 20gb` sets a cache floor and a free disk space target.

## Events, progress, and stream decoding

### Event stream formats and fields

With API v1.52, send `Accept: application/x-ndjson` for newline-delimited objects or `Accept: application/json-seq` for RFC 7464 framing. API v1.53 also accepts `application/jsonl`, and consumers using v1.52 or later should read `Action` and `Actor` since the event payload drops `status`, `id`, and `from`.

### JSON progress streams (Engine/CLI 28.0.0 notes)

Read `errorDetail` and `progressDetail` when decoding streaming JSON from operations such as pull, push, and build. The legacy `error` and `progress` fields are deprecated and may be empty or omitted in a future API version.

### Status codes in JSON streaming errors (2026-11-docker-release-notes)

Engine 29.10.0 includes HTTP status codes in JSON streaming errors so API clients can classify failures from the stream.

### Image creation events for untagged builds (Engine/CLI 27.0.1 notes)

`GET /events` emits an image `create` event for builds that produce a new image, including images built without a tag.

### Restart intent in container events (2026-11-docker-release-notes)

Engine 29.10.0 adds a `restarting` attribute to container `die` events. Event consumers can use it to identify when the daemon will restart the container.

### Decode attach and log streams by content type

API v1.42 labels multiplexed attach, exec, and log output as `application/vnd.docker.multiplexed-stream` and raw output as `application/vnd.docker.raw-stream`. For WebSocket attach, use `?stdin=1&stdout=1&stderr=1` to request all three streams explicitly, matching the behavior of older API versions that ignore these flags.

## Daemon discovery, debug endpoints, and runtime devices

### Containerd connection details (Engine/CLI 27.0.1 notes)

`GET /info` returns a `Containerd` field with the API socket location and the namespaces the daemon uses for containers and plugins.

### Node Resource Interface status

API v1.53 exposes Node Resource Interface information in `GET /info` under `NRI` when NRI is enabled.

### Discover CDI configuration and devices

API v1.44 adds `CDISpecDirs` to `GET /info`, returning an empty list when experimental mode is disabled on that release. API v1.50 adds `DiscoveredDevices`, an array of `DeviceInfo` entries currently populated by the CDI driver.

### Versioned debug endpoints

From API v1.48, the debug endpoints also accept versioned paths, such as `GET /v1.48/debug/vars` and `GET /v1.48/debug/pprof/profile`.

### Ping headers for builder selection and Swarm status

On daemons supporting API v1.42, `GET` and `HEAD /_ping` advertise the daemon's builder recommendation in `Builder-Version` (`1` for classic, `2` for BuildKit). The optional `Swarm` response header can identify an `active/worker` or `active/manager` without another request.

### Native gRPC on the API listener

Engine 29.2.0 accepts native gRPC connections directly on the daemon's API listener.

## Swarm services, jobs, networks, and volumes

### Swarm OOM score adjustment (Engine/CLI 27.0.1 notes)

`POST /services/create` and `POST /services/{id}/update` accept `OomScoreAdj` for a service's containers.

### Swap controls for Swarm services

API v1.52 takes `SwapBytes` and `MemorySwappiness` in the resource requirements for service creation and updates. Service and task responses also expose both settings.

### Swarm security profile and network fields

API v1.44 accepts `Seccomp` and `AppArmor` in `TaskTemplate.ContainerSpec.Privileges` for service creation and updates. Use `TaskTemplate.Networks` in those requests in place of the deprecated top-level `Networks` field.

### Inspect Swarm job progress

In API v1.41, `ServiceSpec.Mode` supports `ReplicatedJob` and `GlobalJob`, with `JobStatus` on the service and `JobIteration` on its tasks. Request `GET /services?status=true` to include desired, running, and completed task counts in `ServiceStatus`.

### Cluster volumes through Swarm managers

In API v1.42, create a cluster volume on a manager with `ClusterVolumeSpec` in `POST /volumes/create` and update it with `PUT /volumes/{name}`. Read its cluster-specific details under `ClusterVolume` in volume responses.

### Opt in to pruning named volumes

From API v1.42, `POST /volumes/prune` defaults to unused anonymous volumes. To also prune unused named volumes, pass `{"all":["true"]}` as the JSON-encoded `filters` query value.

### Network address allocation statistics

`GET /networks/{id}` in API v1.52 reports subnet IPAM allocation statistics in `Status`.
