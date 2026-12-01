# Migration, SDK, Plugins, and Compatibility

## Plugins and post-renderers

### WebAssembly plugins and migration

Helm 4 supports WebAssembly-based plugins and runs post-renderers through the
plugin system. Migrate Helm 3 post-renderer integrations to Helm 4 plugins
(4.2.3 batch).

### Plugin verification

Helm 4.2 enforces the presence of provenance when plugin verification applies
and hardens plugin version path handling (4.2.3 batch).

## Go SDK integration

Helm 4 changes public Go SDK APIs and adds support for multiple chart API
versions. The SDK uses Go's `slog` for structured logging in applications that
embed Helm (4.2.3 batch).

Helm 4 supports Kubernetes server-side apply. In Helm 4.2, SDK actions use the
same server-side apply defaults as their CLI counterparts (4.2.3 batch).

## Platform binaries

Helm 4.2 publishes official Linux `loong64` binaries. The 4.2.3 archive is
`helm-v4.2.3-linux-loong64.tar.gz`.

## Kubernetes compatibility

Helm 4 supports the minor version it was compiled against and the preceding
three minors. Newer Kubernetes minors fall outside the compatibility guarantee
(4.2.3 batch).

| Helm | Kubernetes client libraries | Supported cluster window |
| --- | --- | --- |
| Helm 4.2.x | Kubernetes 1.36 | Kubernetes 1.33.x through 1.36.x |
| Helm 4.3.x | Helm 4.3.0 uses Kubernetes 1.37 | Kubernetes 1.34.x through 1.37.x |

Helm 3.22.0 also uses Kubernetes 1.37 client libraries. The Helm 4.3.0 and
3.22.0 client-library updates and the Helm 4.3.x window are from batch
`2026-09-helm-helm-release-notes`.

## Maintenance and the Helm 3 transition

### Helm 4 patch maintenance

The project maintains a release branch for the latest minor release and
cherry-picks applicable fixes based on severity and feasibility (4.2.3 batch).

### Helm 3 support cutoffs

The Helm 3 transition policy set July 8, 2026 as the bug-fix cutoff and
November 11, 2026 as the security-fix cutoff. Feature backports during the
transition are limited to Kubernetes client updates that enable support for
newer Kubernetes versions (4.2.3 batch).

### Final Helm 3 minor series

Helm 3.22 is the final Helm 3 minor release series
(batch `2026-09-helm-helm-release-notes`).
