---
name: playwright-knowledge-patch
description: "Playwright"
---

# Playwright knowledge patch

## References

- [Browser Automation](references/browser-automation.md)
- [Playwright MCP Server](references/mcp-server.md)
- [Built-in Test Agents](references/test-agents.md)
- [Test Runner and Debugging](references/test-runner-and-debugging.md)

Check each entry’s version boundary before applying it.

## Breaking changes and deprecations

- Browser and runtime compatibility. [Browser compatibility and installation](references/browser-automation.md#browser-compatibility-and-installation), [Node.js testing and Docker images](references/test-runner-and-debugging.md#nodejs-testing-and-docker-images).
- Removed selectors, options, and APIs. [React and Vue selectors](references/browser-automation.md#react-and-vue-selectors), [`:light` selector suffix](references/browser-automation.md#light-selector-suffix), [DevTools launch option](references/browser-automation.md#devtools-launch-option), [Page accessibility API](references/browser-automation.md#page-accessibility-api), [Exposed binding handle option](references/browser-automation.md#exposed-binding-handle-option), [Removed legacy browser and locator options](references/browser-automation.md#removed-legacy-browser-and-locator-options).
- Deprecated events, fields, and options. [Background pages](references/browser-automation.md#background-pages), [Console message location fields](references/browser-automation.md#console-message-location-fields), [CSS styling for video action annotations](references/test-runner-and-debugging.md#css-styling-for-video-action-annotations).
- Locator behavior changes. [Visibility inside hidden iframes](references/browser-automation.md#visibility-inside-hidden-iframes), [Actionability of inert elements](references/browser-automation.md#actionability-of-inert-elements), [Python regex syntax must be JavaScript-compatible](references/browser-automation.md#python-regex-syntax-must-be-javascript-compatible).
- Cookie, authentication, and request changes. [Cookie matching and nameless cookies](references/browser-automation.md#cookie-matching-and-nameless-cookies), [Default cookie path when adding by URL](references/browser-automation.md#default-cookie-path-when-adding-by-url), [Proxy and website credentials](references/browser-automation.md#proxy-and-website-credentials), [Preserve existing API request query parameters](references/browser-automation.md#preserve-existing-api-request-query-parameters), [Send exact string bytes in JSON requests](references/browser-automation.md#send-exact-string-bytes-in-json-requests).
- Test runner changes. [Sharding with zero matching tests](references/test-runner-and-debugging.md#sharding-with-zero-matching-tests), [Missing snapshot updates can pass](references/test-runner-and-debugging.md#missing-snapshot-updates-can-pass), [TypeScript class field initialization](references/test-runner-and-debugging.md#typescript-class-field-initialization), [Blob reporter output cleanup](references/test-runner-and-debugging.md#blob-reporter-output-cleanup).
- Recording and component testing changes. [Test recorder startup](references/test-runner-and-debugging.md#test-recorder-startup), [Svelte component testing package](references/test-runner-and-debugging.md#svelte-component-testing-package), [Experimental component packages stop receiving updates](references/test-runner-and-debugging.md#experimental-component-packages-stop-receiving-updates).

## Common workflows

- [Install browsers](references/browser-automation.md#browser-compatibility-and-installation), [launch or attach to a browser](references/browser-automation.md#browser-launch-connections-and-emulation), and [reuse cookies, storage, and credentials](references/browser-automation.md#cookies-storage-and-authentication).
- [Locate elements and perform actions](references/browser-automation.md#locators-actions-and-evaluation), [capture or match ARIA snapshots](references/browser-automation.md#inspect-and-match-aria-snapshots), and [control time](references/browser-automation.md#clock).
- [Send API requests](references/browser-automation.md#api-requests-and-responses), [route requests or inspect page diagnostics](references/browser-automation.md#routing-and-page-diagnostics), and [take screenshots or record screencasts](references/browser-automation.md#screenshots-and-screencasts).
- [Configure projects and run tests](references/test-runner-and-debugging.md#configure-projects-and-run-tests), [schedule tests and retries](references/test-runner-and-debugging.md#schedule-tests-and-retries), and [set assertions and visual baselines](references/test-runner-and-debugging.md#assertions-and-visual-baselines).
- [Generate tests with Codegen](references/test-runner-and-debugging.md#generate-tests-with-codegen), [debug tests and inspect traces](references/test-runner-and-debugging.md#debug-tests-and-inspect-traces), and [configure test videos](references/test-runner-and-debugging.md#configure-test-videos).
- [Configure reports and reporters](references/test-runner-and-debugging.md#configure-reports-and-reporters), [compile tests and configure TypeScript](references/test-runner-and-debugging.md#compile-tests-and-configure-typescript), and [test components](references/test-runner-and-debugging.md#test-components).
- [Start and configure MCP](references/mcp-server.md#start-and-configure-the-server), [manage browser sessions and storage](references/mcp-server.md#manage-browser-sessions-and-storage), [control access and script execution](references/mcp-server.md#control-access-and-script-execution), and [inspect pages and run tools](references/mcp-server.md#inspect-pages-and-run-tools).
- [Generate agent definitions](references/test-agents.md#generate-agent-definitions) and [plan, generate, and heal tests](references/test-agents.md#plan-generate-and-heal-tests).
