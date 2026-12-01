# Deployment, Containers, Native Output, and UI

## Container publishing

### Console container publishing

*Source: `10.0`.*

Console projects can run `dotnet publish /t:PublishContainer` with container support enabled by default. To override format selection based on the base image and target architectures, set `<ContainerImageFormat>OCI</ContainerImageFormat>` or use `Docker` as the value.

### Local container runtimes

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

*Source: `net-and-c-dotnet-whats-new-current`.*

SDK container publishing checks `wslc` on Windows and `container` on macOS before Docker and Podman. Podman supports multi-architecture builds through SDK container publishing.

### Reproducible container image digests

*Source: `2026-12-net-and-c-documentation`.*

Set `SOURCE_DATE_EPOCH` when publishing containers with the SDK to produce reproducible image digests.

## Blazor browser refresh

### Browser refresh for static Blazor pages

*Source: `2026-12-net-and-c-documentation`.*

`dotnet watch` automatically refreshes the browser for statically server-rendered Blazor pages that use WebAssembly or Auto interactivity.
