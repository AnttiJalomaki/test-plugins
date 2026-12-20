# Built-in Test Agents

## Generate agent definitions

### Generate test-agent definitions
Version boundary: unversioned, documented as of 2026-12-20

Run `npx playwright init-agents --loop=opencode` to generate the project's agent definitions. The other documented values are `--loop=claude` and `--loop=vscode`. The VS Code integration requires version 1.105 for the agent workflow to function properly. The definitions should be regenerated whenever Playwright is updated to pick up new tools and instructions.

Source: <https://playwright.dev/docs/test-agents>

### Additional test-agent loop
Version boundary: unversioned, documented as of 2026-12-21

Run `npx playwright init-agents --loop=codex` to generate the project's definitions for that loop.

Source: <https://playwright.dev/docs/test-agents>

## Plan, generate, and heal tests

### Seed tests and generated tests
Version boundary: unversioned, documented as of 2026-12-20

Give the planner a seed test such as `tests/seed.spec.ts` by including it in context or naming it in the prompt. The planner runs it to bootstrap global setup, project dependencies, fixtures, and hooks, and uses it as the template for generated tests. Pass the resulting Markdown plan in `specs/` to the generator, which verifies selectors and assertions live and writes Playwright tests under `tests/`.

Source: <https://playwright.dev/docs/test-agents>

### Test healer outcomes
Version boundary: unversioned, documented as of 2026-12-20

Give the healer the failing test name. It replays the failing steps and reruns the test until it passes or guardrails stop the loop. The healer may leave the test skipped if it believes the functionality is broken.

Source: <https://playwright.dev/docs/test-agents>
