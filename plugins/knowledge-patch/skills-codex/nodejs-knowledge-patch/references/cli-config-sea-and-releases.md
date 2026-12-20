# CLI, Configuration, SEA, and Releases

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Startup flags and command output](#startup-flags-and-command-output)
- [JSON configuration](#json-configuration)
- [Environment files and watch mode](#environment-files-and-watch-mode)
- [Single-executable applications](#single-executable-applications)
- [Release support, verification, and security updates](#release-support-verification-and-security-updates)
- [Bundled dependencies and package tooling](#bundled-dependencies-and-package-tooling)

## Startup flags and command output

### Removed startup flags

**Source batch: 23.0.0.**

Remove `--no-experimental-fetch`, `--no-experimental-global-webcrypto`, `--no-experimental-global-customevent`, and `--trace-atomics-wait` from startup arguments and `NODE_OPTIONS`.

### URL entry points

**Source batch: 23.0.0.**

Pass `--entry-url` to interpret the main script argument as a URL. A file URL can carry a query and fragment into the ES module's `import.meta.url`.

```sh
node --entry-url 'file:///path/to/main.mjs?mode=batch#start'
```

### Stable warning suppression flag

**Source batch: 26.7.0.**

The `--disable-warning` CLI flag is now stable. [Warning flag stability](https://github.com/nodejs/node/pull/64742)

### Long strings from `node --print`

**Source batch: 24.14.0.**

`node --print` emits long string results in full, including for commands such as `node -p '"x".repeat(20000)'`. [CLI output change](https://github.com/nodejs/node/pull/61497)

### Version reporting fixed in 26.8.1

**Source batch: 26.8.0.**

`node --version` reported an alpha version in 26.8.0. Use 26.8.1 if version checks depend on the reported release. [26.8.1 release note](https://nodejs.org/en/blog/release/v26.8.1#notable-changes)

## JSON configuration

### JSON configuration loading, namespaces, and validation

**Source batch: 23.10.0.** Experimental JSON configuration files.

Use `--experimental-default-config-file` to load `node.config.json` from the working directory, or `--experimental-config-file=path` to select a file explicitly. Put CLI option names under `nodeOptions` without their leading `--`.

```json
{
  "$schema": "https://nodejs.org/dist/v23.10.0/docs/node-config-schema.json",
  "nodeOptions": {
    "test-coverage-lines": 80,
    "test-coverage-branches": 60
  }
}
```

```sh
node --experimental-default-config-file --test --experimental-test-coverage
node --experimental-config-file=./node.config.json --test --experimental-test-coverage
```

**Source batch: 24.2.0.** Namespaced JSON configuration.

The experimental JSON configuration file now supports option namespaces. Use the `node-config-schema.json` for the installed release to check where each option belongs.

**Source batch: 25.1.0.** Watch mode in JSON configuration.

Put watch-mode options under the top-level `watch` namespace in `node.config.json`. [Watch configuration](https://github.com/nodejs/node/pull/60178)

```json
{
  "watch": {
    "watch-preserve-output": true
  }
}
```

```sh
node --experimental-config-file=./node.config.json --watch app.js
```

**Source batch: 24.13.0.** Test mode in JSON configuration in 24.13.1.

The `--test` flag can now be enabled through the JSON configuration file. [Test flag configuration](https://github.com/nodejs/node/pull/60798)

**Source batch: 25.4.0.** JSON configuration for test and permission modes.

Rename the top-level `testRunner` key to `test`. A `test` or `permission` namespace in the JSON file enables the corresponding mode and holds its options, such as `test-concurrency` or `allow-fs-read`. [Mode activation and namespace rename](https://github.com/nodejs/node/pull/60798) · [Permission configuration](https://github.com/nodejs/node/pull/60746)

```json
{
  "test": {
    "test-concurrency": 2
  }
}
```

**Source batch: 24.19.0.** Config file flag without a path.

The `--experimental-config-file` CLI flag now accepts the bare form `node --experimental-config-file`, with the configuration path omitted. [Optional configuration path](https://github.com/nodejs/node/pull/61610)

**Source batch: 26.7.0.** Release candidate JSON configuration.

The JSON configuration file feature exposed by `--experimental-config-file` is now marked release candidate. [Configuration file stability](https://github.com/nodejs/node/pull/64516)

**Source batch: 24.20.0.** Unknown fields in JSON configuration.

Loading `node.config.json` now fails if it contains unknown fields. Remove unsupported keys and correct misspelled option names before upgrading. [Configuration validation](https://github.com/nodejs/node/pull/62992)

**Source batch: nodejs-26.6.0-changelog-part-002.** Configuration shared across Node.js versions.

In 26.2.0, a single `node.config.json` can support multiple Node.js versions. This allows projects that run on multiple release lines to share a configuration file. [Multi-version configuration](https://github.com/nodejs/node/pull/63033)

## Environment files and watch mode

### Stable `.env` file support

**Source batch: 24.10.0.**

Built-in `.env` file support is now stable.

### Equals signs in environment values in 24.0.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

`util.parseEnv()` preserves additional equals signs in values. For example, `parseEnv('TOKEN=a=b').TOKEN` returns `'a=b'`. [Environment value parsing](https://github.com/nodejs/node/pull/57421)

### Environment files with package scripts

**Source batch: 26.6.0.**

Supply environment variables through the parent environment for scripts launched with `node --run`. To load an environment file via Node, use `node --env-file=.env app.js` with a JavaScript entry point. [Environment file scope](https://github.com/nodejs/node/pull/64442)

### Watch-mode environment files

**Source batch: 23.7.0.** Optional environment files in watch mode.

Watch mode reloads the file passed to `--env-file-if-exists` on restart. For example, run `node --watch --env-file-if-exists=.env app.js` to pick up edits to an existing optional environment file.

**Source batch: 25.2.0.** Multiple environment files in watch mode.

Watch mode now handles repeated `--env-file` flags when reloading the environment. [Watch-mode fix](https://github.com/nodejs/node/pull/60605)

```sh
node --watch --env-file=.env --env-file=.env.local app.js
```

### Watch-mode restart signal

**Source batch: 24.4.0.**

Pass `--watch-kill-signal` to select the signal watch mode sends to stop the running process before restarting it.

```sh
node --watch --watch-kill-signal=SIGINT app.js
```

### Watch-mode recovery after ES module syntax errors

**Source batch: 25.5.0.**

An ES module syntax error no longer prevents `node --watch` from restarting the application when the source changes. [Watch-mode restart](https://github.com/nodejs/node/pull/61232)

### Changed filenames in watch mode

**Source batch: 26.4.0.**

When `node --watch` restarts a process after a file change, the restart message now names the file that triggered it. [Watch restart output](https://github.com/nodejs/node/pull/63781)

### Worker entry files in watch mode in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

`node --watch` tracks worker entry files and can restart the application when one changes. [Worker file tracking](https://github.com/nodejs/node/pull/62368)

## Single-executable applications

### Build single-executable applications with one command

**Source batch: 25.5.0.**

Pass a JSON file with `main` and `output` to `node --build-sea`. The command generates the executable directly. [SEA build command](https://github.com/nodejs/node/pull/61167)

```sh
echo 'console.log("Hello")' > hello.js
echo '{ "main": "hello.js", "output": "sea" }' > sea-config.json
node --build-sea sea-config.json
./sea
```

### Single-executable built-in warning suppression

**Source batch: 23.9.0.**

In a single-executable application configuration, `disableExperimentalSEAWarning: true` now also suppresses the warning from loading `node:sea` in the generated executable.

```json
{
  "main": "app.js",
  "output": "sea-prep.blob",
  "disableExperimentalSEAWarning": true
}
```

### Runtime flags for single-executable applications

**Source batch: 24.7.0.**

Set `execArgv` in the build configuration to bake in Node.js flags. `execArgvExtension` controls runtime additions. The default `"env"` reads `NODE_OPTIONS`, `"cli"` uses `--node-options`, and `"none"` disables runtime additions.

```json
{
  "main": "./app.js",
  "output": "./app.blob",
  "execArgv": ["--no-warnings"],
  "execArgvExtension": "cli"
}
```

With this configuration, run the generated executable as `./app --node-options="--max-old-space-size=4096" user-arg`.

### Inspector flags for single-executable applications

**Source batch: 24.8.0.**

A generated single-executable application accepts inspector flags directly on its command line, for example `./app --inspect`.

### Code caching for single-executable ES modules

**Source batch: 25.9.0.**

Single-executable applications can now enable `useCodeCache` for an ES module entry point. [SEA code cache](https://github.com/nodejs/node/pull/62158)

### Listing bundled assets in 24.8.0

**Source batch: nodejs-24.20.0-changelog-part-003.**

Call `getAssetKeys()` from `node:sea` inside a single-executable application to enumerate the keys of its embedded assets. [Asset key enumeration](https://github.com/nodejs/node/pull/59661)

```js
const { getAssetKeys } = require('node:sea');
console.log(getAssetKeys());
```

### Single-executable applications on Intel macOS

**Source batch: nodejs-24.20.0-changelog-part-001.**

The 24.18.0 single-executable application support list excludes Intel macOS (`darwin-x64`). [SEA platform support](https://github.com/nodejs/node/pull/63181)

## Release support, verification, and security updates

### Krypton LTS

**Source batch: 24.11.0.**

Node.js 24.11.0 starts the Krypton LTS line, with updates scheduled through April 2028. The upgrade from 24.10.0 changes only release metadata, including `process.release.lts`, which reports `'Krypton'`. [Release notes](https://nodejs.org/en/blog/release/v24.11.0#notable-changes)

### Annual major releases and LTS

**Source batch: release-schedule.**

Starting with 27.x, Node.js schedules one major each April, with the major number matching the release year and every line entering LTS in October. The six-month Current phase and 30 months of LTS with security fixes give each line 36 months from its first Current release to end of life. [New schedule](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule#new-schedule)

### Alpha releases for compatibility testing

**Source batch: release-schedule.**

From October through March, use signed, tagged, CITGM-tested Alpha releases such as `27.0.0-alpha.1` in library compatibility CI. Alpha releases can introduce breaking changes between builds, may omit commits from `main`, and follow a flexible cadence. [Alpha channel](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule#about-the-alpha-channel)

### Node.js 26 and 27 transition

**Source batch: release-schedule.**

The published milestones for Node.js 26, the final line on the previous schedule, are October 2026 for LTS, October 2027 for maintenance, and April 2029 for end of life. Node.js 27 is scheduled to start Alpha in October 2026, ship `27.0.0` in April 2027, enter LTS in October 2027, and reach end of life in April 2030. [Node.js 26 schedule](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule#nodejs-26-schedule-existing-model) · [Node.js 27 schedule](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule#nodejs-27-schedule-new-model) · [Current support schedule](https://github.com/nodejs/Release/blob/HEAD/schedule.json)

### Release signing key

**Source batch: 26.5.0.**

Future releases may be signed with the OpenPGP key whose fingerprint is `655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD`. Include this fingerprint when maintaining a keyring for release verification. [Release key announcement](https://nodejs.org/en/blog/release/v26.5.0#new-release-key)

### Linux x64 musl archives

**Source batch: 24.20.0.**

The release checksum manifest lists `node-v24.20.0-linux-x64-musl.tar.xz` and `node-v24.20.0-linux-x64-musl.tar.gz` for Linux x64 systems using musl. [Release checksums](https://nodejs.org/en/blog/release/v24.20.0#shasums)

### Node.js 26.13.1 security update

**Source batch: 2026-11-node.js-release-notes.**

Node.js 26.13.1 (Lithium LTS) contains security fixes for HTTP/2, TLS, HTTP and HTTPS, the Permission Model, and zlib. [Release notes](https://nodejs.org/en/blog/release/v26.13.1#notable-changes)

### Security fixes in 24.4.1

**Source batch: 24.4.0.**

Upgrade to 24.4.1 or later for the V8 hash-flooding fix (CVE-2025-27209) and the Windows path normalization fix for reserved device names (CVE-2025-27210).

### Async crypto security fix in 23.11.1

**Source batch: 23.11.0.**

The 23.11.1 patch release fixes CVE-2025-23166 in asynchronous crypto error handling.

## Bundled dependencies and package tooling

### Bundled package tooling

**Source batch: 24.11.0.**

24.11.1 ships npm 11.6.2 and Corepack 0.34.2. [npm update](https://github.com/nodejs/node/pull/60168) · [Corepack update](https://github.com/nodejs/node/pull/60550)

### Bundled package tooling in 24.13.1

**Source batch: 24.13.0.**

The distribution ships npm 11.8.0 and Corepack 0.34.6. [npm update](https://github.com/nodejs/node/pull/61466) · [Corepack update](https://github.com/nodejs/node/pull/61510)

### Bundled OpenSSL version

**Source batch: 24.5.0.**

Node.js 24.5.0 ships with OpenSSL 3.5.1.

### Bundled HTTP client

**Source batch: 26.0.0.**

The built-in HTTP client used by `fetch()` now bundles Undici 8.0.2. [Undici update](https://github.com/nodejs/node/pull/62384)

### Bundled dependency versions

**Source batch: 24.17.0.**

Node.js 24.17.0 bundles nghttp2 1.69.0, OpenSSL 3.5.7, llhttp 9.4.2, and Undici 7.28.0. [nghttp2](https://github.com/nodejs/node/commit/66e6203c1c) · [OpenSSL](https://github.com/nodejs/node/commit/684bae568f) · [llhttp](https://github.com/nodejs/node/commit/cb2aed980c) · [Undici](https://github.com/nodejs/node/commit/cf44df3996)

**Source batch: 2026-11-node.js-release-notes.**

Node.js 26.13.1 bundles Brotli 1.2.1, llhttp 9.4.4, SQLite 3.54.1, and Undici 8.12.4.

### Bundled Undici version

**Source batch: 26.3.1.**

The Undici version used by built-in `fetch()` is now 8.5.0. [Undici update](https://github.com/nodejs/node/commit/8d36d522b2)

### Bundled npm, SQLite, and TLS roots

**Source batch: 24.18.0.**

The release ships npm 11.16.0 and SQLite 3.53.1 and updates the bundled TLS trust store to the NSS 3.123.1 roots. [npm](https://github.com/nodejs/node/pull/63602) · [SQLite](https://github.com/nodejs/node/pull/63217) · [TLS roots](https://github.com/nodejs/node/pull/63527)

### Bundled HTTP dependencies

**Source batch: 22.23.2.**

This release bundles llhttp 9.4.3 and Undici 6.28.0. [llhttp update](https://github.com/nodejs/node/commit/4b12ac38a1) · [Undici update](https://github.com/nodejs/node/commit/3fd0aa51d0)

### Bundled npm, SQLite, and Undici

**Source batch: 24.19.0.**

24.19.0 ships npm 11.17.0 and SQLite 3.53.3. The 24.18.1 update brings the Undici version used by built-in `fetch()` to 7.29.0. [npm](https://github.com/nodejs/node/pull/63857) · [SQLite](https://github.com/nodejs/node/pull/64180) · [Undici](https://github.com/nodejs/node/pull/64713)

### Bundled TLS roots, npm, and SQLite

**Source batch: 26.7.0.**

The bundled TLS trust store now uses the NSS 3.125 roots. This release also ships npm 11.19.0 and SQLite 3.53.4. [TLS roots](https://github.com/nodejs/node/pull/64746) · [npm](https://github.com/nodejs/node/pull/64883) · [SQLite](https://github.com/nodejs/node/pull/64745)
