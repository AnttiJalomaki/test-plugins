# Plugins, frontend APIs, and runtime

## Plugin installation and catalog

### Plugin catalog controls

(11.5.0)

The Enterprise catalog can toggle the frontend sandbox for a plugin. Version-specific installation is disabled for certain plugin types and when a plugin version requires unsupported Angular support.

### Preinstalled plugin dependency URLs

(11.5.0)

Starting in 11.5.10, dependencies of preinstalled plugins no longer inherit the parent plugin's download URL.

### Plugin bulk update lifecycle

(11.6.0)

The plugin CLI's `update-all` command now updates installed plugins without uninstalling them first.

### Connections filtering and bulk updates

(11.6.0-update-2)

In the open-source edition, the **Connections** page has a state filter and an **Update all** action for updating plugins in bulk.

### Plugin CLI compatibility checks

(12.0-upgrade)

`grafana cli plugins install` checks the server version against `grafanaDependency` in the plugin’s `plugin.json`. Choose a compatible release or install from a ZIP if you need to use a release declared incompatible.

### Plugin catalog sorting

(12.0.0-update-2)

The plugin catalog has removed its **Sort by** control.

### Plugin marketplace configuration

(2026-10-grafana-grafana-release-notes)

In 13.3.0, move the settings from `[marketplace]` to the renamed section in `config.ini`.

```ini
[plugins_marketplace]
```

## Plugin manifests, dependencies, and process environment

### Plugin configuration changes

(12.0.0)

Support for secrets manager plugins, the version field in plugin-to-plugin dependencies, and the `userStorageAPI` toggle have been removed. The `pluginsSriChecks` toggle reached general availability.

### Backend plugin environment

(12.4.0)

Backend plugin processes stop inheriting host environment variables by default. From 12.4.2, external AWS plugins receive the AWS SDK credential-chain environment variables, and plugin processes receive `PLUGIN_UNIX_SOCKET_DIR`.

### Plugin route manifests

(12.4.0)

Every entry in `plugin.json` under `routes` must specify `path`.

### Plugin manifest includes

(13.0.0)

Every entry in the `includes` array of `plugin.json` must specify `type`.

```json
{"includes": [{"type": "page", "name": "Settings", "path": "/a/example-app/settings"}]}
```

### Plugin TLS version

(13.2.0)

A plugin feature toggle can enforce TLS 1.3.

### Backend plugin certificate settings

(2026-10-grafana-grafana-release-notes)

13.3.0 forwards SSL certificate environment variables to plugin processes.

### Backend plugin feature discovery

(2026-10-grafana-grafana-release-notes)

13.3.0 exposes OpenFeature provider discovery to backend plugins.

## Plugin extensions and context

### Runtime data source registration

(11.5.0-update-2)

Core supports data sources registered at runtime, so apps can supply data sources dynamically.

### Shared plugin functions

(11.6.0)

A plugin can expose functions through plugin extensions for other plugins to call.

### Plugin component metadata

(11.6.0)

`usePluginComponents` exposes registry metadata for the components it returns.

### Plugin extension APIs

(12.0.0)

Deprecated plugin extension APIs have been removed. Observable APIs expose extension components and links.

### Plugin context typing

(12.1.0)

`usePluginContext` exposes the `PluginMeta` generic. Starting in 12.1.5, plugins also receive `PluginContext` when Scenes is disabled.

### Data source configuration extensions

(12.2.0)

Plugins can contribute components to data source configuration through extension points.

### Plugin link extension paths

(12.3.0)

Plugin link extensions can register paths that previously failed path validation.

### Plugin link extensions

(12.4.0-update-2)

Set `openInNewTab: true` on a link extension to open its destination in a new tab. Panel menu link extensions can display icons.

### Query editor extension point

(2026-10-grafana-grafana-release-notes)

In 13.3.0, plugins can contribute to the query editor's top toolbar.

## Runtime APIs, API clients, and boot data

### Packaged API client hooks and PATCH requests

(12.3.0-update-2)

The API clients are available as a separate package with hooks for their endpoints. Use lazy hooks to trigger requests explicitly. The clients set PATCH headers automatically.

### Plugin boot data

(12.4.0-update-2)

The `GrafanaBootData` fields `config.apps` and `config.panels` are deprecated.

### Plugin API clients

(13.0.0)

The legacy clients in `@grafana/api-clients` are internal. Use the public clients from the package in plugins and integrations.

### Asynchronous data source access

(13.1.0)

Asynchronous data source APIs and hooks are available as replacements for `datasourceSrv`.

### Data source list item type

(2026-10-grafana-grafana-release-notes)

13.3.0 removes the deprecated `isDefault` property from `DataSourceInstanceListItem`.

### Runtime API stability

(2026-10-grafana-grafana-release-notes)

The asynchronous data source APIs and plugin settings APIs are stable in 13.3.0.

## UI components and forms

### InlineField error content

(11.5.0)

Starting in 11.5.2, the `InlineField` `error` prop accepts a `React.ReactNode`, so validation messages can include markup.

```tsx
import { InlineField, Input } from '@grafana/ui';

<InlineField label="Name" invalid error={<strong>Required</strong>}>
  <Input />
</InlineField>
```

### Router dependency for UI components

(11.5.0-update-2)

The `@grafana/ui` package again declares `react-router-dom` as a dependency.

### Select component deprecation

(11.6.0)

`@grafana/ui` deprecates `Select` in favor of `Combobox`.

### Combobox groups

(12.0.0)

Plugin authors can group options in `Combobox`.

### Independent layout gaps

(12.0.0)

Set `columnGap` and `rowGap` independently on `Stack` or `Grid`.

```tsx
import { Grid } from '@grafana/ui';

export function Layout() {
  return (
    <Grid columnGap={2} rowGap={1}>
      <div>First item</div>
      <div>Second item</div>
    </Grid>
  );
}
```

### Toolbar buttons inside forms

(12.0.0-update-2)

`ToolbarButton` from `@grafana/ui` now behaves as a regular action button by default inside a form. Use an explicit submit button to submit the form.

### Drawer custom titles

(12.1.0-update-2)

When a plugin passes a custom title element to `Drawer`, the drawer renders its divider and close button.

### Nested folder picker scope

(12.2.0-update-2)

Pass `rootFolderUID="operations"` to `NestedFolderPicker` to root the picker at the folder with UID `operations`.

### Drawer titles

(12.2.0-update-2)

`Drawer` truncates titles to one line.

### MultiCombobox selection

(12.2.0-update-2)

Selected values can be removed when options are loaded asynchronously. **Select all** also works when only one option is available.

### Collapse prop deprecation

(12.3.0)

The `collapsible` prop on `Collapse` is deprecated.

### Slider input ID

(12.3.0)

`Slider` requires an `inputId` prop, for example `inputId="threshold"`.

### InteractiveTable sorting and pagination

(12.4.0-update-2)

Use `disableSortRemove` to keep sorting active when cycling a column's sort order, or `sortDescFirst` to sort descending first. Changing `data` preserves the current page by default. Set `autoResetPage` to reset to the first page when the data changes.

### Icon-only toolbar buttons

(12.4.0-update-2)

A `ToolbarButton` without children requires `tooltip` or `aria-label`, for example `<ToolbarButton icon="search" aria-label="Search" />`.

### Plugin visualization components

(13.0.0)

The `Gauge` component and the legacy Graph implementation have been removed from `@grafana/ui`. `SeriesIcon` dropped the `noMargin` prop and now omits the margin by default.

### Plugin page loading

(13.2.0)

`PageLoader` is available from `@grafana/ui` and automatically uses custom branding.

## Date formatting, time zones, and UI telemetry

### Date format configuration

(12.2.0-update-2)

Keep date formatting options under `[date_formats]` in the server configuration.

### Faro web vitals attribution

(12.4.0-update-2)

The upgrade to Faro v2 removes the `web_vitals_attribution_enabled` setting.

### UI date and time library

(2026-10-grafana-grafana-release-notes)

13.3.0 enables Luxon by default in the UI.

### Time zone rules

(2026-11-grafana-grafana-release-notes)

12.4.15 and 13.0.13 update `moment-timezone` to `0.6.6` for 2026 time zone changes. 13.2.6 and 13.3.1 update both `moment-timezone` and `easy-tz` for those changes.

## Build toolchains

### Source build toolchain

(11.5.0-update-2)

The 11.5.0 build uses Node.js 22 and Go 1.23.5.

### Go build toolchain

(12.0.0-update-2)

The 12.0.0 release uses Go 1.24.2 for both the open-source and Enterprise builds.

(12.1.0-update-2)

Use Go 1.24.4 to match the release toolchain when building 12.1.0 from source.

(12.2.0-update-2)

The open-source release updates Go to 1.24.6. The Enterprise release notes list a Go dependency update to 1.24.5.

(12.3.0)

The 12.3.0 source build uses Go 1.25.3.

(13.1.1)

Use Go 1.26.5 to match the release toolchain when building from source.

### Build environment

(13.0.0)

The Ubuntu base image moved from 22.04 to 24.04. Source builds use Go 1.25.8.

## Image renderer TLS and certificates

### Image renderer TLS

(11.6.0)

The image renderer supports TLS when running as a plugin.

### Image Renderer custom certificate authorities

(12.1.0)

Starting in 12.1.9, Image Renderer supports custom CA certificates.

## HTTP listeners and compression

### HTTP compression

(13.0.0)

HTTP responses use gzip by default. To turn it off, set `enable_gzip = false` under `[server]`.

### Unix socket listeners

(13.0.0)

The HTTP server can listen on TCP and a Unix domain socket at the same time. Unix domain sockets also support HTTPS and HTTP/2.

## Live and remote caching

### Live feature toggles

(12.0.0)

The experimental `queryOverLive` and `live-service-web-worker` toggles have been removed.

### Memcached configuration

(12.1.0)

Enterprise caching has removed the Memcached `reconnect_interval` setting.

### Enterprise caching with OAuth passthrough

(12.3.0)

Enterprise query caching skips data sources configured with `oauthPassThru=true`.

### Live client queue

(12.4.0)

Use `client_queue_max_size` to configure the maximum size of a Live client’s queue.

### Redis remote cache sockets

(13.0.0)

With `type = redis` under `[remote_cache]`, set `connstr = addr=/run/redis/redis.sock,network=unix` to connect over a Unix socket.

### Live push permissions

(13.0.0)

Publishing to Live is now subject to RBAC checks. Review the permissions of service accounts used to push streams.

### Live Redis URLs

(13.2.0)

For Live high availability, `ha_engine_address` accepts `redis://` and `rediss://` connection URLs. Use `rediss://` for TLS.

```ini
ha_engine_address = rediss://redis.example.com:6379
```

## Unified Storage and database settings

### PostgreSQL TLS for Unified Storage

(11.5.0)

Unified Storage supports PostgreSQL `verify-full` mode. It prefers TLS when the main database configuration uses SSL.

### Experimental Storage UI removal

(11.5.0-update-2)

The experimental Storage UI has been removed.

### Storage configuration

(12.1.0)

Storage migrations honor `migration_locking`. Unified Storage honors the `GF_DATABASE_URL` override.

### Unified Storage migrations

(12.4.0-update-2)

Unified Storage runs resource data migrations at server startup.

### SQLite journal mode

(13.2.0)

Disabling `wal` reverts the journal mode on an existing SQLite database.

### Unified Storage garbage collection

(13.2.0)

Garbage collection defaults to dry run off. Enable dry run explicitly to preview what collection would delete.

### Unified Storage namespace mismatch

(2026-09-grafana-grafana-release-notes)

In 12.4.12, Unified Storage returns HTTP `403 Forbidden` for a namespace mismatch. Clients that previously handled the `500` response can treat the mismatch as an authorization failure.

### Unified Storage cleanup default

(2026-10-grafana-grafana-release-notes)

13.3.0 enables automatic cleanup of deleted resources by default.
