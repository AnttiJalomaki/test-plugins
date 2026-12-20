# CLI, Configuration, SEA, and Releases

## Command-line options, configuration, and watch mode

### Optional environment files in watch mode
Version boundary: Changed in 23.7.0

When running `node --watch --env-file-if-exists=.env app.js`, watch mode reloads the optional environment file on restart.

Source: <https://nodejs.org/en/blog/release/v23.7.0#commits>

### Experimental JSON configuration files
Version boundary: Added in 23.10.0

Put CLI options under `nodeOptions`. Use `--experimental-default-config-file` to load `node.config.json` or `--experimental-config-file` to specify its path. Node.js loads user-provided configuration without sanitizing or validating it, so only use trusted files.

```json
{
  "$schema": "https://nodejs.org/dist/v23.10.0/docs/node-config-schema.json",
  "nodeOptions": {
    "test-coverage-lines": 80
  }
}
```

```sh
node --experimental-default-config-file --test --experimental-test-coverage
node --experimental-config-file=node.config.json --test --experimental-test-coverage
```

Source: <https://nodejs.org/en/blog/release/v23.10.0#introducing---experimental-config-file>

### Namespaced configuration options
Version boundary: Added in 24.2.0

The experimental JSON configuration file now supports grouping options by namespace.

Source: <https://nodejs.org/en/blog/release/v24.2.0#other-notable-changes>

### Watch mode restart signal
Version boundary: Added in 24.4.0

Use `node --watch --watch-kill-signal=SIGINT app.js` to send `SIGINT` to the running process when watch mode restarts it. The flag also works with the test runner's watch mode.

Source: <https://nodejs.org/en/blog/release/v24.4.0#notable-changes>

### Disabling default-enabled options in JSON configuration
Version boundary: Changed in 24.5.0

The experimental JSON configuration loader now honors `false` for boolean flags that default to `true`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Stable `.env` file support
Version boundary: Changed in 24.10.0

Support for `.env` files is now stable.

Source: <https://nodejs.org/en/blog/release/v24.10.0#commits>

### Long strings in `node --print`
Version boundary: Changed in 24.14.0

`node --print` now prints long strings in full.

Source: nodejs-24.14.0-changelog-v24.md

### Worker entry files in watch mode
Version boundary: Changed in 24.16.0

Node.js watch mode tracks worker entry files, so editing one can trigger a restart.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Empty `--experimental-config-file`
Version boundary: Changed in 24.19.0

Node.js now accepts an empty `--experimental-config-file`.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Unknown fields in JSON configuration
Version boundary: Changed in 24.20.0

Node.js throws on unrecognized fields when loading `node.config.json`.

Source: <https://nodejs.org/en/blog/release/v24.20.0>

### Watch mode configuration namespace
Version boundary: Added in 25.1.0

The experimental JSON configuration file now supports a top-level `watch` namespace for watch-mode settings.

Source: <https://nodejs.org/en/blog/release/v25.1.0#notable-changes>

### Multiple environment files in watch mode
Version boundary: Changed in 25.2.0

Watch mode now handles multiple environment files when restarting the process.

Source: <https://nodejs.org/en/blog/release/v25.2.0#commits>

### Stable snapshot flags
Version boundary: Changed in 25.4.0

The startup snapshot flags `--build-snapshot` and `--build-snapshot-config` and the diagnostic flag `--heapsnapshot-near-heap-limit` are now stable.

Source: <https://nodejs.org/en/blog/release/v25.4.0#notable-changes>

### Test and permission settings in JSON configuration
Version boundary: Changed in 25.4.0

In the experimental JSON configuration file, rename `testRunner` to `test`. Including the namespace implicitly enables test mode. The configuration file also accepts Permission Model settings, including the `permission` flag.

```json
{
  "test": {}
}
```

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### Watch mode recovery after syntax errors
Version boundary: Changed in 25.5.0

If an ES module has a syntax error, `node --watch` can restart the process after the file is corrected.

Source: <https://nodejs.org/en/blog/release/v25.5.0#commits>

### Maximum heap size flag
Version boundary: Added in 25.9.0

Set the maximum heap size on the command line with `node --max-heap-size=1024 app.js`.

Source: <https://nodejs.org/en/blog/release/v25.9.0#other-notable-changes>

### Changed filenames in watch mode
Version boundary: Changed in 26.4.0

Watch mode now prints the name of the changed file that triggers a restart.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### JSON configuration file stability
Version boundary: Changed in 26.7.0

Node.js configuration file support is now a release candidate.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Stable warning suppression flag
Version boundary: Changed in 26.7.0

The `--disable-warning` CLI flag is now stable.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Environment files and package scripts
Version boundary: unversioned, documented as of 2026-08-03

`node --run` does not apply `--env-file` to the package script it runs.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

## REPL, TTY, and terminal styling

### Forced color when output is redirected
Version boundary: Changed in 23.1.0

`FORCE_COLOR` now forces color output in non-TTY environments, including when output goes through a pipe.

Source: nodejs-23.1.0-changelog-v23.md

### Stable terminal text styling
Version boundary: Changed in 23.5.0

`util.styleText()` is now stable.

Source: nodejs-23.5.0-changelog-v23.md

### Color checks for arrays of styles
Version boundary: Changed in 23.8.0

`util.styleText()` now applies its color check when the first argument is an array of styles.

Source: <https://nodejs.org/en/blog/release/v23.8.0#commits>

### Disposable readline interfaces
Version boundary: Added in 23.10.0

A readline interface now supports synchronous disposal through `Symbol.dispose`.

Source: <https://nodejs.org/en/blog/release/v23.10.0#commits>

### Multiline input editing in the REPL
Version boundary: Added in 24.1.0

You can move the cursor vertically and edit earlier lines of a multiline command while entering it in the REPL.

Source: <https://nodejs.org/en/blog/release/v24.1.0#commits>

### REPL completion on proxies and getters
Version boundary: Changed in 24.2.0

The REPL skips proxies and getters during tab completion.

Source: <https://nodejs.org/en/blog/release/v24.2.0#commits>

### Unstyled text with `util.styleText()`
Version boundary: Added in 24.2.0

Pass `'none'` to return text without adding terminal formatting, as in `util.styleText('none', 'Ready')`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Empty `NO_COLOR`
Version boundary: Changed in 24.4.0

The `node:tty` color checks now treat an empty `NO_COLOR` value as if the variable were unset.

Source: <https://nodejs.org/en/blog/release/v24.4.0#commits>

### Nested terminal text formatting
Version boundary: Changed in 24.5.0

`util.styleText()` now preserves the surrounding format when styles are nested.

Source: <https://nodejs.org/en/blog/release/v24.5.0#commits>

### UTF-8 output streams
Version boundary: Added in 24.6.0

`node:fs` exports `Utf8Stream`, a UTF-8 output stream ported from SonicBoom.

Source: <https://nodejs.org/en/blog/release/v24.6.0#notable-changes>

### Hexadecimal terminal colors
Version boundary: Added in 24.16.0

`util.styleText()` accepts hexadecimal colors for styling terminal text.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### Custom REPL error handling
Version boundary: Added in 25.9.0

Applications that embed the Node.js REPL can customize how it handles errors.

Source: <https://nodejs.org/en/blog/release/v25.9.0#other-notable-changes>

### REPL syntax highlighting
Version boundary: Added in 26.8.0

The Node.js REPL supports basic syntax highlighting.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### TTY raw modes
Version boundary: Added in 26.8.0

The TTY API supports the `raw-vt` and `io` raw modes.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

## Single executable applications

### Built-in single executable application warning
Version boundary: Changed in 23.9.0

Setting `"disableExperimentalSEAWarning": true` in a single executable application’s config now also suppresses the warning from the built-in `node:sea` module.

Source: <https://nodejs.org/en/blog/release/v23.9.0#commits>

### Node.js flags in single executable applications
Version boundary: Added in 24.7.0

Set `execArgv` to an array of Node.js flags in the single executable application config. `execArgvExtension` controls additional flags at runtime. Use `"env"` (the default) to allow `NODE_OPTIONS`, `"cli"` to allow `--node-options`, or `"none"` to disallow additional flags.

```json
{
  "main": "app.js",
  "output": "sea.blob",
  "execArgv": ["--no-warnings"],
  "execArgvExtension": "cli"
}
```

```sh
./sea --node-options="--max-old-space-size=4096" user-arg
```

Source: <https://nodejs.org/en/blog/release/v24.7.0#nodejs-execution-argument-support-in-single-executable-applications>

### Listing embedded assets in single executable applications
Version boundary: Added in 24.8.0

Call `sea.getAssetKeys()` to list the keys of the application's embedded assets.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### Inspector flags in single executable applications
Version boundary: Added in 24.8.0

Single executable applications support inspector command-line flags.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### Build single executable applications directly with Node.js
Version boundary: Added in 25.5.0

`node --build-sea` takes a JSON config and writes the executable in one step. Set `main` to the entry script and `output` to the executable path. The existing workflow using `--experimental-sea-config` and Postject remains supported for now.

```sh
echo 'console.log("Hello")' > hello.js
echo '{"main":"hello.js","output":"sea"}' > sea-config.json
node --build-sea sea-config.json
./sea
```

Source: <https://nodejs.org/en/blog/release/v25.5.0#streamlined-building-process-of-single-executable-applications-sea>

### Code cache for single executable ES module entry points
Version boundary: Added in 25.9.0

A single executable application can use the code cache with an ES module entry point.

Source: <https://nodejs.org/en/blog/release/v25.9.0#other-notable-changes>

### macOS x64 single executable support
Version boundary: unversioned, documented as of 2026-06-23

Single executable application support excludes `darwin-x64`.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

## Release schedule and lifecycle

### Node.js 24 enters LTS
Version boundary: Changed in 24.11.0

Node.js 24.x enters Long Term Support as Krypton and will receive updates through the end of April 2028. The `process.release` metadata reflects its LTS status.

Source: <https://nodejs.org/en/blog/release/v24.11.0#notable-changes>

### Release signing key
Version boundary: Added in 26.5.0

Future Node.js releases may be signed with Stewart X Addison’s GPG key, fingerprint `655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD`.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Version string correction
Version boundary: Changed in 26.8.1

`node --version` reported an alpha version in 26.8.0. The out-of-band 26.8.1 release corrects that output.

Source: <https://nodejs.org/en/blog/release/v26.8.1>

### Annual major releases and LTS
Version boundary: Changed in 27.x

Starting with Node.js 27.x, one major enters Current each April, with its major number matching that calendar year, and every major moves to LTS in October. Each line has six months in Current and 30 months in LTS, for 36 months from the first Current release to end of life, with overlap between LTS lines.

Source: <https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule>

### Alpha releases for compatibility testing
Version boundary: Added in 27.x

The October–March Alpha phase allows semver-major changes and uses SemVer prerelease versions such as `27.0.0-alpha.1` for signed, tagged, CITGM-tested builds that ship on a flexible cadence and may omit changes from `main`. Library authors should test Alpha releases early in CI for compatibility with upcoming breaking changes, and the channel is not intended for production use.

Source: <https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule>

### Node.js 26 and 27 transition dates
Version boundary: Changed in 27.x

Node.js 26 is the last line on the previous schedule, with LTS in October 2026, Maintenance in October 2027, and end of life in April 2029. The published schedule puts 27.x at Alpha in October 2026, Current in April 2027, LTS in October 2027, and end of life in April 2030, with current dates tracked in the Release repository’s `schedule.json`.

Source: <https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule>

## Bundled dependencies and data

### Bundled llhttp and Undici versions
Version boundary: Changed in 22.23.2

Node.js now bundles llhttp 9.4.3 and Undici 6.28.0.

Source: <https://raw.githubusercontent.com/nodejs/node/v22.23.2/doc/changelogs/CHANGELOG_V22.md>

### Time-zone data 2025a
Version boundary: Changed in 23.8.0

The bundled time-zone data uses permanent UTC−03:00 for Paraguay starting in spring 2024 and improves historical data for the Philippines before 1991.

Source: <https://nodejs.org/en/blog/release/v23.8.0#timezone-data-has-been-updated-to-2025a>

### OpenSSL 3.5.1 in release builds
Version boundary: Changed in 24.5.0

Node.js release builds now ship with OpenSSL 3.5.1.

Source: <https://nodejs.org/en/blog/release/v24.5.0#upgrade-to-openssl-35>

### Bundled npm version
Version boundary: Changed in 24.8.0

Node.js ships npm 11.6.0.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### Bundled npm version
Version boundary: Changed in 24.10.0

Node.js ships npm 11.6.1.

Source: <https://nodejs.org/en/blog/release/v24.10.0#commits>

### Bundled package tooling
Version boundary: Changed in 24.11.1

Node.js ships npm 11.6.2 and Corepack 0.34.2.

Source: <https://nodejs.org/en/blog/release/v24.11.1#commits>

### Bundled npm version
Version boundary: Changed in 24.14.0

Node.js ships npm 11.9.0.

Source: nodejs-24.14.0-changelog-v24.md

### Bundled dependency versions
Version boundary: Changed in 24.17.0

Node.js now bundles nghttp2 1.69.0, OpenSSL 3.5.7, llhttp 9.4.2, and Undici 7.28.0.

Source: <https://nodejs.org/en/blog/release/v24.17.0>

### Bundled npm and SQLite versions
Version boundary: Changed in 24.18.0

Node.js now bundles npm 11.16.0 and SQLite 3.53.1.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Bundled Undici version
Version boundary: Changed in 24.18.1

Node.js 24 now bundles Undici 7.29.0.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Bundled SQLite version
Version boundary: Changed in 24.19.0

Node.js now bundles SQLite 3.53.3.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Bundled npm version
Version boundary: Changed in 25.8.2

Node.js ships npm 11.11.1.

Source: <https://nodejs.org/en/blog/release/v25.8.2#commits>

### Bundled npm version
Version boundary: Changed in 25.9.0

Node.js ships npm 11.12.1.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Bundled Undici version
Version boundary: Changed in 26.3.1

Node.js now bundles Undici 8.5.0 for its built-in `fetch()`.

Source: <https://nodejs.org/en/blog/release/v26.3.1>

### Bundled npm and SQLite versions
Version boundary: Changed in 26.4.0

This release bundles npm 11.17.0 and SQLite 3.53.2.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Bundled npm version
Version boundary: Changed in 26.6.0

This release bundles npm 11.18.0.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Bundled time-zone data
Version boundary: Changed in 26.6.0

This release updates the bundled time-zone data to 2026c.

Source: <https://nodejs.org/en/blog/release/v26.6.0>

### Bundled npm version
Version boundary: Changed in 26.7.0

Node.js bundles npm 11.19.0.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Bundled SQLite version
Version boundary: Changed in 26.7.0

Node.js bundles SQLite 3.53.4.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### Bundled Undici version
Version boundary: Changed in 26.8.0

Node.js bundles Undici 8.10.0 for its built-in `fetch()`.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Bundled dependency versions
Version boundary: Changed in 26.13.1

Node.js now bundles Brotli 1.2.1, llhttp 9.4.4, SQLite 3.54.1, and Undici 8.12.4.

Source: <https://nodejs.org/en/blog/release/v26.13.1>
