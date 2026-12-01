# Profiles, Standards, and Specialized Data

## Implement profile conformance and SPDX Lite

### Tool conformance by profile (`spdx-3.0.1-specification`)

To claim conformance at a profile, a tool must support both import and export in at least one defined SPDX serialization, including the data required by that profile. A tool can claim Lite without separate Software or Licensing compliance, even though Lite uses classes from both.

### Collection profile default (`spdx-3.0.1-model`)

Every collection must conform to Core regardless of its declared profiles. When `profileConformance` is omitted, assume `core`.

### SPDX Lite document and SBOM membership (`spdx-3.0.1-specification`)

Populate both `element` and `rootElement` on the document and each SBOM, with at least one `software_Sbom` in the document’s `element` list and at least one `software_Package` in each SBOM’s `element` list. Use SBOMs as document roots and packages as SBOM roots where possible.

### SPDX Lite package and licensing minimums (`spdx-3.0.1-specification`)

Lite packages require `copyrightText`, `packageVersion`, `suppliedBy`, and at least one of `downloadLocation` and `packageUrl`, in addition to the base package requirements. For each package, create exactly one `hasConcludedLicense` and exactly one `hasDeclaredLicense` relationship, each with the package as `from` and a SimpleLicensing `AnyLicenseInfo` object as its target.

### SPDX Lite recommended collection and package metadata (`spdx-3.0.1-specification`)

When available, include `name`, `comment`, `dataLicense`, and `namespaceMap` on the document and `sbomType` on the SBOM. For packages, include `attributionText`, `builtTime`, `comment`, the download location and package URL, the home page, `originatedBy` agents, `releaseTime`, `supportLevel`, and `validUntilTime`, and prefer `Hash` objects for document and package `verifiedUsing` entries.

### SPDX Lite agents and creation information (`spdx-3.0.1-specification`)

Require a `name` on each agent, prefer a blank-node reference for its `creationInfo`, and include an `externalIdentifier` when available. Set `CreationInfo.specVersion` to a concrete supported 3.0 patch version such as `3.0.1`.

## Map standards and retain compliance evidence

### Standards, claims, and attestations (`cyclonedx-1.6`)

Put reusable standards in top-level `definitions.standards`, use the published requirement code in `identifier`, and join requirement hierarchies or levels with the local `bom-ref` values in `parent` or `levels[].requirements`. In `declarations`, an attestation names its assessor and maps requirement references to claims or counterclaims, claims point to targets and supporting evidence, and optional conformance and confidence scores each range from 0 to 1.

```json
{
  "definitions":{"standards":[{"name":"Release Policy","requirements":[
    {"bom-ref":"req","identifier":"1.1","text":"Retain a release test record."}
  ],"levels":[{"identifier":"basic","requirements":["req"]}]}]},
  "declarations":{
    "targets":{"components":[{"type":"application","name":"Widget","bom-ref":"app"}]},
    "assessors":[{"bom-ref":"reviewer","thirdParty":false,"organization":{"name":"Release Team"}}],
    "evidence":[{"bom-ref":"record","description":"Release test record"}],
    "claims":[{"bom-ref":"claim","target":"app","predicate":"Release test record retained","evidence":["record"]}],
    "attestations":[{"assessor":"reviewer","map":[{"requirement":"req","claims":["claim"],"conformance":{"score":1}}]}]
  }
}
```

### OpenCRE requirement mappings (`cyclonedx-1.7`)

Put Common Requirements Enumeration identifiers in `definitions.standards[].requirements[].openCre`. The array takes strings in the form `CRE:<digits>-<digits>`.

```json
{"definitions":{"standards":[{"name":"Release Policy","requirements":[
  {"identifier":"1.1","openCre":["CRE:764-507"]}
]}]}}
```

### Compliance affirmations (`cyclonedx-1.6`)

Use `declarations.affirmation` for a statement covering all declarations and its authorized signatories. Each signatory must satisfy exactly one of the schema's branches, an enveloped JSF `signature` or the pair `organization` and `externalReference`.

```json
{"declarations":{"affirmation":{"statement":"Accepted for release","signatories":[
  {"name":"Lee","organization":{"name":"Release Team"},
   "externalReference":{"type":"digital-signature","url":"https://example.com/release.sig"}}
]}}}
```

### Compliance evidence records (`cyclonedx-1.7-update-2`)

In `declarations.evidence[]`, put an embedded artifact in `data[].contents.attachment` or link it with `data[].contents.url`, and use `propertyName` for a name from the CycloneDX Property Taxonomy. Use `created` and `expires` to record when the evidence was produced and when it ceases to be valid, and identify its `author` and `reviewer` with organizational contact objects.

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.7",
  "declarations": {"evidence": [{
    "bom-ref": "test-report",
    "expires": "2027-01-01T00:00:00Z",
    "reviewer": {"name": "Lee"},
    "data": [{"contents": {"url": "https://example.com/release-tests.json"}}]
  }]}
}
```

### Counter-evidence and mitigation references (`cyclonedx-1.7-update-2`)

Use `declarations.claims[].counterEvidence` and `declarations.claims[].mitigationStrategies` for arrays of local references to evidence records. For mitigations specific to an attestation’s conformance assessment, put the references in `declarations.attestations[].map[].conformance.mitigationStrategies`.

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.7",
  "declarations": {
    "targets": {"organizations": [{"bom-ref": "team", "name": "Release Team"}]},
    "evidence": [
      {"bom-ref": "late-review", "description": "One review was completed after release."},
      {"bom-ref": "review-gate", "description": "The release pipeline now requires a completed review."}
    ],
    "claims": [{
      "target": "team",
      "predicate": "The team completes reviews before release.",
      "counterEvidence": ["late-review"],
      "mitigationStrategies": ["review-gate"]
    }]
  }
}
```

### Declaration validation limits (`cyclonedx-1.7-update-2`)

The JSON schema accepts empty objects for assessors, attestations, attestation map entries, claims, and evidence. It checks declaration reference strings for nonzero length, so verify that each resolves to the intended `bom-ref` within the BOM.

### Declaration signatures (`cyclonedx-1.7-update-2`)

Use an enveloped JSON Signature Format signature in `declarations.signature` to sign the declaration set. The `attestations[]`, `claims[]`, `evidence[]`, and `affirmation` objects each also accept their own `signature`.

## Describe services, models, and datasets

### Service data flows and governance (`cyclonedx-1.6`)

A `services[].data` entry requires a `classification` string and a `flow` relative to the service, using `inbound`, `outbound`, `bi-directional`, or `unknown`. Optional `source` and `destination` are arrays of URI or BOM-Link element strings, and each governance entry in `owners`, `stewards`, or `custodians` holds exactly one `organization` or `contact`.

```json
{"services":[{"name":"Catalog","trustZone":"internal","x-trust-boundary":true,"data":[
  {"flow":"inbound","classification":"internal","source":["https://example.com/import"],
   "governance":{"owners":[{"organization":{"name":"Catalog Team"}}]}}
]}]}
```

### Model cards and dataset references (`cyclonedx-1.6`)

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

### Model energy and emissions (`cyclonedx-1.6`)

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

### AI packages and energy records (`spdx-3.0.1-json-schema`)

Use `ai_AIPackage` with the package fields and `ai_` properties. The metrics, decision thresholds, and hyperparameters in `ai_metric`, `ai_metricDecisionThreshold`, and `ai_hyperparameter` are arrays of `DictionaryEntry` objects. For `ai_autonomyType` and `ai_useSensitivePersonalInformation`, use `yes`, `no`, or `noAssertion`.

The single `ai_energyConsumption` object has separate arrays named `ai_trainingEnergyConsumption`, `ai_finetuningEnergyConsumption`, and `ai_inferenceEnergyConsumption`. Entries require an `ai_energyQuantity` number or decimal string and an `ai_energyUnit` of `kilowattHour`, `megajoule`, or `other`. For `ai_safetyRiskAssessment`, use `low`, `medium`, `serious`, or `high`.

```json
{"type":"ai_AIPackage","spdxId":"urn:example:model","creationInfo":"_:ci",
 "ai_metric":[{"type":"DictionaryEntry","key":"accuracy","value":"0.92"}],
 "ai_energyConsumption":{"type":"ai_EnergyConsumption","ai_trainingEnergyConsumption":[
   {"type":"ai_EnergyConsumptionDescription","ai_energyQuantity":15,"ai_energyUnit":"kilowattHour"}]}}
```

### Dataset packages (`spdx-3.0.1-json-schema`)

A `dataset_DatasetPackage` requires a nonempty `dataset_datasetType` array, with values such as `image`, `text`, `timeseries`, and `noAssertion`. The optional `dataset_datasetSize` is a nonnegative integer and `dataset_sensor` is an array of `DictionaryEntry` objects. For access and handling, `dataset_datasetAvailability` takes `clickthrough`, `directDownload`, `query`, `registration`, or `scrapingScript`, `dataset_confidentialityLevel` takes `amber`, `clear`, `green`, or `red`, and `dataset_hasSensitivePersonalInformation` takes `yes`, `no`, or `noAssertion`.

```json
{"type":"dataset_DatasetPackage","spdxId":"urn:example:data","creationInfo":"_:ci",
 "dataset_datasetType":["image","text"],"dataset_datasetAvailability":"registration",
 "dataset_hasSensitivePersonalInformation":"noAssertion"}
```

### Model and dataset descriptions (SPDX 3.0.1; `3.0.1`)

On `ai_AIPackage`, `ai_modelDataPreprocessing`, `ai_modelExplainability`, and `ai_standardCompliance` each take an array of strings. On `dataset_DatasetPackage`, `dataset_anonymizationMethodUsed`, `dataset_dataPreprocessing`, and `dataset_knownBias` also take string arrays, while `dataset_dataCollectionProcess` takes one string.

```json
{"type":"dataset_DatasetPackage","spdxId":"urn:example:dataset","creationInfo":"_:ci",
 "dataset_datasetType":["image"],"dataset_dataCollectionProcess":"Collected from volunteers.",
 "dataset_knownBias":["Most images were collected during daytime."]}
```

## Record patents and distribution constraints

### Patent inventories and assertions (`cyclonedx-1.7`)

Put patents and families in `definitions.patents`. A patent requires `patentNumber`, a two-letter uppercase `jurisdiction`, and `patentLegalStatus`. A family requires `familyId` and can list local patent references in `members`. If either object supplies `priorityApplication`, include `applicationNumber`, `jurisdiction`, and `filingDate`.

On a component or service, each `patentAssertions` entry requires an `assertionType` such as `ownership`, `license`, `third-party-claim`, or `non-assertion` and an `asserter` (an inline organization or contact, or its local reference). Use `patentRefs` for the referenced patent or family IDs. For an inline `asserter`, include a distinguishing field such as an organization's `url` array or a contact's `email` so the object matches exactly one schema branch. For external material, use reference types `patent`, `patent-family`, and `patent-assertion`.

```json
{"metadata":{"supplier":{"bom-ref":"supplier","name":"Example Supply"}},
 "definitions":{"patents":[
   {"bom-ref":"patent-1","patentNumber":"US987654321","jurisdiction":"US","patentLegalStatus":"granted"},
   {"bom-ref":"family-1","familyId":"family-001","members":["patent-1"]}
 ]},
 "components":[{"type":"library","name":"Widget","patentAssertions":[
   {"assertionType":"license","asserter":"supplier","patentRefs":["family-1"]}
 ]}]}
```

### Traffic Light Protocol distribution constraints (`cyclonedx-1.7`)

Set `metadata.distributionConstraints.tlp` to communicate sharing rules for the described data. The default is `CLEAR` and the other values are `GREEN`, `AMBER`, `AMBER_AND_STRICT`, and `RED`. `AMBER` permits need-to-know sharing with clients and within the organization, while `AMBER_AND_STRICT` limits it to the organization.

```json
{"metadata":{"distributionConstraints":{"tlp":"AMBER_AND_STRICT"}}}
```
