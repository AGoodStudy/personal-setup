# Animation

Default to **Framer Motion** for component-level animation. For pure CSS effects (hovers, simple transitions), use CSS custom properties + `transition` / `@keyframes`.

## Animatable Properties

Animate compositor-friendly properties only: `transform`, `opacity`, `clip-path`, `filter` (sparingly).

Avoid: `width`, `height`, `top`, `left`, `margin`, `padding`, `border`, `font-size` — these trigger layout.

## List Enter/Exit

```tsx
import { motion, AnimatePresence } from "framer-motion";

export function AnimatedList({ items }: { items: Item[] }) {
  return (
    <AnimatePresence>
      {items.map((item) => (
        <motion.div
          key={item.id}
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -20 }}
          transition={{ duration: 0.3 }}
        >
          <ItemCard item={item} />
        </motion.div>
      ))}
    </AnimatePresence>
  );
}
```

`key` must be stable per item. `AnimatePresence` requires direct `motion.*` children.

## Modal / Overlay

```tsx
export function Modal({
  isOpen,
  onClose,
  children,
}: {
  isOpen: boolean;
  onClose: () => void;
  children: React.ReactNode;
}) {
  return (
    <AnimatePresence>
      {isOpen && (
        <>
          <motion.div
            className="modal-overlay"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            onClick={onClose}
          />
          <motion.div
            className="modal-content"
            role="dialog"
            aria-modal="true"
            initial={{ opacity: 0, scale: 0.95, y: 16 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.95, y: 16 }}
            transition={{ duration: 0.2, ease: "easeOut" }}
          >
            {children}
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}
```

For real modal behavior (focus trap, scroll lock, backdrop click), pair this with a headless dialog (Radix Dialog, React Aria, Headless UI) — see `accessibility.md`.

## Layout Animations

```tsx
<motion.div layout>
  {expanded ? <DetailedView /> : <CompactView />}
</motion.div>
```

`layout` automatically animates between layout changes. Pair with `LayoutGroup` for shared elements across siblings.

## Respect `prefers-reduced-motion`

```tsx
import { useReducedMotion } from "framer-motion";

const shouldReduce = useReducedMotion();

<motion.div
  animate={shouldReduce ? { opacity: 1 } : { opacity: 1, y: 0 }}
  initial={shouldReduce ? { opacity: 0 } : { opacity: 0, y: 20 }}
/>;
```

Or in CSS:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Scroll-Linked Animation

For scroll-triggered effects, prefer `motion`'s `useScroll` + `useTransform`, or modern CSS `animation-timeline: view()` where supported. Avoid hand-wired scroll listeners that fight the browser.

## Timing & Easing Tokens

Pull values from CSS variables (`--duration-normal`, `--ease-out-expo`) so motion is consistent across the app. Don't hand-pick `cubic-bezier` per component.
