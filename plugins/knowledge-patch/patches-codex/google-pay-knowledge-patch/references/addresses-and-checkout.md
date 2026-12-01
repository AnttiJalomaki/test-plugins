# Addresses and Checkout

Source batch: `web-merchant-integration`.

## ISO 3166 administrative areas

Set `BillingAddressParameters.format` to `FULL-ISO3166` to request a
standardized billing address. `ShippingAddressParameters` also has a `format`
property, and both `Address` and `IntermediateAddress` can return
`iso3166AdministrativeArea`.

```js
cardParameters.billingAddressRequired = true;
cardParameters.billingAddressParameters = { format: "FULL-ISO3166" };
```

## Payment-sheet action labels

`TransactionInfo.checkoutOption` determines the payment-sheet button label.

| Option | Payment-sheet label |
| --- | --- |
| `CONTINUE_TO_REVIEW` | Review Order |
| `DEFAULT` | Continue |
| `COMPLETE_IMMEDIATE_PURCHASE` | Pay |

```js
paymentDataRequest.transactionInfo.checkoutOption = "CONTINUE_TO_REVIEW";
```

## Payment-sheet promo codes

Use `OfferInfo` to update and display promo codes on the payment sheet.

[Promo code tutorial](https://developers.google.com/pay/api/web/guides/tutorial#promo-codes)
