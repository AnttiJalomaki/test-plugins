# Payments and checkout

## Payment methods, wallet eligibility, and vaulting

### Wero checkout

*Source batch: `2026-11-bigcommerce-release-notes`.*

Enable Wero in the Stripe dashboard’s payment methods during its public preview. It appears on EUR checkouts with a billing country of Belgium, France, Germany, Luxembourg, or the Netherlands. Shoppers approve via their banking app, the payment stays pending until confirmation, and full and partial refunds are supported. [Wero documentation](https://docs.stripe.com/payments/wero)

### Apple Pay with Worldpay Access

*Source batch: `2026-11-bigcommerce-release-notes`.*

Configure Apple Pay on the Worldpay Access profile in the control panel to offer it on the cart, quick cart, and checkout. Disconnecting the profile also disables Apple Pay.

### Google Pay eligibility for Croatian Stripe stores

*Source batch: `2026-11-bigcommerce-release-notes`.*

Stores with Croatia as their default country can enable Google Pay on the Stripe OCS and Stripe UPE integrations.

### Adyen iDEAL cancellation code

*Source batch: `2026-11-bigcommerce-release-notes`.*

When the shopper cancels an iDEAL payment processed through Adyen, checkout receives `transaction_cancelled`. Handle that result as a shopper cancellation.

### Stored instrument type errors

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the change rolls out, a vault request with an instrument type the payment method cannot store returns HTTP 422 with `unsupported_instrument_type`. The message identifies the payment method, submitted type, and supported types. [Stored instruments](https://docs.bigcommerce.com/developer/docs/admin/checkout-and-cart/payments/stored-instruments)

### Catalyst 1.11.0 wallet buttons on the cart

*Source batch: `1.3.0`.*

The cart renders configured payment wallets such as PayPal and initializes them through the Checkout SDK.

### Catalyst payment wallet eligibility

*Source batch: `2026-11-bigcommerce-release-notes`.*

For Catalyst requests, Storefront GraphQL `paymentWallets` omits Google Pay and Amazon Pay. Supported wallets such as PayPal remain available to Catalyst storefronts.

### Express wallet card-saving notice

*Source batch: `2026-11-bigcommerce-release-notes`.*

Stores using Stripe’s vault-all-wallet-payments setting are receiving a card-saving notice under the affected Apple Pay or Google Pay buttons on the cart, mini cart, product page, and quick view. In custom Stencil cart and mini cart templates, treat the extra `additional_checkout_buttons` entry as notice content when counting or styling entries.

## Hosted checkout themes

### Checkout theme files for headless channels

*Source batch: `developer-release-notes`.*

Hosted checkout takes its text and styling from the theme assigned to the headless channel. The guide provides the channel-specific **My Themes** URL, shows how to find the channel ID, and covers editing when the assigned marketplace theme is read-only. [Accessing Checkout Theme Files](https://developer.bigcommerce.com/developer/docs/storefront/headless/theme-files)

## Cart line item edits

### Cart line item update fields

*Source batch: `2026-11-bigcommerce-release-notes`.*

A REST cart `line_item` update accepts `quantity`, `list_price`, `name`, `weight`, `dimensions`, `gift_wrapping`, and `product_options`. Send `product_options` with `product_id` to change variant or modifier selections while retaining the line item ID. Set `gift_wrapping` to null to remove wrapping and read it back as `giftWrapping`. Update custom items and gift certificates using singular `custom_item` or `gift_certificate` objects. Plural array keys return HTTP 422. [Update Cart Line Item](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/carts/items/update-cart-line-item)

### Brand Agent cart editing

*Source batch: `2026-11-bigcommerce-release-notes`.*

The merchant can enable or disable the **Edit Cart** skill at store level. It lets shoppers change a specific line’s quantity or remove the line in chat. Setting a quantity of 0 removes the item.

## Order creation, prices, and manual edits

### External IDs on V2 order creation

*Source batch: `2026-11-bigcommerce-release-notes`.*

Set `external_id` in the body of `POST /v2/orders` to associate an order with its ID in another system. The field is read-only after creation and including it in `PUT /v2/orders/{order_id}` returns HTTP 400. [Create an Order](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/orders/create-order)

### Original unit price on V2 order products

*Source batch: `2026-11-bigcommerce-release-notes`.*

Read the read-only `original_price` decimal string from the V2 order product list or detail, or from order consignment line items via `include=consignments.line_items`. It snapshots the cart line’s `original_price` at checkout, including for pick list items, or the catalog or price-list unit price when a product is added in an order edit. The snapshot survives later edits and is null for older orders, custom products, gift certificates, and orders created by `POST /v2/orders`. [Get order products](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/orders/order-products/get-order-products)

### No shipping method on manual orders

*Source batch: `2026-11-bigcommerce-release-notes`.*

Select **None** in the new manual order experience to add a zero-cost custom method named `No Shipping Method`. The order still requires a shipping address. For a draft order, the shopper sees that method at checkout and on the resulting order.

### Pick list quantities after manual order edits

*Source batch: `2026-11-bigcommerce-release-notes`.*

Changing a parent product’s quantity in the control panel now applies the resulting quantity once to its picked product. Read the corrected `quantity` from `GET /v2/orders/{order_id}/products`, and account for previously edited orders retaining their saved quantities.

### Inventory on order cancellation

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the cancellation change rolls out, cancelling a mixed order preserves the `inventory_level` of products or variants configured without inventory tracking.

## UCP checkout, orders, and webhooks

### UCP version negotiation and webhook profiles

*Source batch: `2026-11-bigcommerce-release-notes`.*

UCP `2026-08-25` is rolling out alongside `2026-04-08`. Over REST and MCP, checkout, cart, order, validation, and error shapes follow `ucp.version` in the platform profile referenced by the `UCP-Agent` header. The newer profile uses `keys` for signing keys and includes `multi_destination` and `method_combinations` in fulfillment configuration.

Where the new version is served, `/.well-known/ucp` describes it and lists the earlier profile under `ucp.supported_versions`. Fetch either profile via `/.well-known/ucp/<version>`. Order webhooks retain the checkout’s version and are signed against that version’s profile. A version the store cannot serve returns `version_unsupported` before checkout creation. [UCP specification](https://ucp.dev/2026-08-25/specification/overview/)

### UCP order and completed checkout discounts

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the discount fields roll out, UCP orders and order webhooks include negative `discount` and `items_discount` totals for order-level and item-level discounts. `fulfillment` is reported before shipping discounts, which are counted in discount totals, and completing a checkout preserves its `discounts` and line-item `items_discount` totals. Discount totals are present only for orders whose discount details were recorded.

### UCP abandoned cart eligibility

*Source batch: `2026-11-bigcommerce-release-notes`.*

Carts created through UCP checkout are excluded from abandoned-cart tracking and its reminder emails.

## Tax integration dates

### Tax Provider API operation date

*Source batch: `2026-11-bigcommerce-release-notes`.*

Use `operation_date` for the ISO 8601 date when an estimate, commit, adjust, or void was triggered. Estimate, commit, and adjust expose it in `QuoteRequest`, and void now sends a `VoidRequest` body carrying it. Both `operation_date` and `transaction_date` use UTC or the store timezone depending on provider preference. [Adjust tax quote](https://docs.bigcommerce.com/developer/api-reference/rest/integrations/tax-provider/adjust-tax-quote) · [Void tax quote](https://docs.bigcommerce.com/developer/api-reference/rest/integrations/tax-provider/void-tax-quote)

### Store timezone for Avalara transaction dates

*Source batch: `2026-11-bigcommerce-release-notes`.*

Since November 9, the Avalara integration sends order transaction dates in the configured store timezone, so tax-rule effective dates apply using the store’s local date and time.
