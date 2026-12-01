# Access and operations

## eCommerce Americas

### Version 4 scope

Use this API for domestic and international packages originating in the United States or Canada. It covers product selection, duty and tax calculation, shipping and return labels, manifesting, and tracking.

### Sandbox and production setup

Use `https://api-sandbox.dhlecs.com` for tests and `https://api.dhlecs.com` for production. Sandbox labels and manifests are sandbox-only, and production setup must account for potentially different Sold-To and Pick-up account numbers, accessible pickups and distribution centers, API products, and permitted content-category codes.

### Stable identifiers and product names

Select products by product ID and key error and tracking logic on error codes and event IDs. Display names and descriptions can change, as with the March 2026 removal of SmartMail (SM) from domestic and return product names.

### In-version compatibility

Clients must tolerate new and reordered response properties within v4. New optional request properties or query parameters, HTTP methods, and resources are also treated as backwards-compatible additions.

### Error-code lookup

Error responses include a documentation URL formed by appending the full error code to `https://api.dhlecs.com/docs/errors/`, for example `https://api.dhlecs.com/docs/errors/400.0204003`.

### Concurrent request limits and weekly quotas

Spike arrest limits concurrent requests to a single resource, while a client-specific weekly quota limits request volume for a resource or group of resources. Both conditions return HTTP 429 with distinct detailed error codes, so inspect the body to distinguish the exhausted limit.

### Network allowlists and TLS

Use the inbound and outbound IP address lists effective August 18, 2026 for the appropriate sandbox or production environment. Consult the supported TLS cipher list in References when configuring clients.

### Domestic and international schemas

Product Finder and Label publish separate domestic and international request and response schemas. Use the schema for the applicable shipment type when building requests and parsing responses.

## Unified Location Finder

### Production access and daily quota

Send GET requests to `https://api.dhl.com/location-finder/v1` with the approved app's Consumer Key in `DHL-API-Key`. Initial access allows 500 calls per day and exhaustion returns HTTP 429. Use **My Apps → Request Upgrade** on the app's API listing to ask for a higher limit.

## MyDHL Express

### Access and test quota

Obtain API credentials for an active Express customer account and send HTTP Basic authentication preemptively. Use `https://express.api.dhl.com/mydhlapi/test` for testing, where each set of credentials gets 500 service invocations per day, and `https://express.api.dhl.com/mydhlapi` for production.

### Request validation

MyDHL checks the request schema before applying business rules and returns validation errors in the service result message.

### Product, Rating, and Landed Cost data use

The API terms prohibit storing or modifying Product or Rating data and require prior written consent for third-party disclosure or competitive analysis and derivation. Landed Cost is offered to business customers, and its terms prohibit repackaging or reselling the service or its data and building a database from its results.

## Parcel Germany Shipping v2

### Shipment scope and production access

Use Parcel Germany Shipping for domestic shipments from Germany and exports from Germany. Production requires a business shipping contract, an active Business Customer Portal account, and explicit approval for the app in Production (Europe). Customer (Integration) Testing needs no further approval and is open to testers without a business account.

### Environment URLs and key activation

Use `https://api-sandbox.dhl.com/parcel/de/shipping/v2/` for sandbox and `https://api-eu.dhl.com/parcel/de/shipping/v2/` for production. A key can serve both if both environments are enabled on the same app. During the platform migration, the portal advises that newly issued keys may only become usable at 00:00 CEST.

### OAuth2 and legacy Basic authentication

The app is automatically assigned the Authentication API. Exchange the app key and secret and the Business Customer Portal username and password for an access token, then send it as `Authorization: Bearer <token>`. Basic authentication remains available in v2 with the portal credentials and an additional `dhl-api-key` header. Future major versions will drop Basic authentication.

```sh
curl 'https://api-sandbox.dhl.com/parcel/de/account/auth/ropc/v1/token' \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'username=user-valid' \
  --data-urlencode 'password=SandboxPasswort2023!' \
  --data-urlencode "client_id=${PARCEL_API_KEY}" \
  --data-urlencode "client_secret=${PARCEL_API_SECRET}"
```

### Connectivity and SOAP migration

`GET /` on the shipping base URL returns the version without an access token. A successful response there leaves the credentials for protected operations untested. Migrate integrations to REST v2. The published sunset dates were May 31, 2024 for GKV SOAP 1.x, May 31, 2025 for SOAP 2.x, May 31, 2026 for SOAP 3.x, and September 30, 2024 for the REST v1 pilot.

### System users and billing permissions

Use a system user for production automation. System users are API-only and their passwords last 365 days. Personal-user passwords last 90 days. The user's Business Customer Portal group profile determines which billing numbers the API accepts, and marketplace integrations configure these settings per merchant.

### Error and warning responses

From 2.1.10, `status` carries the same value as `statusCode`. Some technical error bodies can differ from the documented schema, and errors or warnings may echo request values.

### Schema updates for generated clients

For 2.1.13, refresh generated clients for the corrected `GET /labels` response type and `GET /manifests` response shape, the corrected `shippingConditions` enum, and the new `product` enum. `officeOfOrigin` is deprecated.
