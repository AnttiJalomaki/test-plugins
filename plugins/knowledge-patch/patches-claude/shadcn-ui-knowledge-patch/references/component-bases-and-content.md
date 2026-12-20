# Component Bases and Content

## Component bases and styles

### Base UI default
Version boundary: unversioned, documented as of 2026-12-20

Base UI is the default for new `init` projects and component docs, appears first in `shadcn/create`, and is the fallback for registry-backed initialization unless the registry ships a `registry:base` config that pins a library. Existing projects keep their current base, and non-interactive `init` scripts that expect Radix should pass `-b radix`.

Source: <https://ui.shadcn.com/docs/changelog>

### Choosing a component base
Version boundary: unversioned, documented as of 2026-12-20

Start a React Aria project with `pnpm dlx shadcn@latest init --base aria`. Use `base` for Base UI or `radix` for Radix.

Source: <https://ui.shadcn.com/docs/cli>

### Visual styles in `create`
Version boundary: unversioned, documented as of 2026-12-20

The initial styles in `create` change the generated component code, including spacing and structure.

- Vega keeps the classic shadcn/ui look.
- Nova reduces padding and margins for compact layouts.
- Maia uses rounded shapes and generous spacing.
- Lyra uses sharp, boxy shapes and pairs well with monospace fonts.
- Mira is compact for dense interfaces.

Source: <https://ui.shadcn.com/docs/changelog/2025-12-shadcn-create>

### React Aria styles and presets
Version boundary: unversioned, documented as of 2026-12-20

React Aria is available in `shadcn/create` and presets with all eight styles (Vega, Nova, Maia, Lyra, Mira, Luma, Rhea, and Sera). Its state selectors and dependencies are scoped to the Aria registry.

Source: <https://ui.shadcn.com/docs/changelog>

### Component installs adapt to the project's primitives
Version boundary: unversioned, documented as of 2026-12-20

When installing components, the CLI detects the project's primitive library and applies the matching transformations. The Base UI implementations keep the shared component abstraction and work with existing components, including those installed from remote registries.

Source: <https://ui.shadcn.com/docs/changelog/2025-12-shadcn-create>

### Switch between Base UI and Radix examples
Version boundary: unversioned, documented as of 2026-12-20

Switch between Base UI and Radix in the component docs to compare the two implementations of each example.

Source: <https://ui.shadcn.com/docs/changelog/2026-01-base-ui>

## Components and typography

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

### Typeset
Version boundary: unversioned, documented as of 2026-12-20

Generate a CSS file in the Typeset builder and wrap HTML or rendered Markdown in `.typeset` to style it using your theme and the container size. Adjust text size, line height, and block spacing per context, and append streamed blocks without restyling earlier blocks.

```css
.typeset-docs {
  --typeset-size: 15px;
  --typeset-leading: 1.75;
  --typeset-flow: 1.5em;
}
```

```tsx
<article className="typeset typeset-docs">{page}</article>
```

Source: <https://ui.shadcn.com/docs/changelog>

## Scripted chat playback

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
