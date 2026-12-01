# Commerce and documents

## Documents, renderers and ZUGFeRD

### App document types

(Source: `2026-10-shopware-shopware-release-notes`.)

Add `<documents>` to the app manifest to register document types. Each gets its own number range, and identifiers must be unique across core and installed apps. The `document-generation` script hook runs after the order is loaded and the number is allocated. It can enrich render data and override template blocks with `sw_extends`.

```xml
<documents>
    <document-type>
        <identifier>my_warranty</identifier>
        <label>Warranty certificate</label>
        <formats>
            <format>html</format>
            <format>pdf</format>
        </formats>
    </document-type>
</documents>
```

### Business timezone for documents

(Source: `6.7.13.0`.)

Set a business timezone on the sales channel to use it for document rendering. With no setting, 6.7 may use the browser timezone on Storefront requests and uses Twig's timezone from Administration or queue jobs. In 6.8, all entry points fall back to `twig.date.timezone`, which defaults to UTC.

### Document address switches

(Source: `upgrade-guide-6.7`.)

In a document's company settings, **Display return address** controls the sender line above the customer address. **Display company address** independently controls the address below the header on the right.

### Document company information

(Source: `2026-10-shopware-shopware-release-notes`.)

Configure the seller's name, address, tax and bank details, and logo under **Settings > Basic information > Company information** per sales channel. Existing values stay in the legacy settings, which v2 reads when the new card is empty. Generation requires a name, street, postal code, city and country.

### Document file compatibility

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Document V1 and V2 can open and download each other's files. The V2 archive download also includes legacy files.

### Document formats and versioned order data

(Source: `2026-10-shopware-shopware-release-notes`.)

Configure formats per document type. One generation snapshots the order in a dedicated order version and produces separate files sharing a document number. Formats include HTML, PDF, ZUGFeRD XML and PDF with embedded ZUGFeRD XML. Invoices, cancellation invoices and credit notes offer ZUGFeRD as a format. Archives and mail attachments default to all generated formats, and Flow Builder mail actions can select specific formats. An empty sales-channel filename infix inherits the global value. Colliding filenames for formats with the same extension fail with `DOCUMENT_BASE_CONFIG_DUPLICATE_FILENAME_INFIX`.

### Document generation v2 rollout

(Source: `2026-10-shopware-shopware-release-notes`.)

Enable `DOCUMENT_GENERATION_REWORK` in 6.7 to switch Administration, Flow Builder, mail attachments, bulk edit and customer downloads to the experimental v2 pipeline. The API marked `@experimental stableVersion:v6.8.0 feature:DOCUMENT_GENERATION_REWORK` stabilizes and v2 becomes the default in 6.8. The flag and legacy implementation are slated for removal in 6.9. Legacy PHP APIs remain callable with either flag value. `Shopware\Core\Framework\Deprecation\BCChange\ExperimentalReplacement` marks legacy classes awaiting a stable replacement. The legacy Administration services and modals and the `document_type` and `document_type_translation` entities already carry 6.9 removal deprecations. V2 registers document type and format identifiers as strings in code.

### Document lifecycle events

(Source: `2026-10-shopware-shopware-release-notes`.)

Both pipelines expose Flow Builder triggers for generating or uploading an order document (`document.generation.completed`, `Shopware\Core\Checkout\DocumentV2\Event\DocumentGeneratedEvent`) and deletion (`document.generation.deleted`, `Shopware\Core\Checkout\DocumentV2\Event\DocumentDeletedEvent`). Both expose the document ID, order ID, order version ID and document number. The completion event adds `documentType` and the deletion event adds `deletedAt`.

### Document v2 extension points and namespace migration

(Source: `2026-10-shopware-shopware-release-notes`.)

Tag document types, data providers and renderers with `shopware.document_v2.type`, `shopware.document_v2.provider` and `shopware.document_v2.renderer` respectively. Register legacy and v2 integrations side by side during migration. Move integrations that listen to legacy generation events to the v2 extension points when you enable the flag. The v2 pipeline uses the existing `@Framework/documents/*.html.twig` templates and its own services in place of the legacy `document.renderer` and `document_type.renderer` services and `DocumentGenerator` decorators.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Move the document entity, definition and collection, the `DocumentBaseConfig` and `DocumentBaseConfigSalesChannel` aggregates, `DocumentRoute`, `AbstractDocumentRoute` and `ReferenceInvoiceLoader` from `Shopware\Core\Checkout\Document` to the corresponding `Shopware\Core\Checkout\DocumentV2` namespaces. Move `Document\Renderer\RenderedDocument` to `DocumentV2\Struct\RenderedDocument` under `Shopware\Core\Checkout`. Class and service aliases last through 6.8. Download route decorators must target `Shopware\Core\Checkout\DocumentV2\SalesChannel\DocumentRoute`. The rendered document API alias stays `shopware_core_checkout_document_renderer_rendered_document` until 6.9.

With `v6.9.0.0` active, constructing a deprecated document-type definition, entity or collection throws, even for empty collections. Use `document.typeName` and the v2 type registry.

### Document v2 routes, order references and creation response

(Source: `2026-10-shopware-shopware-release-notes`.)

The following Admin API routes are available with either flag value. Existing customer download URLs still select the format via `Accept` and respect the document type's customer-account visibility.

- `POST /api/_action/order/document-v2/create`
- `POST /api/_action/order/document-v2/upload`
- `POST /api/_action/order/document-v2/preview`
- `GET /api/_action/order/document-v2/{documentId}/download/{format}`
- `POST /api/_action/order/document-v2/download-archive`
- `GET /api/_action/order/document-v2/available-types`

`document.orderId` and `document.orderVersionId` are optional. Check the `order` association before accessing it.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`POST /api/_action/order/document-v2/create` returns the assigned `documentNumber`, which clients can compare with their preview.

### Merged document download names

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Order bulk edit names a merged PDF `<document_type>_<date>.pdf` for a single type and `documents_<date>.pdf` for mixed types. Downloads of the same type on the same day can share the filename.

### PDF document renderer output

(Source: `upgrade-guide-6.7`.)

Custom `AbstractDocumentRenderer` implementations must generate the final bytes and assign them with `RenderedDocument::setContent()`. Construct the document without the former HTML argument.

```php
$document = new RenderedDocument(
    $number,
    $config->buildName(),
    $operation->getFileType(),
    $config->jsonSerialize(),
);
$document->setContent($this->pdfRenderer->render($document, $html));
```

### PDF page counts with built-in fonts

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`PdfRenderer` now resolves `DOMPDF_PAGE_COUNT_PLACEHOLDER` with core PDF fonts such as Helvetica, including when a firewall prevents fetching the configured web font.

### PDF rendering security update

(Source: `6.6.10.21`.)

The PDF renderer now uses dompdf 3.1.6 to address open security advisories.

### Tax-free ZUGFeRD allowances and charges

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.24 emits allowance and charge groups for tax-free orders in ZUGFeRD documents.

### VAT display in document templates

(Source: `2026-09-shopware-shopware-release-notes-1`.)

With `v6.8.0.0` enabled, legacy document templates use the shipping-based `intraCommunityDelivery` condition to match Document V2. Test document overrides with the flag enabled, since flag-off rendering still uses the billing address and configured delivery countries.

### ZUGFeRD correction and cancellation invoices represent shipping by its effect

(Source: `6.6.10.21`.)

Refunded shipping is written as an allowance and charged return shipping as a charge. Zero-value shipping omits the delivery node.

### ZUGFeRD metadata setup

(Source: `6.7.13.0`.)

When building a `Shopware\Core\Checkout\Document\Zugferd\ZugferdDocument` manually, call `withDocumentInformation()` before adding deliveries. Delivery serialization uses that document type to apply correction-specific shipping rules.

### ZUGFeRD price base quantity

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Generated line positions now write BT-149 as 1 and BT-146 with four decimal places. This keeps the per-unit net price consistent with the line amount under EN16931 validation, including for products with a larger purchase unit.

### ZUGFeRD price customization

(Source: `upgrade-guide-6.7`.)

Move both callers and overrides of `ZugferdDocument::getPrice()` to `getPriceWithFallback()`, which is the method Core now calls.

## Carts, orders, prices and context restoration

### Cart load decorators and current cart hashes

(Source: `2026-10-shopware-shopware-release-notes`.)

Add an optional third cart argument to `AbstractCartLoadRoute::load()` overrides and forward it to the decorated route ahead of 6.8. This lets the resolver pass the already calculated cart for `GET|POST /store-api/checkout/cart`, yielding one `CartLoadedEvent` per request on that path. Resolved carts carry the current calculated hash. Use `Cart::getHash()` for comparison with `/store-api/checkout/order`.

### Cart recalculation and optional persistence

(Source: `upgrade-guide-6.7`.)

Replace `CartBehavior::isRecalculation()` checks with granular `CheckoutPermissions`, and copy permissions from the `SalesChannelContext` when creating a cart behavior. For an in-memory recalculation, set `CheckoutPermissions::SKIP_CART_PERSISTENCE` on the context or cart behavior and honor it when changing `CartVerifyPersistEvent::setShouldPersist()`.

```php
$calculatedCart = $context->withPermissions(
    [CheckoutPermissions::SKIP_CART_PERSISTENCE => true],
    fn (SalesChannelContext $sc): Cart => $cartService->recalculate($cart, $sc),
);
```

### Consumed carts and custom persisters

(Source: `2026-10-shopware-shopware-release-notes`.)

A repeat submit of an already ordered cart now returns HTTP 404 with `CHECKOUT__CART_TOKEN_NOT_FOUND` from `POST /store-api/checkout/order`. Implement `AbstractCartPersister::exists()` in custom persisters before it becomes abstract in 6.8.

### Default and selected currencies

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`SalesChannelContext::getSalesChannel()->getCurrency()` again returns the sales channel's default currency. Use `SalesChannelContext::getCurrency()` for the currency currently selected by the shopper.

### Editing orders with a shipping discount

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.24 retains delivery positions when an order with a shipping discount is edited.

### Invalid child line item quantities

(Source: `2026-10-shopware-shopware-release-notes`.)

`CartException::invalidChildQuantity()` now uses `CHECKOUT__CART_INVALID_CHILD_LINE_ITEM_QUANTITY` (`CartException::CART_INVALID_CHILD_LINE_ITEM_QUANTITY_CODE`). Update handlers that matched `CHECKOUT__CART_INVALID_LINE_ITEM_QUANTITY` for child quantities.

### Line item factories when editing orders

(Source: `2026-10-shopware-shopware-release-notes`.)

`POST /api/_action/order/{orderId}/product/{productId}` now applies `LineItemFactoryInterface` decorators through `LineItemFactoryRegistry`. Replacement and additional line items returned by cart calculation receive delivery positions too.

### Line item type on update

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Line item updates use the existing item's stored `type`. Set the intended type when adding the item.

### Payment and shipping availability for an existing order

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Pass `orderId` in the query or body of `/store-api/payment-method`, `/store-api/shipping-method` or `/store-api/checkout/gateway` for order-specific availability. Use `onlyAvailable` to filter payment or shipping methods. Availability uses the order's currency, language, customer, addresses and stored rule IDs. `POST /store-api/order/payment` validates against the same data. The availability responses bypass caching. Unknown or inaccessible orders return `CHECKOUT__ORDER_ORDER_NOT_FOUND`.

Custom read-only routes opt in with `_allowOrderRestoration`. `Shopware\Core\Checkout\Cart\Order\OrderRestorer::addRequiredAssociations()` adds the required criteria associations, and `restore()` builds the effective cart and context via `OrderConverter`. Argument resolvers use `sw-effective-sales-channel-context`, `sw-effective-context` and `sw-effective-cart` from the request while keeping the session token. Failed restoration yields `CHECKOUT__ORDER_RESTORATION_FAILED`. Update decorators of `AccountEditOrderPageLoader` and `SetPaymentOrderRoute` for the `OrderRestorer` constructor dependency.

### Primary order delivery and transaction

(Source: `upgrade-guide-6.7`.)

Use `order.primaryOrderDelivery` and `order.primaryOrderTransaction` in place of inferring the primary records from collection order. The upgrade backfills existing orders, and `OrderConverter` puts the primary delivery first for existing consumers. During conversion, the `ORIGINAL_PRIMARY_ORDER_DELIVERY` and `ORIGINAL_PRIMARY_ORDER_TRANSACTION` cart extensions expose the originally selected records for inspection only.

### Primary transaction totals after recalculation

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Order recalculation updates the primary transaction amount in the payment-changeable states `open`, `cancelled`, `reminded`, `failed`, `chargeback` and `unconfirmed`, keeping its ID and state. `OrderConverter::convertToCart()` includes the order's transactions with the primary first. `CheckoutPermissions::KEEP_ORDER_TRANSACTION` makes cart processing retain it and write back the amount and payment method on conversion to the order.

### Product cart data invalidation

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Subscribe to `ProductCartDataContextHashEvent` and add a hash part for external state used by custom product data or prices. A change to that state now causes the cart to reload its product data.

### Promotion code rate limiting

(Source: `2026-11-shopware-shopware-release-notes-1`.)

6.6.10.31 adds configurable rate limiting for promotion code submissions.

### Promotion code reuse and duplicate notices

(Source: `2026-10-shopware-shopware-release-notes`.)

Deleting an order or its promotion line item releases the individual code redeemed against that order. On the Storefront, attempting to apply a second code for the same promotion now shows `checkout.promotion-not-eligible-already-added`.

### Promotion placeholder factory

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Replace `PromotionItemBuilder::buildPlaceholderItem()` before 6.8 by creating the placeholder through `LineItemFactoryRegistry`.

```php
$lineItem = $lineItemFactoryRegistry->create([
    'type' => LineItem::PROMOTION_LINE_ITEM_TYPE,
    'referencedId' => $code,
], $salesChannelContext);
```

### Reordering from an existing order

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`POST /store-api/checkout/cart/reorder/{orderId}` adds the order's products to the cart. Subscribe to `checkout.cart.collect-reorder-line-items` to add or remove items before insertion. Storefront reorder form overrides should move custom item selection out of the deprecated hidden `lineItems` input blocks and into that extension.

### Restoring order contexts and addresses

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`OrderConverter::assembleSalesChannelContext()` uses the order's billing and delivery shipping addresses when they no longer match customer addresses. An order without a delivery falls back to the default customer shipping address. Active addresses can be `CustomerAddressEntity` objects with `order_address` IDs, and context factory options under `SalesChannelContextService::BILLING_ADDRESS` and `SHIPPING_ADDRESS` can contain those objects. Payment handlers and checkout gateway apps should account for those IDs before accessing customer addresses.

`SalesChannelContextRestorer::restoreByOrder()` delegates to the converter and re-evaluates rules. Migrate off it and `SalesChannelContextRestorerOrderCriteriaEvent` before 6.8 by loading the order and calling the converter. A missing order billing address raises `CHECKOUT__CUSTOMER_ADDRESS_NOT_FOUND`.

### Sales channel measurement units

(Source: `upgrade-guide-6.7`.)

Read measurement units from the Store API context and product responses, which use the sales channel domain's configured system. For Admin API product writes and reads, pass `sw-measurement-weight-unit` and `sw-measurement-length-unit` to choose the units. Twig can convert custom measurements using `{{ product.customFields.widthCm|sw_convert_unit(from: 'cm', to: 'inch', precision: 1) }}`, with the destination defaulting to the domain unit when omitted.

### Sales-channel rate limits for cart additions

(Source: `2026-11-shopware-shopware-release-notes-2`.)

The API cart-add limit now resolves per sales channel, including when a channel inherits the global limit. Existing counters reset once on update. For a limiter with the `system_config` policy, pass the sales channel ID to `RateLimiter::ensureAccepted()` or `RateLimiterFactory::create()` to apply the scoped limit. The optional argument becomes part of the declared signatures in 6.8.

### Savings against the regulation price

(Source: `2026-11-shopware-shopware-release-notes-2`.)

When a regulation price is present, Storefront savings and sale badges use that price as their reference. Price and badge overrides can use `isRegulationPriceSaving` in place of `isListPrice` for that case. The label uses `general.listPricePreviously` for the last-30-days price. In the calculated price returned by the Store API, `regulationPrice` now carries `discount` and `percentage` alongside `price`. Show savings only when `percentage > 0`. Use `RegulationPrice::createFromUnitPrice($unitPrice, $regulationPrice)` before its constructor becomes private in 6.8.

### Shipping price range currency

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.7.14.0 compares shipping price ranges in the default currency, including when a customer shops in another currency.

## Payment, shipping and digital products

### App manifests and payments

(Source: `upgrade-guide-6.7`.)

Validate apps against `src/Core/Framework/App/Manifest/Schema/manifest-3.0.xsd` and move prepared payment capture from `capture-url` to `pay-url`. Async app payment responses need explicit payment states. The `finalize` payload nests `queryParameters` under `requestData`, and `CheckoutGatewayRoute` always filters payment and shipping methods for availability before calling the gateway because `onlyAvailable` was removed.

### App payment method translations

(Source: `2026-10-shopware-shopware-release-notes`.)

App install and update fill languages missing a payment method name or description translation while retaining existing translations.

### App tax provider priority

(Source: `6.7.13.0`.)

The manifest seeds a tax provider's `priority` at first install. Change the installed provider's priority through merchant ordering, which now survives app updates.

### Async payment transaction transition

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Async payment integrations can leave a transaction in `unconfirmed` during payment and move it to `in_progress` during finalization.

### Digital product order quantities

(Source: `2026-10-shopware-shopware-release-notes`.)

6.7.15.1 honors the digital product's `maxPurchase` or falls back to `core.cart.maxQuantity` when it is unset. Set `maxPurchase` to `1` to enforce a one-unit limit.

### Existing-order payment eligibility and error response

(Source: `6.6.10.21`.)

A payment method can pay an existing order through the Store API only if **Allow payment change after checkout** is enabled for that method. This also applies to methods that submit payment from their own JavaScript buttons.

(Source: `6.7.13.0`.)

Clients calling `POST /store-api/order/payment` can identify a rejection based on the payment method's change eligibility by HTTP 403 with code `CHECKOUT__ORDER_PAYMENT_METHOD_NOT_CHANGEABLE`.

### Failed payment notifications

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Flow Builder now ships a flow, flow template, and mail template for `state_enter.order_transaction.state.failed`.

### Payment and shipping method identifiers

(Source: `upgrade-guide-6.7`.)

Writes require `technicalName` for payment and shipping methods. Existing methods without one receive `temporary_<method-id>` on upgrade. Set permanent identifiers for those methods in Administration or provide them from the extension.

### Plugin payment handlers

(Source: `upgrade-guide-6.7`.)

Implement `AbstractPaymentHandler` in place of the legacy async, sync, prepared, refund and recurring interfaces. Use `supports()` to opt into refunds and recurring payments, and return a redirect response from payment handling if the customer must visit the provider. Plugin handlers receive the order transaction ID, a `Context` and request data where applicable. Fetch other payment data using the transaction ID. Capture a previously validated payment through `pay()`.

### Promotion cart error helpers

(Source: `2026-10-shopware-shopware-release-notes`.)

`PromotionCartInformationTrait::addPromotionNotFoundError()` and `addPromotionNotEligibleError()` are removed in 6.8. Use `$cart->addErrors(new PromotionNotFoundError($code))` or `$cart->addErrors(new PromotionNotEligibleError($name))`.

### Shipping methods need a usable price

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Activating a method without a usable price or deleting, reassigning, or emptying its last usable `shipping_method_price` returns HTTP 400 with `active_shipping_method_without_price`. A method can still be created without prices. To remove an active method's matrix, deactivate it in an earlier request or replace the prices in one Sync API request. Store API requests with `onlyAvailable=1` omit methods with an empty matrix or with no currency values in any row.

```json
[
  { "key": "delete-prices", "entity": "shipping_method_price", "action": "delete", "payload": [{ "id": "<old-price-id>" }] },
  { "key": "write-prices", "entity": "shipping_method_price", "action": "upsert", "payload": [{
    "id": "<new-price-id>", "shippingMethodId": "<method-id>", "calculation": 1, "quantityStart": 0,
    "currencyPrice": [{ "currencyId": "<currency-id>", "net": 0, "gross": 0, "linked": false }]
  }] }
]
```

### State machine action conflicts

(Source: `2026-10-shopware-shopware-release-notes`.)

If an action from one source state has several destinations, the oldest transition wins. Conflicting writes and resolutions are deprecated. With `v6.8.0.0`, existing duplicates are removed and uniqueness is enforced. Give an extension transition its own action name when it has a different destination.

## Commercial and statutory guarantees

### Commercial and statutory guarantee labels

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Set `guaranteeMonths` to a multiple of six greater than 24 for an optional commercial durability guarantee. `GET /store-api/product/{productId}/garan-label` renders full or nested SVG labels for products with a manufacturer and complete data. Use `sw_garan_label` or `sw_garan_label_nested` for inline SVG, their data URI variants `sw_garan_label_data_uri` and `sw_garan_label_nested_uri` for email, or `sw_garan_label_duration` for the duration.

The separate statutory guarantee notice is exposed by `GET /store-api/legal-guarantee-notice` and the Twig filters `sw_legal_guarantee_notice` and `sw_legal_guarantee_notice_link`. Control it with `core.cart.showLegalGuaranteeNotice`. Only the unmodified system order confirmation template is updated automatically. Add these expressions to customized templates where the labels are needed.

```twig
{% set guaranteeLabel = nestedItem.productId|sw_garan_label_nested_uri(context) %}
{% if guaranteeLabel %}
    <img src="{{ guaranteeLabel }}" alt="Commercial durability guarantee">
{% endif %}
{{ context.languageId|sw_legal_guarantee_notice_link }}
```

### Full GARAN label access and template overrides

(Source: `2026-11-shopware-shopware-release-notes-1`.)

Customers can open the full GARAN label from the nested label.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Preserve the updated button and link markup when overriding `component_line_item_garan_label`, `buy_widget_garan_label_preview` or `buy_widget_garan_label_full`. The line-item modal uses `frontend.product.garan-label` and `storefront/component/product/garan-label-modal.html.twig`. Customize the guarantee terms link separately through `buy_widget_garan_label_terms_link`.

### GARAN duration validation

(Source: `2026-10-shopware-shopware-release-notes`.)

Writes to `product.guaranteeMonths` are now capped at 600 months and violations use `INVALID_GARAN_GUARANTEE_MONTHS`. Previously stored values above 600 months still render their labels. Correct the value before the next write to the product.

### GARAN labels in custom order mails

(Source: `2026-10-shopware-shopware-release-notes`.)

6.7.15.0 replaces SVG data URIs with inline PNG attachments. In custom templates on that version, replace `sw_garan_label_nested_uri` with `sw_garan_label_mail`. From 6.7.15.1, read `garanLabels[nestedItem.productId] ?? null` in custom HTML templates and `garanLabels[lineItem.productId] ?? null` in plain text templates. The variable is supplied when a template references it and has an `order` in its data. The filter is deprecated and unmodified default templates migrate automatically. The 6.6 releases also switch to an inline PNG in 6.6.10.28 and template data in 6.6.10.29.

### GARAN order retention, inheritance and payloads

(Source: `2026-11-shopware-shopware-release-notes-1`.)

Cart line-item payloads store the GARAN label so the order retains the label shown when the customer placed it.

(Source: `2026-09-shopware-shopware-release-notes-2`.)

In 6.6.10.26, variants can inherit the GARAN label confirmation. In 6.6.10.27, order GARAN labels resolve using the product ID linked to the line item.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Headless clients can read `order.lineItems[].payload.garanLabel` for the label shown at purchase. Fall back to the current product label when the key is absent on older orders. During an order edit, existing line items keep their values and newly added products use their current label.

### GARAN producer terms, fields and mail links

(Source: `2026-11-shopware-shopware-release-notes-1`.)

GARAN products now carry the producer's guarantee terms as an attachment.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Set `guaranteeTermsMediaId` for a PDF or `guaranteeTermsUrl` for an HTTP or HTTPS page. Both fields are inherited by variants, and unsupported URL schemes trigger `INVALID_GARAN_GUARANTEE_TERMS_URL`. In custom mail templates, link the entry's `termsUrl`, which uses the configured URL or falls back to the PDF URL. Mails referencing `garanLabels` attach the product PDFs.

```twig
{% if garanLabel.termsUrl %}<a href="{{ garanLabel.termsUrl }}">Guarantee terms</a>{% endif %}
```

### Legal guarantee notice placement

(Source: `2026-10-shopware-shopware-release-notes`.)

The checkout uses `checkout.confirmTermsTextModal` for terms and `checkout.confirmLegalGuaranteeNotice` for the separate guarantee notice. Privacy notices attached to terms-of-service forms now also display it when `core.cart.showLegalGuaranteeNotice` is enabled. In 6.7.15.1, enable `core.cart.showLegalGuaranteeNoticeInline` as well to show the full localized notice at checkout. Themes can override `page_checkout_confirm_legal_guarantee_notice_inline` and `page_checkout_confirm_legal_guarantee_notice_inline_bottom`. The inline option and privacy notice link were also backported to 6.6.10.28.

### Statutory guarantee notice on the order payment page

(Source: `2026-11-shopware-shopware-release-notes-1`.)

The Storefront order payment page now renders the legal guarantee modal.

## Customers, validation and rule evaluation

### Customer and checkout migrations

(Source: `upgrade-guide-6.7`.)

VAT ID validation is case-sensitive, including at checkout for company customers. For non-company customers it runs on entry. New custom field names and set names must be valid Twig identifiers without hyphens or dots.
The customer uses the last used payment method. Existing `customerDefaultPaymentMethod` rules migrate to `paymentMethod`, and flows using `checkout.customer.changed-payment-method` are disabled. Recreate any Direct debit transition to **In progress** using Flow Builder.
Update **Checkout > Customer > Deleted** mail templates that reference the removed `customerId`, `customerNumber`, `customerEmail`, `customerFirstName`, `customerLastName`, `customerCompany` or `customerSalutationId` event properties.

### Customer import numbering

(Source: `2026-10-shopware-shopware-release-notes`.)

Customer imports reject `customerNumber` values that fail the resolved sales channel's number range pattern and put the rows in the invalid-records file. Custom increment storages can implement `AbstractIncrementStorage::increaseToAtLeast()` to advance their state without lowering higher values.

### Customer login and missing addresses

(Source: `2026-11-shopware-shopware-release-notes-3`.)

A customer whose default address is missing can now sign in.

### Customer recovery after email changes

(Source: `upgrade-guide-6.7`.)

A successful `ChangeEmailRoute` call deletes the customer's recovery links. Request a fresh link after an email change.

### Digital product state repair

(Source: `upgrade-guide-6.7`.)

The 6.7.8.2 post-update flow repairs missing legacy `product.states` once per installation, restoring state-based rules and flows for affected items such as digital downloads.

### Filterable price definitions

(Source: `upgrade-guide-6.7`.)

Custom price definitions with filters must implement `Shopware\Core\Checkout\Cart\Price\Struct\FilterableInterface` and provide `getFilter()` for the filters to be used.

### Newsletter double opt-in

(Source: `2026-09-shopware-shopware-release-notes-2`.)

In 6.7.14.1, activating a newsletter subscription requires confirmation whenever double opt-in is configured.

### Newsletter opt-in after an email change

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Changing a customer's email address revokes their newsletter opt-in. The customer needs to opt in again at the new address.

### Newsletter route decorators

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Keep `StoreApiResponse` as the return type of `subscribeWithResponse()`, `confirmWithResponse()`, and `unsubscribeWithResponse()` in both 6.7 and 6.8. Put decorator logic in those methods for the response containing `status`, and retain the deprecated `subscribe()`, `confirm()`, and `unsubscribe()` methods returning `NoContentResponse` while supporting 6.7.

### Order age rule

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`orderDaysSincePlaced` compares `orderDate` with the current date in calendar days. For orders placed within the last 30 days, set `operator: '<='` and `daysPassed: 30`. PHP extensions can evaluate `Shopware\Core\Content\Flow\Rule\OrderDaysSincePlacedRule` in a `FlowRuleScope`.

### Product review author and rating requirements

(Source: `2026-11-shopware-shopware-release-notes-2`.)

With `v6.8.0.0` active, Store API review submissions require `points` and DAL writes require `externalUser` and `points` in the range 1–5. The destructive 6.8 migration fills missing authors with the customer's first name or an empty string, and missing ratings with `0`. Treat that sentinel as unrated in readers and supply both fields in review integrations and imports.

### Product-specific rules and non-product line items

(Source: `2026-09-shopware-shopware-release-notes-1`.)

The earlier guidance described manufacturer, category, tag, property, dimensions, stock and similar product-specific rules skipping non-product goods such as custom product options. For custom, credit and extension line items, use the restored evaluation behavior in 6.7.15.1 below.

(Source: `2026-10-shopware-shopware-release-notes`.)

6.7.15.1 restores evaluation of custom, credit and extension line items based on the data they carry. This also applies to negated rules and conditions that match all items.

### Registration address validation

(Source: `upgrade-guide-6.7`.)

The customer registration endpoint returns HTTP 400 with validation errors when billing or shipping address data has the wrong type. First and last names in customer and order addresses now support 255 characters each.

### Registration VAT ID validation

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`RegisterRoute` adds the `vatIds` constraints before emitting `framework.validation.customer.create`. A `BuildValidationEvent` subscriber can now adjust or remove `NotBlank`, `Type` and `CustomerVatIdentification` for that field.

### Rule comparison behavior

(Source: `upgrade-guide-6.7`.)

For a missing birthday and an operator other than `OPERATOR_EMPTY`, `CustomerBirthdayRule::match()` returns whether the operator is negative. An unsupported operator in `LineItemCustomFieldRule::match()` raises `RuleException::unsupportedOperator()`. Stop extending `RuleComparison` before it becomes final in 6.8, when `date()` and `datetime()` also widen `$ruleValue` to `\DateTime|string|array`.

### Rules for items without a list price

(Source: `2026-11-shopware-shopware-release-notes-2`.)

In **Item with price/list price ratio**, only **Is not equal to** and **Is empty** match a line item without a list price. Replace **Is equal to 0** with **Is empty** if the rule is meant to select items without a list price.

## Mail rendering and events

### Custom form data in mail simulations

(Source: `6.7.13.0`.)

Mail simulation supplies built-in samples for `contactFormData`, `reviewFormData` and `revocationRequestFormData`. For your own form, declare the variable as `Shopware\Core\Framework\Event\EventData\FormDataObjectType` in the flow event's `getAvailableData()` and subscribe to `Shopware\Core\Content\MailTemplate\Service\Event\MailDataSimulatorFormDataEvent`.

```php
public function provideFormData(MailDataSimulatorFormDataEvent $event): void
{
    if ($event->flowEventName === 'my_custom_form.send' && $event->variableName === 'myCustomFormData') {
        $event->setData(['field' => 'value']);
    }
}
```

### External media and mail attachments

(Source: `2026-11-shopware-shopware-release-notes-3`.)

When mail uses `mediaIds`, an item with an external URL is skipped and logged as a warning.

### Mail sent and error event context

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`MailSentEvent` and `MailErrorEvent` expose `getData()`, `getEventName()`, `getTemplateId()` and `getSalesChannelId()`. On success, use `getMessage()` and `getTemplateData()`. On error, `getMail()` returns the partially built message or `null` if construction had yet to reach it.

### Sales channel snippets in mail rendering

(Source: `2026-10-shopware-shopware-release-notes`.)

`MailService` injects the mail sales channel's translator settings during rendering. When replacing `AbstractMailService` outright, wrap rendering in `AbstractTranslator::injectSettings()` and `resetInjection()`. `FlowSendMailActionEvent` and `MailBeforeValidateEvent` listeners see the default translator settings.

### Sensitive email content in logs

(Source: `2026-11-shopware-shopware-release-notes-1`.)

Mail logs now omit sensitive email content.

### Translated mail attachments

(Source: `2026-09-shopware-shopware-release-notes-2`.)

In 6.7.14.0, reuse the same media item as an attachment in multiple language versions of a mail template.
