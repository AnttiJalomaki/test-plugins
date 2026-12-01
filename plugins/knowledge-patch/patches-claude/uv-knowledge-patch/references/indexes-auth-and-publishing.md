# Indexes, Authentication, and Publishing

## Index configuration and package lookup

### Index lookup stops on authentication failures (0.6-0.8)

The default `first-index` strategy stops on HTTP 401 or 403, with a built-in 403 exception for `pytorch.org` indexes. Configure `ignore-error-codes` on an index whose missing packages return an otherwise terminal status.

```toml
[[tool.uv.index]]
name = "internal"
url = "https://packages.example.org/simple/"
ignore-error-codes = [403]
```

### Index configuration validation (0.9-0.10)

uv 0.10 accepts at most one index with `default = true` and requires a `name` on every index with `explicit = true`, so it can be referenced by name from `[tool.uv.sources]`.

### Preview index selection by name (0.12.5)

Enable `index-by-name` to pass a configured index's name to `--index` or `--default-index`. For an index configured with `name = "internal"`:

```sh
uv --preview sync --index internal
```

### Local index paths (0.12.5)

Relative package index paths in PEP 723 scripts and relative `--find-links` paths in requirements files resolve from the directory of the file that declares them. Flat indexes can point to local HTML files, and `uv add --index` preserves filesystem paths in `pyproject.toml`.

### Preview index-specific lock settings (0.11.32)

In `[[tool.uv.index]]`, `exclude-newer` can set a release cutoff for one index, and `hash-algorithm` selects the hash algorithm for that index when generating the lockfile.

```toml
[[tool.uv.index]]
name = "internal"
url = "https://packages.example.org/simple/"
exclude-newer = "2026-07-01T00:00:00Z"
hash-algorithm = "sha256"
```

### Per-package release cutoffs on individual indexes (2026-11-uv-release-notes)

The resolver honors `exclude-newer-package` set on an individual index when selecting releases from that index.

### Preview portable locks with proxy indexes (2026-11-uv-release-notes)

Proxy indexes support reversible artifact URLs so a lockfile generated through a proxy can also be used with the upstream indexes.

## Credentials and authentication helpers

### Keyring credentials are looked up by index URL (0.6-0.8)

Register credentials in the subprocess keyring under the index URL, since uv uses it as the lookup key. Setting `authenticate = "always"` on the index uses `keyring --mode creds` with the subprocess provider and fails if uv cannot obtain a password.

### Username selection for stored credentials (0.9-0.10)

When multiple stored credentials match a URL, uv 0.10 requires a username to select the account.

```sh
uv auth token --username foo example.com
```

### Unix plaintext credential permissions (2026-11-uv-release-notes)

uv restricts plaintext credential files on Unix to owner-only permissions.

### Preview Bazel credential helper (0.9-0.10)

Use `uv auth helper --protocol bazel` to expose uv's stored credentials through Bazel's credential-helper protocol.

## Certificate verification and connections

### System certificate verification (0.11.32)

Use `--system-certs` in place of `--native-tls`, or `UV_SYSTEM_CERTS` in place of `UV_NATIVE_TLS`. With system certificates enabled, uv delegates verification to the platform, so system policy such as CA constraints and revocation may change which chains are accepted. Empty `SSL_CERT_FILE` values are ignored.

### Explicit certificate overrides (0.12.5)

A nonempty `SSL_CERT_FILE` or `SSL_CERT_DIR` override stays in effect even when the path is unreadable or supplies no valid certificates. Supply valid certificates at the override path to restore verification with that trust source.

### TLS key exchange (0.12.5)

uv now prefers post-quantum key exchange for TLS connections.

### eMudhra certificate trust and managed Python (2026-10-uv-release-notes)

uv 0.13.4 removes the affected eMudhra/emSign root from its bundled trust store, and 0.13.5 rejects chains containing the compromised intermediate keys and provides updated managed CPython builds for 3.11 and later with patched pip and `ensurepip`. After upgrading uv, run `uv python upgrade`, update patch pins that keep environments on affected versions, and upgrade pip separately in existing virtual environments.

### Preview HTTP/2 keepalive (2026-11-uv-release-notes)

Enable `http2-keep-alive` to close unresponsive HTTP/2 connections while requests are active.

```sh
uv sync --preview-features http2-keep-alive
```

## Publishing distributions

### Publishing attestations (0.9-0.10)

`uv publish` collects and uploads PEP 740 attestations along with the distribution files.

### Publishing and Windows source builds (0.11.32)

`uv publish` uploads wheels before source distributions and supports Azure request signing. Building uv on x86-64 or i686 Windows uses NASM when available and falls back to prebuilt assembly otherwise.
