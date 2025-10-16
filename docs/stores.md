# Stores API (Nanostores)

## chatStore
- File: `app/lib/stores/chat.ts`
- Shape: `{ started: boolean; aborted: boolean; showChat: boolean }`

## settingsStore, shortcutsStore
- File: `app/lib/stores/settings.ts`
- `shortcutsStore: map<Shortcuts>` with default `toggleTerminal` (Ctrl/Cmd+J)
- `settingsStore: map<Settings>` mirrors shortcuts

## WorkbenchStore
- File: `app/lib/stores/workbench.ts`
- Class `WorkbenchStore` with:
  - Observables: `artifacts`, `showWorkbench`, `currentView`, `unsavedFiles`
  - Getters: `previews`, `files`, `currentDocument`, `selectedFile`, `firstArtifact`, `filesCount`, `showTerminal`
  - Methods: `toggleTerminal(value?)`, `attachTerminal(terminal)`, `onTerminalResize(cols,rows)`, `setDocuments(files)`, `setShowWorkbench(show)`, `setCurrentDocumentContent(newContent)`, `setCurrentDocumentScrollPosition(pos)`, `setSelectedFile(filePath)`, `saveFile(path)`, `saveCurrentDocument()`, `resetCurrentDocument()`, `saveAllFiles()`, `getFileModifcations()`, `resetAllFileModifications()`, `abortAllActions()`, `addArtifact(data)`, `updateArtifact(data, state)`, `addAction(data)`, `runAction(data)`
- Singleton: `export const workbenchStore = new WorkbenchStore()`

## FilesStore
- File: `app/lib/stores/files.ts`
- Class with `files: MapStore<FileMap>` and file watching via WebContainer
- Methods: `getFile(path)`, `getFileModifications()`, `resetFileModifications()`, `saveFile(path, content)`

## EditorStore
- File: `app/lib/stores/editor.ts`
- Observables: `selectedFile`, `documents`, `currentDocument`
- Methods: `setDocuments(files)`, `setSelectedFile(path)`, `updateScrollPosition(path,pos)`, `updateFile(path,content)`

## TerminalStore
- File: `app/lib/stores/terminal.ts`
- Exports `TerminalStore` with `showTerminal` and size management

## Theme store
- File: `app/lib/stores/theme.ts`
- Exports helpers `themeIsDark()`, `toggleTheme()` and atoms/constants for theme
