# Schema Validation and Automation

## Check structural and semantic constraints

### JSON Schema reference implementation (`cyclonedx-specification`)

The CycloneDX schemas are the official interpretations of ECMA-424, and the JSON Schema is the reference implementation. Use the JSON Schema for the CycloneDX version you support as the reference when implementing a BOM reader or writer.

### Document and element validation minimums (`spdx-2.3-json-schema`)

The Draft-07 schema requires root `SPDXID`, `creationInfo`, `dataLicense`, `name`, and `spdxVersion`, and treats `documentNamespace` as optional. Inside `creationInfo`, supply `created` and at least one string in `creators`.

- Package items require `SPDXID`, `name`, and `downloadLocation`.
- File items require `SPDXID`, `fileName`, and a nonempty `checksums` array. The package `checksums` array is optional and may be empty.
- Snippet items require `SPDXID`, `snippetFromFile`, and a nonempty `ranges` array.

### Checks beyond the schema (`spdx-2.3-json-schema`)

Modeled objects reject extra keys, while items in `files[].artifactOfs` are open objects. Check namespace presence, identifier syntax and uniqueness, reference resolution, timestamp syntax, license expressions, and file membership when `filesAnalyzed` is false separately from schema validation.

### Structural validation limits (`spdx-3.0.1-json-schema`)

The schema accepts an empty `@graph`, duplicate IDs, unresolved references, and a `SpdxDocument` with only its type, ID, and creation info. Check document and profile requirements, ID uniqueness, reference targets, and URI validity separately. The IRI check chiefly requires a colon with text on each side and excludes the blank-node prefix `_:`, while fields such as `software_downloadLocation` and `externalSpdxId` use a plain string check.

Use UTC timestamps with whole seconds and a literal `Z` for `created`, relationship times, and other modeled timestamp fields. Calendar validity needs its own check, and `specVersion` and `simplelicensing_licenseListVersion` are checked against SemVer syntax, so verify their intended versions separately.

### JSON-LD names and array cardinality (`spdx-3.0.1-model`)

Use the lowercase defining profile as the prefix for classes and properties, as in `expandedlicensing_CustomLicense` and `dataset_datasetType`, and leave Core terms such as `Person` unprefixed. Use a JSON array for any property that allows multiple values, even when supplying one value.

### Decimal strings for measurements (SPDX 3.0.1; `3.0.1`)

When serializing `ai_energyQuantity`, a CVSS `security_score`, or an EPSS probability or percentile as a string, use fixed-point notation with a digit before the decimal point, such as `"0.002"`. Scientific notation such as `2e-3` is accepted as a JSON number.

### Duplicate keys in the schema (SPDX 3.0.1; `3.0.1`)

The schema repeats the `extension` property and its `prop_Element_extension` definition with identical values. If a strict JSON loader rejects duplicate keys, keep one copy of each in the local schema used for validation.

## Carry custom properties and extensions

### Repeatable custom properties (`cyclonedx-1.6`)

Use `properties` on objects that support it. Each entry requires a `name`, accepts an optional string `value`, and can share its name with other entries.

```json
{"properties":[{"name":"example:channel","value":"stable"},{"name":"example:channel","value":"lts"}]}
```

### Inline extensions and CycloneDX properties (`spdx-3.0.1-json-schema`)

Root objects and graph nodes reject unknown fields. Put custom extension fields in an inline `extension` object with an IRI-valued `type`, since a direct graph node must match a class accepted by the schema. For `extension_CdxPropertiesExtension`, emit a nonempty `extension_cdxProperty` array of `extension_CdxPropertyEntry` objects, each with a required `extension_cdxPropName` and optional string `extension_cdxPropValue`. Validate this payload separately when reading an inline extension, where the broader schema branch can accept malformed entries.

```json
{"type":"software_Package","spdxId":"urn:example:pkg","creationInfo":"_:ci",
 "extension":[{"type":"extension_CdxPropertiesExtension","extension_cdxProperty":[
   {"type":"extension_CdxPropertyEntry","extension_cdxPropName":"example:channel",
    "extension_cdxPropValue":"stable"}]}]}
```

## Validate SPDX JSON-LD from the CLI or editor

### Structural validation commands (`spdx-3.0.1-model`)

Use the versioned 3.0.1 schema with either the `ajv-cli` package and a local schema file or `check-jsonschema` and the schema URL directly.

```sh
wget -O spdx-3-schema.json https://spdx.org/schema/3.0.1/spdx-json-schema.json
ajv validate --spec=draft2020 -s spdx-3-schema.json -d inventory.jsonld
```

```sh
check-jsonschema --schemafile https://spdx.org/schema/3.0.1/spdx-json-schema.json inventory.jsonld
```

### Semantic validation with SHACL (`spdx-3.0.1-model`)

Pass the 3.0.1 Turtle model to pySHACL as both the shapes graph and the ontology graph. Verify external SPDX IDs manually when pySHACL flags them, since it treats references described by `SpdxDocument.import` as unresolved.

```sh
pyshacl \
  --shacl https://spdx.org/rdf/3.0.1/spdx-model.ttl \
  --ont-graph https://spdx.org/rdf/3.0.1/spdx-model.ttl \
  inventory.jsonld
```

### Schema validation while editing (`spdx-3.0.1-model`)

With JSON validation enabled in Visual Studio Code, associate your SPDX JSON filenames with the 3.0.1 schema in `settings.json`.

```json
{
  "json.schemas": [
    {
      "fileMatch": ["*.spdx3.json"],
      "url": "https://spdx.org/schema/3.0.1/spdx-json-schema.json"
    }
  ]
}
```

## Install and build sbom-utility

### Alpine Linux compatibility (`sbom-utility`)

The prebuilt Linux binaries link against glibc. On Alpine, install the compatibility layer if the binary fails to launch with `not found` or a missing shared-library error.

```sh
apk add gcompat
```

### Building the CLI from source (`sbom-utility`)

The documented CLI build requires Go 1.20.1 or later. Run `make build` from the checkout for the host binary at `release/sbom-utility`, or `make release` for the supported platform binaries named `sbom-utility-${GOOS}-${GOARCH}` in `release/`.

### Experimental desktop application (`sbom-utility`)

The native desktop application lives in the `gui/` subproject. It can open CycloneDX or SPDX BOMs for raw inspection and validation and display component, license, resource, and vulnerability reports.

## Select schemas and registry variants in sbom-utility

### Offline schema selection in sbom-utility (`conformance-and-interoperability`)

`validate` selects a JSON schema from the BOM's top-level fields, using `bomFormat` and `specVersion` for CycloneDX and `SPDXID` and `spdxVersion` for SPDX. The utility lists support for CycloneDX 1.2–1.7 and SPDX 2.1–2.3 and embeds built-in schemas and their dependencies for offline validation.

```sh
sbom-utility schema list -q
sbom-utility validate -i bom.json
```

### Schema registry format entries (`sbom-utility`)

A format entry uses `propertyKeyFormat` and `propertyValueFormat` to match a top-level JSON field and its literal value. The field named by `propertyKeyVersion` supplies the version to look up in the entry's `schemas` array.

```json
{
  "canonicalName": "SPDX",
  "propertyKeyFormat": "SPDXID",
  "propertyValueFormat": "SPDXRef-DOCUMENT",
  "propertyKeyVersion": "spdxVersion",
  "schemas": [
    {
      "version": "SPDX-2.3",
      "variant": "",
      "name": "SPDX v2.3",
      "file": "schema/spdx/2.3/spdx-schema.json",
      "development": "https://github.com/spdx/spdx-spec/blob/development/v2.3/schemas/spdx-schema.json",
      "url": "https://raw.githubusercontent.com/spdx/spdx-spec/development/v2.3/schemas/spdx-schema.json",
      "default": true
    }
  ]
}
```

### Schema overrides and variants (`conformance-and-interoperability`)

Use `validate --force` with an HTTPS or `file://` URI to select an alternate schema. Use `--variant` to select a named schema for the BOM's declared format and version, and `--config-schema` to provide a registry with additional entries whose local schema paths are relative to the executable.

```sh
sbom-utility validate -i bom.json --force file:///absolute/path/bom.schema.json
sbom-utility validate -i bom.json --config-schema config.json --variant corporate
```

### Bundled schema variants (`sbom-utility`)

The bundled registry maps CycloneDX `specVersion` `1.6` to the v1.6.1 schema and offers a `strict` variant for CycloneDX 1.2 and 1.3. For an SPDX document declaring `SPDX-2.3`, select the bundled 2.3.1 development schema with `--variant development`.

```sh
sbom-utility validate -i bom.spdx.json --variant development
```

## Automate sbom-utility validation

### Additional CycloneDX validation checks (`conformance-and-interoperability`)

The experimental `validate --custom checks.json` runs configured checks alongside CycloneDX schema validation. Use `isUnique` to check array item uniqueness by a named property and `hasProperties` to require named properties on selected elements, with optional regex matching on their values.

### Validation output for automation (`conformance-and-interoperability`)

`sbom-utility` returns exit code 0 for success, 1 for an application error, and 2 for a validation error. Use `-q` to suppress logging on stdout and `--format json` to get an array of schema errors with `type`, `field`, `context`, `description`, and `value`. The output is capped at ten errors by default, `--error-limit` changes the cap, and `--error-value=false` omits failing values.

```sh
sbom-utility validate -i - -q --format json --error-limit 25 --error-value=false < bom.json
```

## Normalize, patch, and compare BOMs with sbom-utility

### Trimming and normalizing JSON BOMs (`conformance-and-interoperability`)

Pass comma-separated property names to `trim --keys` and scope removal with `--from`, which accepts comma-separated document paths such as `metadata.component`. Both `trim` and `patch` accept `--normalize` to sort component, service, license, property, and other BOM arrays on output. Use `trim --keys="" --normalize` for sorting alone.

```sh
sbom-utility trim -i bom.json --keys=properties --from components --normalize -q -o trimmed.json
```

### JSON Patch operations (`conformance-and-interoperability`)

Pass an RFC 6902 document to `patch --patch-file`. The experimental command supports `add`, `replace`, `remove`, and `test`, and a failed `test` stops the command. For a BOM with a top-level `version` field, save the following as `patch.json`.

```json
[{"op":"replace","path":"/version","value":2}]
```

```sh
sbom-utility patch -i bom.json --patch-file patch.json -q -o revised.json
```

### Comparing BOM revisions (`conformance-and-interoperability`)

The experimental `diff` compares the base BOM from `-i` with the revised BOM from `-r` and emits a JSON Patch delta with `--format json`. Normalize both BOMs first to reduce array-order differences, and inspect deltas involving moved objects because move detection can misidentify them.

```sh
sbom-utility diff -i original.json -r revised.json --format json -q
```

### Replaying deltas with move or copy operations (`sbom-utility`)

To replay a delta with `patch`, rewrite any RFC 6902 `move` operation as a removal followed by an addition, and any `copy` operation as an addition containing the copied value.

## Query and filter sbom-utility reports

### JSON and tabular output formats (`sbom-utility`)

`query`, `trim`, and `patch` produce JSON only, and `--indent N` changes the default four spaces per level. `component list`, `resource list`, `schema list`, `vulnerability list`, and `license policy` document `txt` (the default), `csv`, and `md` as report formats.

### Querying BOM fields (`conformance-and-interoperability`)

`query --from` takes a dot-delimited JSON path, `--select` projects comma-separated fields and defaults to all fields, and `--where` filters array entries by field regex. Results retain their object or array shape, with JSON `null` for an empty result.

```sh
sbom-utility query -i bom.json --from metadata.properties --select value --where 'name=^example:channel$' -q
```

### Filtering tabular BOM reports (`conformance-and-interoperability`)

The `list` subcommands accept comma-separated `--where column=regex` filters using the report's column names. Use `resource list --type service` or `--type component` to select a resource type, and filter CycloneDX vulnerability or standalone VEX reports by columns such as `analysis-state` or `analysis-justification`.

```sh
sbom-utility vulnerability list -i bom.json --where 'analysis-state=^not_affected$' --format csv -q
```

### Component and resource report fields (`sbom-utility`)

`component list` includes the BOM's `metadata.component` alongside listed components, and `--summary` retains counts such as `number-licenses` and `number-hashes` while dropping the `has-*` columns. An unfiltered `resource list` includes both components and services, with their kind in the `resource-type` column.

```sh
sbom-utility component list -i bom.json --summary --where 'number-licenses=^0$' --format csv -q
```

## Run ntia-conformance-checker

### SPDX 3.0 conformance checks (ntia-conformance-checker `4.0.0`)

`ntia-conformance-checker` accepts SPDX 3.0 documents for minimum-element conformance checks.

### Python 3.9 minimum (ntia-conformance-checker `4.0.0`)

Running the checker now requires Python 3.9 or later because its SPDX 3 parser, `spdx-python-model`, requires Python 3.9 or later.

### SPDX minimum-element checks from the CLI (`conformance-and-interoperability`)

Install `ntia-conformance-checker` with Python 3.10 or newer. `sbomcheck` defaults to `--sbom-spec spdx2` and `--comply ntia`, supports `--skip-validation`, and checks one SBOM per SPDX 3 document. Select `print` (the default), `quiet`, `json`, or `html` with `--output` and use `--output-file` to save a report.

```sh
pip install ntia-conformance-checker
sbomcheck --sbom-spec spdx3 --comply fsct3-min --output json --output-file report.json sbom.json
```

### SPDX 2 version support (`ntia-conformance-checker`)

The checker's `spdx2` mode supports SPDX 2.2 and 2.3 documents.

### BSI TR-03183-2 content checks (`ntia-conformance-checker`)

Select `--comply bsi` to check the BSI TR-03183-2 v2.1.0 content requirements. These include SHA-512 hashes for deployable components, structured component properties such as container or firmware, concluded licensing targets, and explicit dependency completeness.

```sh
sbomcheck --sbom-spec spdx3 --comply bsi sbom.json
```

### BSI artifact URIs in SPDX 3.0.1 (`ntia-conformance-checker`)

For a deployable artifact URI, place `binaryArtifact` in an `externalRef` entry as the external reference type. Model source code artifacts with a concrete class such as `software_File`, `software_Package`, or `software_Snippet` because `software_SoftwareArtifact` is abstract.

### Report suppression and quiet logging (`ntia-conformance-checker`)

Use `--output none` to suppress the report. The separate `-q` or `--quiet` flag limits logging to errors.

```sh
sbomcheck --output none --quiet sbom.spdx
```

### Browser-based checks (`ntia-conformance-checker`)

Run a conformance check without a local installation through the [SPDX Online Tool](https://tools.spdx.org/app/ntia_checker/).

## Consume ntia-conformance-checker diagnostics and APIs

### Validation context in printed diagnostics (ntia-conformance-checker `4.0.0`)

Printed validation messages now include their associated validation context. Account for the context when parsing the checker's text output.

### Missing licensing and copyright in FSCTv3 reports (ntia-conformance-checker `4.0.0`)

The FSCTv3 report now lists components missing copyright text and components missing a concluded license.

### Python validation result types (ntia-conformance-checker `4.0.0`)

`BaseChecker.validation_messages` is annotated as `List[ValidationMessage]`. The return annotations for `get_components_without_concluded_licenses`, `get_components_without_copyright_texts`, `get_components_without_suppliers`, and `get_components_without_versions` now account for `return_tuples`, which selects tuple results when enabled.

### SPDX conformance reports from Python and HTML (`conformance-and-interoperability`)

Import `SbomChecker` for a programmatic compliance result. For HTML reports, target `conformance-err` for errors, `conformance-res` for results, `conformance-mis` for components missing information, and `conformance-val` for validation details.

```python
from ntia_conformance_checker import SbomChecker

print(SbomChecker("sbom.spdx").compliant)
```

### Graph diagnostics in HTML (`ntia-conformance-checker`)

The HTML report puts structural graph issues in a `div` with the `conformance-graph` class. Use that selector to extract or style graph diagnostics.
