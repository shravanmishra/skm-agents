---
name: skm-lang-csharp
description: C# / .NET rules layered onto skm-dev-core — project config, conventions, correctness traps, error handling, database, security, performance, test style, verification commands. Preloaded alongside skm-dev-core. Not for direct use.
user-invocable: false
---

# C# / .NET rules (apply on top of skm-dev-core)

Preloaded together with [skm-dev-core](../skm-dev-core/SKILL.md), the global software engineering skill used by all language skills. Its global practices and the four-phase workflow (understand, implement, test, verify, report) always apply; this skill adds only the language-specific rules. Where this skill is more specific or says otherwise, it wins.

## Phase 1: project config to check

- `*.sln`, `*.csproj`, `Directory.Build.props`, `.editorconfig` for target framework, nullable settings, and analyzers.
- Existing style/analyzers (Roslynator, StyleCop, built-in analyzers): match them, do not introduce new ones.

## Phase 2 sections

### Conventions

- Target the project's existing C# version and framework; nullable reference types on if the project has them on.
- Follow .NET naming: PascalCase for public members and types, `_camelCase` for private fields, `I` prefix for interfaces only if the project uses it.
- Inject dependencies through the existing DI container; no `new` for registered services.

### Correctness traps

- No `async void` except event handlers; never `.Result` or `.Wait()` (deadlocks); propagate `CancellationToken`.
- Dispose deterministically: `using` / `await using` for `IDisposable` / `IAsyncDisposable`.
- Watch for closure capture in loops, event handler leaks, and comparing strings/collections with `==`.
- Money and durations: `decimal` for money, `TimeSpan`/`DateTimeOffset` per project pattern.

### Error handling

- No empty catch blocks; catch at boundaries and translate, or let it bubble with context.
- Throw the most specific sensible exception type the project uses; rethrow with `throw;` not `throw ex;`.

### Database

- Parameterized commands only (EF Core or `SqlParameter`); never concatenate values or identifiers into SQL.
- Migrations only if the plan asks; one logical migration per change.

### Security

- No secrets in `appsettings*.json` committed to the repo; use user-secrets or environment config.
- Validate and encode untrusted input at the boundary.

### Performance

- Avoid LINQ inside hot loops and repeated enumeration; buffer when it matters.
- Propagate cancellation into I/O-bound calls.

## Phase 3: test style

- xUnit/NUnit per the project's existing framework; arrange-act-assert.
- Mock boundaries with the project's existing mocking library; no real network or database in unit tests.

## Phase 4: verification commands

In order, whatever exists in the project: `dotnet build`, `dotnet test`. Fix everything you caused.

## Hard rules (extra)

- No `#pragma warning disable` to silence new warnings.
- No committing of local-only settings (`appsettings.Local.json`, `*.user`).