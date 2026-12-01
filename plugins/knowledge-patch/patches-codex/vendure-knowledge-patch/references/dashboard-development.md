# Dashboard Development

## Installation, compilation, and extension migration

### Dashboard installation and build [^o]

`DashboardPlugin` ships in `@vendure/dashboard` from 3.4.0. In 3.7.0, use `useExperimentalBundle` to opt into the prebundled Dashboard, supply user stylesheets or TanStack Router plugin options to the build, and activate plugins in the runtime config to load their Dashboard extensions.

### Dashboard extension migration [^o]

Version 3.6.0 introduces a CLI `codemod` command for moving Dashboard code from Radix to Base UI. As of 3.6.1, Dashboard extensions can use Zod v4 re-exported by `@vendure/dashboard`.

### Dashboard extension compilation [^s]

Dashboard compilation transforms JSX in imports of the server and plugin configs. For imports above the configured source root, the compiler keeps generated files within `outputPath` and remaps the tsconfig `baseUrl` when expanding the source root.

### Dashboard extension builds [^t]

In 3.7.4, Dashboard config compilation includes imported JSON and adds JSON import attributes in ESM mode. In 3.8.1, a relative Dashboard build `outDir` resolves against Vite's `root` even when the build runs from another directory.

### Dashboard chunk filenames [^n]

Dashboard builds generate new JavaScript chunk filenames on every build, even with identical source. This keeps immutable cached chunks from breaking extension pages after a redeploy. Set `disablePlugins.chunkHash` to `true` in the Dashboard Vite plugin options to disable the per-build filename changes.

## Routing, authentication, and shell extensions

### Dashboard routing and authentication [^o]

Dashboard extensions can define unauthenticated routes and TanStack Router `validateSearch` in 3.5.0, which also adds bearer-token authentication. The Dashboard honors `authTokenHeaderKey` from 3.5.1, which deprecates the legacy Admin UI plugin's `compatibilityMode`.

### Dashboard shell extensions [^o]

The 3.4.0 login extension API supports custom login UI. Version 3.6.0 adds header `toolbarItems`, function-valued `navSections`, and alert actions rendered as components so they can use hooks, and 3.7.0 adds custom React providers.

### Dashboard settings after sign-in [^n]

Signing in as another user after logout loads that user's settings, including their active channel.

## Forms, queries, and custom fields

### Dashboard form and query extensions [^o]

From 3.3.6, extensions can supply input and display components for detail-form fields, extend detail and list query documents, and customize ID filtering and fetching in relation selectors. Version 3.5.0 adds conditional page blocks and `handleNestedFormSubmit` for nested forms.

### Dashboard custom-field validation [^s]

Read-only custom fields are optional in Dashboard Zod form schemas.

### Dashboard list query and view options [^s]

`ListPage` now forwards `transformQueryKey` and view options to the underlying list.

### Dashboard extension fields in order details [^t]

In 3.7.4, the Dashboard uses the extended order detail query when preloading an order from the list, so extension fields are available when the detail page opens.

### Dashboard list cell renderers [^t]

In 3.7.4, components registered with `addDisplayComponent` take precedence for list columns with core cell functions and for `additionalColumns`.

### Dashboard country custom fields [^t]

In 3.7.4, the Dashboard resolves Country custom fields from `customFields.Region`.

## Tables, widgets, and permissions

### Dashboard table extensions [^o]

From 3.5.1, a `ListPage` additional column can opt into filtering with `enableColumnFilter: true`. Version 3.5.3 adds a `disabled` option to exclude columns, and 3.7.0 lets plugin extensions set DataTable column-view defaults.

### Dashboard permissions [^o]

Dashboard extensions support permissions on navigation items and custom fields from 3.4.3 and `requiresPermissions` on widgets from 3.6.1. From 3.6.3, the Dashboard checks permissions when rendering custom pages and falls back to the original page block if permission to render its replacement is denied.

### Dashboard widget positions [^n]

Set `defaultSize.x` and `defaultSize.y` to place a widget when the user has no saved layout and the requested position is free. Built-in widgets also have new default positions.

## Catalog, order, and profile operations

### Dashboard inventory and channel operations [^o]

Version 3.5.0 supports editing variant prices in multiple currencies and stock at multiple locations. Version 3.6.1 supports creating a single variant without option groups, and 3.7.2 lets bulk actions assign multiple channels.

### Dashboard currency precision [^t]

In 3.7.4, money inputs use `moneyStrategyPrecision` for display, blur handling, and the input step size.

### Dashboard order operations [^o]

The Dashboard supports split orders from 3.4.3, surcharges during order modification from 3.5.2, and a refund dialog from 3.5.3. Version 3.5.5 adds an option to recalculate shipping during order modification.

### Dashboard draft orders [^s]

Create a customer and address directly from the draft order editor.

### Dashboard manual payments [^s]

The transaction ID is optional when recording a manual payment in the Dashboard.

### Dashboard promotion usage limits [^s]

The Dashboard accepts promotion usage limits above `1000`.

### Dashboard profile permissions [^s]

The Dashboard profile calls `updateActiveAdministrator`, so staff can edit their own profile without `UpdateAdministrator`.

### Dashboard order line edits [^n]

The draft order and Modify order pages submit relation custom fields by their input names when changing a line quantity, so the API accepts those edits.

[^o]: Source: `official-changelog-2025-current`. Versions are stated in the individual guidance.
[^s]: Source: `2026-09-vendure-core-release-notes` (3.7.3).
[^t]: Source: `2026-10-vendure-core-release-notes`. Version-specific guidance identifies 3.7.4 or 3.8.1 where supplied.
[^n]: Source: `2026-11-vendure-core-release-notes` (3.8.2).
