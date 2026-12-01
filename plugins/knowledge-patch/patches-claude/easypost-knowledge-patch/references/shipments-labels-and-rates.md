# Shipments, labels, rates, and claims

## Creating, rating, and purchasing shipments

### Shipment creation and rating

Shipment inputs are fixed at creation, and sending valid `to_address`, `from_address`, and `parcel` values to `POST /v2/shipments` populates `rates` automatically. The general rating rules require `customs_info` for international destinations, including US territories, and an invalid or disabled ID in `carrier_accounts` fails the create request.

### Shipment addresses

Supply the origin and destination as existing Address IDs or inline address attributes. An omitted `return_address` defaults to `from_address`, and `buyer_address` defaults to `to_address`.

### V2 Shipping validation

Send complete parcel details with nonzero values where required. The V2 Shipping API rejects missing or zero-value parcel details and validates customs items.

### Rating errors and selected rate

Read `messages` for carrier errors encountered during rating. A purchase through another mechanism can leave `selected_rate` null, so use the presence of that field's value to identify the rate selected through the shipment purchase flow.

### Buying a rate with insurance

Send a top-level `rate` object containing the chosen rate ID to `POST /v2/shipments/:id/buy`. To add insurance at purchase, send the optional top-level `insurance` amount as a USD string.

```json
{"rate": {"id": "rate_..."}, "insurance": "249.99"}
```

### One-call label purchase

When the service level is known, set `service` and `carrier_accounts` inside the `shipment` object on `POST /v2/shipments` to create the Shipment and purchase the label in the same request.

```json
{
  "shipment": {
    "to_address": {"id": "adr_..."},
    "from_address": {"id": "adr_..."},
    "parcel": {"length": "10", "width": "8", "height": "4", "weight": "16"},
    "service": "NextDayAir",
    "carrier_accounts": ["ca_..."]
  }
}
```

## Retrieving and listing shipments

### Reference lookup

`GET /v2/shipments/:id` also accepts the caller's `reference` in the path. References can repeat, so use the generated `shp_...` ID when the lookup must identify exactly one shipment.

### Shipment list filters

By default `GET /v2/shipments` returns purchased shipments created from one month ago through the end of the current day and excludes child users. Set `purchased=false` to include unpurchased shipments and `include_children=true` to include child users, and supply both date bounds to override the one-month window implied by a lone `start_datetime` or `end_datetime`.

### Shipment list pagination

Use either `before_id` for older records or `after_id` for newer ones. The page size defaults to 20 and caps at 100, and `has_more` indicates another page.

```http
GET /v2/shipments?purchased=false&include_children=true&page_size=100&before_id=shp_...
```

## Labels, refunds, insurance, and claims

### Label format and conversion

Set `shipment.options.label_format` when creating a Shipment to override the PNG default. `GET /v2/shipments/:id/label` converts an original PNG label to `PDF`, `ZPL`, or `EPL2` and returns the Shipment with the converted URL in the corresponding `postage_label` field, such as `postage_label.label_zpl_url` for ZPL.

```http
GET /v2/shipments/shp_.../label?file_format=ZPL
```

### REST label options

REST label requests support shipment- and package-level descriptions, delivery confirmation options, and an alternate delivery address. Description length limits apply.

### Return addresses on documents

For configured shippers, labels and manifests can render the return address in place of the sender address.

### Refund status

Use `refund_status` to distinguish a submitted refund request (`submitted`) from its outcomes (`refunded` or `rejected`). The field can be null.

### Insurance defaults

New accounts no longer have an insurance option selected by default. The minimum included coverage increased from $50 to $100, a separate change from whether insurance is selected.

### Claim automation data

Add `line_items` inside the `shipment` object at creation to retain item data for carrier claim automation. Each item requires string fields `item_description` and `total_line_value` (the total in USD), and the data stays out of carrier requests and Shipment responses.

```json
{
  "line_items": [
    {"item_description": "Cotton shirt", "total_line_value": "24.99"}
  ]
}
```

### Claim submission fields

Carrier claims accept `line_items`, and insurance claim CSV uploads no longer require a label value. For applicable BuySafe mailed-check claims, `payout_recipient` is optional. BuySafe package protection claims can be filed without platform-generated evidence attachments.

## Rate rules and landed costs

### FlexRate rulesets and endpoint coverage

Use the Rate Adjustment Rulesets API to create and manage single and cumulative rulesets or duplicate an existing ruleset. Availability can be queried for parent and child accounts, and rate adjustments apply to shipment creation, rerating, stateless rating, order creation, and label purchase.

### Custom rate card details

The custom rate card admin endpoints include service type, MRC status, and geo group rate counts.

### Luma rulesets and adjusted rates

Luma has beta endpoints for creating and managing SmartRate rulesets. Adjusted rates are visible in Luma one-call-buy, promise, and buy responses.

### International SmartRate

The Precision Shipping, Rateless, and Standalone SmartRate APIs support international shipments.

### Zonos landed costs

Public Zonos endpoints support international landed cost estimates and guarantees, including customs and tax calculations. For Canada Post shipments from the US to Canada, provide Zonos credentials to enable the cross-border workflow.

### PostNord rate cards

PostNord rate card calculations use shipment weight, container number, origin and destination address information, and service level.

## USPS Ship services and labels

### USPS Ship rating and labels

SoftPack automatically selects the lower of the cubic and weight-based rates. USPS Ship aggregation accounts can generate Intelligent Mail Barcode (IMB) indicia labels, and USPS domestic labels support ZIP+4.

### USPS Ship international and shipment details

USPS Ship supports international label generation and exposes public shipment details.

## UPS services and shipment options

### UPS Ground Saver

UPS Ground Saver accepts PO Box destinations, supports delivery date calculations, and allows print-custom fields on labels.

### UPS returns

UPS supports return merchandise authorization (RMA) workflows with QR-code labels. UPS DAP also supports international returns outside the US.

### UPS Canada domestic and US territories

For shipments within Canada, available UPS services include Express, Expedited, Express Saver, and Express Early. UPS Mail Innovations shipments to US territories follow domestic customs rules.

### UPS alternate identifiers

UPS label purchases support alternate identifier mapping.

### UPS shipment options

Core UPS shipment requests support the Additional Handling Indicator and mappings for alcohol and carbon-neutral shipping. In Enterprise, the UPS shipper model exposes `POAOnFile` for Power of Attorney on File.

## FedEx services and packaging

### FedEx SmartPost REST

With REST credentials, FedEx SmartPost supports rating and buying, including multi-piece orders and service-level filtering. REST labels support print-custom text, `NO_SIGNATURE` is accepted for delivery confirmation, and unsupported dangerous goods are blocked.

### FedEx One Rate packaging

FedEx One Rate supports the FedEx Extra Small Box.

### FedEx Channel Islands shipments

FedEx supports Jersey and Guernsey addresses with customs handling for Channel Islands shipments.

## Amazon Shipping labels and lanes

### Amazon Shipping labels and UK lanes

For UK shipments, requesting signature confirmation automatically filters available rates. Shipments from Great Britain to Northern Ireland go through Windsor Framework customs validation, and labels are converted automatically if the carrier returns a different format than requested.

## Royal Mail and Parcelforce services

### Royal Mail V3 service selection

For DDP shipments, use a DDP-compatible service such as `InternationalBusinessParcelsZeroSortPriorityDDP`. The standalone ParcelForce integration was decommissioned. Royal Mail V3 supports express returns and Parcelforce services including Europriority, Global Priority, express24, express48, expressAM, and express10.

### Royal Mail V3 rating and customs

Eligible accounts support flat-rate cards, including first- and second-class cards. Multiple users can use the same Royal Mail account number, 10-digit account numbers are zero-padded, and CN22 forms use the shipment currency.

## Other carrier shipping and customs requirements

### Australia Post Safe Drop

Safe Drop is available only with Signature confirmation through the carrier-specific delivery confirmation option.

### DoorDash delivery and tracking

DoorDash shipments support signature confirmation, and shipment references map to external delivery IDs. DoorDash credential validation rejects empty `developer_id`, `key_id`, and `signing_secret` values. Tracking can still retrieve event history without credentials.

### GLS Flex Delivery

Provide a valid recipient email address to use GLS Flex Delivery. The integration validates it for this option.

### SmartKargo shipping lanes

SmartKargo validates both origin and destination countries. Use it for US domestic shipments.

### LaserShip v2 weight limit

LaserShip v2 accepts packages up to 150 lb.

### DHL Express importers and commercial invoices

DHL Express supports importer registration numbers and Importer Address ID mapping in shipment requests. It also accepts uploaded custom commercial invoices while retaining paperless trade.

### Carrier-specific customs requirements

Asendia USA blocks IOSS tax IDs, DPD UK accepts USD in customs currency validation for cross-border shipments, and OSM v2 military shipments require customs and sender information. USA Export rejects shipments without an origin ZIP code, and eBay CIP accepts tax IDs for shipments to Jersey and Guernsey.

### Canada Post commercial invoice currency

Canada Post supports selecting the commercial invoice currency and applying conversion rates to customs values.

### Gori carrier capabilities

Gori supports rating, label purchase, voiding, manifesting, and tracking, with container reference passthrough. Service levels cover Alaska, Hawaii, US territories, and military destinations.

### Tipsa international labels

The Core API supports generating international Tipsa labels and validates service levels against the shipping lane.

## Enterprise carriers, manifests, and routing

### Enterprise carrier integrations

Enterprise SDA supports rating, purchase, manifesting, and both COD and QR-code labels, while ICS Courier supports labels, rating, transit-day validation, and reference fields. DHL Post Paket supports customs documents and delivery to a PO Box, Locker, or Post Office.

### Enterprise carrier shipment fields

For Saudi Arabian shipments, Aramex supports the National Address Short Code. TForce labels can include purchase order numbers, references, and dangerous-goods indicators, and TForce manifest files support dimension units.

### Enterprise packaging defaults

Supported Enterprise carrier integrations use Carton as the default packaging type. FedEx Ground Economy packaging is supported in Enterprise.

### Enterprise manifest groups

Shipping workflows carry a Manifest Group ID, and manifest groups can have descriptions, confirmed dates, and generated documents, including for WorldEase. End of Day includes shipment group information, delivery counts, and customs consolidation with Port of Entry. Manifest output supports file download or SFTP delivery.

### Enterprise Zone Carrier configuration

Zone Carrier dimensional weight rules support volume thresholds, and configurations can load range, holiday, and time-in-transit files. Zone Carrier supports generating tracking and waybill numbers and holding shipments for release, while WorldEase does not support ship-on-hold.

### Enterprise rate shop routing

Rate Shop Groups can be cloned and can apply ShipVia rules for carrier selection, including time-specific routing logic. Rate shopping can also limit how many carrier accounts are rated.

## Enterprise packing, scanning, and documents

### Enterprise pack verification

The Shipping Dashboard can require verification of 100% of loaded contents before shipping. Scripts can supply the items to verify through `PackageDto.PackVerificationItems`.

### Enterprise scanner hooks

Set `RunOnEveryScan` to run a script on every scan. Keyboard-wedge scanners can invoke Ship, Rate, Shop, and Clear via command barcodes such as `*SHIP-GS*`, and a scan can activate a script dialog's `IsDefault` button.

### Enterprise document generation

The Document Library API can generate shipping documents, and Document Builder supports external PDFs and imports from the Document Library. Document print conditions can use table-based variables.
