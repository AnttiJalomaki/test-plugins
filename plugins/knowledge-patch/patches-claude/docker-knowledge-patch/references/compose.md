# Docker Compose 5

## Upgrade behavior and workload reconciliation

### Bake handles Compose builds (Compose 5.0.0 notes)

Compose 5.0.0 removes its internal BuildKit builder and delegates all image builds to Bake. Build workflows that depended on the internal builder must work with Bake when upgrading.

### Workload reconciliation (Compose 5.2.0 notes)

Compose uses a new algorithm to reconcile a workload’s observed state with its declared configuration. Existing workloads can behave differently after upgrading.

### Image digest reconciliation on upgrade (Compose 5.5.0 notes)

Compose uses new image digest reconciliation to reduce unnecessary container recreation. Existing containers may be recreated on the first `docker compose up` after upgrading while Compose re-evaluates their image digests.

### Volume and network reconciliation (Compose 5.4.0 notes)

Compose now includes volume recreation and network lifecycle operations in the plan it uses to apply project changes.

### Recreation when a mounted image changes (Compose 5.1.0 notes)

Compose recreates a service container when the digest of an image it mounts changes, even when the service's own image and configuration are unchanged.

### Missing container image records (Compose 5.5.0 notes)

Compose can continue processing existing containers whose image records are missing.

## Builds, image selection, and pull policies

### Cache bypass by build stage (Compose 5.0.0 notes)

List named Dockerfile stages in `build.no_cache_filter` to bypass the cache for those stages. This example assumes the project's Dockerfile has a stage named `install`.

```yaml
services:
  app:
    build:
      context: .
      no_cache_filter:
        - install
```

### Build plan output (Compose 5.0.0 notes)

`docker compose build --print` suppresses the progress UI, so its Bake definition can be consumed without progress output.

### Build progress selection restored in 5.0.1 (Compose 5.0.0 notes)

Compose 5.0.1 reads `BUILDKIT_PROGRESS` again when selecting the build progress format.

### Remote build contexts in the Bake filesystem allowlist (Compose 5.2.0 notes)

Compose excludes remote URL build contexts when generating Bake’s `fs.read` filesystem allowlist.

### SSH Dockerfile URLs (Compose 5.1.0 notes)

Compose 5.1.2 preserves the `ssh://` scheme when resolving a Dockerfile path supplied as an SSH URL.

### Build digests for the selected platform (Compose 5.4.0 notes)

When an attested image index is present, Compose uses the selected platform’s image manifest digest for builds.

### Image pinning for mounts and pre-start hooks (Compose 5.4.0 notes)

Image pinning now covers `type: image` volume sources and `pre_start` hook images. Compose resolves hook images alongside service images.

### Refresh windows for `compose pull` (Compose 5.5.0 notes)

`docker compose pull` now honors service `pull_policy` refresh windows, including `daily`, `weekly`, and `every_N`.

```yaml
services:
  app:
    image: alpine:latest
    pull_policy: daily
```

### Build-only services in bridge mode (Compose 5.5.0 notes)

In bridge mode, Compose skips pulling the default image reference for a build-only service.

### Image preparation for one-off runs (Compose 5.0.0 notes)

The image-preparation step of `docker compose run SERVICE` now targets only the selected service.

## Lifecycle hooks, startup, and one-off runs

### Waiting for existing services to start (Compose 5.0.0 notes)

Use `docker compose start --wait` to start existing containers and wait until services are running or healthy.

### Lifecycle hooks on restart (Compose 5.0.0 notes)

`docker compose restart` now runs the service's configured lifecycle hooks.

### Startup hooks for one-off containers (Compose 5.1.0 notes)

`docker compose run` executes the service's `post_start` hooks in the one-off container.

### Native pre-start init containers (Compose 5.3.0 notes)

Use a service’s `pre_start` hooks to run initialization containers before the service starts. A hook can use its own image for startup tasks.

### Stop hooks for external providers (Compose 5.1.0 notes)

Starting in 5.1.4, `docker compose stop` invokes the stop lifecycle hook for services managed by external providers.

### Lowercase `--no-tty` for one-off runs (Compose 5.3.0 notes)

Use `--no-tty` to disable pseudo-TTY allocation when scripting `docker compose run`.

```sh
docker compose run --no-tty app
```

### Running events from one-off runs (Compose 5.3.0 notes)

`docker compose run` reports `Running` events only for services in `project.Services`.

### Quiet runs restored in 5.0.1 (Compose 5.0.0 notes)

Compose 5.0.1 restores the behavior of `docker compose run --quiet`.

### Disabling service health checks (Compose 5.0.0 notes)

Compose 5.0.2 fixes handling of `healthcheck.disable: true`.

## Configuration, environments, and hashes

### Compatibility mode restored in 5.0.1 (Compose 5.0.0 notes)

Compose 5.0.1 restores support for the `COMPOSE_COMPATIBILITY` environment variable.

### Model runtime flags restored in 5.0.2 (Compose 5.0.0 notes)

Compose 5.0.0 ignores `runtime_flags` during model configuration. Upgrade to 5.0.2 to use `runtime_flags` in `models` again.

### Home-relative environment files (Compose 5.0.0 notes)

Starting in 5.0.2, Compose expands `~` in `--env-file` paths to the user's home directory, including when the argument is quoted.

```sh
docker compose --env-file '~/.config/myapp.env' config
```

### Environment files and `extends` (Compose 5.1.0 notes)

Compose 5.1.2 carries environment-file information through `extends` resolution so it remains available when loading extended services.

### Config variable extraction (Compose 5.2.0 notes)

`docker compose config --variables` now lists interpolation variables and their defaults without validating the Compose model.

### Hashes for zero-replica services (Compose 5.4.0 notes)

`docker compose config --hash` includes services whose desired replica count is zero.

### Resolved service environments in configuration hashes (Compose 5.5.0 notes)

`docker compose config --hash` now resolves service environments before computing their hashes.

### Configuration flags for query output (Compose 5.4.0 notes)

The `--services`, `--volumes`, `--networks`, `--models`, and `--hash` output modes of `docker compose config` now honor configuration flags.

### Missing environment files at runtime (Compose 5.4.0 notes)

More Compose runtime commands can proceed when an environment file is missing.

## OCI resources, publishing, and registry transport

### Compose overrides from OCI resources (Compose 5.0.0 notes)

Compose 5.0.0 fixes override handling for OCI-backed Compose configurations.

### Includes during publish preparation (Compose 5.0.0 notes)

Compose skips `include` entries while preparing a project for `docker compose publish`.

### Insecure registries for testing (Compose 5.0.0 notes)

Compose adds `--insecure-registry` for testing against insecure registries.

### OCI artifacts on Windows (Compose 5.1.0 notes)

Compose resolves OCI artifacts on Windows without the invalid-path error in earlier releases.

### OCI pulls through the Desktop proxy (Compose 5.1.0 notes)

Compose 5.1.4 routes OCI artifact pulls through the configured Docker Desktop HTTP proxy.

### Inline environment values in publish checks (Compose 5.1.0 notes)

Compose 5.1.4 flags literal values in a service's inline `environment` entries during the `docker compose publish` sensitive-data check.

### Optional environment files during publish (Compose 5.2.0 notes)

`docker compose publish` skips missing service `env_file` entries marked `required: false`, so a machine-specific file may be absent from the publishing environment.

```yaml
services:
  app:
    image: alpine:3.22
    env_file:
      - path: ./local.env
        required: false
```

### Publishing to loopback registries (Compose 5.2.0 notes)

`docker compose publish` bypasses the Docker Desktop proxy for loopback registries such as `localhost:5000`.

### Transport for OCI registry authentication (Compose 5.3.0 notes)

Compose uses the configured OCI transport for registry authorization token requests. Proxy settings on that transport apply to authentication as well as artifact requests.

### Insecure registries during model reloads (Compose 5.4.0 notes)

`docker compose up` now honors `--insecure-registry` when it reloads the project model.

## Watch and rebuild scope

### Watch rebuilds without `up` (Compose 5.1.0 notes)

Compose watch can rebuild a service without panicking when watch runs without `up`.

### Watch rebuild scope (Compose 5.2.0 notes)

When a file change triggers a Watch rebuild, Compose rebuilds the watched service and skips rebuilding its `depends_on` services for that change.

### Watch image cleanup (Compose 5.5.0 notes)

Watch limits its image cleanup, so dangling images can remain in the project.

### Unreadable directories in Watch (Compose 5.5.0 notes)

Watch skips unreadable directories and continues watching accessible paths.

## Output, events, and terminal behavior

### Detach key sequences (Compose 5.0.0 notes)

Compose honors configured detach keys again for attached sessions.

### Image creation time in listings (Compose 5.0.0 notes)

`docker compose images` displays each image's creation timestamp, or `N/A` when the timestamp is unavailable.

### Model configuration completion event (Compose 5.0.0 notes)

Starting in 5.0.1, Compose emits a `configured` event when model configuration finishes.

### Container status events after reconnection (Compose 5.1.0 notes)

Compose resumes emitting container status events after a network reconnection.

### Console size for non-TTY exec sessions (Compose 5.1.0 notes)

Starting in 5.1.1, Compose sends `ConsoleSize` in the Engine's `ExecAttach` request only when the exec session has a TTY. Non-TTY sessions such as `docker compose exec -T` omit it.

### Service output filtering in `up` (Compose 5.1.0 notes)

Compose 5.1.2 restores service attachment filtering for `docker compose up`.

### Automatic progress and stderr (Compose 5.2.0 notes)

Compose checks stderr for a terminal when selecting the progress mode automatically. Redirecting stdout alone still allows interactive progress if stderr remains attached to a terminal.

### JSON Lines output from `ps` (Compose 5.2.0 notes)

Parse `docker compose ps --format json` as JSON Lines, with one JSON object per container.

### Warnings for ignored service selection (Compose 5.4.0 notes)

Compose now warns when a command ignores the requested service selection.

### One-off containers in the `up` monitor (Compose 5.5.0 notes)

`docker compose up` ignores events from one-off containers when monitoring project services.

## SDK, provider plugins, and Engine integration

### Embedding Compose in Go (Compose 5.0.0 notes)

Compose now provides an official Go SDK that can load a project and run Compose operations without a CLI instance. Configure the Compose service with functional options, including `io.Reader` and `io.Writer` streams supplied by the embedding application.

### Moby modules for Go integrations (Compose 5.1.0 notes)

Compose 5.1.0 migrates to the separate `github.com/moby/moby/api` and `github.com/moby/moby/client` modules. Match those import paths for Moby types used with the Compose SDK.

### Signed release artifacts (Compose 5.1.0 notes)

Compose 5.1.0 signs its release binaries and binary image.

### Multiple networks with older Engine APIs (Compose 5.1.0 notes)

With negotiated Engine API versions below 1.44, Compose 5.1.2 again attaches additional networks after container creation. Services declaring multiple networks can use them on those APIs.

### Publish cancellation in the Go SDK (Compose 5.1.0 notes)

In 5.1.2, `Publish` returns `api.ErrCanceled` when the user declines an interactive prompt. SDK callers can check for this sentinel to handle a declined prompt separately from a publish failure.

### Provider-plugin `rawsetenv` messages (Compose 5.2.0 notes)

Compose now accepts `rawsetenv` messages in provider-plugin output.
