---
name: skm-lang-go
description: Go rules layered onto skm-dev-core — project config, conventions, correctness traps, error handling, database, security, performance, test style, verification commands. Preloaded alongside skm-dev-core. Not for direct use.
user-invocable: false
---

# Go rules (apply on top of skm-dev-core)

Preloaded together with [skm-dev-core](../skm-dev-core/SKILL.md), the global software engineering skill used by all language skills. Its global practices and the four-phase workflow (understand, implement, test, verify, report) always apply; this skill adds only the language-specific rules. Where this skill is more specific or says otherwise, it wins.

## Phase 1: project config to check

- `go.mod` for module path and Go version; `Makefile`, `.golangci.yml`, `gofmt` state.
- Match existing lint config; do not introduce new linters or formatters.

## Phase 2 sections

### Conventions

- `gofmt`-formatted code; idiomatic names, short receiver names consistent per type.
- `context.Context` as the first parameter of I/O-bound functions; propagate it.
- Small interfaces defined at the consumer, not the producer.

### Correctness traps

- Goroutine leaks: every goroutine has a stop path (context, done channel).
- Data races: run `go test -race`; never share mutable state without synchronization.
- Nil interface vs nil pointer; slice aliasing and `append` surprises; `defer` inside tight loops.

### Error handling

- Return errors, do not panic for expected failures; wrap with `fmt.Errorf("doing X: %w", err)`.
- Never discard returned errors with `_` unless the value is genuinely irrelevant and the project does so elsewhere.

### Database

- Parameterized placeholders only (`$1`, `?` per driver); never build queries with `fmt.Sprintf`.
- Rows closed with `defer rows.Close()`; check `sql.ErrNoRows` explicitly.

### Security

- No secrets in source; read from environment or the project's config mechanism.
- Use `crypto/subtle` for comparisons of secrets; parameterized queries everywhere.

### Performance

- Avoid allocations in hot paths (preallocate slices, reuse buffers where the project does); benchmark before optimizing.

## Phase 3: test style

- Table-driven tests; subtests via `t.Run`.
- Mock at interface boundaries with the project's existing pattern; no real network or database in unit tests.

## Phase 4: verification commands

In order, whatever exists in the project: `gofmt -l .`, `go vet ./...`, `golangci-lint run` (if configured), `go test ./... -race`. Fix everything you caused.

## Hard rules (extra)

- No global mutable state unless the project already uses it for this purpose.
- No `unsafe` without explicit plan approval.