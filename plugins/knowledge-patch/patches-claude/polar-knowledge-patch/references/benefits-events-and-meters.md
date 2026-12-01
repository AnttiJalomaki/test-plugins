# Benefits, events, and meters

## Feature Flag benefits

Grant a Feature Flag benefit to represent an application entitlement and read
the grant from the API or webhooks. Its JSON metadata is private to the
integration.

## License-key status and expiration

The benefit detail page filters keys and grants by status, and the license-key
status filter is also available through the API. Key activation now enforces
`expires_at`.

## Benefit revocation after failed payment

The default is immediate revocation. A configurable grace period can keep
ordinary benefits and seat benefits active through the payment retry window.

## Event hierarchy and deduplication

Use `parent_id` to attach an event to a parent and `external_id` as the ingestion
idempotency key. Event types are created by event name, support custom display
labels, and have a statistics endpoint for aggregation.

## Member usage and event costs

Send `member_id` or `external_member_id` for member-level usage attribution.
Ingestion validates the member. Events can also carry costs at sub-cent
precision for customer and product breakdowns, and the variance API surfaces
cost spikes or drops on individual events.

## Automatic system events

The event explorer receives system events for order payments and refunds,
customer creation and updates, and subscription cycle, cancellation, and
past-due transitions. Subscription events include product IDs, and a past-due
event records a payment failure separately from revocation.

## Meter units, time zones, and lifecycle

Set a display unit and value multiplier on a meter to price raw usage in
billing units such as millions of tokens. Pass `timezone` to the meter
quantities endpoint to group results by local date. Granting meter credits
creates a customer meter when needed, and a meter can be archived once active
products and benefits no longer reference it.
