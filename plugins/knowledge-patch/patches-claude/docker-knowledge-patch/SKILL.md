---
name: docker-knowledge-patch
description: Load for version-specific Docker Engine, Engine API, Go SDK, CLI, Compose, Buildx, BuildKit, and Dockerfile changes.
---

# Docker knowledge patch

## References

- [BuildKit and Dockerfile Frontend](references/buildkit-dockerfile.md)
- [Buildx, Bake, Imagetools, and Builders](references/buildx.md)
- [Docker Compose 5](references/compose.md)
- [Engine API Compatibility and Deprecations](references/engine-api.md)
- [Go SDK and Docker CLI Integration](references/go-sdk-cli.md)
- [Images, Manifests, Archives, and Registries](references/images-registry.md)
- [Networking, DNS, IPAM, and Firewalls](references/networking.md)
- [Engine Runtime, Daemon, and Platform](references/runtime.md)

## Breaking changes and deprecations

- Daemon options and plugins — [Daemon OOM score adjustment flag](references/runtime.md#daemon-oom-score-adjustment-flag), [Logentries logging driver](references/runtime.md#logentries-logging-driver), [CORS header deprecation](references/engine-api.md#daemon-cors-header-setting), [CORS header removal](references/engine-api.md#daemon-cors-header-setting-1), and [External graph-driver plugins](references/runtime.md#external-graph-driver-plugins).
- Engine upgrades — [MAC addresses on restart and upgrade](references/networking.md#mac-addresses-on-restart-and-upgrade), [Linux kernel ipset and downgrade cleanup](references/networking.md#linux-kernel-ipset-and-downgrade-cleanup), [Containerd image store on fresh installs](references/images-registry.md#containerd-image-store-on-fresh-installs), [Container open-file limits](references/runtime.md#container-open-file-limits), and [cgroup v1 support window](references/runtime.md#cgroup-v1-support-window).
- Engine API clients — [Minimum daemon API version](references/engine-api.md#minimum-daemon-api-version), [Top-level fields in container network inspection](references/engine-api.md#top-level-fields-in-container-network-inspection), [Legacy fields in the event stream](references/engine-api.md#legacy-fields-in-the-event-stream), [Legacy gRPC and session endpoints](references/engine-api.md#legacy-grpc-and-session-endpoints), and [OpenAPI 3.2 for the Engine API](references/engine-api.md#openapi-32-for-the-engine-api).
- Go SDK migrations — [Deprecated Go API type aliases](references/go-sdk-cli.md#deprecated-go-api-type-aliases), [Go SDK type moves](references/go-sdk-cli.md#go-sdk-type-moves), [Go SDK image inspect replacement](references/go-sdk-cli.md#go-sdk-image-inspect-replacement), [Go module migration](references/go-sdk-cli.md#go-module-migration), and [Go image transfer responses](references/go-sdk-cli.md#go-image-transfer-responses).
- Compose upgrades — [Internal builder removal](references/compose.md#internal-builder-removal), [Image digest reconciliation on upgrade](references/compose.md#image-digest-reconciliation-on-upgrade), [Removed Compose SDK hash helpers](references/compose.md#removed-compose-sdk-hash-helpers), and [Skip missing local images on Compose push](references/compose.md#skip-missing-local-images-on-compose-push).
- Buildx upgrades — [Builder alias commands are deprecated](references/buildx.md#builder-alias-commands-are-deprecated), [Policy file flag rename](references/buildx.md#policy-file-flag-rename), and [Bake override keys and empty arrays](references/buildx.md#bake-override-keys-and-empty-arrays).

## Common workflows

- Configure mounts and resources — [Mount an image or an image subdirectory](references/runtime.md#mount-an-image-or-an-image-subdirectory), [Image mounts no longer experimental](references/runtime.md#image-mounts-no-longer-experimental), [Nonrecursive bind mount option](references/runtime.md#nonrecursive-bind-mount-option), [Create missing bind-mount source directories](references/runtime.md#create-missing-bind-mount-source-directories), and [CPU and memory limits for builds](references/buildx.md#cpu-and-memory-limits-for-builds).
- Attach and route networks — [Multiple networks and per-network addresses on container creation](references/networking.md#multiple-networks-and-per-network-addresses-on-container-creation), [Default gateway priority for network attachments](references/networking.md#default-gateway-priority-for-network-attachments), [Per-interface sysctls must use endpoint options](references/networking.md#per-interface-sysctls-must-use-endpoint-options), [Routed gateway mode for bridge networks](references/networking.md#routed-gateway-mode-for-bridge-networks), and [Unprotected NAT and isolated bridge gateway modes](references/networking.md#unprotected-nat-and-isolated-bridge-gateway-modes).
- Transfer images — [Push a single platform from the containerd image store](references/images-registry.md#push-a-single-platform-from-the-containerd-image-store), [Platform selection for image load, save, and history](references/images-registry.md#platform-selection-for-image-load-save-and-history), [Multiple platforms in image save and load requests](references/engine-api.md#multiple-platforms-in-image-save-and-load-requests), and [Loopback registry defaults](references/images-registry.md#loopback-registry-defaults).
- Build and verify images — [Bake variables on the command line](references/buildx.md#bake-variables-on-the-command-line), [Bake job scheduling](references/buildx.md#bake-job-scheduling), [Rego policies for remote build sources](references/buildx.md#rego-policies-for-remote-build-sources), and [SLSA v1.0 provenance by default](references/buildkit-dockerfile.md#slsa-v10-provenance-by-default).
- Run and reconcile Compose workloads — [Workload reconciliation](references/compose.md#workload-reconciliation), [Manually triggered Compose jobs](references/compose.md#manually-triggered-compose-jobs), [Scheduled Compose jobs](references/compose.md#scheduled-compose-jobs), and [Compose readiness and completion across replicas](references/compose.md#compose-readiness-and-completion-across-replicas).
- Use Dockerfile labs instructions — [Remove inherited environment variables, labels, and volumes](references/buildkit-dockerfile.md#remove-inherited-environment-variables-labels-and-volumes) and [Reset inherited image configuration](references/buildkit-dockerfile.md#reset-inherited-image-configuration).
