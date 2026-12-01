# BuildKit and Dockerfile Frontend

## Frontend selection, ADD, COPY, and lint

### Bundled Dockerfile frontend (BuildKit 0.28.0 notes)

BuildKit bundles Dockerfile frontend 1.22.0 for builds that use the built-in frontend.

### Pinning the upstream Dockerfile frontend (Dockerfile frontend 1.22.0 notes)

Use this syntax directive on the first line of the Dockerfile to select upstream frontend 1.22.0 explicitly.

```dockerfile
# syntax=docker.io/docker/dockerfile-upstream:1.22.0
```

### Dockerfile ADD on filesystems without xattrs (Engine/CLI 26.0.0 notes)

`ADD` can unpack an archive containing extended attributes onto a filesystem that cannot store them. The destination files on that filesystem omit those attributes.

### Copy checks respect negated ignore patterns (Dockerfile frontend 1.22.0 notes)

The copy lint check now respects `!` patterns in `.dockerignore` that re-include files. Copying a re-included file no longer produces an ignored-file warning. [#6534](https://github.com/moby/buildkit/pull/6534)

### Secret lint matching for build arguments and environment variables (Dockerfile frontend 1.22.0 notes)

The `SecretsUsedInArgOrEnv` check uses revised matching conditions for `ARG` and `ENV` names, so upgrading can change which declarations trigger warnings. [#6501](https://github.com/moby/buildkit/pull/6501)

### Invalid `.dockerignore` patterns in 0.28.1 (BuildKit 0.28.0 notes)

Starting in 0.28.1, invalid `.dockerignore` patterns no longer cause a panic during `COPY`.

## Provenance and source verification

### SLSA v1.0 provenance by default (BuildKit 0.28.0 notes)

Exported provenance now uses the SLSA v1.0 format by default. Set the provenance attestation's `version` attribute to select SLSA v0.2 for consumers that still require it.

### Provenance through source metadata (BuildKit 0.28.0 notes)

Request image provenance attestations directly through a source metadata request.

### Provenance invocation key casing (BuildKit 0.28.0 notes)

Case-sensitive provenance JSON readers must look for `InvocationId` in new attestations and accept `InvocationID` when reading older attestations.

### Raw blob sources in LLB (BuildKit 0.28.0 notes)

Use `docker-image+blob://` for raw blobs in image registries and `oci-layout+blob://` for raw blobs in OCI layouts. Both are LLB source identifier schemes.

### Custom checksums for HTTP sources (BuildKit 0.28.0 notes)

LLB HTTP sources can request checksums using algorithms other than the default SHA-256. A checksum request can also specify a suffix.

### PGP verification for HTTP sources (BuildKit 0.28.0 notes)

LLB can verify HTTP sources using PGP signatures, extending signature verification to downloaded artifacts.

### Combined PGP public keys (BuildKit 0.28.0 notes)

PGP signature verification accepts combined public keys when defining the required signer.

## Deployment and command support

### Deployments without a dedicated cgroup namespace (BuildKit 0.28.0 notes)

BuildKit can run in environments without a dedicated cgroup namespace, including Kubernetes deployments that share the host cgroup namespace.

### Bash completion for `buildctl` (BuildKit 0.28.0 notes)

`buildctl` now supports Bash completion.

### BuildKit on Windows (Engine/CLI 27.0.1 notes)

The CLI can use BuildKit on Windows when the daemon advertises support.

## Git sources and custom frontend security

### Git source path validation in 0.28.1 (BuildKit 0.28.0 notes)

BuildKit 0.28.1 tightens validation of Git source `#ref:subdir` fragments to keep file access within the checked-out repository. [GHSA-4vrq-3vrq-g6gg](https://github.com/moby/buildkit/security/advisories/GHSA-4vrq-3vrq-g6gg)

### Custom frontend write isolation in 0.28.1 (BuildKit 0.28.0 notes)

BuildKit 0.28.1 fixes a vulnerability that let untrusted custom frontends write outside the BuildKit state directory. [GHSA-4c29-8rgm-jvjj](https://github.com/moby/buildkit/security/advisories/GHSA-4c29-8rgm-jvjj)
