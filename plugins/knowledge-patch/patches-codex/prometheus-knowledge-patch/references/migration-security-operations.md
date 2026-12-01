# Migration, Security, and Operations

## Startup flags and external labels

### Removed command-line flags

Remove `--storage.tsdb.allow-overlapping-blocks`, `--alertmanager.timeout`, and `--storage.tsdb.retention` from Prometheus startup arguments when upgrading. (3.0.0)

### PromQL feature flags removed

Remove `promql-at-modifier` and `promql-negative-offset` from `--enable-feature`. Prometheus 3 enables both behaviors by default and logs a warning if those flag names are still passed. (3-migration)

### Agent and remote-write receiver flags

Replace `--enable-feature=agent` with `--agent` and `--enable-feature=remote-write-receiver` with `--web.enable-remote-write-receiver` to keep those modes enabled across the upgrade. (3-migration)

### External label environment expansion

Prometheus 3 expands `$VAR` and `${VAR}` in `global.external_labels` by default, so remove `expand-external-labels` from `--enable-feature`. An undefined variable expands to an empty string, and `$$` produces a literal dollar sign. (3-migration)

```yaml
global:
  external_labels:
    cluster: '${CLUSTER}'
    literal: '$$CLUSTER'
```

## Runtime configuration and logs

### Automatic Go resource settings

Prometheus derives `GOMEMLIMIT` from the Linux container memory limit, falling back to total system memory, and derives `GOMAXPROCS` from the container CPU quota. Disable the respective settings with `--no-auto-gomemlimit` and `--no-auto-gomaxprocs`. (3.0-migration)

### Runtime memory-limit refresh

Set `--auto-gomemlimit.refresh-interval` to periodically redetect the container or system memory limit and update `GOMEMLIMIT` while Prometheus runs. (2026-09-prometheus-prometheus-release-notes)

### Garbage collection settings

An empty configuration uses the default Go garbage collection setting (`GoGC`). (3.3.0-update-2)

Prometheus applies its `GOGC` setting before loading the TSDB. When the YAML configuration omits the `runtime` block, Prometheus honors the `GOGC` environment variable. (3.5.0)

### Log parser compatibility

Update log consumers to read `time` and `source` in place of `ts` and `caller`, and expect uppercase levels such as `INFO`. Timestamps can carry a numeric timezone offset, and `source` can include a full file path and line number. (3.0-migration)

### Reloadable process log level

In 3.15.0, set `runtime.log_level` for the process log level in place of the deprecated `--log.level` flag. Configuration reloads apply the new level. (2026-09-prometheus-prometheus-release-notes)

```yaml
runtime:
  log_level: debug
```

### Automatic configuration reload

Start Prometheus with `--enable-feature=auto-reload-config` to reload the configuration automatically when it changes. (3.0.0)

With `--enable-feature=auto-reload-config`, edits to referenced rule and scrape configuration files can trigger a reload even when the main configuration file stays the same. (3.4.0)

Automatic configuration reload is now stable and can be used without `--enable-feature=auto-reload-config`. (3.12.0)

After a failed automatic configuration reload, reverting the change now triggers another reload. (2026-11-prometheus-prometheus-release-notes)

## Container deployment and source builds

### Distroless container image

The `-distroless` image runs as UID/GID `65532:65532`. It has no `VOLUME` declaration, so mount `/prometheus` explicitly to persist data and give this identity write access to any reused named volume or bind mount. (3.10.0)

```sh
docker run --rm -v prometheus-data:/prometheus alpine chown -R 65532:65532 /prometheus
docker run -v prometheus-data:/prometheus prom/prometheus:latest-distroless
```

### BusyBox container tags

The unsuffixed image tag `prom/prometheus:latest` uses BusyBox by default. Use `prom/prometheus:latest-busybox` to select the BusyBox variant explicitly. (3.10.0-update-2)

### Writable container data directory

The Docker image makes `/prometheus` writable for TSDB data. (3.3.0)

### OCI labels on the container image

The Prometheus container image includes OpenContainers (OCI) labels that deployment tooling can read from its image metadata. (3.8.0-update-2)

### Container images on GitHub Container Registry

Prometheus container images are also published to `ghcr.io`. (3.13.0)

### Container CA trust changes

The 3.13.5 and 3.15.1 container images remove trust for `emSign ECC Root CA - G3` and `Comodo AAA Services root`. TLS connections that rely on either root can fail certificate verification in those containers. (2026-10-prometheus-prometheus-release-notes)

### Service-discovery build tags

Build with `remove_all_sd` to omit the removable service-discovery providers. Add an `enable_<name>_sd` tag for each provider your configuration uses. (3.10.0)

```sh
go build -tags='remove_all_sd enable_kubernetes_sd' ./cmd/prometheus
```

### AIX PowerPC builds

Prometheus supports building from source for AIX with `GOOS=aix GOARCH=ppc64`. (3.12.0)

### Go version required for source builds

Building Prometheus 3.13.5 from source requires Go 1.26 or later. (2026-10-prometheus-prometheus-release-notes)

## Security fixes

### 3.11 security updates

Upgrade to 3.11.3 for fixes covering Azure AD OAuth client secret exposure through `/-/config`, oversized compressed remote-read requests, and stored XSS in the legacy heatmap. The 3.11.2 release fixes stored XSS in UI tooltips and the metrics explorer. (3.11.0)

### STACKIT discovery secret redaction

Version 3.12.0 fixes plaintext exposure of STACKIT service-discovery secrets through `/-/config` (GHSA-39j6-789q-qxvh). (3.12.0)

### Web UI security update

Version 3.13.0 fixes the web UI cross-site scripting vulnerability CVE-2026-44990 through an update to `sanitize-html`. (3.13.0)

### Security updates in 3.13.2

Prometheus 3.13.2 updates dependencies to address CVE-2026-56852 and GHSA-hrxh-6v49-42gf. (3.13.2-3.14.0)

### Security updates in 3.13.3

Prometheus 3.13.3 updates compression and cryptography dependencies to address GO-2026-5841 and GO-2026-6303. (2026-09-prometheus-prometheus-release-notes)

### HTTP/2 memory exhaustion in 3.13.4

Prometheus 3.13.4 updates gRPC to v1.83.1 to fix memory exhaustion from fragmented HTTP/2 DATA frames (GO-2026-6348). (2026-10-prometheus-prometheus-release-notes)

### Go standard-library security fixes

Prometheus 3.13.5 is built with Go 1.26.10 and 3.15.1 with Go 1.27.3 to pick up fixes in `net/http`, `net/textproto`, `crypto/tls`, and `html/template`. (2026-10-prometheus-prometheus-release-notes)

### HTTP/2 security fixes in 3.13.5 and 3.15.1

Both releases update `golang.org/x/net` to v0.60.0 to address GO-2026-6603, GO-2026-6610, GO-2026-6611, GO-2026-6612, and GO-2026-6617. (2026-10-prometheus-prometheus-release-notes)

### Exporter endpoint URLs in logs

Prometheus 3.13.5 updates OpenTelemetry to v1.45.0 to prevent exporter endpoint URLs from leaking into info logs (GO-2026-6505). (2026-10-prometheus-prometheus-release-notes)

## Web deployment, consoles, and support

### Built-in console examples removed

Prometheus no longer ships example consoles. Supply your own JavaScript and templates to continue using the console feature. (3.0.0)

### Web redirects with a route prefix

Version 3.7.0 redirects to the path in `--web.external-url` when `--web.route-prefix` is configured. Version 3.7.3 restores the previous redirect behavior. (3.7.0)

### Default external URL scheme with TLS

When the configuration passed to `--web.config.file` enables TLS, Prometheus defaults the scheme of an inferred `--web.external-url` to `https`. (2026-11-prometheus-prometheus-release-notes)

### Third-party UI licenses

Retrieve third-party npm licenses from `/assets/third-party-licenses.txt`. Prometheus embeds them in the binary, replacing the `npm_licenses.tar.bz2` archive in release tarballs and container images. (3.13.0)

### Long-term support

The 3.5 release line is designated Long Term Support (LTS). (3.5.0-update-2)
