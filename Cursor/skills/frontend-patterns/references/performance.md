# Performance

> Measure first. React DevTools Profiler / Lighthouse / `web-vitals` tell you where the cost is.
> `useMemo`/`React.memo` are not free — they add memory and dependency-tracking work.

## Memoization (Use Sparingly)

```tsx
// Good — expensive computation
const sortedItems = useMemo(
  () => [...items].sort((a, b) => b.score - a.score),
  [items],
);

// Good — function passed to a memoized child
const handleSelect = useCallback((id: string) => {
  setSelectedId(id);
}, []);

// Good — pure component that re-renders often with the same props
export const ItemCard = React.memo<ItemCardProps>(({ item }) => (
  <div className="item-card">
    <h3>{item.title}</h3>
    <p>{item.description}</p>
  </div>
));
```

Apply `React.memo` only when:

1. The component renders often
2. With the same props most of the time
3. And the render is non-trivial

## Code Splitting & Lazy Loading

```tsx
import { lazy, Suspense } from "react";

const HeavyChart = lazy(() => import("./HeavyChart"));
const ThreeJsScene = lazy(() => import("./ThreeJsScene"));

export function Dashboard() {
  return (
    <>
      <Suspense fallback={<ChartSkeleton />}>
        <HeavyChart data={data} />
      </Suspense>

      <Suspense fallback={null}>
        <ThreeJsScene />
      </Suspense>
    </>
  );
}
```

Split by:
- Route boundaries (most impactful)
- Below-the-fold heavy widgets (charts, maps, editors)
- Modals and other on-demand UI

## Virtualization for Long Lists

For lists > ~50 visible items, render only what's on-screen.

```tsx
import { useVirtualizer } from "@tanstack/react-virtual";

export function VirtualList({ items }: { items: Item[] }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 100,
    overscan: 5,
  });

  return (
    <div ref={parentRef} style={{ height: 600, overflow: "auto" }}>
      <div style={{ height: virtualizer.getTotalSize(), position: "relative" }}>
        {virtualizer.getVirtualItems().map((row) => (
          <div
            key={row.index}
            style={{
              position: "absolute",
              top: 0,
              left: 0,
              width: "100%",
              height: row.size,
              transform: `translateY(${row.start}px)`,
            }}
          >
            <ItemCard item={items[row.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

## Image / Asset Optimization

- Serve modern formats (AVIF, WebP)
- Use framework primitives (`next/image`, `<Image>` in Astro/Remix) — they handle responsive sizes and lazy loading
- Inline only critical CSS; defer the rest
- Preload hero fonts; subset to used glyphs

## Render Performance Pitfalls

- **Object/array literals in JSX** — every render creates a new reference, defeating `React.memo` of children. Hoist with `useMemo` if needed.
- **Inline functions in lists** — usually fine; only matters when child is memoized.
- **`Context` value churn** — every Provider value change re-renders all consumers. Wrap value in `useMemo`.
- **Long `useEffect` dependency arrays** — re-evaluate whether the effect should be split.

## Web Vitals Targets

| Metric | Good     |
| ------ | -------- |
| LCP    | < 2.5s   |
| INP    | < 200ms  |
| CLS    | < 0.1    |
