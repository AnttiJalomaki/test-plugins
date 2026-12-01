# Customers and subscriptions

## Customer external IDs

Use `external_id` to tie a customer to your own account ID and use the
dedicated external-ID operations for `GET`, `PATCH`, and `DELETE`. The List
Customers API also matches this ID in its `query` parameter. Set
`external_customer_id` when creating a Checkout Session to assign the ID to
the newly created customer after a successful checkout.

## Customer State during trials

Customer State combines active subscriptions and granted benefits in one
response and is also available as a webhook. The API includes trialing
subscriptions, so an entitlement check based on Customer State must account
for the trial period.

## Flexible subscription intervals

Subscription products can bill daily or weekly as well as monthly or yearly.
Set the interval count on the product in the dashboard or API for periods
such as every two weeks or every three months.

## Direct subscription creation and discount changes

Use the subscription creation endpoint to provision a subscription directly
without a checkout. An existing subscription's discount can be added,
replaced, or removed in the dashboard or through Update Subscription.

[Create Subscription](https://polar.sh/docs/api-reference/subscriptions/create-subscription)

## Migrating grandfathered prices

Update a subscription to its existing product to move it from archived
pricing to the product's current pricing. The dashboard identifies this
operation with **Upgrade pricing**, and proration uses the active subscription
prices.

## Billing-period end changes

The API can change the current billing period's end date and computes the
resulting proration automatically. Make the change before the subscription
is canceled.

## Scheduled subscription changes

Use the `next_period` proration behavior to defer product swaps, price updates,
or seat-count changes to the next billing cycle. Pending changes appear on
subscription objects and webhooks as well as in the merchant dashboard and
customer portal.

## Pausing and resuming subscriptions

Use Update Subscription to schedule a pause at period end, optionally with an
automatic resume date. At the pause, billing stops and benefits are revoked
while the payment method stays on file. Resuming starts a new billing period
and charges immediately. Enable **Enable subscription pause** under
**Settings → Customer portal** for self-service and handle
`subscription.paused` and `subscription.resumed` to track transitions.

## B2B members and member sessions

List members with the paginated `GET /v1/members` endpoint, which supports
filtering by customer. Customer creation automatically creates the owner
member, whose details can be overridden through the API. Member sessions use
the `polar_mst_` prefix and preserve the member's identity and permissions.
Owners and billing managers can manage the team, and benefit grants can
target individual members.

## Team ownership transfer

The current owner can transfer ownership in the customer portal, and an admin
can do so through the API. The previous owner becomes a `billing_manager`,
leaving one owner.

## Seat pricing and management

Seat-based pricing works for both subscriptions and one-time purchases.
Assign seats through the API, use zero-priced tiers where needed, and set
checkout bounds with fields such as `{"min_seats":3,"max_seats":20}`.
Customers can adjust subscription seat counts in the portal with automatic
proration.

## Customer self-service

Customers can edit their own email in the customer portal by verifying the
new address. The portal's **Privacy** section also exports a JSON copy of
personal data, subscriptions, orders, and benefit grants.
