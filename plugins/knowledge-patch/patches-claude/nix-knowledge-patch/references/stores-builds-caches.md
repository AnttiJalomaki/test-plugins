# Stores, Builds, Transports, and Caches

Release and source-batch labels give the context of each item. More specific versions and state-version conditions are retained in the text.

- [Build directories, builders, hooks, and results](#build-directories-builders-hooks-and-results)
- [Store registration, garbage collection, and daemon access](#store-registration-garbage-collection-and-daemon-access)
- [Binary cache contents, metadata, signing, and compression](#binary-cache-contents-metadata-signing-and-compression)
- [S3 authentication, addressing, and uploads](#s3-authentication-addressing-and-uploads)
- [HTTP, SSH, TLS, and download behavior](#http-ssh-tls-and-download-behavior)
- [Content addressing and build traces](#content-addressing-and-build-traces)
- [Sandboxing and operating-system integration](#sandboxing-and-operating-system-integration)

## Build directories, builders, hooks, and results

### Build cleanup after abrupt termination (source: 2.34.0-update-2)

When root builds directly in a local store with build users, killing the parent Nix process with `SIGKILL` now terminates the child build processes.

### Build hook configuration (source: 2.34.0-update-2)

Nix now honors `build-hook` in `nix.conf`, so a hook configured there is used for builds.

### Build hook shutdown (2.35.2)

Nix sends `SIGTERM` when stopping the configured `build-hook`, so custom hooks can trap it to clean up.

### Cancelled builds in build results (source: 2.34.0-update-2)

With `--keep-going` off, a build failure cancels other in-progress builds. Callers of `buildPathsWithResults`, including `nix flake check`, now avoid reporting those cancellations as failures with empty messages.

### Concurrent post-build hooks (2.35.2)

`post-build-hook` instances can run concurrently up to `max-jobs`. Make custom hooks safe to run in parallel. Dependent builds start after the prerequisite hook finishes.

### Detected core counts in build environments (2.31.0)

With `build-cores = 0`, Nix now passes the detected number of available CPU cores to builders in `NIX_BUILD_CORES`. Build scripts can use that count directly.

### External derivation builders (2.32.0)

The experimental `external-builders` setting lets Nix delegate derivations for specified system types to helper programs, such as a helper that runs builds under QEMU.

### Recursive Nix builds (source: 2.32.0-update-2)

Builds using the experimental `recursive-nix` feature can invoke Nix from their builders again.

### Remote builds from applications using `libnixstore` (2.25.0)

Applications that link `libnixstore` and use remote builders must put the `nix` executable on `PATH` or set `build-hook` explicitly. The Perl bindings also removed `getBinDir`.

### Temporary build directory default (2.30.0)

`build-dir` now defaults to `$NIX_STATE_DIR/builds`, normally `/nix/var/nix/builds`. If you relied on `$TMPDIR` or `/tmp` for build storage, set `build-dir` explicitly in `nix.conf`.

### Temporary build directory names (2.32.0)

Temporary directories under `build-dir` now have names independent of the derivation. Treat the names as opaque in scripts that inspect build directories.

### TLS verification for build-time URL fetches (2.25.0)

The build-time fetcher `builtin:fetchurl`, exposed as `<nix/fetchurl.nix>`, now verifies TLS certificates. Fetches from HTTPS servers with invalid certificates fail.

## Store registration, garbage collection, and daemon access

### Automatic store optimisation on Darwin (source: 2.32.0-update-2)

The 2.32 series fixes intermittent temporary hard-link creation failures with `auto-optimise-store` on Darwin.

### Collect dead paths in one closure (2.35.2)

Run `nix store delete --recursive --skip-alive "$store_path"` to collect only dead paths in the argument's closure. Add `--also-referrers` to include eligible referrers of paths in that closure. `--skip-live` is an alias for `--skip-alive`. The `keep-outputs` and `keep-derivations` settings no longer govern explicit deletion commands.

### Create garbage-collection roots with `nix copy` (2.26.0)

Use `--profile` to point a profile at the copied top-level store path or `--out-link` to create symlinks to the copied top-level paths. This protects the paths from concurrent garbage collection between copying and creating a root.

```sh
nix copy --from ssh://server --profile /nix/var/nix/profiles/system "$path"
```

### Daemon protocol minimum (2.32.0)

The daemon worker protocol now requires version 18 or later on both sides. Upgrade clients and daemons older than Nix 2.0 before connecting them to Nix 2.32.

### Durable store-path registration (2.25.0)

Enable `fsync-store-paths` to flush new store paths to disk before Nix registers them as valid, reducing the risk of store corruption after a crash or power loss. The setting defaults to `false`.

```ini
fsync-store-paths = true
```

### Garbage collection of partly writable local stores (2.34.0)

Enable the local-store setting `ignore-gc-delete-failure` to warn and continue when garbage collection cannot delete a path. This requires the `local-overlay-store` experimental feature.

### Garbage-collection dry-run counts (2.34.0)

`nix store gc --dry-run` and `nix-collect-garbage --dry-run` report how many paths they would free.

### Host-store inputs with a chroot store (2.27.0)

When using a chroot store, the evaluator can read paths from both the host and chroot `/nix/store`. This also restores `builtins.path` and `builtins.filterSource` behavior with chroot stores.

### Invalid parent directory diagnostics (source: 2.32.0-update-2)

When a parent directory is world-writable or a symlink, Nix's error message names the offending path component.

### Invalid store paths in daemon queries (source: 2.34.0-update-2)

The daemon handles invalid store paths in `QueryPathInfo` requests without throwing an exception.

### Logical store directory with remote evaluation (2.34.0)

Nix 2.34.2 fixes evaluation that accesses the logical store directory, typically `/nix/store`, when the evaluation store uses `ssh-ng://`.

### Per-client download settings in the daemon (2.34.0)

Nix 2.34.1 applies libcurl-related settings such as `netrc-file`, `http-connections`, and `ssl-cert-file` from clients in `trusted-users`.

### Per-store daemon sockets (2.35.2)

A chroot store's daemon socket defaults to the store's own state directory, for example `/foo/bar/nix/var/nix/daemon-socket/socket` for `nix-daemon --store /foo/bar`. To serve at the previous global location, pass `--socket-path "$NIX_STATE_DIR/daemon-socket/socket"` to `nix daemon` and connect clients with `--store "unix://$NIX_STATE_DIR/daemon-socket/socket"`.

### Reading missing derivations (source: 2.32.0-update-2)

Nix handles attempts to read missing derivations without crashing.

### Runtime garbage-collection roots over a socket (2.34.0)

Run `nix store roots-daemon` and set `use-roots-daemon` on the store to discover runtime roots over a Unix socket when the main daemon lacks `CAP_SYS_PTRACE` for scanning `/proc`. This requires the `local-overlay-store` experimental feature.

### Sandboxed daemon in an unprivileged user namespace (2.34.0)

On Linux, `libexec/nix-nswrapper` runs the daemon with full sandboxing as an unprivileged user, using build user IDs and group IDs allocated in `/etc/subuid` and `/etc/subgid`. The NixOS module exposes `nix.daemonUser` and `nix.daemonGroup` for this setup.

### Special characters in local store URLs (2.34.0)

Store URLs using `file://` and `local://` now preserve special characters in filesystem paths. For example, `file:///tmp/a+b` uses the directory `/tmp/a+b`.

## Binary cache contents, metadata, signing, and compression

### Cache lifetime for `/nix-cache-info` (2.34.0)

Set `narinfo-cache-meta-ttl` to the number of seconds to cache `/nix-cache-info` locally. The default is seven days, and `nix store info --refresh` can refresh that metadata on demand.

### Client certificates for HTTPS substituters (2.34.0)

Set `tls-certificate` and `tls-private-key` on a substituter URL to authenticate with the client certificate and private key.

```ini
substituters = https://substituter.invalid?tls-certificate=/path/to/cert.pem&tls-private-key=/path/to/key.pem
```

### Compression for HTTP binary cache metadata (2.32.0)

Set `narinfo-compression`, `ls-compression`, and `log-compression` on the HTTP store URL to compress `.narinfo`, `.ls`, and build logs, respectively. Clients use the HTTP `Content-Encoding` header to decompress the files.

```sh
nix copy --to 'http://cache.example.com?narinfo-compression=gzip&ls-compression=gzip' "$store_path"
nix store copy-log --to 'http://cache.example.com?log-compression=br' "$store_path"
```

### HTTP substituter connection timeout (2.29.0)

The default `connect-timeout` is now five seconds, so an unreachable HTTP cache can fail sooner. Set the timeout in seconds in `nix.conf` if the cache needs longer to connect.

```ini
connect-timeout = 15
```

### Multiple signing keys in store URLs (2.29.0)

Use the `secret-keys` store URL parameter with a comma-separated list of key files to sign paths with multiple keys during a binary cache key rotation.

```sh
nix copy --to 'file:///tmp/store?secret-keys=/tmp/key1,/tmp/key2' \
  "$(nix build --print-out-paths nixpkgs#hello)"
```

### Parallel zstd compression on binary caches (2.35.2)

With `compression=zstd`, the store setting `parallel-compression` now defaults to `true`. Nix writes zstd-compressed NARs as independent 16 MiB frames readable by existing Nix and zstd tools. Add `parallel-compression=false` to the store URL to opt out of parallel compression.

### Signature checks when archiving flakes (2.30.0)

`nix flake archive` now accepts `--no-check-sigs` when copying flake sources to a store.

```sh
nix flake archive --to ssh://builder --no-check-sigs .
```

### Substituter lookups stop after a hit (source: 2.32.0-update-2)

Once a substituter returns a successful result, Nix skips the remaining substituters for that lookup.

### Substitution for hash-pinned fetches (2.32.0)

The legacy `builtins.fetchTarball` and `builtins.fetchurl` can again fetch a matching store path from a substituter when given an expected hash.

### Substitution from caches with incomplete closures (2.30.0)

Nix no longer combines builds of missing dependencies with downloads of the paths that depend on them from a cache with an incomplete closure. If a binary cache overlays a backing cache, list both in `substituters` so Nix can fetch the full closure.

## S3 authentication, addressing, and uploads

### Fetch a specific S3 object version (2.33.0)

Add `versionId` to an S3 object URL to fetch a specific version from a bucket with versioning enabled.

```text
s3://my-bucket/source.tar.gz?region=us-east-1&versionId=abc123def456
```

### HTTP keep-alive during S3 uploads (2.34.0)

Nix 2.34.2 reverts the HTTP keep-alive change introduced in 2.34.0 after stale reused connections caused S3 upload failures.

### Interruptible S3 cache uploads (source: 2.29.0-update-2)

You can now interrupt an in-progress upload to an S3 binary cache.

### S3 authentication in static builds (2.34.0)

Static builds now support S3 authentication through the `libstore:s3-aws-auth` Meson option.

### S3 binary-cache addressing (2.34.0)

The S3 store option `addressing-style` defaults to `auto`, which selects virtual-hosted URLs for standard S3 endpoints and path-style URLs for custom endpoints or bucket names containing dots. Set `path` to force path-style addressing or `virtual` to force virtual-hosted addressing for a bucket without dots.

```text
s3://my-bucket?region=us-east-1&addressing-style=path
```

### S3 cache build dependencies (2.33.0)

For S3 support, build Nix with curl 7.75.0 or later. Include `aws-crt-cpp` to access authenticated buckets. Builds without it can still use public buckets that require no authentication.

### S3 cache storage class (2.33.0)

Set `storage-class` on an S3 store URL to select the class for both regular and multipart uploads. If the parameter is omitted, uploads use the bucket's default storage class.

```sh
nix copy --to 's3://my-bucket?storage-class=INTELLIGENT_TIERING' "$store_path"
```

### S3 credentials in container workloads (2.34.0)

Nix 2.34.2 restores STS WebIdentity (`AWS_WEB_IDENTITY_TOKEN_FILE`, `AWS_ROLE_ARN`, `AWS_ROLE_SESSION_NAME`) and ECS container credentials (`AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` or `AWS_CONTAINER_CREDENTIALS_FULL_URI`) for S3 caches. The lookup order is environment, SSO, profile, WebIdentity, and then ECS if container credential variables are set or IMDS otherwise.

### S3 multipart uploads (2.33.0)

Enable `multipart-upload` on the store URL to split uploads above `multipart-threshold`, which defaults to 100 MiB. `multipart-chunk-size` defaults to 5 MiB and must be at least that large. The old `buffer-size` setting is an alias for `multipart-chunk-size`.

```sh
nix copy --to 's3://my-bucket?multipart-upload=true' "$store_path"
```

### STS credentials for S3 binary caches (2.29.0)

S3 binary caches support STS-backed credentials from an SSO profile. Authenticate with `aws sso login` before using the profile to access the cache.

### STS region fallback for S3 caches (2.35.2)

For STS WebIdentity authentication, the S3 cache URL's `region` parameter supplies the STS endpoint region when neither `AWS_REGION` nor `AWS_DEFAULT_REGION` is set.

## HTTP, SSH, TLS, and download behavior

### Download buffer default (source: 2.33.0-update-2)

`download-buffer-size` now defaults to 1 MiB. Nix pauses a download when its consumer falls behind, so you can remove overrides added to silence the full-buffer warning.

### Download sockets close when executing commands (source: 2.27.0-update-2)

Nix marks its curl download sockets close-on-exec. This prevents programs launched through `nix shell` from inheriting those sockets and keeping download connections open indefinitely.

### Explicit ports in SSH store URLs (2.31.0)

Use `ssh://builder@host.example.org:2222` in `--store` or a remote builder configuration to select the SSH port directly. Both `ssh://` and `ssh-ng://` support the syntax, with brackets around IPv6 addresses such as `ssh-ng://[2001:db8::1]:2222`.

### File-transfer retry policy (2.35.2)

Downloads and uploads use exponential backoff with full jitter, honor `Retry-After`, and use the longer rate-limit delay for both HTTP 429 and 503. Set `filetransfer-retry-delay`, `filetransfer-retry-delay-rate-limited`, `filetransfer-retry-max-delay`, `filetransfer-retry-jitter` and `filetransfer-retry-attempts` in `nix.conf`. The old `download-attempts` is an alias for the new attempts setting.
Override timing or attempts for a particular substituter with the URL parameters `retry-delay`, `retry-delay-rate-limited`, `retry-max-delay` and `retry-attempts`, for example `s3://my-cache?retry-attempts=8`.

### HTTP authentication errors from binary caches (2.35.2)

HTTP 401 and 407 from a cache now surface as authentication failures. The missing-object workaround for unlistable S3 buckets applies only to HTTP 403.

### HTTP content encodings and libcurl requirements (2.34.0)

HTTP downloads now accept `deflate` and `x-gzip` and drop support for `xz` and `bzip2` in `Content-Encoding`. The build defaults to requiring libcurl 8.17.0 or later, and packagers should enable libcurl support for the encodings their servers use, including `br`, `zstd`, and `gzip`.

### HTTP/3 transfers (2.35.2)

Set `http3 = true` in `nix.conf` or pass `--http3` to try QUIC for binary caches and other HTTP(S) sources. The default is off, and enabling it requires a libcurl build with HTTP/3 support. Nix falls back to HTTP/2 or HTTP/1.1 when the server does not advertise QUIC.

### IPv6 zone identifiers in URLs (2.31.0)

Encode the percent sign before an IPv6 zone identifier as `%25` in Nix URLs. For example, use `ssh://[fe80::1%2518]` for the scoped address `fe80::1%18`.

### Retry delay for HTTP 429 (source: 2.29.0-update-2)

The retry delay for HTTP 429 (Too Many Requests) during Nix downloads increased from 0.25 seconds to one minute.

### Shell-style quoting in `NIX_SSHOPTS` (2.26.0)

Nix now honors quotes and spaces in `NIX_SSHOPTS`, so SSH options such as a proxy command can contain spaces within one argument.

```sh
export NIX_SSHOPTS='-o ProxyCommand="ssh -W %h:%p bastion.example.org"'
```

## Content addressing and build traces

### Binary-cache build-trace format (2.35.2)

Nix now records traces only for resolved derivations and uses those entries to resolve the others. Cache entries live at `build-trace-v2/<drvName>/<outputName>.doi`, with nested `key` and `value` objects. The path fields are store-path basenames and `dependentRealisations` is removed.

```json
{
  "key": { "drvPath": "abc...-foo.drv", "outputName": "out" },
  "value": { "outPath": "xyz...-foo", "signatures": [] }
}
```

### Content-addressed build-trace keys and CLI (2.35.2)

For experimental `ca-derivations`, a build trace entry is now keyed by the derivation store path and output name, for example `/nix/store/abc…-foo.drv^out`. Use `nix store build-trace` in place of `nix realisation`. Daemon and nix-serve protocol support for the new format is gated by a protocol feature flag.

### Self-referential content addresses (2.35.2)

Nix again hashes the positions of self-references in NARs. Content-addressed paths produced for those NARs by `ca-derivations` or `nix store make-content-addressed` differ from those produced by Nix 2.17 through 2.34.

### SHA-256 for Git-hashed store objects (2.31.0)

The experimental Git hashing mode for store objects now accepts SHA-256 alongside SHA-1.

## Sandboxing and operating-system integration

### Extended attribute listing in the Linux sandbox (2.35.2)

Inside the Linux sandbox, `listxattr`, `llistxattr` and `flistxattr` return `ENOTSUP`. Build tools that probe extended attribute support with these calls, such as `mkfs.ubifs`, see extended attributes as unsupported.

### FreeBSD installation and build sandbox (2.35.2)

The traditional installer now supports `x86_64-freebsd`, with jail-based build sandboxing enabled by default in the FreeBSD build. Use the shell installer on FreeBSD while support in the beta Rust installer is pending.

### Open-file limits on macOS (2.34.0)

At startup, Nix raises its soft open-file limit to the hard limit.

### Sandboxed DNS on macOS (source: 2.32.0-update-2)

On macOS, curl builds that use c-ares can resolve DNS inside the Nix sandbox again.
