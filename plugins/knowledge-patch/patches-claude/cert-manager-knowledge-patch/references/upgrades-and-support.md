# Upgrades and Support

## Distribution and platform support

### OperatorHub packages end at v1.16.5

*Attribution: 1.17.*

v1.16.5 was the last cert-manager release published to OperatorHub, including OpenShift OperatorHub. Installing v1.17 requires another distribution channel.

### Upstream support windows

*Attribution: support-lifecycle.*

Each cert-manager minor branch is supported at least until its second successor ships. Only the latest patch of each supported branch receives upstream support. Support for 1.20 ends when 1.22 ships, support for 1.21 ends when 1.23 ships, and 1.19 reached end of life on July 8, 2026.

### Kubernetes and OpenShift compatibility

*Attribution: support-lifecycle.*

- cert-manager 1.21 supports Kubernetes 1.33–1.36 and OpenShift 4.20–4.22.
- cert-manager 1.20 supports Kubernetes 1.32–1.35 and OpenShift 4.19–4.21.

The published support matrix leaves the Kubernetes and OpenShift ranges for 1.22 to be determined.

### Kubernetes and OpenShift compatibility for older branches

*Attribution: supported-releases.*

For upgrades from older branches, the published compatibility ranges for cert-manager 1.17 and 1.18 are Kubernetes 1.29–1.33 and OpenShift 4.16–4.20. For cert-manager 1.19, the ranges are Kubernetes 1.31–1.35 and OpenShift 4.18–4.20. [Older release compatibility](https://cert-manager.io/docs/releases/#old-cert-manager-releases)

### Regular Kubernetes testing

*Attribution: support-lifecycle.*

The full Kubernetes ranges listed for 1.20 and 1.21 receive regular end-to-end testing. Maintainers still respond to and fix reported bugs on Kubernetes versions listed as supported without regular testing.

### OpenShift Extended Update Support

*Attribution: support-lifecycle.*

Cert-manager bases OpenShift 4 compatibility on the bundled Kubernetes version and treats Extended Update Support (EUS) as a separate distribution. An older EUS release can leave cert-manager's support range before that OpenShift release reaches end of life.

### Commercial long-term support

*Attribution: support-lifecycle.*

Upstream updates end at the branch's end of life. Commercial 1.17 LTS extends support through February 3, 2027. [Commercial LTS release details](https://docs.venafi.cloud/vaas/k8s-components/c-cm-releases/#cert-manager-long-term-support-lts-releases)

## Backports and security patch selection

### Patch backports

*Attribution: support-lifecycle.*

Security fixes get immediate patch releases on the two latest branches. Fixes for regressions and upgrade blockers usually get prompt backports to supported branches, while long-standing fixes that pose a stability risk may wait for a future release.

### Controller DNS cache denial-of-service fixes

*Attribution: 1.18-update-2.*

v1.18.5 fixes a controller crash when caching a DNS response with records in an unexpected order. [Security advisory](https://github.com/cert-manager/cert-manager/security/advisories/GHSA-gx3x-vq4p-mhhv)

*Attribution: 1.19-update-2.*

Upgrade to v1.19.3 or later for the controller DNS cache fix for `GHSA-gx3x-vq4p-mhhv`. [Security advisory](https://github.com/cert-manager/cert-manager/security/advisories/GHSA-gx3x-vq4p-mhhv)

### Go security fix in v1.18.6

*Attribution: 1.18-update-2.*

Upgrade to v1.18.6 for the Go fix for `CVE-2025-68121`. [Release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.18/#v1186)

### Go and OpenTelemetry security fixes in v1.19.4

*Attribution: 1.19-update-2.*

Use v1.19.4 or later for the Go fix for `CVE-2025-68121` and the OpenTelemetry SDK fix for `GO-2026-4394`. [Release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.19/#v1194)

### Go and dependency security updates on the 1.19 branch

*Attribution: 1.19.5.*

Upgrade to v1.19.5 or later on the v1.19 branch for fixes to reported vulnerabilities in Go and its dependencies. This release uses Go 1.25.9. [Release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.19.5)

*Attribution: 1.19.6.*

Upgrade to v1.19.6 or later on the v1.19 branch for the Go 1.25.11 fixes for `CVE-2026-27145`, `CVE-2026-42504`, and `CVE-2026-42507`. This release also includes the Go 1.25.10 security fixes and accompanying dependency updates. [Release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.19.6)

### Go and dependency security updates on the 1.20 branch

*Attribution: 1.20-update-2.*

v1.20.0 includes the Go 1.25.5 fixes for `CVE-2025-61727` and `CVE-2025-61729`. v1.20.3 includes the Go 1.26.4 fixes for `CVE-2026-27145`, `CVE-2026-42504`, and `CVE-2026-42507`. [v1.20.0 release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.20/#v1200) · [v1.20.3 release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.20/#v1203)

*Attribution: 1.20.2.*

Use v1.20.2 or later on the v1.20 branch for the security updates delivered by Go 1.26.2 and the accompanying Go dependency fixes. [v1.20.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.2)

### Dependency security fixes in v1.21.1

*Attribution: 1.21-update-2.*

v1.21.1 includes security fixes in `golang.org/x/text` v0.40.0, `google.golang.org/grpc` v1.82.1, `github.com/google/cel-go` v0.29.0, and `go.opentelemetry.io/otel` v1.44.0. [v1.21.1 release notes](https://cert-manager.io/docs/releases/release-notes/release-notes-1.21/#v1211)

### Security patch versions

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

Use v1.20.4 or v1.21.2 or later on the corresponding branch for these Go and dependency security updates. Both releases use `google.golang.org/grpc` v1.83.2. [v1.20.4 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.4) · [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### Scanner findings and HTTP/2 fixes on the 1.20 branch

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

The v1.20.4 release notes classify the remaining `golang.org/x/crypto` findings `CVE-2026-56855`, `CVE-2026-78662`, and `GO-2026-5932` as inapplicable to cert-manager. For environments that require a clean scan, the release notes recommend the 1.21 branch, which uses `golang.org/x/crypto` v0.56.0. [v1.20.4 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.4)

*Attribution: 2026-10-cert-manager-cert-manager-release-notes.*

v1.20.5 fixes five HTTP/2 vulnerabilities reported as reachable in v1.20.4 and updates `golang.org/x/crypto` to v0.57.0 to resolve the two previous SSH scanner findings. Scanners can still report `GO-2026-5932` for the unused, unmaintained `golang.org/x/crypto/openpgp` package. [v1.20.5 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.5)

## Building and importing the Go module

### Go 1.26 minimum for v1.20 source builds

*Attribution: 2026-10-cert-manager-cert-manager-release-notes.*

Starting with v1.20.5, the `go` directive is `1.26`, so building cert-manager 1.20 from source or importing it as a Go module requires Go 1.26 or later. [v1.20.5 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.20.5)
