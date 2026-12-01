# Vite development and testing

## Worker configuration and development state

### Vite Worker configuration (batch `2025`)

In dev and build, the Vite plugin resolves the entry Worker config from `configPath`, then `CLOUDFLARE_VITE_WRANGLER_CONFIG_PATH`, then a root `wrangler.jsonc`, `wrangler.json`, or `wrangler.toml`. The plugin applies a `config` object or customizer function after loading the file and defaults the Vite environment name to the Worker name with hyphens replaced by underscores.
```ts
import { cloudflare } from "@cloudflare/vite-plugin";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [cloudflare({ configPath: "./worker/wrangler.jsonc", viteEnvironment: { name: "ssr" } })],
});
```

### Auxiliary Workers in Vite (batch `2025`)

Each `auxiliaryWorkers` entry needs an explicit `configPath`, a programmatic `config`, or both. The entry Worker can reach auxiliary Workers through service bindings. Deploy each auxiliary Worker with `wrangler deploy -c dist/<auxiliary-worker>/wrangler.json`.

### Vite development settings (batch `2025`)

State persists to `.wrangler/state` unless `persistState` supplies a `{ path }` or is set to `false`. `remoteBindings` defaults to `true`, `inspectorPort` defaults to `9229`, and `tunnel: { name: "my-tunnel", autoStart: true }` opens a named tunnel at startup.

## Type declarations

### Runtime types v5 (batch `2026`)

`@cloudflare/workers-types` v5 removes dated entrypoints. The root entrypoint tracks the latest stable compatibility settings, and `@cloudflare/workers-types/experimental` exposes experimental APIs. For types that match a Worker's flags and date, run `wrangler types` and add `./worker-configuration.d.ts` to `compilerOptions.types` in `tsconfig.json`. Use `--include-env=false` to omit the generated binding types or `wrangler types --check` to verify a committed file in CI.

### Module rules affect generated declarations

Wrangler uses the module rules in your configuration's `rules` setting when generating declarations for module imports. Regenerate the declarations after changing those rules so TypeScript sees the current module types.

## Integration tests and request mocks

### Workers Vitest v1 package migration (batch `1`)

Version 1 moves from `@cloudflare/vitest-pool-workers` to `@cloudflare/vitest-plugin`. Update the dependency, package imports, and test TypeScript `types` entries to the new name, or run the codemod to update all three.

```sh
npx @cloudflare/codemods vitest:pool-workers-to-vitest-plugin
```

### Integration tests against production builds (batch `2026`)

Wrangler's `createTestHarness()` serves Workers built with Wrangler or the Workers Vite plugin locally in any Node.js test runner. Use `server.fetch()` to dispatch requests through configured routes and `server.reset()` between tests to reset storage. Use the harness in place of `unstable_startWorker()` or `unstable_dev()` for integration tests.

```js
import { createTestHarness } from "wrangler";

const server = createTestHarness({
  workers: [{ configPath: "./wrangler.jsonc" }],
});
await server.listen();
try {
  const response = await server.fetch("http://example.com/");
  if (!response.ok) throw new Error(`Unexpected status ${response.status}`);
} finally {
  await server.close();
}
```

### Outbound request mocks in Workers tests (batch `1`)

Use the `@msw/cloudflare` integration to mock outbound requests made by Workers under Vitest.

## Artifacts repositories in local development

### Local Artifacts bindings (batch `2026-11-cloudflare-workers-release-notes`)

Artifacts bindings use local repositories by default in Wrangler dev, the Workers Vite plugin, and the Workers Vitest integration. Use the latest Wrangler with Git 2.32 or later on `PATH`. Local repositories emit Artifacts events for testing Workflow subscriptions, and the `remote` returned by `env.ARTIFACTS.create("starter-repo")` points to the local dev session for Git clone and push. Set `remote = true` on the binding to use deployed repositories.

```toml
[[artifacts]]
binding = "ARTIFACTS"
namespace = "default"
```
