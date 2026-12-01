# Data, abilities, and extension APIs

## Registering, discovering, and executing abilities

### Abilities API

*Attribution: `6.9`.*

Plugins can register site actions in a shared, machine-readable registry. The API supports validating and executing registered actions from PHP and through REST endpoints.

### Client-side and server-side abilities in JavaScript

**Client-side abilities**

*Attribution: `7.0`.*

Use the JavaScript Abilities package to define client-side abilities and surface them through the built-in UI and Command Palette. The package also supports hybrid abilities.

**Loading server abilities in JavaScript**

*Attribution: `7.0-guide`.*

Enqueue `@wordpress/core-abilities` to fetch and register server-side abilities through REST, or enqueue `@wordpress/abilities` alone for client-only registration. React components can use `useSelect` with the `core/abilities` store for reactive queries.

### Ability execution filters and validation

*Attribution: `7.1`.*

Integrations can now filter the Abilities API execution lifecycle and supply custom validation.

### Filtering registered abilities

*Attribution: `7.1-guide`.*

`wp_get_abilities()` can now return a filtered set of registered abilities, so clients can narrow discovery at the registry.

### Unified ability exposure

*Attribution: `7.1-guide`.*

Use the single `public` flag to control whether an ability is exposed to external clients.

### JSON Schema for ability clients

*Attribution: `7.1-guide`.*

The Abilities API now prepares JSON Schemas for compatibility with external clients that consume ability definitions.

## AI models, connectors, and plugin credentials

### Core AI client

*Attribution: `7.0`.*

WordPress includes a client for calling generative AI models. Install the optional AI plugin to use it for tasks such as generating images, drafting titles or excerpts, and suggesting alt text.

### AI model preferences

*Attribution: `7.0-guide`.*

Use `WP_AI_Client_Prompt_Builder::using_model_preference()` to specify the order in which the prompt builder should consider models. Pair the ordered preferences with feature detection when the task requires a particular model capability.

### Mixed call types in the AI client

*Attribution: `7.1-guide`.*

`execute_abilities()` now checks whether each call is an ability call before executing it, so it can process responses that mix ability calls with other calls.

### Connectors and authentication metadata

**Connector management**

*Attribution: `7.0`.*

Authenticate AI providers and manage external connections on the dashboard's Connectors screen. It ships with three presets and supports custom connections.

**Connector metadata**

*Attribution: `7.0-guide`.*

Connector metadata supports `api_key` and `none` authentication, and WordPress discovers connectors from the AI client's default provider registry. Use the `wp_connectors_init` action to override connector metadata.

### Secrets API in 7.2 Beta 1

*Attribution: `2026-10-wordpress-release-notes`.*

Use the Secrets API to store plugin credentials such as API keys and authentication tokens. It supports encryption at rest, credential rotation, and customizable storage providers. [Secrets API ticket](https://core.trac.wordpress.org/ticket/66187)

## Fields, DataViews, and DataForm

### Field editing and validation in 6.9

*Attribution: `core-field-guides`.*

Field definitions support `readOnly` to disable editing and `filterBy` for operators and user-input filters. The expanded `edit` controls integrate with validation.

### DataViews persistence and custom layouts in 6.9

*Attribution: `core-field-guides`.*

Use `@wordpress/views` to persist DataViews settings and `children` to supply a custom layout that uses DataViews state and data handling. DataForm adds card and row layouts and updates controlled validation.

### Field types and DataViews layouts

*Attribution: `7.0-guide`.*

Extensions can register custom types in the Field API. DataViews adds Activity and Details layouts.

### Site Editor view and form filters

*Attribution: `7.1`.*

New filters let extensions configure the DataViews and DataForm screens for Pages, Templates, Parts, and Patterns in the Site Editor.

## Custom editor pages and admin interfaces

### Custom Site Editor pages

*Attribution: `7.0`.*

Plugins can build custom Site Editor pages with the `wordpress/boot` package. The Site Editor provides routing and route validation.

### Admin interface theming

*Attribution: `7.1`.*

Use the `ThemeProvider` React component and semantic design tokens to style custom admin interfaces, including color, corner roundness, and cursor styles.

### Accessible admin tooltips

*Attribution: `7.1`.*

Use `wp_get_tooltip()` and `wp_get_toggletip()` to add accessible tooltips and toggletips in admin interfaces.

### Public SVG Icon API

*Attribution: `7.1`.*

Use `wp_register_icon_collection()` and `wp_register_icon()` to make custom SVG icons available in the editor’s icon library. Use `wp_get_icon()` to retrieve an icon in PHP.

## REST menu and template access

### Public menu reads in the REST API

*Attribution: `6.8-guide`.*

Use `rest_menu_read_access` to allow unauthenticated REST reads of navigation menus, menu items, and menu locations.

```php
add_filter( 'rest_menu_read_access', '__return_true' );
```

### Trailing slashes in REST preloads

*Attribution: `6.8-guide`.*

Paths passed to `rest_preload_api_request()` can now include a trailing slash.

### View access to REST templates in 6.6

*Attribution: `core-field-guides`.*

The template REST endpoint allows view access to users with the `edit_post` capability. Editor extensions that only need to read templates can use the view context.

## Queries, options, cron, and metadata

### User-query caching in 6.3

*Attribution: `core-field-guides`.*

`WP_User_Query` caches results by default in the `user-queries` group. Queries that request more than three fields bypass the cache, as do results supplied through `users_pre_query`.

### Large option autoloading in 6.6

*Attribution: `core-field-guides`.*

WordPress can skip autoloading large options when the caller lets it select the autoload behavior. `wp_max_autoloaded_option_size` controls the size threshold and `wp_default_autoload_value` can supply an option-specific default.

### Memory limit for WP-Cron in 6.3

*Attribution: `core-field-guides`.*

`wp-cron.php` raises the PHP memory limit to `WP_MAX_MEMORY_LIMIT` when the current limit is lower. The `cron_memory_limit` filter changes the target for this entry point. Jobs run directly through `wp cron` in WP-CLI use their own process limits.

### Saving custom fields in Bulk Edit in 6.3

*Attribution: `core-field-guides`.*

Use the `bulk_edit_posts` action to save additional data after WordPress processes the bulk edit. The hook runs before WordPress returns the results, so custom fields can be saved as part of the same request.

### File headers prefixed by a PHP opening tag

*Attribution: `7.1-guide`.*

`get_file_data()` now recognizes metadata headers prefixed by an opening `<?` tag.

## HTML processing and URL handling

### HTML token serialization in 6.9

*Attribution: `core-field-guides`.*

`WP_HTML_Processor::serialize_token()` is public, so external code can serialize the current HTML token. `set_modifiable_text()` now rejects script text that would interfere with closing the `SCRIPT` element.

### HTML comment edits in 7.1.1

*Attribution: `2026-09-wordpress-release-notes`.*

`set_modifiable_text()` now protects the surrounding HTML comment from replacement text that would close it early. Retest generated comment text passed to this method when upgrading. [WordPress 7.1.1 release](https://wordpress.org/news/2026/09/wordpress-7-1-1-maintenance-and-security-release/)

### Default HTTPS for schemeless URLs in 6.9

*Attribution: `core-field-guides`.*

Pass `https` first in the `$protocols` array to make `esc_url()`, `esc_url_raw()`, or `sanitize_url()` prepend HTTPS to a bare hostname. For example, `esc_url( 'example.com', array( 'https', 'http' ) )` yields `https://example.com`.

## Interactivity and navigation

### Router region placement in 6.9

*Attribution: `core-field-guides`.*

The Interactivity API router accepts an `attachTo` CSS selector for the parent element where a region is rendered.

### Multiple Interactivity API directives in 6.9

*Attribution: `core-field-guides`.*

Give repeated directives unique IDs to attach multiple instances of the same directive to one element without collisions.

### Interactivity subscriptions and initial URL

*Attribution: `7.0-guide`.*

`watch()` from `@wordpress/interactivity` reruns its callback when any signal read by the callback changes. The server now populates `state.url` during directive processing, so it is available before the first client-side navigation.

### Element-scoped Interactivity API watchers in 7.0

*Attribution: `core-field-guides`.*

Attach a reactive callback to an interactive element with `data-wp-watch="callbacks.sync"`, where `sync` is a callback in the element's store. The callback tracks state changes for that element's lifecycle.

### Interactivity API additions in 7.2 Beta 1

*Attribution: `2026-10-wordpress-release-notes`.*

Interactive blocks can render trusted HTML and manage reactive navigation through the Interactivity API. [Trusted HTML](https://core.trac.wordpress.org/ticket/66246) · [Reactive navigation](https://github.com/WordPress/gutenberg/pull/83092)

### Stale Interactivity API navigation responses in 7.2 RC1

*Attribution: `2026-11-wordpress-release-notes`.*

The Interactivity API prevents an older navigation response from replacing newer content when responses arrive out of order. [WordPress 7.2 RC1 release](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-1/)
