---
name: skm-lang-web
description: Angular / TypeScript / HTML / SCSS rules layered onto skm-dev-core — project config, conventions, correctness traps, error handling, database, security, performance, test style, verification commands. Preloaded alongside skm-dev-core. Not for direct use.
user-invocable: false
---

# Web (Angular / TypeScript / HTML / SCSS) rules (apply on top of skm-dev-core)

Preloaded together with [skm-dev-core](../skm-dev-core/SKILL.md), the global software engineering skill used by all language skills. Its global practices and the four-phase workflow (understand, implement, test, verify, report) always apply; this skill adds only the language-specific rules. Where this skill is more specific or says otherwise, it wins.

## Phase 1: project config to check

- `angular.json`, `tsconfig.json`, `package.json`, `.browserslistrc` for Angular version, standalone vs modules, and scripts.
- Match the project's existing component structure, state, and styling patterns.

## Phase 2 sections

### Conventions

- Standalone components if the project uses them, otherwise follow its module layout; TypeScript strict.
- Smart (container) vs dumb (presentational) components per the project's split; small templates.
- SCSS scoped to the component and organized per existing conventions; no global styles unless the project has them.

### Correctness traps

- Unsubscribed subscriptions / leaked timers: tear down in `ngOnDestroy` or use `TakeUntilDestroyed`/async pipe.
- Template-triggered getters and heavy computation in templates; mutating `@Input()` values; change-detection surprises with default strategy.

### Error handling

- Handle HTTP error paths in services; surface user-facing error and empty states in templates.
- No silent catch-and-ignore in components.

### Database

- Not applicable to frontend code; API errors and empty states are the equivalent concern.

### Security

- Bind values, never raw HTML; no `innerHTML`/`bypassSecurityTrust*` without sanitization and plan approval.
- Keep secrets out of the bundle; respect CSP.

### Performance

- `trackBy`/`*track` for lists, lazy-loaded routes, on-push change detection where the project uses it.
- Avoid unnecessary observables and repeated HTTP calls in templates.

## Phase 3: test style

- The project's existing runner (Karma/Jest/Vitest); component tests for behavior and rendering, not implementation details.
- Mock HTTP boundaries with the project's existing testing utilities.

## Phase 4: verification commands

In order, whatever exists in the project: build (`ng build` or `npm run build`), lint, test run. Fix everything you caused.

## Hard rules (extra)

- No new dependencies without plan approval.
- No `any` types without an explicit justification comment.