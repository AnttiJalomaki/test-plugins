# Checkout API v72

## Request validation and error handling

### Stricter request validation

Requests such as `/payments` and `/sessions` now fail when values violate new validation rules. Review `billingAddress.postalCode`, `billingAddress.stateOrProvinceCode`, `captureDelayHours`, `dateOfBirth`, `deliveryAddress.postalCode`, `deliveryAddress.stateOrProvinceCode`, `entityType`, `metadata`, `reference`, `returnUrl`, `shopperEmail`, `shopperIP`, `shopperName.firstName`, `shopperName.lastName`, `socialSecurityNumber`, and `telephoneNumber` when upgrading.

### Cardholder-name validation

For card payments, sending a card number in a cardholder-name field such as `holderName` now returns `Invalid card holder name`.

### Line-item tax validation

A `/payments` line item that omits both `taxAmount` and `amountExcludingTax` now causes an error. If your integration relied on the API copying `amountIncludingTax` into `amountExcludingTax` in this case, supply valid tax and pre-tax amounts.

### Validation and rate-limit HTTP responses

Some failures that previously returned HTTP `500` now return `422` for validation errors or `429` for rate-limit errors. Route these responses through validation and throttling handling, respectively.

## Advanced flow SDK data

### SDK data precedence in Advanced flow

For Drop-in and Components using Advanced flow, `/payments` takes SDK-related values from `paymentMethod.sdkData` when the same fields are supplied separately. For example, `sdkData.checkoutAttemptId` overrides a conflicting `checkoutAttemptId`.

## Sessions, redirects, and partial payments

### Drop-in Sessions redirect result

When Drop-in uses `/sessions`, v72 fixes a redirect case that supplied `payload` on the return URL. Read the corrected `redirectResult` query parameter to complete the payment.

### Pix default session validity

Pix sessions now default to 24 hours of validity, up from one hour.

### Order data after partial-payment authentication

The API response now includes order data when a partial payment goes through 3D Secure 2 authentication. Use the returned order data to continue the partial-payment flow.
