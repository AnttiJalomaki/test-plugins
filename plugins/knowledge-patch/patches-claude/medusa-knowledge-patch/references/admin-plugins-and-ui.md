# Admin, plugins, and UI

## Plugin development and packaging

### Plugin development commands
Version boundary: Added in 2.3.0

The CLI supports plugin development, builds, database migration generation, and the `plugin:publish` and `plugin:add` commands. Use `create-medusa-app` to scaffold a plugin.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Admin extensions in plugins
Version boundary: Added in 2.3.0

Medusa can load Admin extensions from plugins and from source. Plugin builds include Admin extensions.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Backend capabilities in plugins
Version boundary: Added in 2.4.0

A plugin distributed as an npm package can define HTTP routes and workflows, register subscribers, export custom modules, and define links between modules.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Admin extensions in packaged plugins
Version boundary: Changed in 2.7.0

Authors of packaged Admin extensions must add the `./admin` export to the plugin's `package.json` so the dashboard can import the built extensions. The root app and sources containing `medusa-plugin-options.json` still load as local extensions through a virtual module.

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

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Enabled plugins API
Version boundary: Added in 2.7.0

An API route lists the enabled plugins.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Environment variables in plugin Admin extensions
Version boundary: Added in 2.11.0

The Admin bundler forwards environment variables to Admin extensions supplied by plugins.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Server assets in plugin builds
Version boundary: Changed in 2.14.0

Plugin builds now include server assets in their output.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

## Admin routes and UI dependencies

### React 19 peer dependency support
Version boundary: Changed in 2.2.0

The UI and icon packages include React 19 and its release candidate in their React peer dependency ranges.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### DataTable component
Version boundary: Added in 2.4.0

`@medusajs/ui` exports `DataTable`, an opinionated component built on `Table` and `@tanstack/react-table` that supports pagination, sorting, filtering, row selection, and commands.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Vite peer dependency
Version boundary: Changed in 2.6.0

Either Vite 5 or Vite 6 can satisfy the Vite peer dependency.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Admin route extension subpaths
Version boundary: Changed in 2.7.0

Admin route extensions accept empty subpaths.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Custom Admin route matching
Version boundary: Added in 2.12.0

Custom Admin routes support React Router splat and optional segments. Admin also supports ranking custom routes.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### React Router dependency upgrade
Version boundary: Changed in 2.13.0

Medusa upgrades `react-router-dom` to `6.30.3` for a security fix. If your project installs `react-router-dom` directly, upgrade it to `6.30.3`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### React 19 for direct Icons consumers
Version boundary: Changed in 2.14.0

If you install the Icons package directly and still use an earlier React version, you may need to upgrade React to 19 or pin Icons to an earlier release.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Tailwind CSS 4 support
Version boundary: Added in 2.22.3

Medusa UI and its UI preset support Tailwind CSS 4.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Dashboard views and settings

### Admin metadata forms
Version boundary: Added in 2.5.0

Merchants can edit metadata on the Product Collection and Order pages in Admin.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Admin defaults for sales channels and stock locations
Version boundary: Added in 2.5.0

Admins can update the default sales channel and default stock location from the dashboard.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Customer addresses in Admin
Version boundary: Added in 2.7.0

Admins can add customer addresses from the dashboard, with JavaScript SDK support for customer addresses.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### View configuration APIs
Version boundary: Added in 2.10.0

Medusa adds feature-flagged view configuration routes and an API for column introspection.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Additional columns in entity views
Version boundary: Added in 2.11.0

Admin entity views support configuring additional columns.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Locations & Shipping pagination
Version boundary: Changed in 2.11.0

The Locations & Shipping settings page can browse beyond the first 20 locations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Admin user deletion
Version boundary: Added in 2.12.0

Admin users can delete other users as an interim capability ahead of a fuller permissions system.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

## Admin locales and layout

### Additional Admin languages
Version boundary: Added in 2.4.0

Medusa Admin adds Macedonian, Romanian, Simplified Chinese, Persian, Czech, Arabic, and Mongolian.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Greek Admin locale
Version boundary: Added in 2.5.0

Medusa Admin is available in Greek.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Additional Admin languages
Version boundary: Added in 2.7.0

The dashboard adds Lithuanian, Vietnamese, and Korean translations.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Right-to-left Admin layouts
Version boundary: Added in 2.11.0

The Admin dashboard supports right-to-left layouts.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Admin localization
Version boundary: Added in 2.12.0

Admin menu item extensions support translated labels. Admin also registers the Portuguese (Portugal) locale (`pt-PT`).

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Admin languages and date formatting
Version boundary: Added in 2.14.0

Admin adds Croatian and a British English option for European-style date and time formatting. The Turkish translation is now complete.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Finnish and Swedish Admin locales
Version boundary: Added in 2.21.1

Admin is available in Finnish (`fi`) and Swedish (`sv`).

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>
