# CycloneDX core authoring

## Schema selection, serialization, and BOM revisions

### JSON Schema reference implementation (cyclonedx-specification)

The CycloneDX schemas are the official interpretations of ECMA-424, and the JSON Schema is the reference implementation. Use the JSON Schema for the CycloneDX version you support as the reference when implementing a BOM reader or writer.

### JSON validation and BOM revisions (cyclonedx-1.6)

The official Draft-07 schema closes the root object and requires only `bomFormat` and `specVersion`. Set `specVersion` to `"1.6"` explicitly because the schema accepts any string there, and make the sibling `spdx.schema.json` and `jsf-0.82.schema.json` available when validating SPDX license IDs and enveloped signatures, respectively.

When supplied, `serialNumber` uses a lowercase `urn:uuid:` value. The integer `version` starts at 1 by default, increments by one when revising the same BOM, and lets consumers select the newest revision for a given serial number.

```json
{"bomFormat":"CycloneDX","specVersion":"1.6","serialNumber":"urn:uuid:3e671687-395b-41f5-a30f-a58921a69b79","version":2}
```

### Media type version parameter (cyclonedx-1.6)

Use the optional `version` parameter to identify a specific specification version, as in `application/vnd.cyclonedx+json; version=1.6` or `application/vnd.cyclonedx+xml; version=1.6`. The overview also lists `application/x.vnd.cyclonedx+protobuf` for Protocol Buffers and recognizes `*.cdx.json` and `*.cdx.xml` as alternatives to `bom.json` and `bom.xml`.

## BOM creators and lifecycle metadata

### BOM creators, component authors, and tools (cyclonedx-1.6)

Use `metadata.manufacturer` for the BOM-producing organization and `metadata.component.manufacturer` for the organization that created the subject component, replacing deprecated `metadata.manufacture`. The BOM and component each have an `authors` array of contacts, replacing the component's legacy `author` string, and the preferred `tools` object accepts `components` and `services` arrays in both BOM metadata and vulnerability records.

```json
{"metadata":{
  "manufacturer":{"name":"Inventory Team"},
  "component":{"type":"application","name":"Widget","authors":[{"name":"Lee"}]},
  "tools":{"components":[{"type":"application","name":"Inventory Scanner"}]}
}}
```

### Lifecycle metadata (cyclonedx-1.6)

Each `metadata.lifecycles` entry takes either a predefined `phase` or a custom `name` with an optional `description`. The phase enum is `design`, `pre-build`, `build`, `post-build`, `operations`, `discovery`, and `decommission`.

```json
{"metadata":{"lifecycles":[{"phase":"post-build"},{"name":"acceptance-test"}]}}
```

## Components, runtime environments, and identifiers

### Component minimum and runtime scope (cyclonedx-1.6)

Component records require only `type` and `name`, with `version` optional. Omitted `scope` means `required`, which also covers installed components blocked by configuration, while `optional` covers components unavailable to call and `excluded` covers test or other non-runtime usage.

### External runtime components and version ranges (cyclonedx-1.7)

Set `isExternal: true` for a runtime component supplied by the deployment environment. This flag is independent of `scope`, defaults to `false`, and must be false for `metadata.component`. An external component can use either a concrete `version` or a Package URL `vers:` string in `versionRange`. The schema checks the range's length, 1 to 4,096 characters, so validate the `vers:` syntax separately.

```json
{"components":[{"type":"platform","name":"Node.js","isExternal":true,
  "versionRange":"vers:npm/>=22.0.0|<23.0.0"}]}
```

### Platform components (cyclonedx-1.7)

Use component type `platform` to inventory execution environments such as interpreters, bytecode runtimes, and just-in-time compilers.

### Artifact identifiers and hash validation (cyclonedx-1.6)

`omniborId` and `swhid` are arrays of strings even for one identifier, and producers must check the respective identifier syntax. For `hashes`, use `alg` and `content` with spellings such as `SHA-256` or `BLAKE3`, and check the algorithm's digest length separately because the schema applies the same set of allowed hex lengths to every algorithm.

## Links, custom properties, and tags

### BOM-Link and local references (cyclonedx-1.6)

A BOM-Link uses `urn:cdx:<uuid>/<bom-version>` with the lowercase UUID from the target BOM's serial number and a positive revision without leading zeros. Add `#<bom-ref>` for an element in that revision, use the complete link in fields such as `externalReferences[].url`, and keep local `bom-ref` values unique throughout the BOM and clear of the reserved `urn:cdx:` prefix.

```json
{"externalReferences":[
  {"type":"bom","url":"urn:cdx:3e671687-395b-41f5-a30f-a58921a69b79/2"},
  {"type":"evidence","url":"urn:cdx:3e671687-395b-41f5-a30f-a58921a69b79/2#analysis"}
]}
```

### Typed external references (cyclonedx-1.6)

Use `source-distribution` for a source archive, `distribution` for a download location, and `distribution-intake` for the publication destination. For linked disclosure documents use `vulnerability-assertion` for a VDR, `exploitability-statement` for a VEX, and `rfc-9116` for a security.txt document.

### Repeatable custom properties (cyclonedx-1.6)

Use `properties` on objects that support it. Each entry requires a `name`, accepts an optional string `value`, and can share its name with other entries.

```json
{"properties":[{"name":"example:channel","value":"stable"},{"name":"example:channel","value":"lts"}]}
```

### Metadata on external references (cyclonedx-1.7)

An individual `externalReferences[]` entry accepts `properties` alongside its URL, type, and optional hashes. Use them for metadata about the referenced resource itself.

### Component and service tags (cyclonedx-1.7)

Use `tags` as an array of strings on a component or service to make it searchable by labels.

```json
{"services":[{"name":"Catalog","tags":["inventory"]}]}
```

## Licensing and expression details

### License choices and acknowledgements (cyclonedx-1.6)

A `licenses` array contains either `license` wrappers, whose payload each requires exactly one of `id` or `name`, or a single `expression` item. Set `acknowledgement` to `declared` or `concluded` on the license payload or expression item and put observed licenses in the component's `evidence.licenses`.

```json
{"components":[
  {"type":"library","name":"Widget","licenses":[{"expression":"MIT OR Apache-2.0","acknowledgement":"concluded"}]},
  {"type":"library","name":"Helper","licenses":[{"license":{"name":"Example License","acknowledgement":"declared"}}]}
]}
```

### Mixed licenses and expression details (cyclonedx-1.7)

A `licenses` array can mix `license` wrappers and multiple `expression` entries. An expression can carry its own `bom-ref`, commercial `licensing` data, and `properties`. Attach text or a URL for a term in the expression through `expressionDetails[]` with a required `licenseIdentifier` and optional `text`, `url`, and `bom-ref`.

```json
{"metadata":{"licenses":[
  {"license":{"name":"Documentation Terms"}},
  {"expression":"MIT OR LicenseRef-Widget","bom-ref":"license-choice",
   "expressionDetails":[{"licenseIdentifier":"LicenseRef-Widget",
                         "url":"https://example.com/licenses/widget"}]}
]}}
```

## Dependency graphs and composition coverage

### Dependency completeness and implementations (cyclonedx-1.6)

Include an explicit empty `dependsOn` array for known leaf nodes and treat omitted nodes as having unknown dependencies. Use `dependencies[].provides` for local references to specifications or other components the subject implements, which records an implementation independently of whether it is used.

```json
{"components":[
  {"type":"library","name":"Widget Library","bom-ref":"lib"},
  {"type":"data","name":"Widget Format","bom-ref":"format","data":[{"type":"definition"}]}
],"dependencies":[{"ref":"lib","dependsOn":[],"provides":["format"]},{"ref":"format","dependsOn":[]}]}
```

### Composition coverage (cyclonedx-1.6)

Use `compositions[].aggregate` to express coverage for the listed assembly, dependency, or vulnerability references, for example `unknown` or `incomplete_third_party_only`. Coverage applies to the explicitly listed references and stops at nested constituents or transitive dependencies.

```json
{"components":[{"type":"application","name":"Widget","bom-ref":"app"}],
 "compositions":[{"aggregate":"unknown","dependencies":["app"]}]}
```

## Identification evidence and annotations

### Component identification evidence (cyclonedx-1.6)

Emit `evidence.identity` as an array in 1.6 even for one field, while accepting the deprecated single-object form on input. Each identity requires `field`, each method requires `technique` and a numeric `confidence` from 0 to 1, each occurrence requires `location`, and each call-stack frame requires `module`.

```json
{"components":[{"type":"library","name":"Widget","evidence":{
  "identity":[{"field":"name","concludedValue":"Widget","methods":[{"technique":"manifest-analysis","confidence":1}]}],
  "occurrences":[{"location":"lib/widget.jar","line":0}],
  "callstack":{"frames":[{"module":"widget","function":"run"}]}
}}]}
```

### Annotation subjects and authors (cyclonedx-1.6)

An annotation requires `subjects`, `annotator`, `timestamp`, and `text`. Subjects can use local references or BOM-Link element references, and the annotator contains exactly one of `organization`, `individual`, `component`, or `service`.

```json
{"components":[{"type":"application","name":"Widget","bom-ref":"app"}],
 "annotations":[{"subjects":["app"],"annotator":{"individual":{"name":"Lee"}},
 "timestamp":"2024-04-09T12:00:00Z","text":"Inventory confirmed against release artifacts."}]}
```

## Services and data governance

### Service data flows and governance (cyclonedx-1.6)

A `services[].data` entry requires a `classification` string and a `flow` relative to the service, using `inbound`, `outbound`, `bi-directional`, or `unknown`. Optional `source` and `destination` are arrays of URI or BOM-Link element strings, and each governance entry in `owners`, `stewards`, or `custodians` holds exactly one `organization` or `contact`.

```json
{"services":[{"name":"Catalog","trustZone":"internal","x-trust-boundary":true,"data":[
  {"flow":"inbound","classification":"internal","source":["https://example.com/import"],
   "governance":{"owners":[{"organization":{"name":"Catalog Team"}}]}}
]}]}
```

## Model cards, datasets, energy, and emissions

### Model cards and dataset references (cyclonedx-1.6)

Use component type `machine-learning-model` with `modelCard.modelParameters.datasets` entries that are inline data objects or `{"ref":"..."}` objects pointing to data components through a local reference or an element BOM-Link. Component `data` is an array whose entries require a `type` such as `dataset`, `configuration`, or `definition`, and model-card `quantitativeAnalysis.performanceMetrics` encodes values and confidence bounds as strings.

```json
{"components":[
  {"type":"data","name":"Evaluation set","bom-ref":"dataset","data":[{"type":"dataset","contents":{"url":"https://example.com/evaluation.csv"}}]},
  {"type":"machine-learning-model","name":"Classifier","modelCard":{
    "modelParameters":{"datasets":[{"ref":"dataset"}],"inputs":[{"format":"string"}]},
    "quantitativeAnalysis":{"performanceMetrics":[{"type":"accuracy","value":"0.92"}]}
  }}
]}
```

### Model energy and emissions (cyclonedx-1.6)

Record measurements per lifecycle activity in `modelCard.considerations.environmentalConsiderations.energyConsumptions`, supplying `activity`, `energyProviders`, and `activityEnergyCost`. Each provider supplies its `organization`, `energySource`, and `energyProvided`, with energy expressed in `kWh` and optional `co2CostEquivalent` and `co2CostOffset` in `tCO2eq`.

```json
{"components":[{"type":"machine-learning-model","name":"Classifier","modelCard":{"considerations":{
  "environmentalConsiderations":{"energyConsumptions":[{
    "activity":"training",
    "energyProviders":[{"organization":{"name":"Example Energy"},"energySource":"wind","energyProvided":{"value":15,"unit":"kWh"}}],
    "activityEnergyCost":{"value":15,"unit":"kWh"},"co2CostEquivalent":{"value":0.001,"unit":"tCO2eq"}
  }]}
}}}]}
```
