# TypeScript / JavaScript Security

> Extends [common/security.md](../common/security.md). Web-specific security (CSP, XSS, CSRF, cookies, headers) lives in [web/security.md](../web/security.md).

## Secret Management (Node)

```ts
const apiKey = process.env.OPENAI_API_KEY;
if (!apiKey) throw new Error("OPENAI_API_KEY not configured");
```

- Validate env vars at startup with a Zod schema — fail fast and surface all missing keys at once
- In browser code, **only** `NEXT_PUBLIC_` / `VITE_` prefixed vars are safe; anything secret must stay on the server

## Runtime Validation

Every external boundary gets a Zod (or Valibot) schema: HTTP handlers, queue consumers, CLI args, file loaders. Never trust `JSON.parse` output as typed.

## Dangerous APIs

- Never pass untrusted input to `eval`, `new Function`, `vm.runIn*`, or template literals that build SQL / shell / HTML
- Use parameterized queries (Prisma, Drizzle, pg) — never string-concatenate SQL
- `child_process.exec` with user input is a shell injection; use `execFile` or `spawn` with an argv array

## Prototype Pollution

- When merging user-supplied objects, filter out `__proto__`, `constructor`, `prototype`
- Prefer `Object.create(null)` for dictionaries; avoid `lodash.merge` on untrusted input (use `lodash.mergeWith` with a safe customizer or a vetted alternative)

## Dependency Hygiene

```bash
pnpm audit                # or npm/yarn audit
pnpm dlx npm-check-updates # review major bumps
```

- Enable Dependabot / Renovate
- Pin `engines` in `package.json`
- Use `pnpm` with `packageExtensions` disabled unless needed, to avoid unintended hoisting
