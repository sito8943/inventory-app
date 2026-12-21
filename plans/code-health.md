# Code health plan — Inventory

Date: 2026-12-21

Status: **planned**

Summary: Inventory is the least equipped app: no tests, no CI, no CLAUDE.md/AGENTS.md, no `.env.example`, no lint/format scripts, and `@sito/dashboard` 0.0.38 (the others use 0.4.x with `@sito/dashboard-app`). Last commit is 2026-04-26. Five uncommitted files in `src/` belong to someone else: not touched. Read was grep-based plus `jscpd` (4 clones, 0.88%).

## Top gaps

1. No guardrails: no `test`/`lint`/`format` scripts (`package.json:6-12` only `dev build preview tauri`), 0 test files, no `.github/`, so nothing checks a change.
2. Wrong copy-paste: `useMovementsList.tsx:31-36` logs "loading categories from cache" (same text in all 6 list/common hooks) and throws "No cached categories available" (copied from categories); the same list/common hook pair exists three times (`useMovements`, `useProducts`, `useCategories`) — 3 copies, candidate for one generic `useCachedList`.
3. Silent failures: `TauriClient.ts:28` catch only `console.error` (file write fails, caller thinks it worked); `DesktopToolbar.tsx:16` swallows window init error; list queries fall back to cached data after an API error with only `console.warn` (`useMovementsList.tsx:31`, 6 hooks) and no "showing stale data" state.
4. Env: `VITE_API_URL`, `VITE_CONFIG_FILE`, `VITE_CONFIG_LOCAL_CACHE` are read (`src/config.ts`) but there is no `.env.example`; no `packageManager`, `engines` or `.nvmrc`.
5. Old lib: `@sito/dashboard` 0.0.38 and no `@sito/ui`/`@sito/app-core`; helpers here may duplicate lib code (not verified — needs a diff against `lib/`).
6. One TODO without ticket in Rust: `src-tauri/src/lib.rs:20` `.expect("TODO: panic message")` (blame 2025-06-05, 6.5 months).

## Checklist

| # | Check | Status | Evidence | Fix |
| --- | --- | --- | --- | --- |
| 1 | TODO/FIXME without ticket | Partial | 1 in `src-tauri/src/lib.rs:20` (2025-06-05); 0 in `src` | Replace with a real panic message |
| 2 | Wrong abstraction | Partial | triplicated list/common hooks (`src/hooks/queries/use{Movements,Products,Categories}/`, diff after rename ~56 lines); no flag params found | One generic cached-list hook; do not share more |
| 3 | Duplicated helpers | Partial | jscpd 4 clones (0.88%), `useProductsList` vs `useMovementsList` vs `useCategoriesList`; duplicates of `@sito/*` not verified | Generic hook; then audit against `lib/` |
| 4 | Silent fake success | Partial | `TauriClient.ts:28`, `DesktopToolbar.tsx:16`, `FileCacheProvider.tsx:31-44` (writes `{}` after failure), cache fallbacks in 3 list hooks; `?? []` in `Page.tsx:70`, `Products.tsx:103`; no mock data | Throw/notify on file write failure; show stale-data notice |
| 5 | Lint guard | Partial | `eslint.config.js` with recommended (has `no-empty`) but no `lint` script, no `--max-warnings 0`, no TODO rule, no jscpd | Add `lint`, `format`, `format:check` scripts (`prettier.json` is non-standard name) |
| 6 | One-command setup | Missing | README is 2 lines; no `.env.example`; no `packageManager`/`.nvmrc`; npm lockfile only | README with install/dev/tauri; add `.env.example`, `.nvmrc` |
| 7 | CI | Missing | no `.github/` | Add `ci.yml`: install, lint, test, build (copy from notes, actions v7/v6) |
| 8 | Agent docs | Missing | no CLAUDE.md/AGENTS.md | Short CLAUDE.md: commands, structure, "load `sito-web`, search before writing a helper" |

## Steps

1. **S** — Docs + env: `.env.example`, `.nvmrc`, README commands, short `CLAUDE.md`. Files: repo root.
2. **S** — Scripts: add `lint`, `format`, `format:check`, `typecheck`; fix the findings they surface (keep fixes separate). Files: `package.json`, `eslint.config.js`.
3. **M** — CI workflow with install/lint/build (tests once step 6 lands). File: `.github/workflows/ci.yml`.
4. **S** — Fix copy-paste messages in `useMovementsList.tsx` and the `src-tauri` TODO.
5. **M** — Make failures visible: `TauriClient.ts`, `FileCacheProvider.tsx`, stale-data notice for cache fallback in the 3 list hooks (after step 6).
6. **M** — Add Vitest + first tests for cache fallback and hooks; then extract one generic cached-list hook.
7. **L** — Plan the `@sito/dashboard` 0.0.38 → current migration (see `../dashboard-app-migration-wallet-period-calendar.md`); out of scope here.
