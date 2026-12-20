# APIs, bindings, and observability

## Remote connections and API compatibility

### HTTP path prefixes on TCP connections
Version boundary: Changed in 5.3.0

`podman system connection add` honors the HTTP path prefix in a TCP URL, for example `podman system connection add proxy tcp://proxy.example.net:8080/podman`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### TLS for remote Podman connections
Version boundary: Added in 5.7.0

The remote client and `podman system service` support TLS and mutual TLS, including client certificate authentication. Use `podman system connection add` to register a TLS or mutual TLS connection to a TCP socket.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Remote version output
Version boundary: Changed in 6.0.0

The remote client's `podman version` prints the client version when it cannot connect to the server.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### REST API compatibility
Version boundary: Changed in 6.0.0

The supported Docker-compatible API version is v1.44. REST requests that accept JSON body parameters now accept an empty body.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

## Go bindings

### Go bindings for container commit and exec
Version boundary: Changed in 5.5.0

`containers.Commit()` returns `types.IDResponse` with the same contents as before. The `handlers.ExecCreateConfig` parameter to `containers.ExecCreate` embeds a different struct, so callers may need to change how they initialize it.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Go module and artifact binding
Version boundary: Changed in 6.0.0

Update Go imports from `github.com/containers/podman/v5` to `go.podman.io/podman/v6`. Calls to the artifact REST binding `artifacts.Remove()` must drop the `nameOrID` argument.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

## Container endpoints

### CDI devices through the Compat Create API
Version boundary: Changed in 5.4.0

The Docker-compatible container Create API honors CDI devices. This allows clients such as `docker compose` to request GPUs through CDI.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Health check log defaults in the Libpod API
Version boundary: Changed in 5.4.2

The Libpod container Create endpoint applies health check log defaults that limit growth when the caller omits those settings.

Source: <https://github.com/containers/podman/releases/tag/v5.4.2>

### Maximum resource limits in the Libpod Create API
Version boundary: Changed in 5.5.1

The Libpod container Create API interprets an rlimit value of `-1` as the maximum possible value.

Source: <https://github.com/containers/podman/releases/tag/v5.5.1>

### Empty entrypoint in the Compat Create API
Version boundary: Changed in 5.5.1

Send `"Entrypoint": []` in the Compat container Create API request to set an empty entrypoint.

Source: <https://github.com/containers/podman/releases/tag/v5.5.1>

### Container creation and update through the API
Version boundary: Changed in 6.0.0

Libpod container creation honors `OCIRuntime`, and the Create API honors volume `subpath`. In Compat and Libpod container Update requests, omitting resource limits preserves the existing limits.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Compat container responses
Version boundary: Changed in 6.0.0

The Compat Containers List response includes `Health` and `HostConfig`, and Compat container creation returns HTTP 409 for a name conflict. The Compat Wait endpoint handles the `next-exit` condition without hanging indefinitely.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Docker-compatible container inspect formatting
Version boundary: Changed in 6.1.0

Container inspection with `podman inspect --format` accepts additional Docker format specifiers, including `{{.HostIp}}`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Console size for API exec sessions
Version boundary: Changed in 6.1.0

The Compat and Libpod exec creation endpoints (`/containers/$CID/exec`) honor `ConsoleSize` in the exec configuration.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Additional tmpfs options through the Compat API
Version boundary: Added in 6.2.0

When creating a container through the Compat API, set `HostConfig.Mounts[].TmpfsOptions.Options` to pass additional options for a tmpfs mount.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Inline seccomp profiles through the Compat API
Version boundary: Added in 6.2.0

The Compat container create endpoint accepts a full seccomp profile inline in `HostConfig.SecurityOpt`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Empty health check objects through the Compat API
Version boundary: Changed in 6.2.0

Sending an empty health check object (`{}`) to the Compat container create endpoint preserves the image's health check.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Logs-only attaches through the API
Version boundary: Changed in 6.2.0

Use `stream=0&logs=1` for a logs-only attach on the Compat or Libpod container attach endpoint. It leaves the container's status and exit code intact.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Restart policy on partial API updates
Version boundary: Changed in 6.2.0

A request to the Compat or Libpod container update endpoint preserves the existing restart policy when the request omits it.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Image, build, and artifact endpoints

### Multi-platform image builds through the API
Version boundary: Changed in 5.2.0

The Images Build API accepts a comma-separated `Platform` query value, such as `Platform=linux/amd64,linux/arm64`, to build for multiple architectures in one request.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Hosts file control in the Build APIs
Version boundary: Added in 5.4.0

Pass `nohosts=true` in the query string of a Compat or Libpod image Build API request to skip creating `/etc/hosts` during the build.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Libpod artifact endpoints
Version boundary: Added in 5.6.0

Use `GET /libpod/artifacts/json` to list artifacts, `GET /libpod/artifacts/{name}/json` to inspect one, and `GET /libpod/artifacts/{name}/extract` to retrieve its contents. Use `POST /libpod/artifacts/add` with a tar request body to add or append content, `POST /libpod/artifacts/pull` to pull an artifact, `/libpod/artifacts/{name}/push` to push one, and `DELETE /libpod/artifacts/{name}` to remove one.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Docker-compatible image response fields
Version boundary: Changed in 5.6.0

Compat Images List always returns a shared-size value, with `-1` when the `shared-size` query parameter does not request the size. Compat Images Inspect omits the deprecated `VirtualSize` field for requests using Docker API version 1.44 or later.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Docker-compatible image inspection
Version boundary: Removed in 5.7.0

The Compat Images Inspect response drops `ContainerConfig`, following Docker API v1.45. Read `Config` for the image configuration.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Local artifact and image APIs
Version boundary: Changed in 6.0.0

Use the new `POST /libpod/local/artifacts/add` endpoint to load artifacts from the local system without transmitting a tarball. For `POST /libpod/local/images`, the `path` query parameter must be absolute.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Image pull and push responses
Version boundary: Changed in 6.0.0

The Libpod image Pull endpoint reports progress when `pullProgress=true` and returns an error status on failure. The Compat image Push endpoint returns a final JSON object with the pushed image's tag, digest, and size.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Registry image inspection through the Compat API
Version boundary: Added in 6.2.0

Use `GET /distribution/{name}/json` to inspect an image on a registry through the Compat API.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Quadlet and Kubernetes endpoints

### Kubernetes Play API archive contexts
Version boundary: Added in 5.3.0

The Kubernetes Play API accepts compressed context directories with the media type `application/x-tar`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet listing over the Libpod API
Version boundary: Added in 5.7.0

Use `GET /libpod/quadlets/json` to list Quadlets.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Quadlet management through the Libpod API
Version boundary: Added in 5.8.0

Use `GET /libpod/quadlets/{name}/file` for the file contents and `GET /libpod/quadlets/{name}/exists` to check for a Quadlet. Install one or more with `POST /libpod/quadlets`, remove one or more with `DELETE /libpod/quadlets`, or remove one by name with `DELETE /libpod/quadlets/{name}`.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

## Secret endpoints

### Secret deletion through the Compat API
Version boundary: Changed in 5.8.0

Use `DELETE /secrets/{name}` to remove a secret through the Compat API. The path changed from the singular `/secret/{name}`.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Shell-backed secrets through the API
Version boundary: Changed in 5.8.2

The Secret Create API can create functional secrets using the `shell` driver.

Source: <https://github.com/containers/podman/releases/tag/v5.8.2>

### Secret contents through the inspect API
Version boundary: Changed in 6.2.0

The `showsecret` query parameter is available only on the Libpod secret inspect endpoint.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Inspection and CLI output

### Container inspection fields
Version boundary: Added in 5.3.0

Container inspection reports whether `--rmi` was set in `HostConfig.AutoRemoveImage`, exposed ports in `Config.ExposedPorts`, and the startup health check configuration in `Config.StartupHealthCheck`. The `Mounts[].SubPath` field reports the subpath set on an image or named volume.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Environment variable secrets in container inspection
Version boundary: Changed in 5.3.0

`podman inspect` omits secrets supplied to the container as environment variables.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Network IDs in container inspection
Version boundary: Changed in 5.4.0

Container output from `podman inspect` includes the ID of the network the container joined.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Labels and swappiness in scripts
Version boundary: Changed in 6.0.0

`podman ps`, `podman pod ps`, and `podman volume ls` now render `--format='{{json .Labels}}'` as comma-separated `key=value` pairs. In `podman inspect`, `MemorySwappiness` is nil when the user has left it unset.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Free host memory in podman info
Version boundary: Changed in 6.1.0

`podman info` now reports free host memory alongside used and total memory.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Single-element commands in container inspection
Version boundary: Changed in 6.1.0

For a single-element container command, `podman inspect` reports the command only in `Path` and leaves `Args` empty.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### DNS names and init state in container inspection
Version boundary: Changed in 6.2.0

In `podman inspect`, `Aliases` lists only user-added DNS aliases and `DNSNames` lists all names by which the container is reachable. `IsInitCtr` reports whether the container is an init container, and `InitContainerType` reports its type when applicable.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Filters and events

### Network lifecycle events
Version boundary: Added in 5.4.0

`podman events` emits events when a network is created or removed.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Filtering containers by executable
Version boundary: Added in 5.5.0

The `command` filter checks the first element of the container's command (`argv[0]`), as in `podman ps --filter command=nginx`. It also works with `podman pause`, `restart`, `rm`, `start`, `stop`, and `unpause`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Container ancestry and event-label filters
Version boundary: Changed in 5.7.0

`podman ps --filter ancestor=nginx` accepts substring matches. `podman events --filter label=team` matches the label by key regardless of its value.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Filtering containers by annotation
Version boundary: Added in 6.0.0

`podman ps` and `podman container prune` accept `--filter annotation=...` to select containers by their annotations.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Event types and attributes
Version boundary: Added in 6.0.0

Artifact events include `create`, `pull`, `push`, and `remove`. Pod and volume events include resource labels as attributes, and a container's `died` event has an `OOMKilled` attribute that indicates an out-of-memory termination when set.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Event decoding errors
Version boundary: Changed in 6.1.0

`podman events --format=json` reports an error if it cannot decode an event received from the server. Previous versions printed `null` in this case.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Filtering events by network
Version boundary: Added in 6.2.0

Run `podman events --filter network=appnet` to see events for the specified network.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Event timestamps with journald
Version boundary: Changed in 6.2.0

With the `journald` event driver, the logged event payload omits the timestamp. Journald still records its own timestamp.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Excluding a container status
Version boundary: Added in 6.2.0

The `status!` filter matches containers outside the specified state. For example, `podman ps -a --filter 'status!=running'` selects containers that are not running.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Logs and diagnostics

### HTTP status for container event and log streams
Version boundary: Changed in 5.3.0

The container Events and Logs endpoints send the HTTP status immediately, even when no event or log line is ready to send.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Container log timestamp precision
Version boundary: Changed in 5.8.0

The Compat and Libpod container logs endpoints report timestamps with nanosecond precision.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Journald labels and tags
Version boundary: Changed in 6.0.0

With the `journald` log driver, `podman run` and `podman create` accept `--log-opt label=...` to attach additional labels to logged messages. `--log-opt tag=...` also requires the `journald` driver.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### OCI runtime errors in debug logs
Version boundary: Changed in 6.0.1

With `--log-level=debug`, Podman now displays OCI runtime error messages that it could previously omit.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.1>
