# Web integration

## Safari requirements by region

In China, Apple Pay JS requires iOS 11.2 or later and the Payment Request API
requires iOS 11.3 or later. Both APIs are limited to iOS in China.

Outside China, the Payment Request API requires iOS 11.3 or later, or macOS
10.12.6 or later with Safari 11.1 or later.

## Apple Pay in Safari View Controller

On iOS, a checkout page can offer Apple Pay inside `SFSafariViewController`.

## Track with Apple Wallet for web orders

A website can add a Track with Apple Wallet button for order tracking and style
it to fit the site.

[Button configuration guide](https://developer.apple.com/documentation/applepayontheweb/adding-a-track-with-apple-wallet-button)
