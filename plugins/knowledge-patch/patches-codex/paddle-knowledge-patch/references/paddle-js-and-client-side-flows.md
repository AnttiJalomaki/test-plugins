# Paddle.js and Client-Side Flows

## Client authentication and components

### Client-side token automation

Manage client-side tokens through the API and subscribe to token lifecycle webhooks. The same client-side tokens can authenticate Billing and Retain.

### React components for billing

Install the customizable React components for checkout, pricing, and subscription management with the shadcn CLI.

## Express checkout and payment events

### Express wallet checkout

Express checkout prioritizes Apple Pay on mobile and can capture customer information from Apple Wallet. It also prioritizes Google Pay on Android and Chrome.

### One-click payment methods in express checkout

Express checkout can display up to four one-click payment methods.

(2026-10-paddle-release-notes)

### Apple Pay dismissal event

Listen for the checkout payment dismissal event in the JavaScript SDK to detect when a customer closes the Apple Pay modal before paying. Track these as abandoned payments separately from declines.

(2026-11-paddle-release-notes)

## Localized prices and checkout presentation

### Automatic location for price previews

Omit location in a JavaScript price preview to have the SDK detect the visitor's location and return localized prices.

### Brazilian Portuguese locale

Set `locale` to `"pt-BR"` for Brazilian Portuguese in checkout, the customer portal, customer emails, and Retain.

### Custom data on open checkouts

Pass updated custom data to the checkout SDK after opening a checkout to add or change its metadata.

### Light and dark checkout colors

Set separate light and dark mode colors for inline and hosted checkouts through the dashboard or API.

(2026-10-paddle-release-notes)

## Customer portal links

### Customer portal sessions and management links

Create a customer portal session to generate an authenticated link for a customer. Subscription management links for payment updates and cancellation now point to the portal.

### Direct subscription links in the customer portal

Subscription and customer portal session responses include a link that opens the subscription details directly in the portal.

(2026-09-paddle-release-notes)

## Cancellation Flows

### Cancellation Flows

Cancellation Flows can run without passing a customer to Retain first. They are also available when customers cancel from the customer portal.

### Multiple cancellation flows

Create multiple cancellation flows and prepare new ones as drafts before showing them to customers. Set a default flow for the customer portal and pass a flow ID to the JavaScript SDK to select the flow shown on your site.

(2026-11-paddle-release-notes)

### Cancellation Flows in sandbox

Set up, preview, and test Cancellation Flows in a sandbox account before enabling them on a live account.

(2026-09-paddle-release-notes)
