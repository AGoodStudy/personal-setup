# TypeScript / JavaScript Patterns

> Extends [common/patterns.md](../common/patterns.md). Language-level patterns for any TS/JS code. React / frontend-specific patterns live in [web/patterns.md](../web/patterns.md).

## API Response Envelope

Prefer a discriminated union over a wide optional shape — it forces exhaustive handling at call sites.

```ts
type ApiResponse<T> =
  | { success: true; data: T; meta?: Pagination }
  | { success: false; error: { code: string; message: string } };

interface Pagination {
  total: number;
  page: number;
  limit: number;
}
```

## Result / Either for Expected Failures

When a function can fail in a known, recoverable way, return a `Result` instead of throwing.

```ts
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };
```

Reserve `throw` for **unexpected** failures (programmer error, invariant violation).

## Repository Pattern

Encapsulate storage; keep business logic dependent on the interface, not the implementation.

```ts
interface Repository<TEntity, TId = string> {
  findAll(): Promise<TEntity[]>;
  findById(id: TId): Promise<TEntity | null>;
  create(input: Omit<TEntity, "id">): Promise<TEntity>;
  update(id: TId, patch: Partial<TEntity>): Promise<TEntity>;
  delete(id: TId): Promise<void>;
}
```

## Module Boundaries

- Export types separately from implementations (`export type { User }`) to keep runtime bundles lean
- Barrel files (`index.ts`) are fine for a public-facing package, but avoid them inside apps — they hurt tree-shaking and tooling performance
- Never leak ORM row types across a layer boundary; map to a domain type at the edge

## Async

- Always `await` or explicitly `.catch` every returned promise; lint with `@typescript-eslint/no-floating-promises`
- Run independent work in parallel with `Promise.all`; use `Promise.allSettled` when partial failure is acceptable
- Prefer `AbortSignal` over manual cancellation flags

## Null vs Undefined

- Pick one to represent "absent" in a codebase — TS community convention is `undefined` for "missing" and `null` for "explicitly empty"
- Don't return `T | null | undefined` from the same function
