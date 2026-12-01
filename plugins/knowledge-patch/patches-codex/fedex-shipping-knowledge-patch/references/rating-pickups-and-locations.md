# Rating, Pickups, and Locations

Guidance from `merchant-api-catalog`.

## One Rate Extra Small Box

Use `FEDEX_EXTRA_SMALL_BOX` when quoting with the Comprehensive Rate API or
creating a shipment with the Ship API for Express One Rate. The option requires
carrier-supplied packaging and has a 50 lb weight limit.

## Selecting One Rate quotes

In the Comprehensive Rate API, omitted or invalid `rateDisplayOption` values
fall back to `LOWER_RATE`, which returns the lower of the applicable One Rate
and standard rates and returns only the customer-supplied packaging rate when
dimensions are absent.

- Set `SELECTED_RATES_INCLUDING_F1R` for all applicable quotes.
- Set `SELECTED_RATES_EXCLUDING_F1R` for standard quotes only.

## Package-level handling and oversize surcharges

For eligible Express multi-piece shipments, including international shipments
and supported domestic services in Canada and Mexico, Ship and Rate responses
show additional handling, oversize, and non-stackable charges in individual
package detail as well as the aggregated shipment charges. Count the package
charges once when reconciling totals.

## Non-U.S. shipment surcharges

High Density, Enhanced Security, and Single Piece are shipment-level surcharges
in non-U.S. markets. Applicability depends on package rated weight, piece count,
and security measures.

## U.S. inbound processing fee

The January 2025 Rate API update added a U.S. Inbound Processing Fee for
international Express and Ground imports, with exemptions for Puerto Rico–U.S.
shipments in either direction and U.S.-origin shipments. `ANCILLARY_FEE` can
represent either this processing fee or a customs border fee.

## Dimensional handling minimum billable weight

Packages qualifying for the dimensional Additional Handling Surcharge have a
minimum billable weight of 40 lb (18 kg) for U.S. and international shipments.

## Unauthorized Express package charge

Express parcels exceeding network weight or dimension limits can incur the
Unauthorized Package Charge on international routes and on domestic routes
outside Brazil, Chile, Colombia, Malaysia, Mexico, Thailand, the U.K., and the
U.S. When several non-standard shipment surcharges qualify, the rating hierarchy
determines which charges apply.

## Pickup billing

In Canada and the U.S. outside its territories, one-time on-call pickups are
charged per stop. Recurring automated pickups are billed weekly by the number
of selected pickup days across service types, and both billing models can
include surcharges, waivers, and discounts.

## Pickup quotes during shipment creation

Add `INCLUDE_PICKUPRATES` to Create Shipment's `processingOptions` and supply
`requestedShipment.pickupDetail` to get an on-call pickup quote in the response.
For a future stop, set the detail's `requestType` to `FUTURE_DAY` and provide
both ends of the pickup window.

```json
{
  "pickupDetail": {
    "requestType": "FUTURE_DAY",
    "readyPickupDateTime": "2026-12-03T09:00:00",
    "latestPickupDateTime": "2026-12-03T16:00:00"
  }
}
```

## Saturday Premium Processing

Saturday Pickup became Saturday Premium Processing in the August 2025 Ship API
update. Applicable services incur a new surcharge.

## Pickup cancellation cutoff

Cancel a scheduled pickup through the Pickup Request API before the requested
package-ready time.

## Pickup email notifications

The Pickup Request API sends the registered email address confirmations for
creating or modifying a pickup, reminders the day before and morning of pickup,
and success or failure confirmations. It rejects invalid values in
`pickupNotificationDetail.emailDetails.locale`.

## Location search by phone number

The Locations Search API accepts a phone number as a search input alongside its
address and coordinate search modes. Location details include operating hours
and holidays.

## Hold at Location acceptance filtering

In Finding Locations, provide weight and dimensions plus the applicable total
customs value, declared value, package type, package count, special handling,
and duties and taxes payor. These optional filters check whether the location
can accept the shipment before a Ship API request can fail at the selected
location.
