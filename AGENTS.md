# AGENTS.md

Guidance for AI coding agents working in this repo.

## Commands

- `npm start` — dev server on **port 8081** (CRA via CRACO).
- `npm run build` — production build.
- `npm test` — Jest via `react-scripts`. Single file: `npm test -- src/path/to/File.test.tsx`. By name: `npm test -- -t "pattern name"`.

No lint script. CRA's built-in ESLint runs during `start`/`build`.

A project-local `.npmrc` pins this repo to `https://registry.npmjs.org/` (the machine default is a private Gemfury proxy that lacks some public packages). Keep it.

## Architecture

Codeflow is a React + TypeScript SPA (CRA + CRACO) that hosts self-contained "interview patterns" loaded dynamically at build time. The shell renders one pattern at a time; patterns are otherwise opaque to the host.

### Pattern discovery (`src/hooks/useInterviewPatterns.ts`)

Every directory under `src/interviews/*/` must export `pattern: InterviewPattern` (see `src/interviews/types.ts`) from its `index.ts`. Discovery uses **webpack `require.context`** at build time — no manual registry. **Adding a new pattern requires restarting the dev server**, not just HMR.

### Pattern shape

Metadata (`id`, `name`, `tags`, …), optional React `component`, optional markdown `readmes` rendered as instruction tabs, optional `routes` for the mock API. `id` doubles as the URL hash — `App.tsx` syncs `window.location.hash` with the active pattern so links/refreshes restore session.

### Mock API server (`src/server/`)

When a pattern declares `routes`, candidate code can call `fetch('/api/...')` as if a real backend existed.

1. `public/sw.js` is registered as a Service Worker that intercepts `/api/*` fetches and forwards them to the page via `postMessage` with a `MessageChannel` reply port.
2. `src/server/index.ts` listens for those messages, matches against compiled routes (`router.ts` — Express-style `:param` syntax), and runs the handler in the **main thread** behind a 5-slot concurrency pool (`concurrency.ts`) with a randomized 100–500 ms delay.
3. `serviceWorkerController.ts` handles SW registration with a stale-controller retry: if the controller doesn't claim within 500 ms, it unregisters and re-registers. "No API response" symptoms are usually a stale SW — hard-reload or unregister it.

`setupRoutes(routes)` replaces the active route table; the shell calls it when launching a pattern.

### Path aliases

`@/*` → `src/*` — configured in both `tsconfig.json` and `craco.config.js`'s webpack alias. Keep them in sync.

### UI stack

Tailwind v4 (via `@tailwindcss/postcss`), shadcn/ui in **"new-york"** style (`components.json`), Radix primitives, lucide-react icons. New UI components belong in `src/components/ui/` per shadcn conventions.

## Conventions

- Interview pattern directories dropped into `src/interviews/` at the **repo level should not be committed** (per README) — they are candidate-side artifacts. Don't bulk-add them in diffs or stage them.
- Keep `tsconfig.json` paths and `craco.config.js` webpack alias aligned.
- Follow existing shadcn/Radix patterns when adding UI components.
