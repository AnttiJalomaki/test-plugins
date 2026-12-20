---
name: shadcn-ui-knowledge-patch
description: Use for shadcn/ui project setup, presets, component bases, Tailwind and component migrations, registry workflows, and programmatic APIs.
---

# shadcn/ui knowledge patch

## References

- [Component Bases and Content](references/component-bases-and-content.md) covers component bases and styles, Toast, Questionnaire, Typeset, and scripted chats.
- [Programmatic APIs](references/programmatic-apis.md) covers registry functions and schemas, MCP, and preset codes.
- [Projects, CLI, and Presets](references/projects-cli-and-presets.md) covers project setup, preset changes, project inspection, and component documentation.
- [Registry Authoring](references/registry-authoring.md) covers source manifests, GitHub publishing, dependencies, install targets, fonts, and search responses.
- [Registry Consumption](references/registry-consumption.md) covers namespaces, authentication, discovery, and install previews.
- [Upgrade and Styling](references/upgrade-and-styling.md) covers Tailwind v4, `cn`, component migrations, and shared Tailwind utilities.

## Compatibility changes and deprecations

- [Deprecated registry functions and their replacements](references/programmatic-apis.md#programmatic-registry-functions)
- [Zod 4 registry schemas and guidance for Zod 3 projects](references/programmatic-apis.md#zod-4-registry-schemas)
- [MCP protocol and server API changes](references/programmatic-apis.md#mcp-protocol-and-server-api)
- [Tailwind v4 registry theme tokens and the deprecated `tailwind` field](references/registry-authoring.md#tailwind-v4-theme-tokens-and-css-rules)
- [Base UI defaults and Radix in non-interactive initialization](references/component-bases-and-content.md#base-ui-default)

## Common workflows

- [Set up a project](references/projects-cli-and-presets.md#project-setup), [choose a component base](references/component-bases-and-content.md#choosing-a-component-base), or [apply a preset](references/projects-cli-and-presets.md#preset-management).
- [Find component documentation](references/projects-cli-and-presets.md#find-component-documentation-links), [browse and preview registry items](references/registry-consumption.md#discovery-and-install-previews), or [configure registry access](references/registry-consumption.md#registry-configuration-and-authentication).
- [Compose, validate, and publish a source registry](references/registry-authoring.md#source-registry-composition-and-publishing).
- [Upgrade a Tailwind project](references/upgrade-and-styling.md#tailwind-v4-transition), [migrate `cn`](references/upgrade-and-styling.md#cn-migration), or [migrate components](references/upgrade-and-styling.md#component-migrations).
