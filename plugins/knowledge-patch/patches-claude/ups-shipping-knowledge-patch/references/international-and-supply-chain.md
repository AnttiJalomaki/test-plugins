# International and Supply Chain APIs

## Customs Detail

Look up current shipment compliance requirements with the
[Customs Detail API](https://developer.ups.com/tag/Customs-Detail) before entering
customs data.

Customs Detail V2 has its own specification:
[CustomsDetailV2.yaml](https://github.com/UPS-API/api-documentation/blob/main/CustomsDetailV2.yaml).

## Export Assure customs checks

Interactive Description of Goods checks shipment descriptions and can ask for
more detail. Commodity Compliance Guidance checks whether a commodity is
prohibited in the destination country or needs additional customs documents.

Export Assure and Interactive Description Guidance each have their own YAML file:

- [UPSExportAssure.yaml](https://github.com/UPS-API/api-documentation/blob/main/UPSExportAssure.yaml)
- [InteractiveDescriptionGuidance.yaml](https://github.com/UPS-API/api-documentation/blob/main/InteractiveDescriptionGuidance.yaml)

## Windsor Lane

Shipping lists Northern Ireland–Great Britain shipments with a `BT` postal-code
condition, as well as shipments between Northern Ireland and EU countries in
either direction. A commercial invoice is required and the API returns a warning.
The feed lists the new fields as `ConsgineeTypevalue` and `ShipmentRiskEnteringEU`.

## Shipment tax IDs

Shipping now requires tax ID information for Mexico shipments, as it does for
Indonesia and Vietnam shipments.

## Paperless Invoice eligibility

Shipping updated the countries and territories eligible for Paperless Invoice.
Check [Shipping Appendix 2](https://developer.ups.com/api/reference/shipping/appendix2?loc=en_US)
for the current list before using it.

## TradeDirect shipments

The Shipping API supports the TradeDirect product, which also has a dedicated API
for direct international shipments from manufacturers to consumers:
[TradeDirect API](https://developer.ups.com/api/reference?loc=en_US&tag=TradeDirect).

## Global Checkout quotes

Use the GraphQL API to get a guaranteed quote for international fees, including
duties and taxes, at checkout:
[Global Checkout API](https://docs.globalcheckout.ups.com/ups-global-checkout).
