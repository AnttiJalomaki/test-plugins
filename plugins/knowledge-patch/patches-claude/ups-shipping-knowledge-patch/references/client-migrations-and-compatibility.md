# Client Migrations and Compatibility

## Consistent array responses

Use the following versions to consistently receive arrays for fields documented
as arrays. Affected older paths are deprecated and retain the inconsistent
behavior.

| Version | APIs |
| --- | --- |
| `v2403` | Shipping, Rating, Pickup, Dangerous Goods Chemical Reference Data |
| `v2` | Dangerous Goods Acceptance Audit Pre-check, Pre Notification, Paperless Documents, Locator, Quantum View, Ship Void, Address Validation, Landed Cost |

## TLS migration for local trust stores

If the integration uses a locally maintained certificate trust store to connect
to `onlinetools.ups.com`, follow the
[certificate migration guide](https://developer.ups.com/assets/resources/pdf/DigiCert-Certificate-Migration-Guide.pdf)
to update that store.

## OAuth callback registration

In the application create/edit flow, enter multiple authorization-code redirect
URLs as a comma-separated list with no spaces. A localhost redirect must use
`http://` and include a port. The redirect echoes `scope` and `state` when supplied.

```text
http://localhost:3000/callback,http://localhost:8080/callback
```

## OAuth specifications by grant type

Use the YAML for the application's grant type. Authorization code and client
credentials have separate files:

- [OAuthAuthCode.yaml](https://github.com/UPS-API/api-documentation/blob/main/OAuthAuthCode.yaml)
- [OAuthClientCredentials.yaml](https://github.com/UPS-API/api-documentation/blob/main/OAuthClientCredentials.yaml)

## Paired YAML files

The [specification index](https://github.com/UPS-API/api-documentation) lists both
`.yaml` and `-Ready.yaml` files for each of these names:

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
