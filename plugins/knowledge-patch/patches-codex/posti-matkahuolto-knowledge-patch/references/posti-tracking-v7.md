# Posti Tracking API v7

## Tracking v7 endpoint and token URL

Tracking requests use `https://api.posti.fi`, with shipment lookups under `/tracking/7/shipments`. The tracking spec declares OAuth 2.0 client credentials with token URL `/tracking/oauth/token` on that host.

## Shipment lookup by identifier

Append one of these paths to `/tracking/7/shipments` and use GET. The single-identifier paths below declare lengths of 3–60 characters, while `/trackingnumbers/{trackingNumbers}` takes a comma-separated path value.

- `/trackingnumber/{trackingNumber}` or `/trackingnumbers/{trackingNumbers}` searches both parcel and freight tracking numbers.
- `/senderreference/{reference}`, `/receiverreference/{reference}`, and `/ordernumber/{orderNumber}` each search the corresponding parcel and freight keys.
- `/waybillnumber/{waybillNumber}` searches `freight_waybill_number`, and `/goodsitemid/{goodsItemId}` searches `freight_tracking_number`.
- `/errandcode/{errandCode}` and `/consignmentnumber/{consignmentNumber}` search `parcel_errand_code` and `parcel_consignment_number`, respectively.

## Keyword search and find keys

Use `GET /find/{keyword}` under the shipment prefix for one 3–60-character keyword, or `GET /find` with the required `keywords` query array of 1–100 unique strings. The optional `keys` parameter is a comma-separated string that defaults to `all`. It accepts `parcel_all`, `freight_all`, and individual keys, with `!` to exclude a key or group, as in `all,!parcel_order_number`.

- Parcel keys are `parcel_tracking_number`, `parcel_consignment_number`, `parcel_errand_code`, `parcel_order_number`, `parcel_receiver_reference`, and `parcel_sender_reference`.
- Freight keys are `freight_waybill_number`, `freight_tracking_number`, `freight_order_number`, `freight_receiver_reference`, and `freight_sender_reference`. The descriptions also list `mps_cod_group` and `delivery_group`.

```sh
curl --get 'https://api.posti.fi/tracking/7/shipments/find' \
  --header "Authorization: Bearer $POSTI_TRACKING_TOKEN" \
  --data-urlencode 'keywords=AA123456789FI' \
  --data-urlencode 'keywords=BB123456789FI' \
  --data-urlencode 'keys=parcel_tracking_number'
```

Both `keys` schemas encode the entire list as one enum value even though the descriptions show selector combinations. The description for `/find/{keyword}` alone lists `sequence`, and its enum has the malformed fragment `!delivery_groupsequence`. Generated validators may reject the documented selector syntax.

## Shipment filters and pagination

Shipment lookups share `type=ANY|FREIGHT|PARCEL`, `lastModified` for the minimum ISO 8601 modification time, and `order=ASC|DESC`. Use `combined=true` to merge records for the same logical shipment. The spec warns that combining can produce incorrect results when paginating.

Pagination uses `start` (default `0`) with `limit` (default `100`). The schema permits `limit` values from 1 to 1000, while the prose states a hard cap of 100 shipments. Use limits of at most 100 when testing for the end of results. A page shorter than the requested limit indicates exhaustion according to the prose, and a full page can have more results.

## Restricted phone and event-date searches

Under the shipment prefix, `GET /phonenumber/{phoneNumber}` searches a 7–30-character sender or receiver phone number. Its optional `direction` is `SENDING`, `RECEIVING`, or `BOTH` (default). `GET /event/date` matches shipments with an event at or after the optional date-time `from` and strictly before the optional date-time `to`. Both operations are marked restricted.

## Tracking response envelope and localization

Shipment results are objects with separate `parcelShipments` and `freightShipments` arrays, including for a single-identifier lookup. The spec declares `application/json` and `application/vnd.tracking.api.v1+json` on the default response. It lists HTTP `400`, `401`, `403`, `404`, `408`, `500`, and `502` without error body schemas.

Descriptions and service names are objects with optional language keys `fi`, `en`, `sv`, `et`, `lt`, `lv`, and `ru`. Select text by key and allow missing translations. Response properties have no required-field lists, and some are explicitly marked `access: internal`, including the parcel response's `errandCode` and `senderLockerReservation`.

## Parcel status and returns

Read the primary state from `status.code` and return or customs progress from `additionalStatus.code`. Both objects have a localized `description`. The separate `expeditionType` classifies the shipment.

- `status.code` is one of `WAITING`, `RECEIVED`, `IN_TRANSPORT`, `READY_FOR_PICKUP`, `DELIVERED`, `RETURNED_TO_SENDER`, or `OUT_FOR_DELIVERY`.
- `additionalStatus.code` is one of `RETURN_WAITING`, `RETURN_IN_TRANSPORT`, `RETURN_READY_FOR_PICKUP`, `RETURN_DELIVERED`, or `CUSTOMS`.
- `expeditionType` is one of `NORMAL`, `DELIVERY_OFFICE_RETURN`, `CUSTOMER_RETURN`, `FORWARDING`, `ARCHIVING`, or `NEARBY_LOCKER_RETURN`.

A parcel can carry `trackingNumber`, `otherTrackingNumber`, and `consignmentNumber`. `estimatedDeliveryTime` is a date-time and `lastCollectionDate` is a date.

## Products, parties, and references

Tracking represents `product` and each entry in `services` as a string `code` with localized `name` and `additionalInfo`. Party roles are object keys such as `parties.consignor`, `parties.consignee`, `parties.payer`, and `parties.return`. Reference fields such as `references.consignor`, `references.consignee`, `references.orderNumber`, and `references.invoiceNumber` are arrays of strings.

## Measurement units in tracking

Specify the units to return with query parameters on shipment lookups. Each quantity is an object with numeric `value` and string `unit`, including the dimensionless parcel `packageQuantity`.

- `lengthUnit` accepts `MILLIMETRE`, `CENTIMETRE`, and `METRE`. Response units are `mm`, `cm`, and `m`.
- `massUnit` accepts `GRAM` and `KILOGRAM`. Response units are `g` and `kg`.
- `volumeUnit` accepts `CUBIC_MILLIMETRE`, `CUBIC_CENTIMETRE`, `CUBIC_DECIMETRE`, `LITRE`, and `CUBIC_METRE`. Response units are `mm3`, `cm3`, `dm3`, `l`, and `m3`.

## Tracking events and locker details

Entries in `events` carry a date-time `timestamp`, `eventCode`, `reasonCode`, `actionCode`, and location fields `postcode`, `city`, `country`, and `locationCode`. Event labels and detail are in `eventShortName`, `eventDescription`, `eventAdditionalInfo`, `reasonShortName`, and `reasonDescription`. Parcel events can also carry `eventCountryLocation`, `shelfId`, and `lockerDetails` with `lockerID`, `lockerCode`, `lockerRackID`, `lockerAddress`, and `lockerDescription`.

## Pickup and service points on tracked parcels

The shipment's `pickupPoint` has flat address fields such as `street1`, `postcode`, `city`, `country`, and `locationCode`, plus `latitude`, `longitude`, and `availabilityTime`. The separate `servicePoint` has `pupCode`, `parcelLocker`, and an `addresses` array with `languageCode`, `publicName`, `streetAddress`, `postcode`, and `displayPostcode` on each address. Read schedule data from `servicePoint.availability.openingHours` and `servicePoint.availability.exceptions`, whose entries can carry `validFrom` and `validThrough`.

## Shipment documents and monetary data

Proof and advice of delivery links can be returned in `urls.longPodUrl`, `urls.shortPodUrl`, `urls.longEPodUrl`, `urls.shortEPodUrl`, and `urls.aodUrl`. `cashOnDelivery` can include `amount`, `currency`, `reference`, `iban`, and `bic`. Parcel `insuranceValue`, `totalCustomsValue`, and `customsDetails[].declaredValue` each use numeric `amount` and string `currency`. Customs line `quantity` is a string, and `tariffNumber` has `value` plus `type` of `UNKNOWN`, `HS`, or `TARIC`.

## Freight shipment and package tracking

Freight results identify the shipment by `waybillNumber` and use `status.code` values `ORDER_RECEIVED`, `IN_TRANSPORT`, `IN_DELIVERY`, and `DELIVERED`. `pickupDate` and `deliveryDate` are ranges with date-time `earliest` and `latest` values. Individual package tracking numbers and their event histories are under `goodsItems[].packages[]`, alongside the shipment-level `events` array. The goods item can also carry a `dangerousGoods` array.

## Restricted reservation statistics

`GET /tracking/7/reservations/status` requires `from` and `to` delivery date-times, a destination `country`, and a destination `postcode` array. Optional `product` and `service` are arrays. The parameter examples show `postcode=02100,02110,02140`, `product=2104,2182:3122` (product `2182` with additional service `3122`), and `service=2182,3122`. Read `reservations[]` entries with `from`, `to`, integer `count`, and `trackingNumbers`.
