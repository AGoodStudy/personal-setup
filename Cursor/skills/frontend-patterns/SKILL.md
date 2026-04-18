---
name: frontend-patterns
description: Modern React/Next.js patterns for maintainable, performant, accessible UI. Use when building React/Next.js components, managing client/server state, fetching data, optimizing renders, building forms, or implementing accessible UI. Covers composition, custom hooks, state management (TanStack Query/SWR/Zustand), performance (memoization/lazy/virtualization), forms (React Hook Form + Zod), error boundaries, animation (Framer Motion), and a11y (focus, keyboard).
---

# Frontend Patterns

Modern React/Next.js patterns for maintainable, performant, accessible UI. Pairs with the always-on rules in `.cursor/rules/web-*.mdc`.

## Core Principles

1. **Compose, don't inherit** — build complex UI from small primitives + slots
2. **Right tool for the right state** — server, client, URL, and form state each have a dedicated solution
3. **Reach for libraries first** — never roll your own data fetching, form, or virtualization layer
4. **Optimize after you measure** — `useMemo`/`React.memo` are not free
5. **Accessible by default** — keyboard reachability, focus management, ARIA correctness

## Reference Index

| Topic                                                  | Reference                                                      |
| ------------------------------------------------------ | -------------------------------------------------------------- |
| Composition, compound components, render props         | [`references/components.md`](references/components.md)         |
| Custom hooks (`useToggle`, `useDebounce`, etc.)        | [`references/hooks.md`](references/hooks.md)                   |
| Server state, client state, when to use Context        | [`references/state-management.md`](references/state-management.md) |
| Memoization, code splitting, virtualization            | [`references/performance.md`](references/performance.md)       |
| React Hook Form + Zod, controlled inputs               | [`references/forms.md`](references/forms.md)                   |
| `ErrorBoundary` class + library options                | [`references/error-boundaries.md`](references/error-boundaries.md) |
| Framer Motion list, modal, presence patterns           | [`references/animation.md`](references/animation.md)           |
| Keyboard navigation, focus trap, ARIA                  | [`references/accessibility.md`](references/accessibility.md)   |

## Default Stack (Recommended)

Use these unless a project mandates otherwise.

| Concern        | Choice                            |
| -------------- | --------------------------------- |
| Server state   | **TanStack Query** (or SWR)       |
| Client state   | **Zustand** (or Jotai/signals)    |
| Forms          | **React Hook Form** + **Zod**     |
| Routing        | Framework-native (Next.js, etc.)  |
| Animation      | **Framer Motion**                 |
| Virtualization | **`@tanstack/react-virtual`**     |

## Anti-Patterns

- Hand-rolling `useQuery`-style hooks instead of using TanStack Query / SWR
- Putting server data into `Context` or Redux and re-implementing cache invalidation
- Memoizing everything "just in case" — measure first
- Animating `width`/`height`/`top`/`left` instead of `transform`/`opacity`
- Custom `role`s or skipping focus management on modals/menus

**Remember**: choose patterns that fit project complexity. Smaller apps don't need every pattern in this skill.
