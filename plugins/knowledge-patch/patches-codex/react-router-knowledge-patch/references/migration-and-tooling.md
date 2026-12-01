# Migration, Packages, and Tooling

Load this reference for migration, packages, and tooling. Version labels distinguish migration steps and behavior changes; unstable and experimental labels are retained where applicable.

## Runtime requirements and package imports

### Runtime and Vite minimums

*Source: `8.0.0`.*

React Router 8.0 requires Node 22.22.0+, React 19.2.7+, and Vite 7+ for Framework Mode. It supports all Active LTS Node versions and only the latest minor branch of each Maintenance LTS version, so React Router minor releases can raise the Node minimum for Maintenance LTS.

### ESM-only packages

*Source: `8.0.0`.*

React Router's published packages are ESM-only and use ES2022 for their TypeScript `target` and `lib`.

### Removed `react-router-dom`

*Source: `8.0.0`.*

Remove `react-router-dom` from your dependencies. Move `RouterProvider` and `HydratedRouter` imports to `react-router/dom` and all other imports from that package to `react-router`.

### Removed Node install entry points

*Source: `7.6.0`.*

`@react-router/node` removes its old `install` package exports in 7.6.3. Remove imports of those entry points when upgrading.

### Router context in CommonJS (7.6.0)

The CommonJS entry `react-router/dom` shares its copy of React Router with `react-router`. Upgrade to 7.6.0 or later within v7 if hooks imported from `react-router` fail to see the context from the CommonJS DOM `RouterProvider`. [CommonJS export](https://github.com/remix-run/react-router/pull/13497)

## Vite and TypeScript compatibility

### Stable Vite support in Remix v2

*Source: `7.0-guide`.*

Remix v2.7 is the first release with stable Vite support, so you can switch to Vite while still on Remix v2.

### Vite 6 support

*Source: `7.1.0`.*

Framework Mode supports Vite 6 starting in React Router 7.1.0.

### Vite 7 support

*Source: `7.6.0`.*

`@react-router/dev` supports Vite 7 starting in 7.6.3.

### Vite 8 support

*Source: `7.14.0`.*

Framework Mode supports Vite 8 starting in React Router 7.14.0. [Vite 8 support](https://github.com/remix-run/react-router/pull/14876)

### TypeScript 6 support in 7.14.1

*Source: `7.14.0`.*

The `@react-router/dev` peer dependency range includes TypeScript 6 starting in 7.14.1. [TypeScript peer range](https://github.com/remix-run/react-router/pull/14935)

### TypeScript 7 compatibility (8.3.0)

`@react-router/dev`, `@react-router/fs-routes`, `@react-router/remix-routes-option-adapter`, and the Architect, Cloudflare, Express, and Node adapters accept TypeScript 7 in their peer dependency ranges. [TypeScript peer ranges](https://github.com/remix-run/react-router/pull/15317)

## Cloudflare and Express integrations

### Cloudflare development plugin

*Source: `8.0.0`.*

Replace `@react-router/dev/vite/cloudflare` with `@cloudflare/vite-plugin`. `@react-router/dev` dropped Wrangler 3 peer support. [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/)

### Cloudflare development proxy import

*Source: `7.0.0`.*

Replace Remix's `cloudflareDevProxyVitePlugin` with `cloudflareDevProxy` from `@react-router/dev/vite/cloudflare`.

### Cloudflare Workers starter template

*Source: `7.0-announcement`.*

The `cloudflare-d1` starter for new Framework Mode apps includes a deployment pipeline for Cloudflare Workers. [Template](https://github.com/remix-run/react-router-templates/tree/main/cloudflare-d1)

### Wrangler 4 compatibility

*Source: `7.5.0`.*

The optional `wrangler` peer dependency of `@react-router/dev` now accepts Wrangler 4.

### Cloudflare adapter peer dependency (7.6.3)

`@react-router/cloudflare` removes `tsup` from its peer dependencies, so apps only need to keep it if their own tooling uses it. [Cloudflare peer dependencies](https://github.com/remix-run/react-router/pull/13757)

### Express 5 adapter support

*Source: `7.3.0`.*

The `@react-router/express` peer dependency range now includes Express 5.

### Express adapter peer range

*Source: `8.0.0`.*

`@react-router/express` requires `express` in the range `^4.22.2 || ^5`.

### Forwarded host ports in Express

*Source: `7.18.0`.*

When Express trusts the upstream proxy through its `trust proxy` setting, `@react-router/express` can use the port from `X-Forwarded-Host` when constructing the request URL. [Express request host handling](https://github.com/remix-run/react-router/pull/15185)

## Architect request hosts

### Architect request host

*Source: `8.0.0`.*

Remove `useRequestContextDomainName` from `@react-router/architect`'s `createRequestHandler` options. The adapter now uses API Gateway's `requestContext.domainName` by default.

### API Gateway request hosts in Architect

*Source: `7.18.0`.*

Set `useRequestContextDomainName: true` in `@react-router/architect`'s `createRequestHandler` to derive the request URL host from API Gateway's `requestContext.domainName`. This behavior is slated to become the default in v8. [Architect adapter option](https://github.com/remix-run/react-router/pull/15185)

```ts
import { createRequestHandler } from "@react-router/architect";
import * as build from "./build/server/index.js";

export const handler = createRequestHandler({
  build,
  useRequestContextDomainName: true,
});
```

## Scaffolding and package managers

### Agent skill installation during scaffolding

*Source: `8.1.0`.*

`create-react-router` offers to copy the React Router agent skill to `.agents/skills/react-router`. The interactive prompt defaults to yes, and `--yes` and non-interactive runs include the skill by default. Pass `--no-agent-skills` to skip it.

```sh
npx create-react-router@8.1.0 my-app --no-agent-skills
```

### Scaffolding behind a proxy

*Source: `8.0.0`.*

`create-react-router` now uses native `fetch`, which removes the CLI's previous `HTTPS_PROXY` support.

### Deno package manager for scaffolding

*Source: `7.7.0`.*

`create-react-router` can detect Deno 2.0.5 and later as the package manager. With older versions of Deno, select it explicitly with `--package-manager deno`.

```sh
deno run -A npm:create-react-router@7.7.0 my-app --package-manager deno
```

### `nub` package manager support

*Source: `8.2.0`.*

`create-react-router` and `@react-router/dev` detect `nub` for dependency installation during project scaffolding and framework setup, respectively.

## Development commands and production preview

### CLI project root and mode

*Source: `7.6.0`.*

With `--config` or `-c`, the CLI defaults the project root to the Vite config's directory when no root is explicitly supplied. The root can use a `package.json` in an ancestor directory. `--mode` now sets `import.meta.env.MODE` in `routes.ts`, overriding the default of `"development"` for `dev` and `typegen --watch`, or `"production"` for other commands.

### Node development export condition (8.3.0)

`react-router dev` restarts under Node with `--conditions=development` if that condition is missing, enabling resolution of packages' `development` conditional exports. [Dev CLI change](https://github.com/remix-run/react-router/pull/15291)

### Framework Mode production preview

*Source: `7.11.0`.*

After building a Framework Mode app, run `npx vite preview` to preview the production build locally. [Vite preview](https://vite.dev/guide/cli#vite-preview)

### Production preview with SSR disabled (7.12.0)

For a Framework Mode app with `ssr: false`, `vite preview` skips the React Router SSR middleware and serves the SPA build through Vite. [SPA preview behavior](https://github.com/remix-run/react-router/pull/14673)

### JavaScript entry file generation (8.3.1)

`react-router reveal --no-typescript` uses prebuilt JavaScript entry files and no longer requires Prettier at runtime. The flag is deprecated and slated for removal in v9. [Reveal CLI change](https://github.com/remix-run/react-router/pull/15373)

### Bundled Markdown documentation

*Source: `7.17.0`.*

The `react-router` package ships Markdown docs in `node_modules/react-router/docs` for offline use. The bundle excludes generated API reference docs (`api/`), community content (`community/`), and tutorials (`tutorials/`). [Bundled docs](https://github.com/remix-run/react-router/pull/15121)

### React Router v8 upgrade warnings

*Source: `7.16.0`.*

Framework Mode tooling now warns about disabled v8 future flags, including `v8_middleware`, `v8_splitRouteModules`, `v8_viteEnvironmentApi`, `v8_passThroughRequests`, and `v8_trailingSlashAwareDataRequests`. [Future flag warnings](https://github.com/remix-run/react-router/pull/15029)

## Server entries and stream handling

### Web Streams default server entry

*Source: `8.2.0`.*

When a Framework Mode app has no custom `entry.server.tsx`, its default entry uses `renderToPipeableStream` if the app depends on `@react-router/node`, `@react-router/express`, or `@react-router/serve`, and `renderToReadableStream` otherwise. Apps without those dependencies can remove a custom entry that exists solely to enable Web Streams.

### Web Streams opt-in for Node (unstable)

*Source: `8.2.0`.*

Set `future.unstable_enableNodeReadableStream` in `react-router.config.ts` to select `renderToReadableStream` for the default Node server entry. The flag applies only when the app has no custom `entry.server.tsx`.

```ts
import type { Config } from "@react-router/dev/config";

export default {
  future: { unstable_enableNodeReadableStream: true },
} satisfies Config;
```

### Bot detection in the default server entry

*Source: `7.0.0`.*

Upgrade `isbot@3` to `isbot@5` when relying on the built-in server entry. Existing `isbot@4` or `isbot@5` installations and custom `entry.server.tsx` files can keep their current version.

### SPA build dependency in React Router 7.14

Keep `@react-router/node` installed for the default Framework Mode SPA build in v7.14. The build uses it to render the root HTML with `ssr: false`. [SPA build configuration](https://reactrouter.com/how-to/spa#1-disable-runtime-server-rendering)

### Node stream write failures

*Source: `7.16.0`.*

In `@react-router/node`, `writeReadableStreamToWritable` and `writeAsyncIterableToWritable` now wait for `drain` when the destination signals backpressure. Their promises reject if the writable errors or closes mid-stream. [Writable stream handling](https://github.com/remix-run/react-router/pull/15071)

## Static serving and deployment

### Static files in `@react-router/serve`

*Source: `7.0.0`.*

`@react-router/serve` sends prerendered `.data` files with `Content-Type: text/x-turbo`. Its one-year immutable cache policy applies to `build/client/assets`, while prerendered HTML and data use the ordinary static-file policy.

### Static well-known URLs (8.3.1)

The bundled `@react-router/serve` server moved to Express 5 in v8. Starting in 8.3.1, it serves `/.well-known/*` directly from the client build directory, so a file at `build/client/.well-known/assetlinks.json` is available at `/.well-known/assetlinks.json`. [Static serving change](https://github.com/remix-run/react-router/pull/15340)

### Serving Windows builds on Linux

*Source: `7.16.0`.*

`react-router-serve` normalizes path separators in `assetsBuildDirectory`, allowing a server build produced on Windows to serve `/assets/*` when deployed to Linux. [Asset directory normalization](https://github.com/remix-run/react-router/pull/14982)

### Vite base and router basename in 7.15.1

*Source: `7.15.0`.*

`@react-router/dev` supports setting both Vite `base` and React Router `basename` to `/app/` when the app directory is named `app`. The virtual server build now resolves its imports correctly in that configuration. [Base path fix](https://github.com/remix-run/react-router/pull/15027)

## Environment initialization and package resolution

### React 19 environment initialization

*Source: `7.1.0`.*

`@react-router/dev` and `@react-router/serve` initialize `NODE_ENV` when it is unset for compatibility with React 19.

### Router context on Node 22

*Source: `7.1.0`.*

Starting in 7.1.2, `@react-router/dev` uses Node's `module-sync` server condition when the runtime enables it. This fixes development-time router context errors on Node 22.10.0 and later when a library declares React Router as a peer dependency.

### Vite server resolution condition

*Source: `8.1.0`.*

Framework Mode adds the `"node"` Vite server condition only when the app declares a Node server adapter dependency. This keeps Node-specific package exports from being selected by default on other SSR runtimes.

### Vite resolution for external SSR packages (7.7.0)

`@react-router/dev` stops enabling the `module` condition in Vite's `externalConditions` for external SSR dependencies. This affects which exports are selected for packages such as Emotion. [External resolution conditions](https://github.com/remix-run/react-router/pull/13871)

### Package resolution with a custom server entry (7.6.3)

`@react-router/dev` skips its `package.json` resolution checks when the app provides a custom `entry.server.jsx` or `entry.server.tsx`. [Custom server entry resolution](https://github.com/remix-run/react-router/pull/13744)

### CommonJS server build output in v7.14

In React Router 7.14, set `serverModuleFormat: "cjs"` in `react-router.config.ts` to emit a CommonJS server build. The default build format is `"esm"`. [Server module format](https://reactrouter.com/api/framework-conventions/react-router.config.ts#servermoduleformat)
