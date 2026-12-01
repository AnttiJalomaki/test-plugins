# Shipping, Rating, and Shipment Linkage

## Shipping label email and sold-to fields

Remove `UndeliverableEMailAddress`, `FromEMailAddress`, `FromName`, `Memo`,
`Subject`, and `SubjectCode` from `LabelDelivery_EMail`.
`AttentionName` is now optional in `Master_SoldTo`.

## Shipping and Rating versions

Shipping has a `v2409` version. Rating supports subversion `2409` and returns
`Zone` in responses for versions `2409` and later.

## International Process Fee

Shipping and Rating use surcharge code `573` for the International Process Fee.
Rating warning `112259` indicates that the fee was added to the shipment.

## Roadie and RoadieXD

Include `AddressLine` in Rating requests for Roadie. For RoadieXD, Shipping adds
service type and subtype codes, Rating adds service codes, and both add
accessorial and surcharge codes.

- [Shipping codes](https://developer.ups.com/api/reference/shipping/appendix1)
- [Rating codes](https://developer.ups.com/api/reference/rating/appendix)

## Rating import and return requests

Rating updated the valid-code descriptions and required request parameters for
`ImportControl` and `ReturnService`. Check the current contract before sending
requests for either service:
[Rating API](https://developer.ups.com/api/reference?loc=en_US&tag=Rating).

## Delivery Confirmation eligibility

Shipping and Rating updated their origin–destination pairs for Delivery
Confirmation. Check the current pairs before quoting or requesting the service.

- [Shipping Appendix 1](https://developer.ups.com/api/reference/shipping/appendix1)
- [Rating Appendix](https://developer.ups.com/api/reference/rating/appendix)

## Premier time in transit

Set `premierIndicator` in a Time in Transit request for Premier transit-time
calculations when the shipment contains a Premier package:
[Time in Transit API](https://developer.ups.com/tag/Time-in-Transit).

## Open Account rate fields

Open Account adds `RateTypeCode` and `RateConstructCode`.

## World Ease shipment creation

World Ease is contractual and consolidates shipments for one import country or
a group of EU destinations. Create its master and child shipments with the
Shipping API before using World Ease Shipment Management. The Shipping API
supports Canada-origin World Ease package shipments.

- [Shipping business rules](https://developer.ups.com/api/reference/shipping/business-rules)
- [Shipping FAQ](https://developer.ups.com/api/reference/shipping/faq?loc=en_US)

World Ease Shipment Management has its own specification:
[WorldEaseShipmentManagement.yaml](https://github.com/UPS-API/api-documentation/blob/main/WorldEaseShipmentManagement.yaml).

## Worldwide Economy master-carton linkage

Consolidated Worldwide Economy shipments are linked to their master carton by
`MasterCartonID`, which lets integrations track the carton and the shipments it
contains. See the
[Shipping business rules](https://developer.ups.com/api/reference/shipping/business-rules).

## Added error codes

| API | Added codes |
| --- | --- |
| Shipping | `120466` |
| Label Recovery | `9801061`, `9801062`, `9801064`, `9801065`, `9801067` |
| Dangerous Goods | `9190048` |
| Pre Notification | `9290059` |

- [Shipping error codes](https://developer.ups.com/api/reference/shipping/errors)
- [Dangerous Goods errors](https://developer.ups.com/api/reference/dangerousgoods/errors)
- [Pre Notification errors](https://developer.ups.com/api/reference/prenotification/errors)
