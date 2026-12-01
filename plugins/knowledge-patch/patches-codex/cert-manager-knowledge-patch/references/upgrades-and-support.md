# Upgrades and Support

## Distribution and support policy

### OperatorHub packages end at v1.16.5

*Source batches: `1.17`.*

v1.16.5 was the last cert-manager release published to OperatorHub, including OpenShift OperatorHub. Installing v1.17 requires another distribution channel.

### Upstream support windows

*Source batches: `support-lifecycle`.*

Each cert-manager minor branch is supported at least until its second successor ships. Only the latest patch of each supported branch receives upstream support. Support for 1.20 ends when 1.22 ships, support for 1.21 ends when 1.23 ships, and 1.19 reached end of life on July 8, 2026.

### Patch backports

*Source batches: `support-lifecycle`.*

Security fixes get immediate patch releases on the two latest branches. Fixes for regressions and upgrade blockers usually get prompt backports to supported branches, while long-standing fixes that pose a stability risk may wait for a future release.

### Commercial long-term support

*Source batches: `support-lifecycle`.*

Upstream updates end at the branch's end of life. Commercial 1.17 LTS extends support through February 3, 2027. [Commercial LTS release details](https://docs.venafi.cloud/vaas/k8s-components/c-cm-releases/#cert-manager-long-term-support-lts-releases)

## Platform compatibility

### Kubernetes and OpenShift compatibility

*Source batches: `support-lifecycle`; `supported-releases`.*

| cert-manager | Kubernetes | OpenShift |
| --- | --- | --- |
| 1.17 and 1.18 | 1.29–1.33 | 4.16–4.20 |
| 1.19 | 1.31–1.35 | 4.18–4.20 |
| 1.20 | 1.32–1.35 | 4.19–4.21 |
| 1.21 | 1.33–1.36 | 4.20–4.22 |
| 1.22 | To be determined | To be determined |

The older-branch ranges are published for upgrades from those branches. [Older release compatibility](https://cert-manager.io/docs/releases/#old-cert-manager-releases)

### Regular Kubernetes testing

*Source batches: `support-lifecycle`.*

The full Kubernetes ranges listed for 1.20 and 1.21 receive regular end-to-end testing. Maintainers still respond to and fix reported bugs on Kubernetes versions listed as supported without regular testing.

### OpenShift Extended Update Support

*Source batches: `support-lifecycle`.*

Cert-manager bases OpenShift 4 compatibility on the bundled Kubernetes version and treats Extended Update Support (EUS) as a separate distribution. An older EUS release can leave cert-manager's support range before that OpenShift release reaches end of life.

## DNS cache security

### Controller DNS cache denial-of-service fixes

*Source batches: `1.18-update-2`; `1.19-update-2`.*

v1.18.5 fixes a controller crash when caching a DNS response with records in an unexpected order. On the v1.19 branch, upgrade to v1.19.3 or later for this controller DNS cache fix, `GHSA-gx3x-vq4p-mhhv`. [Security advisory](https://github.com/cert-manager/cert-manager/security/advisories/GHSA-gx3x-vq4p-mhhv)

## Go and dependency security updates

### Go security fix in v1.18.6

*Source batches: `1.18-update-2`.*

Upgrade to v1.18.6 for the Go fix for `CVE-2025-68121`. [Release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.18/#v1186)

### Go and OpenTelemetry security fixes in v1.19.4

*Source batches: `1.19-update-2`.*

Use v1.19.4 or later for the Go fix for `CVE-2025-68121` and the OpenTelemetry SDK fix for `GO-2026-4394`. [Release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.19/#v1194)

### Go and dependency security updates

*Source batches: `1.19.5`.*

Upgrade to v1.19.5 or later on the v1.19 branch for fixes to reported vulnerabilities in Go and its dependencies. This release uses Go 1.25.9. [Release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.19.5)

### Go and dependency security updates

*Source batches: `1.19.6`.*

Upgrade to v1.19.6 or later on the v1.19 branch for the Go 1.25.11 fixes for `CVE-2026-27145`, `CVE-2026-42504`, and `CVE-2026-42507`. This release also includes the Go 1.25.10 security fixes and accompanying dependency updates. [Release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.19.6)

### Go security fixes in v1.20 releases

*Source batches: `1.20-update-2`.*

v1.20.0 includes the Go 1.25.5 fixes for `CVE-2025-61727` and `CVE-2025-61729`. v1.20.3 includes the Go 1.26.4 fixes for `CVE-2026-27145`, `CVE-2026-42504`, and `CVE-2026-42507`. [v1.20.0 release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.20/#v1200) · [v1.20.3 release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.20/#v1203)

### Go and dependency security updates

*Source batches: `1.20.2`.*

Use v1.20.2 or later on the v1.20 branch for the security updates delivered by Go 1.26.2 and the accompanying Go dependency fixes. [v1.20.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.2)

### Dependency security fixes in v1.21.1

*Source batches: `1.21-update-2`.*

v1.21.1 includes security fixes in `golang.org/x/text` v0.40.0, `google.golang.org/grpc` v1.82.1, `github.com/google/cel-go` v0.29.0, and `go.opentelemetry.io/otel` v1.44.0. [v1.21.1 release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.21/#v1211)

### Security patch versions

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

Use v1.20.4 or v1.21.2 or later on the corresponding branch for these Go and dependency security updates. Both releases use `google.golang.org/grpc` v1.83.2. [v1.20.4 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.4) · [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

## Scanner findings, trust stores, and source builds

### Scanner findings on the 1.20 branch

*Source batches: `2026-09-cert-manager-cert-manager-release-notes`.*

The v1.20.4 release notes classify the remaining `golang.org/x/crypto` findings `CVE-2026-56855`, `CVE-2026-78662`, and `GO-2026-5932` as inapplicable to cert-manager. For environments that require a clean scan, the release notes recommend the 1.21 branch, which uses `golang.org/x/crypto` v0.56.0. [v1.20.4 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.4)

### v1.20.5 HTTP/2 fixes and scanner findings

*Source batches: `2026-10-cert-manager-cert-manager-release-notes`.*

v1.20.5 fixes five HTTP/2 vulnerabilities reported as reachable in v1.20.4 and updates `golang.org/x/crypto` to v0.57.0 to resolve the two previous SSH scanner findings. Scanners can still report `GO-2026-5932` for the unused, unmaintained `golang.org/x/crypto/openpgp` package. [v1.20.5 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.5)

### CA trust changes in v1.20.5 and v1.21.3

*Source batches: `2026-10-cert-manager-cert-manager-release-notes`.*

Both releases remove `emSign ECC Root CA - G3` from the base image trust store and use Go 1.26.10, whose `crypto/x509` rejects chains through the compromised intermediates. v1.20.5 moves its base images to Debian 13 and also drops the `AAA Certificate Services` root. [v1.20.5 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.5) · [v1.21.3 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.3)

### Go 1.26 minimum for v1.20 source builds

*Source batches: `2026-10-cert-manager-cert-manager-release-notes`.*

Starting with v1.20.5, the `go` directive is `1.26`, so building cert-manager 1.20 from source or importing it as a Go module requires Go 1.26 or later. [v1.20.5 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.5)
