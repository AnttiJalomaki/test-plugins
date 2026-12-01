# Replacements and image transforms

## Literal replacement values

In 5.7.0, set `sourceValue` on a replacement to copy a literal string into its
target fields. This example sets the existing `data.LOG_LEVEL` field in the
`app-settings` ConfigMap.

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

## Replacement paths into embedded YAML or JSON

In 5.8.0, a replacement target field path can traverse YAML or JSON stored as a
string in a manifest. This example copies a hostname into the nested
`config.hostname` field of the JSON stored under the target ConfigMap's
`config.json` data key.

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

## Regular expressions in replacement selectors

In 5.8.0, replacement selectors support regular expressions. Set
`name: "app-.*"` under a replacement target's `select` to match resources whose
names start with `app-`.

## Image overrides for image-backed volumes

In 5.7.0, the `images` transformer updates the `image.reference` field on
image-backed volumes. This example changes a volume reference of
`registry.example.com/assets:v1` to `registry.example.com/assets:v2`.

```yaml
images:
- name: registry.example.com/assets
  newTag: v2
```
