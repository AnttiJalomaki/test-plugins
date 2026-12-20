# BuildKit and Dockerfile Frontend

## Dockerfile frontend and instructions

### Dockerfile ADD on filesystems without extended attributes
Version boundary: Changed in 26.0.0

Dockerfile `ADD` can unpack an archive containing extended attributes even when the destination filesystem cannot store those attributes.

Source: <https://github.com/moby/moby/releases/tag/v26.0.0>

### Bundled Dockerfile frontend 1.22.0
Version boundary: Changed in 0.28.0

BuildKit uses Dockerfile frontend v1.22.0 for builds that use its bundled frontend.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### Ignored-file warnings for negated patterns
Version boundary: Changed in 1.22.0

The Dockerfile linter no longer warns that a `COPY` source is ignored when a negated `.dockerignore` pattern re-includes it.

Source: <https://github.com/moby/buildkit/releases/tag/dockerfile%2F1.22.0>

### Empty Dockerfile syntax overrides
Version boundary: Changed in 0.33.0

Buildx accepts an explicitly empty `BUILDKIT_SYNTAX` build argument override.

```sh
docker buildx build --build-arg BUILDKIT_SYNTAX= .
```

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Classic builder copies with user namespace remapping
Version boundary: Changed in 29.9.1

With `userns-remap` enabled, the classic builder's `COPY --from` can copy files whose owner is a non-root user.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Remove inherited environment variables, labels, and volumes
Version boundary: Added in Dockerfile 1.29.0-labs

The labs frontend `# syntax=docker.io/docker/dockerfile-upstream:1.29.0-labs` adds `--unset` to `ENV`, `LABEL`, and `VOLUME`. It can remove values inherited from the base image.

Source: <https://docs.docker.com/build/buildkit/dockerfile-release-notes/>

### Reset inherited image configuration
Version boundary: Added in Dockerfile 1.29.0-labs

`FROM --reset` can clear selected inherited image configuration fields. Use `--reset=all` to clear all inherited configuration fields.

```dockerfile
# syntax=docker.io/docker/dockerfile-upstream:1.29.0-labs
FROM --reset=all alpine
```

Source: <https://docs.docker.com/build/buildkit/dockerfile-release-notes/>

### Skip inherited ONBUILD triggers
Version boundary: Added in Dockerfile 1.29.0

The `BUILDKIT_DISABLE_ONBUILD` build argument can skip inherited `ONBUILD` triggers in all stages.

Source: <https://docs.docker.com/build/buildkit/dockerfile-release-notes/>

### Trace Git commands for Dockerfile builds
Version boundary: Added in Dockerfile 1.29.0

Pass `--build-arg BUILDKIT_GIT_DEBUG_COMMANDS=1` to trace Git commands for Git contexts and Git `ADD` sources. This requires BuildKit v0.35 or later.

Source: <https://docs.docker.com/build/buildkit/dockerfile-release-notes/>

### Reject unknown Dockerfile flags
Version boundary: Changed in Dockerfile 1.29.0

Unknown flags on `ARG` and `STOPSIGNAL` now fail the build.

Source: <https://docs.docker.com/build/buildkit/dockerfile-release-notes/>

## Source inputs and LLB

### Raw blob sources in LLB
Version boundary: Added in 0.28.0

LLB source identifiers use `docker-image+blob://` to access raw blobs in image registries and `oci-layout+blob://` to access raw blobs in OCI layouts.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### Custom checksums for LLB HTTP sources
Version boundary: Added in 0.28.0

The LLB API can request checksums for HTTP sources using algorithms other than the default SHA-256. A request can also specify a checksum suffix.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### PGP verification for LLB HTTP sources
Version boundary: Added in 0.28.0

The LLB API can verify PGP signatures for HTTP sources as well as Git sources.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### Combined PGP public keys
Version boundary: Added in 0.28.0

PGP signature verification accepts combined public keys when defining the required signer.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### Retry HTTP build sources
Version boundary: Changed in BuildKit v0.35.0

HTTP build sources retry transient failures and honor `Retry-After` headers.

Source: <https://docs.docker.com/build/buildkit/dockerfile-release-notes/>

## Build provenance

### GitHub Actions payload in build provenance
Version boundary: Added in 0.30.0

Set `provenance-add-gha=true` on a `docker-container` builder to include the GitHub Actions payload in build provenance.

```sh
docker buildx create --driver docker-container --driver-opt=provenance-add-gha=true
```

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### SLSA v1.0 provenance by default
Version boundary: Changed in 0.28.0

Provenance attestations now default to SLSA v1.0. Set the attestation's `version` attribute to keep generating the previous SLSA v0.2 format.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### Image provenance through source metadata
Version boundary: Added in 0.28.0

A Source metadata request can pull an image's provenance attestation directly.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### Provenance invocation key casing
Version boundary: Changed in 0.28.0

The provenance attestation key changes from `InvocationID` to `InvocationId` to match SLSA. BuildKit and Buildx Go tooling handles the change, which may affect third-party tools that parse the JSON case-sensitively.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

## Debug Dockerfile builds

### DAP stepping and breakpoint verification
Version boundary: Changed in 0.30.0

The debugger honors breakpoints during next, step-in, and step-out requests. It verifies breakpoints when `stopOnEntry` is set.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Terminal requests in standalone DAP mode
Version boundary: Added in 0.30.0

Standalone `docker buildx dap` supports the `runInTerminal` reverse request.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### DAP response when clearing breakpoints
Version boundary: Changed in 0.30.0

The `setBreakpoints` response stops sending `null` when the client clears breakpoints.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Debugging Dockerfile COPY instructions
Version boundary: Changed in 0.30.0

The debugger pauses on a `COPY` line when a file is missing. The debugger's `exec` command works while suspended on a `COPY` line.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### General availability of the DAP debugger
Version boundary: Changed in 0.33.0

The Debug Adapter Protocol (DAP) debugger is generally available and can run without the experimental features flag.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

## BuildKit environments and buildctl

### Cgroup support without a separate namespace
Version boundary: Changed in 0.28.0

BuildKit's cgroup handling supports environments that lack their own cgroup namespace, including Kubernetes deployments with that setup.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>

### Bash completion for buildctl
Version boundary: Added in 0.28.0

The `buildctl` binary supports Bash completion.

Source: <https://github.com/moby/buildkit/releases/tag/v0.28.0>
