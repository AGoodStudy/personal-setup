# Web Testing

> Extends [common/testing.md](../common/testing.md) and [typescript/testing.md](../typescript/testing.md). Covers UI- and browser-layer testing.

## Priority Order

### 1. Visual Regression

- Screenshot key breakpoints: 320, 768, 1024, 1440
- Cover hero sections, scrollytelling, and meaningful states (loading, empty, error)
- Test both themes if dark mode exists

### 2. Accessibility

- Automated axe run against every route in CI
- Manual keyboard-only pass on primary flows
- Verify reduced-motion and color-contrast branches

### 3. Performance

- Lighthouse (or equivalent) on meaningful pages; track Core Web Vitals in CI
- Budget bundle size; fail the build on large regressions

### 4. Cross-Browser

- Minimum matrix: Chrome, Firefox, Safari
- Exercise scrolling, motion, and graceful fallbacks

### 5. Responsive

- Test 320, 375, 768, 1024, 1440, 1920
- Verify no overflow, touch targets ≥ 44px, and touch interactions

## E2E with Playwright

```ts
import { test, expect } from "@playwright/test";

test("landing hero loads", async ({ page }) => {
  await page.goto("/");
  await expect(page.locator("h1")).toBeVisible();
});
```

- Prefer `getByRole` / `getByText` over CSS selectors
- Use `await expect(locator).toBeVisible()` — it auto-retries — never `waitForTimeout`
- Run traces on retry (`trace: "on-first-retry"`) to debug flakes fast

## Component Tests

- **React Testing Library** for component behavior — assert from the user's perspective (roles, text), not implementation details
- Prefer MSW over hand-rolled fetch mocks
- For visually-rich components, a visual regression snapshot often has more signal than a markup assertion

## Unit Tests

- Test utilities, data transforms, custom hooks (`@testing-library/react`'s `renderHook`)
- Visual regression supplements coverage targets; it does not replace them
