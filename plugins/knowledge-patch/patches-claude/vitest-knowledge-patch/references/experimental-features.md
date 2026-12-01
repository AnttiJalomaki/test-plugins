# Experimental Features

## Native execution and loaders

### Native Node execution

(4.1.0)

Set `test.experimental.viteModuleRunner: false` to load tests, sources, and setup files with native `import`. This bypasses Vite transforms, plugins, aliases, and `import.meta.env`. Use the `v8` coverage provider in this mode.

Node.js 22.18+ or 23.6+ strips TypeScript types natively. Support for `vi.mock` and `vi.hoisted` through Node's module loader requires Node.js 22.15+.

### Native execution across projects

(experimental-features)

Projects inherit the root `viteModuleRunner` setting, and native execution supports the `forks` and `threads` pools. The config file still goes through Vite. Global setup and custom runner, pool, and environment modules load directly.

Pass custom Node loader registration flags through `test.execArgv`. V8 coverage analysis uses Node’s `module.stripTypeScriptTypes` (available from Node 22.13) for TypeScript and cannot reuse a custom loader’s transforms.

### Native Node loader and mocks

(experimental-features)

The native loader also provides `import.meta.vitest`. Put hoisted mocks in test files because imported modules are outside the hoisting pass. In native mode, set `test.experimental.nodeLoader: false` if the suite uses none of `import.meta.vitest`, `vi.mock`, and `vi.hoisted`.

Use `vi.mock('node:fs', { spy: true })` to spy on native ESM exports while preserving their implementations. Load factory-mocked modules with `import` because factory mocks use top-level `await`, which prevents `require()` from loading them.

## Filesystem module and dependency caches

### Filesystem module cache configuration

(2026-09-vitest-release-notes; 2026-10-vitest-release-notes)

Move `fsModuleCache` from `test.experimental` to `test.fsModuleCache`. As of 5.0.3, cache key generators are scoped to their projects (`2026-09-vitest-release-notes`).

Vitest 5.0.4 enables the filesystem module cache by default. Set `test.fsModuleCache` to `false` to disable it (`2026-10-vitest-release-notes`). The experimental guide's older configuration spelling is retained below for migration context.

### Persistent module cache

(experimental-features)

The following describes the experimental configuration spelling. For Vitest 5, use the `test.fsModuleCache` setting above. The stream specifies no replacement for the separate path setting or the debug command below.

Enable `test.experimental.fsModuleCache` to reuse transformed modules across runs outside Browser Mode. Set `test.experimental.fsModuleCachePath` to override the default `node_modules/.experimental-vitest-cache` under the lockfile-detected workspace root. This cache has its own directory setting. Clear it with `vitest --clearCache` and inspect cache activity with `DEBUG=vitest:cache:fs vitest --experimental.fsModuleCache`.

### Cache keys for transform plugins

(experimental-features)

The example uses the experimental cache setting; Vitest 5 moves `fsModuleCache` to `test.fsModuleCache`.

When a transform depends on plugin options or external state, register `experimental_defineCacheKeyGenerator` in the plugin’s `configureVitest` hook. Return a key component that changes with that state, or return `false` to skip caching a module. Set the plugin’s `api.vitest.experimental.ignoreFsModuleCache` to `true` to omit the plugin’s default contribution to the cache key while still allowing a custom generator.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [{
    name: 'transform-cache-key',
    configureVitest({ experimental_defineCacheKeyGenerator }) {
      experimental_defineCacheKeyGenerator(({ id, sourceCode }) => {
        if (id.includes('do-not-cache')) return false
        if (sourceCode.includes('myDynamicVar')) return process.env.DYNAMIC_VAR_VALUE
      })
    },
  }],
  test: { experimental: { fsModuleCache: true } },
})
```

### Cache directory markers

(2026-10-vitest-release-notes)

Vitest writes `CACHEDIR.TAG` in its cache directories so backup and archiving tools that recognize the marker can exclude those directories.

### Optional dependency caching

(2026-10-vitest-release-notes)

Vitest 5.0.4 adds an opt-in dependency cache that bypasses static dependency parsing.

### Filesystem module cache environment variables

(2026-11-vitest-release-notes)

Vitest 5.1.1 supports configuring the filesystem module cache through environment variables. [Cache environment variables](https://github.com/vitest-dev/vitest/issues/11859)

### Coverage provider cache storage

(2026-11-vitest-release-notes)

Coverage providers can store data in the filesystem module cache. [Coverage provider cache support](https://github.com/vitest-dev/vitest/issues/11747)

## Telemetry and import diagnostics

### OpenTelemetry SDK setup

(experimental-features)

Set `test.experimental.openTelemetry` to `{ enabled: true, sdkPath: './otel.js' }` and use `browserSdkPath` for the browser SDK. Vitest imports the Node SDK module in the main thread and before each test file. Resolve `sdkPath` relative to the project root and default-export an already-started SDK from a file Node can load directly.

```js
// otel.js
import { NodeSDK } from '@opentelemetry/sdk-node'
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto'

const sdk = new NodeSDK({ serviceName: 'vitest', traceExporter: new OTLPTraceExporter() })
sdk.start()
export default sdk
```

### Import-duration reporting and budgets

(4.1.0; experimental-features)

`test.experimental.importDurations` supports `limit`, `print`, and thresholds for printing slow imports or failing the run (since 4.1.0).

Use `print: 'on-warn'` with the `default`, `verbose`, or `tree` reporter to print a breakdown when an import exceeds `thresholds.warn`. Thresholds default to 100 ms for `warn` and 500 ms for `danger`. The default `limit` is 0 and rises to 10 when printing, failure enforcement, or the UI is enabled.

Run `vitest run --experimental.importDurations.failOnDanger` to fail the run and print the breakdown when an import exceeds `thresholds.danger`, even with `print: false`.

### Node trace timeline

(2026-11-vitest-release-notes)

Vitest adds experimental trace timelines for tests that run in Node. [Node trace timeline](https://github.com/vitest-dev/vitest/issues/11753)

## Custom change detection

### Changed-file providers

(experimental-features)

For `--changed`, set `test.experimental.vcsProvider` to a provider object or a path such as `'./my-vcs-provider.js'` whose module default-exports one. The provider implements `findChangedFiles({ root, changedSince })` and returns a `Promise<string[]>`. `changedSince` is an optional string or boolean. The built-in default is `'git'`.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    experimental: {
      vcsProvider: {
        async findChangedFiles() {
          return JSON.parse(process.env.CHANGED_FILES_JSON ?? '[]')
        },
      },
    },
  },
})
```
