# Orders and API Reference

## Orders billing and stored credentials

### Usage pattern

The February 2025 Orders release deprecated `charge_pattern` in favor of
`usage_pattern`. The April release added `usage_pattern` to order billing
requests and responses, so use it when sending or reading billing data.

### Stored credentials in responses

Orders responses can include `stored_credentials`, so response models can
retain it when decoding orders.

## Checkout experience and shipping

### Apple Pay and Google Pay experience context

Orders supports experience context on both Apple Pay and Google Pay payment
sources.

### Server-side shipping callbacks

Orders can send shipping callbacks to your server during checkout.

## Payment-source fields and network values

### Required Trustly email address

Include `email_address` in the Trustly payment source when constructing an
Orders request. The field is required.

### Card risk attributes

The Orders card payment source accepts risk-related attributes.

### Card merchant customer ID

The Orders card object includes `merchant_customer_id` for the merchant's
customer identifier.

### PUI buyer-specific ID

The PUI payment source accepts a buyer-specific ID in Orders requests.

### EFTPOS network value

`EFTPOS` is a supported Orders network value. Include it in network enum
validation.

### Wallet business name

The wallet response for the `paypal` payment source can include
`business_name`.

## Description limits and order action headers

### Order item description

An order item's `description` can contain up to 2,048 characters.

### Billing agreement description

The billing agreement `description` field can contain up to 255 characters.

### Content type on order actions

The Orders Confirm, Capture, and Authorize endpoints now declare a
`Content-Type` header.

## Merchant connections and onboarding

### Invoicing v2 Integrated Sign-Up

E-commerce platforms and merchant service providers can use Integrated
Sign-Up (ISU) to connect merchants and perform authorized Invoicing v2
actions on their behalf.

### Partner Referrals migration

Partner Referrals v1 is deprecated. Use Partner Referrals v2 for new seller
onboarding integrations and when upgrading an existing v1 integration.
