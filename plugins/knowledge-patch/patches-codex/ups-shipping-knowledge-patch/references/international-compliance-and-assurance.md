# International compliance and delivery assurance

## Customs Detail API

Look up current shipment compliance requirements with the Customs Detail API
before entering customs data.
See [Customs Detail](https://developer.ups.com/tag/Customs-Detail).

## Windsor Lane

Shipping lists Northern Ireland–Great Britain shipments with a `BT` postal-code
condition, as well as shipments between Northern Ireland and EU countries in
either direction. A commercial invoice is required and the API returns a warning.
The feed lists the new fields as `ConsgineeTypevalue` and `ShipmentRiskEnteringEU`.

## Mexico shipment tax IDs

Shipping now requires tax ID information for Mexico shipments, as it does for
Indonesia and Vietnam shipments.

## Paperless Invoice eligibility

Shipping updated the countries and territories eligible for Paperless Invoice.
Check Appendix 2 for the current list before using it.
See [Shipping Appendix 2](https://developer.ups.com/api/reference/shipping/appendix2?loc=en_US).

## Global Checkout GraphQL API

Use the GraphQL API to get a guaranteed quote for international fees, including
duties and taxes, at checkout.
See the [Global Checkout API](https://docs.globalcheckout.ups.com/ups-global-checkout).

## Export Assure customs checks

Interactive Description of Goods checks shipment descriptions and can ask for
more detail. Commodity Compliance Guidance checks whether a commodity is
prohibited in the destination country or needs additional customs documents.

## DeliveryDefense Address Confidence

Use DeliveryDefense Address Confidence to score a delivery address before
creating a label.

## Protected Delivery Token

Use the Protected Delivery Token API to tokenize a shipper-generated PIN.
The recipient must verify the PIN before the package is released.
See [Protected Delivery Token](https://developer.ups.com/tag/Protected-Delivery-Token).
