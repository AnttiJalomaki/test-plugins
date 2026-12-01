# Customs and Trade

Guidance from `merchant-api-catalog`.

## Encoded trade-document images

Use the Trade Documents Upload API's Upload Encoded Image endpoint to submit
encoded images for trade documents.

## Commodity-level regulatory data

Use the Regulatory API to store per-product compliance data. In the Ship API,
send commodity-level data such as CPSC certification in the `regulatoryDetails`
array alongside customs declarations.

## Simplified European commodity shipping

For goods in free circulation within European countries, the Ship API supports
submitting the commodity description alone instead of the full commodity
details.

## Sold-to party

Use `soldTo` for the purchaser when the purchaser determines how customs
regulations apply. The purchaser can differ from both the recipient and the
importer of record.

## U.S. de minimis suspension

The U.S. import announcement gives August 29, 2025, at 00:01 EDT as the start
of the de minimis suspension for international shipments. From that cutoff,
a low declared value alone no longer qualifies a U.S.-bound order for
duty-free treatment under that exemption.

## Irish postal codes

The December 2025 postal code notice introduces an Eircode requirement for
Ireland. Collect the Eircode in the postal code field for Irish shipping
addresses.

## Canadian export declaration threshold

For Canadian exports subject to electronic export reporting, the value
threshold is CAD 2,000 or greater.
