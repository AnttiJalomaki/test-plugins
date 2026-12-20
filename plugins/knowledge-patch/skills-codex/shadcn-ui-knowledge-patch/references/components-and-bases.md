# Components and Primitive Bases

## Choose or migrate a component base

### Base UI default
Version boundary: unversioned, documented as of 2026-12-20

Base UI is the default for new `init` projects and component docs, appears first in `shadcn/create`, and is the fallback for registry-backed initialization unless the registry ships a `registry:base` config that pins a library. Existing projects keep their current base, and non-interactive `init` scripts that expect Radix should pass `-b radix`.

Source: <https://ui.shadcn.com/docs/changelog>

### Choosing a component base
Version boundary: unversioned, documented as of 2026-12-20

Start a React Aria project with `pnpm dlx shadcn@latest init --base aria`. Use `base` for Base UI or `radix` for Radix.

Source: <https://ui.shadcn.com/docs/cli>

### Component installs adapt to the project's primitives
Version boundary: unversioned, documented as of 2026-12-20

When installing components, the CLI detects the project's primitive library and applies the matching transformations. The Base UI implementations keep the shared component abstraction and work with existing components, including those installed from remote registries.

Source: <https://ui.shadcn.com/docs/changelog/2025-12-shadcn-create>

### Switch between Base UI and Radix examples
Version boundary: unversioned, documented as of 2026-12-20

Switch between Base UI and Radix in the component docs to compare the two implementations of each example.

Source: <https://ui.shadcn.com/docs/changelog/2026-01-base-ui>

### React Aria styles and presets
Version boundary: unversioned, documented as of 2026-12-20

React Aria is available in `shadcn/create` and presets with all eight styles (Vega, Nova, Maia, Lyra, Mira, Luma, Rhea, and Sera). Its state selectors and dependencies are scoped to the Aria registry.

Source: <https://ui.shadcn.com/docs/changelog>

### Progressive migration from Radix to Base UI
Version boundary: unversioned, documented as of 2026-12-20

Ask your coding agent with the shadcn skill to `migrate accordion to base-ui` to migrate a component and its usages while both libraries coexist, or request the whole project. The skill applies mechanical changes such as replacing `asChild` with `render` and flags behavior changes for review, then typechecks and builds the result, writes a report per component with manual checks in `.migration/` at the project root, and creates one commit per component on a branch.

Source: <https://ui.shadcn.com/docs/changelog>

## Add Toast or Questionnaire

### Base UI Toast
Version boundary: unversioned, documented as of 2026-12-20

The `toast` registry component is available for Base UI projects and supports actions, status types, promises, stacking, and swipe dismissal.

```sh
pnpm dlx shadcn@latest add toast
```

Source: <https://ui.shadcn.com/docs/changelog>

### Questionnaire
Version boundary: unversioned, documented as of 2026-12-20

Questionnaire supports multi-step forms with single or multiple selection, freeform answers, explicit skips for optional questions, controlled navigation, conditional questions, and native form serialization. It is available for Base UI, React Aria, and Radix across all eight styles, and as an unstyled `<Questionnaire />` primitive in `@shadcn/react`.

```sh
pnpm dlx shadcn@latest add questionnaire
```

Source: <https://ui.shadcn.com/docs/changelog>

## Build chat interfaces

### Trace
Version boundary: unversioned, documented as of 2026-12-21

`Trace` renders agent steps as lines with an icon, a title, and optional descriptions and statuses (`running`, `error`, `pending`). Lines can nest, expand to reveal details, link out, or open a dialog, sheet, drawer, or popover. Trace works with AI SDK reasoning, tool, and source parts and is available for Base UI, React Aria, and Radix across all eight styles.

```sh
pnpm dlx shadcn@latest add trace
```

Source: <https://ui.shadcn.com/docs/changelog>

### Code Block
Version boundary: unversioned, documented as of 2026-12-21

`CodeBlock` displays code, terminal output, logs, and diffs with title and action controls, line numbers, wrapping, diff lines, and highlighted lines. It has a small size for tool output inside a Trace and is available for Base UI, React Aria, and Radix across all eight styles.

```sh
pnpm dlx shadcn@latest add code-block
```

Source: <https://ui.shadcn.com/docs/changelog>

### Message Scroller
Version boundary: unversioned, documented as of 2026-12-21

Use Message Scroller for the chat thread. It anchors each turn, follows the reply as it streams, and loads earlier messages without jumping.

Source: <https://ui.shadcn.com/docs/changelog>

### AI Elements patterns
Version boundary: unversioned, documented as of 2026-12-21

Copy AI Elements compositions into your project without installing a separate package. Each pattern page shows how to render it from AI SDK message parts and has a Markdown version you can give to a coding agent, such as `https://ui.shadcn.com/docs/ai-elements/base/reasoning.md`.

Source: <https://ui.shadcn.com/docs/changelog>

### Migrating from AI SDK Elements
Version boundary: unversioned, documented as of 2026-12-21

AI Elements replaces AI SDK Elements, which is slated for deprecation. Existing copied components keep working, so you can migrate when ready. Each pattern page has a prompt for your coding agent to rebuild the wrapper in `components/ai-elements` on shadcn/ui components such as Trace and Code Block, preserving export names and props. The migration guide maps replacement files and lists elements that were not rebuilt.

Source: <https://ui.shadcn.com/docs/changelog>

## Script chat playback

### Deterministic chat playback
Version boundary: unversioned, documented as of 2026-12-20

Play scripted conversations through the real `useChat` lifecycle with native messages and streaming events without a model, API route, network request, or API key. The AI SDK adapter supplies a transport, and `@shadcn/helpers/tanstack-ai` supplies a connection that streams AG-UI events.

```ts
import { useChat } from "@ai-sdk/react"
import { createChat } from "@shadcn/helpers/ai-sdk"

const chat = createChat()
  .user("Where is my order?")
  .sleep(500)
  .assistant("It shipped today.")

const transport = chat.transport()

export function useDemoChat() {
  return useChat({ messages: chat.get(0), transport })
}
```

Source: <https://ui.shadcn.com/docs/changelog>

### User input and approvals in scripted AI SDK chats
Version boundary: unversioned, documented as of 2026-12-20

A `createChat` script from `@shadcn/helpers/ai-sdk` can pause in the `useChat` lifecycle for user input requested with `writer.tool(name, { input })` and read the answer from `toolCall.output` in the next `.assistant()` callback. Set `needsApproval: true` to stream the scripted tool output only after approval and stream denial automatically, with `toolCall.approved` available to the next callback.

```ts
chat
  .assistant(({ writer }) => {
    writer.tool("archiveDrafts", {
      input: { count: 3 },
      needsApproval: true,
      output: { archived: 3 },
    })
  })
  .assistant(({ writer, toolCall }) => {
    writer.text(toolCall?.approved ? "Archived 3 drafts." : "Archive declined.")
  })
```

Source: <https://ui.shadcn.com/docs/changelog>
