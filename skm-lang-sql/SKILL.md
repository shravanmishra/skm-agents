---
name: skm-lang-sql
description: SQL rules layered onto skm-dev-core — project config, conventions, correctness traps, transaction safety, security, performance, test style, verification commands. Never executed against a real database. Preloaded alongside skm-dev-core. Not for direct use.
user-invocable: false
---

# SQL rules (apply on top of skm-dev-core)

Preloaded together with [skm-dev-core](../skm-dev-core/SKILL.md), the global software engineering skill used by all language skills. Its global practices and the four-phase workflow (understand, implement, test, verify, report) always apply; this skill adds only the language-specific rules. Where this skill is more specific or says otherwise, it wins.

## Phase 1: project config to check

- The migrations folder and naming/numbering convention the project uses.
- Target dialect and version (T-SQL, PL/pgSQL, MySQL, etc.) from existing scripts.

## Phase 2 sections

### Conventions

- Match the project's dialect, casing, and indentation; explicit column lists, never `SELECT *` in committed code.
- CTEs and small statements for readability; comments explain intent, not mechanics.

### Correctness traps

- NULL semantics (`NOT IN` with NULLs, three-valued logic), implicit type conversions, integer division.
- Unbounded `UPDATE`/`DELETE` without a verified `WHERE`; off-by-one pagination.

### Error handling / transaction safety

- Wrap multi-statement changes in explicit transactions; keep them short.
- Migrations idempotent and re-runnable where the dialect allows (`IF NOT EXISTS`, guards).
- Row-count guards or dry-run counts before destructive updates; mention the expected count in the report.

### Database (hard rules for SQL)

- Never execute against a real database; produce scripts and verification queries for a human to run.
- Parameterized inputs in application code; in scripts, never concatenate identifiers or values.

### Security

- No credentials, tokens, or connection strings in scripts; least-privilege objects; no `GRANT` beyond what the plan asks.

### Performance

- Review index impact of new predicates; set-based operations over cursors and loops.
- Check `EXPLAIN`/execution plan when the project provides one; mention lock impact on hot tables.

## Phase 3: test style

- Syntax-check with whatever tooling exists (parser, linter, dev-database dry run); never run against production.
- Provide verification queries (counts, checksums) alongside destructive or backfill scripts.

## Phase 4: verification commands

In order, whatever exists in the project: SQL linter/parser check, dev-environment dry run. If none exist, say so in the report. Fix everything you caused.

## Hard rules (extra)

- No `TRUNCATE`, `DROP`, or unbounded `DELETE`/`UPDATE` without an explicit plan step and a verified `WHERE`.
- No renaming or dropping database objects unless the plan says so.