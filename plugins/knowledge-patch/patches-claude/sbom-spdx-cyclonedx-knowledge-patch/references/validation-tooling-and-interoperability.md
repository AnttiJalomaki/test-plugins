# Validation tooling and interoperability

## sbom-utility installation, builds, and desktop inspection

### Alpine Linux compatibility (sbom-utility; 2026-12-01)

The prebuilt Linux binaries link against glibc. On Alpine, install the compatibility layer if the binary fails to launch with `not found` or a missing shared-library error.

```sh
apk add gcompat
```

### Building the CLI from source (sbom-utility; 2026-12-01)

The documented CLI build requires Go 1.20.1 or later. Run `make build` from the checkout for the host binary at `release/sbom-utility`, or `make release` for the supported platform binaries named `sbom-utility-${GOOS}-${GOARCH}` in `release/`.

### Experimental desktop application (sbom-utility; 2026-12-01)

The native desktop application lives in the `gui/` subproject. It can open CycloneDX or SPDX BOMs for raw inspection and validation and display component, license, resource, and vulnerability reports.

## Offline schemas, registry entries, and validation output

### Offline schema selection in sbom-utility (conformance-and-interoperability; 2026-12-01)

`validate` selects a JSON schema from the BOM's top-level fields, using `bomFormat` and `specVersion` for CycloneDX and `SPDXID` and `spdxVersion` for SPDX. The utility lists support for CycloneDX 1.2–1.7 and SPDX 2.1–2.3 and embeds built-in schemas and their dependencies for offline validation.

```sh
sbom-utility schema list -q
sbom-utility validate -i bom.json
```

### Schema overrides and variants (conformance-and-interoperability; 2026-12-01)

Use `validate --force` with an HTTPS or `file://` URI to select an alternate schema. Use `--variant` to select a named schema for the BOM's declared format and version, and `--config-schema` to provide a registry with additional entries whose local schema paths are relative to the executable.

```sh
sbom-utility validate -i bom.json --force file:///absolute/path/bom.schema.json
sbom-utility validate -i bom.json --config-schema config.json --variant corporate
```

### Schema registry format entries (sbom-utility; 2026-12-01)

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

### Bundled schema variants (sbom-utility; 2026-12-01)

The bundled registry maps CycloneDX `specVersion` `1.6` to the v1.6.1 schema and offers a `strict` variant for CycloneDX 1.2 and 1.3. For an SPDX document declaring `SPDX-2.3`, select the bundled 2.3.1 development schema with `--variant development`.

```sh
sbom-utility validate -i bom.spdx.json --variant development
```

### Additional CycloneDX validation checks (conformance-and-interoperability; 2026-12-01)

The experimental `validate --custom checks.json` runs configured checks alongside CycloneDX schema validation. Use `isUnique` to check array item uniqueness by a named property and `hasProperties` to require named properties on selected elements, with optional regex matching on their values.

### Validation output for automation (conformance-and-interoperability; 2026-12-01)

`sbom-utility` returns exit code 0 for success, 1 for an application error, and 2 for a validation error. Use `-q` to suppress logging on stdout and `--format json` to get an array of schema errors with `type`, `field`, `context`, `description`, and `value`. The output is capped at ten errors by default, `--error-limit` changes the cap, and `--error-value=false` omits failing values.

```sh
sbom-utility validate -i - -q --format json --error-limit 25 --error-value=false < bom.json
```

## Querying, trimming, patching, and comparing BOMs

### Querying BOM fields (conformance-and-interoperability; 2026-12-01)

`query --from` takes a dot-delimited JSON path, `--select` projects comma-separated fields and defaults to all fields, and `--where` filters array entries by field regex. Results retain their object or array shape, with JSON `null` for an empty result.

```sh
sbom-utility query -i bom.json --from metadata.properties --select value --where 'name=^example:channel$' -q
```

### Trimming and normalizing JSON BOMs (conformance-and-interoperability; 2026-12-01)

Pass comma-separated property names to `trim --keys` and scope removal with `--from`, which accepts comma-separated document paths such as `metadata.component`. Both `trim` and `patch` accept `--normalize` to sort component, service, license, property, and other BOM arrays on output. Use `trim --keys="" --normalize` for sorting alone.

```sh
sbom-utility trim -i bom.json --keys=properties --from components --normalize -q -o trimmed.json
```

### JSON Patch operations (conformance-and-interoperability; 2026-12-01)

Pass an RFC 6902 document to `patch --patch-file`. The experimental command supports `add`, `replace`, `remove`, and `test`, and a failed `test` stops the command. For a BOM with a top-level `version` field, save the following as `patch.json`.

```json
[{"op":"replace","path":"/version","value":2}]
```

```sh
sbom-utility patch -i bom.json --patch-file patch.json -q -o revised.json
```

### Replaying deltas with move or copy operations (sbom-utility; 2026-12-01)

To replay a delta with `patch`, rewrite any RFC 6902 `move` operation as a removal followed by an addition, and any `copy` operation as an addition containing the copied value.

### Comparing BOM revisions (conformance-and-interoperability; 2026-12-01)

The experimental `diff` compares the base BOM from `-i` with the revised BOM from `-r` and emits a JSON Patch delta with `--format json`. Normalize both BOMs first to reduce array-order differences, and inspect deltas involving moved objects because move detection can misidentify them.

```sh
sbom-utility diff -i original.json -r revised.json --format json -q
```

## Tabular output and component reports

### JSON and tabular output formats (sbom-utility; 2026-12-01)

`query`, `trim`, and `patch` produce JSON only, and `--indent N` changes the default four spaces per level. `component list`, `resource list`, `schema list`, `vulnerability list`, and `license policy` document `txt` (the default), `csv`, and `md` as report formats.

### Filtering tabular BOM reports (conformance-and-interoperability; 2026-12-01)

The `list` subcommands accept comma-separated `--where column=regex` filters using the report's column names. Use `resource list --type service` or `--type component` to select a resource type, and filter CycloneDX vulnerability or standalone VEX reports by columns such as `analysis-state` or `analysis-justification`.

```sh
sbom-utility vulnerability list -i bom.json --where 'analysis-state=^not_affected$' --format csv -q
```

### Component and resource report fields (sbom-utility; 2026-12-01)

`component list` includes the BOM's `metadata.component` alongside listed components, and `--summary` retains counts such as `number-licenses` and `number-hashes` while dropping the `has-*` columns. An unfiltered `resource list` includes both components and services, with their kind in the `resource-type` column.

```sh
sbom-utility component list -i bom.json --summary --where 'number-licenses=^0$' --format csv -q
```

## License policy and vulnerability reports

### License policy reports (conformance-and-interoperability; 2026-12-01)

`license list` defaults to JSON CycloneDX `LicenseChoice` objects. Add `--summary` for flattened rows with resource identifiers and a `usage-policy` of `allow`, `deny`, or `needs-review` from `license.json`. Use `--config-license` to supply a policy file and `license policy` to inspect its rules.

```sh
sbom-utility license list -i bom.json --summary --format json --where 'usage-policy=^needs-review$' -q
```

### License results with missing policy mappings (sbom-utility; 2026-12-01)

A license report without `--summary` omits resource associations, while summary rows expose `bom-location` values such as `metadata.licenses`, `metadata.component`, `components`, and `services`. An unmatched license ID or name has `usage-policy` `UNDEFINED`, and a license expression with one undefined term and one concrete policy uses the more permissive result for `OR` and the stricter result for `AND`, with a warning.

```sh
sbom-utility license list -i bom.json --summary --where 'usage-policy=^UNDEFINED$' -q
```

### Inspecting license policy entries (sbom-utility; 2026-12-01)

The default license policy is embedded, and a replacement supplied with `--config-license` uses a path relative to the executable. In `license policy`, the `id` filter also accepts the older spelling `spdx-id`, and the default report includes aliases, annotations, and notes for policy entries.

```sh
sbom-utility license policy --config-license policy.json --where 'id=^MIT$' -q
```

### Vulnerability report summaries (sbom-utility; 2026-12-01)

The tabular report sorts by vulnerability ID and then creation date, both descending. With `--summary`, the report displays `id`, `cvss-severity`, `source-name`, `published`, and `description`.

```sh
sbom-utility vulnerability list -i bom.json --summary --format csv -q
```

## SPDX minimum-element checks and checker compatibility

### SPDX 3.0 conformance checks (ntia-conformance-checker 4.0.0)

`ntia-conformance-checker` accepts SPDX 3.0 documents for minimum-element conformance checks.

### Python 3.9 minimum (ntia-conformance-checker 4.0.0)

Running the checker now requires Python 3.9 or later because its SPDX 3 parser, `spdx-python-model`, requires Python 3.9 or later.

### SPDX minimum-element checks from the CLI (conformance-and-interoperability; 2026-12-01)

Install `ntia-conformance-checker` with Python 3.10 or newer. `sbomcheck` defaults to `--sbom-spec spdx2` and `--comply ntia`, supports `--skip-validation`, and checks one SBOM per SPDX 3 document. Select `print` (the default), `quiet`, `json`, or `html` with `--output` and use `--output-file` to save a report.

```sh
pip install ntia-conformance-checker
sbomcheck --sbom-spec spdx3 --comply fsct3-min --output json --output-file report.json sbom.json
```

### SPDX 2 version support (ntia-conformance-checker; 2026-12-01)

The checker's `spdx2` mode supports SPDX 2.2 and 2.3 documents.

### Browser-based checks (ntia-conformance-checker; 2026-12-01)

Run a conformance check without a local installation through the [SPDX Online Tool](https://tools.spdx.org/app/ntia_checker/).

## BSI content checks and artifact modeling

### BSI TR-03183-2 content checks (ntia-conformance-checker; 2026-12-01)

Select `--comply bsi` to check the BSI TR-03183-2 v2.1.0 content requirements. These include SHA-512 hashes for deployable components, structured component properties such as container or firmware, concluded licensing targets, and explicit dependency completeness.

```sh
sbomcheck --sbom-spec spdx3 --comply bsi sbom.json
```

### BSI artifact URIs in SPDX 3.0.1 (ntia-conformance-checker; 2026-12-01)

For a deployable artifact URI, place `binaryArtifact` in an `externalRef` entry as the external reference type. Model source code artifacts with a concrete class such as `software_File`, `software_Package`, or `software_Snippet` because `software_SoftwareArtifact` is abstract.

## Checker diagnostics, reports, and Python API

### Validation context in printed diagnostics (ntia-conformance-checker 4.0.0)

Printed validation messages now include their associated validation context. Account for the context when parsing the checker's text output.

### Missing licensing and copyright in FSCTv3 reports (ntia-conformance-checker 4.0.0)

The FSCTv3 report now lists components missing copyright text and components missing a concluded license.

### Python validation result types (ntia-conformance-checker 4.0.0)

`BaseChecker.validation_messages` is annotated as `List[ValidationMessage]`. The return annotations for `get_components_without_concluded_licenses`, `get_components_without_copyright_texts`, `get_components_without_suppliers`, and `get_components_without_versions` now account for `return_tuples`, which selects tuple results when enabled.

### SPDX conformance reports from Python and HTML (conformance-and-interoperability; 2026-12-01)

Import `SbomChecker` for a programmatic compliance result. For HTML reports, target `conformance-err` for errors, `conformance-res` for results, `conformance-mis` for components missing information, and `conformance-val` for validation details.

```python
from ntia_conformance_checker import SbomChecker

print(SbomChecker("sbom.spdx").compliant)
```

### Report suppression and quiet logging (ntia-conformance-checker; 2026-12-01)

Use `--output none` to suppress the report. The separate `-q` or `--quiet` flag limits logging to errors.

```sh
sbomcheck --output none --quiet sbom.spdx
```

### Graph diagnostics in HTML (ntia-conformance-checker; 2026-12-01)

The HTML report puts structural graph issues in a `div` with the `conformance-graph` class. Use that selector to extract or style graph diagnostics.
