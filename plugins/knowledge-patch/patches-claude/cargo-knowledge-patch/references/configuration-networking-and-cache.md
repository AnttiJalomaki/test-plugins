# Configuration, networking, and cache

## Configuration composition and path resolution

### Program values and non-mergeable lists

**Cargo 1.86.0.** When Cargo merges configuration layers, the higher-priority value replaces the entire program path and argument list for `registry.credential-provider`, `registries.*.credential-provider`, `target.*.runner`, `host.runner`, `credential-alias.*`, and `doc.browser`.

**Cargo 1.93.0.** For config lists that are replaced as a unit, `--config` now takes precedence over environment variables. Nested lists of this kind also replace the lower-priority value as a unit.

### Including configuration files

**Cargo 1.93.0.** With nightly `-Zconfig-include`, set `optional = true` on an include to skip it silently when the file is absent.

```toml
include = [{ path = "local.toml", optional = true }]
```

**Cargo 1.93.0.** With `-Zconfig-include`, use an array such as `include = ["common.toml"]` in place of the removed single-string shorthand. Include paths must be literal, without globs or templates.

**Cargo 1.94.0.** The top-level `include` key in Cargo configuration now works on stable Cargo. Drop `-Zconfig-include` from commands that use it.

Include paths must end in `.toml` and resolve relative to the file containing the `include` key. Cargo processes nested includes recursively, gives later entries in the array precedence over earlier ones, and merges the including file's own settings last.

Cargo 1.97 resolves a relative `[env]` path against the configuration file that defines the value when configurations are merged through `include`. It also normalizes `..` in included configuration paths. [#16957](https://github.com/rust-lang/cargo/pull/16957) [#16964](https://github.com/rust-lang/cargo/pull/16964)

### Paths in command-line configuration files

Cargo resolves config-relative paths in a file supplied with `--config <path>` from the directory two levels above the file. For example, `directory = "vendor"` for a directory source in `/project/.config/ci.toml` points to `/project/vendor`.

### Environment variable restrictions

Set `CARGO_HOME`, `RUSTUP_HOME`, and `RUSTUP_TOOLCHAIN` in the invoking environment. Cargo rejects `CARGO_HOME` in its `[env]` table since 1.69 and rejects the two rustup variables there since 1.71. [#11644](https://github.com/rust-lang/cargo/pull/11644) [#12101](https://github.com/rust-lang/cargo/pull/12101) [#12107](https://github.com/rust-lang/cargo/pull/12107)

### Build parallelism

Cargo 1.72 accepts `jobs = "default"` in `[build]` to reset a job count inherited from other configuration. Since Cargo 1.64, a negative CLI value such as `cargo build --jobs=-2` subtracts from the available CPU count. [#12222](https://github.com/rust-lang/cargo/pull/12222) [#10844](https://github.com/rust-lang/cargo/pull/10844)

```toml
[build]
jobs = "default"
```

Set `build.jobs` to a negative integer to subtract from the logical CPU count when setting the compiler process limit. On a machine with eight logical CPUs, this config allows six compiler processes.

```toml
[build]
jobs = -2
```

### Built-in short aliases

Cargo's `[alias]` configuration can replace its built-in short aliases `b`, `r`, `t`, and `c`. [#6259](https://github.com/rust-lang/cargo/pull/6259)

```toml
[alias]
c = "check --all-targets"
```

## Network transfers and TLS

### HTTPS proxy certificates

**Cargo 1.90.0.** Use `http.proxy-cainfo` in Cargo configuration to set the CA certificate bundle Cargo uses to verify an HTTPS proxy.

```toml
[http]
proxy-cainfo = "/path/to/proxy-ca.pem"
```

### TLS version bounds

Set `http.ssl-version.min` and `http.ssl-version.max` in Cargo configuration to bound the TLS versions Cargo can negotiate. [#7308](https://github.com/rust-lang/cargo/pull/7308)

```toml
[http.ssl-version]
min = "tlsv1.2"
max = "tlsv1.3"
```

### HTTP retries and slow transfer limits

**Cargo 1.89.0.** Cargo honors the registry's `Retry-After` header on HTTP 429 responses when scheduling retries.

Cargo aborts and retries a transfer when its average speed stays below `http.low-speed-limit` for `http.timeout` seconds. The defaults are 10 bytes per second and 30 seconds.

## SSH and Git fetching

### Known-host patterns and revoked keys

**Cargo 1.89.0.** Cargo supports `*` and `?` in SSH known-host patterns. A host field of `git?.example.com` matches `git1.example.com`.

**Cargo 1.95.0.** Cargo now parses negated SSH known-host patterns correctly. In the host field, `*.example.com,!git.example.com` excludes `git.example.com` from that entry.

Cargo 1.68 supports the `@revoked` marker in SSH known-hosts files and rejects marked keys even when another entry trusts them. [#11635](https://github.com/rust-lang/cargo/pull/11635) [#11889](https://github.com/rust-lang/cargo/pull/11889)

### Git CLI fetching

**Cargo 1.85.0.** With `net.git-fetch-with-cli = true`, Cargo sets `GIT_DIR` when invoking Git so dependency fetching works in bare repositories.

**Cargo 1.92.0.** Cargo now retries failed `git fetch` operations when `net.git-fetch-with-cli = true`.

**Cargo 1.93.0.** Shallow fetching with nightly `-Zgit` now also works when `net.git-fetch-with-cli = true` selects the Git CLI backend.

### Skipping dependency submodules

Since Cargo 1.63, `update = none` on a submodule's `.gitmodules` entry tells Cargo to skip fetching that submodule when checking out a Git dependency. [#10717](https://github.com/rust-lang/cargo/pull/10717)

## Global cache maintenance

### Dependency cache paths on upgrade

**Cargo 1.85.0.** Cargo changed the hashes in its dependency cache paths. On upgrade it downloads registry indexes and `.crate` archives again and reclones Git dependencies.

### Expiration and cleanup cadence

**Cargo 1.88.0.** Cargo now removes network downloads from its global cache after three months without access and locally obtained files after one month without access. Cleanup is skipped with `--offline` or `--frozen`.

Only Cargo 1.78 and newer record the accesses used for cleanup. If you also use older Cargo versions, set this in your Cargo configuration to keep entries accessed only by those versions from expiring.

```toml
[cache]
auto-clean-frequency = "never"
```

Set `cache.auto-clean-frequency` to a duration such as `"1 week"` to control how often Cargo checks for entries to delete. The default is `"1 day"` and `"always"` checks on every eligible command.

### Nightly cleanup configuration migration

**Cargo 1.88.0.** With nightly `-Zgc`, migrate the old `[gc]` table to `[cache]` and put low-level cleanup settings under `[cache.global-clean]`.

## Terminal output and progress

### Terminal progress integration

**Cargo 1.87.0.** Enable `term.progress.term-integration` to send OSC 9;4 progress updates to compatible terminal emulators, which can display them in places such as the taskbar.

```toml
[term.progress]
term-integration = true
```

**Cargo 1.92.0.** Cargo now sends OSC 9;4 progress updates to Ghostty when `term.progress.term-integration` is enabled.

**Cargo 1.95.0.** With `term.progress.term-integration` enabled, Cargo detects whether iTerm supports OSC 9;4 progress updates.

**Cargo 1.96.0.** With `term.progress.term-integration` enabled, Cargo now detects terminal progress support in Ptyxis.

### Progress width

**Cargo 1.87.0.** You can set `CARGO_TERM_PROGRESS_WIDTH` on its own. Cargo uses the default for `term.progress.when` when you leave it unset.

### Unicode output and diagnostics

Cargo 1.78 adds `term.unicode` to override automatic detection of Unicode terminal output. Use `false` for log consumers that need ASCII output. [#13337](https://github.com/rust-lang/cargo/pull/13337)

```toml
[term]
unicode = false
```

**Cargo 1.93.0.** Run `cargo +nightly -Zrustc-unicode check` to render Cargo diagnostics in rustc's Unicode style.
