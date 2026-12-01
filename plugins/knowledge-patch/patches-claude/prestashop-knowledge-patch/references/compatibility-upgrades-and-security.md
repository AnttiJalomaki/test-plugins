# Compatibility, Upgrades, and Security

## Runtime, asset builds, and dependencies

### Runtime and build requirements (9.1.0)

9.1 supports PHP 8.1 through 8.5 and lists Composer 2, Node.js 20, and npm 10 as requirements. Core asset builds default to Node.js 20.19.5. [System requirements](https://devdocs.prestashop-project.org/9/basics/installation/system-requirements/) · [Node.js build version](https://github.com/PrestaShop/PrestaShop/pull/40359)

### Symfony component update (9.2.0)

PrestaShop 9.2.0 updates its Symfony components following the Symfony 6.4.46 release. [9.2.0 release notes](https://github.com/PrestaShop/PrestaShop/releases/tag/9.2.0)

### Bundled module and Symfony versions (8.2.9 and 9.2.1)

The 8.2.9 and 9.2.1 security releases both ship `ps_emailsubscription` 3.0.1 and `psgdpr` 1.4.4. PrestaShop 9.2.1 also updates its Symfony components to 6.4.50. [8.2.9 release notes](https://github.com/PrestaShop/PrestaShop/releases/tag/8.2.9) · [9.2.1 release notes](https://github.com/PrestaShop/PrestaShop/releases/tag/9.2.1)

## Installation and distribution packages

### Installation database prefix (9.0.0)

The installer randomizes the database table prefix by default. Code that accesses shop tables must account for the configured prefix.

### Static database prefix (9.1.0)

The installer can use a static database table prefix when deployment automation needs a predictable prefix. [Installer change](https://github.com/PrestaShop/PrestaShop/pull/39443)

### Installer default catalog (9.2.0)

The 9.2.0 installer updates the default catalog to `build-920`. [9.2.0 release notes](https://github.com/PrestaShop/PrestaShop/releases/tag/9.2.0)

### Classic and custom installer packages (9.0.0)

The Classic download includes Checkout, Account, the back-office Marketplace, CloudSync, Shipping, Marketing, and Socials. The Release Creation Tool can build a custom installer ZIP that omits those bundled modules. [Release Creation Tool](https://github.com/PrestaShop/PrestaShop/tree/develop/tools/build)

### Web installer on an existing shop (8.2.9 and 9.2.1)

The web installer in both releases refuses to run on a shop that is already installed.

## Shop and module upgrades

### Update Assistant 7 (9.0.0)

Update Assistant replaces 1-Click Upgrade and guides staff through backup, update, and restore. Version 7 adds a CLI for automating updates and provides more detailed requirement checks, logs, and error reports.

### Upgrade paths and module compatibility (9.1.0)

Update Assistant 7.6.0 supports upgrades from 9.0.x to 9.1 and automatically uninstalls modules it detects as incompatible with the target version. Moving from the 9.1 beta or RC1 to stable requires a fresh installation. [Update Assistant 7.6.0](https://github.com/PrestaShop/autoupgrade/releases/tag/v7.6.0) · [Upgrade instructions](https://build.prestashop-project.org/news/2026/prestashop-9-1-0-available/#download-prestashop-91)

### Two-step module upgrades (9.1.0)

The back-office module upgrade flow downloads the update first and installs it in a separate step. [Module upgrade flow](https://github.com/PrestaShop/PrestaShop/pull/40130)

### 9.1.x security update (9.1.5)

9.1.5 is the final planned 9.1.x release. It applies the five security fixes documented under [CSV, proxy, and employee access protections](#csv-proxy-and-employee-access-protections).

## Maintenance, debugging, and PHP entry points

### Shop maintenance commands (9.1.0)

The console can regenerate image thumbnails, index search, and export module translations to files. Use the commands' help to see their accepted arguments and options.

```bash
php bin/console prestashop:thumbnails:regenerate --help
php bin/console prestashop:search:index --help
php bin/console prestashop:module:export-translations --help
```

### Cookie-scoped debug mode (9.0.0)

Shops can limit debug mode to requests carrying a specific cookie.

### Debug cookie validation (9.2.1)

PrestaShop 9.2.1 validates the debug cookie name and value before saving the debug mode configuration.

### Direct PHP file access (9.0.0)

The release adds protection against direct requests to PHP files, which can affect integrations that call those files by URL.

### Direct `/init.php` usage (9.1.5)

Direct use of `/init.php` is deprecated and subject to stricter checks. Migrate integrations that use it as an entry point. [Bootstrap change](https://github.com/PrestaShop/PrestaShop/pull/41281)

## Template, validation, and product-attribute security

### Security fixes (9.1.0)

9.1.0 patches stored XSS in back-office templates, improper use of the validation framework, and exposure of sensitive product attributes in the storefront. [GHSA-35pf-37c6-jxjv](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-35pf-37c6-jxjv) · [GHSA-283w-xf3q-788v](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-283w-xf3q-788v) · [Product attribute exposure](https://github.com/PrestaShop/PrestaShop/pull/40248)

## CSV, proxy, and employee access protections

### CSV export formula protection (8.2.8 and 9.1.5)

CSV exports now neutralize values that spreadsheet applications could interpret as formulas. This also applies to customer GDPR exports. [GHSA-w6j9-q9rq-wrqg](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-w6j9-q9rq-wrqg)

### CSV import image URL validation (8.2.8 and 9.1.5)

CSV imports now check image URLs before downloading them, limiting what the shop server can fetch from an import. [GHSA-xrwj-pq6w-f8m4](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-xrwj-pq6w-f8m4)

### Client IPs behind a proxy (8.2.8 and 9.1.5)

8.2.8 corrects how PrestaShop reads `X-Forwarded-For` for client IPs used by maintenance-mode allow-lists, audit logs, and IP-based protections. Whether or not the shop has updated, configure its front-end reverse proxy, load balancer, or CDN to overwrite `X-Forwarded-For` with the client address it sees. [GHSA-2cr4-vw9p-pjvf](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-2cr4-vw9p-pjvf)

### Back-office list filter validation (8.2.8 and 9.1.5)

Back-office listings now validate filter names before using them to build database queries, closing a SQL injection issue in employee-facing lists. [GHSA-whxq-pxj5-qq7v](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-whxq-pxj5-qq7v)

### Back-office notification permissions (8.2.8 and 9.1.5)

The back-office notification endpoints now require employee read permission on orders, customers, or customer service threads. [GHSA-jf3w-9rmr-5rcr](https://github.com/PrestaShop/PrestaShop/security/advisories/GHSA-jf3w-9rmr-5rcr)

## Archive, upload, and download protections

### Theme downloads and archive extraction (8.2.9 and 9.2.1)

In 8.2.9 and 9.2.1, theme archives imported from a URL are downloaded into the cache directory. Archive extraction and theme installation keep files inside their designated destination directory.

### Translation imports and mail templates (8.2.9 and 9.2.1)

Both releases load translation files only for installed modules and reject PHP archives in translation uploads. They validate mail template names before writing translation files.

### Customization file downloads (8.2.9 and 9.2.1)

Downloading a storefront customization file by reference now requires the order's secure key in both releases. Include that key when generating a download link.

### Attachment downloads (8.2.9 and 9.2.1)

Both releases limit attachment downloads to files inside the shop's download directory.

### SVG uploads (8.2.9 and 9.2.1)

Both releases reject corrupted SVGs uploaded through FileManager or the logo uploader.

## Order, Webservice, and Admin API permissions

### Permission to add products to an order (8.2.9 and 9.2.1)

In both releases, employees need order edit permission to add a product to an existing order.

### Multistore Webservice access (8.2.9 and 9.2.1)

In both releases, Webservice keys can be used only in the shops they are allowed to access. Record access is also limited to those shops.

### Admin API client access (9.2.1)

In 9.2.1, disabling or deleting an API client revokes its Admin API access. The release also restricts scope assignment on API clients.

## Source attribution

Guidance attributed to 8.2.9 and 9.2.1 comes from batch `2026-11-prestashop-prestashop-release-notes`; items specific to 9.2.1 are labeled accordingly.

Guidance attributed to 9.2.0 comes from batch `2026-09-prestashop-prestashop-release-notes`.
