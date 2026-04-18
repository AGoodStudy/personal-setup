# Python Patterns

> Extends [common/patterns.md](../common/patterns.md). Deep dive: skill `python-patterns`.

## Idiom Defaults

- **EAFP over LBYL** — `try/except` instead of pre-checking conditions
- **Context managers** (`with`) for any resource that needs cleanup
- **Generators** for streaming/large data; avoid building intermediate lists
- **Comprehensions** for simple transforms; full `for` loops once logic gets nested
- **Specific exceptions only** — never bare `except`; chain with `raise ... from e`

## Interfaces via `Protocol`

Prefer structural typing for dependency boundaries.

```python
from typing import Protocol

class Repository(Protocol):
    def find_by_id(self, id: str) -> dict | None: ...
    def save(self, entity: dict) -> dict: ...
```

## Data Containers

- `@dataclass(frozen=True)` for value objects / DTOs
- `typing.NamedTuple` for lightweight tuples with named fields
- Validate invariants in `__post_init__`

## Concurrency

- **I/O-bound** → `asyncio` (preferred) or `concurrent.futures.ThreadPoolExecutor`
- **CPU-bound** → `concurrent.futures.ProcessPoolExecutor`
- Never mix blocking I/O into an async event loop
