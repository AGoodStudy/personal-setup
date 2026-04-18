# Web Security

> Extends [common/security.md](../common/security.md) and [typescript/security.md](../typescript/security.md). Covers browser- and HTTP-layer concerns.

## Content Security Policy

Always ship a production CSP. Use a per-request nonce for scripts instead of `'unsafe-inline'`.

```text
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{RANDOM}' https://cdn.jsdelivr.net;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  img-src 'self' data: https:;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://*.example.com;
  frame-src 'none';
  object-src 'none';
  base-uri 'self';
```

Adjust origins per project. Don't cargo-cult this block unchanged.

## Security Headers

```text
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Resource-Policy: same-origin
```

## XSS Prevention

- Never inject unsanitized HTML
- Avoid `innerHTML` / `dangerouslySetInnerHTML`; if unavoidable, sanitize with **DOMPurify** first
- Escape dynamic template values; trust only values that round-tripped through a schema
- Treat `href` / `src` with user-controlled origins as XSS vectors (`javascript:` URLs)

## CSRF

- Use SameSite cookies (`Lax` default; `Strict` for auth-bearing cookies)
- Add a per-session CSRF token to state-changing form submissions unless the endpoint is strictly `Bearer`-authenticated
- Prefer short-lived JWTs in `httpOnly; Secure; SameSite=Strict` cookies over `localStorage`

## Forms & Rate Limiting

- Validate on both client (UX) and server (trust)
- Rate-limit auth, signup, password reset, and any write endpoint
- Prefer honeypots / light bot checks over heavy CAPTCHAs

## Third-Party Scripts

- Load async
- Pin versions and use Subresource Integrity (SRI) when served from a CDN
- Audit quarterly; self-host critical dependencies when practical
