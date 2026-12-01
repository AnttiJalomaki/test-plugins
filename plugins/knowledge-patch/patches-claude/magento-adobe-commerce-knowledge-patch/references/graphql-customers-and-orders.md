# GraphQL customers and orders

## Authentication, website scope, and customer forms

### GraphQL customer authentication and addresses (2.4.8-adobe-commerce)

`generateCustomerToken` distinguishes unconfirmed email addresses, `resendConfirmationEmail` resends confirmation, and expired customer tokens now return HTTP `401`. `customer.addressesV2` paginates saved addresses. `CartAddressInterface` exposes an address-book identifier, `ShippingCartAddress` adds `same_as_billing`, and `OrderAddress` includes custom attributes in guest order responses as well.

### Integration-based GraphQL customer authentication (2026-05-magento-open-source-adobe-commerce-release-notes)

`exchangeExternalCustomerToken` authenticates via an integration token and returns a customer token together with the associated customer data.

### GraphQL customer website scope (2.4.8-magento-open-source)

On a multi-website installation, GraphQL customer and cart queries verify that the customer exists on the requested website, including non-default websites.

### GraphQL reCAPTCHA for account updates and contact forms (2026-05-magento-open-source-adobe-commerce-release-notes)

`updateCustomer`, `updateCustomerV2`, and `contactUs` enforce reCAPTCHA when enabled for the corresponding storefront form.

## Wishlists and company customer identifiers

### GraphQL wishlist clearing (2026-05-magento-open-source-adobe-commerce-release-notes)

Use `clearWishlist` to remove every item from a wishlist in one request.

### B2B GraphQL customer IDs (2026-05-magento-open-source-adobe-commerce-release-notes)

The restored `customer_id` field returns the customer ID in company management queries and mutations.

## Order history, guest lookup, and totals

### GraphQL order history and guest lookup (2.4.8-adobe-commerce)

`customer.orders` can combine `created_at`, `status` and `grand_total` filters. `CustomerOrders.date_of_first_order` and `CustomerOrder.is_virtual`, `order_status_change_date` and `customer_info` are available. Guest order lookup through `guestOrder` and `guestOrderByToken` now uses `lastname` in place of `postcode`, and guest orders associate with registered customers by matching email.

### GraphQL order and shipment comments (2.4.8-magento-open-source)

`CustomerOrder` includes order comments in both signed-in and guest queries. Shipment comment `created_at` values use the configured timezone.

### GraphQL order grand total excluding tax (2026-05-magento-open-source-adobe-commerce-release-notes)

Select `OrderTotal.grand_total_excl_tax` in an order response to retrieve the order's tax-exclusive grand total directly.

### Out-of-stock products in GraphQL order history (2026-05-magento-open-source-adobe-commerce-release-notes)

Historical order line items retain product details when the purchased product subsequently goes out of stock.

## Order cancellation

### GraphQL order cancellation (2.4.8-adobe-commerce)

Registered customers use `cancelOrder`. Guests request cancellation with `requestGuestOrderCancel` and an order token, then confirm with `confirmCancelOrder`. `CancelOrderOutput` includes detailed error codes, and partially shipped orders cannot be canceled by the customer. `CustomerOrder.available_actions` is an enum list that omits `REORDER` if reordering is disabled.
