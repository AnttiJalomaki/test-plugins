# Shipping, rating, and tracking

## Shipping label email and sold-to fields

Remove `UndeliverableEMailAddress`, `FromEMailAddress`, `FromName`, `Memo`,
`Subject`, and `SubjectCode` from `LabelDelivery_EMail`.
`AttentionName` is now optional in `Master_SoldTo`.

## Track Alert payloads

Track Alert v2 and Track Alert with Photo v2 omit `destination`.
Both premium APIs are available globally and provide `gmtOffset` in
`(-/+)HH.MM` format to show how the local time was calculated.

## Shipping and Rating version selection

Shipping has a `v2409` version. Rating supports subversion `2409` and returns
`Zone` in responses for versions `2409` and later.

## Rating import and return requests

Rating updated the valid-code descriptions and required request parameters for
`ImportControl` and `ReturnService`. Check the current contract before sending
requests for either service.
See the [Rating API](https://developer.ups.com/api/reference?loc=en_US&tag=Rating).

## Delivery Confirmation eligibility

Shipping and Rating updated their origin–destination pairs for Delivery
Confirmation. Check the current pairs before quoting or requesting the service:

- [Shipping Appendix 1](https://developer.ups.com/api/reference/shipping/appendix1)
- [Rating Appendix](https://developer.ups.com/api/reference/rating/appendix)

## Delivery Intercept eligibility

Both Tracking and Delivery Intercept expose an eligibility endpoint. Check it
before submitting a request to determine which intercept types are available.
See the [Tracking API](https://developer.ups.com/tag/Tracking) and
[Delivery Intercept API](https://developer.ups.com/tag/Delivery-Intercept).

## Tracking by reference number

Track by Reference Number accepts `destCountry`, `destZip`, and `shipperNum`
as filters.

## International Process Fee

Shipping and Rating use surcharge code `573` for the International Process Fee.
Rating warning `112259` indicates that the fee was added to the shipment.

## Premier time in transit

Set `premierIndicator` in a Time in Transit request for Premier transit-time
calculations when the shipment contains a Premier package.
See the [Time in Transit API](https://developer.ups.com/tag/Time-in-Transit).

## Roadie and RoadieXD

Include `AddressLine` in Rating requests for Roadie.
For RoadieXD, Shipping adds service type and subtype codes, Rating adds service
codes, and both add accessorial and surcharge codes.
See [Shipping codes](https://developer.ups.com/api/reference/shipping/appendix1)
and [Rating codes](https://developer.ups.com/api/reference/rating/appendix).

## Open Account rate fields

Open Account adds `RateTypeCode` and `RateConstructCode`.

## Shipping and label recovery error codes

Shipping adds `120466`.
Label Recovery adds `9801061`, `9801062`, `9801064`, `9801065`, and `9801067`.
See [Shipping error codes](https://developer.ups.com/api/reference/shipping/errors).

## Dangerous Goods and Pre Notification error codes

Dangerous Goods adds `9190048`, and Pre Notification adds `9290059`.
See [Dangerous Goods errors](https://developer.ups.com/api/reference/dangerousgoods/errors)
and [Pre Notification errors](https://developer.ups.com/api/reference/prenotification/errors).
