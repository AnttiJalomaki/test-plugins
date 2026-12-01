# Admin, plugins, and UI

## Plugin development and distribution

### Backend capabilities in plugins (2.4.0)

An npm-distributed plugin can define HTTP routes and workflows, register subscribers, export custom modules, and define links between modules.

### Plugin CLI tooling (2.3.0)

`create-medusa-app` can scaffold a plugin. The CLI adds plugin development and database migration generation support, plus `plugin:publish` and `plugin:add`.

### Admin extensions in plugins (2.3.0)

`medusa build:plugin` includes a plugin's Admin extensions. The Admin can also load extensions directly from plugin source.

### Packaged Admin extensions (2.7.0)

Publish a `./admin` export in a plugin's `package.json` so Admin can load its compiled extensions. The build emits ESM and CommonJS entry points. The root app and sources with `medusa-plugin-options.json` continue to load as local extensions.

```json
{
  "exports": {
    "./admin": {
      "import": "./.medusa/server/src/admin/index.mjs",
      "require": "./.medusa/server/src/admin/index.js",
      "default": "./.medusa/server/src/admin/index.js"
    }
  }
}
```

### Plugin Admin environment variables (2.11.0)

The Admin bundler now forwards environment variables to plugin Admin extensions. [Plugin build support](https://github.com/medusajs/medusa/pull/13634)

### Server assets in plugin builds (2.14.0)

Plugin builds now include server assets in the compiled output. [Plugin build change](https://github.com/medusajs/medusa/pull/15110)

### Enabled plugin discovery (2.7.0)

The API exposes a route that reports enabled plugins. [Enabled plugins route](https://github.com/medusajs/medusa/pull/11876)

## Admin routes and view extensions

### Admin extension routes (2.12.0)

Custom Admin routes support React Router's splat and optional segments. Admin also supports custom route ranking. [Route segments](https://github.com/medusajs/medusa/pull/13547) · [Route ranking](https://github.com/medusajs/medusa/pull/13946)

### Admin route extension subpaths (2.7.0)

Admin route extensions now accept an empty subpath. [Route extension change](https://github.com/medusajs/medusa/pull/12030)

### View configuration APIs (2.10.0)

View configuration is feature-flagged and adds a Settings Module, API routes for view configuration, and an API for column introspection. [Feature flag](https://github.com/medusajs/medusa/pull/13171) · [View configuration routes](https://github.com/medusajs/medusa/pull/13177) · [Column introspection](https://github.com/medusajs/medusa/pull/13183)

### Additional columns in entity views (2.11.0)

Admin entity views support configurable additional columns. [Entity view columns](https://github.com/medusajs/medusa/pull/13566)

### DataTable component (2.4.0)

`@medusajs/ui` adds `DataTable` for tables with pagination, sorting, filtering, row selection, and commands.

## Dashboard operations and access

### Admin role-based access control

(2026-11-medusajs-medusa-release-notes)

Starting in 2.22.3, create roles with granular permissions in the Admin dashboard and assign them to Admin users. The dedicated RBAC module supports enforcement across Admin and its API routes and requires an Enterprise license. [RBAC implementation](https://github.com/medusajs/medusa/pull/15620)

### Admin user deletion (2.12.0)

Admin users can delete other users. [User deletion](https://github.com/medusajs/medusa/pull/13960)

### Admin metadata forms (2.5.0)

Edit metadata from the Product Collection and Order pages in Admin.

### Admin defaults for sales channels and stock locations (2.5.0)

Admins can change the default sales channel and the default stock location in the dashboard.

### Customer addresses in Admin (2.7.0)

Manage customer addresses from Admin or use the JS SDK's customer-address operations. [Customer address support](https://github.com/medusajs/medusa/pull/11871)

### Product tag metadata (2.10.0)

Add and edit metadata on product tags from Admin. [Product tag metadata](https://github.com/medusajs/medusa/pull/13272)

### Locations and Shipping pagination (2.11.0)

The Locations and Shipping settings can now display more than 20 locations. [Location listing](https://github.com/medusajs/medusa/pull/13571)

## UI dependencies

### React 19 peer dependencies (2.2.0)

The UI and Icons packages now accept React 19 and React 19 release candidates as peer dependencies.

### React 19 for direct Icons consumers (2.14.0)

If your application installs `@medusajs/icons` directly and uses an earlier React version, upgrade to React 19 or pin the Icons package to an earlier release. [Icons upgrade](https://github.com/medusajs/medusa/pull/14791)

### Vite peer compatibility (2.6.0)

The Vite peer dependency now accepts either Vite 5 or Vite 6.

### Tailwind CSS 4 support

(2026-11-medusajs-medusa-release-notes)

`@medusajs/ui` and `@medusajs/ui-preset` support Tailwind CSS 4. [Tailwind compatibility](https://github.com/medusajs/medusa/pull/17631)

### React Router dependency upgrade (2.13.0)

If your project declares `react-router-dom` directly, update it to `6.30.3` when upgrading. [Security advisory](https://github.com/advisories/GHSA-2w69-qvjg-hvjx)

## Localization and layouts

### Admin menu localization (2.12.0)

Admin menu item extensions support translated labels, and Admin registers a European Portuguese (`pt-PT`) locale. [Translated menu labels](https://github.com/medusajs/medusa/pull/13843) · [European Portuguese locale](https://github.com/medusajs/medusa/pull/13935)

### Right-to-left Admin layouts (2.11.0)

The Admin dashboard supports right-to-left layouts. [Dashboard layout](https://github.com/medusajs/medusa/pull/11252)

### Additional Admin languages

(2.4.0)

Admin adds Macedonian, Romanian, Simplified Chinese, Persian, Czech, Arabic, and Mongolian.

(2.7.0)

Admin adds Lithuanian, Vietnamese, and Korean translations.

### Greek Admin locale (2.5.0)

Admin adds a Greek translation.

### Admin languages and date formatting (2.14.0)

Admin adds British English for European-style date and time formatting, adds Croatian, and completes the Turkish translation. [British English](https://github.com/medusajs/medusa/pull/14902) · [Croatian](https://github.com/medusajs/medusa/pull/14919) · [Turkish](https://github.com/medusajs/medusa/pull/14991)

### Finnish and Swedish Admin locales

(2026-09-medusajs-medusa-release-notes)

Admin adds Finnish (`fi`) and Swedish (`sv`) in 2.21.1. [Finnish](https://github.com/medusajs/medusa/pull/16746) · [Swedish](https://github.com/medusajs/medusa/pull/16808)
