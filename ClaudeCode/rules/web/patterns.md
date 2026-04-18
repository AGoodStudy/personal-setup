# Web Patterns

> Extends [common/patterns.md](../common/patterns.md) and [typescript/patterns.md](../typescript/patterns.md). Covers React / frontend-specific patterns. Deep dive: skill `frontend-patterns`.

## Component Composition

- **Compose, don't inherit.** Build complex UI from small components and slots.
- **Compound components** for related UI sharing state (e.g. `<Tabs>`/`<Tabs.Trigger>`).
- **Render props / headless components** when behavior is shared but markup must vary; keep keyboard, ARIA, focus logic in the headless layer.
- **Container/presentational split** — containers own data and side effects; presentational components stay pure.

## State Management

Treat each concern with the right tool. **Do not roll your own** — use proven libraries.

| Concern      | Tooling                       |
| ------------ | ----------------------------- |
| Server state | TanStack Query, SWR, tRPC     |
| Client state | Zustand, Jotai, signals       |
| URL state    | search params, route segments |
| Form state   | React Hook Form (+ Zod)       |

- Never duplicate server state into client stores
- Derive values; do not store redundant computed state
- `Context + useReducer` is a fallback for tightly-scoped widgets, not a global store

## URL As State

Persist shareable state in the URL: filters, sort, pagination, active tab, search query.

## Data Fetching

- Use a server-state library (TanStack Query / SWR). It handles caching, stale-while-revalidate, dedup, retries, and optimistic updates for you.
- Fetch independent data **in parallel**; avoid parent-child request waterfalls.
- Prefetch likely next routes/states when justified.
- Optimistic updates: snapshot → apply → rollback on failure → surface error.

## Performance Defaults

- Memoize only when profiling proves a bottleneck (`useMemo`, `useCallback`, `React.memo`)
- Lazy-load heavy/below-the-fold components with `React.lazy` + `Suspense`
- Virtualize long lists (`@tanstack/react-virtual`)

## Accessibility (non-negotiable)

- Every interactive element is keyboard-reachable and operable
- Visible focus styles
- Correct ARIA roles; do not invent custom ones
- Manage focus on route changes, modal open/close

## Custom Hooks

Extract behavior — not markup — into hooks. Name them `useX`; return either a primitive, a tuple, or a small object.

```ts
import { useEffect, useState } from "react";

export function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);

  return debounced;
}
```
