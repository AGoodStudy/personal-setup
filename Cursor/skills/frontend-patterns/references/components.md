# Component Patterns

## Composition Over Inheritance

Build complex UIs by composing small components and slots, not by extending classes.

```tsx
interface CardProps {
  children: React.ReactNode;
  variant?: "default" | "outlined";
}

export function Card({ children, variant = "default" }: CardProps) {
  return <div className={`card card-${variant}`}>{children}</div>;
}

export function CardHeader({ children }: { children: React.ReactNode }) {
  return <div className="card-header">{children}</div>;
}

export function CardBody({ children }: { children: React.ReactNode }) {
  return <div className="card-body">{children}</div>;
}

// Usage
<Card>
  <CardHeader>Title</CardHeader>
  <CardBody>Content</CardBody>
</Card>;
```

## Compound Components

Use when several related UI parts share state and interaction semantics.

```tsx
interface TabsContextValue {
  activeTab: string;
  setActiveTab: (tab: string) => void;
}

const TabsContext = createContext<TabsContextValue | undefined>(undefined);

export function Tabs({
  children,
  defaultTab,
}: {
  children: React.ReactNode;
  defaultTab: string;
}) {
  const [activeTab, setActiveTab] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      {children}
    </TabsContext.Provider>
  );
}

export function TabList({ children }: { children: React.ReactNode }) {
  return <div className="tab-list">{children}</div>;
}

export function Tab({ id, children }: { id: string; children: React.ReactNode }) {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error("Tab must be used within Tabs");

  return (
    <button
      className={ctx.activeTab === id ? "active" : ""}
      onClick={() => ctx.setActiveTab(id)}
    >
      {children}
    </button>
  );
}

// Usage
<Tabs defaultTab="overview">
  <TabList>
    <Tab id="overview">Overview</Tab>
    <Tab id="details">Details</Tab>
  </TabList>
</Tabs>;
```

## Render Props / Headless Components

Use when behavior is shared but markup must vary. Keep keyboard, ARIA, and focus logic in the headless layer; let consumers control presentation.

```tsx
interface ToggleProps {
  children: (state: { on: boolean; toggle: () => void }) => React.ReactNode;
}

export function Toggle({ children }: ToggleProps) {
  const [on, setOn] = useState(false);
  const toggle = useCallback(() => setOn((v) => !v), []);
  return <>{children({ on, toggle })}</>;
}

// Usage — caller decides the markup
<Toggle>
  {({ on, toggle }) => (
    <button onClick={toggle} aria-pressed={on}>
      {on ? "On" : "Off"}
    </button>
  )}
</Toggle>;
```

For shipping headless UI, libraries like Radix UI, Headless UI, and Ariakit do this for you and handle accessibility correctly.

## Container / Presentational Split

- **Containers** own data fetching, mutations, and side effects
- **Presentational** components receive data via props and render UI
- Presentational components are pure → easy to test, easy to story-book

```tsx
// Container
export function UserListContainer() {
  const { data, isLoading, error } = useUsers();   // server-state hook
  if (isLoading) return <Spinner />;
  if (error) return <ErrorState error={error} />;
  return <UserList users={data} />;
}

// Presentational
export function UserList({ users }: { users: User[] }) {
  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```
