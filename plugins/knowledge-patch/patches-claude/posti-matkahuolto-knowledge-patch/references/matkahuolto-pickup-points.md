# Matkahuolto Pickup Points and Interface Access

## Merchant agreement and API credentials

A valid parcel-services agreement is required to integrate. Merchants with an agreement request free API credentials for testing and production through the online form, which is also the route for requesting a customer ID. [Sign a contract](https://www.matkahuolto.fi/corporate-customers/parcel-services/sign-a-contract) · [Request API credentials or a customer ID](https://www.matkahuolto.fi/corporate-customers/parcel-services/order-api-credentials)

Merchants with an agreement and customer ID can contact technical support for questions about the user interface or XML interface. [verkkokauppapalvelut@matkahuolto.fi](mailto:verkkokauppapalvelut@matkahuolto.fi)

## Pickup-point search

Query the pickup-point API live or download its data periodically, for example daily, into the store database for customer-facing selection. [Pickup-point search specification v1.6](https://assets.ctfassets.net/lt6mvg8ztynj/2qtG4RKFf48a1PQm11UjQv/14dde546ca799c29470049cec17f9910/MHSearchOffices_EngV1.6.pdf)

## Pickup-point search request

POST an `MHSearchOfficesRequest` XML body to `https://extservices.matkahuolto.fi/noutopistehaku/public/v2/searchoffices` with `Content-Type: application/xml` or `text/xml`. The customer number in `Login` must be enabled for the service. The legacy Map24MH endpoint at `https://extservices.matkahuolto.fi/noutopistehaku/public/searchoffices` returns a URL-encoded response.

An address search requires `PostalCode` or `City` and accepts `StreetAddress`. `Country` takes a two-letter code and defaults to `FI`. The defaults are `ResponseType=XML`, `MaxResults=5`, and `Coordinates=N`. Set `Coordinates` to `Y` for latitude and longitude.

```xml
<MHSearchOfficesRequest>
  <Login>1234567</Login>
  <Version>1.0</Version>
  <PostalCode>04300</PostalCode>
  <OfficeType>LQ</OfficeType>
  <Coordinates>Y</Coordinates>
</MHSearchOfficesRequest>
```

For a known point, use `<Id>8002</Id>` in the same envelope. The documented ID-only request omits the address fields and returns a single office, for example to fetch its name and address for a label.

## Pickup-point filters and returned types

`OfficeType` accepts `T` for all points, `M` for terminals and parcel points, `R` for R-Kiosks, and `P` for safe-delivery offices under a separate agreement. Use `A` for lockers only, `N` to exclude all lockers, `U` to exclude outdoor lockers, `LQ` for points that accept limited-quantity dangerous goods, `MHA` for terminals only, and `MHM` for the carrier's parcel points only. An unrecognized value returns all types.

In the reply's `Type`, `MHA` and `MHT` identify terminals, `MHM` and `MHN` identify parcel points, `MHE` identifies a parcel locker, and `MHX` identifies a pickup point abroad.

## Pickup-point reply fields and CSV layout

`MHSearchOfficesReply` has one `Office` per match. `SeqNumber=1` is the nearest, `Distance` is in kilometres, and `Id` is the office identifier used for shipment routing. `ShopId` is the pickup point's internal code and `MhOffice` is the handling office. The examples use decimal commas in distance and coordinate values, such as `2,5` and `60,388721`.

With `ResponseType=CSV`, the samples use semicolon-delimited rows with empty columns preserved. Their field order is `SeqNumber;Id;Type;Name;StreetAddress;PostalCode;City;MhOffice;ShopId;Distance;Latitude;Longitude;Country`.

## Pickup-point errors

XML errors use `MHSearchOfficesReply/ErrorNbr` and `ErrorMsg`. The CSV error form is `ERROR;1001;Ei käyttöoikeutta`. Codes are `1001` login failed, `1002` postal code or city required, `1003` address missing from lookup, `1004` no offices found, and `1005` unexpected error.
