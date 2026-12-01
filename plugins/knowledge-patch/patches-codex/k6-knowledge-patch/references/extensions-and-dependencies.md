# Extensions and Dependencies

## Automatic binary provisioning

### Removed extension provisioning switches

(2.0.0)

Drop `K6_BINARY_PROVISIONING` and `K6_ENABLE_COMMUNITY_EXTENSIONS` as automatic resolution now includes community extensions by default. Set `K6_AUTO_EXTENSION_RESOLUTION=false` to disable automatic resolution.

### Automatic extension discovery

(1.4.0)

Automatic provisioning discovers extensions through ES module imports and leading `"use k6 with …"` directives. For CommonJS `require()`, declare the extension in a directive at the start of the entry script or an imported module, after any shebang, whitespace, or comments.

```javascript
"use k6 with k6/x/redis"
const redis = require('k6/x/redis');
```

### Automatic extension resolution

(1.2.0)

k6 now detects extension imports and provisions a suitable binary by default. To resolve listed community extensions for `k6 run` or `k6 cloud run --local-execution`, set `K6_ENABLE_COMMUNITY_EXTENSIONS=true`. Hosted cloud runs support official extensions.

```bash
K6_ENABLE_COMMUNITY_EXTENSIONS=true k6 run script.js
```

### Experimental extension provisioning

(1.0.0)

Set `K6_BINARY_PROVISIONING=true` to let `k6 cloud run` provision a binary for extensions imported by the script. In v1.0 this works for both cloud-hosted runs and `--local-execution` runs, which execute locally and stream results to the cloud.

```bash
K6_BINARY_PROVISIONING=true k6 cloud run script.js
K6_BINARY_PROVISIONING=true k6 cloud run --local-execution script.js
```

### Extension provisioning exit codes

(1.4.0)

When k6 provisions a binary for extensions, it now forwards that process’s exit code to the caller. CI can use the exit status to detect test failures.

### Extension provisioning logs

(1.8.0)

The regular k6 logger now reports automatic extension provisioning activity, including artifact resolution, cache hits, downloads, retries, and cache pruning.

## Inspecting and constraining dependencies

### Dependency inspection

(1.6.0)

Use `k6 deps` to list dependencies for extension provisioning from a script or test archive. Pass `--json` for machine-readable output.

```bash
k6 deps script.js
k6 deps --json archive.tar
```

### Default dependency version constraints

(1.6.0)

Set `K6_DEPENDENCIES_MANIFEST` to a JSON object mapping dependencies to version constraints. A manifest entry replaces the implicit `*` constraint for a dependency that the script already declares without an explicit version.

```bash
K6_DEPENDENCIES_MANIFEST='{"k6/x/faker": ">=v0.4.4"}' k6 run script.js
```

### Extension dependency metadata in archives

(2.0.0)

`k6 archive` records script-declared extension constraints in the `dependencies` field of `metadata.json` before applying `K6_DEPENDENCIES_MANIFEST` defaults. Automatic resolution can use the recorded constraints when rerunning the archive.

### Extension pseudo-version constraints

(1.8.0)

If a manifest specifies a Go pseudo-version such as `v0.0.0+sha` or `v0.0.0-timestamp-sha`, automatic extension resolution reuses the running binary when it already satisfies the constraint.

## Extension commands and completion

### Extension subcommands

(1.5.0)

Extensions can register custom CLI commands under `k6 x`. For example, a binary with an extension that registers `my-tool` exposes the following command.

```bash
k6 x my-tool --help
```

### Automatic provisioning for extension subcommands

(1.7.0)

When `k6 x` invokes a supported extension subcommand missing from the current binary, k6 provisions a binary with the extension and runs the command.

```bash
k6 x httpbin
```

### Extension subcommand discovery

(2.1.0)

Run `k6 x` to list built-in subcommands and those advertised by the official and community extension registry. Running it caches the catalog for network-free tab completion.

### Extension shell completion

(2.0.0)

After a fully typed extension subcommand such as `k6 x docs`, shell completion delegates to the cached extension binary for extension-specific flags and subcommands. A cache miss ends completion immediately.

### Host version for provisioned subcommands

(2.0.0)

Provisioned `k6 x` subcommands receive the calling k6 binary's version in `K6_PROVISION_HOST_VERSION`.

## Writing and using extensions

### Go module path for extensions

(2.0.0)

Update Go dependencies and imports from `go.k6.io/k6` to `go.k6.io/k6/v2` when targeting k6 v2. For example, import `go.k6.io/k6/v2/js/modules` to register a JavaScript extension.

### JSON serialization for Go extensions

(2.0.0)

k6 removed the easyjson-generated `MarshalJSON` and `UnmarshalJSON` methods from affected public Go types. Use `encoding/json` via `json.Marshal(value)` and `json.Unmarshal(data, &value)`.

### Go-to-JavaScript conversion in extensions

(2026-11-grafana-k6-release-notes)

Sobek now converts nil slices to `null` or `undefined`, and `Runtime.ToValue()` dereferences one pointer level. Return a non-nil empty slice when the JavaScript API should return `[]`, and dereference additional pointer levels before conversion.

### Official DNS extension

(1.4.0)

Import `k6/x/dns` to perform `A` and `AAAA` lookups using a system or custom resolver. Automatic extension resolution provisions it in k6 OSS and k6 Cloud.

```javascript
import dns from 'k6/x/dns';

export default function () {
  const answer = dns.resolve('example.com', { recordType: 'A' });
  console.log(answer.records.map(({ address }) => address));
}
```

### DNS resolver access for extensions

(1.5.0)

Extensions can use k6's DNS resolver and inherit its configured `hosts` overrides, custom DNS servers, and cache settings.

### Extension usage reporting

(2.2.0)

The anonymous usage report now includes the Go module path, version, and type of registry-listed extensions actually used as `k6/x/` imports, outputs, or `k6 x` subcommands. Private and unlisted extensions are excluded, and `--no-usage-report` disables the report.

## Installation, toolchains, and container images

### WinGet support

(1.4.0)

k6 now supports Windows installation through WinGet.

### Numeric container user

(1.1.0)

The k6 container image now defaults to UID `12345`. Kubernetes can verify `runAsNonRoot: true` using the image's default UID, so the pod can omit `runAsUser`.

### Floating major-version Docker tags

(2.0.0)

Docker `:latest` follows the newest stable major line. Use a floating tag such as `:v1` to receive updates within that major line.

### Go build requirement

(1.4.0)

Building k6 now requires Go 1.24 or newer.

### Go build requirement

(1.7.0)

Building k6 now requires Go 1.25 or newer. The default Go version for builds is 1.26.

### Go build requirement

(2026-09-grafana-k6-release-notes)

Building k6 v2.3.0 requires Go 1.26.0 or later.

### Go toolchain for v1.8.2 source builds

(2026-10-grafana-k6-release-notes)

The k6 `v1.8.2` source specifies `toolchain go1.25.13` in `go.mod`.

### v2.4.0 Docker images

(2026-11-grafana-k6-release-notes)

The Docker build image uses Go 1.27.3 and the runtime image uses Alpine 3.24.2.

## Security dependency updates

### Security dependency updates on the v1 line

(2026-10-grafana-k6-release-notes)

Upgrade to k6 `v1.8.2` to pick up gRPC `v1.83.2`, `golang.org/x/net` `v0.60.0`, `golang.org/x/crypto` `v0.56.0`, and OpenTelemetry OTLP trace exporters (`otlptrace`, `otlptracegrpc`, and `otlptracehttp`) at `v1.45.0`.

### Security dependency updates

(2026-11-grafana-k6-release-notes)

k6 v2.4.0 and v1.8.3 ship `golang.org/x/net` v0.62.0 with security fixes. v1.8.3 also ships `github.com/klauspost/compress` v1.20.4.
