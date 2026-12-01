# GraphQL Customers, Orders, Gifts, and Returns

## Customer authentication, addresses, and request scope

### GraphQL customer authentication and addresses

*Source: `2.4.8-adobe-commerce`.*

`generateCustomerToken` distinguishes unconfirmed email addresses, `resendConfirmationEmail` resends confirmation, and expired customer tokens now return HTTP `401`. `customer.addressesV2` paginates saved addresses. `CartAddressInterface` exposes an address-book identifier, `ShippingCartAddress` adds `same_as_billing`, and `OrderAddress` includes custom attributes in guest order responses as well.

### Integration-based GraphQL customer authentication

*Source: `2026-05-magento-open-source-adobe-commerce-release-notes`.*

`exchangeExternalCustomerToken` authenticates via an integration token and returns a customer token together with the associated customer data.

### GraphQL customer website scope

*Source: `2.4.8-magento-open-source`.*

On a multi-website installation, GraphQL customer and cart queries verify that the customer exists on the requested website, including non-default websites.

### GraphQL reCAPTCHA for account updates and contact forms

*Source: `2026-05-magento-open-source-adobe-commerce-release-notes`.*

`updateCustomer`, `updateCustomerV2`, and `contactUs` enforce reCAPTCHA when enabled for the corresponding storefront form.

## Order history and guest lookup

### GraphQL order history and guest lookup

*Source: `2.4.8-adobe-commerce`.*

`customer.orders` can combine `created_at`, `status` and `grand_total` filters. `CustomerOrders.date_of_first_order` and `CustomerOrder.is_virtual`, `order_status_change_date` and `customer_info` are available. Guest order lookup through `guestOrder` and `guestOrderByToken` now uses `lastname` in place of `postcode`, and guest orders associate with registered customers by matching email.

### GraphQL order and shipment comments

*Source: `2.4.8-magento-open-source`.*

`CustomerOrder` includes order comments in both signed-in and guest queries. Shipment comment `created_at` values use the configured timezone.

### Out-of-stock products in GraphQL order history

*Source: `2026-05-magento-open-source-adobe-commerce-release-notes`.*

Historical order line items retain product details when the purchased product subsequently goes out of stock.

## Order cancellation and returns

### GraphQL order cancellation

*Source: `2.4.8-adobe-commerce`.*

Registered customers use `cancelOrder`. Guests request cancellation with `requestGuestOrderCancel` and an order token, then confirm with `confirmCancelOrder`. `CancelOrderOutput` includes detailed error codes, and partially shipped orders cannot be canceled by the customer. `CustomerOrder.available_actions` is an enum list that omits `REORDER` if reordering is disabled.

### Commerce GraphQL returns

*Source: `2.4.8-adobe-commerce`.*

`requestReturn` supports guest returns, and `OrderItemInterface.quantity_return_requested` counts submitted quantities separately from `quantity_returned`. Return eligibility reflects quantities already in the return process. Cancellation and return confirmation links include `action`, guest links also carry `orderRef`, and cancellation emails expose the order increment ID.

## Commerce gifts, credits, and reward preferences

### Commerce GraphQL gifts and order credits

*Source: `2.4.8-adobe-commerce`.*

`GiftOptionsPrices` and `OrderTotal` expose `price_excluding_tax` and `price_including_tax` for wrapping and printed cards. Use the object-valued `storeConfig.printed_card_priceV2`, and query products for `gift_wrapping_available` and object-valued `gift_wrapping_price`. `GiftCardCartItem` exposes `gift_message` and `gift_wrapping`, with wrapping discarded for virtual products. Customer order responses include `applied_gift_cards` and labels and values for used store credit and reward points.

### Commerce reward notification preferences

*Source: `2.4.8-adobe-commerce`.*

GraphQL mutations and REST updates now accept `reward_warning_notification`, alongside the existing `reward_update_notification`.

## Wishlists

### GraphQL wishlist clearing

*Source: `2026-05-magento-open-source-adobe-commerce-release-notes`.*

Use `clearWishlist` to remove every item from a wishlist in one request.
