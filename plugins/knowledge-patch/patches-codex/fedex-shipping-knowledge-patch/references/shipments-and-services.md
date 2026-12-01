# Shipments and Services

Guidance from `merchant-api-catalog`.

## U.S.-destination C.O.D. retirement

Express and Ground removed C.O.D. and electronic C.O.D. for U.S. destinations
on July 31, 2023. Intra-Canada and Ground shipments from the U.S. to Canada
retain those options where supported.

## Shipper contact validation

Provide at least one of `personName` and `companyName` for the shipper contact.
The Ship API returns an error when both are blank or absent.

## Authenticated Delivery

In the Ship API, select `FEDEX_AUTHENTICATED_DELIVERY` for
`shipmentSpecialServices.specialServiceType`. The August 2026 release lists
availability in the U.S. and Canada.

## Cancel an email return shipment

Set `"emailreturnshipment": true` in the Cancel Shipment request to identify
and cancel an email return shipment.

## EU domestic parcel services

The Ship API supports First, Priority Express, and Priority as domestic Express
parcel service choices in the EU region.
