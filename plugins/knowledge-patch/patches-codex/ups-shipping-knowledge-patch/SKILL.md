---
name: ups-shipping-knowledge-patch
description: UPS Shipping
version: null
license: MIT
metadata:
  author: Nevaberry
---


# UPS Shipping

Load this skill when updating UPS API integrations for request or response
changes, credentials, shipment compliance, tracking, or pickup workflows.
Use the topic references for complete field names, conditions, and source links.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migrations and platform integration](references/migrations-and-platform.md) | Array behavior, TLS trust stores, OAuth, portal access, webhook credentials, API enrollment, MCP, YAML specifications |
| [Shipping, rating, and tracking](references/shipping-rating-and-tracking.md) | Removed fields, tracking payloads and filters, versions, errors, fees, transit times, Roadie, service eligibility |
| [International compliance and delivery assurance](references/international-compliance-and-assurance.md) | Customs, Windsor Lane, tax IDs, Paperless Invoice, Global Checkout, Export Assure, delivery confidence, protected delivery |
| [Pickup, freight, and supply chain](references/pickup-freight-and-supply-chain.md) | Smart Pickup, pickup notifications and fields, TradeDirect, World Ease, Worldwide Economy |

## Migrations and changed contracts

### Consistent arrays and deprecated paths

Use these versions to consistently receive arrays for fields documented as arrays:

| APIs | Version |
| --- | --- |
| Shipping, Rating, Pickup, Dangerous Goods Chemical Reference Data | `v2403` |
| Dangerous Goods Acceptance Audit Pre-check, Pre Notification, Paperless Documents, Locator, Quantum View, Ship Void, Address Validation, Landed Cost | `v2` |

Affected older paths are deprecated and retain the inconsistent behavior.

### Removed label email fields

Remove these fields from `LabelDelivery_EMail`:

- `UndeliverableEMailAddress`
- `FromEMailAddress`
- `FromName`
- `Memo`
- `Subject`
- `SubjectCode`

`AttentionName` is now optional in `Master_SoldTo`.

### Track Alert payloads

Track Alert v2 and Track Alert with Photo v2 omit `destination`.
Both premium APIs are available globally and provide `gmtOffset` in
`(-/+)HH.MM` format to show how the local time was calculated.

### Locally maintained TLS trust stores

If the integration uses a locally maintained certificate trust store to connect
to `onlinetools.ups.com`, follow the
[certificate migration guide](https://developer.ups.com/assets/resources/pdf/DigiCert-Certificate-Migration-Guide.pdf)
to update that store.

### Changed request requirements and eligibility

- Shipping requires tax ID information for Mexico shipments, as it does for
  Indonesia and Vietnam shipments.
- Rating updated valid-code descriptions and required request parameters for
  `ImportControl` and `ReturnService`; check the current contract before sending
  requests for either service.
- Shipping updated the countries and territories eligible for Paperless Invoice;
  check Appendix 2 for the current list before using it.
- Shipping and Rating updated Delivery Confirmation origin–destination pairs;
  check the current pairs before quoting or requesting the service.

The shipping and international references link the corresponding contracts
and appendices.

## Credentials and platform integration

### OAuth registration and specifications

In the application create/edit flow, enter multiple authorization-code redirect
URLs as a comma-separated list with no spaces. A localhost redirect must use
`http://` and include a port.

```text
http://localhost:3000/callback,http://localhost:8080/callback
```

The redirect echoes `scope` and `state` when supplied.
Use the YAML for the application's grant type: authorization code and client
credentials have separate files.

### Portal access and webhook credentials

Opening an application in the Developer Portal prompts for MFA reauthentication
before its API credentials can be viewed.
Configure and manage webhook credentials centrally in the Developer Portal.

### API enrollment and agent tools

Request Commerce Guard and Global Checkout through the Developer Portal's
add/edit application flow. Delivery Intercept is also available there for a flat fee.
The MCP server exposes Track and Address Validation as tools an agent can call.

## Shipping, rating, and tracking quick reference

### Shipping and Rating versions

Shipping has a `v2409` version. Rating supports subversion `2409` and returns
`Zone` in responses for versions `2409` and later.

### Intercept eligibility and reference tracking

Both Tracking and Delivery Intercept expose an eligibility endpoint. Check it
before submitting a request to determine which intercept types are available.
Track by Reference Number accepts `destCountry`, `destZip`, and `shipperNum`
as filters.

### Fees, Premier transit times, and Roadie

- Shipping and Rating use surcharge code `573` for the International Process Fee.
  Rating warning `112259` indicates that the fee was added to the shipment.
- Set `premierIndicator` in a Time in Transit request for Premier transit-time
  calculations when the shipment contains a Premier package.
- Include `AddressLine` in Rating requests for Roadie.
- For RoadieXD, Shipping adds service type and subtype codes, Rating adds service
  codes, and both add accessorial and surcharge codes.

### Error codes and account rate fields

Shipping adds `120466`; Label Recovery adds `9801061`, `9801062`, `9801064`,
`9801065`, and `9801067`. Dangerous Goods adds `9190048`, and Pre Notification
adds `9290059`.
Open Account adds `RateTypeCode` and `RateConstructCode`.

## Customs and delivery assurance

Use the Customs Detail API to look up current shipment compliance requirements
before entering customs data.
The Global Checkout GraphQL API provides a guaranteed quote for international
fees, including duties and taxes, at checkout.

Interactive Description of Goods checks shipment descriptions and can ask for
more detail. Commodity Compliance Guidance checks whether a commodity is
prohibited in the destination country or needs additional customs documents.

Use DeliveryDefense Address Confidence to score a delivery address before
creating a label.
Use the Protected Delivery Token API to tokenize a shipper-generated PIN;
the recipient must verify the PIN before the package is released.

For Windsor Lane shipment conditions, the commercial invoice requirement,
warning, and the feed's field spellings, see the international reference.

## Pickup and consolidated shipments

### Pickup workflows

The Smart Pickup API lets an integration trigger pickups directly. Its embeddable
widget lets customers schedule pickups on your site and handles authentication
and scheduling requests.
Clinics and laboratories can use the Lab Logistics Pickup Points API to schedule
daily or date-specific Smart Pickups.

Use the Pickup Notification Preferences API to manage notification settings at
the account level.
`PickupCreationRequest` adds `Notification`, and the API introduces
`PickupCreationRequest_Notification`. `StateProvince` is now optional.

### TradeDirect, World Ease, and Worldwide Economy

The Shipping API supports TradeDirect, which also has a dedicated API for direct
international shipments from manufacturers to consumers.

World Ease is contractual and consolidates shipments for one import country or
a group of EU destinations. Create its master and child shipments with the
Shipping API before using World Ease Shipment Management. The Shipping API
supports Canada-origin World Ease package shipments.

Consolidated Worldwide Economy shipments are linked to their master carton by
`MasterCartonID`, which lets integrations track the carton and its shipments.

## Specification lookup

The platform reference links the product-specific YAML files and the specification
index, including the products with paired `.yaml` and `-Ready.yaml` files.
