# LLM Server Utilities

## streamText(messages, env, options?)
- File: `app/lib/.server/llm/stream-text.ts`
- Signature: `export function streamText(messages: Messages, env: Env, options?: StreamingOptions)`
- Description: Wraps `ai`'s `streamText` with Anthropic model, system prompt, and headers.
- Example:
```ts
const result = streamText([{ role: 'user', content: 'Hello' }], env)
```

## getAnthropicModel(apiKey)
- File: `app/lib/.server/llm/model.ts`
- Returns Anthropic model instance.

## getSystemPrompt(cwd?) and CONTINUE_PROMPT
- File: `app/lib/.server/llm/prompts.ts`
- Exports system prompt factory and `CONTINUE_PROMPT` string.

## MAX_TOKENS, etc.
- File: `app/lib/.server/llm/constants.ts`
