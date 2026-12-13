# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

The JonZone Card Zone (package `jonzone-card-zone`) — a trading card game collection and deck tracker. Scaffolded from the sibling `../game-tracker` project and shares its tech stack and conventions: React 19 + TypeScript (strict) + Vite 8 + React Router 8, Supabase backend, Style Dictionary design tokens, Vitest/Playwright/Storybook.

## Commands

```bash
npm run dev            # dev server (http://127.0.0.1:5174) + token watcher
npm run build          # tsc -b, then vite build (prebuild regenerates tokens)
npm run lint           # eslint
npm run format         # prettier --write
npm run test           # all unit tests (Vitest)
npx vitest run src/App.test.tsx          # single unit test file
npm run test:e2e       # Playwright, all browsers (starts its own vite server)
npx playwright test --project=chromium   # e2e, chromium only
npm run build:tokens   # regenerate src/styles/tokens.css from design-tokens.json
npm run verify:csp     # verify vercel.json CSP connect-src includes VITE_SUPABASE_URL origin (skips if unset)
npm run storybook      # component workshop on port 6006
```

Dev server port is **5174**, not Vite's default 5173 — that port is reserved for game-tracker running alongside. `strictPort` is set, so a clash fails instead of shifting ports. Playwright's baseURL and webServer match 5174.

Git hooks (husky): pre-commit runs openspec validate + format:check + lint + test; pre-push runs build + test:e2e. E2e needs browsers installed once via `npx playwright install`.

## CI

GitHub Actions (`.github/workflows/`): `ci.yml` runs openspec validate (and fails on active changes with incomplete tasks), format:check, lint, `verify:csp` (against the `VITE_SUPABASE_URL` repo secret; skips when unset), unit tests, build, `npm audit`, then a 3-browser Playwright job (with dummy Supabase env vars). No deploy step — deploys are handled outside CI. `codecov.yml` uploads coverage (needs `CODECOV_TOKEN`; upload failure doesn't fail CI).

## OpenSpec

Spec-driven development via [OpenSpec](https://github.com/Fission-AI/OpenSpec) (`openspec/` dir, `spec-driven` schema). Change proposals live in `openspec/changes/`, accepted specs in `openspec/specs/`. Start a change with the `/openspec-propose "idea"` skill; archive completed changes with `/openspec-archive-change` (or `npx openspec archive`). `npx openspec validate --all` runs in pre-commit. OpenSpec 2 installs skills only (no slash commands), into `.agents/skills/` and `.claude/skills/`; both are git-ignored — regenerate on a fresh clone with `npx openspec init --scope project --tools claude`, and refresh after an OpenSpec upgrade with `npx openspec update`. The `tar` override in `package.json` patches advisories that reach us only through openspec's `skills` dependency (which pins `tar@^7`); drop it once `skills` moves to `tar@8`.

## Architecture

- **Styling via design tokens.** `src/styles/design-tokens.json` is the source of truth; Style Dictionary generates `src/styles/tokens.css` (git-ignored by Prettier, header says do not edit). Consume tokens as CSS variables (`var(--color-primary)`). Never edit `tokens.css` directly; edit the JSON and run `npm run build:tokens` (the dev script watches automatically).
- **Supabase client** is a singleton in `src/lib/supabase.ts`, configured with a 10-second fetch timeout. Env vars `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` come from `.env.local` (see `.env.example`). The project is the shared JonZone Supabase project (`dbbdryylhkpwznhbsxuv`, `game-tracker-db`), also used by game-tracker and toy-tracker. Migrations live in the separate [`jonzone-supabase`](https://github.com/jchiam/jonzone-supabase) repo (`<timestamp>_tcg_<change>.sql`); never add a `supabase/` directory or migrations here. This app's tables go in the `tcg` schema (exposed under Dashboard → Data API before the client can query it) and reference the shared `public.user_profiles(id)`, whose rows the `on_auth_user_created` trigger provisions at sign-up — the app never creates or upserts profile rows. RLS policies scope by `(select auth.uid())::text`.
- **Directory roles:** `src/pages/` route-level components, `src/components/` reusable UI, `src/services/` data access wrappers, `src/lib/` clients and domain logic, `src/hooks/` custom hooks. Unit tests are colocated (`*.test.tsx` next to source); Playwright specs live in `tests/` and are excluded from Vitest.
- **Path alias:** `@/` maps to `src/` (configured in both Vite and tsconfig).
- **Test setup** (`src/test/setup.ts`) silences `console.warn`/`console.error` globally; MSW server lifecycle is managed per-test-file, not in global setup.
- **Vercel deploy:** `vercel.json` holds SPA rewrites and CSP headers. When adding an external service (Supabase project URL, image CDN), its origin must be added to `connect-src`/`img-src` there or production requests will be blocked. `npm run verify:csp` (also in CI) checks the Supabase origin is present in `connect-src`.

## Conventions

- TypeScript strict mode with `erasableSyntaxOnly`, `noUnusedLocals`, `verbatimModuleSyntax` — imports of types must use `import type`.
- Prettier enforced through ESLint (`prettier/prettier: error`); `no-console` warns except `warn`/`error`.
- Tests import Vitest APIs explicitly (`import { describe, it, expect } from 'vitest'`) even though `globals: true` is set, so `tsc -b` passes without vitest types in tsconfig.
- `allowScripts` in `package.json` lists the dependencies whose install scripts npm 11 may run (others print an "install scripts not yet covered by allowScripts" warning on install): only `esbuild` (its postinstall checks its platform binary). Add entries with `npm approve-scripts --no-allow-scripts-pin <pkg>` (name-only, so version bumps need no re-approval), and only for well-known build tools.
