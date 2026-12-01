# Tracking

## Creating and identifying trackers

### Standalone tracker identity

Carriers recycle tracking codes. `POST /v2/trackers` returns the existing tracker when the same user submits the same `tracking_code` and `carrier` within three months of creation. Store the returned `trk_...` ID for later operations. Supply `carrier` when codes could match multiple carriers. Some carriers also require credentials to retrieve tracking updates for standalone trackers.

### Carrier values for tracker requests

Use the documented `carrier` values such as `ColumbusLastMile` for CDL Last Mile Solutions, `DhlEcs` for DHL eCommerce Solutions, `FedexSmartPost` for FedEx SmartPost, `LaserShipV2` for LaserShip, `OntracV3` for OnTrac v3, `PassportGlobal` for Passport, `OmniParcel` for SEKO OmniParcel, `TforceConcise` for TForce Logistics, and `UspsShip` for USPS Ship.

### Batch tracker creation

Use `POST /v2/trackers/batch` to create trackers for up to 100 tracking codes per request. Split larger lists into multiple requests.

### Carrier-specific tracker credentials

UniUni and `FirstMileConcise` support standalone tracker creation without a carrier account. DaiPost supports API-key authentication for tracking.

## Reading tracking events and delivery estimates

### Tracking status and scan timestamps

Read the current state from the tracker's `status` and the state at a historical scan from `tracking_details[].status`. Both have a separate `status_detail` field for sub-states such as `arrived_at_pickup_location`, `delivery_exception`, `transit_exception`, and `transferred_to_destination_carrier`. A scan's `datetime` uses the event location's time zone when it can be resolved and falls back to UTC when location information is insufficient.

### Carrier delivery details

When supplied, `carrier_detail.est_delivery_date_local` and `est_delivery_time_local` give the carrier's local delivery estimate. Structured origin and destination data are in `origin_tracking_location` and `destination_tracking_location`. For hybrid services, `carrier_detail.alternate_identifier` can contain a last-mile tracking number and may be populated after label purchase.

### Tracking response additions

The tracking detail response includes a carrier code, and geocoded tracking exposes a local timestamp and a confidence score.

### Tracking carrier delivery estimates

UniUni v2 tracking supports estimated delivery dates, and FirstMile tracking responses can include `estimated_delivery`.

### FedEx signature proof of delivery

Use the Tracking API with FedEx tracking credentials to retrieve signature images and proof-of-delivery documents.

## Webhooks, polling, and tests

### Carrier tracking webhooks

Jitsu, `AxlehireV3`, and Veho support webhook-based tracking.

### USPS Ship tracker polling

Polling can be disabled for USPS Ship standalone trackers.

### Deterministic tracking tests

Create a tracker with a test API key and a canned code to receive a matching state and a webhook at the test-mode URL. The codes are `EZ1000000001` for `pre_transit`, `EZ2000000002` for `in_transit`, `EZ3000000003` for `out_for_delivery`, `EZ4000000004` for `delivered`, `EZ5000000005` for `return_to_sender`, `EZ6000000006` for `failure`, and `EZ7000000007` for `unknown`.

## Searching, paging, and deleting trackers

### Tracking-code search window

Use `GET /v2/trackers` with the `tracking_codes` array and optional `carrier` to find trackers by tracking code. Its bounds filter tracker creation time. `start_datetime` defaults to one month ago or one month before a supplied `end_datetime`. `end_datetime` defaults to the end of the current day or one month after a supplied `start_datetime`. Supply both bounds to search a wider interval.

### Tracker list pagination

The tracker list endpoint defaults to `page_size=20` and caps it at 100. Use one cursor per request, `before_id` for older records or `after_id` for newer records, and read `has_more` to detect another page.

### Permanent tracker deletion

`DELETE /v2/trackers/:id` returns `{"success": true}`, permanently removes the tracker, and stops its future webhook deliveries. Retrieving the deleted ID returns `404 Not Found`.

## MCP tracking

### MCP external tracking

Source: `2026-10-easypost-release-notes`.

Use `create_tracker` for tracking numbers obtained outside the platform. This call is billed or metered.
