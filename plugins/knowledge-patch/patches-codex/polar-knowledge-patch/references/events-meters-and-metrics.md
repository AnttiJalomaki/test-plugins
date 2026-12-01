# Events, Meters, and Metrics

## Event hierarchy and deduplication

Use `parent_id` to attach an event to a parent and `external_id` as the ingestion idempotency key. Event types are created by event name, support custom display labels, and have a statistics endpoint for aggregation.

## Member usage and event costs

Send `member_id` or `external_member_id` for member-level usage attribution. Ingestion validates the member. Events can also carry costs at sub-cent precision for customer and product breakdowns, and the variance API surfaces cost spikes or drops on individual events.

## Automatic system events

The event explorer receives system events for order payments and refunds, customer creation and updates, and subscription cycle, cancellation, and past-due transitions. Subscription events include product IDs, and a past-due event records a payment failure separately from revocation.

## Meter units, time zones, and lifecycle

Set a display unit and value multiplier on a meter to price raw usage in billing units such as millions of tokens. Pass `timezone` to the meter quantities endpoint to group results by local date. Granting meter credits creates a customer meter when needed, and a meter can be archived once active products and benefits no longer reference it.

## Webhook delivery and endpoint health

Webhook payloads include a timestamp. Endpoints are disabled after 10 consecutive failures by default and organization members receive email when that happens. Events skipped while disabled do not count as failures. Re-enable the endpoint manually in the dashboard after resolving delivery issues. If you restrict webhook source IPs, account for the ranges added October 27, 2025. [Webhook IP allowlist](https://polar.sh/docs/integrate/webhooks/delivery#ip-allowlist)

## Metrics query and order totals

Use the `metrics` query parameter to select which metrics to compute. The deprecated `focus_metrics` parameter was removed. Order-based metrics include paid and refunded orders, and cumulative revenue includes history before the requested date range.
