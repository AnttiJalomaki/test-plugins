# Permissions and Dependency Security

Use the batch attributions beside each topic for version-specific behavior.

## Permission policy, prompts, and auditing

### Commas in permission paths

(2.0.0) Double a literal comma in a path supplied to a permission flag. For example, `deno run --allow-read=data/a,,b.csv main.ts` grants read access to `data/a,b.csv`.

### Configured permission sets

(2.5-guide) Select a named set from `deno.json` with `deno run -P=data main.ts` or `deno run --permission-set=data main.ts`, or use bare `-P` to select `default`. You can also put `permissions` under `test`, `bench`, or `compile` and use `-P` for that subcommand's configured permissions. With `test.permissions` configured, `deno test` needs `-P` or explicit permission flags such as `--allow-read`.

```json
{
  "permissions": {
    "data": {"read": ["./data"], "write": {"allow": ["./data"]}},
    "default": {"read": ["./deno.json"]}
  }
}
```

### Experimental permission broker

(2.6-guide) Set `DENO_PERMISSION_BROKER_PATH=/path/to/broker.sock` when launching Deno to send permission requests to a separate process. While the broker is active, Deno ignores all `--allow-*`, `--deny-*`, and `--ignore-*` flags.

### Explicit permission requests with `--no-prompt`

(2.0.0) `--no-prompt` also disables interactive prompts from `Deno.permissions.request()`.

### More specific permission allows

(2.6.0) An `--allow-*` entry overrides a matching `--deny-*` entry when the allow entry is more specific. For example, this command permits reads of `./data/public.json` while denying other reads under `./data`.

```sh
deno run --deny-read=./data --allow-read=./data/public.json main.ts
```

### Permission audit logs and traces

(2.1-guide) Run `DENO_TRACE_PERMISSIONS=1 deno run main.ts` to show the call stack in interactive permission prompts.

(2.5-guide) Set `DENO_AUDIT_PERMISSIONS=./permission.log` when launching Deno to log permission checks as JSONL with `v`, `datetime`, `permission`, and `value` fields. Also set `DENO_TRACE_PERMISSIONS=1` to include stack traces.

(2.8-guide) Set `OTEL_DENO=true DENO_AUDIT_PERMISSIONS=otel` to export permission checks as OpenTelemetry log events correlated with the active span.

### Scoped system permissions

(2026-09-denoland-deno-release-notes) The CLI accepts the full set of valid system permission descriptors in scoped permission flags such as `--allow-sys`. [Release change](https://github.com/denoland/deno/pull/36753)

### Windows verbatim paths in permissions

(2.9.0-update-2) Permission checks treat a Windows verbatim path such as `\\?\C:\data` as equivalent to `C:\data`. [Release change](https://github.com/denoland/deno/pull/35096)

## Dependency security and registry policy

### Dependency audits

(2.6-guide) `deno audit` checks npm and JSR packages throughout the dependency graph for known vulnerabilities. Add the experimental `--socket` flag for supply-chain risk reports and set `SOCKET_API_KEY` to apply your organization's policies to those reports.

(2.7-guide) `deno audit --ignore=CVE-2024-12345,CVE-2024-67890` filters out the listed CVE IDs from the audit.

(2.7.0) `deno audit` supports npm registries whose base URL includes a path prefix.

(2.8-guide) Run `deno audit fix` or `deno audit --fix` to upgrade affected npm dependencies to the nearest patched versions within their declared constraints. Review the separately reported packages that need an upgrade outside those constraints.

(2026-09-denoland-deno-release-notes) `deno audit` honors the configured certificate authority stores. For example, run `DENO_TLS_CA_STORE=system deno audit` to use the system trust store for the audit. [Release change](https://github.com/denoland/deno/pull/36728)

### Lifecycle script exclusion selectors

(2026-09-denoland-deno-release-notes) Deno validates package selectors supplied to `--ignore-scripts` and rejects invalid selectors. [Release change](https://github.com/denoland/deno/pull/36742)

### Matching npm registry credentials

(2.9.5) Deno matches `.npmrc` credentials against the registry request's authority and path. For example, `//registry.example.com:8443/npm/:_authToken=${NPM_TOKEN}` scopes the token to that registry endpoint. [Release change](https://github.com/denoland/deno/pull/36359)

### npm package link names

(2026-10-deno-release-notes) Deno now rejects invalid npm package link names. [Release change](https://github.com/denoland/deno/pull/37047)

### npm publishing trust policy

(2.9-guide) Set `trust-policy=no-downgrade` in `.npmrc` to reject a version with weaker evidence than the strongest evidence from earlier versions of that package, ranked from staged publishing to trusted publishing with provenance to provenance alone. Use `trust-policy-ignore-after` in minutes to skip checks for older releases or `trust-policy-exclude[]=<package>` to exempt a package.

(2.9.1-update-2) Deno matches package names in `trust-policy-exclude` without regard to case. [Release change](https://github.com/denoland/deno/pull/35520)

### npm tarball locations in lockfiles

(2026-09-denoland-deno-release-notes) Installation validates the origin and registry path of npm tarball URLs recorded in the lockfile. [Registry path validation](https://github.com/denoland/deno/pull/36473) [Origin validation](https://github.com/denoland/deno/pull/36430)

### TLS trust for eMudhra certificate authorities

(2026-10-deno-release-notes) Deno now distrusts the compromised eMudhra certificate authorities. TLS connections that relied on those authorities can fail certificate verification. [Release change](https://github.com/denoland/deno/pull/37046)

## Network and import permissions

### Network deny checks after DNS resolution

(2.8.1) `fetch()` and `WebSocket` check DNS-resolved IP addresses against `--deny-net`. A hostname that passes the hostname check can still resolve to an address that the policy blocks.

(2026-09-denoland-deno-release-notes) When a Node TCP socket binds by hostname, Deno checks the resolved IP against `--deny-net`. [Release change](https://github.com/denoland/deno/pull/36482)

### Network permission ranges

(2.4-guide) `--allow-net` accepts subdomain wildcards and CIDR ranges. For example, `deno run --allow-net='*.example.com,192.168.0.128/25' main.ts` grants access to matching subdomains and addresses in that subnet.

### Network permissions for fetch proxies

(2.9.6) `fetch()` enforces network permissions on the proxy transport it opens. Make sure the network permission covers the configured proxy. [Release change](https://github.com/denoland/deno/pull/36217)

### Network permissions for multicast membership

(2026-09-denoland-deno-release-notes) Deno checks network permissions when a socket joins a multicast group. [Release change](https://github.com/denoland/deno/pull/36529)

### Node HTTP proxy destination permissions

(2.9.0) Proxied requests made through `node:http` or `node:https` require `--allow-net` permission for the destination host. [Release change](https://github.com/denoland/deno/pull/35241)

### Read permission for dynamic imports in compiled executables

(2026-10-deno-release-notes) Compiled executables now check read permissions when dynamically importing local files from disk. Grant the paths the executable needs with `deno compile --allow-read`. [Release change](https://github.com/denoland/deno/pull/36925)

### Remote import allow and deny rules

(2.0.0) Use `deno run --allow-import=example.com main.ts` to permit module imports from that host. `cdn.jsdelivr.net` is on the default import allowlist.

(2.4-guide) Use `deno run --deny-import=esm.sh main.ts` to block imports from a host, including one on the default allowlist. Inspect import permission at runtime with `await Deno.permissions.query({ name: "import" })`.

(2.9.6) Remote imports check DNS-resolved IP addresses against `--deny-import`. A hostname that passes the hostname check can still resolve to a blocked address. [Release change](https://github.com/denoland/deno/pull/36486)

(2.4.0-update-2) The default remote import policy allows imports from `user.githubusercontent.com:443`. [Release notes](https://deno.com/blog/v2.4#permission-changes)

### Restricted Fetch ports

(2.8.3) `fetch()` rejects destinations on the Fetch Standard's blocked-port list, even when network permissions allow the host.

### Unix socket permissions

(2.9.0) Unix-domain socket operations require `--allow-net`. This includes using a Unix socket as a proxy in `Deno.createHttpClient()`. [Unix socket permissions](https://github.com/denoland/deno/pull/34395) [HTTP client proxy permissions](https://github.com/denoland/deno/pull/35231)

(2.9.1-update-2) Binding a Unix socket with a `node:net` server now requires network permission. [Release change](https://github.com/denoland/deno/pull/35564)

(2.9.2) Use `deno run --allow-net=unix main.ts` to grant Unix-domain socket access to an app that uses `node:net`. [Release change](https://github.com/denoland/deno/pull/35835)

(2026-09-denoland-deno-release-notes) Deno parses socket paths in `unix:` rules as POSIX paths, as in `--allow-net=unix:/var/run/app.sock`. Socket path matching ignores case on case-insensitive filesystems. [POSIX paths](https://github.com/denoland/deno/pull/36785) [Case folding](https://github.com/denoland/deno/pull/36553)

## Files, environment, subprocesses, and native resources

### CommonJS read permissions

(2.9.6) Deno checks read permissions while resolving CommonJS `require()` calls. Grant read access for local paths that the resolver needs to inspect. [Release change](https://github.com/denoland/deno/pull/36461)

(2.1.0-update-2) Deno 2.1 can load CommonJS dependencies it discovers through static analysis without `--allow-read`. [Release notes](https://deno.com/blog/v2.1#better-commonjs-support)

### Current working directory

(2.2-guide) `Deno.cwd()` returns the current working directory without a read permission prompt or an `--allow-read` grant.

### Environment file permissions

(2.8.1) `process.loadEnvFile()` now requires environment permission. Grant it with `--allow-env` when the program loads a dotenv file through this API.

### Environment permission wildcards

(2.1-guide) `deno run --allow-env="APP_*" main.ts` grants read and write access to variables beginning with `APP_`. The wildcard goes at the end of the pattern.

### Executable path permissions

(2.4-guide) `Deno.execPath()` now works with default permissions. A script that uses it to spawn the current Deno executable can run with just `--allow-run=deno`.

### FFI permission for canvas window handles

(2.9.4) Canvas operations that use native window handles require FFI permission (`--allow-ffi`). [Release change](https://github.com/denoland/deno/pull/36080)

### Fixed-length buffers for nonblocking FFI

(2.9.5) Nonblocking FFI calls reject resizable buffers. Copy the bytes into a fixed-length buffer before passing them to a nonblocking symbol. [Release change](https://github.com/denoland/deno/pull/36259)

### Ignored read and environment checks

(2.6-guide) `deno run --ignore-read=./optional --ignore-env=OPTIONAL_CONFIG main.ts` makes matching file reads throw `Deno.errors.NotFound` and matching `Deno.env.get()` calls return `undefined`. With a restricted `--allow-env` list, `Deno.env.toObject()` returns only the allowed variables.

(2.9.2) Pass a comma-separated path list to `--ignore-read`, as in `deno run --ignore-read=./optional-a,./optional-b main.ts`. [Release change](https://github.com/denoland/deno/pull/35661)

### Inspector request host checks

(2.9.5) The inspector validates the HTTP `Host` header on incoming requests, including requests forwarded by a proxy. [Release change](https://github.com/denoland/deno/pull/36348)

### Node environment property checks

(2.6.0-update-2) Checking a symbol key in `process.env` does not trigger an environment permission prompt. Enumeration includes permitted variables with empty-string values. [Symbol checks](https://github.com/denoland/deno/pull/30965) [Enumeration](https://github.com/denoland/deno/pull/30708)

### Node inspector permission

(2.1.0) Run `deno run --allow-sys=inspector main.ts` to grant the system permission used by Node inspector operations.

### Permission errors in `process.env`

(2.3.0) Accessing a variable through `process.env` without the required environment permission throws `Deno.errors.NotCapable`.

### Permission forwarding to Deno subprocesses

(2.9.0-update-2) Permission forwarding in `node:child_process` now also applies when the spawned Deno command includes a subcommand. [Release change](https://github.com/denoland/deno/pull/35443)

### Permissions for Linux process memory limits

(2.9.5) Deno checks permissions before `process.constrainedMemory()` reads Linux cgroup files. [Release change](https://github.com/denoland/deno/pull/36218)

### Read access to Linux pressure metrics

(2.7.0) On Linux, `--allow-read` now permits reads of pressure-stall metrics under `/proc/pressure/`. For example, run `deno run --allow-read=/proc/pressure/cpu main.ts` to let a script read CPU pressure.

### Reading `NO_COLOR`

(2.3.0) `Deno.env.get("NO_COLOR")` can read that variable without an `--allow-env` grant.

### Signaling the current process

(2.9-guide) `process.kill()` can signal its own PID without `--allow-run`. Signaling another process still requires the permission.

### SQLite attachment limits under scoped permissions

(2.9.1-update-2) With scoped permissions, `node:sqlite` caps the number of databases a connection can attach. [Release change](https://github.com/denoland/deno/pull/35232)

### SQLite database paths

(2026-09-denoland-deno-release-notes) Deno rejects symbolic links as SQLite database paths. Open the database using its actual path. [Release change](https://github.com/denoland/deno/pull/36357)

### Subprocess environment restrictions

(2.0.0) Passing environment variables prefixed with `LD_` or `DYLD_` to a subprocess requires unrestricted `--allow-run`. A command-specific run allowlist is insufficient.

### Supplementary groups after a subprocess identity change

(2026-09-denoland-deno-release-notes) Deno clears inherited supplementary groups before changing a subprocess's user or group identity. [Release change](https://github.com/denoland/deno/pull/36433)

### System permission for DNS server lists

(2.9.5) `getServers()` from `node:dns` requires system permission. For example, run a script that queries the DNS server list with `deno run --allow-sys main.ts`. [Release change](https://github.com/denoland/deno/pull/35941)

### System permission for umask

(2.9.4) Reading or changing the process file creation mask through `Deno.umask()` requires system permission (`--allow-sys`). [Release change](https://github.com/denoland/deno/pull/36222)

### Write permission for file creation on open

(2.9.6) Opening a file with creation enabled requires write permission. Grant `--allow-write` for the path when using an open operation that can create it. [Release change](https://github.com/denoland/deno/pull/36497)
