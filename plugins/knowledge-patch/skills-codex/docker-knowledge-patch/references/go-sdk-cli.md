# Go SDK and Docker CLI Integration

## Public modules, release tags, and language requirements

### Engine release tags and supported Go modules (engine-release-history)

Starting with Engine 29.0, release tags use the `docker-` prefix, as in `docker-v29.0.0`. Use the public `github.com/moby/moby/client` and `github.com/moby/moby/api` modules for integrations. The old `github.com/docker/docker` module is deprecated.

### Go SDK minimum version (2026-09-docker-release-notes)

The minimum supported Go version for the 29.8.0 SDK is 1.26.

## Go API types and package migrations

### Removed Engine Go type aliases (Engine 26.0.0)

The temporary aliases in `api/types` are removed, including `types.Info`, `types.ImageSummary`, `types.ContainerListOptions`, `types.ContainerLogsOptions`, and the checkpoint and Swarm response aliases. Use the types from their defining packages.

### Removed Go image option aliases (Engine 27.0.1)

Replace `ImageImportOptions`, `ImageCreateOptions`, `ImagePullOptions`, `ImagePushOptions`, `ImageListOptions`, and `ImageRemoveOptions` with `ImportOptions`, `CreateOptions`, `PullOptions`, `PushOptions`, `ListOptions`, and `RemoveOptions` from `api/types/image`.

### API `Ulimit` type alias (Engine 27.0.1)

Use the new API `Ulimit` alias for ulimits passed through API types. It currently aliases `units.Ulimit`.

### Relocated Go SDK types (Engine 27.0.1)

Update Go imports and references to use the destination packages.

- `api/types/container` receives the types previously named `BlkioStatEntry`, `BlkioStats`, `CPUStats`, `CPUUsage`, `ContainerExecInspect`, `ContainerPathStat`, `ContainerStats`, `ContainersPruneReport`, `CopyToContainerOptions`, `ExecConfig`, `ExecStartCheck`, `MemoryStats`, `NetworkStats`, `PidsStats`, `StatsJSON`, `Stats`, `StorageStats`, and `ThrottlingData`.
- `api/types/image` receives `ImagesPruneReport`, `ImageImportSource`, and `ImageLoadResponse`.
- `api/types/backend` receives `ExecStartOptions`, `api/types/volume` receives `VolumesPruneReport`, `api/types/events` receives `EventsOptions`, and `api/types/registry` receives `ImageSearchOptions`.
- `api/types/network` receives the network create, connect, disconnect, inspect, list, and prune types, along with `EndpointResource` and `NetworkResource`. Update prefixed names on migration, for example `NetworkCreateOptions` becomes `network.CreateOptions`.

### Go runconfig migrations (Engine 27.0.1)

`ContainerConfigWrapper` moves to `api/types/container` and `DefaultDaemonNetworkMode` moves to `daemon/network`. `SetDefaultNetModeIfBlank`, `IsPreDefinedNetwork`, and `opts.ConvertKVStringsToMap` are deprecated.

### Deprecated Go package utilities (Engine 27.0.1)

`pkg/dmesg`, `pkg/archive.NewTempArchive`, `pkg/archive.TempArchive`, `pkg/archive.CanonicalTarNameForPath`, `pkg/stringid.ValidateID`, and `pkg/stringid.IsShortID` are deprecated.

### Go response types (Engine 28.0.0)

Use `container.CommitResponse` and `container.ExecCreateResponse` in place of `IDResponse`, and `container.UpdateResponse` and `container.TopResponse` in place of `ContainerUpdateOKBody` and `ContainerTopOKBody`. The `Stats` and `StatsResponse` types in `api/types/container` have been merged.

### Go API type migrations (Engine 28.0.0)

Use `api/types/storage` for `GraphDriverData`, `api/types/registry` for `RequestPrivilegeFunc`, and `api/types/image` for `ImageInspect` and `RootFS`. Container inspection, health, mount, port and network settings types move from `api/types` to `api/types/container`. Older aliases for network, exec, prune, image search and image import or load types are removed, as is `ContainerJSONBase.Node`.

### Go package migrations (Engine 28.0.0)

The image specification moves to the `github.com/moby/docker-image-spec` module and `pkg/reexec` moves to `github.com/moby/sys/reexec`. Use `pkg/atomicwriter` for the deprecated atomic file helpers in `pkg/ioutils` and `os.MkdirAll` for `pkg/system.MkdirAll`.

## Go client calls, callbacks, and results

### Concurrent Go clients (Engine 27.0.1)

A `*client.Client` can be shared across goroutines even when it uses `WithAPIVersionNegotiation()`.

### Context-aware SDK callbacks (Engine 27.0.1)

Add a `context.Context` parameter to callbacks supplied as `client.RequestPrivilegeFunc`, `AcceptPermissionsFunc` for image search, or `image.ImportOptions.PrivilegeFunc`.

### Go image client changes (Engine 28.0.0)

`ImageHistory`, `ImageLoad`, and `ImageSave` now take variadic functional options. Update calls to `ImageLoad` that pass a positional quiet boolean. Use `client.ImageInspect` in place of `ImageInspectWithRaw`.

### Empty Go client object IDs (Engine 28.0.0)

An empty object ID or name now returns an invalid-parameter error, including from inspect calls that previously returned not-found.

### Go client call and result types (engine-release-history)

The v29 client uses option and result structs for config operations, `ImageBuild`, `BuildCancel`, `ImageList`, `ImageRemove`, `ImageTag`, `ImageSearch`, and the container, image, network, and volume prune methods. `ImageInspect`, `ImageHistory`, `ImageLoad`, and `ImageSave` now wrap results in structs. Rename `ContainerExec…` calls to `Exec…`.

### Go image transfer streams (engine-release-history)

The v29 client's `ImagePull` and `ImagePush` results expose a `JSONMessages()` iterator over decoded JSON messages.

### Go network addresses and filters (engine-release-history)

In the v29 SDK, update network addresses and prefixes to `netip.Addr` and `netip.Prefix` and handle MAC addresses as hardware address bytes. Use `client.Filters` for client requests in place of the old `api/types/filters` package.

## CLI embedding and plugins

### Removed CLI Go symbols (Engine 26.0.0)

Go programs that embed the CLI need to replace uses of `cli/command/container.NewStartOptions`, `cli/command.DockerCliOption`, and `cli/command.InitializeOpt`.

### CLI plugin failure hooks (engine-release-history)

In CLI 29.3.0, plugin hooks also run when a command fails. Use `error-hooks` for hints that should appear only on failure.

### Windows CLI plugin directory (engine-release-history)

CLI 29.2.0 stops searching `%PROGRAMDATA%\Docker\cli-plugins`. Install system-wide plugins in `%ProgramFiles%\Docker\cli-plugins`.

## CLI flag and output migrations

### Commit without pausing (engine-api-and-deprecations)

In CLI v29.0, use `docker commit --no-pause app app:snapshot` in place of `--pause=false`. The `--pause` flag emits a deprecation warning and is scheduled for removal in v30.0.

### Stop and restart timeout flag (engine-api-and-deprecations)

From CLI v28.0, use `docker stop --timeout 30 app` or the same `--timeout` option with `docker restart`. The old `--time` spelling still works as a hidden alias.

### Literal quotes in TLS flag values (engine-api-and-deprecations)

CLI v28.4 deprecates stripping literal quote characters from values passed to `--tlscacert`, `--tlscert`, and `--tlskey`. Pass the unquoted path as the argument from a launcher, or use ordinary shell quoting, as in `docker --tlscert "$cert_path" version`.

### Literal YAML merge keys (2026-11-docker-release-notes)

CLI 29.9.3 quotes literal `<<` keys in YAML output, preserving them as ordinary mapping keys for readers that recognize YAML merge syntax.

### Swarm filter completion (Engine 29.7.0)

Shell completion suggests `--filter` names and known values for `docker service ls`, `docker service ps`, and `docker node ps`.

### Duplicate GPU counts (2026-11-docker-release-notes)

CLI 29.10.0 rejects mixed shorthand and explicit counts in a single GPU request, such as `--gpus '2,count=2'`. Use `--gpus 2` or `--gpus count=2`.
