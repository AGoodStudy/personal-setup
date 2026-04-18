# TypeScript / JavaScript Testing

> Extends [common/testing.md](../common/testing.md). Frontend-specific testing (visual regression, a11y, Playwright E2E) lives in [web/testing.md](../web/testing.md).

## Framework

- **Vitest** for new projects — faster, native ESM, same API as Jest
- **Jest** for existing projects; migrate only when the cost is justified
- **tsx** / **node --test** are fine for tiny CLIs where a test framework is overkill

## Running

```bash
vitest run                    # CI mode, single pass
vitest                        # watch mode
vitest run --coverage         # v8 coverage
vitest run -t "pattern"       # filter by test name
```

## Structure

- Co-locate tests next to source: `foo.ts` → `foo.test.ts`
- Keep fixtures in `__fixtures__/` adjacent to tests
- Share setup via `vitest.setup.ts`; register it in `vitest.config.ts`

## Assertions & Mocks

- Use the built-in matchers; reach for `expect.soft` to report multiple failures per test
- Prefer **fakes** (in-memory implementations) over jest-style deep mocks
- Use `vi.useFakeTimers()` for anything time-dependent; never `sleep`

## Coverage

```jsonc
// vitest.config.ts — coverage.exclude
["**/*.config.*", "**/dist/**", "**/*.d.ts", "**/__fixtures__/**"]
```

Track `lines`, `branches`, `functions` — not just lines.

## API / Integration

- Use **MSW** to stub outbound HTTP in both Node and browser tests
- For DB integration, start a real instance (Testcontainers, Docker Compose) — ORMs' in-memory modes lie about behavior
