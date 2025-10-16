# Utilities API

This section documents exported utilities in `app/utils/*`.

## classNames(...args)
- File: `app/utils/classNames.ts`
- Signature: `export function classNames(...args: (undefined | string | Record<string, boolean> | ClassNamesArg[])[]): string`
- Description: Conditionally joins class names.
- Example:
```ts
classNames('foo', { 'bar': isActive })
```

## debounce(fn, delay?)
- File: `app/utils/debounce.ts`
- Signature: `export function debounce<Args extends any[]>(fn: (...args: Args) => void, delay = 100)`
- Description: Returns a debounced version of a function.
- Example:
```ts
const onScroll = debounce(() => console.log('scroll'), 200)
```

## createScopedLogger(scope)
- File: `app/utils/logger.ts`
- Signature: `export function createScopedLogger(scope: string): Logger`
- Description: Creates a scoped logger with levels.
- Example:
```ts
const logger = createScopedLogger('MyFeature')
logger.debug('Hello')
```

## logger
- File: `app/utils/logger.ts`
- Signature: `export const logger: Logger`
- Description: Global logger instance.

## renderLogger
- File: `app/utils/logger.ts`
- Signature: `export const renderLogger = createScopedLogger('Render')`
- Description: Logger used for render tracing.

## unreachable(message)
- File: `app/utils/unreachable.ts`
- Signature: `export function unreachable(message: string): never`
- Description: Throws when impossible state is reached.

## stripIndents(...)
- File: `app/utils/stripIndent.ts`
- Signature: `export function stripIndents(value: string | TemplateStringsArray, ...values: any[]): string`
- Description: Trims leading spaces from multiline strings/template literals.
- Example:
```ts
const text = stripIndents`
  line 1
  line 2
`
```

## escapeCodes, coloredText
- File: `app/utils/terminal.ts`
- Signature:
  - `export const escapeCodes: { reset: string; clear: string; red: string }`
  - `export const coloredText: { red: (text: string) => string }`
- Description: Minimal ANSI helpers for terminal text.

## withResolvers<T>()
- File: `app/utils/promises.ts`
- Signature: `export function withResolvers<T>(): PromiseWithResolvers<T>`
- Description: Polyfill for `Promise.withResolvers`.
- Example:
```ts
const { promise, resolve } = withResolvers<void>()
setTimeout(resolve, 1000)
await promise
```

## modificationsRegex, diff helpers
- File: `app/utils/diff.ts`
- Exports:
  - `export const modificationsRegex: RegExp`
  - `export function computeFileModifications(files: FileMap, modifiedFiles: Map<string, string>)`
  - `export function diffFiles(fileName: string, oldContent: string, newContent: string)`
  - `export function fileModificationsToHTML(modifications: Record<string, { type: 'diff' | 'file'; content: string }>)`
- Description: Track and format file modifications as unified diff or full content.

## Markdown helpers
- File: `app/utils/markdown.ts`
- Exports:
  - `allowedHTMLElements: string[]`
  - `remarkPlugins(limitedMarkdown: boolean): PluggableList`
  - `rehypePlugins(html: boolean): PluggableList`
- Description: Configure markdown/HTML rendering and sanitization.

## bufferWatchEvents
- File: `app/utils/buffer.ts`
- Signature: `export function bufferWatchEvents<T extends unknown[]>(timeInMs: number, cb: (events: T[]) => unknown)`
- Description: Buffers frequent events and processes in timed batches.

## cubicEasingFn
- File: `app/utils/easings.ts`
- Signature: `export const cubicEasingFn = cubicBezier(0.4, 0, 0.2, 1)`

## genericMemo
- File: `app/utils/react.ts`
- Signature: `export const genericMemo: <T extends keyof JSX.IntrinsicElements | React.JSXElementConstructor<any>>(component: T, propsAreEqual?) => T & { displayName?: string }`
- Description: Generic-typed wrapper over React.memo for TS inference.

## constants
- File: `app/utils/constants.ts`
- Exports:
  - `WORK_DIR_NAME: 'project'`
  - `WORK_DIR: string`
  - `MODIFICATIONS_TAG_NAME: 'bolt_file_modifications'`
