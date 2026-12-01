# Configuration, tooling, and APIs

## Configuration APIs

### Configuration imports

**Stable configuration imports (5.7.0).**

Configuration imports are available without `experimental.serializeConfig`. Import `base` from `astro:config/client` to read the configured base path, and use `astro:config/server` for file and directory paths.

**Experimental configuration imports (5.2.0).**

Set `experimental.serializeConfig: true` to read type-safe configuration exports from project files. Use `astro:config/client` for client-safe values and `astro:config/server` for server-only values.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  trailingSlash: 'always',
  experimental: { serializeConfig: true },
});
```

```js
import { trailingSlash } from 'astro:config/client';
```

### Programmatic configuration helpers (5.4.0)

Import `mergeConfig` and `validateConfig` from `astro/config`. `mergeConfig` applies a partial configuration over a base using the same merge rules as an integration's `updateConfig`, and `validateConfig` validates a configuration value and fills in defaults.

### Config validation after each integration (5.6.0)

Astro validates the config after each integration runs, so each integration must leave a valid config before the next one runs.

### Per-environment Vite configuration (7.2)

Astro deep-merges user settings in `vite.environments.ssr`, `vite.environments.prerender`, and `vite.environments.client` with its internal settings for those environments.

## Development and preview servers

### Allowed hosts for development and preview (5.4.0)

Use `server.allowedHosts` to allow hostnames in the HTTP `Host` header for both `astro dev` and `astro preview`.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  server: { allowedHosts: ['dev.example.local', 'preview.example.local'] },
});
```

Both commands also accept a comma-separated `--allowed-hosts` value.

```sh
astro dev --allowed-hosts=dev.example.local,preview.example.local
astro preview --allowed-hosts=dev.example.local,preview.example.local
```

### Managed background processes

**Managed background development server (7.0.0).**

Run `astro dev --background` to detach once the server is ready and print its URL and PID. A repeated start reports the existing instance, `astro dev status`, `astro dev logs`, and `astro dev stop` manage it, and every dev server exposes `/_astro/status` for health checks.

**Managed background preview servers (7.0.1-7.2.4).**

Run `astro preview --background` to detach once the preview server is ready. Manage it with `astro preview status`, `astro preview logs` (add `--follow` to stream), and `astro preview stop`. In detected agent sessions, set `ASTRO_PREVIEW_BACKGROUND=0` to keep `astro preview` in the foreground.

### Untracked processes and foreground mode

Use `astro dev --ignore-lock` to run a second dev server for the same project outside the scope of `status`, `logs`, and `stop`. It requires foreground mode and is incompatible with `--force`, which replaces the tracked server. In 7.0.1-7.2.4, it was incompatible with explicit or automatic background mode.

Run `astro preview --ignore-lock` to start multiple preview instances for the same project on different ports. The `status` and `stop` subcommands apply to the lockfile-managed instance (7.3).

`astro dev --ignore-lock` and `astro preview --ignore-lock` now start in the foreground when agent detection would otherwise select background mode. Combining `--ignore-lock` with an explicit `--background` still errors (2026-09-astro-release-notes).

### Foreground mode for detected agents on Windows (2026-09-astro-release-notes)

On Windows, `astro dev` and `astro preview` now run in the foreground by default when they detect an agent. Pass `--background` to start an Astro-managed background process.

### CLI flags in background mode (7.2)

`astro dev --background` and `astro preview --background` now pass `--mode`, `--site`, `--base`, `--out-dir`, `--verbose`, `--silent`, and `--open` through to the background process.

### Background server tracking (2026-11-astro-release-notes)

The `status` and `logs` commands treat servers started with `ASTRO_DEV_BACKGROUND=0` or `ASTRO_PREVIEW_BACKGROUND=0` as foreground processes. Background server commands keep a running server’s lock file when the caller lacks permission to signal the process.

### Interactive `astro preview` shortcuts (5.16.0)

In the terminal running `astro preview`, press `o` then Enter to open the preview in your browser, or `q` then Enter to stop the server.

### Dev toolbar placement (5.17.0)

Set `devToolbar.placement` in `astro.config.mjs` to choose the project default. A developer’s preference set through the toolbar UI takes precedence.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  devToolbar: { placement: 'bottom-left' },
});
```

### Experimental Chrome DevTools workspaces (5.13.0)

Enable `experimental.chromeDevtoolsWorkspace` to make your project folder available as a workspace during `astro dev`. Connect the folder in Chrome DevTools to save edits from the Sources panel back to local files.

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { chromeDevtoolsWorkspace: true },
});
```

## Package installation

### Package manager detection (7.0.1-7.2.4)

Astro’s install commands also consult `devEngines` in `package.json` when selecting a package manager.

### Tagged versions in the CLI (2026-10-astro-release-notes)

Astro's CLI can install package versions selected by npm dist-tags as of 7.3.6. In 7.4.4, `astro add` also configures official adapters installed this way, such as with `astro add @astrojs/node@latest`.

### pnpm build approvals in astro add (2026-10-astro-release-notes)

With pnpm 11 or later, `astro add cloudflare` approves the `workerd` build script. Astro 7.3.8 also preserves existing `allowBuilds` approvals in `pnpm-workspace.yaml` on pnpm 11.0 through 11.22.

## Logging

### JSON output and experimental configuration

**Stable JSON logging and handler composition (7.0.0).**

Move `experimental.logger` to top-level `logger` or use `astro dev --json` for a single run. Detected agent sessions can automatically enable background mode with JSON logging, and `logHandlers.compose()` can emit both human-readable and JSON logs.

```js
import { defineConfig, logHandlers } from 'astro/config';

export default defineConfig({
  logger: logHandlers.compose(logHandlers.console(), logHandlers.json()),
});
```

**Experimental JSON logging (6.2.0).**

Set `experimental.logger` to `logHandlers.json()` from `astro/config` for JSON output. From the CLI, pass `--experimentalJson` to `astro dev`, `astro sync`, or `astro build`.

```js
import { defineConfig, logHandlers } from 'astro/config';

export default defineConfig({
  experimental: { logger: logHandlers.json() },
});
```

### Custom logger destinations

**Custom logger entrypoints (7.0.1-7.2.4).**

Set `logger: { entrypoint: './src/logger.js' }` in `astro.config.mjs` to load a custom destination relative to the project root. `../` paths, package specifiers, absolute paths, and `URL` objects such as `new URL('./src/logger.js', import.meta.url)` also work. Astro reports a load failure and falls back to the console logger.

**Custom log destination (6.2.0).**

Point `experimental.logger.entrypoint` at a module that default-exports a factory returning an `AstroLoggerDestination`. Its `write()` method receives an `AstroLoggerMessage`, whose level can be filtered with `matchesLevel()` from `astro/logger`.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  experimental: { logger: { entrypoint: '@org/custom-logger' } },
});
```

```ts
// @org/custom-logger entrypoint
import type { AstroLoggerDestination } from 'astro';
import { matchesLevel } from 'astro/logger';

export default function customLogger(): AstroLoggerDestination {
  return {
    write(message) {
      if (matchesLevel(message.level, 'info')) console.log(message);
    },
  };
}
```

### Runtime logger typing (7.0.1-7.2.4)

Use the exported `AstroRuntimeLogger` interface to type logger functions used at runtime.

### Runtime logger in image services and cache providers (7.3)

Custom image services receive Astro’s runtime logger as an extra hook argument, for example `transform(inputBuffer, transform, imageConfig, logger)`. Custom cache providers receive it in `onRequest({ url, logger }, next)`, and messages from both hooks respect the configured log destination, log level, and `--silent`.

```ts
import type { CacheProvider } from 'astro';

export const cacheHook = {
  async onRequest({ url, logger }, next) {
    logger.warn(`Bypassing cache for ${url.pathname}`);
    return next();
  },
} satisfies Pick<CacheProvider, 'onRequest'>;
```

### Logging failures after streaming begins (2026-11-astro-release-notes)

Errors thrown after a response starts streaming reach the configured `logger` as a single `error` record in both `astro dev` and production.

## Build execution and output

### Programmatic build options (5.4.0)

Pass a second argument to `build()` to generate development-style output with `devOutput: true` or keep the compiler WASM instance alive after the build with `teardownCompiler: false`. The defaults are `devOutput: false` and `teardownCompiler: true`.

```js
import { build } from 'astro';

await build({}, { devOutput: true, teardownCompiler: false });
```

### Build timing report (2026-10-astro-release-notes)

Run `astro build --timings` to print a timing summary when the build finishes, including work such as integration hooks, Markdown plugins, syntax highlighting, and image processing.

### Experimental parallel prerendering (2026-10-astro-release-notes)

Set `experimental.parallelPrerender: true` to use all available CPU cores minus one, or use `experimental: { parallelPrerender: { workers: 4 } }` to cap worker count and memory use. Each worker honors `build.concurrency` independently. Adapters with their own prerenderer, including `@astrojs/cloudflare`, ignore the flag.

### Build failure reporting (2026-10-astro-release-notes)

A prerender error in a custom `src/fetch.ts` pipeline now fails the build with the underlying error when the adapter prerenders in its own runtime. Rendering errors from `glob()` during content sync, such as exceptions from a remark or rehype plugin, also fail the build.

### Build output modification times (2026-11-astro-release-notes)

Astro preserves modification times when copying cached fonts and unchanged public files into the build output. For public files, this uses the resolved public directory and follows source symlinks.

### Vite license output (2026-11-astro-release-notes)

`astro build` preserves the license file generated in `.vite/` when `vite.build.license` is enabled.

## Type checking and component rendering

### TypeScript 7 checking (2026-09-astro-release-notes)

`astro check` rejects TypeScript 7. Its error now points to the experimental workflow for checking `.astro` files with TypeScript 7.1 and `@astrojs/ts-content-mapper`.

### `astro check` exit status (2026-11-astro-release-notes)

`astro check` exits with code `1` if `@astrojs/check` or `typescript` is missing and reports the original error if an installed `@astrojs/check` fails to load. Piped output retains the result summary, and an early pipe close exits with code `1`.

### HTML import types (7.2)

Astro provides types for `.html` imports in TypeScript files outside `.astro` components.

### Container rendering with inlined assets (2026-09-astro-release-notes)

Use `renderComponent()` to render an Astro component with its styles and scripts inlined. Import the component with the `?container` query.

```js
import { experimental_AstroContainer } from 'astro/container';
import TodoList from '../components/TodoList.astro?container';

const container = await experimental_AstroContainer.create();
const html = container.renderComponent(TodoList);
```
