# Built-in Test Agents

## Generate and refresh agent definitions

### Generate test-agent definitions (mcp-and-test-agents)

Run `init-agents` with the `--loop` for your agent client. Regenerate the definitions after upgrading Playwright to pick up updated instructions and MCP tools.

```sh
npx playwright init-agents --loop=opencode
```

## Seed tests, plans, generated tests, and healing

### Seed tests and generated artifacts (mcp-and-test-agents)

Give the planner a seed test such as `tests/seed.spec.ts` that provides a ready-to-use `page` through the project's fixtures. The planner runs the seed with its setup, dependencies, fixtures, and hooks, then uses it as a template for the tests.

The planner writes Markdown plans under `specs/`. The generator checks selectors and assertions in the live app as it writes tests under `tests/`, and the healer can skip a test if it concludes the functionality is broken.
