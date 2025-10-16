# Cross-links

- Utilities often used by Components: `classNames`, `createScopedLogger`, `cubicEasingFn`.
- Components used within Workbench:
  - `EditorPanel` uses `FileTree`, `FileBreadcrumb`, `Terminal`, `IconButton`, `PanelHeader`, `PanelHeaderButton`.
  - `Workbench` uses `EditorPanel`, `Preview`, `Slider`.
- Hooks used by Chat: `useShortcuts`, `useMessageParser`, `usePromptEnhancer`, `useSnapScroll`.
- Runtime used by Hooks/Stores: `StreamingMessageParser` feeds `workbenchStore` and `ActionRunner`.
- LLM server utilities used by `routes/api.chat.ts` and `routes/api.enhancer.ts`.
