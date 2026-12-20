---
name: playwright-knowledge-patch
description: Use when upgrading Playwright or checking version-specific behavior for browser automation, tests, component testing, MCP, or test agents.
---

# Playwright knowledge patch

## References

- [Browser Automation](references/browser-automation.md)
- [Component Testing](references/component-testing.md)
- [Playwright MCP Server](references/mcp-server.md)
- [Built-in Test Agents](references/test-agents.md)
- [Test Runner and Debugging](references/test-runner-and-debugging.md)

## Breaking changes and deprecations

- [Browser installation and platform support](references/browser-automation.md#browser-installation-and-platform-support).
- [Page accessibility API](references/browser-automation.md#page-accessibility-api), [DevTools launch option](references/browser-automation.md#devtools-launch-option), [Exposed binding handle option](references/browser-automation.md#exposed-binding-handle-option), [Background pages](references/browser-automation.md#background-pages), and [Console message location fields](references/browser-automation.md#console-message-location-fields).
- [React and Vue selectors](references/browser-automation.md#react-and-vue-selectors), [`:light` selector suffix](references/browser-automation.md#light-selector-suffix), [Visibility inside hidden iframes](references/browser-automation.md#visibility-inside-hidden-iframes), and [Actionability of inert elements](references/browser-automation.md#actionability-of-inert-elements).
- [Cookie matching and nameless cookies](references/browser-automation.md#cookie-matching-and-nameless-cookies), [Proxy and website credentials](references/browser-automation.md#proxy-and-website-credentials), and [Preserve existing API request query parameters](references/browser-automation.md#preserve-existing-api-request-query-parameters).
- [Runtime and compilation](references/test-runner-and-debugging.md#runtime-and-compilation), [Sharding with zero matching tests](references/test-runner-and-debugging.md#sharding-with-zero-matching-tests), [Missing snapshot updates can pass](references/test-runner-and-debugging.md#missing-snapshot-updates-can-pass), and [Blob reporter output cleanup](references/test-runner-and-debugging.md#blob-reporter-output-cleanup).
- [Component package support and migration](references/component-testing.md#package-support-and-migration).

## Common workflows

- Install browsers and configure connections, emulation, and storage. [Browser installation and platform support](references/browser-automation.md#browser-installation-and-platform-support), [Browser sessions and CDP](references/browser-automation.md#browser-sessions-and-cdp), and [Authentication, cookies, and storage](references/browser-automation.md#authentication-cookies-and-storage).
- Interact with pages and inspect requests. [Locators and actions](references/browser-automation.md#locators-and-actions), [Network and API requests](references/browser-automation.md#network-and-api-requests), and [Clock](references/browser-automation.md#clock).
- Record, debug, and report test runs. [Codegen and the browser CLI](references/test-runner-and-debugging.md#codegen-and-the-browser-cli), [Debugging and traces](references/test-runner-and-debugging.md#debugging-and-traces), [Test video](references/test-runner-and-debugging.md#test-video), and [Test steps and reporters](references/test-runner-and-debugging.md#test-steps-and-reporters).
- Inspect ARIA structure, assert snapshots, and capture screenshots. [ARIA snapshots and accessibility](references/browser-automation.md#aria-snapshots-and-accessibility), [Assertions and snapshot baselines](references/test-runner-and-debugging.md#assertions-and-snapshot-baselines), and [Screenshots and screencasts](references/browser-automation.md#screenshots-and-screencasts).
- Configure test projects, retries, and locks. [Projects, scheduling, and retries](references/test-runner-and-debugging.md#projects-scheduling-and-retries).
- Mount component stories, connect MCP, and generate test-agent definitions. [Stories and galleries](references/component-testing.md#stories-and-galleries), [Server setup and browser connections](references/mcp-server.md#server-setup-and-browser-connections), and [Agent setup and test workflows](references/test-agents.md#agent-setup-and-test-workflows).
