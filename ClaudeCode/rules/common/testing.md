# Testing

Universal testing rules. Language- and stack-specific rules extend this file with their framework of choice.

## Test Types

Pick the types that make sense for the project — not every codebase needs all of them:

- **Unit tests** — pure functions, utilities, components in isolation
- **Integration tests** — modules talking to real or faked collaborators (DB, HTTP, filesystem)
- **E2E tests** — critical user-facing flows, only where a UI or public API exists
- **Contract tests** — for services with external consumers

A library or CLI tool rarely needs E2E. A static site rarely needs integration tests. Choose deliberately.

## What to Test

- Business logic, edge cases, error paths, and regressions for every bug fix
- Module boundaries and public APIs
- Anything that broke once — add a test before fixing

## What Not to Test

- Trivial getters / setters / pure re-exports
- Thin delegations that just forward to another well-tested function
- Framework internals or third-party library behavior
- Implementation details that change with every refactor

## Coverage

- 80% line coverage is a **useful benchmark**, not a gate
- 100% on critical paths (payments, auth, data integrity) matters more than a global average
- Prefer fewer meaningful tests over many shallow ones

## Workflow

- **Write a test first** whenever you're fixing a bug — it should fail, then pass once fixed
- For new features, TDD is recommended but not mandatory; at minimum, add tests in the same change that introduces the code
- When a test fails: fix the implementation, not the test (unless the test is provably wrong)

## Hygiene

- Tests must be deterministic — no real network, real clock, or shared mutable state
- Each test sets up and tears down its own fixtures
- Name tests by behavior (`returns 404 when user missing`), not by function name
