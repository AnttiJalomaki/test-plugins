# APIs, bindings, and observability

Source-batch labels attribute the guidance below; explicit patch versions in the text retain their specific scope.

## Go imports and REST binding changes

### Go module and artifact binding

*Source batch: 6.0.0.*

Change Podman Go imports from `github.com/containers/podman/v5` to `go.podman.io/podman/v6`. Remove the `nameOrID` argument from calls to the REST binding `artifacts.Remove()`.

### Go REST bindings

*Source batch: 5.5.0.*

`containers.Commit()` returns `types.IDResponse` with the same fields. Code constructing the `handlers.ExecCreateConfig` argument to `containers.ExecCreate` may need to change its initialization because the embedded struct type changed.

## Remote connections and HTTP response behavior

### TLS for remote TCP connections

*Source batch: 5.7.0.*

The remote client and `podman system service` support TLS over TCP, including mutual TLS with client-certificate authentication. Use `podman system connection add` to save a TLS or mTLS connection.

### HTTP paths in saved connections

*Source batch: 5.3.0.*

`podman system connection add` preserves path prefixes in `tcp://` URLs, such as `tcp://127.0.0.1:8080/podman`.

### Docker-compatible API baseline

*Source batch: 6.0.0.*

The supported Docker-compatible API version is v1.44. Endpoints that accept JSON body parameters now tolerate an empty request body.

### Streaming API response status

*Source batch: 5.3.0.*

The container Events and Logs endpoints send the HTTP status as soon as the response opens, even if the stream has yet to produce an event or log line.

### API response content type

*Source batch: 5.7.0.*

Container Stats and Commit and Image Push and Pull now include `Content-Type` in both the Compat and Libpod APIs. Libpod Manifest Push also includes it.

### Container log timestamps

*Source batch: 5.8.0.*

The Compat and Libpod container Logs endpoints now report timestamps with nanosecond precision.

## Container creation and updates

### Health check log defaults in the Libpod API

*Source batch: 5.4.0.*

In 5.4.2, the Libpod container Create API applies defaults that limit health check log growth when the caller omits the corresponding fields.

### Container Create API resource limits

*Source batch: 5.5.0.*

The Docker-compatible Create API now honors requested ulimits in rootless mode. In 5.5.1, the Libpod Create API interprets an rlimit value of `-1` as the maximum possible value.

### Empty entrypoints in the Compat Create API

*Source batch: 5.5.0.*

In 5.5.1, passing `"Entrypoint": []` explicitly clears the entrypoint on the new container.

### Compatible container API

*Source batch: 5.6.0.*

Container Create accepts `HostConfig.CgroupnsMode` and honors `base_hosts_file` in `containers.conf`. Container List and Inspect return Docker-compatible status values. An uppercase `FORCE=true` query parameter on Container Delete no longer permits removal of a running container.

### Container API input handling

*Source batch: 6.0.0.*

Libpod Container Create now honors `OCIRuntime`, and volume mounts honor `subpath`. Compat Container Create accepts CDI-qualified `HostConfig.Devices` entries and returns HTTP 409 for a duplicate name. Container Update in both APIs preserves existing rlimits when the request omits them.

### Additional tmpfs options through the API

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

The Docker-compatible Container Create endpoint accepts extra tmpfs mount options in `HostConfig.Mounts[].TmpfsOptions.Options`.

### Inline seccomp profiles through the API

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Pass the full seccomp profile through `HostConfig.SecurityOpt` when creating a container through the Docker-compatible API.

### Image health checks through the API

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Send `"Healthcheck": {}` in a Docker-compatible Container Create request to inherit the image's health check.

### Restart policy on API updates

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

The Libpod and Docker-compatible Container Update endpoints preserve the existing restart policy when the request omits it.

## Container responses, exec, and attachment

### Compatible container API responses

*Source batch: 6.0.0.*

Compat Container List includes `Health` and `HostConfig`. Compat Container Wait now completes for `next-exit` when the container next exits, and Compat Info reports the seccomp profile path when a custom profile is active.

### Exec session console sizing

*Source batch: 5.8.6-6.1.0.*

The Compat and Libpod exec creation endpoints (`POST /containers/{id}/exec`) now honor `ConsoleSize` in the request body.

### Logs-only container attachment

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

For both APIs, attaching with `stream=0&logs=1` retrieves logs without reinitializing the container or changing its status or exit code.

## Image, artifact, and build APIs

### Multi-platform image builds through the API

*Source batch: 5.2.0.*

The image Build API accepts a comma-separated `Platform` query value such as `linux/amd64,linux/arm64` to build for multiple platforms in one request.

### Kubernetes Play API build contexts

*Source batch: 5.3.0.*

The Kubernetes Play API accepts compressed build context archives with the `application/x-tar` content type.

### Suppressing the hosts file in API builds

*Source batch: 5.4.0.*

Pass `?nohosts=true` to either the Compat or Libpod image Build API to skip creating `/etc/hosts` during the build.

### Libpod artifact API

*Source batch: 5.6.0.*

Under `/libpod/artifacts`, use `GET /json` to list artifacts, `GET /{name}/json` to inspect one, and `GET /{name}/extract` to retrieve its contents. Use `POST /add` with a tar request body to add or append files, `POST /pull` to pull from a registry, `/{name}/push` to push, and `DELETE /{name}` to remove an artifact.

### Local artifact and image APIs

*Source batch: 6.0.0.*

Use `POST /libpod/local/artifacts/add` to load an artifact directly from the server filesystem without uploading a tarball. For `POST /libpod/local/images`, supply an absolute path in the `path` query parameter.

### Image pull progress and push results

*Source batch: 6.0.0.*

Add `?pullProgress=true` to a Libpod image pull request to receive progress reports, and handle HTTP errors from failed pulls. A successful Compat image push now ends with a JSON object containing the tag, digest, and size.

### Compatible image inspection

*Source batch: 5.7.0.*

Read image configuration from `Config` in the Docker-compatible Image Inspect response. Podman removed `ContainerConfig`, matching Docker API v1.45.

### Registry manifest inspection API

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Call `GET /distribution/{name}/json` on the Docker-compatible API to inspect an image in a registry.

## Quadlet, secret, and storage APIs

### Quadlet list API

*Source batch: 5.7.0.*

Use `GET /libpod/quadlets/json` to list Quadlets through the Libpod API.

### Quadlet management API

*Source batch: 5.8.0.*

Under `/libpod/quadlets`, use `GET /{name}/file` to read a Quadlet's source and `GET /{name}/exists` to check for it. Use `POST /libpod/quadlets` to install one or more units, `DELETE /libpod/quadlets` to remove one or more, or `DELETE /libpod/quadlets/{name}` to remove a single unit.

### Compat secret removal

*Source batch: 5.8.0.*

Use `DELETE /secrets/{name}` to remove a secret through the Docker-compatible API. The route now uses the plural `secrets`.

### API secret creation with the shell driver in 5.8.2

*Source batch: 5.8.0.*

The Secret Create API now creates usable secrets with the `shell` driver. Default-driver options previously interfered with those secrets.

### Secret inspection through the API

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Use the Libpod Secret Inspect endpoint when you need the `showsecret` query parameter. The Docker-compatible Secret Inspect endpoint no longer accepts it.

### API validation for storage checks in 5.8.2

*Source batch: 5.8.0.*

A Libpod System Check request that receives HTTP 400 is rejected before the server proceeds with the invalid input.

## System and image response fields

### Compatible system and image API

*Source batch: 5.6.0.*

System Info includes `DefaultAddressPools`, System DF drops `BuilderSize`, and Ping sends `Builder-Version: 1`. Image List always reports the shared size, with `-1` unless requested via `shared-size=true`. Image Inspect omits `VirtualSize` for API version 1.44 and later. JSON responses emit literal HTML-sensitive characters such as `<` and `>`.

## Container selection and inspection

### Container selection by command

*Source batch: 5.5.0.*

Use `podman ps --filter command=/usr/bin/my-app` to match the first argument of the container's command (`argv[0]`). The same filter works with `pause`, `restart`, `rm`, `start`, `stop`, and `unpause`.

### Container and event filters

*Source batch: 5.7.0.*

`podman ps --filter ancestor=alpine` now matches image names by substring. `podman events --filter label=app` matches the label key regardless of its value.

### Annotation filters and events

*Source batch: 6.0.0.*

Use `--filter annotation=org.example.role=worker` with `podman ps` or `podman container prune`. Events now report artifact `create`, `pull`, `push`, and `remove`, include labels for pod and volume events, and expose `OOMKilled` on container `died` events.

### Container status filtering

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Use `podman ps --all --filter 'status!=running'` to select containers outside the specified state, or `podman ps --sort pod` to order the output by pod.

### Filter conjunction

*Source batch: 6.0.0.*

`podman volume list` now requires all supplied filters to match. Multiple `label!=` filters likewise combine with logical AND wherever supported.

### Container inspection fields

*Source batch: 5.3.0.*

`podman inspect` exposes `HostConfig.AutoRemoveImage` to show whether the container was created with `--rmi`, `Config.ExposedPorts` for exposed ports, and `Config.StartupHealthCheck` for startup health checks. `Mounts[].SubPath` reports the configured subpath for image and named volume mounts.

### Secrets in container inspection

*Source batch: 5.3.0.*

`podman inspect` omits secrets injected as environment variables.

### Network IDs in container inspection

*Source batch: 5.4.0.*

`podman inspect` reports the IDs of networks a container has joined.

### Labels and swappiness in inspection scripts

*Source batch: 6.0.0.*

In `podman ps`, `podman pod ps`, and `podman volume ls`, `--format '{{json .Labels}}'` now represents labels as comma-separated `key=value` pairs. In container inspect output, treat unset `MemorySwappiness` as nullable.

### Single-element commands in container inspection

*Source batch: 5.8.6-6.1.0.*

When a container's command has one element, `podman inspect` reports that element in `Path` and leaves `Args` empty.

### Docker-compatible inspection templates

*Source batch: 5.8.6-6.1.0.*

Container inspection templates now accept the Docker-compatible `HostIp` field spelling.

### Container inspection fields

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

In `podman inspect` output, read `DNSNames` for all reachable names and `Aliases` for user-added DNS aliases. Use `IsInitCtr` and `InitContainerType` to identify init containers, and `ConsoleSize` to read the console dimensions of a running container.

## Events and logging

### Network lifecycle events

*Source batch: 5.4.0.*

`podman events` now reports network creation and removal.

### Secret lifecycle events

*Source batch: 5.5.0.*

`podman events` now reports secret creation and removal.

### Container export events

*Source batch: 5.8.0.*

`podman export` now emits an `Export` event. Event consumers that watched for a `Mount` event from this command can switch to `Export`.

### JSON event decode failures

*Source batch: 5.8.6-6.1.0.*

`podman events --format=json` reports an error when it cannot decode an event sent by the server.

### Network events and journal timestamps

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Use `podman events --filter network=app-net` to select a network's events. When reading events stored by the `journald` event driver, take the timestamp from the journal entry because the logged event payload now omits it.

### OCI runtime errors in debug logs

*Source batch: 6.0.1.*

With `--log-level=debug`, Podman now displays OCI runtime errors that could previously be omitted.

## Host and runtime reporting

### CDI discovery output

*Source batch: 6.0.0.*

Use `podman info` to see the CDI specification directories and the discovered devices.

### Remote version output

*Source batch: 6.0.0.*

`podman version` on a remote client now prints the client version even when the server is unreachable.

### Host free memory

*Source batch: 5.8.6-6.1.0.*

`podman info` reports host free memory alongside used and total memory.

### OCI runtime reporting

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

`podman info` reports OCI runtime capabilities. The Docker-compatible Info endpoint includes the status of active OCI runtimes.
