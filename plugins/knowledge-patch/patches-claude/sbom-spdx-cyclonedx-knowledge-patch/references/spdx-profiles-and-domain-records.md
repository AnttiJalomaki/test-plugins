# SPDX profiles and domain records

## SPDX Lite documents, packages, and agents

### SPDX Lite document and SBOM membership (spdx-3.0.1-specification)

Populate both `element` and `rootElement` on the document and each SBOM, with at least one `software_Sbom` in the document’s `element` list and at least one `software_Package` in each SBOM’s `element` list. Use SBOMs as document roots and packages as SBOM roots where possible.

### SPDX Lite package and licensing minimums (spdx-3.0.1-specification)

Lite packages require `copyrightText`, `packageVersion`, `suppliedBy`, and at least one of `downloadLocation` and `packageUrl`, in addition to the base package requirements. For each package, create exactly one `hasConcludedLicense` and exactly one `hasDeclaredLicense` relationship, each with the package as `from` and a SimpleLicensing `AnyLicenseInfo` object as its target.

### SPDX Lite recommended collection and package metadata (spdx-3.0.1-specification)

When available, include `name`, `comment`, `dataLicense`, and `namespaceMap` on the document and `sbomType` on the SBOM. For packages, include `attributionText`, `builtTime`, `comment`, the download location and package URL, the home page, `originatedBy` agents, `releaseTime`, `supportLevel`, and `validUntilTime`, and prefer `Hash` objects for document and package `verifiedUsing` entries.

### SPDX Lite agents and creation information (spdx-3.0.1-specification)

Require a `name` on each agent, prefer a blank-node reference for its `creationInfo`, and include an `externalIdentifier` when available. Set `CreationInfo.specVersion` to a concrete supported 3.0 patch version such as `3.0.1`.

## Simple and expanded licensing

### Equivalent licensing representations (spdx-3.0.1-specification)

SimpleLicensing and ExpandedLicensing express the same licensing information in different forms, so an interchange can select either representation.

### Simple license expressions (spdx-3.0.1-json-schema)

A `simplelicensing_LicenseExpression` is an element whose expression goes in `simplelicensing_licenseExpression`, with an optional `simplelicensing_licenseListVersion` and a `simplelicensing_customIdToUri` array of `DictionaryEntry` mappings. Refer to expression elements through `hasDeclaredLicense` or `hasConcludedLicense` relationships. In `SpdxDocument.dataLicense`, supply an expression, an expanded license-info node, or a reference string. `simplelicensing_SimpleLicensingText` carries a required `simplelicensing_licenseText` and has its own element ID.

```json
{"type":"simplelicensing_LicenseExpression","spdxId":"urn:example:license","creationInfo":"_:ci",
 "simplelicensing_licenseExpression":"MIT OR LicenseRef-Widget",
 "simplelicensing_customIdToUri":[{"type":"DictionaryEntry","key":"LicenseRef-Widget",
                                   "value":"https://example.com/licenses/widget"}]}
```

### Expanded license sets and operators (spdx-3.0.1-json-schema)

Use `expandedlicensing_ConjunctiveLicenseSet` for AND and `expandedlicensing_DisjunctiveLicenseSet` for OR, each with at least two entries in `expandedlicensing_member`. Fields for general license info, such as `SpdxDocument.dataLicense`, accept the compact constants `expandedlicensing_NoneLicense` and `expandedlicensing_NoAssertionLicense`. Use `expandedlicensing_OrLaterOperator` with `expandedlicensing_subjectLicense` for a listed or custom license, and `expandedlicensing_WithAdditionOperator` with both `expandedlicensing_subjectAddition` and `expandedlicensing_subjectExtendableLicense`. `expandedlicensing_subjectExtendableLicense` can point to an or-later node. The addition can point to a listed exception or custom addition and requires `expandedlicensing_additionText` when written inline.

```json
{"type":"expandedlicensing_WithAdditionOperator","spdxId":"urn:example:with","creationInfo":"_:ci",
 "expandedlicensing_subjectExtendableLicense":{
   "type":"expandedlicensing_OrLaterOperator","spdxId":"urn:example:orlater","creationInfo":"_:ci",
   "expandedlicensing_subjectLicense":"urn:example:base-license"},
 "expandedlicensing_subjectAddition":"urn:example:exception"}
```

### Expanded license text and list versions (SPDX 3.0.1)

Both `expandedlicensing_CustomLicense` and `expandedlicensing_ListedLicense` require their text in `simplelicensing_licenseText`. Listed licenses and listed exceptions can record release history with the string fields `expandedlicensing_listVersionAdded` and `expandedlicensing_deprecatedVersion`.

```json
{"type":"expandedlicensing_CustomLicense","spdxId":"urn:example:custom-license","creationInfo":"_:ci",
 "name":"Example License","simplelicensing_licenseText":"Permission is granted to copy this file."}
```

## Build provenance and configuration

### Build provenance (spdx-3.0.1-json-schema)

A `build_Build` element requires `build_buildType` and accepts `build_buildId`, `build_buildStartTime`, and `build_buildEndTime`. Source URIs, entry points, and hashes go in the arrays `build_configSourceUri`, `build_configSourceEntrypoint`, and `build_configSourceDigest`. Encode `build_environment` and `build_parameter` as arrays of `DictionaryEntry` objects with a string `key` and optional string `value`.

```json
{"type":"build_Build","spdxId":"urn:example:build","creationInfo":"_:ci",
 "build_buildType":"https://example.com/build/types/release","build_buildId":"build-42",
 "build_configSourceUri":["https://example.com/source"],
 "build_configSourceEntrypoint":["Makefile"],
 "build_parameter":[{"type":"DictionaryEntry","key":"profile","value":"release"}]}
```

### Build identifier scope (spdx-3.0.1-model)

Assign `build_buildId` to identify the build within the developer's local scope. Use `build_buildType` for the URI identifying the type of toolchain, platform, or infrastructure used for the build.

### Build configuration digests (SPDX 3.0.1)

Each `build_configSourceDigest` entry is an inline `Hash` or a reference to one. For graph links from a build, the relationship vocabulary includes `hasInput`, `hasOutput`, and `usesTool`.

```json
{"type":"build_Build","spdxId":"urn:example:build","creationInfo":"_:ci",
 "build_buildType":"https://example.org/build/release",
 "build_configSourceDigest":[{"type":"Hash","algorithm":"sha256",
                             "hashValue":"ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"}]}
```

## AI models, datasets, and measurements

### AI packages and energy records (spdx-3.0.1-json-schema)

Use `ai_AIPackage` with the package fields and `ai_` properties. The metrics, decision thresholds, and hyperparameters in `ai_metric`, `ai_metricDecisionThreshold`, and `ai_hyperparameter` are arrays of `DictionaryEntry` objects. For `ai_autonomyType` and `ai_useSensitivePersonalInformation`, use `yes`, `no`, or `noAssertion`.

The single `ai_energyConsumption` object has separate arrays named `ai_trainingEnergyConsumption`, `ai_finetuningEnergyConsumption`, and `ai_inferenceEnergyConsumption`. Entries require an `ai_energyQuantity` number or decimal string and an `ai_energyUnit` of `kilowattHour`, `megajoule`, or `other`. For `ai_safetyRiskAssessment`, use `low`, `medium`, `serious`, or `high`.

```json
{"type":"ai_AIPackage","spdxId":"urn:example:model","creationInfo":"_:ci",
 "ai_metric":[{"type":"DictionaryEntry","key":"accuracy","value":"0.92"}],
 "ai_energyConsumption":{"type":"ai_EnergyConsumption","ai_trainingEnergyConsumption":[
   {"type":"ai_EnergyConsumptionDescription","ai_energyQuantity":15,"ai_energyUnit":"kilowattHour"}]}}
```

### Dataset packages (spdx-3.0.1-json-schema)

A `dataset_DatasetPackage` requires a nonempty `dataset_datasetType` array, with values such as `image`, `text`, `timeseries`, and `noAssertion`. The optional `dataset_datasetSize` is a nonnegative integer and `dataset_sensor` is an array of `DictionaryEntry` objects. For access and handling, `dataset_datasetAvailability` takes `clickthrough`, `directDownload`, `query`, `registration`, or `scrapingScript`, `dataset_confidentialityLevel` takes `amber`, `clear`, `green`, or `red`, and `dataset_hasSensitivePersonalInformation` takes `yes`, `no`, or `noAssertion`.

```json
{"type":"dataset_DatasetPackage","spdxId":"urn:example:data","creationInfo":"_:ci",
 "dataset_datasetType":["image","text"],"dataset_datasetAvailability":"registration",
 "dataset_hasSensitivePersonalInformation":"noAssertion"}
```

### Model and dataset descriptions (SPDX 3.0.1)

On `ai_AIPackage`, `ai_modelDataPreprocessing`, `ai_modelExplainability`, and `ai_standardCompliance` each take an array of strings. On `dataset_DatasetPackage`, `dataset_anonymizationMethodUsed`, `dataset_dataPreprocessing`, and `dataset_knownBias` also take string arrays, while `dataset_dataCollectionProcess` takes one string.

```json
{"type":"dataset_DatasetPackage","spdxId":"urn:example:dataset","creationInfo":"_:ci",
 "dataset_datasetType":["image"],"dataset_dataCollectionProcess":"Collected from volunteers.",
 "dataset_knownBias":["Most images were collected during daytime."]}
```

### Decimal strings for measurements (SPDX 3.0.1)

When serializing `ai_energyQuantity`, a CVSS `security_score`, or an EPSS probability or percentile as a string, use fixed-point notation with a digit before the decimal point, such as `"0.002"`. Scientific notation such as `2e-3` is accepted as a JSON number.

## Vulnerability assessments and VEX

### Vulnerability assessments (spdx-3.0.1-json-schema)

Represent a vulnerability as a `security_Vulnerability` element and assessments as separate relationship elements with `from`, `to`, and `relationshipType`. The `security_CvssV2VulnAssessmentRelationship`, `security_CvssV3VulnAssessmentRelationship`, and `security_CvssV4VulnAssessmentRelationship` types all require `security_score` and `security_vectorString`. The v3 and v4 classes also require `security_severity` of `critical`, `high`, `medium`, `low`, or `none`.

Use `security_EpssVulnAssessmentRelationship` with both `security_probability` and `security_percentile`. Like the CVSS score, these accept a number or a decimal string, with range checks left to the consumer. `security_SsvcVulnAssessmentRelationship` requires `security_decisionType` of `act`, `attend`, `track`, or `trackStar`, and `security_ExploitCatalogVulnAssessmentRelationship` requires `security_catalogType` of `kev` or `other`, a boolean `security_exploited`, and `security_locator`. The optional `security_assessedElement` can point to the software artifact assessed.

```json
{"type":"security_EpssVulnAssessmentRelationship","spdxId":"urn:example:epss","creationInfo":"_:ci",
 "from":"urn:example:vuln","to":["urn:example:pkg"],"relationshipType":"affects",
 "security_assessedElement":"urn:example:pkg","security_probability":0.04,"security_percentile":0.71}
```

### VEX status subclasses (spdx-3.0.1-json-schema)

Encode the status in the class name by using `security_VexAffectedVulnAssessmentRelationship`, `security_VexFixedVulnAssessmentRelationship`, `security_VexNotAffectedVulnAssessmentRelationship`, or `security_VexUnderInvestigationVulnAssessmentRelationship`. The affected class requires `security_actionStatement`. The not-affected class allows `security_impactStatement` and a `security_justificationType` such as `componentNotPresent` or `vulnerableCodeNotInExecutePath`. Supply the inherited `relationshipType` as well and check that it agrees with the status class during semantic validation.

```json
{"type":"security_VexNotAffectedVulnAssessmentRelationship","spdxId":"urn:example:vex","creationInfo":"_:ci",
 "from":"urn:example:vuln","to":["urn:example:pkg"],"relationshipType":"doesNotAffect",
 "security_justificationType":"componentNotPresent"}
```

### Vulnerability and VEX record metadata (SPDX 3.0.1)

Vulnerability records and assessment relationships each accept `security_publishedTime`, `security_modifiedTime`, and `security_withdrawnTime` for their own timeline. VEX relationships accept optional strings `security_vexVersion` and `security_statusNotes`, plus `security_actionStatementTime` for an affected assessment or `security_impactStatementTime` for a not-affected assessment.

```json
{"type":"security_VexNotAffectedVulnAssessmentRelationship","spdxId":"urn:example:vex","creationInfo":"_:ci",
 "from":"urn:example:vulnerability","to":["urn:example:app"],"relationshipType":"doesNotAffect",
 "security_vexVersion":"2","security_impactStatement":"The affected component is absent.",
 "security_impactStatementTime":"2026-12-01T12:00:00Z"}
```
