# Cards, payment methods, and testing

## Card funding source

For a card payment, `paymentData.paymentMethodData.info.cardFundingSource`
can be `UNKNOWN`, `CREDIT`, `DEBIT`, or `PREPAID`.
Handle `UNKNOWN` when using this value for funding-source-specific pricing.

## Localized gateway test cards

Gateway test cards in the `TEST` environment support country-specific billing
addresses in 27 markets, including the UK, France, Germany, Spain, Japan,
Hong Kong, and Brazil.

## Liability shift and testing with payment callbacks

Web integrations using payment authorization or Dynamic Price Updates callbacks
can use liability shift and processor test cards.
The payment sheet follows the same experience as flows without callbacks where
compatible, with `OFFER` callbacks as an exception.

## Brazilian credit and debit combo cards

Configure Brazilian credit and debit combo card support through
`CardParameters.allowedCardNetworks`.

[Card parameters](https://developers.google.com/pay/api/web/reference/request-objects#CardParameters)

## PayPal payment method

The April 2019 release added PayPal as a supported value for the
`PaymentMethod.type` request field.

[Payment method reference](https://developers.google.com/pay/api/web/reference/request-objects#PaymentMethod)
