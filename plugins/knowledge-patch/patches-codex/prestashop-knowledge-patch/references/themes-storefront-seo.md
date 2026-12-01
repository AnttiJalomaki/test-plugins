# Themes, Storefront, and SEO

## Theme development, selection, and packaging

### Hummingbird theme development (9.0.0)

The optional Hummingbird theme uses Bootstrap 5, TypeScript, and BEM class names, with a new directory layout replacing `_dev`. Its SCSS uses CSS `@layer`, separates Bootstrap styles from shop-specific styles, and exposes Bootstrap dark mode through an SCSS variable.

### Hummingbird 2.0 installation default (9.1.0)

Fresh 9.1 installations use Hummingbird 2.0. Modules that need the distribution's default theme can call `Theme::getDefaultTheme()`, and theme activation can unhook designated modules. [Default theme accessor](https://github.com/PrestaShop/PrestaShop/pull/40295) · [Unhooking on activation](https://github.com/PrestaShop/PrestaShop/pull/40572)

### Hummingbird release packaging (9.1.5)

The release package omits Hummingbird's development files. Use the theme's development sources when rebuilding its assets. [Packaging change](https://github.com/PrestaShop/PrestaShop/pull/41761)

### Theme framework compatibility (9.1.5)

Core provides a helper for checking whether a theme's framework is compatible. [Theme compatibility helper](https://github.com/PrestaShop/PrestaShop/pull/40654)

### Hummingbird version (9.2.0)

PrestaShop 9.2.0 updates its Composer dependency for Hummingbird to version 2.1.2. Use that version when testing storefront compatibility against the release. [9.2.0 release notes](https://github.com/PrestaShop/PrestaShop/releases/tag/9.2.0)

### Hummingbird design reference

Hummingbird has an official Figma file that theme developers can use as a storefront design reference. [June Core Monthly](https://build.prestashop-project.org/news/2026/core-monthly-2026-06-01-2026-06-30/)

## Storefront rendering, images, and prices

### Storefront presenters (9.0.0)

Categories, manufacturers, suppliers, and stores are now rendered through Presenters, which standardize the data used to render those pages.

### Nullable storefront product lookup (9.1.5)

`ProductController::getProduct()` can return `null`. Code using the result should check that a product was found. [Return type](https://github.com/PrestaShop/PrestaShop/pull/42000)

### Storefront price variants (9.1.5)

Storefront templates can use the price variants supplied by core directly for display. [Template prices](https://github.com/PrestaShop/PrestaShop/pull/40977)

### Storefront image formats (9.0.0)

The storefront supports WebP and AVIF images natively.

### Product already in cart (9.0.0)

Shops can display a notification on the product page when the shopper already has that product in their cart.

### HTMLPurifier cache directory (9.1.5)

HTMLPurifier now honors the configured cache directory when used through the Twig extension. [Twig extension](https://github.com/PrestaShop/PrestaShop/pull/41675) · [Cache directory handling](https://github.com/PrestaShop/PrestaShop/pull/41842)

## URLs, redirects, and multistore schemas

### Product URLs and breadcrumbs (9.0.0)

Default product URLs omit the category segment. Product breadcrumbs follow the category through which the shopper reached the product.

### Default-language URLs (9.0.0)

Shops can omit the default language's URL prefix so adding another language does not require redirects for the original language's URLs.

### Category redirects and filtered listings (9.0.0)

Inactive categories can use either permanent (301) or temporary (302) redirects. Filtered product listing pages are excluded from indexing.

### Per-shop URL schemas (9.1.5)

The **Schema of URLs** settings can be saved for an individual shop in multistore. [Shop URL settings](https://github.com/PrestaShop/PrestaShop/pull/41394)

### Generated storefront URLs (9.1.5)

CMS page, CMS category, manufacturer, and supplier URLs omit the meta title. Product URLs omit an empty EAN-13 segment. [Meta titles](https://github.com/PrestaShop/PrestaShop/pull/41808) · [Empty EAN-13](https://github.com/PrestaShop/PrestaShop/pull/41750)

### Back-office links for subfolder installations (9.1.0)

The admin login's HTTP-to-HTTPS redirect and Quick Access links now preserve the shop's installation subfolder. [Login redirect](https://github.com/PrestaShop/PrestaShop/pull/40050) · [Quick Access links](https://github.com/PrestaShop/PrestaShop/pull/39854)

## Search queries and indexing

### Storefront search and indexing (9.1.0)

Storefront search accepts special characters in queries. Ajax controllers are marked `noindex`. [Search queries](https://github.com/PrestaShop/PrestaShop/pull/39433) · [Ajax indexing](https://github.com/PrestaShop/PrestaShop/pull/38785)

### Search indexing of HTML (9.1.5)

Search indexing preserves word boundaries when stripping HTML from indexable content. [Search index text](https://github.com/PrestaShop/PrestaShop/pull/41840)

## Source attributions

The 9.2.0 release-note items are attributed to **2026-09-prestashop-prestashop-release-notes**.

The beta feature news and Hummingbird design news, where present, are attributed to **build-release-news**.
