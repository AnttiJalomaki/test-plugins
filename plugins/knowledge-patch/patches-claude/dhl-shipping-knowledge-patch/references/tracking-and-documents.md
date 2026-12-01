# Tracking and documents

## eCommerce Americas

### Tracking event location and time offset

The Tracking response documents `postalCode` and `country` on entries in `events`. Domestic tracking events also include `gmtOffset`.

### Tracking ID webhook subscriptions

Webhooks support subscriptions by tracking ID. Use the current schema for validation because the January 2026 correction updated both length bounds for `trackingId` and added a minimum length for `hookId`.

## MyDHL Express

### Document image retrieval

Get Image supports `DPF` for a carrier-issued pro forma invoice when one was created, `TAS` for a transport-accompanying document, and `GES` for a generic entry summary. Customs document images can be retrieved for Export and Import document function types, and the requester must be the Exporter of Record for a Customs Entry Document.

### Document image uploads

Shipment can upload updated customs invoice images and supports additional document images for Advanced Shipments.

### Payer-account lookups

From 3.2.0, pass the payer account number to Get Image when looking up uploaded document images, or to Tracking when looking up a shipment by shipment reference.

### Tracking remarks, offsets, and protected data

Set `trackingView=all-check-with-remarks` to request event remarks, which are available at shipment and piece level. Tracking can also return GMT offsets for individual events and accepts an array of controlled-access data codes when requesting protected fields, which are subject to authorization and masking.

```sh
curl --basic --user "${MYDHL_USER}:${MYDHL_PASSWORD}" \
  --get "${MYDHL_TRACKING_URL}" \
  --data-urlencode 'trackingView=all-check-with-remarks'
```

## Parcel Germany Shipping v2

### Shipment documents and identifiers

`GET /orders` retrieves shipping labels, return labels, and export documents. The response carries generated attributes alongside the label, including the shipment number and, since 2.1.9, the consignee routing code. The documented `/orders` response added `returnRoutingCode` in 2.1.13 and the shipment UUID in 2.1.14.

### Label download and recovery

`POST /orders` can return a public `GET /labels` PDF URL that is usable before manifesting. It can remain usable for up to 48 hours after manifesting only if the label was downloaded before manifesting. Expired URLs can return HTTP 500. Use `GET /orders` with the shipment number to retrieve the label for up to three days after manifesting.
