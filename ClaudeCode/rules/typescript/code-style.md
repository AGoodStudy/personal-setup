# TypeScript / JavaScript Coding Style

> Extends [common/code-style.md](../common/code-style.md). Covers the language layer for any TS/JS code (Node services, CLIs, libraries, frontend). Deep dive: skill `frontend-patterns`.

## Language & Config

- Target Node ≥ 20 / evergreen browsers; use ESM (`"type": "module"`) unless a legacy toolchain forbids it
- Enable strict TS: `"strict": true`, `"noUncheckedIndexedAccess": true`, `"exactOptionalPropertyTypes": true`

## Types

- Annotate params and return types on every **exported** function; let inference handle local values
- `interface` for extensible object shapes; `type` for unions, intersections, mapped, utility types
- Prefer string-literal unions over `enum` unless enum interop is required
- Extract repeated inline shapes into named types

```ts
interface User {
  id: string;
  email: string;
}

type UserRole = "admin" | "member";
type UserWithRole = User & { role: UserRole };
```

## Avoid `any`

- Use `unknown` for untrusted input, then narrow
- Use generics when the type depends on the caller
- `any` is only acceptable at explicit FFI/legacy boundaries with a comment explaining why

```ts
function getErrorMessage(error: unknown): string {
  if (error instanceof Error) return error.message;
  return "Unexpected error";
}
```

## Immutability

Treat inputs as `Readonly`; return new values. Use `as const` for literal config and `readonly T[]` on public APIs that don't intend mutation.

```ts
function updateUser(user: Readonly<User>, name: string): User {
  return { ...user, name };
}
```

## Error Handling

- `try / catch` the narrowest block that can throw
- Narrow caught errors (`error instanceof Error`) before using them
- Re-throw a domain error rather than swallowing or string-wrapping

## Runtime Validation

Validate anything crossing a trust boundary with **Zod** (or Valibot). Infer static types from the schema — never duplicate them.

```ts
import { z } from "zod";

const userSchema = z.object({
  email: z.string().email(),
  age: z.number().int().min(0).max(150),
});

type UserInput = z.infer<typeof userSchema>;
const user: UserInput = userSchema.parse(input);
```

## Logging

- No `console.log` in production code paths — use `pino`, `winston`, or the platform logger
- Log structured data (objects), not concatenated strings
- `console.error` is acceptable inside CLI tools that write to stderr

## JavaScript Files

When TS migration isn't practical, keep types discoverable via JSDoc and align them with runtime behavior.

## Tooling

- **tsc** — type checking (`--noEmit` in CI)
- **ESLint** (flat config) + `@typescript-eslint` — linting
- **Prettier** — formatting
- **Vitest** or **Jest** — tests
- **pnpm** / **npm** — lockfile committed, `engines` pinned

## Anti-Patterns

- `// @ts-ignore` without a comment explaining why
- Non-null assertion `!` on values you haven't actually checked
- `Object.assign(target, src)` over `{...target, ...src}`
- Default exports for anything other than a single top-level module
- `require()` in ESM files
