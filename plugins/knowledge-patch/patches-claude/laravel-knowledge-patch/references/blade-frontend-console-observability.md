# Blade, Frontend, Console, and Observability

## Application starter kits and their predecessors

Source: `12.0.0`.

Laravel 12 offers an Inertia 2 and TypeScript starter kit for Svelte alongside its React, Vue, and Livewire kits. Each kit has an AuthKit variant with social sign-in, passkeys, and single sign-on.

Source: `laravel-12-release-notes`.

The Laravel 12 Livewire starter kit uses Laravel Volt and the Tailwind-based Flux UI component library.

Source: `laravel-12-release-notes`.

Laravel Breeze and Laravel Jetstream will receive no further updates following the introduction of the Laravel 12 starter kits.

## Artisan command attributes

Source: `13.0.0`.

A command's `#[Signature]` attribute can declare aliases. Command usage, help, and hidden status can also be declared with attributes.

## Artisan command discovery

Source: `2025-12`.

Override `commandFileFinder()` on the console kernel to customize how Artisan finds command files. Default discovery skips test files while still discovering valid command classes with names ending in `Test` as of 12.43.1.

## Blade function and constant imports

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

In 12.11, Blade's `@use` directive accepts PHP's `function` and `const` import modifiers.

```blade
@use(function App\Support\format_price)
@use(const App\Support\DEFAULT_CURRENCY)
```

## Blade stack conditions

Source: `2025-11`.

Use `@hasStack` to render markup only when a named stack has content.

```blade
@hasStack('scripts')
    @stack('scripts')
@endif
```

## Bootstrap 3 pagination view names

Source: `13.0-upgrade`.

Update direct references to `pagination::default` and `pagination::simple-default` to `pagination::bootstrap-3` and `pagination::simple-bootstrap-3`, respectively.

## Bound attributes on dynamic Blade components

Source: `2026-11-laravel-framework-release-notes`.

In 12.73 and 13.43, Blade renders bound attributes on dynamic class components the same way it renders bindings on the corresponding direct component tag.

## Conditional exception report suppression

Source: `2025-07`.

In `bootstrap/app.php`'s `withExceptions()` callback, register `$exceptions->dontReportUsing(fn (\Throwable $e) => $e instanceof ImportException && $e->isExpected())`. A predicate that returns `true` suppresses reporting for that exception.

## Config file generation

Source: `2025-08`.

Run `php artisan make:config billing` to create `config/billing.php`.

## Context blocks in Blade

Source: `2025-07`.

Use `@context` to render a block when a named context entry exists. The directive exposes its value as `$value`.

```blade
@context('canonical')
    <link rel="canonical" href="{{ $value }}">
@endcontext
```

## Development processes and command runner

Source: `2026-06`.

Run `php artisan dev` to start the registered development processes, and `php artisan dev:list` to see the registered commands and their sources. Starting in 13.18, command registration supports priorities and a failing process stops the other processes.

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.25, `php artisan dev` runs its processes through `@laravel/multiplex`. In 13.30, an application can opt out of vendor and default development commands.

## Disabling view cache timestamp checks

Source: `2025-04`.

Set `'check_timestamps' => false` in `config/view.php` to skip checking source template timestamps against compiled views. Rebuild the cached views with `php artisan view:cache` when deploying changed templates.

## Enum-backed dynamic Blade components

Source: `2025-09`.

`<x-dynamic-component :component="$panel" />` accepts a backed enum in `$panel`. Use the Blade component name, such as `summary-panel`, as the case's backing value.

## Force flag on generated tests

Source: `2025-11`.

Artisan generators that accept `--test` now pass `--force` through to `make:test`. Using both flags can overwrite an existing test file.

## Image processing and JPEG XL

Source: `2026-07`.

Laravel 13.20 introduces first-party image transformations. Load a file from a filesystem disk with `ImageManager::fromStorage()` and render the transformed image with `toBytes()`. Starting in 13.23, `fromStorage()` accepts an enum case for the disk.

Source: `2026-10-laravel-framework-release-notes`.

The Image API supports JPEG XL in 13.37. Use 13.39 or later when reading the dimensions of JXL images.

## Inline Blade templates in class components

Source: `2026-11-laravel-framework-release-notes`.

In 13.43, use `RawTemplate` to identify inline Blade source returned by a class component.

## Isolated Blade includes

Source: `2026-01`.

`@includeIsolated('orders.summary', ['order' => $order])` renders the partial with the supplied data and keeps the parent view's local variables out of the partial's scope.

## JavaScript strings from HTML values

Source: `2025-07`.

`Js::from()` supports `Htmlable` objects. For example, `Js::from(new \Illuminate\Support\HtmlString('<strong>Ready</strong>'))` produces a JavaScript string expression containing the HTML.

## JSON event listings

Source: `2025-04`.

Run `php artisan event:list --json` to get the event and listener list in JSON for scripts.

## Listener discovery opt-out

Source: `2026-05`.

An event listener can opt out of automatic discovery in 13.12, allowing the application to register it explicitly when needed.

## Logger helper return type

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

In 12.31, `logger()` is typed against `Psr\Log\LoggerInterface`. Use the `Log` facade for manager-specific operations such as selecting a channel with `Log::channel('billing')`.

## Monthly log rotation

Source: `2026-07`.

In 13.23, use `'driver' => 'monthly'` with a log file `path` in `config/logging.php` to rotate a channel's files by month. Select the provided channel with `Log::channel('monthly')`.

## Overriding Vite asset paths

Source: `2025-10`.

Subclasses of `Illuminate\Foundation\Vite` can override the protected `assetPath()` method to customize the URLs generated for Vite assets.

## Previous locale on locale updates

Source: `2025-12`.

Read `$event->previousLocale` in a `LocaleUpdated` listener to access the outgoing locale alongside the new locale.

## Readable encrypted environment files

Source: `2026-01`.

`php artisan env:encrypt --readable` leaves environment variable names visible in the encrypted file while encrypting their values.

Source: `2026-09-laravel-framework-release-notes`.

In 13.32, re-encrypting a readable environment file with the same key preserves the ciphertext for unchanged values.

## Selective log context removal

Source: `2025-03`.

Use `Log::withoutContext(['tenant_id'])` to remove specific keys from the context attached to subsequent log entries.

## Translatable pagination navigation label

Source: `2025-07`.

Set the `Pagination Navigation` translation in the locale's JSON language file to localize the pagination navigation's accessible label.

## Unicode in JavaScript output

Source: `13.0-upgrade`.

`Illuminate\Support\Js::from()` now uses `JSON_UNESCAPED_UNICODE` by default. Update output assertions that expect escapes such as `\u00e8`.

## Vite asset preload limit

Source: `2025-05`.

Pass a limit to the preloaded-asset middleware to cap the number of assets it advertises in the response's Link header. For example, register `\Illuminate\Http\Middleware\AddLinkHeadersForPreloadedAssets::class.':5'` in the web middleware group.

## Vite font optimization in Blade

Source: `2026-04`.

Use the `@fonts` Blade directive to render fonts configured through Vite's font optimization support.
