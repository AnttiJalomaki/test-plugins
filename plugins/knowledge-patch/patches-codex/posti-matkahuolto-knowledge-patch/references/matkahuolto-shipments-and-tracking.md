# Matkahuolto shipments and tracking

## Shipment interface removals

Version 2.24 removed cash-on-delivery fields, shipment-root ADR codes, and special handover fields. Earlier removals include special handling `K03` in 2.15 and obsolete products `10`, `70`, and `72` in 2.22.

## Shipment submission and recipient contact data

Shipment data can be sent by API call or by file transfer, and EDI messages can use XML or CSV. Include sender and recipient details and collect at least one recipient contact for arrival notifications, either a mobile phone number or an email address.

## Shipment request and operations

Post a raw `MHShipmentRequest` body as `text/xml` to `https://extservices.matkahuolto.fi/mpaketti/mhshipmentxml` or the test URL `https://extservicestest.matkahuolto.fi/mpaketti/mhshipmentxml`. Put `UserId` (the account number without leading zeros), `Password`, and `Version` at the root before the `Shipment` elements. The v2.24 specification's examples use wire `Version` `2.0`.

Each `Shipment` uses `ShipmentType` `N` for normal (the documented default), `A` for activation-code shipments, or `R` for returns. `MessageType` is `N` to create, `C` to change, or `D` to delete. Leave `ShipmentNumber` blank on creation to have the service assign it. The required shipment fields also include `Weight` (kg), `Packages` (integer), `SenderId`, `ReceiverName1`, `ReceiverPostal`, `ReceiverCity`, and `ProductCode`. Use `DD.MM.YYYY` for `ShipmentDate` and a decimal point for `Weight` and shipment-level `Volume` (m³).

```xml
<MHShipmentRequest>
  <UserId>1234567</UserId>
  <Password>YOUR_PASSWORD</Password>
  <Version>2.0</Version>
  <Shipment>
    <ShipmentType>N</ShipmentType>
    <MessageType>N</MessageType>
    <Weight>1.25</Weight>
    <Packages>1</Packages>
    <SenderId>1234567</SenderId>
    <ReceiverName1>Example Customer</ReceiverName1>
    <ReceiverAddress>Hämeenkatu 1</ReceiverAddress>
    <ReceiverPostal>33100</ReceiverPostal>
    <ReceiverCity>Tampere</ReceiverCity>
    <ReceiverContactNumber>0501234567</ReceiverContactNumber>
    <PayerCode>S</PayerCode>
    <ProductCode>34</ProductCode>
  </Shipment>
</MHShipmentRequest>
```

## Shipment address and delivery routing

Use `SenderAddress2` and `ReceiverAddress2` for details such as floor and door number, and country codes in `SenderCountry` and `ReceiverCountry`. Put notification contacts in `ReceiverContactNumber` and `ReceiverEmail`. `ReceiverLanguage` accepts `FI`, `SV`, or `EN`. For pickup-point delivery, send the selected office's `Id` and `Name` as `DestinationPlaceCode` and `DestinationPlaceName`.

For post-box delivery, the request fields are `Terminal`, `RouteNumber`, `RouteName`, `DeliveryPointId`, `Transport`, `Location`, and `AddressSequence`. `DeliveryPinCode` carries a delivery PIN.

## Shipment, pickup, and delivery payers

`PayerCode` selects `S` (sender), `R` (receiver), or `O` (other). Always supply the corresponding payer account in `SenderId`, `ReceiverId`, or `PayerId`. `Pickup` and `Delivery` each take `Y` or `N` and default to `N`. Their separate `PickupPayer` and `DeliveryPayer` fields accept `S` or `R` and default to `S`. Use `PickupRemarks` and `DeliveryRemarks` for service-specific instructions.

## Shipment products and checkout visibility

Send the numeric code in `ProductCode`. Use these mappings for checkout and fulfillment.

- `34` Kotijakelu and `37` XXS-luukkujakelu use the checkout name “Matkahuolto kotiinkuljetus”. `57` Lavarahti uses “Matkahuollon kotiinkuljetus kotipihaan”.
- `80` Lähellä-paketti and `84` XXS use “Matkahuolto pakettipiste tai -automaatti”.
- `95` Ulkomaan Lähellä-paketti uses “Matkahuolto parcel point or parcel locker”. `97` Ulkomaan Kotijakelu uses “Matkahuolto home delivery”.
- Keep `30` Jakopaketti (daytime business delivery), `58` Rahti, `81` Asiakaspalautus (domestic return), `91` Ulkomaan Asiakaspalautus (international return), and `96` Ulkomaan Jakopaketti (international daytime business delivery) out of consumer checkout.

## Label format and shipment reply

`DocumentType` defaults to an A5 label. Send `10X15` for a 100 × 150 mm label or `NO` to suppress the label. With multiple `Shipment` elements in one version-`2.0` request, `MHShipmentReply` puts all labels into a single Base64-encoded `ShipmentPdf`. The reply examples spell the filename element `PdfName`.

Read `ShipmentNumber` and `SenderReference` from each reply `Shipment`. Activation-code shipments also return `ActivationCode` inside that element. The examples declare ISO-8859-1 for the reply XML.

## Special handling codes

Use a comma-separated `SpecialHandling` value such as `<SpecialHandling>K04,K06</SpecialHandling>`. The v2.24 table lists `K02` for a large shipment, `K04` for handle with care, `K06` for delivery without signature, `HL` for handover in person, `SP1` to postpone timeout return for seven days, and `SET` for a pre-delivery call. Use `VA` with `DangerousGoodsRow` or `LQ` for limited quantities in place of legacy ADR code `E01`. The revision history records `JPL` for post-box delivery and `SD` for same-day delivery.

## Package types and parcel identifiers

Set shipment-level `PackageType` to `FIN` (FIN pallet), `EUR` (EUR pallet), `HP` (half pallet), `RC` (roller cage), or `SP` (special pallet). A shipment has a maximum of five parcels. If you supply `ShipmentNumber` yourself, add a `ShipmentRow` containing the corresponding `PackageId` for each parcel.

```xml
<ShipmentRow>
  <PackageId>MA0183085940000000001</PackageId>
  <Weight>1.25</Weight>
  <Length>25</Length>
  <Width>20</Width>
  <Height>10</Height>
</ShipmentRow>
```

Parcel `Weight` is in kilograms and `Length`, `Width`, and `Height` are in centimetres. The v2.24 table labels parcel-level `Volume` with `kg`, leaving that field's intended unit unclear. The shipment-level unit is m³.

## Customs data

Set `CurrencyCode` for customs value and use `CustomsType` `COMMODITY`, `DOCUMENT`, `SAMPLE`, or `GIFT` at shipment level. `CustomsStatus` accepts `UNCLEARED`, `TRANSIT`, `CLEARANCE`, or `CLEARED`. The parties have `SenderBusinessCode`, `SenderCustomsCode`, `ReceiverBusinessCode`, and `ReceiverCustomsCode` fields.

For customs clearance, put up to five `GoodsRow` elements inside each parcel's `ShipmentRow`. `CustomsValue` and `NetWeight` use two decimal places, and `CountryOfOrigin` is a country code.

```xml
<ShipmentRow>
  <GoodsRow>
    <GoodsDescription>Goods 1</GoodsDescription>
    <Quantity>5</Quantity>
    <CustomsValue>185.00</CustomsValue>
    <NetWeight>2.65</NetWeight>
    <CountryOfOrigin>CN</CountryOfOrigin>
    <CommodityCode>1122334455</CommodityCode>
  </GoodsRow>
</ShipmentRow>
```

## Dangerous-goods declarations per parcel

For each affected parcel, place up to three `DangerousGoodsRow` elements directly in its `ShipmentRow`. Supply `UNCode` without the `UN` prefix. The row fields include `AdrDescription`, `AdrTechnicalName`, `AdrClass`, `AdrType`, `AdrPackageGroup`, and subsidiary risks `AdrAdditionalClass1` and `AdrAdditionalClass2`. `AdrWeight` is in kilograms and `AdrVolume` is in litres, both with two decimal places.

## Shipment errors and deletion confirmation

Read `ErrorNbr` and `ErrorMsg` at reply level and inside any `Shipment` element, where `ShipmentNumber` and `SenderReference` identify the affected entry. For a delete (`MessageType=D`), the error-shaped reply with `ErrorNbr=0` confirms success.

- `1001` login failed, `1002` wrong user ID, `1003` missing required information, `1004` other request error, `1005` system error.
- `1006` excessive weight, `1007` or `1016` excessive parcel count, `1008` invalid shipment number, `1009` invalid parcel number, `1010` invalid shipment type, `1011` invalid message type, `1012` invalid product, `1013` invalid destination, `1014` excessive volume, `1018` invalid decimal separator.
- `1019` product unavailable to cash payer, `1021` additional service unavailable for product, `1022` customs clearance already defined, `1023` invalid dangerous-goods UN code, `1024` too many dangerous-goods rows on one parcel. The error list also includes legacy cash-on-delivery codes `1015` (amount exceeds limit), `1017` (product disallows COD), and `1020` (pickup point disallows COD).

## XML shipment requests and address labels

Send the XML request by HTTPS POST. A successful response is XML containing the PDF address label, which the sender prints and attaches to the consignment. [Shipment XML specification v2.24](https://assets.ctfassets.net/lt6mvg8ztynj/2OaL3fp2yKgDiO7c1PVldB/b81f579f6631aedefea1189d9c368ffe/MHShipmentXML_EngV2.24.pdf) · [Example XML response](https://assets.ctfassets.net/lt6mvg8ztynj/4HQB6wQfTrw5sn5k3xLeeb/fe254287798dbef3f45b3e6c72f1c8f4/malli_vastaus.xml) · [A5 sample label](https://assets.ctfassets.net/lt6mvg8ztynj/6UDDcOyFkMmbVHiz1R92kC/24b1e73e4637fb26df2a58edf6263709/testLabelA5.pdf) · [A6 sample label](https://assets.ctfassets.net/lt6mvg8ztynj/42D881XXl4H1AzvLtr663o/e9b0eb80a107c73d8b45baa6c35a9923/testLabelA6.pdf)

## Storefront tracking

A merchant can display carrier-provided tracking information on its own storefront. [Tracking specification v1.3](https://assets.ctfassets.net/lt6mvg8ztynj/4q2klO2hq6XX3QvBDhmsAb/d919607de1c886788be4dc7c52d811b3/MHTracking_EngV1.3.pdf)

## Tracking query parameters and formats

Use HTTP Basic authentication with tracking credentials to GET `https://extservices.matkahuolto.fi/mpaketti/public/tracking` or `https://extservicestest.matkahuolto.fi/mpaketti/public/tracking` for your own shipments. Send up to ten comma-separated shipment or parcel identifiers in `ids`, or supply at least one of the time bounds `from` and `to` in date-time form such as `2018-01-11T11:47:30`. A request without any of these selectors fails with HTTP 400. XML is the default response. Send `Accept: application/json` for JSON.

```sh
curl --user 'USER:PASSWORD' --header 'Accept: application/json'   'https://extservices.matkahuolto.fi/mpaketti/public/tracking?ids=MH302164795FI,MH302164795F3'
```

## Tracking event fields

XML puts `Event` elements inside `MHTrackingEvents`. Each event has a unique `EventId` and can carry `ShipmentNumber`, `ParcelNumber`, `SenderReference`, `EventCode`, `EventTime` (the example includes a UTC offset), `EventPlace` (city), `OfficeCode` (office identifier), and `Remarks`. `Signature` is the receiving person's name for handover events `60` and `61`. `ReturnShipmentNumber` is populated for an uncollected return (`70`).

## Tracking event codes

Preserve the leading zeroes in `02` and `08` when mapping event codes. In particular, distinguish delivery to the point (`47`), receipt at the point (`48`), and readiness for customer collection (`50`).

- `02` electronic advance notice received, `08` picked up from sender, `10` received at departing parcel point, `12` consolidated, `15` received for carriage, `25` loaded for main transport, `35` received at destination terminal.
- `40` waiting to be loaded for delivery, `41` waiting to be loaded for parcel point, `45` loaded for delivery, `46` loaded for delivery to parcel point, `47` delivered to parcel point, `48` received at parcel point, `50` ready for collection.
- `55` first arrival notification, `56` second arrival notification, `57` manual arrival notification, `60` handed to recipient, `61` handed to proxy, `62` handover cancelled, `65` COD paid to sender, `70` returned uncollected, `97` delivery attempt unsuccessful, `104` deviation added (introduced in tracking v1.3).

## Tracking errors and empty results

An XML error response uses `MHTrackingEvents/Error` entries with `EventId`, `ErrorCode`, and `ErrorText`. HTTP `400` maps to `10` for a missing selector, `11` for invalid date format, `12` for more than ten identifiers, or `13` for too large a time range. HTTP `401` maps to `50` for failed authentication and `405` to `60` for a method other than GET. A valid query with no matching events returns an empty result.
