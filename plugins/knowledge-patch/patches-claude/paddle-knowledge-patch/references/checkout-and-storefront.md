# Checkout and Storefront

## Checkout payment availability

Price and transaction previews show which payment methods are valid for the items and location. Restrict the methods when opening a checkout and handle checkout payment errors when no valid methods are available.

## Checkout domains and Apple Pay verification

Use the checkout domains API to inspect domain approval and trigger Apple Pay verification. Verify the domain to let customers launch the Apple Pay modal directly from checkout.

## Checkout payment link overrides

When creating a transaction, specify a URL on an approved domain to use as its checkout payment link.

## Hosted checkout domains

Hosted checkout URLs support custom subdomains in early access.

## Express wallet checkout

Express checkout prioritizes Apple Pay on mobile and can capture customer information from Apple Wallet. It also prioritizes Google Pay on Android and Chrome.

## One-click payment methods in express checkout (2026-10-paddle-release-notes)

Express checkout can display up to four one-click payment methods.

## Apple Pay dismissal event (2026-11-paddle-release-notes)

Listen for the checkout payment dismissal event in the JavaScript SDK to detect when a customer closes the Apple Pay modal before paying. Track these as abandoned payments separately from declines.

## Renewal and checkout consent

Read `consent_requirements` on subscriptions for South Korean renewal consent. At subscription checkout, customers must explicitly consent to saving their payment method, and California customers also confirm subsequent recurring charges.

## Automatic location for price previews

Omit location in a JavaScript price preview to have the SDK detect the visitor's location and return localized prices.

## Brazilian Portuguese locale

Set `locale` to `"pt-BR"` for Brazilian Portuguese in checkout, the customer portal, customer emails, and Retain.

## Light and dark checkout colors (2026-10-paddle-release-notes)

Set separate light and dark mode colors for inline and hosted checkouts through the dashboard or API.

## Custom data on open checkouts

Pass updated custom data to the checkout SDK after opening a checkout to add or change its metadata.

## Upsell checkout

The early-access upsell checkout supports one-click purchases of additional items after the initial purchase.

## Checkout recovery emails

Enable automated emails for abandoned checkouts, with an optional recovery discount.

## React components for billing

Install the customizable React components for checkout, pricing, and subscription management with the shadcn CLI.
