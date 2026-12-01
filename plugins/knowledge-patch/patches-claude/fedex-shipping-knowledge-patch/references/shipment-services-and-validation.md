# Shipment services and validation

Source batch: `merchant-api-catalog`.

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

## EU domestic parcel services

The Ship API supports First, Priority Express, and Priority as domestic Express
parcel service choices in the EU region.

## Location search by phone number

The Locations Search API accepts a phone number as a search input alongside
its address and coordinate search modes. Location details include operating
hours and holidays.

## Hold at Location acceptance filtering

In Finding Locations, provide weight and dimensions plus the applicable total
customs value, declared value, package type, package count, special handling,
and duties and taxes payor. These optional filters check whether the location
can accept the shipment before a Ship API request can fail at the selected
location.

## Shipment email recipients

Ship API shipment notifications can send exception and delivery information
to the sender, the recipient, and up to six additional email addresses.

## Cancel an email return shipment

Set `"emailreturnshipment": true` in the Cancel Shipment request to identify
and cancel an email return shipment.
