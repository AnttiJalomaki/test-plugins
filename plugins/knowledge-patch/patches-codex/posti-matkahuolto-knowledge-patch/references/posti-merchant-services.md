# Posti merchant services

## Legacy OAuth certificate change

The TLS certificate replacement covers `oauth.posti.com` and `oauth.posti.fi`. Deployments using those hosts should review their TLS configuration. `oauth2.posti.com` is unaffected. [TLS certificate change notice](https://api.posti.fi/ssl-tls-certificate-change.html)

## Versioned gateway and token request

API version 2026-04.0 uses the production base URL `https://gateway.posti.fi/2026-04` and is supported through 2029-04-30. POST the gateway credentials as form fields to `https://gateway-auth.posti.fi/api/v1/token` and send the returned access token as `Authorization: Bearer <access_token>` on gateway requests.

```sh
curl 'https://gateway-auth.posti.fi/api/v1/token' \
  --data 'grant_type=client_credentials' \
  --data-urlencode "client_id=$POSTI_CLIENT_ID" \
  --data-urlencode "client_secret=$POSTI_CLIENT_SECRET"
```

## Service-account token endpoints

A service account requires a carrier contract. Its token endpoint takes the account username and password via HTTP Basic, plus `grant_type=client_credentials`. Use `https://oauth2.posti.com/oauth/token` in production and `https://oauth2.barium.posti.com/oauth/token` for both QA and UAT. [Request a service account](https://www.posti.fi/yritysasiakaspalvelu)

```sh
curl 'https://oauth2.posti.com/oauth/token' \
  --header 'Accept: application/json' \
  --user "$POSTI_SERVICE_ACCOUNT:$POSTI_SERVICE_PASSWORD" \
  --data 'grant_type=client_credentials'
```

## Service-account token lifetime and lockout

A service-account token can cover multiple services authorized for the account. Its default lifetime is one hour. The token endpoint returns HTTP `401` with `Bad credentials` for incorrect credentials or an account lockout. Five invalid login attempts trigger a one-hour lockout.

## Gateway error responses

Gateway errors use `errorCode`, `message`, and `details`, which can be `null`. HTTP `401` codes are `UNAUTHORIZED` for a missing token, `EXPIRED` for an expired token, and `INVALID_TOKEN` for an invalid token. HTTP `403` uses `FORBIDDEN`. The same envelope is declared for `400` validation errors and `500` server errors. Other declared codes are `JSON_DECODE_ERROR`, `VALIDATION_ERROR`, `CLIENT_ERROR`, `MISSING_HEADER`, `INTERNAL_SERVER_ERROR`, and `UNKNOWN`.

## Pickup-point search modes and headers

POST JSON to `/pickuppoints` with `searchCriteria` and an optional top-level integer `limit`. The pickup-point POST and GET routes accept optional `X-Posti-LogisticsId` and `Accept-Language` headers. The allowed languages are `fi` (default), `sv`, `da`, `en`, `et`, `lv`, and `lt`.

- For address search, put `street`, `postcode`, `city`, and `countryCode` in `searchCriteria.location`. The postal-code-only example supplies `postcode` and `countryCode`.
- For free text, set `searchCriteria.searchText`. For a bounding box, set `searchCriteria.rectangle` with numeric `swLatitude`, `swLongitude`, `neLatitude`, and `neLongitude`.
- For the documented radius search, put `coordinates` and `radius` inside `searchCriteria.location` as shown below. The schema also declares both fields directly under `searchCriteria`.

```json
{
  "searchCriteria": {
    "location": {
      "coordinates": {"latitude": 60.168954, "longitude": 24.934123},
      "radius": {"unit": "m", "value": 450}
    }
  },
  "limit": 15
}
```

## Pickup-point checkout filters

Set `searchCriteria.parcelLocker` to `true` for lockers. To exclude outdoor lockers, add `"serviceFilters": {"outdoorLocker": false}` inside `searchCriteria`. The same `serviceFilters` object accepts the boolean fields `wheelchairAccessibility`, `openOnWeekends`, `ADRLimitedQuantities`, `saturdayDelivery`, and `lockerReservable`, plus `product` as an object with a string `code`.

## Pickup-point lookup and pagination

Use `GET /pickuppoints/{id}` for the full ID or `GET /pickuppoints/{countryCode}/{pupCode}` for a country and pickup-point code. The country listing `GET /pickuppoints/{countryCode}` takes a two- or three-letter country code such as `FI`, optionally followed by an ID prefix starting with a digit, as in `FI12345`. Pass the returned `pagingContinuationToken` as a query parameter of the same name to fetch the next page.

## Pickup-point response fields

Search, listing, and single-point lookup all return a `pickupPoints` array. An item has `id`, `publicName`, `careOf`, `parcelLocker`, `capabilities`, `location`, and `availability`. It may also have `pupCode`, `externalId`, `routingServiceCode`, and `distanceInMeters`. The `location` object includes the street address, municipality, country code, and coordinates, with optional `specificLocation` and `routingPostcode`.

Use `availability.openingHours` and `availability.exceptions` to display hours, or `availability.humanReadableOpeningHours` when supplied. Each regular hours entry contains `dayOfWeek`, `open24h`, and `closed`, with nullable `opens` and `closes`.

## Delivery estimates in pickup-point search

Add `extensions.estimate` at the top level of the search body to get a delivery estimate for each point. It requires `time`, `origin` with `postcode` and `countryCode`, and `product` with a string `code`. The origin can also carry `pickuppointId` or `gln`, and the product accepts `additionalServicesCodes`. Read the result from `pickupPoints[].extensions.estimate.time`.

```json
{
  "searchCriteria": {"location": {"postcode": "00100", "countryCode": "FI"}},
  "extensions": {
    "estimate": {
      "time": "2026-12-02T09:00:00Z",
      "origin": {"postcode": "01530", "countryCode": "FI"},
      "product": {"code": "2103"}
    }
  }
}
```

## Average locker occupancy

Add `"extensions": {"averageLockerOccupancyRate": true}` at the top level of the pickup-point search. Each point can return `extensions.averageLockerOccupancyRate` with nullable string fields `averageRate` and `description`.

## Standalone delivery estimates

POST JSON to `/estimate` with an `estimate` object containing a date-time `time`, `origin`, `destination`, and `product`. Both locations require `countryCode` and accept `postcode`, `pupCode`, and `gln`. The product requires a string `code` and can include a string array `additionalServicesCodes`. Read the nullable date-time from `estimates[].time`.

```json
{
  "estimate": {
    "time": "2026-12-02T09:00:00Z",
    "origin": {"countryCode": "FI", "postcode": "01530"},
    "destination": {"countryCode": "FI", "pupCode": "001003200"},
    "product": {"code": "2103"}
  }
}
```

For shipment-specific estimates, `estimate` also accepts `logisticsPhase` with string `event` and `reason`, plus string fields `shipmentSeq`, `senderAgreement`, `payerAgreement`, `shipmentType`, and `partyName`.

## Labelless sending codes

POST `/labelless` with `searchCriteria.trackingNumber` to request a sending code. The optional `validation.noEdiCheck` is a nullable boolean with a declared default of `false`. Look up an existing code with `GET /labelless/{trackingNumber}` or look up a shipment by code with `GET /labelless/shipment/{sendingCode}`. All three endpoints return `shipments` entries with `trackingNumber` and `sendingCode`.

```json
{"searchCriteria": {"trackingNumber": "YOUR_TRACKING_NUMBER"}}
```
