# Remix Entrypoints and Routes

## entry.server.tsx (default export)
- Handles SSR stream with head rendering and security headers.

## root.tsx
- Exports:
  - `links: LinksFunction` — styles and fonts
  - `Head` — document head via `remix-island`
  - `Layout` — wraps children, updates `data-theme`
  - `default App` — renders `<Outlet />`

## Routes
- `app/routes/_index.tsx` — Home/index route (exports `meta`, `loader`, default component)
- `app/routes/chat.$id.tsx` — Chat route wrapper
- `app/routes/api.chat.ts` — Chat API endpoint
- `app/routes/api.enhancer.ts` — Prompt enhancer endpoint
