# Terminal, locations, and devices

## Terminal checkout capabilities by region

`CreateTerminalCheckout` supports linked orders in Canada, the UK, and Australia.
Localized order receipts with itemization and ID are generally available in
Japan and the EU. App fees, delayed capture, statement descriptors, team member
IDs, and tips are supported in Australia, Canada, Japan, and the UK.
(connect-api-2025)

[Terminal checkout features](https://developer.squareup.com/docs/terminal-api/additional-payment-checkout-features)

## Terminal capture default

`PaymentOptions.autocomplete` defaults to `true` when omitted. (connect-api-2025)

## Location address validation

`Location` address fields reject emojis, control characters, and special symbols.
(connect-api-2025)

[Address validation](https://developer.squareup.com/docs/build-basics/common-data-types/working-with-addresses#address-validation)

## Location receipt text (Beta)

Read `Location.custom_receipt_text` and `Location.return_policy` with
`RetrieveLocation` or `ListLocations`, and set or clear them with `UpdateLocation`.
Each field accepts up to 1,000 characters. (connect-api-2026)

[Receipt fields](https://developer.squareup.com/docs/locations-api#receipt-fields)

## Device discovery and hardware fields

Use the GraphQL `devices` entry point to retrieve a seller's POS and peripheral
devices. The Devices API recognizes `DeviceType.HANDHELD` and exposes
`mac_address` on both `WifiDetails` and `EthernetDetails`. (connect-api-2025)
