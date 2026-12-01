# Migration, SDK, Plugins, and Compatibility

## Post-renderer migration and WebAssembly plugins

Helm 4 supports WebAssembly-based plugins and runs post-renderers through the
plugin system. Migrate Helm 3 post-renderer integrations to Helm 4 plugins.
(Batch `4.2.3`.)

## Go SDK migration

Helm 4 changes public Go SDK APIs and adds support for multiple chart API
versions. The SDK uses Go's `slog` for structured logging in applications that
embed Helm. (Batch `4.2.3`.)

In Helm 4.2, SDK actions use the same server-side apply defaults as their CLI
counterparts. (Batch `4.2.3`.)

## Plugin verification

Helm 4.2 enforces the presence of provenance when plugin verification applies
and hardens plugin version path handling. (Batch `4.2.3`.)

## Linux loong64 binaries

Helm 4.2 publishes official Linux `loong64` binaries. The 4.2.3 archive is
`helm-v4.2.3-linux-loong64.tar.gz`. (Batch `4.2.3`.)

## Kubernetes compatibility

Helm 4 supports the minor version it was compiled against and the preceding
three minors. Newer Kubernetes minors fall outside the compatibility
guarantee. (Batch `4.2.3`.)

| Helm | Kubernetes client libraries | Supported cluster versions | Attribution |
| --- | --- | --- | --- |
| 4.2.x | 1.36 | 1.33.x through 1.36.x | `4.2.3` |
| 4.3.x | 4.3.0 uses 1.37 | 1.34.x through 1.37.x | `2026-09-helm-helm-release-notes` |

Helm 3.22.0 also uses Kubernetes 1.37 client libraries.
(Batch `2026-09-helm-helm-release-notes`.)

## Release maintenance and Helm 3 transition

The project maintains a release branch for the latest minor release and
cherry-picks applicable fixes based on severity and feasibility.
(Batch `4.2.3`.)

The Helm 3 transition policy set July 8, 2026 as the bug-fix cutoff and
November 11, 2026 as the security-fix cutoff. Feature backports during the
transition are limited to Kubernetes client updates that enable support for
newer Kubernetes versions. (Batch `4.2.3`.)

Helm 3.22 is the final Helm 3 minor release series.
(Batch `2026-09-helm-helm-release-notes`.)
