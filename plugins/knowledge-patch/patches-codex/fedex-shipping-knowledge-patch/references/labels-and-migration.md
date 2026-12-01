# Labels and Migration

## Web Services migration

From `merchant-api-catalog`: Web Services moved to maintenance-only support on
July 1, 2026. Migrate integrations that use Web Services to the current APIs.

From `2026-11-fedex-shipping-apis-release-notes`: The Web Services test
environment retires at the end of December 2026. Migrate tracking calls to the
Track API before Web Services Track is disabled on February 1, 2027.
[Retirement announcement](https://developer.fedex.com/api/en-us/announcements/fedex_web_services_migrate_Nov16.html)

## Thermal label resolution and stock

From `merchant-api-catalog`: Ship API thermal labels support 300 dpi as well as
203 dpi in the existing label format. For trailing document tabs, set
`labelStockType` to `STOCK_4X85_TRAILING_DOC_TAB` or
`STOCK_4X105_TRAILING_DOC_TAB`.

## German weight-handling icons

API-generated labels for shipments into or within Germany automatically
include handling icons for the 10+ kg and 20+ kg bands. The icons supersede the
temporary manual stickers for those bands. (`merchant-api-catalog`)

## Mexico domestic label terms

The January 12, 2026 Ship API update revised the terms printed on Mexican
domestic shipping labels and air waybills. Use current API-generated documents
when printing those forms. (`merchant-api-catalog`)
