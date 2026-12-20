---
name: docker-knowledge-patch
description: "Docker"
---

# Docker knowledge patch

Use this skill when upgrading Docker or checking which release a command, configuration setting, or API behavior applies to. Check the version boundary for the affected component.

## Reference index

- [BuildKit and Dockerfile Frontend](references/buildkit-dockerfile.md)
- [Buildx, Bake, Imagetools, and Builders](references/buildx.md)
- [Docker Compose 5](references/compose.md)
- [Engine API Compatibility and Deprecations](references/engine-api.md)
- [Go SDK and Docker CLI Integration](references/go-sdk-cli.md)
- [Images, Manifests, Archives, and Registries](references/images-registry.md)
- [Networking, DNS, IPAM, and Firewalls](references/networking.md)
- [Engine Runtime, Daemon, and Platform](references/runtime.md)

## Breaking changes and deprecations

- [Minimum daemon API version](references/engine-api.md#minimum-daemon-api-version), [OpenAPI 3.2 for the Engine API](references/engine-api.md#openapi-32-for-the-engine-api), and [network request and response fields](references/engine-api.md#network-request-and-response-fields)
- [Go module migration](references/go-sdk-cli.md#go-module-migration) and [Go SDK type moves](references/go-sdk-cli.md#go-sdk-type-moves)
- [Internal builder removal in Compose](references/compose.md#internal-builder-removal) and [removed Compose SDK hash helpers](references/compose.md#removed-compose-sdk-hash-helpers)
- [Nonrecursive bind mount option](references/runtime.md#nonrecursive-bind-mount-option) and [cgroup v1 support window](references/runtime.md#cgroup-v1-support-window)
- [Per-interface sysctls on network attachments](references/networking.md#per-interface-sysctls-on-network-attachments) and [environment variables from legacy links](references/networking.md#environment-variables-from-legacy-links)
- [Builder alias commands](references/buildx.md#builder-alias-commands-are-deprecated) and [policy file flag rename](references/buildx.md#policy-file-flag-rename)

## Common workflows

- [Build with Compose and Bake](references/compose.md#build-with-compose-and-bake), [set Bake overrides and scheduling](references/buildx.md#bake-variables-overrides-and-scheduling), and [check Dockerfile frontend changes](references/buildkit-dockerfile.md#dockerfile-frontend-and-linting)
- [Start, reconcile, and stop Compose services](references/compose.md#start-reconcile-and-stop-services), [run Compose jobs](references/compose.md#run-one-off-commands-and-jobs), and [check the Engine jobs extension](references/runtime.md#experimental-daemon-managed-jobs)
- [Attach containers to networks](references/networking.md#network-attachments-and-addresses), [configure bridge firewalls and published ports](references/networking.md#bridge-firewalls-gateway-modes-and-published-ports), and [check encrypted overlay behavior](references/networking.md#swarm-networking-and-encrypted-overlays)
- [Check containerd image store defaults](references/images-registry.md#containerd-image-store-defaults-and-storage) and [work with image transfers and registries](references/images-registry.md#image-pulls-pushes-and-registry-settings)
- [Configure container mounts and lifecycle](references/runtime.md#container-lifecycle-and-mounts) and [validate or reload the daemon configuration](references/runtime.md#daemon-setup-logging-and-reloads)
