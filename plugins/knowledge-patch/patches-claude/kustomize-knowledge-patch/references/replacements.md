# Replacements

## Copy a literal string

Since 5.7.0, set `sourceValue` on a replacement to copy a literal string into
its target fields. This example sets the existing `data.LOG_LEVEL` field
in the `app-settings` ConfigMap.

```yaml
replacements:
- sourceValue: "info"
  targets:
  - select:
      kind: ConfigMap
      name: app-settings
    fieldPaths:
    - data.LOG_LEVEL
```

## Traverse embedded YAML or JSON

Since 5.8.0, a replacement target field path can traverse YAML or JSON
stored as a string in a manifest. This example copies a hostname into the
nested `config.hostname` field of the JSON stored under the target
ConfigMap's `config.json` data key.

```yaml
replacements:
- source:
    kind: ConfigMap
    name: source-configmap
    fieldPath: data.HOSTNAME
  targets:
  - select:
      kind: ConfigMap
      name: target-configmap
    fieldPaths:
    - data.config\\.json.config.hostname
```

## Match names with a regular expression

Since 5.8.0, replacement selectors support regular expressions. Set
`name: "app-.*"` under a replacement target's `select` to match resources
whose names start with `app-`.
