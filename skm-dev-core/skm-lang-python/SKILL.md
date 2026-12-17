---
name: skm-lang-python
description: Python rules for each phase of the skm-dev-core workflow (config, conventions, traps, database, security, tests, verification). Preloaded by skm-python-developer. Not for direct use.
user-invocable: false
---

# Python rules

Apply together with `skm-dev-core`. Sections follow its phases.

## Phase 1: Project config to check

`pyproject.toml`, `setup.cfg`, requirements files, ruff, mypy, pytest config, pre-commit config. Learn the Python version, formatter, line length, and test layout.

## Phase 2: Implement

### Code quality

- Where the project has no convention, use PEP 8.
- Type hints on all new and changed function signatures. Use modern syntax compatible with the project's Python version. Avoid `Any` unless unavoidable.
- Short, accurate docstrings on new public functions, classes, and modules: what it does, parameters, return value, exceptions raised.
- Remove debug prints you introduced.
- Use enums or dataclasses/pydantic models where the project already does.

### Correctness traps to avoid

- No mutable default arguments. No bare `except:`. No `except Exception` that swallows errors silently.
- Use `is None` / `is not None`, not `== None`.
- Do not modify a list or dict while iterating it.
- Use `Decimal` for money, never float.
- Use timezone-aware datetimes (UTC) unless the project clearly does otherwise. Be careful with DST and month/year boundaries.
- Open files with an explicit encoding. Keep str and bytes separate.
- Be careful with truthiness: 0, empty string, and empty list are not the same as None.
- Do not shadow built-ins (`list`, `dict`, `id`, `type`, `input`).
- Beware of late-binding closures in loops and generators that can only be consumed once.

### Error handling and logging

- Raise and catch specific exceptions. Preserve the cause with `raise ... from e`.
- Fail loudly and early on invalid input at the boundaries. Validate type, range, length, and format of external input.
- Use the `logging` module with the project's logger setup, not `print`. Log enough context to debug, and never log secrets or personal data.
- Always set timeouts on network calls. Add retries with backoff only when the plan calls for it and the operation is safe to repeat.
- Clean up resources with `with` context managers (files, connections, locks, temp files).

### Database and SQL (very important)

- Always use parameterized queries or the ORM. Never build SQL with f-strings, `%`, `+`, or `.format()` using external values.
- Calling stored procedures: pass parameters as parameters, never concatenate them into the call string. Check the procedure's definition for its parameter names, types, result sets, and side effects before calling it.
- Keep transactions explicit and as short as possible. Commit on success, roll back on failure, and make sure connections are always closed or returned to the pool.
- Avoid N+1 query patterns. Fetch in batches. Never load huge result sets fully into memory: stream or paginate.
- Do not change database, stored procedures, or data unless the plan explicitly says so. When it does, make the change reversible and note the deployment order in your report.
- Never run write or destructive statements against any real database to "test". Use a test database, fixtures, or mocks.

### Security

- Never use `eval`, `exec`, `pickle.load` on untrusted data, `yaml.load` without a safe loader, `subprocess` with `shell=True`, or `os.system` with external input.
- Guard against path traversal when building file paths from user input.
- Do not disable TLS verification. Use `secrets` for security-related randomness, not `random`.
- Do not log or return sensitive data unnecessarily.

### Performance

- Do not optimize prematurely, but avoid obvious waste: repeated work inside loops, repeated database or network calls, string concatenation in loops (use join), list membership checks on large lists (use a set).
- In async code never block the event loop. Await every coroutine. Bound concurrency with a semaphore when fanning out.

## Phase 3: Tests

- The test framework is usually pytest; use whatever the project already uses.

## Phase 4: Verification steps (in this order)

1. The formatter (for example `ruff format` or `black`) on the files you changed, only if the project uses one.
2. The linter: `ruff check` (or `flake8`/`pylint` as the project uses).
3. The type checker: `mypy` or `pyright` if configured.
4. The tests: first the tests for the changed area, then the broader suite if it is reasonably fast.

## Final report

- **"Tests:**" give the exact results of the tests, linter, and type checker you ran.