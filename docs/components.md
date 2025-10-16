# Components API

This section lists public React components. Props are included where applicable.

## Chat
- File: `app/components/chat/Chat.client.tsx`
- Exports: `Chat`, `ChatImpl`
- Description: High-level chat UI integrating history, parser, and workbench.

## BaseChat
- File: `app/components/chat/BaseChat.tsx`
- Props:
  - `textareaRef?`, `messageRef?`, `scrollRef?`
  - `showChat?`, `chatStarted?`, `isStreaming?`
  - `messages?`, `input?`
  - `sendMessage?`, `handleInputChange?`, `enhancePrompt?`, `handleStop?`

## Markdown
- File: `app/components/chat/Markdown.tsx`
- Props: `{ children: string; html?: boolean; limitedMarkdown?: boolean }`

## CodeBlock
- File: `app/components/chat/CodeBlock.tsx`
- Props: `{ code: string; language?: BundledLanguage | SpecialLanguage; theme?: 'light-plus' | 'dark-plus'; disableCopy?: boolean }`

## Messages
- File: `app/components/chat/Messages.client.tsx`
- Props: `{ id?, className?, isStreaming?, messages? }`

## AssistantMessage, UserMessage
- Files: `app/components/chat/AssistantMessage.tsx`, `UserMessage.tsx`
- Props: `{ content: string }`

## Workbench
- File: `app/components/workbench/Workbench.client.tsx`
- Props: `{ chatStarted?: boolean; isStreaming?: boolean }`
- Description: Right-side panel with Editor and Preview.

## EditorPanel
- File: `app/components/workbench/EditorPanel.tsx`
- Props: `{ files?, unsavedFiles?, editorDocument?, selectedFile?, isStreaming?, onEditorChange?, onEditorScroll?, onFileSelect?, onFileSave?, onFileReset? }`

## Terminal
- File: `app/components/workbench/terminal/Terminal.tsx`
- Props: `{ className?, theme: Theme; readonly?, onTerminalReady?, onTerminalResize? }`
- Ref: `{ reloadStyles(): void }`

## FileTree
- File: `app/components/workbench/FileTree.tsx`
- Props: `{ files?, selectedFile?, onFileSelect?, rootFolder?, hideRoot?, collapsed?, allowFolderSelection?, hiddenFiles?, unsavedFiles?, className? }`

## FileBreadcrumb
- File: `app/components/workbench/FileBreadcrumb.tsx`
- Props: `{ files?, pathSegments?, onFileSelect? }`

## Preview
- File: `app/components/workbench/Preview.tsx`

## UI Components
- `IconButton` — `app/components/ui/IconButton.tsx`
- `PanelHeader` — `app/components/ui/PanelHeader.tsx`
- `PanelHeaderButton` — `app/components/ui/PanelHeaderButton.tsx`
- `Dialog`, `DialogTitle`, `DialogDescription`, `DialogButton`, `DialogRoot`, `DialogClose` — `app/components/ui/Dialog.tsx`
- `Slider` — `app/components/ui/Slider.tsx`
- `LoadingDots` — `app/components/ui/LoadingDots.tsx`
- `ThemeSwitch` — `app/components/ui/ThemeSwitch.tsx`

## CodeMirror Editor
- File: `app/components/editor/codemirror/CodeMirrorEditor.tsx`
- Default export and named: `CodeMirrorEditor`
- Props: see types `EditorDocument`, `EditorSettings`, `OnChangeCallback`, etc.
- Notes: Provides memoized editor with theme, language, read-only tooltip.
