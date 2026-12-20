# Components and Primitive Bases

## Primitive libraries and migration

### Registry installs adapt to the project's primitives

The CLI detects the project's primitive library when installing components and applies the matching transformations, including for components from remote registries. The built-in wrappers expose the same local imports for both bases, such as `Dialog`, `DialogContent`, and `DialogTrigger` from `@/components/ui/dialog`.

### Progressive migration from Radix to Base UI

Ask the installed skill to migrate one component and its usages at a time while both libraries coexist, or request a whole-project migration. It updates APIs such as `asChild` to `render`, flags behavior changes for manual review, typechecks and builds, and leaves a report in `.migration/<component>.md` and a branch commit per component.

```text
migrate accordion to base-ui
```

## Interactive components

### Base UI Toast

Base UI projects can install `toast` for status variants, actions, promise notifications, stacking, and swipe dismissal.

```sh
pnpm dlx shadcn@latest add toast
```

### Questionnaire

Install `questionnaire` for a multi-step form with single or multiple selection, freeform answers, optional skips, and native form serialization. It supports Base UI, React Aria, and Radix and is also available as an unstyled primitive in `@shadcn/react`.

```sh
pnpm dlx shadcn@latest add questionnaire
```

## Scripted conversations

### Deterministic chat playback

`@shadcn/helpers/ai-sdk` can replay scripted conversations locally through the real `useChat` lifecycle. Seed `useChat` with `chat.get(0)` and pass `chat.transport()` to stream scripted turns, including delays, reasoning, and sources. For TanStack AI, `@shadcn/helpers/tanstack-ai` provides a `useChat` connection that streams AG-UI events.

```tsx
import { useChat } from "@ai-sdk/react"
import { createChat } from "@shadcn/helpers/ai-sdk"

const chat = createChat()
  .user("What changed?")
  .sleep(500)
  .assistant("This release adds keyboard shortcuts.")

const transport = chat.transport()

export function usePreviewChat() {
  return useChat({ messages: chat.get(0), transport })
}
```

### User input and approvals in scripted chats

`createChat` from `@shadcn/helpers/ai-sdk` can pause a scripted `useChat` conversation. Call `writer.tool(name, { input })` to wait for a user-supplied tool result, then read `toolCall.output` in the next `.assistant()` callback.

```js
import { createChat } from "@shadcn/helpers/ai-sdk"

const chat = createChat()
  .user("Archive my drafts.")
  .assistant(({ writer }) => {
    writer.tool("archiveDrafts", {
      input: { count: 3 },
      needsApproval: true,
      output: { archived: 3 },
    })
  })
  .assistant(({ writer, toolCall }) => {
    writer.text(toolCall?.approved ? "Archived 3 drafts." : "Kept the drafts.")
  })
```

`needsApproval: true` waits for a decision. Approval streams the scripted tool output, and denial streams automatically.

## Rendered and streaming content

### Typeset

Keep the Typeset stylesheet in the project and apply `typeset` to a container for HTML or rendered Markdown. It uses the project theme, adapts to the container size, and keeps earlier blocks stable as new content streams in. Set `--typeset-size`, `--typeset-leading`, and `--typeset-flow` on a container to tune type size, line height, and block spacing.

```css
.typeset-chat {
  --typeset-size: 15px;
  --typeset-leading: 1.6;
  --typeset-flow: 1em;
}
```

```tsx
<div className="typeset typeset-chat">{content}</div>
```
