# Platform and Operations

## Runtime and databases

### PHP and extension dependencies

*Source: `2.4.8-adobe-commerce`.*

PHP 8.4 is supported alongside 8.3. PHP 8.2 is compatible for upgrades only, and sites on 8.1 must move to 8.3 before upgrading. Composer moves to 2.8.x and the test suite moves from PHPUnit 9 to 10. Composer now declares `ext-ftp`, which is used for CSV imports over FTP.

### Database compatibility and MySQL foreign keys

*Source: `2.4.8-adobe-commerce`.*

MariaDB 11.4 LTS and MySQL 8.4 LTS are supported alongside MariaDB 10.6 and MySQL 8.0. MySQL defaults to `utf8mb4`. When upgrading from MySQL 8.0 to 8.4, disable `restrict_fk_on_non_standard_key` to keep foreign keys that reference a non-unique or partial key usable. The equivalent server flag is `--skip-restrict-fk-on-non-standard-key`.

```ini
[mysqld]
restrict_fk_on_non_standard_key=OFF
```

### MariaDB declarative schema changes

*Source: `2.4.8-magento-open-source`.*

On MariaDB, declarative schema patches can change the length of a column referenced by a foreign key through `db_schema.xml`.

## Search, queues, caches, and sessions

### Search engine migration

*Source: `2.4.8-adobe-commerce`.*

Use OpenSearch 2.19 for on-premises and cloud infrastructure deployments. Elasticsearch 7 and 8 are unsupported, although their deprecated entries still appear in Admin and their modules and classes remain in the codebase.

### RabbitMQ 4 queue migration

*Source: `2.4.8-adobe-commerce`.*

RabbitMQ 4.x is supported. Cloud infrastructure and on-premises installations using classic mirrored queues must migrate them to quorum queues before upgrading RabbitMQ.

### Cache services and defaults

*Source: `2.4.8-adobe-commerce`.*

Valkey 8.x is supported, and Lua mode is enabled by default for Redis cache garbage collection. Varnish 7.6.x is supported, with an **Export VCL for Varnish 7** action in Admin.

### Redis session connections

*Source: `2.4.8-magento-open-source`.*

Redis session connections can be retried. The session handler supports `colinmollenhour/php-redis-session-abstract` 2.0.0.

### Marketing parameters and page-cache keys

*Source: `2.4.8-magento-open-source`.*

The built-in full-page cache ignores marketing query parameters when computing cache keys. The Varnish configuration also ignores tracking parameters such as `gad_source`, `srsltid` and `msclkid`.

## Security and Admin access

### Encryption-key management

*Source: `2.4.8-adobe-commerce`.*

Key rotation moves from Admin to the CLI. The CLI also supports re-encrypting affected system configuration, payment and custom-field data.

### Admin two-factor authentication

*Source: `2.4.8-adobe-commerce`.*

Duo moves to Web SDK v4 and Universal Prompt. Update the Admin configuration with a Client ID and Secret. The default **OTP Window** changes from `1` to `29`.

### Admin access and configuration locks

*Source: `2.4.8-adobe-commerce`.*

New ACL resources from custom modules require explicit grants to existing roles. Design configuration values locked through `bin/magento config:set --lock-env` or `--lock-conf` can no longer be changed in Admin.

### Support Data Collector removal

*Source: `2.4.8-adobe-commerce`.*

The **System > Support > Data Collector** tool is removed.

## Indexing, cron, and export workers

### Scheduled indexing

*Source: `2.4.8-adobe-commerce`.*

New indexers default to **Update by Schedule**. Existing mode selections are preserved, and Customer Grid updates in scheduled mode appear after cron runs. Switching to **Update on Save** drops unused changelog tables and marks the index invalid. `MAGENTO_DC_INDEXER__USE_APPLICATION_LOCK=false` now disables application locking.

### Cron cleanup and diagnostics

*Source: `2.4.8-magento-open-source`.*

Cron maintenance clears entries in `cron_schedule` for jobs from inactive or removed modules. Cron logging captures stdout and stderr, including for groups that run in separate processes.

### Analytics export temporary files

*Source: `2.4.8-magento-open-source`.*

Analytics DataExport stages files in an instance-specific location under the system temporary directory. Give the worker access to that directory.

## Maintenance, configuration, and delivery

### Maintenance CLI

*Source: `2.4.8-adobe-commerce`.*

Maintenance mode accepts CIDR ranges in its IP allow list. Scripts parsing `bin/magento maintenance:status` should expect `enabled` or `disabled` in place of `active` or `not active`.

```sh
bin/magento maintenance:allow-ips 192.0.2.0/24
```

### Required regions during upgrades

*Source: `2.4.8-magento-open-source`.*

When an upgrade adds a country with required states or regions, it adds that country to `general/region/state_required` and preserves the existing selections.

### Sales email retries

*Source: `2.4.8-adobe-commerce`.*

The `async_sending_attempts` configuration option limits attempts to send a failed sales email when asynchronous sending is enabled. Sales emails skipped while email communication is disabled are no longer sent when it is re-enabled.

### FedEx REST tracking credentials

*Source: `2.4.8-adobe-commerce`.*

The FedEx integration has separate configuration for Tracking API keys. Configure those credentials when using REST shipment tracking.

## Commerce release lifecycle

### Commerce 2.4.9 support deadline

*Source: `2026-12-magento-open-source-adobe-commerce-documentation`.*

Commerce 2.4.9 was released May 12, 2026. Regular support for the 2.4.9 release line ends May 31, 2029.

### Commerce 2.4.10 prerelease

*Source: `2026-12-magento-open-source-adobe-commerce-documentation`.*

Commerce 2.4.10-alpha1 was released October 13, 2026. As of December 1, 2026, the support end date for the 2.4.10 release line is pending.
