# Web Coding Style

> Extends [common/code-style.md](../common/code-style.md) and [typescript/code-style.md](../typescript/code-style.md). Covers the UI layer (React / JSX / CSS / HTML). Deep dive: skill `frontend-patterns`.

## File Organization

Organize by feature/surface, not by file type.

```text
src/
├── components/
│   ├── hero/
│   │   ├── Hero.tsx
│   │   ├── HeroVisual.tsx
│   │   └── hero.css
│   └── ui/
│       ├── Button.tsx
│       └── SurfaceCard.tsx
├── hooks/
│   ├── useReducedMotion.ts
│   └── useScrollProgress.ts
├── lib/
│   ├── animation.ts
│   └── color.ts
└── styles/
    ├── tokens.css
    └── global.css
```

## CSS Custom Properties

Define design tokens as variables. Never hardcode palette/typography/spacing repeatedly.

```css
:root {
  --color-surface: oklch(98% 0 0);
  --color-accent: oklch(68% 0.21 250);
  --text-base: clamp(1rem, 0.92rem + 0.4vw, 1.125rem);
  --space-section: clamp(4rem, 3rem + 5vw, 10rem);
  --duration-normal: 300ms;
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
}
```

## Animation-Only Properties

Animate compositor-friendly properties: `transform`, `opacity`, `clip-path`, `filter` (sparingly).

Avoid animating layout-bound properties: `width`, `height`, `top`, `left`, `margin`, `padding`, `border`, `font-size`.

## Semantic HTML First

Reach for semantic elements before generic `div` stacks.

```html
<header>
  <nav aria-label="Main navigation">...</nav>
</header>
<main>
  <section aria-labelledby="hero-heading">
    <h1 id="hero-heading">...</h1>
  </section>
</main>
<footer>...</footer>
```

## Naming

- Components: `PascalCase` (`ScrollySection`, `SurfaceCard`)
- Hooks: `use` prefix (`useReducedMotion`)
- CSS classes: `kebab-case` (or utility classes)
- Animation timelines: `camelCase` with intent (`heroRevealTl`)

## React Props

- Define props with a named `interface` or `type`; type callback props explicitly
- Do not use `React.FC` — it adds nothing and hurts generics
- Destructure props in the signature; avoid `props.` accessors inside the body

```tsx
interface UserCardProps {
  user: User;
  onSelect: (id: string) => void;
}

export function UserCard({ user, onSelect }: UserCardProps) {
  return <button onClick={() => onSelect(user.id)}>{user.email}</button>;
}
```
