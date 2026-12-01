# Sessions and Checkout API v72

## Sessions configuration and review

### Installments in Sessions (6.41.0)

In Sessions integrations, the SDK now warns and hides installment options defined at the Component level because the backend ignores them. Configure installment options on the Sessions side.

### Split-funding cards in Sessions (6.32.0)

Sessions integrations now support Card Components configured for split funding sources.

### Sessions review page (6.45.0)

Release notes: `2026-09-adyen-web-release-notes`.

Use the `onReview` callback to add a review page to a Sessions checkout.

## Sessions donations, gift cards, and order updates

### Giving in Sessions (6.36.0)

In the Sessions flow, the SDK automatically mounts and handles the Donation component when the payment response requires it.

### Gift card redemption in Drop-in with Sessions (6.32.1)

After a shopper redeems a gift card in a Sessions integration, Drop-in's pay button now displays the updated amount.

### Updated session data on order changes (6.48.0)

Release notes: `2026-10-adyen-web-release-notes`.

In the Sessions flow, `onOrderUpdated` now provides the latest `sessionData` with the order update.

## Checkout API v72 request validation

### Stricter request validation

Requests such as `/payments` and `/sessions` now fail when values violate new validation rules. Review `billingAddress.postalCode`, `billingAddress.stateOrProvinceCode`, `captureDelayHours`, `dateOfBirth`, `deliveryAddress.postalCode`, `deliveryAddress.stateOrProvinceCode`, `entityType`, `metadata`, `reference`, `returnUrl`, `shopperEmail`, `shopperIP`, `shopperName.firstName`, `shopperName.lastName`, `socialSecurityNumber`, and `telephoneNumber` when upgrading.

### Cardholder-name validation

For card payments, sending a card number in a cardholder-name field such as `holderName` now returns `Invalid card holder name`.

### Line-item tax validation

A `/payments` line item that omits both `taxAmount` and `amountExcludingTax` now causes an error. If your integration relied on the API copying `amountIncludingTax` into `amountExcludingTax` in this case, supply valid tax and pre-tax amounts.

## Checkout API v72 SDK data precedence

### SDK data precedence in Advanced flow

For Drop-in and Components using Advanced flow, `/payments` takes SDK-related values from `paymentMethod.sdkData` when the same fields are supplied separately. For example, `sdkData.checkoutAttemptId` overrides a conflicting `checkoutAttemptId`.

## Checkout API v72 responses and session results

### Validation and rate-limit HTTP responses

Some failures that previously returned HTTP `500` now return `422` for validation errors or `429` for rate-limit errors. Route these responses through validation and throttling handling, respectively.

### Drop-in Sessions redirect result

When Drop-in uses `/sessions`, v72 fixes a redirect case that supplied `payload` on the return URL. Read the corrected `redirectResult` query parameter to complete the payment.

### Order data after partial-payment authentication

The API response now includes order data when a partial payment goes through 3D Secure 2 authentication. Use the returned order data to continue the partial-payment flow.

### Pix default session validity

Pix sessions now default to 24 hours of validity, up from one hour.
