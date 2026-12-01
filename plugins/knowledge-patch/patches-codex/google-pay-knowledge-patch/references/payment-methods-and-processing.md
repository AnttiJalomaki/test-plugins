# Payment Methods and Processing

Source batch: `web-merchant-integration`.

## Card funding source

For a card payment, `paymentData.paymentMethodData.info.cardFundingSource` can
be `UNKNOWN`, `CREDIT`, `DEBIT`, or `PREPAID`. Handle `UNKNOWN` when using this
value for funding-source-specific pricing.

## Brazilian credit and debit combo cards

Configure Brazilian credit and debit combo card support through
`CardParameters.allowedCardNetworks`.

[Card parameters](https://developers.google.com/pay/api/web/reference/request-objects#CardParameters)

## PayPal payment method

The April 2019 release added PayPal as a supported value for the
`PaymentMethod.type` request field.

[Payment method reference](https://developers.google.com/pay/api/web/reference/request-objects#PaymentMethod)

## ECv2 signing key for direct integrations

ECv2 lets `DIRECT` integrations use a long-lived signing key from the payment
service that only needs updating every ten years.

[Payment data cryptography](https://developers.google.com/pay/api/web/guides/resources/payment-data-cryptography)
