# Storefront

## Routing, SEO, navigation and headless URLs

### Agentic file paths

(Source: `6.7.13.0`.)

Agentic filename matching is case-insensitive, so both `/AGENTS.md` and `/agents.md` work. Keep using lowercase extension templates or merchant overrides with the standard `/AGENTS.md` URL.

### Breadcrumb context

(Source: `upgrade-guide-6.7`.)

Pass the full `SalesChannelContext` to the Storefront Twig helpers, for example `{{ sw_breadcrumb_full(category, context) }}` and `{{ sw_breadcrumb_full_by_id(category.id, context) }}`.

### Breadcrumbs for categories hidden from navigation

(Source: `2026-10-shopware-shopware-release-notes`.)

Products can use a hidden main category or sole assigned category for their breadcrumbs on product pages, in `GET /store-api/breadcrumb/{id}` and in exports. Automatic selection among several categories prefers visible categories and excludes inactive categories.

### Canonical URLs for paginated listings

(Source: `6.7.13.0`.)

Paginated Storefront listings now include the page number in their canonical URL.

### Category Twig helpers move to 6.9 removal

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`category_url` and `category_linknewtab` remain available in 6.8. Migrate templates to `category.seoUrl` on a `SalesChannelCategoryEntity` and `category.shouldOpenInNewTab` before 6.9.

### Crawling product feed tracking links

(Source: `6.7.13.0`.)

Storefront `robots.txt` now emits `Allow: /*referringSalesChannel=` so crawlers can load tracked product feed landing pages. The parameter-free URL is canonical. Subscribe to `RobotsPageLoadedEvent` to add an equivalent directive for extension-specific tracking parameters.

### Custom Storefront route names

(Source: `upgrade-guide-6.7`.)

Allow Storefront controller routes whose names lack the standard `frontend`, `widgets` or `payment` prefix in `storefront.yaml`.

```yaml
storefront:
    router:
        allowed_routes:
            - my_plugin.example
```

### Headless sales channel sitemaps

(Source: `2026-10-shopware-shopware-release-notes`.)

`sitemap:generate`, the scheduled task and live `GET /store-api/sitemap` include headless channels with an external storefront domain for the requested language. Each `<loc>` uses the external domain and headless SEO path. Serve or proxy sitemap files from the configured sitemap filesystem, or fetch them through `GET /store-api/sitemap/{filePath}`. An unforced `sitemap:generate` skips a channel and language locked by another generator. Catch `Shopware\Core\Content\Sitemap\Exception\AlreadyLockedException` for that lock condition.

### Homepage detection for hreflang

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Pass `$homepage` explicitly when constructing `HreflangLoaderParameter`. When omitted, the fallback to `frontend.home.page` is restored in 6.7.16.0 and removed in 6.8.

### Localized product URLs

(Source: `2026-09-shopware-shopware-release-notes-2`.)

The 6.7.14.0 `hreflang` generator accounts for the storefront base path, parent variants, and configured canonical products.

### Navigation caching and category overrides

(Source: `upgrade-guide-6.7`.)

Vary the main navigation cache for dynamic category output via `CategoryLevelLoaderCacheKeyEvent`, and use `NavigationRoute::ALL_TAG` in place of the deprecated `NavigationRoute::buildName()`. The route now returns full levels along the active path, including sibling categories of its ancestors.
Set `hasChildren` within the category loop when overriding `layout/navigation/offcanvas/categories.html.twig`. Render the link when the category is a non-folder or has children.

### SEO URL query precedence and route identity

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Query values stored in `seo_url.path_info` take precedence over browser-supplied values of the same name. `seo_url.route_name` accepts 255 characters. Indexing one route for an entity leaves its other routes alone, and changes to the technical target preserve merchant-edited SEO paths. `PATCH /api/_action/seo-url/canonical` keeps the requested route when several routes serve the same entity.

### SEO URL resolution for repeated entities

(Source: `upgrade-guide-6.7`.)

Replace `SeoResolverData::get($definition, $id)` with `getAll($definition, $id)` and apply the SEO URL to each returned entity. Multiple instances with the same definition and ID may need the URL.

### SEO URL template regeneration

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Changing `seo_url_template.template` through any write path queues regeneration on the `async` transport for the affected storefront or headless route. Identical writes and inserts with an empty or null template skip regeneration.

### SEO URLs and feeds for headless channels

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Mark each external storefront domain with `sales_channel_domain.is_external_storefront` to generate headless SEO URLs. The seeded headless templates use `seo_url_template.is_headless` and the route names `store-api.product.detail`, `store-api.category.detail`, and `store-api.landing-page.detail`. Relative paths are prefixed with each flagged domain's URL, and an absolute per-channel template is used as given. Product export feeds can select a headless channel.

### SEO URLs for app Storefront routes

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Declare translated static paths or entity-based SEO templates under `<storefront>` in `manifest.xml`. A static route uses the domain's language and targets the `storefront-<name>` script hook unless the `hook` attribute overrides it. Installation or update fails on path conflicts. For an entity route, declare read access to the entity and the template's associations. The app's own custom entities are covered automatically, and each hook can be claimed by only one app.

```xml
<storefront>
    <seo-url name="imprint">
        <path>imprint</path>
        <path lang="de-DE">impressum</path>
    </seo-url>
    <entity-seo-url name="blog-detail" entity="ce_blog">
        <default-template>blog/{{ ceBlog.translated.title }}</default-template>
    </entity-seo-url>
</storefront>
```

Link to the entity page with `seoUrl('frontend.script_endpoint', { hook: 'blog-detail', id: entity.id })` and read its ID as `hook.query.id` inside the script. Merchants can edit `storefront.app.<appName>.<name>` in **Settings > SEO**. App updates preserve those templates unless the route's entity changes. URLs follow entity writes, can be rebuilt with `dal:refresh:index` and are marked deleted while the app is inactive or uninstalled.

### SEO URLs for link categories

(Source: `6.7.13.0`.)

`NavigationPageSeoUrlRoute` now generates SEO URLs for link categories, including categories converted from pages to links. On existing shops, category indexing regenerates those URLs, for example through `bin/console dal:refresh:index`.

### Store API SEO URL responses and caching

(Source: `2026-10-shopware-shopware-release-notes`.)

`sw-include-seo-urls` now populates `seoUrls` for headless products, categories and landing pages. Include the request header in custom cache keys or honor `Vary`. An empty header counts as absent.

### Storefront country-state POST route

(Source: `2026-11-shopware-shopware-release-notes-3`.)

The Storefront POST route for loading a country's states is deprecated.

### Storefront link categories redirect

(Source: `6.6.10.21`.)

Opening a storefront category of type `link` redirects visitors to the category's configured target.

### Storefront robots tag

(Source: `upgrade-guide-6.7`.)

Set the Storefront robots meta tag in **Settings > Basic information > Robots Meta Tag**.

### Storefront route identity

(Source: `upgrade-guide-6.7`.)

Use `activeRoute` in Twig and `window.activeRoute` in JavaScript. For styles that used `.is-ctl-*` or `.is-act-*`, use the `.is-active-route-*` class and convert route dots to hyphens, as in `is-active-route-{{ activeRoute|replace({'.': '-'}) }}`.

### Thumbnail crawling

(Source: `2026-10-shopware-shopware-release-notes`.)

The default Storefront `robots.txt` now includes `Allow: /thumbnail/*?ts=`.

### Typed Storefront domain loading

(Source: `6.7.13.0`.)

`Shopware\Storefront\Framework\Routing\AbstractDomainLoader::loadDomains()` returns a `DomainCollection` of `DomainStruct` objects keyed by URL. Read values with `$domains->get($url)` and object properties such as `$domain->url`. Implement `loadDomains()` in decorators before 6.8 makes it abstract and removes `load()`.

## Templates, forms, cookies and accessibility

### Address manager Twig variable

(Source: `6.7.13.0`.)

Use `addressType` in overrides of `address-manager-modal-list.html.twig`, `address-manager-modal-create-address.html.twig` and `address-manager-item.html.twig`. The deprecated `type` variable is removed in 6.8.

### App scripts for cookie consent

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Put scripts under `Resources/scripts/cookie-group-collect/` to modify or remove collected consent groups and entries for the current sales channel. The hook runs after plugin and manifest cookies are collected and supplies `cookieGroups`, the sales channel context, and `services.repository`, `services.store`, and `services.config`, so an app can drop its manifest cookies when its payment method is inactive. Older versions ignore the hook.

### Breadcrumb separator

(Source: `upgrade-guide-6.7`.)

Use `breadcrumbDivider` in `layout_breadcrumb_container` for a custom separator. It supplies `--bs-breadcrumb-divider` and replaces the deprecated `layout_breadcrumb_placeholder` block.

### Button text for `FormFieldToggle`

(Source: `6.7.13.0`.)

On the controlling field, set `data-form-field-toggle-button-target="#submit-button"` to select the submit button and `data-form-field-toggle-button-text="Unsubscribe"` for the label used when the toggle target is hidden.

### Buy button loader

(Source: `2026-10-shopware-shopware-release-notes`.)

`AddToCartPlugin` disables the matching buy button in flight. Its `loadingIndicatorPosition` option accepts `before`, `after` or `inner` (default). Release the button early by dispatching `removeLoader` on the form or calling `removeLoadingIndicator()` on the plugin.

### Buy widget form options and quantity blocks

(Source: `2026-11-shopware-shopware-release-notes-2`.)

In `buy-widget-form.html.twig`, extend `addToCartOptions` and `quantitySelectorOptions` to change the corresponding data attributes. Override the new `buy_widget_buy_quantity_input_group_legend`, `buy_widget_buy_quantity_input_group_button_minus`, `buy_widget_buy_quantity_input_group_input`, `buy_widget_buy_quantity_input_group_button_plus` and `buy_widget_buy_quantity_input_group_unit` blocks for individual quantity controls.

### Checkout form storage

(Source: `2026-10-shopware-shopware-release-notes`.)

`CheckoutCustomerStorage` persists terms and revocation checkboxes and the customer comment in browser session storage. `CheckoutCustomerStorageReset` clears those values. Preserve its `data-checkout-customer-storage-reset` binding in theme overrides of the emptied cart and off-canvas cart, the order confirmation, and the logout landing page.

### Clearing browser data on customer logout

(Source: `2026-09-shopware-shopware-release-notes-1`.)

`storefront.security.clear_site_data_on_logout` is disabled by default and accepts only `cache`, `cookies`, and `storage`. Storage clearing affects same-origin PWAs and service workers, cookie clearing can sign the merchant out of Administration on the same registrable domain, and cache clearing forces assets to reload. It requires a trustworthy origin and Safari ignores it on the logout redirect.

```yaml
storefront:
    security:
        clear_site_data_on_logout: ['storage']
```

### Committed Storefront quantity events

(Source: `2026-10-shopware-shopware-release-notes`.)

The committed quantity change event in cart, off-canvas cart and checkout carries `detail.submitImmediately: true`. Form handlers can use it to bypass debounce and cancel a pending update.

### Cookie group registration

(Source: `upgrade-guide-6.7`.)

Fetch registered groups through `/store-api/cookie-groups`. In plugins, replace the deprecated `CookieProviderInterface` decorators with an event listener. Twig overrides should replace `snippet_name` and `snippet_description` with `name` and `description`.

```php
use Shopware\Core\Content\Cookie\Event\CookieGroupCollectEvent;
use Shopware\Core\Content\Cookie\Struct\CookieEntry;
use Shopware\Core\Content\Cookie\Struct\CookieGroup;

final class PluginCookieListener
{
    public function __invoke(CookieGroupCollectEvent $event): void
    {
        $group = new CookieGroup('myPlugin.cookieGroup');
        $group->setEntries([new CookieEntry('my-cookie')]);
        $event->cookieGroupCollection->add($group);
    }
}
```

### Custom captcha validation

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Implement `AbstractCaptcha::validate(Request $request, array $captchaConfig): ConstraintViolationList`, returning an empty list for success. Direct subclasses retain the legacy delegation until 6.8, but subclasses of built-in captchas must migrate now because their parent classes implement `validate()` directly. Non-AJAX reCAPTCHA failures render as form errors, and a missing token uses `CaptchaException::RECAPTCHA_TOKEN_REQUIRED_VIOLATION`.

### Custom fields in essential characteristics

(Source: `2026-10-shopware-shopware-release-notes`.)

`lineItem.payload.features[].value.display` holds resolved labels for `select` and `entity` fields and a float using the current currency and tax state for `price`. Keep `display` optional in `component/product/feature/types/feature-custom-field.html.twig` overrides because older line items omit it.

### Essential characteristics label snippets

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Update `customFields.<name>` in the context language's snippet set to change an essential characteristic's label in the cart, checkout and recalculated orders. The custom field's configured label supplies the fallback for a missing or empty snippet or one containing only the technical name.

### Image CMS minimum height

(Source: `6.7.13.0`.)

Apply `config.minHeight.value` in headless rendering only when `config.displayMode.value === 'cover'`, using `340px` as the cover fallback. New image elements start with an empty `minHeight`, and the Administration clears it when switching away from cover mode.

### Line item reference price override

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Customize reference prices through `component_line_item_reference_price` in `storefront/component/line-item/element/total-price.html.twig`.

### Passive privacy notice snippets

(Source: `2026-10-shopware-shopware-release-notes`.)

With `core.loginRegistration.requireDataProtectionCheckbox` disabled, contact and newsletter forms use `contact.privacyNoticeInformation` and forms with terms use `general.privacyNoticeInformation`. The corresponding modal keys are `contact.privacyNoticeTextModal` and `general.privacyNoticeTextModal`. Regular registration uses `account.registerSubmit`, and checkout registration and guest-order authentication use `checkout.registerSubmit`.

### Payment selection on the edit order page

(Source: `2026-10-shopware-shopware-release-notes`.)

Use `page.selectedPaymentMethodId` in overrides of `page_checkout_aside_actions_payment_method_id` and `page_checkout_change_payment_form`. `frontend.account.edit-order.change-payment-method` passes `paymentMethodId` to the edit page. Updating the sales-channel context's payment method from that action is deprecated for removal with `v6.8.0.0`.

### Postal code patterns

(Source: `2026-10-shopware-shopware-release-notes`.)

`country.advancedPostalCodePattern` accepts up to 1024 characters. In `component_address_field_country` overrides, keep `data-zipcode-pattern` and `data-check-zipcode-pattern` on each country option. `CountryStateSelectPlugin` applies the selected pattern to `[data-input-name="zipcodeInput"]`.

### Semantic Storefront footer

(Source: `2026-10-shopware-shopware-release-notes`.)

With `v6.8.0.0`, `layout/footer/footer.html.twig` uses `h2` for collapse headings, `ul role="list"` for footer columns and `li` for individual columns. Update theme selectors that depend on the old elements.

### Spatial media extensions

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Implement `Shopware\Core\Content\Media\MediaType\SpatialMediaTypeInterface` to make a media type available to the spatial viewer. `MediaEntity::isSpatial()` detects it in PHP and Twig, including in static galleries. For custom viewer creation, override `SpatialBaseViewerPlugin::createQuickView()` and return `null` to leave the canvas empty. The extension API stabilizes in 6.8.

Customize viewer options in `cms-element-image-gallery.html.twig` through `element_image_gallery_inner_item_spatial_canvas_viewer`, `element_image_gallery_inner_single_spatial_canvas_viewer` and `element_image_gallery_inner_zoom_modal_slider_item_zoom_container_spatial_canvas_viewer`. The AR button and QR code modal appear for spatial objects.

### Storefront accessibility overrides

(Source: `upgrade-guide-6.7`.)

Product card image links were removed. Extend the `.product-name.stretched-link` link in `box-standard.html.twig`. Language and currency widgets use submit buttons. For currency item overrides use `layout_header_actions_currency_widget_form_items_element_label` in place of the removed `…_input` block. Render order and cart line item roots as `<li>` inside `<ul>` wrappers.
Pagination overrides use anchors with `data-page` and blocks such as `component_pagination_first_link_element`. Ajax modal triggers use `<button type="button" class="btn btn-link-inline" data-ajax-modal="true" data-url="…">`. Update translated modal triggers to keys such as `checkout.confirmTermsTextModal` with `%tosModalTagOpen%` and `%tosModalTagClose%` placeholders supplied by Twig.
`{% sw_icon 'plus' %}` is hidden from assistive technology by default. Pass `style { ariaHidden: false }` where the icon itself needs to be exposed.

### Storefront asset and template migrations

(Source: `upgrade-guide-6.7`.)

Style alerts through Bootstrap's `--bs-alert-bg`, `--bs-alert-color` and `--bs-alert-border-color` variables. Selectors should account for `d-flex align-items-center` in place of `alert-has-icon` and for the removal of the inner `alert-content` wrapper.
The browser target is now Browserslist's `defaults`. Set `BROWSERSLIST` in the environment to retain custom targets, and replace the removed `query-string` package with `URLSearchParams`.
Shopware Twig adds `sw_block()`, `sw_source()`, `sw_include()` and the `sw_use`, `sw_embed`, `sw_from` and `sw_import` tags.

### Storefront data after ESI

(Source: `upgrade-guide-6.7`.)

Extend `HeaderPageletLoader` and `FooterPageletLoader` or subscribe to `HeaderPageletLoadedEvent` and `FooterPageletLoadedEvent` for data formerly loaded by `GenericPageLoader`. The include templates expose `header` or `footer`. Use `context.currency`, `context.languageInfo`, `shopware.navigation.id` and `shopware.navigation.pathIdList` for values formerly read from `page.header`. The service menu lives on the footer pagelet and its `CategoryCollection` is a required constructor argument. Use `shopware.showStagingBanner` for the staging flag and `triggerEvent` for the offcanvas menu option.

### Storefront document Content Security Policy

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Custom HTML documents served by the Storefront must work with scripts, embedded documents, base URL changes and form submissions blocked. Styles and images are permitted. Set the container parameter `shopware.security.private_media_csp` in `config/services.yaml` to customize this policy.

### Storefront ESI entry points

(Source: `upgrade-guide-6.7`.)

Header and footer render through `/header` and `/footer`. Move overrides of the `base_header` and `base_navigation` block families to `layout/header.html.twig` and the `base_footer` blocks to `layout/footer.html.twig`. Override `base_esi_header` or `base_esi_footer` in `base.html.twig` to replace an include. From 6.7.0.1, the includes surface rendering errors. Remove `ignore_errors: false` from your `render_esi` override to restore the earlier behavior.

```twig
{% sw_extends '@Storefront/storefront/base.html.twig' %}
{% block base_esi_header %}
    {% set headerParameters = headerParameters|merge({ myPlugin: { activeRoute: activeRoute } }) %}
    {{ parent() }}
{% endblock %}
```

Read `headerParameters.myPlugin.activeRoute` in the header template. Plugins can also set `headerParameters` in a `StorefrontRenderEvent` listener scoped to `frontend.header`.

### Storefront quantity edits

(Source: `2026-09-shopware-shopware-release-notes-2`.)

In 6.6.10.26, the Storefront commits cart quantity changes when the edit is finished. Offcanvas cart updates restore focus to the quantity input.

### Storefront validation snippets

(Source: `6.7.13.0`.)

Contact, newsletter and revocation forms translate validation errors in the active Storefront language. For custom constraint messages in these forms, define `error.<violation-code>` in `Resources/snippet/storefront.<locale>.json`.

### Translating Top results sorting

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Translate the locked `score` sorting option through the `filter.sortByScore` snippet in snippet management or a theme snippet file. The default `@Storefront/storefront/component/sorting.html.twig` now reads that snippet.

### Twig request and context methods

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Request or context mutations in Twig now fail with `FRAMEWORK__TWIG_METHOD_CALL_NOT_ALLOWED`. Move them into PHP, for example an event subscriber. Templates can still read values such as `context.languageId` and call `addExtension()` or `addArrayExtension()`.

### Video and cookie offcanvas overrides

(Source: `upgrade-guide-6.7`.)

Vimeo and YouTube now have separate cookie consent entries. Replace `block_image_inner` overrides in their CMS video templates with `block_vimeo_video_inner` or `block_youtube_video_inner`, and use delegated events in `CookieConfiguration::_registerEvents()` overrides so dynamically inserted links can open the cookie offcanvas.

## Themes, assets and JavaScript extensions

### App Storefront snippet deployment

(Source: `2026-10-shopware-shopware-release-notes`.)

App Storefront snippets are snapshotted on install and update and removed on uninstall. Raise the manifest version and run `app:refresh` or `app:update` to publish changed snippets. Existing apps populate the snapshot on their first snippet read.

### Async Storefront plugin overrides and extensions

(Source: `2026-09-shopware-shopware-release-notes-1`.)

`PluginManager.override()` now applies to lazy plugins and still requires the exact registration selector, such as `.cms-element-form form` for `FormCmsHandler`. Reinitialization replaces instances of the old class and calls `destroy()` before resetting their emitters. Override before initial startup to avoid lingering listeners in core plugins without teardown, and remove external listeners in your own `destroy()` implementation. `PluginManager.extend(fromName, newName, ...)` now also supports lazy parents.

```js
export default class MyPlugin extends window.PluginBaseClass {
    init() {
        this.onClick = this.onClick.bind(this);
        this.el.addEventListener('click', this.onClick);
    }

    onClick() {
        this.el.classList.toggle('is-active');
    }

    destroy() {
        this.el.removeEventListener('click', this.onClick);
    }
}
```

### Inherited theme snippets

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.26 loads snippets from every inherited Storefront theme.

### Runtime theme configuration and translation migration

(Source: `upgrade-guide-6.7`.)

Use `ResolvedConfigLoader` in place of `CachedResolvedConfigLoader`. The theme refresh regenerates `theme_runtime_config`. Move theme configuration translations to Administration snippets before 6.8, using kebab-cased `technicalName` and `default` for unnamed tab, block or section levels, for example `sw-theme.my-theme.default.default.default.my-field.label` and `sw-theme.my-theme.default.default.default.my-field.helpText`. Append the option index before `.label` for option labels.
API clients should read `labelSnippetKey` and `helpTextSnippetKey` from `/api/_action/theme/{themeId}/structured-fields`. PHP callers should migrate to `ThemeConfigurationService::getPlainThemeConfiguration()` or `getThemeConfigurationFieldStructure()`.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`theme:refresh`, plugin install and plugin update generate fallback Administration snippets from `theme.json` labels and help text under `snippets/administration/<technicalName>/<locale>.json` on the private filesystem. Run `bin/console theme:migrate-translations <technicalName>` to write the snippets to `Resources/app/administration/src/snippet/<locale>.json` while keeping existing snippet values. Use `--dry-run` to preview or `--strip` to remove the translated properties from `theme.json`. The entity fields `labels` and `helpTexts` are removed in 6.8.

### Static theme builds

(Source: `2026-10-shopware-shopware-release-notes`.)

`StaticFileConfigLoader` theme compilation works without a reachable database and refreshes runtime configuration when one is available.

### Storefront component aliases and entry names

(Source: `2026-11-shopware-shopware-release-notes-2`.)

The component dev server resolves aliases in each extension's `vite.components.config.mts` only for imports from that extension's resources. Anonymous `index.js` or `index.ts` components now use the directory name in import maps, including those generated from existing manifests. Switch `data-component="Sw:Comp:index"` to `data-component="Sw:Comp"`.

### Storefront extension chunk loading

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Rebuild Storefront assets to pick up per-extension webpack chunk loading globals derived from the technical name, for example `webpackChunkswag_my_theme`. Code that accesses a chunk array directly must use the extension's global. The core runtime still uses `webpackChunk`.

### Storefront theme and review extensions

(Source: `upgrade-guide-6.7`.)

Resolve theme asset paths through `ThemeFilesystemResolver::getFilesystemForStorefrontConfig($config)` after the removal of `ThemeFileImporter` and `StorefrontPluginConfiguration`'s base path API. Remove `StorefrontController::setTwig()` calls from service definitions.
Move product review extensions from `Shopware\Storefront\Page\Product\Review` to `Shopware\Core\Content\Product\SalesChannel\Review`, using `AbstractProductReviewLoader` and `ProductReviewResult`. The replacement loaded event is in that namespace's `Event` subnamespace.

### Theme compilation cleanup and scheduled retirement

(Source: `2026-09-shopware-shopware-release-notes-1`.)

The earlier compilation-time cleanup guidance for `bin/console theme:compile` and `bin/console theme:change`, including the `--no-cleanup` switch, is superseded by the scheduled retirement behavior in 6.7.15.1 below.

(Source: `2026-10-shopware-shopware-release-notes`.)

In 6.7.15.1, `theme.delete_files` marks unused compiled directories with `.retired` after their files have aged at least 24 hours, then deletes them once the marker is at least 24 hours old. Reactivating a directory clears its marker. Cleanup runs in the scheduled task. Remove the deprecated `--no-cleanup` option from `theme:compile` and `theme:change` in deployment scripts. The option has no effect and is removed in 6.8.

### Theme parent metadata and descendant lifecycle

(Source: `2026-10-shopware-shopware-release-notes`.)

`theme.parent_theme_id` now reflects the nearest ancestor listed in `theme.json`'s `configInheritance`. Run `bin/console theme:refresh` to apply it outside a plugin or update cycle.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Saving a base theme regenerates inherited runtime configuration and recompiles assigned descendants at every depth, preserving descendant overrides. Before deactivating or uninstalling a base theme, remove or replace sales channel assignments for its descendant themes and copies.

### Theme scaffolding options

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Run `bin/console theme:create` with `--full` for config XML, default storefront snippets, and starter SCSS, or select `--with-config`, `--with-snippets`, and `--with-scss` individually. The generated Composer package uses `custom/<theme-name>` and pins `shopware/core`.
