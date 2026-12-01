# Runtime and Configuration

## Migrating binaries and containers

### V2 release artifacts

(2.0.0)

The v2 executable and Docker image are both named `jaeger`.

### Standalone agent removed

(2.0.0)

The release distributions drop `jaeger-agent`. Deployments that start the standalone agent need to update their trace forwarding before upgrading.

### Legacy v1 components retired

(2.14.0)

Jaeger no longer publishes the v1 collector, query, ingester, or all-in-one. Migrate those deployments to the unified v2 `jaeger` binary used by the updated Docker Compose files, and use v2.x releases for the remaining utilities.

### Docker image tags

(2.0.0)

Docker image publication drops `v1` and `v1.x` aliases. The publisher attaches `latest` only to versioned images from `main`, so use an explicit version tag to select a release.

### Image version setting

(2.3.0)

Update overrides that used `jaeger_image_tag` to use `jaeger_version`.

### Docker Compose image registry

(2.8.0)

The bundled Docker Compose files pull Jaeger images from `cr.jaegertracing.io`. Update registry allowlists or mirrors when adopting these files.

### Container primary group

(2026-11-jaegertracing-jaeger-release-notes)

Jaeger container images now use a non-root primary group. Check access to mounted files and directories whose permissions depend on the previous group.

### RISC-V release binaries

(2.12.0)

Jaeger publishes binaries for the 64-bit RISC-V architecture (`riscv64`).

## Choosing a role and configuring the process

### Selecting a runtime role

(v2-runtime-model)

Pass a Collector-format YAML file to `jaeger --config` to select the role. The release examples under `cmd/jaeger/` use `config-query.yaml` for standalone query and `config-{storage}.yaml` for collectors that write to specific backends.

```sh
jaeger --config cmd/jaeger/config-query.yaml
```

### Scaling all-in-one and split deployments

(v2-runtime-model)

Scale the all-in-one configuration horizontally with external storage, and use a single instance with local Badger storage. Deploy collector and query separately to scale writes and reads independently or apply different access policies.

### No-op components for query-only deployments

(2.4.0)

The Jaeger distribution includes the `nop` receiver and exporter. The bundled query-service example uses them to define a pipeline for a query-only deployment.

### Dotted command-line overrides

(2-configuration)

Use dotted `--set` paths to override individual values, including values from the built-in all-in-one configuration at `cmd/jaeger/internal/all-in-one.yaml`.

```sh
jaeger --set=receivers.otlp.protocols.grpc.endpoint=0.0.0.0:4317
```

### Environment variables in YAML

(v2-runtime-model)

When migrating an environment-driven v1 setting, reference the variable explicitly in the v2 YAML with `${env:NAME:-fallback}`.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "${env:JAEGER_LISTEN_HOST:-localhost}:4317"
```

### Container listen host

(2.1.0)

Jaeger parameterizes the listen host and overrides it for container runs, so native and container runs can bind to different interfaces.

### OTLP receiver binding

(2.0.0)

The OTLP receiver again listens on all IP addresses by default.

### Basic authentication extension

(1.76.0)

Jaeger now registers the `basicauth` extension in its component factory, making it available in Collector-based Jaeger configurations.

## Query listeners and reverse proxies

### Query HTTP and TLS settings

(2.0.0)

The query service adopts the OpenTelemetry Collector's HTTP and server TLS configuration. Migrate query listener and certificate settings to the Collector format when upgrading.

### Separate HTTP and gRPC query ports

(2.4.0)

The query server now requires separate HTTP and gRPC listener ports. If your deployment shared a port, assign distinct ports and update the corresponding service or proxy mappings.

### HTTP route prefix behind a proxy

(2-configuration)

Set `jaeger_query.base_path` to the prefix that the proxy forwards to Jaeger, such as `/jaeger` when the proxy rewrites several public prefixes to `/jaeger` or the default `/` when it strips the public prefix. Start the value with `/`, omit `..` and duplicate slashes, and leave off the optional trailing slash that Jaeger strips.

```yaml
extensions:
  jaeger_query:
    base_path: /jaeger
```

### Reverse-proxy example

(2.6.0)

The bundled reverse-proxy example now runs Jaeger v2. Use its updated configuration when setting up a proxy for a v2 deployment.

## Building and extending Jaeger

### Go build requirement

(2.16.0)

Building Jaeger from source requires Go 1.25.7.

### Docker build files relocated

(2.7.0)

The source tree moves `docker/` to `scripts/build/docker/`. Update source build scripts that reference the old path.

### Jaeger command for custom distributions

(2.20.0)

Use the exported Go function `jaegercli.NewCommand` to construct the Jaeger command in a custom OpenTelemetry Collector Builder distribution.

### Component factories for custom distributions

(2026-09-jaegertracing-jaeger-release-notes)

Use `jaegercli.Components` to obtain the stock component factories when building a custom distribution.

### Feature-gate discovery command removed

(2.3.0; 2.4.0)

The `jaeger features` command was introduced in 2.3.0 to list the feature gates available in the running binary:

```sh
jaeger features
```

It was removed in 2.4.0. Update scripts that invoke it to discover available feature gates.

### Go model and generated types in `jaeger-idl`

(2.3.0)

Use `jaeger-idl/model`, `jaeger-idl/proto-gen/api_v2`, and `jaeger-idl/thrift-gen/*` for new Go imports. The corresponding Jaeger types are aliases of the types in `jaeger-idl`.

### Go sampling packages moved to `internal`

(2.3.0)

Sampling strategy providers and interfaces, leader election, and the HTTP and gRPC sampling handlers move under Go `internal` packages. External integrations that imported these components need to remove those dependencies.

### Go cache package moved to `internal`

(2.4.0)

The `pkg/cache` package moves under Go's `internal` import restrictions. External Go code that imported it needs to replace that dependency.

### Go package import changes

(2.5.0)

The JSON model at `model/json/model.go`, the `model/converter` and `model/proto` packages, and the `proto-gen` tree move under Go `internal` directories. External code must also replace imports of the removed `pkg/netutils` package and the relocated `pkg/` packages `adjuster`, `bearertoken`, `boundqueue`, `cassandra`, `config`, `distributedlock`, `es`, `fswatcher`, `gogocodec`, `gzipfs`, `healthcheck`, `hostname`, `httpfs`, `httpmetrics`, `jtracer`, `kafka`, `metrics`, `normalizer`, `otelsemconv`, `prometheus`, `recoveryhandler`, `telemetry`, `tenancy`, `testutils`, and `version`.

### Elasticsearch span-store model imports

(2.2.0)

The `es/spanstore/dbmodel` package moved under an `internal` directory. External Go integrations that imported it need to remove that dependency.

## Examples and demo deployments

### Jaeger v2 in the bundled examples

(2.3.0)

The HotROD and Monitor examples now run Jaeger v2 by default.

### CA certificates in the HotROD container

(2.3.0)

The HotROD image includes CA certificates so the demo can verify HTTPS peers against the container trust store.

### Configurable HotROD service hostnames

(2.4.0)

HotROD allows deployments to configure the hostnames used for its demo services.

### HotROD under a URL prefix

(2.9.0)

HotROD works when served under a URL prefix. Its UI loads jQuery from a CDN, so browsers displaying the demo need access to that CDN.

### HotROD database span attributes

(2.20.0-update-2)

HotROD emits standard OpenTelemetry database attributes on its spans, so you can use the demo to try queries against those attributes.

### Jaeger v2 in the trace generator example

(2.10.0)

The `jaeger-tracegen` Docker Compose example now runs Jaeger v2 for testing trace ingestion.

### Experimental Kubernetes demo

(2.8.0)

The release includes an experimental Jaeger demo deployment for Kubernetes.

### Experimental Kubernetes demo deployment

(2.9.0)

The demo adds ingress, TLS certificate automation, readiness and liveness probes, and separate URL prefixes for HotROD and Grafana. It includes a monitoring deployment script and a load generator that produces HotROD traces.

### Experimental demo installation and upgrades

(2.10.0)

The experimental Jaeger demo provides separate scripts for clean installs and upgrades. Its Helm commands now use a timeout.

### Experimental demo image registry

(2.12.0)

The demo supports a global image registry setting for pulling images from a custom registry.

### Experimental OpenSearch demo deployment

(2.12.0)

The Jaeger, OpenSearch, and OpenTelemetry demo ships deployment values and scripts for deployment, cleanup, and port forwarding.

### Experimental Elasticsearch Docker Compose example

(2.7.0)

The release includes `docker-compose-elasticsearch.yml` and a sample configuration for running Jaeger with Elasticsearch. Run this from the example directory.

```sh
docker compose -f docker-compose-elasticsearch.yml up
```

### OTLP/HTTP in the Grafana integration example

(2.9.0)

The Grafana integration example exposes port `4318` for OTLP/HTTP ingestion.

### Grafana in the SPM Compose example

(2.17.0)

The Service Performance Monitoring Docker Compose example includes Grafana again for viewing the example's metrics.
