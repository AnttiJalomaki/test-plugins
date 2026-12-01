# Pickup, freight, and supply chain

## Smart Pickup API and widget

The Smart Pickup API lets an integration trigger pickups directly. The embeddable
widget lets customers schedule pickups on your site and handles authentication
and scheduling requests.

- [Smart Pickup API](https://developer.ups.com/tag?api=Smart-Pickup-Account-Management)
- [Widget guide](https://developer.ups.com/api/reference/smartpickup/widget-guide)

## Lab Logistics Pickup Points

Clinics and laboratories can use the Lab Logistics Pickup Points API to schedule
daily or date-specific Smart Pickups.
See the [Pickup Points API](https://developer.ups.com/tag?api=UPSPickupPoints).

## Pickup notification preferences

Use the Pickup Notification Preferences API to manage notification settings at
the account level.
See [Pickup Notification Preferences](https://developer.ups.com/tag/Pickup-Notification-Preferences).

## Pickup creation fields

`PickupCreationRequest` adds `Notification`, and the API introduces
`PickupCreationRequest_Notification`. `StateProvince` is now optional.

## TradeDirect shipments

The Shipping API supports the TradeDirect product, which also has a dedicated
API for direct international shipments from manufacturers to consumers.
See the [TradeDirect API](https://developer.ups.com/api/reference?loc=en_US&tag=TradeDirect).

## World Ease shipment creation

World Ease is contractual and consolidates shipments for one import country or
a group of EU destinations. Create its master and child shipments with the
Shipping API before using World Ease Shipment Management. The Shipping API
supports Canada-origin World Ease package shipments.

- [Shipping business rules](https://developer.ups.com/api/reference/shipping/business-rules)
- [Shipping FAQ](https://developer.ups.com/api/reference/shipping/faq?loc=en_US)

## Worldwide Economy master-carton linkage

Consolidated Worldwide Economy shipments are linked to their master carton by
`MasterCartonID`, which lets integrations track the carton and the shipments it
contains.
See [Shipping business rules](https://developer.ups.com/api/reference/shipping/business-rules).
