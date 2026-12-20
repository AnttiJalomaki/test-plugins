# Go SDK and Docker CLI Integration

## Go SDK migration

### Deprecated Go API type aliases
Version boundary: Removed in 26.0.0

The aliases removed from `api/types` after their deprecation in 25.0.0 are
`Info`, `Commit`, `PluginsInfo`, `NetworkAddressPool`, `Runtime`, `SecurityOpt`,
`KeyValue`, `DecodeSecurityOptions`, `CheckpointCreateOptions`, `CheckpointListOptions`,
`CheckpointDeleteOptions`, `Checkpoint`, `ImageDeleteResponseItem`, `ImageSummary`,
`ImageMetadata`, `ServiceUpdateResponse`, `ServiceCreateResponse`, `ResizeOptions`,
`ContainerAttachOptions`, `ContainerCommitOptions`, `ContainerRemoveOptions`,
`ContainerStartOptions`, `ContainerListOptions`, and `ContainerLogsOptions`.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Context arguments for Go SDK callbacks
Version boundary: Changed in 27.0.1

`client.RequestPrivilegeFunc`, the image search `AcceptPermissionsFunc`, and `image.ImportOptions.PrivilegeFunc` now require a `context.Context` parameter.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Deprecated Go image option aliases
Version boundary: Removed in 27.0.1

The Go SDK removes the deprecated aliases `ImageImportOptions`, `ImageCreateOptions`, `ImagePullOptions`, `ImagePushOptions`, `ImageListOptions`, and `ImageRemoveOptions`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Go SDK type moves
Version boundary: Changed in 27.0.1

Update imports for the moved types. These lists use their names before the move.

- `api/types/container` receives `BlkioStatEntry`, `BlkioStats`, `CPUStats`, `CPUUsage`, `ContainerExecInspect`, `ContainerPathStat`, `ContainerStats`, `ContainersPruneReport`, `CopyToContainerOptions`, `ExecConfig`, `ExecStartCheck`, `MemoryStats`, `NetworkStats`, `PidsStats`, `StatsJSON`, `Stats`, `StorageStats`, and `ThrottlingData`.
- `api/types/image` receives `ImagesPruneReport`, `ImageImportSource`, and `ImageLoadResponse`.
- `ExecStartOptions` moves to `api/types/backend`, `VolumesPruneReport` to `api/types/volume`, `EventsOptions` to `api/types/events`, and `ImageSearchOptions` to `api/types/registry`.
- `api/types/network` receives `EndpointResource` and `NetworkResource`. The `Network` prefix is dropped from `NetworkCreateResponse`, `NetworkConnect`, `NetworkDisconnect`, `NetworkInspectOptions`, `NetworkListOptions`, `NetworkCreateOptions`, `NetworkCreateRequest`, and `NetworksPruneReport`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Go SDK image inspect replacement
Version boundary: Deprecated in 28.0.0

Use `client.ImageInspect` in place of `client.ImageInspectWithRaw`. The `ImageInspect` and `RootFS` types move from `api/types` to `api/types/image`. The old types are deprecated and will be removed in the next release.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Go module migration
Version boundary: Deprecated in 29.0.0

Replace `github.com/docker/docker` with the supported public modules `github.com/moby/moby/client` and `github.com/moby/moby/api`. Engine release tags now use the `docker-` prefix, as in `docker-v29.0.0`.

Source: <https://docs.docker.com/engine/release-notes/#2900>

### Go image transfer responses
Version boundary: Changed in 29.0.0

The Go client's `ImagePull` and `ImagePush` return objects whose `JSONMessages` method yields an iterator over transfer messages. `ImageInspect`, `ImageHistory`, `ImageLoad`, and `ImageSave` wrap their return values in result structs.

Source: <https://docs.docker.com/engine/release-notes/#2900>

### Go client filters
Version boundary: Changed in 29.0.0

Use `client.Filters` for request filtering when migrating from `github.com/docker/docker/api/types/filters` to the v29 client.

Source: <https://docs.docker.com/engine/release-notes/#2900>

### Go network address types
Version boundary: Changed in 29.0.0

Go API types represent IP addresses as `netip.Addr` and subnets as `netip.Prefix`. MAC address fields use byte slices compatible with `net.HardwareAddr`.

Source: <https://docs.docker.com/engine/release-notes/#2900>

### Minimum Go version for the SDK
Version boundary: Changed in 29.8.0

The Go SDK now requires Go 1.26 or later.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Go client behavior

### Concurrent use of the Go client
Version boundary: Changed in 27.0.1

Multiple goroutines can safely share a `*client.Client`, including one created with `WithAPIVersionNegotiation()`, which could previously trigger a data race.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Empty names and IDs in the Go client
Version boundary: Changed in 28.0.0

The Go client returns an invalid-parameter error for an empty name or ID. This changes some inspect calls that previously returned a not-found error for empty input.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

## CLI commands and plugins

### Skipping the pause during container commit
Version boundary: Deprecated in Docker CLI v29.0

Use `--no-pause` in place of `--pause=false` to commit without pausing the container. `--pause` still works with a warning in v29.0 and will be removed in v30.0.

```sh
docker commit --no-pause my-container my-image
```

Source: <https://docs.docker.com/engine/deprecated/>

### CLI plugin hooks on command failure
Version boundary: Changed in 29.3.0

CLI plugin hooks also fire when a command fails. Plugins can use `error-hooks` to limit their hints to command failures.

Source: <https://docs.docker.com/engine/release-notes/#2930>

### Windows CLI plugin directory
Version boundary: Removed in 29.2.0

The Windows CLI drops the legacy `%PROGRAMDATA%\Docker\cli-plugins` search path. Its replacement is `%ProgramFiles%\Docker\cli-plugins`.

Source: <https://docs.docker.com/engine/release-notes/#2920>

### Shell completion for Swarm filters
Version boundary: Added in 29.7.0

Shell completion suggests `--filter` names and known values for `docker service ls`, `docker service ps`, and `docker node ps`.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Trailing separators when copying from Windows containers
Version boundary: Changed in 29.7.0

When copying from a Windows container, `docker cp` returns an error if the source path has a trailing separator and names a non-directory.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Forced removal of absent containers
Version boundary: Changed in 29.7.0

When `docker rm --force` succeeds for a nonexistent container, it suppresses the “No such container” error.

Source: <https://docs.docker.com/engine/release-notes/29/>
