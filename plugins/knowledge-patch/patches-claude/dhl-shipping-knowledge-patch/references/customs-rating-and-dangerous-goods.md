# Customs, rating, and dangerous goods

## eCommerce Americas

### Product Finder rates and delivery estimates

The Product Finder response describes pricing in `rate` with `priceZone`, `amount`, `currency`, and `effectiveFrom`, and delivery estimates in `estimatedDeliveryDate` with `calculate`, `deliveryBy`, `expectedShipDate`, and `expectedTransit`.

### Product Finder shipment dates

Read `shipDate` from the Product Finder response. The `rateDate` request field is deprecated.

### Product Finder rate components and BPM

Delivery Area Surcharge is a documented rate component. BPM rates are available when explicitly requested.

### Parcel International Expedited eligibility

Parcel International Expedited uses product code `PLX` and excludes dangerous-goods shipments.

### Dangerous-goods content categories

For PLT, shipments in dangerous-goods content categories `01`–`06` and `40` are limited to Canada and Mexico. The domestic MAX product is included for categories `01` and `04`.

### International label party and item references

The international Label request supports `additionalPartyAddress` and `itemReferences` within `customsDetails` for item-level references. Use the published Item Reference Type Codes for those references.

`itemReferences` is an array of objects. Use the new `typeCode` value `PID` for a Standardized Manufacturer Product Identifier (S-PID) and the existing `MID` value for a Non-Standardized Manufacturer Product Identifier (NS-PID) (2026-09-dhl-shipping-apis-release-notes).

### Destination-specific international fields

A consignee phone number is required for Hong Kong shipments under PLT. Shipper tax ID and tax ID type are recommended for non-PLT shipments to Malaysia.

### Domestic label customs data

Only include the `customsDetails` array in a domestic Label request for APO, FPO, or DPO shipments or shipments to non-continental US locations.

### Package type and billable weight

Product Finder and Label accept `packageType` within the optional `dimension` object for billable-weight calculation. Use the allowed values in the Package Types reference.

## MyDHL Express

### Product lookup and shipment planning

Product lookup is limited to one-piece shipments. Use Rating to discover the products and value-added services available on the account before passing the selected product and services to Shipment.

### Rating response options

Rates can return dependent or mutually exclusive services, inbound and outbound sort codes, and either a quoted or a committed estimated delivery date. Shipment validates that the product and network combination is allowed on the account.

### Landed Cost inputs and tariff results

Supply the shipment values used in the estimate, such as freight and insurance, and include a manufacturer country code on each line item. Landed Cost accepts partial or absent commodity codes, can return the tariff formula, and supports the item-level tariff rate type `preferential_rate`.

### Declarable and non-declarable shipment inputs

Include `exportDeclaration` for declarable shipments and supply at least one of gross or net weight for each declaration line item. Currency and Incoterm are optional for non-declarable shipments.

### Export line item and amount validation

From 3.3.0, Shipment and Invoice require export line item descriptions of at least one character. Shipment enforces positive values for total net and gross weights, price, net and gross line-item weights, additional-charge values, import customs duty, and import taxes.

### Dangerous-goods declaration fields

For Excepted Quantities (`HH`), Shipment accepts multiple UN codes under `valueAddedServices/dangerousGoods`, and `UNCode` is optional for `HH` and content ID `E01`. Shipment supports a shipment-level custom statement, declaration package count, and custom descriptions up to 1,000 characters.

### Invoice upload timing and capacity

Use Invoice to upload data before creating a shipment, or Shipment to upload invoice data for an existing shipment. From 3.2.0, Invoice accepts up to 100 `exportDeclaration` invoices.

### Caller-calculated commercial invoice totals

To use caller-calculated amounts in Shipment or Invoice, supply all four fields in the request: `preCalculatedTotalGoodsValue`, `preCalculatedTotalInvoiceValue`, `preCalculatedLineItemTotalValue`, and `totalWithImportDutiesAndTaxes`.

### Commercial and return invoice rendering

Use `COMMERCIAL_INVOICE_P_10` or `COMMERCIAL_INVOICE_L_10` to render indicative duties and taxes, and use `RET_COM_INVOICE_A4_01` for a Global Returns Invoice. Shipment and Invoice show freight and insurance as individual charges, and Shipment evaluates the line-item taxes-paid indicator for the destination country.

### Customer roles

Shipment and Invoice accept the Ultimate Consignee and Broker roles and support the `manufacturerDetails` role.

### Manufacturer and customer line item references

For export declaration line items in Shipment and Invoice, use `SRV` for Standardized Manufacturer Product ID and `MF` for Non-standardized Manufacturer Product ID from 3.3.1. Use `CLN` for Customer Line Number from 3.2.1.

### Export declaration reference codes

Shipment and Invoice accept the following codes at the corresponding declaration level.

- At declaration level, use `TAR` (Export Tariff Concession Order), `TCO` (Import Tariff Concession Order), and `PX` (pallet total quantity packages).
- At line-item level, use `ARN` (original proof of export number), `OP` (original purchase order number), `OSC` (shipping country code for returns), `TAR`, `TCO`, `AEI` (original import declaration number), `EXN` (mode of statistics), `AFK` (bonded goods note), and `AEA` (competent authority designated code). The line-item references also support the ECCN No License Required (`NLR`) indicator.
- At either level, use `PTA` (Preferential Treatment Agreement) or `DDS` (Due Diligence Statement Reference Number).

### Multiple movement reference numbers

Shipment and Invoice accept multiple MRNs under `content/exportDeclaration/invoice/customerReferences`.

### Customs document type codes

Use these codes in the declaration-level or line-item `customsDocuments` collection.

- Shipment and Invoice accept `BLI` (Broker License), `ICD` (Internal Customs Document), `EAD` (Export Accompanying Document), and `ETD` (Export Transit Document) from 3.2.1.
- Shipment and Invoice also accept `ORD` (Organization Registration Documents) and `OEI` (Original Export Invoice). Shipment additionally documents `RGR` (Return Goods Relief), `CHA` (CHED-A), and `CP2` (CHED-PP).
- Use `PCH` (Proof of Purchase), which replaced `PPY` (Proof of Payment) in Shipment and Invoice.

### Registration number types

Shipment and Invoice support `FII` (Foreign Importer Identifier), `PEP` (Peppol ID), `FTN` (Foreign Tax Identification Number for Mexico), and `EIC` (eInvoice Carrier for Taiwan). Version 3.1.2 removed `MID`, `DLI`, `GST`, and `SUB` from the documented registration codes for both operations.

Shipment also supports `IMS`, the `CNP` shipper registration type for Brazil manifest mapping, and Singapore OVR GSTN registration and GST taxes. Use Reference Data for the Malaysia e-Invoice registration number updates.

### Egypt ACID shipment reference

Send Egypt's Advance Cargo Information Approval Number using shipment reference type `AFM`. From 3.2.2, Shipment renders this reference on the waybill and commercial invoice.

## Parcel Germany Shipping v2

### Per-parcel customs data and currency

For dutiable destinations, provide customs data for each parcel, including `customs.exportType` where required. The API exempts UK postcodes beginning with `BT` from customs data. Match freight currency to all item currencies using ISO 4217. Omitting the freight currency defaults it to EUR, and a mismatch prevents label creation.

### Customs references and item limits

Version 2.1.8 accepts an optional Movement Reference Number and up to 99 customs line items. Europaket (`V54EPAK`) permits only one goods category per parcel, identified by `hsCode`. Use `shipperCustomsRef` and `consigneeCustomsRef` from 2.1.5 for customs identifiers. From 2.1.10, a supplied shipper phone number prints on CN23 for dutiable international shipments.

### Cash on delivery

Use EUR for cash on delivery. Depending on user permissions, you may need to save the bank account in the Business Customer Portal and supply an account reference (`AccountReference`).

### International Premium

For destinations with no Economy product, `premium=false` can still yield a Premium label.
