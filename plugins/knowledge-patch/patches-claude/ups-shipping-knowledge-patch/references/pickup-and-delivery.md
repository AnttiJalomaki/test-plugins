# Pickup and Delivery

## Pickup creation fields

`PickupCreationRequest` adds `Notification`, and the API introduces
`PickupCreationRequest_Notification`. `StateProvince` is now optional.

## Smart Pickup API and widget

The [Smart Pickup API](https://developer.ups.com/tag?api=Smart-Pickup-Account-Management)
lets an integration trigger pickups directly. The embeddable widget lets customers
schedule pickups on your site and handles authentication and scheduling requests.
See the [widget guide](https://developer.ups.com/api/reference/smartpickup/widget-guide).

## Lab Logistics Pickup Points

Clinics and laboratories can use the
[Lab Logistics Pickup Points API](https://developer.ups.com/tag?api=UPSPickupPoints)
to schedule daily or date-specific Smart Pickups.

## Pickup notification preferences

Use the [Pickup Notification Preferences API](https://developer.ups.com/tag/Pickup-Notification-Preferences)
to manage notification settings at the account level.

## Track Alert payloads

Track Alert v2 and Track Alert with Photo v2 omit `destination`. Both premium APIs
are available globally and provide `gmtOffset` in `(-/+)HH.MM` format to show how
the local time was calculated.

Enhanced Track Alert has its own YAML file:
[UPSTrackAlertEnhanced.yaml](https://github.com/UPS-API/api-documentation/blob/main/UPSTrackAlertEnhanced.yaml).

## Tracking by reference number

Track by Reference Number accepts `destCountry`, `destZip`, and `shipperNum`
as filters.

## Delivery Intercept eligibility

Both [Tracking](https://developer.ups.com/tag/Tracking) and
[Delivery Intercept](https://developer.ups.com/tag/Delivery-Intercept) expose an
eligibility endpoint. Check it before submitting a request to determine which
intercept types are available.

## Protected Delivery Token

Use the [Protected Delivery Token API](https://developer.ups.com/tag/Protected-Delivery-Token)
to tokenize a shipper-generated PIN. The recipient must verify the PIN before the
package is released.

## DeliveryDefense Address Confidence

Use DeliveryDefense Address Confidence to score a delivery address before
creating a label.
