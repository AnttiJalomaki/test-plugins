# Configuration, networking, and cache

## Configuration files and precedence

### Configuration merging for programs and arguments
Version boundary: Changed in 1.86.0

When merging configuration, Cargo takes the higher-precedence program path and its arguments as a single value. Affected keys include `registry.credential-provider`, `registries.*.credential-provider`, `target.*.runner`, `host.runner`, `credential-alias.*`, and `doc.browser`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `--config` precedence for non-mergeable lists
Version boundary: Changed in 1.93.0

Non-mergeable list values passed via `--config` take precedence over environment variables. A nested non-mergeable list passed this way also replaces lower-priority values as a whole.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Optional configuration includes and path restrictions
Version boundary: Changed in 1.93.0

With unstable `-Zconfig-include`, set `optional = true` on an include entry to silently skip a missing file. Cargo rejects the single-string shorthand for `include` and glob or template syntax in `include.path`.

```toml
include = [{ path = "local.toml", optional = true }]
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable configuration includes
Version boundary: Changed in 1.94.0

The top-level `include` key can now load additional configuration files on stable Cargo. Drop `-Zconfig-include` when using it.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Include path resolution and precedence
Version boundary: unversioned, documented as of 2026-12-20

Include paths must end in `.toml` and are relative to the file containing `include`. Cargo loads includes recursively from left to right, with later files taking precedence over earlier ones, then merges the including file’s own settings at highest precedence.

```toml
include = ["defaults.toml", "team.toml"]
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Relative environment paths in included configuration
Version boundary: Changed in 1.97.0

When merging configuration through `include`, Cargo resolves relative `[env]` paths using the configuration file that supplied the value.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Relative paths in command-line configuration
Version boundary: unversioned, documented as of 2026-12-20

Cargo resolves relative paths supplied by environment variables or `--config KEY=VALUE` from the working directory. With `--config <path>`, the base for paths defined in the file is two levels up from the file itself, so `build.target-dir = "out"` in `./cfg/ci.toml` points to `./out`.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Environment variables and aliases

### Cargo home in configured environment variables
Version boundary: Changed in 1.69.0

Cargo rejects `CARGO_HOME` in the configuration file’s `[env]` table. Previously, a value there affected recursive Cargo calls while the original invocation ignored it.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Rustup variables in Cargo configuration
Version boundary: Changed in 1.71.0

Cargo rejects `RUSTUP_HOME` and `RUSTUP_TOOLCHAIN` in the configuration file’s `[env]` table.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Overriding built-in short aliases
Version boundary: unversioned, documented as of 2026-12-20

User aliases may override the built-in short aliases `b`, `r`, `t`, and `c`.

```toml
[alias]
b = "build --release"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Build jobs and dependency information

### Resetting configured build parallelism
Version boundary: Added in 1.72.0

Set `build.jobs` to `"default"` to restore Cargo’s default parallelism after an earlier configuration sets a job count.

```toml
[build]
jobs = "default"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Negative build job counts
Version boundary: unversioned, documented as of 2026-12-20

A negative `build.jobs` value is added to the number of logical CPUs to set the compiler process limit. For example, `build.jobs = -2` sets a limit of six on a machine with eight logical CPUs. The configured value should not be zero.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Relative paths in dependency information files
Version boundary: unversioned, documented as of 2026-12-20

`build.dep-info-basedir` strips a path prefix from dep-info file entries. Setting it to `"."` in `.cargo/config.toml` strips the parent of `.cargo` from paths that start there.

```toml
[build]
dep-info-basedir = "."
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Terminal output and progress

### Unicode terminal output configuration
Version boundary: Added in 1.78.0

Cargo detects whether it can render non-ASCII Unicode in its output. Set `term.unicode` in Cargo configuration to override detection.

```toml
[term]
unicode = false
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build progress in terminal emulators
Version boundary: Added in 1.87.0

Set `term.progress.term-integration` to send build progress to the terminal emulator through ANSI OSC 9;4 sequences. The terminal can display this progress in places such as the taskbar.

```toml
[term.progress]
term-integration = true
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default progress mode with a custom width
Version boundary: Changed in 1.87.0

`term.progress.when` can take its default value when you set `CARGO_TERM_PROGRESS_WIDTH` on its own.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Ghostty progress integration
Version boundary: Added in 1.92.0

Cargo's `OSC 9;4` terminal progress integration now supports Ghostty.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### iTerm progress detection
Version boundary: Changed in 1.95.0

With `term.progress.term-integration`, Cargo detects whether iTerm supports ANSI `OSC 9;4` progress sequences.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Ptyxis progress integration
Version boundary: Changed in 1.96.0

With `term.progress.term-integration` enabled, Cargo now detects terminal progress support in Ptyxis.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Git fetching and SSH known hosts

### Skipping Git dependency submodules
Version boundary: Changed in 1.63.0

Cargo skips fetching a submodule of a Git dependency if that submodule sets `update = none` in the dependency’s `.gitmodules`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git CLI fetching with bare repositories
Version boundary: Changed in 1.85.0

When `net.git-fetch-with-cli = true`, Cargo sets `GIT_DIR` so Git CLI fetching works with bare repositories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Git CLI fetch retries
Version boundary: Changed in 1.92.0

Cargo now retries `git fetch` failures when `net.git-fetch-with-cli = true`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Shallow fetches with the Git CLI
Version boundary: Added in 1.93.0

The unstable `-Zgit` feature supports shallow fetches when using the Git CLI backend (`net.git-fetch-with-cli = true`).

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### SSH known-hosts patterns
Version boundary: Added in 1.89.0

Cargo now supports `*` and `?` in SSH known-hosts host patterns, such as `git-?.example.com`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Negated SSH known-hosts patterns
Version boundary: Changed in 1.95.0

Cargo now parses negated host patterns in `net.known_hosts` correctly, so a known-hosts entry can exclude a host from a pattern match.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Reqwest Git backend for Cargo as a library
Version boundary: Added in 1.90.0

Applications that use Cargo as a library can now use `gix` with its `reqwest` backend.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## HTTP proxies and TLS

### HTTP proxy fallback order
Version boundary: unversioned, documented as of 2026-12-20

If Cargo’s `http.proxy` is unset, Cargo checks `http.proxy` in the global Git configuration before checking `HTTPS_PROXY` or `https_proxy` for HTTPS requests and `http_proxy` for HTTP requests.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### TLS certificates for HTTPS proxies
Version boundary: Added in 1.90.0

Set `http.proxy-cainfo` in Cargo configuration to use a CA certificate file for the proxy's TLS connection.

```toml
[http]
proxy-cainfo = "/path/to/proxy-ca.pem"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### TLS version bounds
Version boundary: unversioned, documented as of 2026-12-20

Cargo's `http.ssl-version` configuration can select a TLS version or set minimum and maximum versions.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Credentials and providers

### Credential file selection
Version boundary: Changed in 1.68

Cargo writes to `$CARGO_HOME/credentials.toml` by default. If that file and `$CARGO_HOME/credentials` both exist, Cargo reads and writes the extensionless file.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Credential provider arguments containing spaces
Version boundary: unversioned, documented as of 2026-12-20

Entries in `registry.global-credential-providers` split paths and arguments on spaces. For a path or argument containing spaces, define the provider as an array in `[credential-alias]` and reference the alias in the list. Providers later in the list take precedence.

```toml
[credential-alias]
local-store = ["/opt/Cargo Tools/credential-helper", "--store", "build jobs"]

[registry]
global-credential-providers = ["cargo:token", "local-store"]
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Dependency cache

### Dependency cache path changes
Version boundary: Changed in 1.85.0

Cargo switched to a cross-platform hash for dependency cache paths, changing their hash suffixes. Upgrading triggers fresh downloads of registry indexes and `.crate` archives and fresh clones of Git dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Automatic global-cache cleanup
Version boundary: Changed in 1.88.0

Automatic global-cache cleanup is now stable and removes network downloads after three months without access and files obtained locally after one month, skipping runs with `--offline` or `--frozen`. Only Cargo 1.78 and newer track cache access, so if you also use older versions, you can set `cache.auto-clean-frequency = "never"` to avoid re-downloading crates accessed exclusively by those versions.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Garbage-collection configuration
Version boundary: Changed in 1.88.0

For the unstable `-Zgc` feature, the configuration table moves from `[gc]` to `[cache]`. Low-level settings now go under `[cache.global-clean]`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
