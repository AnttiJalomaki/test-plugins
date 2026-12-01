# Deployment and removals

## Plugin and digital-content migrations

### Removed plugin APIs

*Source batch: `3.21.0`.*

Replace `mirumee.payments.stripe` with `saleor.payments.stripe` and migrate the removed invoicing plugin to an app subscribing to `INVOICE_REQUESTED`. `invoiceRequest` now works with that app alone. The plugin manager removes `perform_mutation` and `change_user_address`.

### Removed payment gateway plugins

*Source batch: `3.23.0`.*

Migrate the Adyen and NP Atobarai payment gateway plugins to their corresponding apps. Remove `Payment.partial` from GraphQL selections because the field was removed. [Adyen app](https://docs.saleor.io/developer/app-store/apps/adyen/overview) · [NP Atobarai app](https://docs.saleor.io/developer/app-store/apps/np-atobarai/overview)

### Removed payment gateway plugins

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove these plugin IDs from deployment configuration before upgrading. The removed IDs are `mirumee.payments.authorize_net`, `mirumee.payments.razorpay`, `mirumee.payments.braintree`, `mirumee.payments.dummy`, and `mirumee.payments.dummy_credit_card`.

### Legacy digital-content API removal

*Source batch: `3.23.0`.*

Migrate legacy digital-content integrations to the supported digital products workflow. [Digital products recipe](https://docs.saleor.io/recipes/digital-products)

### Digital-content event and notification cleanup

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove references to `OrderEventsEmailsEnum.DIGITAL_LINKS` and `CustomerEventsEnum.DIGITAL_LINK_DOWNLOADED`. In fulfillment confirmation notifications, use `physical_lines` for all fulfillment lines because `digital_lines` is removed.

### Legacy digital-content data cleanup

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

The upgrade drops the `product_digitalcontent` and `product_digitalcontenturl` tables and the `automatic_fulfillment_digital_products`, `default_digital_max_downloads`, and `default_digital_url_valid_days` columns from `site_sitesettings`. Legacy uploads remain in media storage under `digital_contents/` and can be removed manually.

## GraphQL contracts and export migrations

### Bulk delete limits

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

All bulk delete mutations default to a maximum of 100 `ids` per call and return `INVALID` when the limit is exceeded. Split requests into batches that fit the deployment's `BULK_DELETE_LIMIT` environment setting.

### GraphQL field nullability

*Source batch: `3.23.0`.*

Handle `refundSettings: null` on errors from `refundSettingsUpdate`. `Attribute.name`, `Attribute.slug`, and `Attribute.type` are now non-null in the schema.

### Federation entity representations

*Source batch: `3.23.0`.*

Declare the `_entities` variable as `[_Any!]!`. Both the list and each representation are now required to be non-null.

```graphql
query ResolveEntities($representations: [_Any!]!) {
  _entities(representations: $representations) {
    __typename
  }
}
```

### Non-negative time scalars

*Source batch: `3.23.0`.*

`Minute`, `Hour`, and `Day` use the new `NonNegativeInt` scalar, which accepts zero and positive integers. Negative values in `channelCreate` and `channelUpdate` now produce GraphQL errors in place of mutation errors with code `INVALID`.

### GraphQL subscriptions over HTTP

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.31 rejects GraphQL subscription operations sent over HTTP.

### Export mutations

*Source batch: `3.23.0`.*

`exportProducts`, `exportGiftCards`, and `exportVoucherCodes` are deprecated. Fetch the data through GraphQL and format the export in an app or external tool.

### Gift-card and voucher export removal

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

The `exportGiftCards` and `exportVoucherCodes` mutations and their input and payload types are removed. Get the export data from the `giftCards` and `voucher` queries.

The migration deletes subscriptions to `GIFT_CARD_EXPORT_COMPLETED` and `VOUCHER_CODE_EXPORT_COMPLETED`, so webhooks subscribed only to those events stop firing. The GraphQL subscription types `GiftCardExportCompleted` and `VoucherCodeExportCompleted` are also removed.

## Deployment settings, workers, and migrations

### Storage environment variables

*Source batch: `3.21.0`.*

Set `GS_MEDIA_PRIVATE_BUCKET_NAME` in place of `GS_MEDIA_BUCKET_NAME` for private storage such as webhook delivery payloads. `AWS_S3_URL_PROTOCOL` is now supported for S3 URLs.

### Self-hosted settings and worker dependencies

*Source batch: `3.21.0`.*

Boolean environment variables accept numeric values and lowercase strings. SQS workers use the `celery[sqs]` extra in place of a direct `pycurl` dependency, and `ENABLE_DEBUG_TOOLBAR` and the debug toolbar have been removed.

### JWT expiration configuration

*Source batch: `3.23.0`.*

Remove `JWT_EXPIRE` from self-hosted configuration. JWT expiration is now enforced without that setting.

### Superuser creation

*Source batch: `3.23.0`.*

`./manage.py createsuperuser` drops support for custom `User` database models.

### Shop domain configuration

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Set the shop domain with the `PUBLIC_URL` environment variable. The `shopDomainUpdate` mutation is removed.

### Default data population during migrations

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.38, migrations honor `POPULATE_DEFAULTS`, so self-hosted deployments can disable default data population during migration. [Change details](https://github.com/saleor/saleor/pull/19848)

### Category tree migration

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.22.68 fixes a migration that created a category with incorrect MPTT tree values.

### SQS message groups on retries and checkout completion

*Source batch: `2026-11-saleor-saleor-release-notes`.*

Starting in 3.23.49, Celery task retries and automatic checkout completion preserve the SQS FIFO `MessageGroupId`. [Change details](https://github.com/saleor/saleor/pull/20010)

## Runtime security and maintenance

### Dependency security updates

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.21.70, 3.22.69, and 3.23.33 include security updates for PyJWT and `cryptography`. The 3.22 and 3.23 patches also update `sqlparse`. PyJWT 2.15.0 ships in 3.21.71, 3.22.71, and 3.23.36 to address GHSA-x33g-cr3x-6449 and GHSA-42vr-xj54-vc7v.

### Runtime and dependency security updates

*Source batch: `2026-10-saleor-saleor-release-notes`.*

3.22.72 and 3.23.38 ship Python 3.12.15 and security updates for urllib3 and OpenSSL via `cryptography`, and 3.22.73 and 3.23.40 include Django security patches. 3.22.74 and 3.23.43 ship Pillow 13.0.0, and 3.22.75 and 3.23.44 ship `certifi` 2026.10.19 to remove trust in a compromised certificate. [OpenSSL advisory](https://openssl-library.org/news/secadv/20260929.txt) · [Django security releases](https://www.djangoproject.com/weblog/2026/oct/06/security-releases/) · [Pillow security fixes](https://pillow.readthedocs.io/en/stable/releasenotes/13.0.0.html#security) · [Certificate advisory](https://github.com/certifi/python-certifi/security/advisories/GHSA-6q48-6c7w-9gw2)

### Django and OAuth security updates

*Source batch: `2026-11-saleor-saleor-release-notes`.*

3.22.77 and 3.23.47 ship Django 5.2.19 and OAuth library security updates. [3.22.77](https://github.com/saleor/saleor/pull/19990) · [3.23.47](https://github.com/saleor/saleor/pull/19991)

### Final 3.21 release

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.21.71 is the final 3.21 release. Upgrade to 3.23 to continue receiving security and bug fixes.
