# State Management

Different concerns deserve different tools. Pick the right one before reaching for global state.

| Concern         | Tool                            | Why                                       |
| --------------- | ------------------------------- | ----------------------------------------- |
| **Server**      | TanStack Query / SWR            | Cache, dedup, revalidation, mutations     |
| **Client**      | Zustand / Jotai / signals       | Small API, no boilerplate, devtools       |
| **URL**         | Search params, route segments   | Shareable, bookmarkable, back-button safe |
| **Form**        | React Hook Form (+ Zod)         | Uncontrolled inputs, schema validation    |
| **Component-local** | `useState` / `useReducer`   | Don't lift state until needed             |

## Server State — TanStack Query

```tsx
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

export function useUsers() {
  return useQuery({
    queryKey: ["users"],
    queryFn: () => fetch("/api/users").then((r) => r.json()),
  });
}

export function useCreateUser() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (body: NewUser) =>
      fetch("/api/users", {
        method: "POST",
        body: JSON.stringify(body),
      }).then((r) => r.json()),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["users"] }),
  });
}
```

**Never** copy server data into a client store and then try to keep it in sync.

## Client State — Zustand (Recommended Default)

```tsx
import { create } from "zustand";

interface UIState {
  sidebarOpen: boolean;
  theme: "light" | "dark";
  toggleSidebar: () => void;
  setTheme: (t: "light" | "dark") => void;
}

export const useUIStore = create<UIState>((set) => ({
  sidebarOpen: false,
  theme: "light",
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
  setTheme: (theme) => set({ theme }),
}));

// Usage — selector subscribes to only what you read
const sidebarOpen = useUIStore((s) => s.sidebarOpen);
```

## URL State

```tsx
// Next.js app router
import { useRouter, useSearchParams } from "next/navigation";

const params = useSearchParams();
const sort = params.get("sort") ?? "recent";
const page = Number(params.get("page") ?? "1");
```

Persist filters, sort, pagination, active tab, search query in the URL — never duplicate to client state.

## When `Context + useReducer` is Acceptable

`Context` is a **dependency injection** mechanism, not a state manager. Use it for:

- Theme, locale, current user, feature flags (rarely change, read by many)
- Tightly-scoped widget state (compound components, form sections)

Avoid it for:

- Anything that changes frequently (every Provider value change re-renders all consumers)
- Server data (use TanStack Query)
- App-wide mutable state (use Zustand/Jotai)

```tsx
// Acceptable — small widget state
interface WizardCtx {
  step: number;
  next: () => void;
  back: () => void;
}

const WizardContext = createContext<WizardCtx | undefined>(undefined);

export function WizardProvider({ children }: { children: React.ReactNode }) {
  const [step, setStep] = useState(0);
  const next = useCallback(() => setStep((s) => s + 1), []);
  const back = useCallback(() => setStep((s) => Math.max(0, s - 1)), []);

  const value = useMemo(() => ({ step, next, back }), [step, next, back]);
  return <WizardContext.Provider value={value}>{children}</WizardContext.Provider>;
}

export function useWizard() {
  const ctx = useContext(WizardContext);
  if (!ctx) throw new Error("useWizard must be used within WizardProvider");
  return ctx;
}
```

## Decision Tree

```
Is the data from a server?
├─ Yes → TanStack Query (or SWR)
└─ No
   ├─ Should it be in the URL? → search params
   ├─ Is it form input? → React Hook Form
   ├─ Is it shared across many components? → Zustand
   ├─ Is it widget-scoped DI (theme, current user)? → Context
   └─ Is it local to one component subtree? → useState / useReducer
```

## Derive, Don't Duplicate

```tsx
// Bad — duplicated state
const [users, setUsers] = useState<User[]>([]);
const [activeUsers, setActiveUsers] = useState<User[]>([]);

// Good — derive on render
const [users, setUsers] = useState<User[]>([]);
const activeUsers = useMemo(
  () => users.filter((u) => u.isActive),
  [users],
);
```
