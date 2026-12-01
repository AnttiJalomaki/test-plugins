# Buildx, Bake, Imagetools, and Builders

## Command migrations, export behavior, and release artifacts

### Builder alias commands deprecated (Buildx 0.30.0 notes)

`docker buildx install` and `docker buildx uninstall` are deprecated. Invoke Buildx directly with commands such as `docker buildx build` in scripts that relied on the `docker builder` aliases.

### OCI artifact defaults in 0.36.1 (Buildx 0.36.0 notes)

Set `BUILDX_NO_DEFAULT_OCI_ARTIFACT` to make the image exporter default to `oci-artifact=false`. An explicit `oci-artifact` option takes precedence.

```sh
BUILDX_NO_DEFAULT_OCI_ARTIFACT=true docker buildx build --output type=image,name=example/app:latest .
```

### Signed release artifacts (Buildx 0.31.0 notes)

Buildx starts publishing signed release artifacts in 0.31.0, enabling signature verification for downloaded artifacts.

### Windows release code signing (Buildx 0.36.0 notes)

Buildx release binaries for Windows are now code-signed.

### Tar export destination directories (Buildx 0.30.0 notes)

The tar exporter creates missing parent directories for its output file.

```sh
docker buildx build --output type=tar,dest=out/artifacts/rootfs.tar .
```

### Replace local export contents (Buildx 0.35.0 notes)

Set `mode=delete` on a local output in Build or Bake to replace the destination contents with the build result, deleting files absent from the export. Destinations outside a subdirectory of the working directory require `--allow=buildx.local.delete` or confirmation in the terminal UI, and multi-platform exports in this mode require BuildKit 0.31.0 or later.

```sh
docker buildx build --output type=local,dest=./out,mode=delete .
```

### Registry exports skip local unpacking (Buildx 0.31.0 notes)

Exporting to the Docker image store with `--push` or `-o type=registry` now skips unpacking the image layers into the local store.

### Image ID files with the containerd image store (Buildx 0.36.0 notes)

The `docker` driver writes the requested `--iidfile` when using the containerd image store.

## Source policies and verification

### Experimental Rego source policies (Buildx 0.31.0 notes)

Builds with a local context can enforce Rego source policies and automatically load a matching file such as `Dockerfile.rego` or `app.Dockerfile.rego`. Supply additional policy configuration through `build --policy` or a Bake target's `policy` key, and check policies with `buildx policy eval` and `buildx policy test`.

```sh
docker buildx build -f app.Dockerfile .
```

### Rego policies for remote build contexts (Buildx 0.32.0 notes)

Rego source policies can now validate builds whose context is a remote Git repository or HTTP source.

### Sigstore attestations for HTTP sources (Buildx 0.32.0 notes)

Rego policies can use built-ins to verify signed Sigstore bundle attestations for artifacts fetched over HTTP. Attestations can also be fetched automatically through the GitHub API. [#3657](https://github.com/docker/buildx/pull/3657)

### Image provenance in Rego policies (Buildx 0.32.0 notes)

With BuildKit 0.28 or later, use `input.image.provenance` to check individual fields in an image's provenance attestation. Policies can also access the attestation's materials as secondary inputs.

### Policy violation diagnostics (Buildx 0.32.0 notes)

When a policy violation stops a build, the error identifies the failing step and includes the last policy logs.

### PGP verification in Rego policies (Buildx 0.33.0 notes)

Use the `verify_http_pgp_signature` builtin in a Rego source policy to verify PGP signatures for artifacts fetched over HTTP.

### Policy evaluation flags (Buildx 0.33.0 notes)

Use `--platform` to select the platform for image sources evaluated by `docker buildx policy eval`. Use `-f -` to read the policy from stdin, and replace the deprecated `--filename` with `--file` in scripts.

```sh
docker buildx policy eval --platform linux/arm64 -f - "$IMAGE_SOURCE" < Dockerfile.rego
```

### Opt-in verification of build pipeline images (Buildx 0.34.0 notes)

Set `BUILDX_DEFAULT_POLICY` to opt in to signature verification before Buildx uses the `docker/dockerfile` and `docker/dockerfile-upstream` frontends or the `docker/buildkit-syft-scanner` image for SBOM generation. The policy checks that these images are authentic releases signed by `docker/github-builder`.

### BuildKit release image verification (Buildx 0.36.0 notes)

When enabled, the default source policy also verifies the authenticity of BuildKit release images used by `docker buildx create --driver docker-container`.

### Global Bake policy options (Buildx 0.34.0 notes)

Use `docker buildx bake --policy` to supply policy evaluation options for the entire Bake invocation.

### Network policy for build steps (Buildx 0.35.0 notes)

With BuildKit 0.31.0 or later, include `{"caps": {"exec.proxy": true}}` in the evaluation decision returned by `Dockerfile.rego` so its `input.http` policy rules can govern requests from `RUN` steps. To enable the proxy for an entire builder, pass `--buildkitd-flags '--proxy-network'` when creating it.

```sh
docker buildx create --driver docker-container --buildkitd-flags '--proxy-network'
```

### Arrays and template strings in source policies (Buildx 0.36.0 notes)

Rego source policies can use the `array.flatten` builtin and OPA template strings.

### Local source policy files on Windows (Buildx 0.36.0 notes)

Buildx can load local source policy files on Windows.

## Bake variables, paths, and build contexts

### Unset typed variables in Bake (Buildx 0.30.0 notes)

A typed Bake variable retains its declared type even when it has no value, so evaluating an unset variable no longer panics because its type was lost.

### Bake variable overrides (Buildx 0.31.0 notes)

Use `--var` to set a declared Bake variable for a single invocation.

```sh
docker buildx bake --var VERSION=1.2.3
```

### Bake environment lookup (Buildx 0.31.0 notes)

Bake can disable host environment lookups when resolving variables, making variable resolution independent of values exported by the caller.

### Semantic version comparison in Bake (Buildx 0.31.0 notes)

Use `semvercmp("1.10.0", "1.9.0")` in Bake HCL to compare strings by semantic version order.

### Bake timestamp functions (Buildx 0.33.0 notes)

Bake HCL adds `formattimestamp` for formatting timestamps and `unixtimestampparse` for parsing Unix timestamps.

### Paths relative to the Bake file (Buildx 0.36.0 notes)

Set `BUILDX_BAKE_FILE_RELATIVE_PATHS=true` to resolve relative paths from the Bake file's directory.

```sh
BUILDX_BAKE_FILE_RELATIVE_PATHS=true docker buildx bake -f config/docker-bake.hcl
```

### Bake secret source overrides (Buildx 0.36.0 notes)

Bake can override the source of a declared build secret while retaining its ID.

### Git authentication across Bake remotes (Buildx 0.32.0 notes)

Bake now selects the Git authentication token for the relevant remote when a build uses remotes on different hosts.

### Named build contexts across projects (Buildx 0.32.0 notes)

With Dockerfile frontend 1.22 or later, named contexts get distinct shared keys across projects. Projects can reuse a context name without overwriting each other's context destinations.

### Local subdirectory contexts in remote Bake builds (Buildx 0.32.0 notes)

Remote Bake builds now use the correct parent directory when copying a local subdirectory supplied as a named context.

### Subdirectory paths in remote Bake builds (Buildx 0.33.0 notes)

Remote Bake preserves subdirectory paths in Git contexts and resolves context contents consistently when a build context path selects a subdirectory.

### Named context URLs in Bake request metadata (Buildx 0.32.0 notes)

Bake records the original URLs of named contexts sent as build inputs in the request metadata.

### Proxy build argument overrides (Buildx 0.33.0 notes)

Buildx detects proxy build argument overrides case-insensitively.

## Registry credentials and Git authentication

### Scoped registry credential configuration (Buildx 0.31.0 notes)

Buildx can load separate client configurations for specific repositories or authentication scopes.

### Credential fallback for Hardened Images and Scout (Buildx 0.31.0 notes)

When pulling build images from Hardened Images (`dhi.io`) or Scout registries, Buildx falls back to Docker Hub credentials if it finds no registry-specific credentials.

### Registry authentication in Imagetools (Buildx 0.32.0 notes)

Imagetools now honors scoped registry credentials and uses the same automatic credential fallback for Hardened Images registries as build commands.

### Private Git build authentication in 0.32.1 (Buildx 0.32.0 notes)

Buildx 0.32.1 fixes an authentication failure that could occur when building directly from a private Git repository with secret credentials.

## Imagetools, OCI layouts, and provenance

### Attestations and signatures in image creation (Buildx 0.30.0 notes)

`docker buildx imagetools create` now preserves attestation manifests and existing Cosign signatures for the manifests it copies.

### Image creation metadata (Buildx 0.32.0 notes)

Use `docker buildx imagetools create --metadata-file` to write the resulting image descriptor and digest to a file for use in subsequent commands.

```sh
docker buildx imagetools create --metadata-file image-metadata.json \
  --tag registry.example.com/team/app:release registry.example.com/team/app:staging
```

### OCI layouts in Imagetools (Buildx 0.33.0 notes)

`docker buildx imagetools inspect` can read an image from a local OCI layout. `docker buildx imagetools create` accepts OCI layout paths as sources or destinations and can mix them with registry references.

### Descriptor file validation in Imagetools (Buildx 0.36.0 notes)

Imagetools applies stricter validation to descriptors loaded from files.

### OCI layout paths containing `@` (Buildx 0.31.0 notes)

Builds can use OCI layout paths containing a literal `@` character.

### GitHub Actions payload in build provenance (Buildx 0.30.0 notes)

Set `provenance-add-gha=true` on a `docker-container` builder to include the GitHub Actions payload in build provenance.

```sh
docker buildx create --name ci --driver docker-container --driver-opt=provenance-add-gha=true
```

## Builders, resource limits, and drivers

### CPU and memory limits for builds (Buildx 0.35.0 notes)

Use `--resource` with `docker buildx build` or the `resource` key in a Bake target to set CPU and memory limits. This requires BuildKit 0.31.0 or later and Dockerfile frontend 1.25.0 or later.

### Remote builder response timeouts (Buildx 0.32.0 notes)

Use `--timeout` on supported Buildx commands to set how long the client waits for responses from remote builders. [#3665](https://github.com/docker/buildx/pull/3665)

### Persistent storage for Kubernetes builders (Buildx 0.34.0 notes)

With persistent storage configured, the Kubernetes driver deploys the builder as a StatefulSet backed by a persistent volume claim.

### Kubernetes build stream termination (Buildx 0.36.0 notes)

The Kubernetes driver stops waiting for a build when its remote exec stream ends.

### WSL GPU library mounts (Buildx 0.34.0 notes)

Buildx mounts WSL libraries for GPU devices only on local endpoints using the `docker-container` driver.

### Removing broken builders (Buildx 0.36.0 notes)

Use `docker buildx rm` to remove a builder even if the instance is broken.

## Debugging builds

### Generally available DAP debugger (Buildx 0.33.0 notes)

Run `docker buildx dap` with experimental features disabled. The Debug Adapter Protocol debugger is generally available.

### Debugger stepping and breakpoint verification (Buildx 0.30.0 notes)

Debug Adapter Protocol (DAP) requests for step over (`next`), step in, and step out now respect breakpoints. Breakpoint verification also runs when `stopOnEntry` is enabled.

### Terminal requests in standalone debugging (Buildx 0.30.0 notes)

When `docker buildx dap` runs in standalone mode, it can send a `runInTerminal` reverse request to the DAP client.

### Debugger response when clearing breakpoints (Buildx 0.30.0 notes)

Clearing breakpoints with `setBreakpoints` now returns an empty breakpoint list.

### Debugger inputs and exec on COPY (Buildx 0.30.0 notes)

The debugger executes all inputs for the current instruction when it suspends on a line. The debugger's `exec` command now works while suspended on a `COPY` instruction.

### Debugger pause on missing COPY files (Buildx 0.30.0 notes)

The debugger pauses at the `COPY` instruction when a source file is missing.

## Dockerfile argument overrides

### Empty `BUILDKIT_SYNTAX` overrides (Buildx 0.33.0 notes)

Buildx accepts an explicitly empty `BUILDKIT_SYNTAX` build argument override.

```sh
docker buildx build --build-arg BUILDKIT_SYNTAX= .
```
