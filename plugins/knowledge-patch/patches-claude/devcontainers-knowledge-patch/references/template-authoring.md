# Template Authoring

## Template layout and option substitution

### Template layout and manifest

Source: `template-authoring`.

Put `devcontainer-template.json` at the Template root and the required configuration in `.devcontainer/devcontainer.json`. The manifest's `id` must match the Template directory name and should be unique within its repository or published package. Use the `platforms` array to list supported languages and platforms.

### Option defaults and substitution

Source: `template-authoring`.

Declare `string` or `boolean` options in `devcontainer-template.json` and write defaults as strings, including `"true"` and `"false"`. For string options, use `proposals` to suggest values while allowing free-form input, or `enum` to restrict the allowed values. When applying the Template, tooling substitutes `${templateOption:<id>}` in Template file contents before copying them into the workspace.

Declare the options in `devcontainer-template.json`.

```json
{
  "options": {
    "variant": {"type": "string", "proposals": ["bookworm", "trixie"], "default": "bookworm"},
    "installTools": {"type": "boolean", "default": "false"}
  }
}
```

Reference the options in `.devcontainer/devcontainer.json`.

```json
{
  "image": "debian:${templateOption:variant}",
  "containerEnv": {"INSTALL_TOOLS": "${templateOption:installTools}"}
}
```

## Optional content when applying Templates

### Optional file and directory paths

Source: `template-authoring`.

Declare `optionalPaths` relative to the Template root so tooling can ask which files and directories to include. Use the full relative path for a file with no leading or trailing slash, and append `/*` to a directory path so excluding it omits the directory and all its descendants.

```json
{
  "optionalPaths": ["sample/README.md", ".github/*"]
}
```

### Omitting optional Template paths

Source: `cli-changelog`.

Starting in CLI 0.68.0, pass `--omit-paths` to `devcontainer templates apply` to leave out optional files or directories when applying a Template. [PR #868](https://github.com/devcontainers/cli/pull/868)

## Publishing Templates and reading metadata

### Template metadata on OCI manifests

Source: `cli-changelog`.

Starting in CLI 0.68.0, Template authors can publish metadata on the OCI manifest, and consumers can read it with `devcontainer templates metadata`. CLI 0.69.0 also caches `files` on the manifest and resolves an `optionalPaths` directory containing exactly one file to that file’s full path. [PR #865](https://github.com/devcontainers/cli/pull/865) · [PR #866](https://github.com/devcontainers/cli/pull/866) · [PR #875](https://github.com/devcontainers/cli/pull/875)

### Template release versions

Source: `template-authoring`.

Set each Template's SemVer independently in its `devcontainer-template.json`. Release tooling skips an already published exact version and updates major and minor tags according to SemVer.
