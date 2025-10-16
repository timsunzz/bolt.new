# Runtime API

## StreamingMessageParser
- File: `app/lib/runtime/message-parser.ts`
- Class for incremental parsing of assistant content.
- Constructor: `new StreamingMessageParser(options?: { callbacks?: ParserCallbacks; artifactElement?: ({messageId}) => string })`
- Methods:
  - `parse(messageId: string, input: string): string` — returns user-visible content, triggers callbacks.
  - `reset(): void`
- Callbacks:
  - `onArtifactOpen({ messageId, id, title })`
  - `onArtifactClose({ messageId, id, title })`
  - `onActionOpen({ artifactId, messageId, actionId, action })`
  - `onActionClose({ artifactId, messageId, actionId, action })`
- Usage:
```ts
const parser = new StreamingMessageParser({ callbacks })
const visible = parser.parse(message.id, chunk)
```

## ActionRunner
- File: `app/lib/runtime/action-runner.ts`
- Class to queue and execute actions in WebContainer.
- Constructor: `new ActionRunner(webcontainerPromise: Promise<WebContainer>)`
- Public API:
  - `actions: MapStore<Record<string, ActionState>>`
  - `addAction(data: ActionCallbackData)`
  - `runAction(data: ActionCallbackData)`
- Notes: Supports `shell` and `file` actions; ensures sequential execution.

