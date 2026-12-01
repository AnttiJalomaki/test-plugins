# Extensions and Frontend

## Libraries, storage adapters, and editors

### Bundled library changes

*Source: `2.4.8-adobe-commerce`.*

Extensions must account for Monolog 3.x, `wikimedia/less.php` 5.x and Uppy 4.4.0. TinyMCE 5 is removed, and `laminas/laminas-file`, `laminas/laminas-mail`, `laminas/laminas-mime` and `laminas/laminas-oauth` are replaced by other packages or native PHP functionality.

### Flysystem storage adapters

*Source: `2.4.8-magento-open-source`.*

`league/flysystem` moves from 2.x to 3.x. Extensions that install their own storage adapter must use one compatible with Flysystem 3.

### AMQP client dependency

*Source: `2.4.8-magento-open-source`.*

The bundled `php-amqplib/php-amqplib` dependency moves to 3.x. Queue extensions must allow that major version in their Composer constraints.

### Admin JavaScript libraries

*Source: `2.4.8-magento-open-source`.*

The legacy jQuery File Uploader library and ExtJS directory are removed. Admin customizations that reference them can use Uppy for uploads and jsTree for tree widgets. RequireJS is updated to 2.3.7.

### TinyMCE plugins and editor settings

*Source: `2.4.8-magento-open-source`.*

The WYSIWYG editor and Page Builder use TinyMCE 7. Plugins can again return widget objects with methods callable by their consumers, and the editor exposes font family and pixel font sizes.

## Dependency injection and extension contracts

### Extension CLI and dependency injection

*Source: `2.4.8-adobe-commerce`.*

`bin/magento setup:di:compile` fails for preferences that point to nonexistent or excluded classes. `bin/magento dev:di:info` can inspect a specific area. CLI integrations can use Symfony's `CommandLoaderInterface` to defer constructing commands.

### Virtual types in plugin configuration

*Source: `2.4.8-magento-open-source`.*

`bin/magento setup:di:compile` generates the correct interceptor methods for plugins configured with a virtual type, matching runtime compilation.

### Product repository constructor

*Source: `2.4.8-magento-open-source`.*

`Magento\Catalog\Model\ProductRepository` again takes the product initialization helper as its second constructor parameter. Subclasses can use that constructor signature.

### Page-cache extension properties

*Source: `2.4.8-magento-open-source`.*

Subclasses of `Magento\Framework\App\PageCache\Version` can again access its cookie-related constructor properties, which are protected.

### Order shipment and credit memo collections

*Source: `2.4.8-magento-open-source`.*

`getShipmentsCollection()` and `getCreditmemosCollection()` return unloaded collections. Apply additional filters or ordering before loading them.

## Static assets, CSS, and translations

### Theme and static CSS output

*Source: `2.4.8-adobe-commerce`.*

Server-side Less compilation generates source maps in developer mode, and Grunt-generated maps omit the `/pub` prefix. The new critical head block emits critical CSS before assets. Final CSS excludes styles from disabled modules.

### Static asset integrity

*Source: `2.4.8-adobe-commerce`.*

Subresource Integrity hashes are stored under `pub/static` by area (`adminhtml`, `base`, `frontend`), so flushing caches no longer requires redeploying static content to restore hashes.

### Phrase collection

*Source: `2.4.8-magento-open-source`.*

`bin/magento i18n:collect-phrases -o` now collects multiline JavaScript phrases and phrases from `.phtml` templates into the translation file.
