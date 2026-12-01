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
shipment creation, rates, pickups, locations, tracking, customs, or labels.
Use the quick references below for changed requirements and common requests;
the topic files retain the detailed conditions and regional limits.

## Reference index

| Reference | Topics |
| --- | --- |
| [Labels and Migration](references/labels-and-migration.md) | Web Services retirement, thermal labels, German handling icons, Mexican label terms |
| [Customs and Trade](references/customs-and-trade.md) | Trade-document images, regulatory data, European commodities, sold-to party, U.S. imports, Irish addresses, Canadian exports |
| [Rating, Pickups, and Locations](references/rating-pickups-and-locations.md) | One Rate, surcharges, pickup billing and quotes, cancellation and notifications, location search and acceptance |
| [Shipments and Services](references/shipments-and-services.md) | Authenticated Delivery, shipper validation, C.O.D., email returns, EU domestic services |
| [Tracking and Notifications](references/tracking-and-notifications.md) | Account webhooks, callback IPs, tracking fields and quota, GPS proof of delivery, shipment email recipients |

## Retirements and changed requirements

### Web Services migration

Web Services moved to maintenance-only support on July 1, 2026.
Migrate integrations that use Web Services to the current APIs.
The Web Services test environment retires at the end of December 2026.
Migrate tracking calls to the Track API before Web Services Track is disabled
on February 1, 2027.

### U.S.-destination C.O.D.

Express and Ground removed C.O.D. and electronic C.O.D. for U.S. destinations
on July 31, 2023.
Intra-Canada and Ground shipments from the U.S. to Canada retain those options
where supported.

### U.S. de minimis suspension

The suspension starts August 29, 2025, at 00:01 EDT for international shipments.
From that cutoff, a low declared value alone no longer qualifies a U.S.-bound
order for duty-free treatment under that exemption.

### Irish shipping addresses

The December 2025 postal code notice introduces an Eircode requirement for
Ireland. Collect the Eircode in the postal code field for Irish addresses.

### Webhook callback allowlists

The July 27, 2026 update changed the outbound IPs used for Advanced Integrated
Visibility callbacks. If the endpoint uses an allowlist, apply the updated
callback ranges linked in [Tracking and Notifications](references/tracking-and-notifications.md).

### Saturday Premium Processing

Saturday Pickup became Saturday Premium Processing in the August 2025 Ship
API update. Applicable services incur a new surcharge.

## Shipment requests

### Validate the shipper contact

Provide at least one of `personName` and `companyName` for the shipper contact.
The Ship API returns an error when both are blank or absent.

### Request Authenticated Delivery

In the Ship API, select `FEDEX_AUTHENTICATED_DELIVERY` for
`shipmentSpecialServices.specialServiceType`.
The August 2026 release lists availability in the U.S. and Canada.

### Cancel an email return shipment

Set `"emailreturnshipment": true` in the Cancel Shipment request to identify
and cancel an email return shipment.

## Rates and package charges

### Choose One Rate quotes

In the Comprehensive Rate API, omitted or invalid `rateDisplayOption` values
fall back to `LOWER_RATE`.
This returns the lower of the applicable One Rate and standard rates, and
returns only the customer-supplied packaging rate when dimensions are absent.

- Set `SELECTED_RATES_INCLUDING_F1R` for all applicable quotes.
- Set `SELECTED_RATES_EXCLUDING_F1R` for standard quotes only.

### Use the Extra Small Box

Use `FEDEX_EXTRA_SMALL_BOX` when quoting with the Comprehensive Rate API or
creating a shipment with the Ship API for Express One Rate.
It requires carrier-supplied packaging and has a 50 lb weight limit.

### Reconcile package surcharges

For eligible Express multi-piece shipments, including international shipments
and supported domestic services in Canada and Mexico, Ship and Rate responses
show additional handling, oversize, and non-stackable charges in individual
package detail as well as aggregated shipment charges.
Count the package charges once when reconciling totals.

Packages qualifying for the dimensional Additional Handling Surcharge have a
minimum billable weight of 40 lb (18 kg) for U.S. and international shipments.
See [Rating, Pickups, and Locations](references/rating-pickups-and-locations.md)
for the other surcharge conditions and regional exceptions.

## Pickups and location acceptance

### Quote an on-call pickup during shipment creation

Add `INCLUDE_PICKUPRATES` to Create Shipment's `processingOptions` and supply
`requestedShipment.pickupDetail` to get an on-call pickup quote in the response.
For a future stop, set the detail's `requestType` to `FUTURE_DAY` and provide
both ends of the pickup window:

```json
{
  "pickupDetail": {
    "requestType": "FUTURE_DAY",
    "readyPickupDateTime": "2026-12-03T09:00:00",
    "latestPickupDateTime": "2026-12-03T16:00:00"
  }
}
```

### Cancel before the ready time

Cancel a scheduled pickup through the Pickup Request API before the requested
package-ready time.
The API rejects invalid values in `pickupNotificationDetail.emailDetails.locale`.

### Check Hold at Location acceptance

In Finding Locations, provide weight and dimensions plus the applicable total
customs value, declared value, package type, package count, special handling,
and duties and taxes payor.
These optional filters check whether the location can accept the shipment
before a Ship API request can fail at the selected location.

## Customs and trade data

Use the Regulatory API to store per-product compliance data.
In the Ship API, send commodity-level data such as CPSC certification in the
`regulatoryDetails` array alongside customs declarations.

Use `soldTo` for the purchaser when the purchaser determines how customs
regulations apply. The purchaser can differ from both the recipient and the
importer of record.

For goods in free circulation within European countries, the Ship API supports
submitting the commodity description alone instead of full commodity details.

## Tracking and delivery updates

### Subscribe by account

Link account numbers to an Advanced Integrated Visibility webhook project for
matching inbound, outbound, and third-party-billed shipment updates.
Choose full tracking history or event-only payloads, and subscribe to changes
in the estimated delivery date or time window.
Date-only events use `00:00:00+00:00` (UTC) as the time component.

### Read tracking responses

The Track API lists a limit of 100,000 calls per day.
Read `scanEvents[].eventType` for `AE` (early) and `AO` (on time).
Read `estimatedDeliveryTimeWindow.window` for the `begins` and `ends` timestamps.
Check the eligibility associated with `deliveryOptionEligibilityDetails[].option`
before offering `DISPUTE_DELIVERY`, `RETURN_TO_SHIPPER`, or `SUPPLEMENT_ADDRESS`.
