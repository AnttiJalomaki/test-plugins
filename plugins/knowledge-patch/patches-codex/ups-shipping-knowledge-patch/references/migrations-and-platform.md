# Migrations and platform integration

## Consistent arrays and deprecated paths

Use the following versions to consistently receive arrays for fields documented
as arrays:

| APIs | Version |
| --- | --- |
| Shipping, Rating, Pickup, Dangerous Goods Chemical Reference Data | `v2403` |
| Dangerous Goods Acceptance Audit Pre-check, Pre Notification, Paperless Documents, Locator, Quantum View, Ship Void, Address Validation, Landed Cost | `v2` |

Affected older paths are deprecated and retain the inconsistent behavior.

## TLS migration for local trust stores

If an integration uses a locally maintained certificate trust store to connect to
`onlinetools.ups.com`, follow the
[certificate migration guide](https://developer.ups.com/assets/resources/pdf/DigiCert-Certificate-Migration-Guide.pdf)
to update that store.

## OAuth callback registration

Enter multiple authorization-code redirect URLs as a comma-separated list with
no spaces in the application create/edit flow. A localhost redirect must use
`http://` and include a port. The redirect echoes `scope` and `state` when supplied.

```text
http://localhost:3000/callback,http://localhost:8080/callback
```

## OAuth specifications by grant type

Use the YAML for the application's grant type. Authorization code and client
credentials have separate files:

- [OAuthAuthCode.yaml](https://github.com/UPS-API/api-documentation/blob/main/OAuthAuthCode.yaml)
- [OAuthClientCredentials.yaml](https://github.com/UPS-API/api-documentation/blob/main/OAuthClientCredentials.yaml)

## Developer Portal credential access

Opening an application in the Developer Portal prompts for MFA reauthentication
before you can view its API credentials.

## Webhook credential management

Configure and manage webhook credentials centrally in the Developer Portal.
See [Manage Webhook Credentials](https://developer.ups.com/update-webhook).

## Application API enrollment

Request Commerce Guard and Global Checkout directly through the Developer
Portal's add/edit application flow. Delivery Intercept is also available through
that flow for a flat fee.

## Tracking and Address Validation through MCP

The MCP server exposes Track and Address Validation as tools an agent can call.
See the [MCP server guide](https://developer.ups.com/api/reference/mcp/guide).

## Product-specific YAML references

Each of these products has its own YAML file:

| Product | Specification |
| --- | --- |
| Customs Detail V2 | [CustomsDetailV2.yaml](https://github.com/UPS-API/api-documentation/blob/main/CustomsDetailV2.yaml) |
| World Ease Shipment Management | [WorldEaseShipmentManagement.yaml](https://github.com/UPS-API/api-documentation/blob/main/WorldEaseShipmentManagement.yaml) |
| Enhanced Track Alert | [UPSTrackAlertEnhanced.yaml](https://github.com/UPS-API/api-documentation/blob/main/UPSTrackAlertEnhanced.yaml) |
| Export Assure | [UPSExportAssure.yaml](https://github.com/UPS-API/api-documentation/blob/main/UPSExportAssure.yaml) |
| Interactive Description Guidance | [InteractiveDescriptionGuidance.yaml](https://github.com/UPS-API/api-documentation/blob/main/InteractiveDescriptionGuidance.yaml) |

## Paired YAML files with the `-Ready` suffix

The [specification index](https://github.com/UPS-API/api-documentation) lists both
`.yaml` and `-Ready.yaml` files for:

- `AddressValidation`
- `DangerousGoods`
- `DeliveryDefense`
- `LandedCost`
- `OAuthAuthCode`
- `OAuthClientCredentials`
- `Paperless`
- `PreNotification`
- `QuantumView`
- `Tracking`
- `UPSTrackAlert`
- `UPSTrackAlertEnhanced`
