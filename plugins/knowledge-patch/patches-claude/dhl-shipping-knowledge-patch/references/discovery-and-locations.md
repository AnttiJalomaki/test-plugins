# Discovery and locations

## eCommerce Americas

### Removed distribution centers

Remove `USISP1` (Edgewood, NY) and `USMEM1` (Memphis, TN) from selectable distribution centers. Both codes were removed from the valid list in May 2024.

## Unified Location Finder

### Search modes and bounds

Use `/find-by-address` with `countryCode` and at least three characters across `addressLocality`, `postalCode`, and `streetAddress` combined, or use `/find-by-geo` with `latitude` and `longitude`. Both order results by distance. The default `radius` is 5,000 meters and the maximum is 1,000,000 meters. Use `limit` to cap the result count.

### Country filters and coverage

Passing the optional `countryCode` to `/find-by-geo` confines results to that country. A valid country code outside coverage can return HTTP 200 with no locations, whereas an invalid code returns HTTP 400.

Post & Parcel Germany and eCommerce cover AT, BE, BG, CY, CZ, DE, DK, EE, ES, FI, FR, GB, GR, HR, HU, IT, LT, LU, LV, NL, NO, PL, PT, RO, SE, SI, and SK. Express has its own coverage list, including `KV` for Kosovo, `XC` for Ceuta, and `XM` for Montenegro.

### Provider and location filters

Use `providerType=parcel` to select the Post & Parcel network for German checkout, and `hideClosedShops` to suppress closed shops. The `locationType` filter accepts `servicepoint`, `postoffice`, `postbank`, `locker`, `pobox` for last-mile PO boxes, and `postbox` for first-mile mail collection boxes. Postbank locations gained `letter-service` in 1.9.8.

### Service filters and meta-filters

Repeated `serviceType` parameters require a match for every requested filter. `parcel:pick-up-all` and `parcel:drop-off-all` each match any service in their respective parcel family. Read the actual offerings from response `serviceTypes`, which lists the underlying service codes.

```sh
curl --get 'https://api.dhl.com/location-finder/v1/find-by-geo' \
  --header "DHL-API-Key: ${LOCATION_FINDER_API_KEY}" \
  --data-urlencode 'latitude=50.7169763' \
  --data-urlencode 'longitude=7.1329916' \
  --data-urlencode 'providerType=parcel' \
  --data-urlencode 'serviceType=parcel:pick-up-all' \
  --data-urlencode 'serviceType=handicapped-access' \
  --data-urlencode 'radius=2500' \
  --data-urlencode 'limit=20'
```

### German checkout pickup queries

To retrieve the two exact direct-delivery service classes, query `parcel:pick-up` for shops, post offices, and Postbank locations, and `parcel:pick-up-registered` for Packstations in a separate call. Combine the results in checkout because each German location offers at most one of those two services.

### Regional locker service codes

`parcel:pick-up-registered` identifies German lockers serving registered recipients. For unregistered locker users elsewhere in Europe, the service codes are `parcel:pick-up-unregistered` and `parcel:drop-off-unregistered`. Version 1.9.3 reverted the automatic mapping of ordinary `parcel:pick-up` to `parcel:pick-up-unregistered`.

### Express drop-off and label-free services

Use `express:drop-off-account` for account holders without a label, `express:drop-off-easy` for customers without an account, and `express:drop-off-prelabeled` for account holders with an online-created label, including returns. Filter QR-code or other label-free drop-off by `express:drop-off-unlabeled` for Express and `parcel:drop-off-unlabeled` for Parcel.

### Swedish driving distance

Starting in 1.14.0, `countryCode=SE` searches on `/find-by-address` and `/find-by-geo` return `routingDistance` for driving distance alongside the straight-line `distance`.

### Locker and opening-hours response fields

For `locker` locations, `leanLocker` marks app-only operation and `dfLocker` identifies DeinFach. Locker results can include `availableCapacity`, and German lockers can report average capacity by day of the week where data is available. Location results can include `containedInPlace`. Allow for breaks in Italian and Greek `openingHours` and read temporary closures from `closurePeriods`.

### Keyword ID lookup

The `/find-by-keyword-id` endpoint accepts formatted postal codes such as Portugal's `4705-097` as of 1.9.4. Version 1.9.10 corrected handling of country-specific characters in place names such as `Budaörs`.

### Direct-address eligibility

Offer direct parcel delivery only where the response provides a designated `location.keywordId`, and supply the recipient's email for pickup notification. Read the location identifier from `location.ids[].locationId` and its paired `provider`, and use `location.keywordId` for the shipment address. The address formats below apply to Parcel shipments.

### Addressing German Packstations and branches

Use the location's postcode, city, and country from `place.address`. Put `Packstation` or `Postfiliale` in the street field and the `keywordId` in the house-number field. The recipient's PostNumber goes in the second name or additional-address field and is required for Packstation delivery and optional for Postfiliale delivery.

### Addressing lockers and service points elsewhere in Europe

For a locker, use `location.keyword` as the street and `location.keywordId` as the house number, for example `DHL Packstation` and `NL-110151`. For a staffed service point, use its physical street and house number from `place.address.streetAddress` and put the keyword and ID together in the additional-address field, for example `DHL Parcelshop NL-110603`. For both formats, use the country, postal code, and city from `place.address`.

### Location Search Europe migration

Location Search Europe has been decommissioned. In Unified Location Finder, map `zipCode` to `postalCode`, `city` to `addressLocality`, and `street` plus `houseNo` to the combined `streetAddress` under `place.address`. Country codes appear uppercase in the response.

- Map `keyWord` to `location.keyword`, `primaryKeyZipRegion` to `location.keywordId`, `shopType` to `location.type`, `shopName` to `name`, and `id` to `location.ids[].locationId`.
- Map `psfServicetypes`, `psfTimeinfos`, and `psfClosureperiods` to `serviceTypes`, `openingHours`, and `closurePeriods`, respectively.
- The migration map leaves `routingCode`, `primaryKeyDeliverySystem`, and `systemID` unmapped.

### Location Data storage and display restrictions

The Location Data terms restrict use to contexts involving other carriers' location data and require displaying every returned location available at the searched address without singling out locations in ways that conflict with the operator's business interests. The terms prohibit storing or modifying Location Data and require prior written consent for competitive analysis or derivation.

## MyDHL Express

### Exact address matching

Shipment and Rates can request exact matching of the shipper and receiver postal addresses. The Address operation checks pickup or delivery capability and supports a county or suburb name.

### Reference Data datasets

Use Reference Data for current codes, including units of measurement and supported languages for commercial invoices, shipment receipts, notification emails, and tracking. From 3.3.0, the `country` dataset includes the ISO currency code and the currency name.

### Express Service Point lookup

The MyDHL Service Point operation searches Express pickup and drop-off locations by postal address, service point ID, or geocode.
