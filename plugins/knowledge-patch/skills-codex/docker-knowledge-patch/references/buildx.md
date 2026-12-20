# Buildx, Bake, Imagetools, and Builders

## CLI changes and builder operation

### Builder alias commands are deprecated
Version boundary: Deprecated in 0.30.0

The `docker buildx install` and `docker buildx uninstall` commands are deprecated. Invoke `docker buildx` directly.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Remote builder response timeout
Version boundary: Added in 0.32.0

Many Buildx commands accept `--timeout` to set how long they wait for a remote builder to respond.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Persistent storage for Kubernetes builders
Version boundary: Added in 0.34.0

When persistent storage is configured, the Kubernetes driver deploys the builder as a StatefulSet with a persistent volume claim.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.34.0>

### Builder disconnects in `dial-stdio`
Version boundary: Changed in 0.34.0

`docker buildx dial-stdio` exits when its connection to the builder closes.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.34.0>

### WSL GPU library mounts
Version boundary: Changed in 0.34.0

Buildx mounts WSL libraries for GPU devices only on local endpoints using the `docker-container` driver.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.34.0>

### Kubernetes driver builds after remote exec ends
Version boundary: Changed in 0.36.0

Builds using the Kubernetes driver no longer hang indefinitely when the remote exec stream ends.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Explicit builder platform assignments
Version boundary: Changed in Buildx v0.39.0

Builds use explicitly configured worker platform assignments in preference to automatically detected platforms.

Source: <https://docs.docker.com/build/release-notes/>

## Bake variables, overrides, and scheduling

### Bake variables on the command line
Version boundary: Added in 0.31.0

Use `docker buildx bake --var` to set a Bake variable directly. This example sets `TAG` when the Bake file declares that variable.

```sh
docker buildx bake --var TAG=1.2.3
```

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Optional Bake environment lookups
Version boundary: Added in 0.31.0

Bake can disable host environment lookups so that host environment variables do not supply Bake variable values.

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Semantic version comparison in Bake
Version boundary: Added in 0.31.0

Bake expressions can use the standard-library function `semvercmp` to compare semantic versions.

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Timestamp functions in Bake
Version boundary: Added in 0.33.0

Bake expressions can format timestamps with `formattimestamp` and parse Unix timestamps with `unixtimestampparse`.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Bake secret source overrides
Version boundary: Added in 0.36.0

Bake can override the source of a declared build secret.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Bake entitlements in raw JSON mode
Version boundary: Changed in Buildx v0.37.2

Bake rejects ungranted entitlements with `--progress=rawjson`. Grant any required privileges explicitly with `--allow`.

Source: <https://docs.docker.com/build/release-notes/>

### Bake read approval for implicit secrets and OCI layouts
Version boundary: Changed in Buildx v0.37.2

Bake requires `fs.read` approval for secret files selected through implicit `id` fallback and for local OCI layout named contexts.

Source: <https://docs.docker.com/build/release-notes/>

### Bake job scheduling
Version boundary: Added in Buildx v0.38.0

Use `docker buildx bake --jobs 2` (or `-j 2`) to limit parallel jobs. The `defer-error` mode delays cancellation of failed jobs, and `defer-output` waits for all jobs to finish before exporting results. Compose v5.7.0 passes its `--parallel` limit to Bake as `--jobs`.

Source: <https://docs.docker.com/build/release-notes/>
Source: <https://docs.docker.com/compose/releases/release-notes/>

### Bake override keys and empty arrays
Version boundary: Changed in Buildx v0.38.0

Bake `--set` overrides now use singular keys. Pass an empty value to clear an array override, for example `docker buildx bake --set 'app.platform=' app` for an existing `app` target.

Source: <https://docs.docker.com/build/release-notes/>

## Build contexts and remote credentials

### Scoped Docker credential configurations
Version boundary: Added in 0.31.0

Buildx can load Docker credential configurations scoped to specific repositories or scopes.

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Docker Hub credential fallback
Version boundary: Changed in 0.31.0

Builds that pull from Docker Hardened Images (`dhi.io`) or Docker Scout registries automatically fall back to Docker Hub credentials if no registry-specific credentials are found.

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### At signs in OCI layout paths
Version boundary: Changed in 0.31.0

Builds can use OCI layout paths containing a literal `@` in the path.

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Git credentials for Bake remotes
Version boundary: Changed in 0.32.0

When a Bake build uses Git remotes on multiple hosts, it selects the Git auth token for the corresponding host.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Named contexts shared across projects
Version boundary: Changed in 0.32.0

With Dockerfile frontend 1.22 or later, identically named build contexts in different projects keep their copy destinations separate.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Local subdirectory contexts in remote Bake builds
Version boundary: Changed in 0.32.0

Remote Bake builds use the correct parent directory when copying local subdirectories used as named contexts.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Named context URLs in Bake request metadata
Version boundary: Added in 0.32.0

Bake request metadata records the original URLs of named contexts sent as build inputs.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Git context subdirectories in remote Bake
Version boundary: Changed in 0.33.0

Remote Bake builds preserve subdirectory paths in Git contexts.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Proxy build argument override casing
Version boundary: Changed in 0.33.0

Buildx recognizes proxy build argument overrides even when the argument names use different casing.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Windows paths in local OCI layouts
Version boundary: Changed in 0.34.0

Buildx handles Windows paths in local OCI layout definitions.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.34.0>

### Bake file-relative paths
Version boundary: Added in 0.36.0

Set `BUILDX_BAKE_FILE_RELATIVE_PATHS=true` to let Bake resolve files relative to the Bake file's directory. The usual base for these paths is the current working directory.

```sh
BUILDX_BAKE_FILE_RELATIVE_PATHS=true docker buildx bake -f builds/docker-bake.hcl
```

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Git advice controls
Version boundary: Added in Buildx v0.38.0

Use `BUILDKIT_GIT_ADVICE` to control BuildKit Git advice output and `BUILDX_BAKE_GIT_ADVICE` to control advice for Bake's Git operations.

Source: <https://docs.docker.com/build/release-notes/>

### Zstandard build contexts
Version boundary: Added in Buildx v0.38.0

Buildx accepts Zstandard-compressed archives as build contexts, for example `docker buildx build - < context.tar.zst`.

Source: <https://docs.docker.com/build/release-notes/>

## Source policies

### Experimental Rego source policies
Version boundary: Added in 0.31.0

Experimental Rego source policies load only for builds with a local context in this release, and both Build and Bake automatically load a matching policy file such as `app.Dockerfile.rego` for `app.Dockerfile`. Use `docker buildx build --policy` or the Bake target's `policy` key to provide additional policy configuration, and use `docker buildx policy eval` and `docker buildx policy test` when developing policies.

```sh
docker buildx build -f app.Dockerfile .
```

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Rego policies for remote build sources
Version boundary: Added in 0.32.0

Rego policies can validate builds that use remote Git or HTTP sources.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Sigstore attestations for HTTP sources
Version boundary: Added in 0.32.0

Rego policy built-ins can validate signed Sigstore bundle attestations for HTTP source artifacts. Attestations can also be fetched automatically through the GitHub API.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Image provenance in Rego policies
Version boundary: Added in 0.32.0

With BuildKit v0.28 or later, Rego rules can validate specific attestation fields through `input.image.provenance` and access provenance materials as secondary policy inputs.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Policy violation diagnostics
Version boundary: Changed in 0.32.0

When a policy violation fails a build, the error identifies the failing step and shows the latest policy logs.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### PGP verification for HTTP sources in policies
Version boundary: Added in 0.33.0

During policy evaluation, use the `verify_http_pgp_signature` built-in to verify PGP signatures for HTTP sources.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Platform selection in policy evaluation
Version boundary: Added in 0.33.0

Use `--platform linux/arm64` with `docker buildx policy eval` to evaluate image sources for that platform.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Policy input from stdin
Version boundary: Added in 0.33.0

Pass `-f -` to `docker buildx policy eval` to read the policy from stdin.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Policy file flag rename
Version boundary: Deprecated in 0.33.0

The `docker buildx policy eval` flag for a policy file is now `--file`. The previous `--filename` flag is deprecated.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Opt-in verification for build pipeline images
Version boundary: Added in 0.34.0

Opt in through `BUILDX_DEFAULT_POLICY` to verify that `docker/dockerfile`, its staging variant `docker/dockerfile-upstream`, and the SBOM scanner `docker/buildkit-syft-scanner` are authentic releases signed by `docker/github-builder` before builds use them. The Buildx maintainers intend to enable this policy by default in a future release.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.34.0>

### Global policy options in Bake
Version boundary: Added in 0.34.0

Use `docker buildx bake --policy` to set policy evaluation options for the entire Bake invocation.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.34.0>

### Source policies for build-step network requests
Version boundary: Added in 0.35.0

With BuildKit v0.31.0 or later, the opt-in exec proxy captures build-step network traffic so that `input.http` policy rules can control which requests `RUN` steps may make. To opt in for a build, its `Dockerfile.rego` source policy must return `caps: { "exec.proxy": true }` in the evaluation decision, or you can opt in for an entire builder when creating it.

```sh
docker buildx create --buildkitd-flags '--proxy-network'
```

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.35.0>

### BuildKit release image verification
Version boundary: Added in 0.36.0

The default source policy can verify the authenticity of BuildKit release images when you create a `docker-container` builder with `docker buildx create`.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Source policy expressions
Version boundary: Added in 0.36.0

Source policies support the `array.flatten` built-in and OPA template strings.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Local source policy files on Windows
Version boundary: Changed in 0.36.0

Source policies on Windows now load local files correctly.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Host matching in build source policies
Version boundary: Changed in Buildx v0.38.0 for HTTP and v0.39.0 for Git

HTTP host values passed to build policies are normalized. For Git, policies must match the host after normalization of case, internationalized names, trailing dots, and default ports.

Source: <https://docs.docker.com/build/release-notes/>

## Build outputs, resources, and provenance

### Tar exporter creates parent directories
Version boundary: Changed in 0.30.0

The tar exporter creates missing parent directories for its output file.

```sh
docker buildx build --output type=tar,dest=out/artifacts/rootfs.tar .
```

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### GitHub Actions payload in build provenance
Version boundary: Added in 0.30.0

Set `provenance-add-gha=true` on a `docker-container` builder to include the GitHub Actions payload in build provenance.

```sh
docker buildx create --driver docker-container --driver-opt=provenance-add-gha=true
```

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Push exports skip image-store unpacking
Version boundary: Changed in 0.31.0

When creating images in the Docker image store, exports initialized with `--push` or `-o type=registry` skip unpacking.

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Replace local export destinations
Version boundary: Added in 0.35.0

Set `mode=delete` on a local output in `docker buildx build` or `docker buildx bake` to replace the entire destination directory with the build result. The destination must be a subdirectory of the working directory unless you pass `--allow=buildx.local.delete` or confirm the action in the TUI. Multi-platform exports in this mode require BuildKit v0.31.0 or later.

```sh
docker buildx build --output type=local,dest=./out,mode=delete .
```

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.35.0>

### CPU and memory limits for builds
Version boundary: Added in 0.35.0

Set CPU and memory limits with `docker buildx build --resource` or the `resource` key in a Bake target. Both require BuildKit v0.31.0 or later and Dockerfile v1.25.0 or later.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.35.0>

### Image ID files with containerd-backed Docker drivers
Version boundary: Changed in 0.36.0

The Docker driver now correctly writes the image ID file requested with `--iidfile` when backed by containerd.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Rebuild from recorded provenance
Version boundary: Added in Buildx v0.38.0

The experimental `docker buildx replay build` command can rebuild a historical build from provenance recorded for a distributed artifact or Docker image.

Source: <https://docs.docker.com/build/release-notes/>

## Imagetools

### Attestations and signatures in imagetools
Version boundary: Changed in 0.30.0

When creating a new image, `docker buildx imagetools create` preserves attestation manifests and any Cosign-based manifest signatures.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Imagetools output metadata
Version boundary: Added in 0.32.0

Use `docker buildx imagetools create --metadata-file` to record properties of the resulting image, including its descriptor and digest.

```sh
docker buildx imagetools create --metadata-file metadata.json --tag example.com/team/app:latest example.com/team/app:build
```

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### Imagetools registry credentials
Version boundary: Added in 0.32.0

Imagetools supports scoped registry credentials and automatic credential fallback for Docker Hardened Images registries.

Source: <https://github.com/docker/buildx/releases/tag/v0.32.0>

### OCI layouts in Imagetools
Version boundary: Added in 0.33.0

`docker buildx imagetools inspect` and `docker buildx imagetools create` accept OCI layout paths as sources. `create` can also write to an OCI layout and can mix layout paths with registry references.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

### Imagetools descriptor validation
Version boundary: Changed in 0.36.0

Imagetools applies additional validation to descriptor inputs loaded from files.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>

### Image index annotation targets
Version boundary: Changed in Buildx v0.39.0

`docker buildx imagetools create` applies annotations without a target type to the image index, for example `--annotation 'org.opencontainers.image.title=Example'`. It reports unsupported annotation targets.

Source: <https://docs.docker.com/build/release-notes/>

## Debug builds with DAP

### DAP stepping and breakpoint verification
Version boundary: Changed in 0.30.0

The debugger honors breakpoints during next, step-in, and step-out requests. It verifies breakpoints when `stopOnEntry` is set.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Terminal requests in standalone DAP mode
Version boundary: Added in 0.30.0

Standalone `docker buildx dap` supports the `runInTerminal` reverse request.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### DAP response when clearing breakpoints
Version boundary: Changed in 0.30.0

The `setBreakpoints` response stops sending `null` when the client clears breakpoints.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### Debugging Dockerfile COPY instructions
Version boundary: Changed in 0.30.0

The debugger pauses on a `COPY` line when a file is missing. The debugger's `exec` command works while suspended on a `COPY` line.

Source: <https://github.com/docker/buildx/releases/tag/v0.30.0>

### General availability of the DAP debugger
Version boundary: Changed in 0.33.0

The Debug Adapter Protocol (DAP) debugger is generally available and can run without the experimental features flag.

Source: <https://docs.docker.com/docker/buildx/releases/tag/v0.33.0>

## Verify release artifacts

### Signed Buildx release artifacts
Version boundary: Added in 0.31.0

Buildx release artifacts built using Docker GitHub Builder are signed starting with this release.

Source: <https://github.com/docker/buildx/releases/tag/v0.31.0>

### Windows release binary signing
Version boundary: Changed in 0.36.0

Buildx release binaries for Windows are now code-signed, matching the macOS release binaries.

Source: <https://github.com/docker/buildx/releases/tag/v0.36.0>
