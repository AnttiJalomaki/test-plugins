---
name: ups-shipping-knowledge-patch
description: UPS Shipping
version: null
license: MIT
metadata:
  author: Nevaberry
---


# UPS Shipping Knowledge Patch

Load this skill when updating UPS shipping integrations, checking request or
response compatibility, or working with the related pickup, delivery, customs,
Developer Portal, and API specification guidance below.

## Reference index

| Reference | Topics |
| --- | --- |
| [Client Migrations and Compatibility](references/client-migrations-and-compatibility.md) | Array responses, certificate trust stores, OAuth callbacks and grant specifications, paired YAML files |
| [International and Supply Chain APIs](references/international-and-supply-chain.md) | Customs Detail, Export Assure, Windsor Lane, tax IDs, Paperless Invoice, TradeDirect, Global Checkout |
| [Pickup and Delivery](references/pickup-and-delivery.md) | Smart Pickup, pickup fields and preferences, Track Alert, tracking filters, intercept eligibility, Protected Delivery Token, address confidence |
| [Portal, Webhooks, and Agent Integrations](references/portal-webhooks-and-agents.md) | Credential access, webhook management, application API enrollment, MCP tools |
| [Shipping, Rating, and Shipment Linkage](references/shipping-rating-and-linkage.md) | Label fields, API versions, fees, Roadie, eligibility, errors, World Ease, Worldwide Economy, Open Account, Premier transit times |

## Breaking changes and deprecations

### Consistent array responses

Use `v2403` for Shipping, Rating, Pickup, and Dangerous Goods Chemical Reference
Data to consistently receive arrays for fields documented as arrays.
Use `v2` for Dangerous Goods Acceptance Audit Pre-check, Pre Notification,
Paperless Documents, Locator, Quantum View, Ship Void, Address Validation,
and Landed Cost for the corresponding behavior.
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

### Certificate trust stores

If the integration uses a locally maintained certificate trust store to connect
to `onlinetools.ups.com`, follow the
[certificate migration guide](https://developer.ups.com/assets/resources/pdf/DigiCert-Certificate-Migration-Guide.pdf)
to update that store.

## Request requirements and eligibility

### International shipment checks

- Shipping requires tax ID information for Mexico shipments, as it does for
  Indonesia and Vietnam shipments.
- Shipping updated the countries and territories eligible for Paperless Invoice.
  Check [Appendix 2](https://developer.ups.com/api/reference/shipping/appendix2?loc=en_US)
  for the current list before using it.
- Look up current shipment compliance requirements with the Customs Detail API
  before entering customs data.

### Rating and delivery services

- Rating updated valid-code descriptions and required request parameters for
  `ImportControl` and `ReturnService`. Check the current contract before sending
  requests for either service.
- Shipping and Rating updated their origin–destination pairs for Delivery
  Confirmation. Check the current pairs before quoting or requesting the service.
- Both Tracking and Delivery Intercept expose an eligibility endpoint. Check it
  before submitting a request to determine which intercept types are available.

### Pickup creation fields

`PickupCreationRequest` adds `Notification`, and the API introduces
`PickupCreationRequest_Notification`. `StateProvince` is now optional.

## OAuth and Developer Portal access

Choose the OAuth YAML for the application's grant type: authorization code and
client credentials have separate specification files.
Enter multiple authorization-code redirect URLs as a comma-separated list with
no spaces in the application create/edit flow.
A localhost redirect must use `http://` and include a port.
The redirect echoes `scope` and `state` when supplied.

```text
http://localhost:3000/callback,http://localhost:8080/callback
```

Opening an application in the Developer Portal prompts for MFA reauthentication
before its API credentials can be viewed.
Configure and manage webhook credentials centrally in the Developer Portal.
Request Commerce Guard and Global Checkout through the add/edit application
flow. Delivery Intercept is also available through that flow for a flat fee.

## Shipping and Rating quick reference

### Versions, fees, and account fields

- Shipping has a `v2409` version.
- Rating supports subversion `2409` and returns `Zone` in responses for versions
  `2409` and later.
- Shipping and Rating use surcharge code `573` for the International Process Fee.
  Rating warning `112259` indicates that the fee was added to the shipment.
- Open Account adds `RateTypeCode` and `RateConstructCode`.

### Roadie and RoadieXD

Include `AddressLine` in Rating requests for Roadie.
For RoadieXD, Shipping adds service type and subtype codes, Rating adds service
codes, and both add accessorial and surcharge codes.

### Premier time in transit

Set `premierIndicator` in a Time in Transit request for Premier transit-time
calculations when the shipment contains a Premier package.

### Shipment linkage

World Ease is contractual and consolidates shipments for one import country or
a group of EU destinations. Create its master and child shipments with the
Shipping API before using World Ease Shipment Management.
Shipping supports Canada-origin World Ease package shipments.

Consolidated Worldwide Economy shipments are linked to their master carton by
`MasterCartonID`, which lets integrations track the carton and its shipments.

### Added error codes

| API | Added codes |
| --- | --- |
| Shipping | `120466` |
| Label Recovery | `9801061`, `9801062`, `9801064`, `9801065`, `9801067` |
| Dangerous Goods | `9190048` |
| Pre Notification | `9290059` |

## Pickup, tracking, and delivery tools

- The Smart Pickup API lets an integration trigger pickups directly. Its
  embeddable widget lets customers schedule pickups on your site and handles
  authentication and scheduling requests.
- Clinics and laboratories can use the Lab Logistics Pickup Points API to
  schedule daily or date-specific Smart Pickups.
- Use Pickup Notification Preferences to manage notification settings at the
  account level.
- Track by Reference Number accepts `destCountry`, `destZip`, and `shipperNum`
  as filters.
- Use the Protected Delivery Token API to tokenize a shipper-generated PIN.
  The recipient must verify the PIN before the package is released.
- Use DeliveryDefense Address Confidence to score a delivery address before
  creating a label.
- The MCP server exposes Track and Address Validation as tools an agent can call.

## Customs and international products

- Interactive Description of Goods checks shipment descriptions and can ask for
  more detail. Commodity Compliance Guidance checks whether a commodity is
  prohibited in the destination country or needs additional customs documents.
- Shipping supports TradeDirect. Its dedicated API supports direct international
  shipments from manufacturers to consumers.
- Use the Global Checkout GraphQL API for a guaranteed quote for international
  fees, including duties and taxes, at checkout.
- For Windsor Lane geography, the `BT` postal-code condition, commercial invoice
  requirement, warning, and field names, see
  [International and Supply Chain APIs](references/international-and-supply-chain.md#windsor-lane).

## API specification lookup

Customs Detail V2, World Ease Shipment Management, enhanced Track Alert,
Export Assure, and Interactive Description Guidance each have their own YAML
file; the topic references link them.
The specification index also lists paired `.yaml` and `-Ready.yaml` files for
the products enumerated in
[Client Migrations and Compatibility](references/client-migrations-and-compatibility.md#paired-yaml-files).
