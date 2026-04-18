# Accessibility

A11y is non-negotiable. Most issues come from rebuilding native widgets without keyboard/focus support. **Use semantic HTML or a headless library (Radix UI, React Aria, Headless UI) instead of rolling your own.**

## Keyboard Navigation

Every interactive element must be reachable and operable from the keyboard.

```tsx
export function Dropdown({ options, onSelect }: DropdownProps) {
  const [isOpen, setIsOpen] = useState(false);
  const [activeIndex, setActiveIndex] = useState(0);

  const handleKeyDown = (e: React.KeyboardEvent) => {
    switch (e.key) {
      case "ArrowDown":
        e.preventDefault();
        setActiveIndex((i) => Math.min(i + 1, options.length - 1));
        break;
      case "ArrowUp":
        e.preventDefault();
        setActiveIndex((i) => Math.max(i - 1, 0));
        break;
      case "Home":
        e.preventDefault();
        setActiveIndex(0);
        break;
      case "End":
        e.preventDefault();
        setActiveIndex(options.length - 1);
        break;
      case "Enter":
      case " ":
        e.preventDefault();
        onSelect(options[activeIndex]);
        setIsOpen(false);
        break;
      case "Escape":
        setIsOpen(false);
        break;
    }
  };

  return (
    <div
      role="combobox"
      aria-expanded={isOpen}
      aria-haspopup="listbox"
      onKeyDown={handleKeyDown}
    >
      {/* ... */}
    </div>
  );
}
```

## Focus Management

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
  const modalRef = useRef<HTMLDivElement>(null);
  const previousFocus = useRef<HTMLElement | null>(null);

  useEffect(() => {
    if (isOpen) {
      previousFocus.current = document.activeElement as HTMLElement;
      modalRef.current?.focus();
    } else {
      previousFocus.current?.focus();
    }
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div
      ref={modalRef}
      role="dialog"
      aria-modal="true"
      tabIndex={-1}
      onKeyDown={(e) => e.key === "Escape" && onClose()}
    >
      {children}
    </div>
  );
}
```

For a real modal, also implement:
- **Focus trap** — keep `Tab` cycling inside the modal
- **Scroll lock** — prevent body scroll behind the modal
- **Inert background** — set `aria-hidden`/`inert` on background content

This is hard to get right; libraries (`focus-trap-react`, Radix Dialog) do it for you.

## Skip Links

```tsx
<a href="#main" className="skip-link">
  Skip to main content
</a>

<main id="main" tabIndex={-1}>
  ...
</main>
```

```css
.skip-link {
  position: absolute;
  left: -9999px;
}
.skip-link:focus {
  left: 1rem;
  top: 1rem;
}
```

## ARIA Rules

1. **No ARIA is better than bad ARIA.** Use a semantic element first.
2. Don't change the implicit role (`<button role="link">` — just use `<a>`).
3. All interactive ARIA widgets need keyboard support (see WAI-ARIA Authoring Practices).
4. Required props for common widgets:
   - Dialog: `role="dialog"`, `aria-modal="true"`, accessible name (`aria-labelledby` or `aria-label`)
   - Combobox/listbox: `role`, `aria-expanded`, `aria-controls`, `aria-activedescendant`
   - Tabs: `role="tablist"` / `role="tab"` / `role="tabpanel"` with `aria-selected`/`aria-controls`

## Visible Focus

Never `outline: none` without a replacement. The keyboard user must always see where focus is.

```css
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```

## Color Contrast

- Body text: ≥ 4.5:1
- Large text (≥ 18.66px bold or 24px): ≥ 3:1
- UI components and graphical objects: ≥ 3:1

Verify with browser DevTools or axe.

## Automated Checks

- `eslint-plugin-jsx-a11y` in lint
- `axe-core` / `@axe-core/react` in dev and CI
- Lighthouse a11y audit in CI

Automated checks catch ~30% of issues. Always test with **keyboard only** and a **screen reader** (VoiceOver, NVDA) at minimum.
