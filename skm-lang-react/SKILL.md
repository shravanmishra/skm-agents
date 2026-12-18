---
name: skm-lang-react
description: React / TypeScript rules layered onto skm-dev-core — project config, conventions, correctness traps, error handling, database, security, performance, test style, verification commands. Preloaded alongside skm-dev-core. Not for direct use.
user-invocable: false
---

# React / TypeScript rules (apply on top of skm-dev-core)

Preloaded together with [skm-dev-core](../skm-dev-core/SKILL.md), the global software engineering skill used by all language skills. Its global practices and the four-phase workflow (understand, implement, test, verify, report) always apply; this skill adds only the language-specific rules. Where this skill is more specific or says otherwise, it wins.

## Phase 1: project config to check

- `package.json`, `tsconfig.json`, ESLint config, and the bundler config (Vite/Next/CRA) for scripts and strictness.
- Match the project's existing component, state, and data-fetching patterns instead of inventing new ones.

## Phase 2 sections

### Conventions

- Function components with hooks; TypeScript strict mode; small components with a single purpose.
- Derive state from props/state where possible; avoid duplicated or syncable state.
- Follow the project's styling and state-management choices (no new libraries without plan approval).

### Correctness traps

- Stale closures in callbacks/effects; missing effect cleanup for subscriptions and timers.
- Missing or index-based `key` in lists; setting state after unmount (guard async effects).
- Mutating state or props directly; over-memoizing everything.

### Error handling

- Handle async failures in data-fetching effects and surface errors in the UI.
- Error boundaries only where the project uses them; no silent catch-and-ignore.

### Database

- Not applicable to frontend code; API errors and empty states are the equivalent concern.

### Security

- No `dangerouslySetInnerHTML` without sanitization; never trust client-side validation for security.
- Keep secrets out of client bundles; environment variables are build-time visible to users.

### Performance

- Memoize only when profiling shows a cost; code-split heavy routes/components per the project's pattern.

## Phase 3: test style

- Vitest/Jest plus React Testing Library per the project; test behavior and accessibility, not implementation details.
- Mock network boundaries (fetch/HTTP client), not the component under test.

## Phase 4: verification commands

In order, whatever exists in the project: `tsc --noEmit`, ESLint run, test runner (`vitest run` / `jest`), production build. Fix everything you caused.

## Hard rules (extra)

- No `any` without an explicit justification comment.
- No new dependencies without plan approval.