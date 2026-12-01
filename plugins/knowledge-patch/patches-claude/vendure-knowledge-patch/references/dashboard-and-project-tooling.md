# Dashboard and project tooling

## Dashboard installation, migration, and build behavior

### Dashboard installation and build

*Source: `official-changelog-2025-current`.*

`DashboardPlugin` ships in `@vendure/dashboard` from 3.4.0. In 3.7.0, use `useExperimentalBundle` to opt into the prebundled Dashboard, supply user stylesheets or TanStack Router plugin options to the build, and activate plugins in the runtime config to load their Dashboard extensions.

### Dashboard extension migration

*Source: `official-changelog-2025-current`.*

Version 3.6.0 introduces a CLI `codemod` command for moving Dashboard code from Radix to Base UI. As of 3.6.1, Dashboard extensions can use Zod v4 re-exported by `@vendure/dashboard`.

### Dashboard extension compilation

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Dashboard compilation transforms JSX in imports of the server and plugin configs. For imports above the configured source root, the compiler keeps generated files within `outputPath` and remaps the tsconfig `baseUrl` when expanding the source root.

### Dashboard extension builds

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, Dashboard config compilation includes imported JSON and adds JSON import attributes in ESM mode. In 3.8.1, a relative Dashboard build `outDir` resolves against Vite's `root` even when the build runs from another directory.

### Dashboard chunk filenames

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

Dashboard builds generate new JavaScript chunk filenames on every build, even with identical source. This keeps immutable cached chunks from breaking extension pages after a redeploy. Set `disablePlugins.chunkHash` to `true` in the Dashboard Vite plugin options to disable the per-build filename changes.

## Dashboard authentication, shell, and permissions

### Dashboard routing and authentication

*Source: `official-changelog-2025-current`.*

Dashboard extensions can define unauthenticated routes and TanStack Router `validateSearch` in 3.5.0, which also adds bearer-token authentication. The Dashboard honors `authTokenHeaderKey` from 3.5.1, which deprecates the legacy Admin UI plugin's `compatibilityMode`.

### Dashboard shell extensions

*Source: `official-changelog-2025-current`.*

The 3.4.0 login extension API supports custom login UI. Version 3.6.0 adds header `toolbarItems`, function-valued `navSections`, and alert actions rendered as components so they can use hooks, and 3.7.0 adds custom React providers.

### Dashboard permissions

*Source: `official-changelog-2025-current`.*

Dashboard extensions support permissions on navigation items and custom fields from 3.4.3 and `requiresPermissions` on widgets from 3.6.1. From 3.6.3, the Dashboard checks permissions when rendering custom pages and falls back to the original page block if permission to render its replacement is denied.

### Dashboard profile permissions

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The Dashboard profile calls `updateActiveAdministrator`, so staff can edit their own profile without `UpdateAdministrator`.

### Dashboard settings after sign-in

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

Signing in as another user after logout loads that user's settings, including their active channel.

### Dashboard widget positions

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

Set `defaultSize.x` and `defaultSize.y` to place a widget when the user has no saved layout and the requested position is free. Built-in widgets also have new default positions.

## Dashboard forms, queries, and tables

### Dashboard form and query extensions

*Source: `official-changelog-2025-current`.*

From 3.3.6, extensions can supply input and display components for detail-form fields, extend detail and list query documents, and customize ID filtering and fetching in relation selectors. Version 3.5.0 adds conditional page blocks and `handleNestedFormSubmit` for nested forms.

### Dashboard table extensions

*Source: `official-changelog-2025-current`.*

From 3.5.1, a `ListPage` additional column can opt into filtering with `enableColumnFilter: true`. Version 3.5.3 adds a `disabled` option to exclude columns, and 3.7.0 lets plugin extensions set DataTable column-view defaults.

### Dashboard list query and view options

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

`ListPage` now forwards `transformQueryKey` and view options to the underlying list.

### Dashboard extension fields in order details

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, the Dashboard uses the extended order detail query when preloading an order from the list, so extension fields are available when the detail page opens.

### Dashboard list cell renderers

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, components registered with `addDisplayComponent` take precedence for list columns with core cell functions and for `additionalColumns`.

### Dashboard custom-field validation

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Read-only custom fields are optional in Dashboard Zod form schemas.

### Dashboard currency precision

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, money inputs use `moneyStrategyPrecision` for display, blur handling, and the input step size.

### Dashboard country custom fields

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, the Dashboard resolves Country custom fields from `customFields.Region`.

## Dashboard catalog and order operations

### Dashboard inventory and channel operations

*Source: `official-changelog-2025-current`.*

Version 3.5.0 supports editing variant prices in multiple currencies and stock at multiple locations. Version 3.6.1 supports creating a single variant without option groups, and 3.7.2 lets bulk actions assign multiple channels.

### Dashboard order operations

*Source: `official-changelog-2025-current`.*

The Dashboard supports split orders from 3.4.3, surcharges during order modification from 3.5.2, and a refund dialog from 3.5.3. Version 3.5.5 adds an option to recalculate shipping during order modification.

### Dashboard draft orders

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Create a customer and address directly from the draft order editor.

### Dashboard manual payments

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The transaction ID is optional when recording a manual payment in the Dashboard.

### Dashboard promotion usage limits

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The Dashboard accepts promotion usage limits above `1000`.

### Dashboard order line edits

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

The draft order and Modify order pages submit relation custom fields by their input names when changing a line quantity, so the API accepts those edits.

## CLI development and project scaffolding

### CLI project commands

*Source: `official-changelog-2025-current`.*

Version 3.4.0 adds non-interactive CLI operation, and 3.5.0 adds the `schema` command and makes code generation use a schema file. Version 3.7.0 adds `dev`, `build`, and `start` lifecycle commands and a `doctor` project check.

```sh
npx vendure doctor
npx vendure dev
```

### Development watch options

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, `vendure dev` keeps watching after TypeScript compile errors in the server or worker. CLI plugins can use `DevOptions.reloadIgnorePaths` to exclude generated paths from restart triggers.

### CLI support for monorepo dependencies

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The CLI resolves hoisted dependencies in monorepos, including workspaces without a local `node_modules`.

### Project scaffolding

*Source: `official-changelog-2025-current`.*

New projects include the Dashboard starting in 3.5.0, with a Next.js storefront option added in 3.5.2. The 3.7.2 scaffold reads the server port from `VENDURE_SERVER_PORT`.

### TanStack Start storefront scaffolding

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

`@vendure/create` offers TanStack Start as a storefront option.

### Node compatibility

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Version 3.7.3 updates `better-sqlite3` for Node 24 and fixes a scaffold startup crash with Yarn PnP on Node 22.

### Scaffolded runtime and native dependencies

*Source: `2026-10-vendure-core-release-notes`.*

The 3.8.1 scaffold uses `node:24` in its Dockerfile, and the release lists Node.js 22, 24, and 26 as supported. When scaffolding with npm 12, the project allowlists native install scripts for `bcrypt`, `better-sqlite3`, `esbuild`, and `re2`.

### Scaffolded email and environment files

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, the scaffold enables EmailPlugin `devMode` only with `APP_ENV=dev`, sets `NODE_ENV=production` in the Dockerfile, and excludes `.env` from Git and the Docker build context. EmailPlugin warns at startup if `devMode` is enabled in production.

### Project scaffolding failures

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

`@vendure/create` times out after 10 seconds when checking the Docker daemon and after 5 minutes when running `docker compose up`. It exits with code 1 if Docker fails to respond or email templates cannot be copied.

### Platform trial command

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, `vendure add --platform` opens the same trial setup as the Platform entry in `vendure add` and the trial prompt in `@vendure/create`.

## Console linking and login renewal

### Console linking and telemetry

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, `vendure console link` sends the telemetry installation ID when telemetry is enabled so Console can attribute the installation to the linked project.

### Non-interactive Console project linking

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

Pass `--console-project <id|slug>` to skip the project picker. With `--non-interactive`, the command uses the login stored by `vendure auth login`.

```sh
vendure console link --console-project my-project --non-interactive
```

### Console login renewal

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

`vendure auth login` and `vendure auth status` check whether the stored login can be renewed, and `vendure console link` reports expired or revoked logins. `vendure auth status` exits with code 1 when renewal is unavailable, and its `--json` output includes `renewable` and `renewalError`.
