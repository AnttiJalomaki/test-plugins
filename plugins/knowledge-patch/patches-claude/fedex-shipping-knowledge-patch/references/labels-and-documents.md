# Labels and trade documents

Source batch: `merchant-api-catalog`.

## Encoded trade-document images

Use the Trade Documents Upload API's Upload Encoded Image endpoint to submit
encoded images for trade documents.

## Thermal label resolution and stock

Ship API thermal labels support 300 dpi as well as 203 dpi in the existing
label format. For trailing document tabs, set `labelStockType` to
`STOCK_4X85_TRAILING_DOC_TAB` or `STOCK_4X105_TRAILING_DOC_TAB`.

## German weight-handling icons

API-generated labels for shipments into or within Germany automatically
include handling icons for the 10+ kg and 20+ kg bands. The icons supersede
the temporary manual stickers for those bands.

## Mexico domestic label terms

The January 12, 2026 Ship API update revised the terms printed on Mexican
domestic shipping labels and air waybills. Use current API-generated documents
when printing those forms.
