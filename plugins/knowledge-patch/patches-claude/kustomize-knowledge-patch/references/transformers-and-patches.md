# Transformers and Patch Files

## Override image volume references

Since 5.7.0, the `images` transformer updates the `image.reference` field
on image-backed volumes. This example changes a volume reference of
`registry.example.com/assets:v1` to `registry.example.com/assets:v2`.

```yaml
images:
- name: registry.example.com/assets
  newTag: v2
```

## Use placeholder patch files

Since 5.7.0, a referenced patch file containing only blank lines or YAML
comments is accepted as a no-op, so it can serve as a placeholder.

## Put multiple strategic-merge deletes in one file

A single strategic-merge patch file can contain multiple `$patch: delete`
documents without causing `kustomize build` to panic (5.7.0-update-2).

## Populate patch options programmatically

The API adds `PatchArgs` for populating patch options programmatically
(5.8.0).
