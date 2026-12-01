# Matkahuolto Tracking

## Storefront tracking

A merchant can display carrier-provided tracking information on its own storefront. [Tracking specification v1.3](https://assets.ctfassets.net/lt6mvg8ztynj/4q2klO2hq6XX3QvBDhmsAb/d919607de1c886788be4dc7c52d811b3/MHTracking_EngV1.3.pdf)

## Tracking query parameters and formats

Use HTTP Basic authentication with tracking credentials to GET `https://extservices.matkahuolto.fi/mpaketti/public/tracking` or `https://extservicestest.matkahuolto.fi/mpaketti/public/tracking` for your own shipments. Send up to ten comma-separated shipment or parcel identifiers in `ids`, or supply at least one of the time bounds `from` and `to` in date-time form such as `2018-01-11T11:47:30`. A request without any of these selectors fails with HTTP 400. XML is the default response. Send `Accept: application/json` for JSON.

```sh
curl --user 'USER:PASSWORD' --header 'Accept: application/json'   'https://extservices.matkahuolto.fi/mpaketti/public/tracking?ids=MH302164795FI,MH302164795F3'
```

## Tracking event fields

XML puts `Event` elements inside `MHTrackingEvents`. Each event has a unique `EventId` and can carry `ShipmentNumber`, `ParcelNumber`, `SenderReference`, `EventCode`, `EventTime` (the example includes a UTC offset), `EventPlace` (city), `OfficeCode` (office identifier), and `Remarks`. `Signature` is the receiving person's name for handover events `60` and `61`. `ReturnShipmentNumber` is populated for an uncollected return (`70`).

## Tracking event codes

Preserve the leading zeroes in `02` and `08` when mapping event codes. In particular, distinguish delivery to the point (`47`), receipt at the point (`48`), and readiness for customer collection (`50`).

- `02` electronic advance notice received, `08` picked up from sender, `10` received at departing parcel point, `12` consolidated, `15` received for carriage, `25` loaded for main transport, `35` received at destination terminal.
- `40` waiting to be loaded for delivery, `41` waiting to be loaded for parcel point, `45` loaded for delivery, `46` loaded for delivery to parcel point, `47` delivered to parcel point, `48` received at parcel point, `50` ready for collection.
- `55` first arrival notification, `56` second arrival notification, `57` manual arrival notification, `60` handed to recipient, `61` handed to proxy, `62` handover cancelled, `65` COD paid to sender, `70` returned uncollected, `97` delivery attempt unsuccessful, `104` deviation added (introduced in tracking v1.3).

## Tracking errors and empty results

An XML error response uses `MHTrackingEvents/Error` entries with `EventId`, `ErrorCode`, and `ErrorText`. HTTP `400` maps to `10` for a missing selector, `11` for invalid date format, `12` for more than ten identifiers, or `13` for too large a time range. HTTP `401` maps to `50` for failed authentication and `405` to `60` for a method other than GET. A valid query with no matching events returns an empty result.
