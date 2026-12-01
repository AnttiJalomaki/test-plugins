---
name: fedex-shipping-knowledge-patch
description: FedEx Shipping
version: null
license: MIT
metadata:
  author: Nevaberry
---


# FedEx Shipping

Load this skill when working on FedEx shipping API integrations involving
migration, tracking, shipment creation, customs, labels, rates, or pickups.
Use the topic references for the detailed conditions and regional limits.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migration](references/migration.md) | Web Services maintenance, test environment retirement, Track migration deadlines |
| [Tracking and visibility](references/tracking-and-visibility.md) | Account webhooks, tracking quota and fields, timestamps, callback IPs, GPS proof of delivery |
| [Shipment services and validation](references/shipment-services-and-validation.md) | Authenticated Delivery, locations, contact validation, C.O.D., notifications, email returns, EU services |
| [Customs and regulatory data](references/customs-and-regulatory.md) | Product compliance, commodity data, sold-to party, de minimis, Irish addresses, Canadian exports |
| [Labels and documents](references/labels-and-documents.md) | Encoded trade-document images, thermal labels, German icons, Mexican label terms |
| [Rating and pickup](references/rating-and-pickup.md) | One Rate, surcharge scope and reconciliation, pickup pricing, quotes, cancellation, email |

## Migration and retired options

### Web Services deadlines

Web Services moved to maintenance-only support on July 1, 2026.
Migrate integrations that use Web Services to the current APIs.
The Web Services test environment retires at the end of December 2026.
Migrate tracking calls to the Track API before Web Services Track is
disabled on February 1, 2027.

### U.S.-destination C.O.D.

Express and Ground removed C.O.D. and electronic C.O.D. for U.S.
destinations on July 31, 2023. Intra-Canada and Ground shipments from the
U.S. to Canada retain those options where supported.

### U.S. de minimis suspension

The suspension starts August 29, 2025, at 00:01 EDT for international
shipments. From that cutoff, a low declared value alone no longer qualifies
a U.S.-bound order for duty-free treatment under that exemption.

### Callback IP allowlists

The July 27, 2026 update changed the outbound IPs used for Advanced
Integrated Visibility callbacks. If the endpoint uses an allowlist, apply
the updated callback ranges linked in [tracking and visibility](references/tracking-and-visibility.md).

### Saturday Premium Processing

Saturday Pickup became Saturday Premium Processing in the August 2025
Ship API update. Applicable services incur a new surcharge.

## Tracking and webhook essentials

Link account numbers to an Advanced Integrated Visibility webhook project
for updates on matching inbound, outbound, and third-party-billed shipments.
Choose full tracking history or event-only payloads, and subscribe to
changes in the estimated delivery date or time window.

The Track API lists a limit of 100,000 calls per day.
Read `scanEvents[].eventType` for `AE` (early) and `AO` (on time).
Read `estimatedDeliveryTimeWindow.window` for `begins` and `ends` timestamps.

Check the eligibility associated with `deliveryOptionEligibilityDetails[].option`
before offering `DISPUTE_DELIVERY`, `RETURN_TO_SHIPPER`, or `SUPPLEMENT_ADDRESS`.
Date-only Advanced Integrated Visibility webhook events use
`00:00:00+00:00` (UTC) as their time component.

GPS proof of delivery is available for shipments to the U.S. and Canada
from the EU, Latin America, and the Caribbean.

## Shipment creation and validation

### Contacts and addresses

Provide at least one of `personName` and `companyName` for the shipper
contact; the Ship API errors when both are blank or absent.
The December 2025 postal code notice introduces an Eircode requirement for
Ireland. Collect the Eircode in the postal code field for Irish addresses.

### Services and notifications

For Authenticated Delivery, select `FEDEX_AUTHENTICATED_DELIVERY` for
`shipmentSpecialServices.specialServiceType` in the Ship API.
The August 2026 release lists availability in the U.S. and Canada.
The Ship API also supports First, Priority Express, and Priority as domestic
Express parcel service choices in the EU region.

Shipment notifications can send exception and delivery information to the
sender, recipient, and up to six additional email addresses.
Set `"emailreturnshipment": true` in Cancel Shipment to identify and cancel
an email return shipment.

### Locations and acceptance

The Locations Search API accepts a phone number alongside address and
coordinate search modes; location details include operating hours and holidays.
In Finding Locations, optional acceptance filters include weight, dimensions,
and the applicable total customs value, declared value, package type, package
count, special handling, and duties and taxes payor. These check whether the
location can accept the shipment before a Ship API request can fail there.

## Rates and surcharge handling

### Express One Rate

Use `FEDEX_EXTRA_SMALL_BOX` in the Comprehensive Rate API or Ship API for
Express One Rate. It requires carrier-supplied packaging and has a 50 lb limit.
In the Comprehensive Rate API, omitted or invalid `rateDisplayOption` values
fall back to `LOWER_RATE`: the lower of applicable One Rate and standard rates,
or only the customer-supplied packaging rate when dimensions are absent.
Use `SELECTED_RATES_INCLUDING_F1R` for all applicable quotes or
`SELECTED_RATES_EXCLUDING_F1R` for standard quotes only.

### Surcharge scope

For eligible Express multi-piece shipments, including international shipments
and supported domestic services in Canada and Mexico, Ship and Rate responses
show additional handling, oversize, and non-stackable charges in individual
package detail as well as aggregated shipment charges. Count package charges
once when reconciling totals.

High Density, Enhanced Security, and Single Piece are shipment-level
surcharges in non-U.S. markets; applicability depends on package rated weight,
piece count, and security measures.
Packages qualifying for the dimensional Additional Handling Surcharge have
a minimum billable weight of 40 lb (18 kg) for U.S. and international shipments.

See [rating and pickup](references/rating-and-pickup.md) for the U.S. Inbound
Processing Fee, `ANCILLARY_FEE`, and Unauthorized Package Charge conditions.

## Pickup quotes and operations

In Canada and the U.S. outside its territories, one-time on-call pickups are
charged per stop. Recurring automated pickups are billed weekly by selected
pickup days across service types. Both models can include surcharges, waivers,
and discounts.

Add `INCLUDE_PICKUPRATES` to Create Shipment's `processingOptions` and supply
`requestedShipment.pickupDetail` for an on-call pickup quote in the response.
For a future stop, set the detail's `requestType` to `FUTURE_DAY` and supply
both `readyPickupDateTime` and `latestPickupDateTime`.

Cancel through the Pickup Request API before the requested package-ready time.
The API sends pickup confirmations, reminders, and success or failure
confirmations to the registered email address. It rejects invalid values in
`pickupNotificationDetail.emailDetails.locale`.
The [rating and pickup reference](references/rating-and-pickup.md) includes
the future-stop example and the notification triggers and timing.

## Customs, labels, and documents

Use the Regulatory API to store per-product compliance data. In the Ship API,
send commodity-level data such as CPSC certification in `regulatoryDetails`
alongside customs declarations.
For goods in free circulation within European countries, the Ship API supports
the commodity description alone instead of full commodity details.

Use `soldTo` for the purchaser when the purchaser determines how customs
regulations apply. The purchaser can differ from both the recipient and
importer of record. For Canadian exports subject to electronic export
reporting, the value threshold is CAD 2,000 or greater.

Use the Trade Documents Upload API's Upload Encoded Image endpoint to submit
encoded trade-document images. Ship API thermal labels support 300 dpi as well
as 203 dpi in the existing label format. For trailing document tabs, set
`labelStockType` to `STOCK_4X85_TRAILING_DOC_TAB` or `STOCK_4X105_TRAILING_DOC_TAB`.

API-generated labels for shipments into or within Germany automatically
include handling icons for the 10+ kg and 20+ kg bands, superseding temporary
manual stickers for those bands. The January 12, 2026 Ship API update revised
terms on Mexican domestic shipping labels and air waybills; use current
API-generated documents when printing those forms.
