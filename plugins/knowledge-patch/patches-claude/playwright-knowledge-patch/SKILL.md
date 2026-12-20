---
name: playwright-knowledge-patch
description: Use for version-specific Playwright changes in browser automation, test configuration and debugging, component testing, MCP, and built-in test agents.
---

# Playwright Knowledge Patch

## References

- [Browser Automation](references/browser-automation.md)
- [Component Testing](references/component-testing.md)
- [Playwright MCP Server](references/mcp-server.md)
- [Built-in Test Agents](references/test-agents.md)
- [Test Runner and Debugging](references/test-runner-and-debugging.md)

## Breaking changes and deprecations

- [Browser installation and platform support](references/browser-automation.md#browser-installation-and-platform-support) and [Python installation and dependencies](references/browser-automation.md#python-installation-and-dependencies)
- [Component package removals and migration](references/component-testing.md#package-removals-and-migration)
- [CSS styling for video action annotations](references/test-runner-and-debugging.md#css-styling-for-video-action-annotations)

### Test recorder startup
Version boundary: Changed in 1.54.0

`playwright open` no longer starts the test recorder. Use `playwright codegen` to record a test.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.54.0>

### Background pages
Version boundary: Deprecated in 1.56.0

The browser context's `"backgroundpage"` event is deprecated and will no longer be emitted. In Python, `context.background_pages` returns an empty list.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.56.0>

### Page accessibility API
Version boundary: Removed in 1.57.0

Playwright removed `page.accessibility`. Use a library such as Axe to test page accessibility.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.57.0>

### React and Vue selectors
Version boundary: Removed in 1.58.0

Playwright removed the `_react` and `_vue` selectors. [See the locators guide for alternatives.](https://playwright.dev/python/docs/locators)

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### `:light` selector suffix
Version boundary: Removed in 1.58.0

Playwright removed the `:light` selector-engine suffix. Use standard CSS selectors instead.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### DevTools launch option
Version boundary: Removed in 1.58.0

Playwright removed the `devtools` option from `browser_type.launch()`. Pass `--auto-open-devtools-for-tabs` in `args` to open Chromium DevTools automatically.

```python
browser = playwright.chromium.launch(
    headless=False, args=["--auto-open-devtools-for-tabs"]
)
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### Exposed binding handle option
Version boundary: Removed in 1.60.0

`browser_context.expose_binding()` and `page.expose_binding()` no longer accept the deprecated `handle` option.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Removed legacy browser and locator options
Version boundary: Removed in 1.60

Use tracing in place of the `logger` option on `browserType.connect()` and `connectOverCDP()`, `recordVideo` in place of the context options `videosPath` and `videoSize`, and the `locator.ariaSnapshot()` pipeline in place of `locator.ariaRef()`.

Source: <https://playwright.dev/docs/release-notes>

### Console message location fields
Version boundary: Changed in 1.60.0

`ConsoleMessage.location` exposes `line` and `column`. The `line_number` and `column_number` fields are deprecated.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

## Common workflows

- [Locators, actions, and page scripts](references/browser-automation.md#locators-actions-and-page-scripts) and [ARIA snapshots and accessibility](references/browser-automation.md#aria-snapshots-and-accessibility)
- [Browser profiles, storage, and credentials](references/browser-automation.md#browser-profiles-storage-and-credentials) and [clock installation order](references/browser-automation.md#clock-installation-order)
- [Projects, scheduling, and retries](references/test-runner-and-debugging.md#projects-scheduling-and-retries) and [trace inspection from the CLI](references/test-runner-and-debugging.md#inspect-a-trace-from-the-cli)
- [Codegen](references/test-runner-and-debugging.md#codegen) and [component testing with stories and galleries](references/component-testing.md#component-testing-with-stories-and-galleries)
- [Start or connect to MCP](references/mcp-server.md#server-startup-and-connections) and [generate test-agent definitions](references/test-agents.md#generate-test-agent-definitions)
