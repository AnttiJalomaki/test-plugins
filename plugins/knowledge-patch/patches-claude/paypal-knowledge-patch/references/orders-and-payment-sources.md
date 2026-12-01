# Orders and Payment Sources

The guidance in this reference comes from source batch `api-lifecycle`.

## Migrate order billing usage patterns

The February 2025 Orders release deprecated `charge_pattern` in favor of
`usage_pattern`. The April release added `usage_pattern` to order billing
requests and responses, so use it when sending or reading billing data.

## Configure checkout experience and shipping callbacks

Orders supports experience context on both Apple Pay and Google Pay payment
sources.

Orders can send shipping callbacks to your server during checkout.

## Construct payment sources

### Trustly email address

Include `email_address` in the Trustly payment source when constructing an
Orders request. The field is required.

### Card attributes and merchant customer identifier

The Orders card payment source accepts risk-related attributes.

The Orders card object includes `merchant_customer_id` for the merchant's
customer identifier.

### PUI buyer-specific identifier

The PUI payment source accepts a buyer-specific ID in Orders requests.

## Decode order and wallet responses

Orders responses can include `stored_credentials`, so response models can
retain it when decoding orders.

The wallet response for the `paypal` payment source can include
`business_name`.

## Validate network values and descriptions

`EFTPOS` is a supported Orders network value. Include it in network enum
validation.

An order item's `description` can contain up to 2,048 characters.

The billing agreement `description` field can contain up to 255 characters.

## Order action headers

The Orders Confirm, Capture, and Authorize endpoints now declare a
`Content-Type` header.

## Connect merchants for Invoicing v2

E-commerce platforms and merchant service providers can use Integrated Sign-Up
(ISU) to connect merchants and perform authorized Invoicing v2 actions on their
behalf.

## Migrate seller onboarding

Partner Referrals v1 is deprecated. Use Partner Referrals v2 for new seller
onboarding integrations and when upgrading an existing v1 integration.
