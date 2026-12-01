# Security, buttons, and direct integration

## CSP nonce for injected elements

Pass the current page’s Content Security Policy nonce as `PaymentOptions.nonce`
when constructing the client. The client applies it to every dynamically injected
`<script>` and `<style>` element.

```js
function createPaymentsClient(cspNonce) {
  return new google.payments.api.PaymentsClient({
    environment: "TEST",
    nonce: cspNonce,
  });
}
```

## Dynamic button border

Set `ButtonOptions.borderButtonType` on the options passed to `createButton()`
to control the border treatment. The border is drawn inset so it stays visible
while loading and leaves the inner content size intact.

[Button options](https://developers.google.com/pay/api/web/reference/request-objects#ButtonOptions)

## Sandboxed checkout iframe

A web checkout can embed the payment integration in a sandboxed iframe that
isolates its scripts from the parent DOM.

[Sandboxed iframe setup](https://developers.googleblog.com/en/google-pay-inside-sandboxed-iframe-for-pci-dss-v4-compliance)

## ECv2 signing key for direct integrations

ECv2 lets `DIRECT` integrations use a long-lived signing key from the payment
service that only needs updating every ten years.

[Payment data cryptography](https://developers.google.com/pay/api/web/guides/resources/payment-data-cryptography)
