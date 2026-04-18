# Security

Universal security rules that apply to **every** project (CLI, library, service, or frontend). Language- and stack-specific rules extend this file.

## Secret Management

- NEVER hardcode secrets (API keys, tokens, passwords, connection strings)
- ALWAYS read secrets from environment variables or a secret manager
- Validate that required secrets are present at startup; fail fast if missing
- Rotate any secret that may have been committed or exposed
- Keep `.env*` files out of version control; commit a redacted `.env.example`

## Input Validation at Boundaries

- Treat any external input as untrusted: CLI args, HTTP payloads, file contents, env vars, IPC messages
- Validate with a schema library where available; fail with a clear error
- Normalize before validating (trim, decode) — never the other way around

## Error Handling

- Log full context server-side; surface generic messages to users
- Never include stack traces, SQL, file paths, or secrets in user-facing errors
- Do not swallow errors silently

## Dependency Hygiene

- Enable automated vulnerability scanning in CI (Dependabot / Renovate / `npm audit` / `pip-audit` / `cargo audit`)
- Pin direct dependencies; review transitive updates before merging
- Audit new dependencies for license, maintenance, and supply-chain risk

## Least Privilege

- Run processes with the minimum permissions they need (user, file, network, DB role)
- Scope tokens and API keys narrowly (per-service, read-only where possible)
- Avoid `*` / broad IAM policies; enumerate resources explicitly

## Commit Checklist

Before any commit that touches security-sensitive code:

- [ ] No hardcoded secrets in source or tests
- [ ] All external input is validated
- [ ] Errors don't leak sensitive data
- [ ] New dependencies reviewed; lockfile updated
- [ ] Auth / authorization paths reviewed if changed
