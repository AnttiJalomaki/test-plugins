# Operations, Deployment, and Development

## Release images, architecture, and mounted files

### Docker image tags (2.0.0)

Docker image publication drops `v1` and `v1.x` aliases. The publisher attaches `latest` only to versioned images from `main`, so use an explicit version tag to select a release.

### Docker Compose image registry (2.8.0)

The bundled Docker Compose files pull Jaeger images from `cr.jaegertracing.io`. Update registry allowlists or mirrors when adopting these files.

### Image version setting (2.3.0)

Update overrides that used `jaeger_image_tag` to use `jaeger_version`.

### RISC-V release binaries (2.12.0)

Jaeger publishes binaries for the 64-bit RISC-V architecture (`riscv64`).

### Container primary group (2026-11-jaegertracing-jaeger-release-notes)

Jaeger container images now use a non-root primary group. Check access to mounted files and directories whose permissions depend on the previous group.

## Source builds and custom distributions

### Go build requirement (2.16.0)

Building Jaeger from source requires Go 1.25.7.

### Docker build files relocated (2.7.0)

The source tree moves `docker/` to `scripts/build/docker/`. Update source build scripts that reference the old path.

### UI package manager migration

The UI build switched from Yarn v1 to npm in 2.0.0. Use pnpm when building the UI from source, including the UI embedded in Jaeger, from 2.20.0.

### UI package rename (2.16.0)

The main UI package is now named `@jaegertracing/jaeger-ui`. Update build or workspace scripts that refer to the old package name.

### Jaeger command for custom distributions (2.20.0)

Use the exported Go function `jaegercli.NewCommand` to construct the Jaeger command in a custom OpenTelemetry Collector Builder distribution.

### Component factories for custom distributions (2026-09-jaegertracing-jaeger-release-notes)

Use `jaegercli.Components` to obtain the stock component factories when building a custom distribution.

## Go import migration

### Go model and generated types in `jaeger-idl` (2.3.0)

Use `jaeger-idl/model`, `jaeger-idl/proto-gen/api_v2`, and `jaeger-idl/thrift-gen/*` for new Go imports. The corresponding Jaeger types are aliases of the types in `jaeger-idl`.

### Elasticsearch span-store model imports (2.2.0)

The `es/spanstore/dbmodel` package moved under an `internal` directory. External Go integrations that imported it need to remove that dependency.

### Go sampling packages moved to `internal` (2.3.0)

Sampling strategy providers and interfaces, leader election, and the HTTP and gRPC sampling handlers move under Go `internal` packages. External integrations that imported these components need to remove those dependencies.

### Go cache package moved to `internal` (2.4.0)

The `pkg/cache` package moves under Go's `internal` import restrictions. External Go code that imported it needs to replace that dependency.

### Go package import changes (2.5.0)

The JSON model at `model/json/model.go`, the `model/converter` and `model/proto` packages, and the `proto-gen` tree move under Go `internal` directories. External code must also replace imports of the removed `pkg/netutils` package and the relocated `pkg/` packages `adjuster`, `bearertoken`, `boundqueue`, `cassandra`, `config`, `distributedlock`, `es`, `fswatcher`, `gogocodec`, `gzipfs`, `healthcheck`, `hostname`, `httpfs`, `httpmetrics`, `jtracer`, `kafka`, `metrics`, `normalizer`, `otelsemconv`, `prometheus`, `recoveryhandler`, `telemetry`, `tenancy`, `testutils`, and `version`.

## Diagnostics and administration tools

### Removed feature-gate discovery command

The `jaeger features` command listed available feature gates in 2.3.0. It was removed in 2.4.0. Update scripts that invoke it to discover available feature gates.

### pprof extension (2.6.0)

Jaeger v2 bundles the `pprof` extension. Enable it under `service.extensions` to expose runtime profiles such as CPU and heap profiles.

### zPages diagnostics (v2-runtime-model)

Declare the bundled `zpages` extension under `extensions` and enable it in `service.extensions` to inspect Collector state.

### Trace anonymizer lookup time window (2.2.0)

The trace anonymizer accepts a time window when fetching a trace by ID.

### Trace anonymizer span limit (2026-10-jaegertracing-jaeger-release-notes)

The trace anonymizer still writes its UI trace file when it reaches `max-spans-count`.

### Storage cleaner environment override (2.7.0)

An environment variable can override the storage cleaner.

## Monitoring examples and dashboards

### Kafka ingester metrics port (2.3.0)

The bundled Kafka ingester configuration changes its metrics port to avoid a collision with the collector. Update the ingester's scrape target when adopting this configuration.

### Jaeger v2 alerts (2.9.0)

The release includes alert rules for monitoring Jaeger 2.x deployments.

### Metrics exporter dashboard (2.15.0)

The release includes a Grafana dashboard for monitoring metrics from the metrics exporter.

### Grafana in the SPM Compose example (2.17.0)

The Service Performance Monitoring Docker Compose example includes Grafana again for viewing the example's metrics.

### Experimental SPM dashboard generator (2.17.0-update-2)

The SPM Grafana dashboard has a Go SDK generator. When changing the bundled dashboard, update the Go definition and regenerate the dashboard so it passes the sync check.

### OTLP/HTTP in the Grafana integration example (2.9.0)

The Grafana integration example exposes port `4318` for OTLP/HTTP ingestion.

## HotROD, proxy, and trace-generation examples

### Jaeger v2 in the bundled examples (2.3.0)

The HotROD and Monitor examples now run Jaeger v2 by default.

### CA certificates in the HotROD container (2.3.0)

The HotROD image includes CA certificates so the demo can verify HTTPS peers against the container trust store.

### Configurable HotROD service hostnames (2.4.0)

HotROD allows deployments to configure the hostnames used for its demo services.

### HotROD under a URL prefix (2.9.0)

HotROD works when served under a URL prefix. Its UI loads jQuery from a CDN, so browsers displaying the demo need access to that CDN.

### HotROD database span attributes (2.20.0-update-2)

HotROD emits standard OpenTelemetry database attributes on its spans, so you can use the demo to try queries against those attributes.

### Reverse-proxy example (2.6.0)

The bundled reverse-proxy example now runs Jaeger v2. Use its updated configuration when setting up a proxy for a v2 deployment.

### Jaeger v2 in the trace generator example (2.10.0)

The `jaeger-tracegen` Docker Compose example now runs Jaeger v2 for testing trace ingestion.

### Experimental Elasticsearch Docker Compose example (2.7.0)

The release includes `docker-compose-elasticsearch.yml` and a sample configuration for running Jaeger with Elasticsearch. Run this from the example directory.

```sh
docker compose -f docker-compose-elasticsearch.yml up
```

## Experimental deployment demos

### Experimental Kubernetes and OpenSearch deployment demos

(2.8.0; experimental) The release includes an experimental Jaeger demo deployment for Kubernetes.

(2.9.0; experimental) The demo adds ingress, TLS certificate automation, readiness and liveness probes, and separate URL prefixes for HotROD and Grafana. It includes a monitoring deployment script and a load generator that produces HotROD traces.

(2.10.0; experimental) The experimental Jaeger demo provides separate scripts for clean installs and upgrades. Its Helm commands now use a timeout.

(2.12.0; experimental) The demo supports a global image registry setting for pulling images from a custom registry.

(2.12.0; experimental) The Jaeger, OpenSearch, and OpenTelemetry demo ships deployment values and scripts for deployment, cleanup, and port forwarding.

## UI development configuration and demos

### UI development configuration

The UI development server accepts custom UI configuration for testing configuration changes locally (1.76.0). It reverted to local configuration after dynamic fetching from the backend was removed (2.17.0-update-2).

### Plexus development demo (2.17.0)

Open `/plexus-demo` on the UI development server to view the Plexus demo.
