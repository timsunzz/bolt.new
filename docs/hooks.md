# Hooks API

## useShortcuts()
- File: `app/lib/hooks/useShortcuts.ts`
- Returns: `void`
- Description: Registers global keyboard shortcuts based on `settingsStore.shortcuts`. Emits events via `shortcutEventEmitter` and invokes configured actions.
- Usage:
```tsx
import { useShortcuts } from '~/lib/hooks'

function App() {
  useShortcuts()
  return null
}
```

### shortcutEventEmitter
- File: `app/lib/hooks/useShortcuts.ts`
- Methods:
  - `dispatch(type)`
  - `on(type, cb): () => void`

## useMessageParser()
- File: `app/lib/hooks/useMessageParser.ts`
- Returns: `{ parsedMessages: Record<number,string>, parseMessages(messages, isLoading) }`
- Description: Parses assistant messages incrementally, extracting special `<boltArtifact>` and `<boltAction>` tags and dispatching to `workbenchStore`.
- Example:
```tsx
const { parsedMessages, parseMessages } = useMessageParser()
useEffect(() => parseMessages(messages, isLoading), [messages, isLoading])
```

## usePromptEnhancer()
- File: `app/lib/hooks/usePromptEnhancer.ts`
- Returns: `{ enhancingPrompt, promptEnhanced, enhancePrompt(input, setInput), resetEnhancer }`
- Description: Streams enhanced prompt text from `/api/enhancer` and updates input progressively.

## useSnapScroll()
- File: `app/lib/hooks/useSnapScroll.ts`
- Returns: `[messageRef, scrollRef]`
- Description: Keeps the message list auto-scrolled to bottom unless user scrolls away.
