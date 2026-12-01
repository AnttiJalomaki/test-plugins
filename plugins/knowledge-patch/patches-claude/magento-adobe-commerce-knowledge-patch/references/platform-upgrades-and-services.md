# Platform upgrades and services

## Runtime, libraries, and extension dependencies

### PHP and extension dependencies (2.4.8-adobe-commerce)

PHP 8.4 is supported alongside 8.3. PHP 8.2 is compatible for upgrades only, and sites on 8.1 must move to 8.3 before upgrading. Composer moves to 2.8.x and the test suite moves from PHPUnit 9 to 10. Composer now declares `ext-ftp`, which is used for CSV imports over FTP.

### Bundled library changes (2.4.8-adobe-commerce)

Extensions must account for Monolog 3.x, `wikimedia/less.php` 5.x and Uppy 4.4.0. TinyMCE 5 is removed, and `laminas/laminas-file`, `laminas/laminas-mail`, `laminas/laminas-mime` and `laminas/laminas-oauth` are replaced by other packages or native PHP functionality.

### Flysystem storage adapters (2.4.8-magento-open-source)

`league/flysystem` moves from 2.x to 3.x. Extensions that install their own storage adapter must use one compatible with Flysystem 3.

### AMQP client dependency (2.4.8-magento-open-source)

The bundled `php-amqplib/php-amqplib` dependency moves to 3.x. Queue extensions must allow that major version in their Composer constraints.

### Admin JavaScript libraries (2.4.8-magento-open-source)

The legacy jQuery File Uploader library and ExtJS directory are removed. Admin customizations that reference them can use Uppy for uploads and jsTree for tree widgets. RequireJS is updated to 2.3.7.

### TinyMCE plugins and editor settings (2.4.8-magento-open-source)

The WYSIWYG editor and Page Builder use TinyMCE 7. Plugins can again return widget objects with methods callable by their consumers, and the editor exposes font family and pixel font sizes.

## Databases and declarative schema

### Database compatibility and MySQL foreign keys (2.4.8-adobe-commerce)

MariaDB 11.4 LTS and MySQL 8.4 LTS are supported alongside MariaDB 10.6 and MySQL 8.0. MySQL defaults to `utf8mb4`. When upgrading from MySQL 8.0 to 8.4, disable `restrict_fk_on_non_standard_key` to keep foreign keys that reference a non-unique or partial key usable. The equivalent server flag is `--skip-restrict-fk-on-non-standard-key`.

```ini
[mysqld]
restrict_fk_on_non_standard_key=OFF
```

### MariaDB declarative schema changes (2.4.8-magento-open-source)

On MariaDB, declarative schema patches can change the length of a column referenced by a foreign key through `db_schema.xml`.

## Search and queue services

### Search engine migration (2.4.8-adobe-commerce)

Use OpenSearch 2.19 for on-premises and cloud infrastructure deployments. Elasticsearch 7 and 8 are unsupported, although their deprecated entries still appear in Admin and their modules and classes remain in the codebase.

### RabbitMQ 4 queue migration (2.4.8-adobe-commerce)

RabbitMQ 4.x is supported. Cloud infrastructure and on-premises installations using classic mirrored queues must migrate them to quorum queues before upgrading RabbitMQ.

## Cache services, sessions, and cache keys

### Cache services and defaults (2.4.8-adobe-commerce)

Valkey 8.x is supported, and Lua mode is enabled by default for Redis cache garbage collection. Varnish 7.6.x is supported, with an **Export VCL for Varnish 7** action in Admin.

### Redis session connections (2.4.8-magento-open-source)

Redis session connections can be retried. The session handler supports `colinmollenhour/php-redis-session-abstract` 2.0.0.

### Marketing parameters and page-cache keys (2.4.8-magento-open-source)

The built-in full-page cache ignores marketing query parameters when computing cache keys. The Varnish configuration also ignores tracking parameters such as `gad_source`, `srsltid` and `msclkid`.

## Release and support dates

### Commerce 2.4.9 support deadline (2026-12-magento-open-source-adobe-commerce-documentation)

Commerce 2.4.9 was released May 12, 2026. Regular support for the 2.4.9 release line ends May 31, 2029.

### Commerce 2.4.10 prerelease (2026-12-magento-open-source-adobe-commerce-documentation)

Commerce 2.4.10-alpha1 was released October 13, 2026. As of December 1, 2026, the support end date for the 2.4.10 release line is pending.
