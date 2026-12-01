# Shipment, Label, and Manifest Lifecycle

## eCommerce Americas

### Consignee delivery instructions

Set the optional `deliveryInstructions` field inside `consigneeAddress` in the Label request.

### PDF labels and label voiding

Label supports PDF output. Use the Void Label endpoint to void an existing label.

### Domestic and hazmat label layouts

Domestic label samples show 2D barcodes and revised Custom Label Text placement, and the hazmat samples omit the sort code from the indicia block and include a category `09` Small Quantity Provision example. Use the April 2026 samples for the revised permit indicia, service-level, and destination ZIP presentation on domestic and hazmat labels.

### Product-scoped manifest closeout

Pass the optional `products` field on a Manifest request to close out all packages by product. Domestic Auto-Manifest is available for clients.

## MyDHL Express

### Request validation

MyDHL checks the request schema before applying business rules and returns validation errors in the service result message.

### Customer reference validation

In 3.3.0, Shipment and Add Piece validate shipment-level and package-level customer reference types against CI Mask reference data. The `customerShipmentReferenceType` dataset now indicates whether a reference type allows multiple entries.

### Customer references in notifications

Shipment notification emails can print up to 100 customer references of type `CU` from 3.3.0.

### Pickup instructions and shipper details

A Shipment pickup request supports three additional pickup instructions of up to 80 characters each. From 3.3.0, Shipment can pass `shipperDetails` on courier requests to populate the shipper role on the shipment manifest.

### Standard packaging dimensions

In Shipment and Rates, supplying the package type code for standardized Express packaging lets the API populate that package's dimensions. When supplying explicit Shipment dimensions, use values greater than `0.001` to satisfy the positive-dimension validation.

### Adding pieces to an existing shipment

Use Add Piece before the shipment has been picked up or scanned.

### Shipment validation without label creation

Shipment can run data validation without generating a label. The Shipment request field `function` was removed in 2.3.1.

### Label-free shipments

Shipment supports label-free returns. From 3.3.0, it also supports a fallback where label-free service is unavailable at the location.

### Matching pieces to their labels

Request `linkLabelsByPieces` as a `getAdditionalInformation` type code on Shipment. The response includes fields linking each piece's reference number to its transport label or waybill image.

### Transport label output

Shipment can fit PDF labels to A4, accepts external license-plate barcode identifier types, and can render `provinceName` on transport labels and waybills. Transport labels also account for agreed services on the shipper account, including `TF` (Verified Delivery), CIN2, and GoGreen or GoGreen+.

## Parcel Germany Shipping

### Billing number and product selection

On `POST /orders`, the API checks `product` against the procedure embedded in `billingNumber`. Treat that number as a 14-character string composed of the 10-digit EKP, two-character procedure, and two-character participation, for example `12345678905301` for `1234567890`, `53`, and `01`. A merchant can have multiple participations per product, and service eligibility depends on the product, contract, and user permissions.

### Order validation and batch correlation

Use `POST /orders?validate=true` to validate before creating a shipment or label. The response has an array even for a single order and preserves request order. For multi-order validation, the documented response may omit `shipmentRefNo`, so correlate by array position. Save a valid order body to `shipment.json` and set `PARCEL_TOKEN` to the access token.

```sh
curl 'https://api-sandbox.dhl.com/parcel/de/shipping/v2/orders?validate=true' \
  --header "Authorization: Bearer ${PARCEL_TOKEN}" \
  --header 'Content-Type: application/json' \
  --data-binary @shipment.json
```

### Parcel count, weight, and dimensions

Create one shipment per physical parcel. For a multi-parcel order, `costCenter` can print sequence markers such as `1/2` and `2/2` on separate labels. Supply weight in `kg` or `g`. Dimensions are optional and require a unit, length, width, and height when provided.

### Consignee request fields

Use `lockerID` for a Packstation consignee in the Shipping v2 request. Omit optional `phone` and `email` values or send JSON `null` when unavailable. Whitespace-only strings can cause business validation to reject the label.

### Saved shipper references

Create a sender entry under **Parcel & Goods → Shipping → Address Book → Senders** in the Business Customer Portal and pass its reference as `shipperRef`. A reference with a saved address can supply the shipper details on its own. An unknown reference returns HTTP 400.

### Sender references with an explicit shipper

Since the June 26, 2026 update to 2.1.14, a logo-only `shipperRef` adds its logo to the explicit shipper. When the reference has a saved address and logo, electronic shipment data (PAN) records the reference as the regulator and the explicit shipper as the depositor. The depositor address controls the shipping label and the destination for undeliverable returns.

### Address encoding and usable labels with warnings

Set `mustEncode=true` on `POST /orders` if labels must have encodable addresses. Without it, an unmatched street can produce a usable label and a warning, with possible surcharges. A routing code ending in six or more zeros indicates this case. A label returned with a format adjustment or a Warenpost-to-Kleinpaket substitution warning remains valid.

### Kleinpaket product and country

Kleinpaket replaced domestic Warenpost on January 1, 2025. Since October 15, 2025, Kleinpaket requests must explicitly set `Consignee.ContactAddress.country` to an ISO 3166-1 alpha-3 country code, such as `DEU`. The previous `DEU` default was removed.

### Print settings and logo controls

The API inherits the Business Customer Portal's printer settings. Use `printFormat`, `retourePrintFormat`, and `combine` to override settings for one request. From 2.1.14, set `printDhlLogo` and `printDhlLogoRetoure` for outbound and return-label logo control. Omission uses the portal settings.

### Label stock and rendering

Print at the original scale and use 203 dpi for thermal labels. Available format values include `A4`, `910-300-700`, `910-300-710`, `910-300-300` (laser), `910-300-600` and `910-300-400` (thermal fanfold), and `910-300-610` and `910-300-410` (thermal roll). The `910-300-700-oz` and `910-300-300-oz` variants omit supplementary labels. PDF is the standard implementation. Rendering your own labels to the Common Label Specification requires separate approval.

### Compact 100 × 70 mm labels

Only Kleinpaket and Warenpost International support this format. It omits shipper `name2` and `name3` and German consignee `name3`. International addresses have six printed lines, with the destination country on the last line.

### Shipment documents and identifiers

`GET /orders` retrieves shipping labels, return labels, and export documents. The response carries generated attributes alongside the label, including the shipment number and, since 2.1.9, the consignee routing code. The documented `/orders` response added `returnRoutingCode` in 2.1.13 and the shipment UUID in 2.1.14.

### Label download and recovery

`POST /orders` can return a public `GET /labels` PDF URL that is usable before manifesting. It can remain usable for up to 48 hours after manifesting only if the label was downloaded before manifesting. Expired URLs can return HTTP 500. Use `GET /orders` with the shipment number to retrieve the label for up to three days after manifesting.

### Closeout and cancellation

Use `POST /manifests` for explicit closeout, including closeout by `billingNumber`, and `GET /manifests` to retrieve reports with sheet numbers associated with billing and shipment numbers. `/manifests` can return HTTP 200 when no shipments are available for closeout. Before closeout, correct a shipment by calling `DELETE /orders` and creating a replacement with `POST /orders`. Once manifested, the shipment is locked.

### Automatic closeout times

The regular automatic closeout is at 17:45 by default or at the time configured in the Business Customer Portal. Paket International has an additional daily closeout at 20:45 for orders created after the regular closeout. Manifest these shipments before physical handover to the international postal operator.

### Domestic return labels

Book a domestic in-box return label while creating the outbound shipment. From 2.1.3, the return shipment number is in `returnShipmentNo`, and from 2.1.10 the return label prints `name2` and `name3`. Use Parcel Germany Returns for on-demand return labels and international returns.

### Cash on delivery

Use EUR for cash on delivery. Depending on user permissions, you may need to save the bank account in the Business Customer Portal and supply an account reference (`AccountReference`).

### International Premium

For destinations with no Economy product, `premium=false` can still yield a Premium label.

### Shipment notifications and recipient signature

Use Paketankündigung for shipment notifications. The older Versandbestätigung stopped being supported in 2.1.6 and was removed from value-added services in 2.1.7. Since July 1, 2023, book Empfängerunterschrift per shipment when a recipient signature is required.

### GoGreen Plus and label artwork

GoGreen Plus was introduced for domestic outbound shipments and returns in 2.1.13. GoGreen ended August 31, 2026, with the old logo due off labels by that date. The old GoGreen Plus logo was due off labels by September 27, 2026, and the replacement GoGreen Plus claim is optional.
