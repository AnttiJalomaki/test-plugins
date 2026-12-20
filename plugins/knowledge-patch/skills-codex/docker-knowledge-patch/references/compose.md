# Docker Compose 5

## Upgrades and reconciliation

### Internal builder removal
Version boundary: Removed in 5.0.0

Compose removes its internal BuildKit builder and delegates builds to Docker Bake.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Compatibility environment variable restored
Version boundary: Changed in 5.0.1

Compose honors `COMPOSE_COMPATIBILITY` again.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.1>

### Build progress environment variable restored
Version boundary: Changed in 5.0.1

Compose honors `BUILDKIT_PROGRESS` again.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.1>

### Workload reconciliation
Version boundary: Changed in 5.2.0

Compose uses a new algorithm to reconcile a workload's observed state with its expected state. The release notes ask users to report issues with workloads that previously worked.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Volume and network reconciliation
Version boundary: Changed in 5.4.0

Compose includes volume recreation and network lifecycle operations in its reconciliation plan.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Image digest reconciliation on upgrade
Version boundary: Changed in 5.5.0

Compose reevaluates image digests using new reconciliation logic to avoid unnecessary container recreation. This may recreate existing containers on the first `docker compose up` after upgrading.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

### Containers with missing image records
Version boundary: Changed in 5.5.0

Compose tolerates containers whose image record is gone.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

## Project configuration and resources

### Remote Compose resources
Version boundary: unversioned, documented as of 2025-12-02

Compose can load remote Compose resources from OCI registries and Git repositories.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### OCI artifact paths on Windows
Version boundary: Changed in 5.1.0

Compose resolves paths for OCI artifacts on Windows without the previous invalid-path error.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.0>

### Environment files during `extends` resolution
Version boundary: Changed in 5.1.2

Environment-file information is available while Compose resolves `extends`.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.2>

### Home directory expansion in environment file paths
Version boundary: Changed in 5.0.2

Compose expands a leading `~` in `--env-file` paths to the user's home directory, including when quoting passes the tilde through the shell.

```sh
docker compose --env-file '~/.config/myapp.env' config
```

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.2>

### Configuration variable extraction
Version boundary: Changed in 5.2.0

`docker compose config --variables` skips configuration validation when extracting variables.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Hashing services scaled to zero
Version boundary: Changed in 5.4.0

Compose keeps services with zero replicas when computing hashes.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Warnings for ignored service selections
Version boundary: Changed in 5.4.0

Compose warns when it ignores a service selection.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Missing environment files at runtime
Version boundary: Changed in 5.4.0

More Compose runtime commands tolerate missing environment files.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Configuration flags in config listings and hashes
Version boundary: Changed in 5.4.0

`docker compose config` applies configuration flags when used with `--services`, `--volumes`, `--networks`, `--models`, or `--hash`.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Service environments in configuration hashes
Version boundary: Changed in 5.5.0

`docker compose config --hash` resolves service environments when computing hashes.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

## Builds and images

### Cache bypass for named build stages
Version boundary: Added in 5.0.0

List Dockerfile stage names in `build.no_cache_filter` to bypass the cache for those stages. This example assumes the Dockerfile defines a stage named `install`.

```yaml
services:
  app:
    build:
      context: .
      no_cache_filter:
        - install
```

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### SSH URLs in Dockerfile path resolution
Version boundary: Changed in 5.1.2

Compose preserves the `ssh://` scheme when resolving a Dockerfile path.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.2>

### Remote build contexts in Bake's filesystem allowlist
Version boundary: Changed in 5.2.0

Compose excludes remote URL build contexts when populating Bake's `fs.read` allowlist.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Platform-specific build digests
Version boundary: Changed in 5.4.0

Compose uses the platform-specific image manifest digest for builds, including when an attested index is available.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Image pinning and pre-start image resolution
Version boundary: Changed in 5.4.0

Image pinning covers `type: image` volume sources and `pre_start` hook images. Compose resolves `pre_start` hook images alongside service images.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Pull policy refresh windows
Version boundary: Changed in 5.5.0

`docker compose pull` honors the `pull_policy` refresh windows `daily`, `weekly`, and `every_N`.

```yaml
services:
  app:
    image: alpine
    pull_policy: daily
```

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

## Lifecycle and service commands

### Lifecycle hooks on restart
Version boundary: Changed in 5.0.0

`docker compose restart` runs service lifecycle hooks.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Image preparation for one-off runs
Version boundary: Changed in 5.0.0

`docker compose run` ensures images exist only for the target service.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Quiet mode for one-off runs restored
Version boundary: Changed in 5.0.1

The `--quiet` flag on `docker compose run` works again.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.1>

### Wait for services during start
Version boundary: Added in 5.0.0

Use `docker compose start --wait` to wait for services to start before the command returns.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Container status events after reconnection
Version boundary: Changed in 5.1.0

Compose emits container status events after a network reconnection.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.0>

### Container recreation when a mounted image changes
Version boundary: Changed in 5.1.0

Compose recreates a container when the digest of an image mounted into it changes.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.0>

### Post-start hooks for one-off runs
Version boundary: Changed in 5.1.0

`docker compose run` executes the service's `post_start` hooks for the one-off container.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.0>

### Multiple networks on older Engine APIs
Version boundary: Changed in 5.1.2

For Engine API versions below 1.44, Compose again connects containers to additional networks after creation.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.2>

### Stop lifecycle hook for external providers
Version boundary: Added in 5.1.4

Compose supports a stop lifecycle hook for services managed by external providers.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.4>

### `rawsetenv` provider messages
Version boundary: Added in 5.2.0

Compose provider plugins can emit messages of type `rawsetenv`.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Terminal detection for progress output
Version boundary: Changed in 5.2.0

In automatic progress mode, Compose checks whether standard error is a TTY.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Pre-start init containers
Version boundary: Added in 5.3.0

Compose supports running init containers before a service starts.

Source: <https://docs.docker.com/compose/releases/release-notes/>

### Running events for one-off runs
Version boundary: Changed in 5.3.0

`docker compose run` emits `Running` events only for services in `project.Services`.

Source: <https://docs.docker.com/compose/releases/release-notes/>

### Lowercase no-TTY flag for one-off runs
Version boundary: Changed in 5.3.0

Use lowercase `--no-tty` with `docker compose run` to disable pseudo-TTY allocation.

```console
docker compose run --no-tty app
```

Source: <https://docs.docker.com/compose/releases/release-notes/>

### One-off container events in the up monitor
Version boundary: Changed in 5.5.0

The `docker compose up` monitor ignores events from one-off containers.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

## Watch and bridge mode

### Watch rebuilds and service dependencies
Version boundary: Changed in 5.2.0

When a file change triggers a rebuild of a service, Compose Watch skips that service's `depends_on` dependencies.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Build-only services in bridge mode
Version boundary: Changed in 5.5.0

In bridge mode, Compose skips pulling default image references for build-only services.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

### Dangling image pruning in watch mode
Version boundary: Changed in 5.5.0

Compose watch stops pruning every dangling image in the project.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

### Unreadable directories in watch mode
Version boundary: Changed in 5.5.0

Watch mode skips unreadable directories and continues running.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

### Bridge subcommand argument validation
Version boundary: Changed in 5.5.0

Compose validates arguments to bridge subcommands.

Source: <https://github.com/docker/compose/releases/tag/v5.5.0>

## Publishing and registry access

### Testing flag for insecure registries
Version boundary: Added in 5.0.0

Compose reserves the `--insecure-registry` flag for testing.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Insecure-registry flag during model reload
Version boundary: Changed in 5.4.0

`docker compose up` honors `--insecure-registry` when it reloads the project model.

Source: <https://github.com/docker/compose/releases/tag/v5.4.0>

### Includes during publish preparation
Version boundary: Changed in 5.0.0

Compose skips `include` entries while preparing a project for `docker compose publish`.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Docker Desktop proxy for OCI artifact pulls
Version boundary: Changed in 5.1.4

Compose routes OCI artifact pulls through the Docker Desktop HTTP proxy.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.4>

### Literal inline environment values during publish
Version boundary: Changed in 5.1.4

`docker compose publish` flags literal values set inline in service environment configuration.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.4>

### Missing optional environment files during publish
Version boundary: Changed in 5.2.0

`docker compose publish` skips missing `env_file` entries marked `required: false`.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Publishing to loopback registries
Version boundary: Changed in 5.2.0

`docker compose publish` bypasses the Docker Desktop proxy for loopback registries.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.2.0>

### Transport for OCI authorization tokens
Version boundary: Changed in 5.3.0

Compose uses the HTTP transport supplied for the OCI operation when it fetches authorization tokens.

Source: <https://docs.docker.com/compose/releases/release-notes/>

## Go SDK, models, and release artifacts

### Compose Go SDK
Version boundary: Added in 5.0.0

Third-party Go applications can embed Compose independently of the Docker CLI. The service takes functional options, accepts `io.Reader` and `io.Writer` for I/O, and exposes project loading through its API.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Publish cancellation in the Compose SDK
Version boundary: Changed in 5.1.2

The Publish API returns `api.ErrCanceled` when the user declines an interactive prompt.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.2>

### Model runtime flags ignored
Version boundary: Changed in 5.0.0

Compose ignores `runtime_flags` in model configuration in this release.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.0>

### Model runtime flags restored
Version boundary: Changed in 5.0.2

Compose honors `runtime_flags` in `models` again.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.2>

### Model configuration event
Version boundary: Added in 5.0.1

Compose emits a `configured` event when model configuration finishes.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.0.1>

### Signed Compose release artifacts
Version boundary: Added in 5.1.0

Compose release binaries and the `bin` image built with Docker GitHub Builder are signed.

Source: <https://docs.docker.com/docker/compose/releases/tag/v5.1.0>
