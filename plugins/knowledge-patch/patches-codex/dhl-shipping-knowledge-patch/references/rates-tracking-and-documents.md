# Rates, Tracking, Images, and Reference Data

## eCommerce Americas

### Product Finder rates and delivery estimates

The Product Finder response describes pricing in `rate` with `priceZone`, `amount`, `currency`, and `effectiveFrom`, and delivery estimates in `estimatedDeliveryDate` with `calculate`, `deliveryBy`, `expectedShipDate`, and `expectedTransit`.

### Product Finder shipment dates

Read `shipDate` from the Product Finder response. The `rateDate` request field is deprecated.

### Product Finder rate components and BPM

Delivery Area Surcharge is a documented rate component. BPM rates are available when explicitly requested.

### Package type and billable weight

Product Finder and Label accept `packageType` within the optional `dimension` object for billable-weight calculation. Use the allowed values in the Package Types reference.

### Tracking event location and time offset

The Tracking response documents `postalCode` and `country` on entries in `events`. Domestic tracking events also include `gmtOffset`.

### Tracking ID webhook subscriptions

Webhooks support subscriptions by tracking ID. Use the current schema for validation because the January 2026 correction updated both length bounds for `trackingId` and added a minimum length for `hookId`.

## MyDHL Express

### Product lookup and shipment planning

Product lookup is limited to one-piece shipments. Use Rating to discover the products and value-added services available on the account before passing the selected product and services to Shipment.

### Rating response options

Rates can return dependent or mutually exclusive services, inbound and outbound sort codes, and either a quoted or a committed estimated delivery date. Shipment validates that the product and network combination is allowed on the account.

### Account-specific pickup cutoffs

From 3.3.0, Shipment and pickup creation and updates validate against the pickup cutoff for the shipper account number. Rates uses the same account-specific cutoff to determine pickup capabilities.

### Versioned cutoff response field

With the `x-version` behavior introduced in 2.12.0, Shipment and Rates return `pickupCutoffSameDayOutboundProcessing` in place of `GMTCutoffTime`.

### Product, Rating, and Landed Cost data use

The API terms prohibit storing or modifying Product or Rating data and require prior written consent for third-party disclosure or competitive analysis and derivation. Landed Cost is offered to business customers, and its terms prohibit repackaging or reselling the service or its data and building a database from its results.

### Reference Data datasets

Use Reference Data for current codes, including units of measurement and supported languages for commercial invoices, shipment receipts, notification emails, and tracking. From 3.3.0, the `country` dataset includes the ISO currency code and the currency name.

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

### Breakbulk identifiers, rating, and screening

Use Identifier to allocate identifiers upfront for Breakbulk or Loose Break Bulk, and Early Shipment Screening to perform denied-party checks on Breakbulk child shipments. Shipment and Rates can return rates for customers onboarded to product `B` (BBX).
