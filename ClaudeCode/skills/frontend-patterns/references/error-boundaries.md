# Error Boundaries

React error boundaries catch render-time errors in the subtree below them. They do **not** catch:

- Event handlers (use try/catch + state)
- Async code (use try/catch + state, or query library's `error`)
- SSR errors (handle at framework layer)

## Minimal Error Boundary

```tsx
interface ErrorBoundaryProps {
  fallback: (error: Error, reset: () => void) => React.ReactNode;
  children: React.ReactNode;
  onError?: (error: Error, info: React.ErrorInfo) => void;
}

interface ErrorBoundaryState {
  error: Error | null;
}

export class ErrorBoundary extends React.Component<
  ErrorBoundaryProps,
  ErrorBoundaryState
> {
  state: ErrorBoundaryState = { error: null };

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    this.props.onError?.(error, info);
  }

  reset = () => this.setState({ error: null });

  render() {
    return this.state.error
      ? this.props.fallback(this.state.error, this.reset)
      : this.props.children;
  }
}
```

## Usage Pattern

```tsx
<ErrorBoundary
  onError={(err, info) => reportToSentry(err, info)}
  fallback={(error, reset) => (
    <div role="alert" className="error-fallback">
      <h2>Something went wrong</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  )}
>
  <DashboardSection />
</ErrorBoundary>
```

## Where to Place Boundaries

- **Around route segments** — one bad page doesn't kill the app
- **Around independent widgets** (charts, embeds, ads) — failure stays isolated
- **At the very top** — last-resort full-app fallback

Avoid one giant boundary at the root only — you lose the ability to recover individual sections.

## Use a Library Instead

For most projects, `react-error-boundary` (by Kent C. Dodds) provides this with extras (reset on key change, fallback components, render props):

```tsx
import { ErrorBoundary } from "react-error-boundary";

<ErrorBoundary
  FallbackComponent={ErrorFallback}
  onReset={() => queryClient.resetQueries()}
  resetKeys={[currentRoute]}
>
  <App />
</ErrorBoundary>;
```

## Async Errors

For fetch/mutation errors, **let the data library surface them** — `TanStack Query` returns `error` from `useQuery`, and you render an `<ErrorState>` component. Don't try to throw from an async callback into an error boundary.
