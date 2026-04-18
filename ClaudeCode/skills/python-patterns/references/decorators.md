# Decorators

## Function Decorators

Always wrap with `functools.wraps` to preserve `__name__`, `__doc__`, and signature.

```python
import functools
import time
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

def timer(func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow():
    time.sleep(1)
```

## Parameterized Decorators

Three layers: factory → decorator → wrapper.

```python
def retry(times: int):
    def decorator(func: Callable[P, R]) -> Callable[P, R]:
        @functools.wraps(func)
        def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            last_exc: Exception | None = None
            for _ in range(times):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last_exc = e
            raise last_exc  # type: ignore[misc]
        return wrapper
    return decorator

@retry(times=3)
def flaky_call():
    ...
```

## Class-Based Decorators

```python
class CountCalls:
    def __init__(self, func: Callable):
        functools.update_wrapper(self, func)
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        return self.func(*args, **kwargs)

@CountCalls
def process(): ...
```

Useful when the decorator needs internal state with named methods (`process.count`).

## Built-in Decorators Worth Knowing

| Decorator                           | Use                                                |
| ----------------------------------- | -------------------------------------------------- |
| `@functools.lru_cache(maxsize=...)` | Memoize pure functions                             |
| `@functools.cache` (3.9+)           | Unbounded memoization                              |
| `@functools.cached_property`        | Cache expensive instance properties                |
| `@property`                         | Computed read-only attributes                      |
| `@classmethod`, `@staticmethod`     | Bind to class / no binding                         |
| `@dataclass`                        | Auto-generate boilerplate                          |
| `@contextmanager`                   | Build context managers from generators             |
| `@override` (3.12+)                 | Mark intentional method overrides                  |

## Caveats

- Decorators run **once at definition**, wrappers run on every call
- Stacking: `@a` then `@b` over `f` is `a(b(f))` — order matters
- Avoid heavy work inside the decorator factory itself
