---
name: playwright-knowledge-patch
description: "Playwright"
---

# Playwright Knowledge Patch

## References

- [Browser Automation](references/browser-automation.md) covers browsers, locators, accessibility, storage, networking, and the clock.
- [Playwright MCP Server](references/mcp-server.md) covers server setup, profiles, configuration, and browser tools.
- [Built-in Test Agents](references/test-agents.md) covers agent definitions, seed tests, generation, and healing.
- [Test Runner and Debugging](references/test-runner-and-debugging.md) covers Codegen, traces, video, assertions, scheduling, reports, and component testing.

## Breaking changes and deprecations

- [Test recorder startup](references/test-runner-and-debugging.md#test-recorder-startup) (Changed in 1.54.0)
- [Chromium Manifest V2 extension support](references/browser-automation.md#chromium-manifest-v2-extension-support) (Removed in 1.55.0)
- [Background pages](references/browser-automation.md#background-pages) (Deprecated in 1.56.0)
- [Page accessibility API](references/browser-automation.md#page-accessibility-api) (Removed in 1.57.0)
- [React and Vue selectors](references/browser-automation.md#react-and-vue-selectors) (Removed in 1.58.0)
- [`:light` selector suffix](references/browser-automation.md#light-selector-suffix) (Removed in 1.58.0)
- [DevTools launch option](references/browser-automation.md#devtools-launch-option) (Removed in 1.58.0)
- [WebKit support on macOS 13](references/browser-automation.md#webkit-support-on-macos-13) (Removed in 1.58.0)
- [WebKit support on macOS 14](references/browser-automation.md#webkit-support-on-macos-14) (Removed in 1.59)
- [Svelte component testing package](references/test-runner-and-debugging.md#svelte-component-testing-package) (Removed in 1.59.0)
- [Console message location fields](references/browser-automation.md#console-message-location-fields) (Changed in 1.60.0)
- [Exposed binding handle option](references/browser-automation.md#exposed-binding-handle-option) (Removed in 1.60.0)
- [Debian 11 support](references/browser-automation.md#debian-11-support) (Removed in 1.62.0)
- [Experimental component packages stop receiving updates](references/test-runner-and-debugging.md#experimental-component-packages-stop-receiving-updates) (Changed in 1.63.0)
- [Ubuntu 20.04 support](references/browser-automation.md#ubuntu-2004-support) (Removed in 1.63.0)
- [CSS styling for video action annotations](references/test-runner-and-debugging.md#css-styling-for-video-action-annotations) (Added in 1.64.0)
- [Visibility inside hidden iframes](references/browser-automation.md#visibility-inside-hidden-iframes) (Changed in 1.64.0)
- [TypeScript class field initialization](references/test-runner-and-debugging.md#typescript-class-field-initialization) (Changed in 1.65.0)
- [Actionability of inert elements](references/browser-automation.md#actionability-of-inert-elements) (Changed in 1.65.0)
- [Sharding with zero matching tests](references/test-runner-and-debugging.md#sharding-with-zero-matching-tests) (Changed in 1.65.0)
- [Node.js testing and Docker images](references/test-runner-and-debugging.md#nodejs-testing-and-docker-images) (Changed in 1.65.0)

## Common workflows

- [List installed browsers](references/browser-automation.md#list-installed-browsers)
- [Share a running browser and inspect it in the dashboard](references/browser-automation.md#share-a-running-browser-and-inspect-it-in-the-dashboard)
- [Replace storage state in a running context](references/browser-automation.md#replace-storage-state-in-a-running-context)
- [Page-wide ARIA snapshot assertions](references/browser-automation.md#page-wide-aria-snapshot-assertions)
- [Apply inline snapshot updates](references/browser-automation.md#apply-inline-snapshot-updates)
- [Clock installation order](references/browser-automation.md#clock-installation-order)
- [Debug a Playwright test from the CLI](references/test-runner-and-debugging.md#debug-a-playwright-test-from-the-cli)
- [Inspect a trace from the CLI](references/test-runner-and-debugging.md#inspect-a-trace-from-the-cli)
- [Named test locks](references/test-runner-and-debugging.md#named-test-locks)
- [Isolated retries](references/test-runner-and-debugging.md#isolated-retries)
- [Bundled MCP server and browser CLI](references/mcp-server.md#bundled-mcp-server-and-browser-cli)
- [MCP profile lifetime and initial state](references/mcp-server.md#mcp-profile-lifetime-and-initial-state)
- [Generate test-agent definitions](references/test-agents.md#generate-test-agent-definitions)
- [Seed tests and generated tests](references/test-agents.md#seed-tests-and-generated-tests)
