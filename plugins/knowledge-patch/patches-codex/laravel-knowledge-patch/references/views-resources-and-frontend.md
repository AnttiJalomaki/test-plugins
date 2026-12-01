# Views, Resources, and Frontend Integration

## Application starter kits

### Application starter kits and Livewire stack

(`12.0.0`)

Laravel 12 offers an Inertia 2 and TypeScript starter kit for Svelte alongside its React, Vue, and Livewire kits. Each kit has an AuthKit variant with social sign-in, passkeys, and single sign-on.

(`laravel-12-release-notes`)

The Laravel 12 Livewire starter kit uses Laravel Volt and the Tailwind-based Flux UI component library.

### Breeze and Jetstream updates

(`laravel-12-release-notes`)

Laravel Breeze and Laravel Jetstream will receive no further updates following the introduction of the Laravel 12 starter kits.

## Blade rendering and imports

### Disabling view cache timestamp checks

(`2025-04`)

Set `'check_timestamps' => false` in `config/view.php` to skip checking source template timestamps against compiled views. Rebuild the cached views with `php artisan view:cache` when deploying changed templates.

### Context blocks in Blade

(`2025-07`)

Use `@context` to render a block when a named context entry exists. The directive exposes its value as `$value`.

```blade
@context('canonical')
    <link rel="canonical" href="{{ $value }}">
@endcontext
```

### Dynamic Blade components and bound attributes

(`2025-09`)

`<x-dynamic-component :component="$panel" />` accepts a backed enum in `$panel`. Use the Blade component name, such as `summary-panel`, as the case's backing value.

(`2026-11-laravel-framework-release-notes`)

In 12.73 and 13.43, Blade renders bound attributes on dynamic class components the same way it renders bindings on the corresponding direct component tag.

### Blade stack conditions

(`2025-11`)

Use `@hasStack` to render markup only when a named stack has content.

```blade
@hasStack('scripts')
    @stack('scripts')
@endif
```

### Isolated Blade includes

(`2026-01`)

`@includeIsolated('orders.summary', ['order' => $order])` renders the partial with the supplied data and keeps the parent view's local variables out of the partial's scope.

### Blade function and constant imports

(`laravel-12.0.0-framework-changelog-12-part-002`)

In 12.11, Blade's `@use` directive accepts PHP's `function` and `const` import modifiers.

```blade
@use(function App\Support\format_price)
@use(const App\Support\DEFAULT_CURRENCY)
```

### Inline Blade templates in class components

(`2026-11-laravel-framework-release-notes`)

In 13.43, use `RawTemplate` to identify inline Blade source returned by a class component.

## Vite assets and fonts

### Vite asset preload limit

(`2025-05`)

Pass a limit to the preloaded-asset middleware to cap the number of assets it advertises in the response's Link header. For example, register `\Illuminate\Http\Middleware\AddLinkHeadersForPreloadedAssets::class.':5'` in the web middleware group.

### Overriding Vite asset paths

(`2025-10`)

Subclasses of `Illuminate\Foundation\Vite` can override the protected `assetPath()` method to customize the URLs generated for Vite assets.

### Vite font optimization in Blade

(`2026-04`)

Use the `@fonts` Blade directive to render fonts configured through Vite's font optimization support.

## JavaScript output

### JavaScript strings from HTML values

(`2025-07`)

`Js::from()` supports `Htmlable` objects. For example, `Js::from(new \Illuminate\Support\HtmlString('<strong>Ready</strong>'))` produces a JavaScript string expression containing the HTML.

### Unicode in JavaScript output

(`13.0-upgrade`)

`Illuminate\Support\Js::from()` now uses `JSON_UNESCAPED_UNICODE` by default. Update output assertions that expect escapes such as `\u00e8`.

## Resources and JSON:API

### Resource collections from cursor pagination

(`2025-06`)

A cursor paginator can produce a resource collection directly. Return `User::cursorPaginate()->toResourceCollection(UserCollection::class)` to transform the users and retain the cursor pagination information.

### Forcing a resource wrapper

(`2025-08`)

Set `public static $forceWrap = true;` on a `JsonResource` subclass to apply the configured response wrapper even if the resource data already contains a key with that name. With the default wrapper, the resource's own `data` key appears under `data.data`.

### JSON:API resources, links, and sparse fieldsets

(`2026-01`)

Extend `JsonApiResource` to represent Eloquent model attributes and relationships in JSON:API responses.

(`2026-03`)

JSON:API resources support sparse fieldsets and links and set JSON:API response headers.

(`2026-04`)

Send `?fields[articles]=` to request an empty fieldset for articles. An explicit empty fieldset suppresses the type's default fields.

### Keeping keys on an individual resource collection

(`laravel-12.0.0-framework-changelog-12-part-001`)

In 12.49, call `preserveKeys(true)` on the anonymous collection returned by `UserResource::collection($users)` to retain that collection's keys in the serialized response.

```php
$collection = UserResource::collection($users);
$collection->preserveKeys(true);

return $collection;
```

### Resource selection via model attributes

(`laravel-12.0.0-framework-changelog-12-part-001`)

Starting in 12.29, declare the default resource and resource collection classes on the model. Calls to `toResource()` and `toResourceCollection()` can then infer those classes.

```php
use App\Http\Resources\MemberCollection;
use App\Http\Resources\MemberResource;
use Illuminate\Database\Eloquent\Attributes\UseResource;
use Illuminate\Database\Eloquent\Attributes\UseResourceCollection;
use Illuminate\Foundation\Auth\User as Authenticatable;

#[UseResource(MemberResource::class)]
#[UseResourceCollection(MemberCollection::class)]
class User extends Authenticatable {}
```

## Pagination

### Current page URL in paginator output

(`2025-05`)

The paginator's serialized output includes `current_page_url` for the page represented by the result.

### Translatable pagination navigation label

(`2025-07`)

Set the `Pagination Navigation` translation in the locale's JSON language file to localize the pagination navigation's accessible label.

### Page numbers in paginator links

(`2025-08`)

The serialized `links` array from a `LengthAwarePaginator` includes a numeric `page` field for links with a destination page. Clients can use that field directly when rendering pagination controls.

### Bootstrap 3 pagination view names

(`13.0-upgrade`)

Update direct references to `pagination::default` and `pagination::simple-default` to `pagination::bootstrap-3` and `pagination::simple-bootstrap-3`, respectively.

## Translation

### Enum translation replacements

(`2025-12`)

Pass enum cases directly as translation replacements. For a string-backed enum, `__('orders.status', ['status' => OrderStatus::Pending])` substitutes the case's backing value for `:status`.

### Literal delimiters in translations

(`2026-01`)

Pluralized translation messages can contain literal square brackets and curly braces in their message text.

### Typed translation reads

(`2026-06`)

The translator provides typed accessors for callers that expect a particular result type, such as a string or an array.

### Pluralization conditions after spaced separators

(`2026-11-laravel-framework-release-notes`)

In 12.74 and 13.43, `trans_choice()` recognizes conditions after a separator surrounded by spaces. For example, `{0} No reports | {1} One report | [2,*] :count reports` applies the explicit selectors for all three variants.

## Image processing

### First-party image processing

(`2026-07`)

Laravel 13.20 introduces first-party image transformations. Load a file from a filesystem disk with `ImageManager::fromStorage()` and render the transformed image with `toBytes()`. Starting in 13.23, `fromStorage()` accepts an enum case for the disk.

### Returning images from routes

(`laravel-13-framework-changelog-part-001`)

In 13.25, the framework's `Image` implements `Responsable`. Return the image object from a route or controller to send it as an HTTP response.

### Image formats and format conversion

(`laravel-13-framework-changelog-part-001`)

Laravel 13.24 adds HEIC support and expands AVIF support in its image processing API. Laravel 13.25 makes `Image::toFormat()` public for callers choosing an output format.

(`2026-10-laravel-framework-release-notes`)

The Image API supports JPEG XL in 13.37. Use 13.39 or later when reading the dimensions of JXL images.
