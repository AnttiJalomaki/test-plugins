# Web Configuration and Testing

Source batch: `web-merchant-integration`.

## CSP nonce for injected elements

Pass the current page's Content Security Policy nonce as `PaymentOptions.nonce`
when constructing the client. The client applies it to every dynamically
injected `<script>` and `<style>` element.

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

## Localized gateway test cards

Gateway test cards in the `TEST` environment now support country-specific
billing addresses in 27 markets, including the UK, France, Germany, Spain,
Japan, Hong Kong, and Brazil.

## Liability shift and testing with payment callbacks

Web integrations using payment authorization or Dynamic Price Updates
callbacks can use liability shift and processor test cards. The payment sheet
follows the same experience as flows without callbacks where compatible,
with `OFFER` callbacks as an exception.
