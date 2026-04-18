# Custom Hooks

Custom hooks extract reusable stateful logic. Good hooks are small, single-purpose, and named with the `use` prefix.

## Toggle

```tsx
export function useToggle(initial = false): [boolean, () => void] {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle];
}

// Usage
const [isOpen, toggleOpen] = useToggle();
```

## Debounce a Value

```tsx
export function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const handle = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(handle);
  }, [value, delay]);

  return debounced;
}

// Usage
const [query, setQuery] = useState("");
const debounced = useDebounce(query, 300);

useEffect(() => {
  if (debounced) search(debounced);
}, [debounced]);
```

## Previous Value

```tsx
export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref.current;
}
```

## Media Query

```tsx
export function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(() =>
    typeof window !== "undefined" ? window.matchMedia(query).matches : false,
  );

  useEffect(() => {
    const mql = window.matchMedia(query);
    const onChange = (e: MediaQueryListEvent) => setMatches(e.matches);
    mql.addEventListener("change", onChange);
    return () => mql.removeEventListener("change", onChange);
  }, [query]);

  return matches;
}
```

## Local Storage State

```tsx
export function useLocalStorage<T>(
  key: string,
  initial: T,
): [T, (next: T) => void] {
  const [value, setValue] = useState<T>(() => {
    if (typeof window === "undefined") return initial;
    const raw = window.localStorage.getItem(key);
    return raw ? (JSON.parse(raw) as T) : initial;
  });

  const set = useCallback(
    (next: T) => {
      setValue(next);
      window.localStorage.setItem(key, JSON.stringify(next));
    },
    [key],
  );

  return [value, set];
}
```

## What NOT to Build Yourself

For data fetching, use **TanStack Query** or **SWR**. They give you caching, dedup, stale-while-revalidate, mutations, retries, and devtools out of the box. Hand-rolled `useFetch`/`useQuery` hooks always end up reinventing one of those — badly.

```tsx
// Good — TanStack Query
import { useQuery } from "@tanstack/react-query";

export function useUsers() {
  return useQuery({
    queryKey: ["users"],
    queryFn: () => fetch("/api/users").then((r) => r.json()),
  });
}
```

## Hook Rules (Non-Negotiable)

- Call hooks only at the top level (no conditionals/loops)
- Call hooks only from React functions or other hooks
- Always specify a complete dependency array; let `eslint-plugin-react-hooks` enforce it
