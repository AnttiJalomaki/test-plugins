# Payment Requests

## Sandbox capability checks (1.3.5)

In sandbox mode, `applePayCapabilities` returns
`paymentCredentialStatusUnknown` for supported browsers.

The payment UI shows a “Sandbox Mode” banner, and the console reports
the sandbox state.

## Payment window domain (1.3.4)

When Apple Pay launches in a separate window, the visible URL uses
`pay.apple.com`.

## Cancellation before a scan (1.3.1)

`ApplePaySession.oncancel` fires when a customer closes the payment modal
before scanning.
