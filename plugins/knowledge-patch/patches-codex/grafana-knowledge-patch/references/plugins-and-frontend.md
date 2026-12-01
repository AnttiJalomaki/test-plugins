# Plugins and Frontend Development

## Installation, manifests, and backend execution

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

### Plugin configuration changes

(12.0.0)

Support for secrets manager plugins, the version field in plugin-to-plugin dependencies, and the `userStorageAPI` toggle have been removed. The `pluginsSriChecks` toggle reached general availability.

### Plugin catalog sorting

(12.0.0-update-2)

The plugin catalog has removed its **Sort by** control.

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

### Plugin marketplace configuration

(2026-10-grafana-grafana-release-notes)

In 13.3.0, move the settings from `[marketplace]` to the renamed section in `config.ini`.

```ini
[plugins_marketplace]
```

### Backend plugin certificate settings

(2026-10-grafana-grafana-release-notes)

13.3.0 forwards SSL certificate environment variables to plugin processes.

### Backend plugin feature discovery

(2026-10-grafana-grafana-release-notes)

13.3.0 exposes OpenFeature provider discovery to backend plugins.

## UI components

### InlineField error content

(11.5.0)

Starting in 11.5.2, the `InlineField` `error` prop accepts a `React.ReactNode`, so validation messages can include markup.

```tsx
import { InlineField, Input } from '@grafana/ui';

<InlineField label="Name" invalid error={<strong>Required</strong>}>
  <Input />
</InlineField>
```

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

## Runtime APIs and extension points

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

### Trace resource attribute links

(12.1.0)

Trace view exposes a link extension point for resource attributes.

### Data source configuration extensions

(12.2.0)

Plugins can contribute components to data source configuration through extension points.

### Plugin link extension paths

(12.3.0)

Plugin link extensions can register paths that previously failed path validation.

### Packaged API client hooks and PATCH requests

(12.3.0-update-2)

The API clients are available as a separate package with hooks for their endpoints. Use lazy hooks to trigger requests explicitly. The clients set PATCH headers automatically.

### Plugin boot data

(12.4.0-update-2)

The `GrafanaBootData` fields `config.apps` and `config.panels` are deprecated.

### Plugin link extensions

(12.4.0-update-2)

Set `openInNewTab: true` on a link extension to open its destination in a new tab. Panel menu link extensions can display icons.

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

### Query editor extension point

(2026-10-grafana-grafana-release-notes)

In 13.3.0, plugins can contribute to the query editor's top toolbar.

## Frontend dependencies

### Router dependency for UI components

(11.5.0-update-2)

The `@grafana/ui` package again declares `react-router-dom` as a dependency.

### UI date and time library

(2026-10-grafana-grafana-release-notes)

13.3.0 enables Luxon by default in the UI.

### Time zone rules

(2026-11-grafana-grafana-release-notes)

12.4.15 and 13.0.13 update `moment-timezone` to `0.6.6` for 2026 time zone changes. 13.2.6 and 13.3.1 update both `moment-timezone` and `easy-tz` for those changes.
