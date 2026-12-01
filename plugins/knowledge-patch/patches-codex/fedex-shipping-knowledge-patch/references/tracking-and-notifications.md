# Tracking and Notifications

Guidance from `merchant-api-catalog`.

## Account-scoped tracking webhooks

Link account numbers to an Advanced Integrated Visibility webhook project to
receive updates for matching inbound, outbound, and third-party-billed
shipments. Choose full tracking history or event-only payloads, and subscribe
to changes in the estimated delivery date or time window.

## Webhook callback IP allowlist

The July 27, 2026 update changed the outbound IPs used for Advanced Integrated
Visibility callbacks. If your endpoint uses an allowlist, apply the updated
callback ranges.
[Callback IP update](https://developer.fedex.com/api/en-us/announcements/outbound_callback_ip_address_update_AIV_customers.html)

## Date-only webhook timestamps

Advanced Integrated Visibility webhook events with a date and no time use
`00:00:00+00:00` (UTC) as the time component.

## Basic tracking quota

The Track API lists a limit of 100,000 calls per day.

## Tracking response fields

Read `scanEvents[].eventType` for `AE` (early) and `AO` (on time), and
`estimatedDeliveryTimeWindow.window` for the `begins` and `ends` timestamps.
Check the eligibility associated with `deliveryOptionEligibilityDetails[].option`
before offering `DISPUTE_DELIVERY`, `RETURN_TO_SHIPPER`, or `SUPPLEMENT_ADDRESS`.

## GPS proof of delivery

GPS proof of delivery is available for shipments to the U.S. and Canada from
the EU, Latin America, and the Caribbean.

## Shipment email recipients

Ship API shipment notifications can send exception and delivery information to
the sender, the recipient, and up to six additional email addresses.
