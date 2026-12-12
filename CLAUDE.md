# agent-team-sandbox

Test repo for agent-team: a tiny Express 5 API that engineer agents add features to through PRs.

## Commands

- `pnpm dev`: API on http://localhost:4000 (`PORT` overrides)
- `pnpm check`: typecheck + lint + test. CI runs this on every PR; it must pass before merge.
- `pnpm test`: Vitest

## Layout

- `src/app.ts`: `createApp()` builds the Express app (no `listen`), so tests can start it on port 0.
- `src/index.ts`: starts the server.
- `test/`: HTTP tests that call the real app via `fetch` on an ephemeral port.

## Conventions

- Strict TypeScript: no `any`, `import type` for type-only imports, no enums or namespaces.
- Routes live under `/api` and return JSON.
- Every new route gets a test in `test/`.
- TypeScript is pinned to 6.x because typescript-eslint doesn't support TS 7 yet.
