# Payments and Subscriptions

## Payment settings and checkout presentation

### React Payments settings rollout and flag removal

**React Payments settings rollout (9.7.0).**

The React Payments settings screen initially rolls out to 50% of new stores. Set `reactify-classic-payments-settings` to `true` or `false` through `woocommerce_admin_get_feature_config` to choose which screen to use.

```php
add_filter( 'woocommerce_admin_get_feature_config', function ( $features ) {
    $features['reactify-classic-payments-settings'] = true;
    return $features;
}, 999 );
```

**React Payments settings for all stores (9.9.0).**

The React Payments settings screen is now standard for all stores. Remove `reactify-classic-payments-settings` overrides from `woocommerce_admin_get_feature_config` because the flag was removed. [Payments settings release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-more-new-features-and-updates)

### New payment gateway ordering in 10.6.1 (10.6.0)

Newly installed gateways appear above offline payment methods unless the merchant has customized the order. This affects which payment options are expanded by default at checkout. [Gateway ordering](https://github.com/woocommerce/woocommerce/pull/63648)

### Single payment method in block checkout (10.7.0)

The Checkout block renders the payment method radio button even when there's only one available method. [Payment method display](https://github.com/woocommerce/woocommerce/pull/63351)

### Payment gateway passwords (10.7.0)

Payment gateway password fields trim surrounding whitespace and preserve percent characters. [Password handling](https://github.com/woocommerce/woocommerce/pull/63597)

## WooPayments setup and Direct Bank Transfer

### WooPayments in Launch Your Store (10.0.0)

Merchants can set up WooPayments and switch to processing live payments directly in the **Launch Your Store** onboarding flow. [Release notes](https://developer.woocommerce.com/2025/07/14/woocommerce-10-0-investing-in-accessibility/#h-more-new-features-and-updates)

### WooPayments onboarding reset in 10.1.1 (10.1.0)

WooCommerce 10.1.1 lets merchants reset WooPayments onboarding if activation gets stuck. [Onboarding reset](https://github.com/woocommerce/woocommerce/pull/60344)

### Direct Bank Transfer account numbers (10.1.0)

The Direct Bank Transfer (BACS) **Account Number** field is optional and accepts non-alphanumeric characters. The accounts list shows the account number or IBAN in the **Account Number** column. [Direct Bank Transfer release notes](https://developer.woocommerce.com/2025/08/12/woocommerce-10-1/#h-direct-bank-transfer-at-a-glance)

## PayPal Standard integration

### PayPal Standard moves to Orders v2 (10.3.0)

PayPal Standard uses the PayPal Orders v2 API and adds Express Checkout buttons for PayPal, Venmo, and Pay Later where available. WooCommerce 10.3.3 corrects order totals sent to PayPal for orders with fees, and 10.3.4 handles negative line items and applies country-specific city and postal code requirements. [Orders v2 migration](https://github.com/woocommerce/woocommerce/pull/60578) · [Express Checkout buttons](https://github.com/woocommerce/woocommerce/pull/61034) · [Fees](https://github.com/woocommerce/woocommerce/pull/61586) · [Negative line items](https://github.com/woocommerce/woocommerce/pull/61719) · [Address requirements](https://github.com/woocommerce/woocommerce/pull/61724)

### PayPal Standard shipping callback validation (10.5.1)

PayPal Standard validates a token and checks the order status and transaction ID before accepting shipping callback updates to the shipping address or method. [Shipping callback validation](https://github.com/woocommerce/woocommerce/pull/63193)

## Coupons, currencies, and payment completion

### Coupon validation and discount order (10.0.0)

The coupon editor now displays save errors and rejects a **Maximum spend** below **Minimum spend**. Coupons limited to a fixed number of items discount the eligible items with the highest unit prices first, regardless of line quantity. [Spend validation](https://github.com/woocommerce/woocommerce/pull/57942) · [Discount order](https://github.com/woocommerce/woocommerce/pull/58013)

### Bulgarian store currency transition in 10.4.3 (10.4.0)

WooCommerce 10.4.3 automatically switches Bulgarian stores' currency from BGN to EUR on January 1, 2026, based on server time. [Currency transition](https://github.com/woocommerce/woocommerce/pull/62478)

### Checkout evidence validation rollback (10.8.0)

The stable release reverts the checkout evidence validation added to `WC_Order::payment_complete()` during the 10.8 beta cycle. [Validation rollback](https://github.com/woocommerce/woocommerce/pull/64687)

## Stripe and Subscriptions security updates

### August security update for Stripe for WooCommerce (developer-advisories)

Update the Stripe for WooCommerce extension to pick up the August 6, 2026 security fix. [Stripe security advisory](https://developer.woocommerce.com/2026/08/06/security-update-for-stripe-for-woocommerce/)

### Stripe Adaptive Pricing validation patch (developer-advisories)

The July 14, 2026 patch for Stripe for WooCommerce fixes a payment-validation issue affecting some stores using Adaptive Pricing. Update the extension on stores using that feature. [Adaptive Pricing patch advisory](https://developer.woocommerce.com/2026/07/14/advisory-stripe-for-woo-patch/)

### WooCommerce Subscriptions security update (developer-advisories)

Update WooCommerce Subscriptions to 9.1.0 on both production and staging sites. [Subscriptions security advisory](https://developer.woocommerce.com/2026/08/05/security-update-wc-subscriptions/)
