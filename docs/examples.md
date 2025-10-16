# Usage Examples

Below are brief examples for common APIs.

## Using StreamingMessageParser
```ts
const parser = new StreamingMessageParser({
  callbacks: {
    onArtifactOpen: ({ id, title }) => console.log('open', id, title),
    onActionClose: ({ action }) => console.log('action', action.type),
  },
})

let visible = ''
visible += parser.parse('m-1', '<boltArtifact id="proj" title="Build">')
visible += parser.parse('m-1', '<boltAction type="file" filePath="README.md">Hello</boltAction>')
visible += parser.parse('m-1', '</boltArtifact>')
```

## Toggling the Workbench
```tsx
import { workbenchStore } from '~/lib/stores/workbench'

workbenchStore.showWorkbench.set(true)
```

## CodeMirrorEditor minimal setup
```tsx
<CodeMirrorEditor
  theme={theme}
  editable
  doc={{ value: 'console.log(42)', isBinary: false, filePath: '/home/project/index.js' }}
  onChange={(u) => console.log(u.content)}
/>
```

## File diffs to HTML for prompt
```ts
const modifications = workbenchStore.getFileModifcations()
const html = modifications && fileModificationsToHTML(modifications)
```
