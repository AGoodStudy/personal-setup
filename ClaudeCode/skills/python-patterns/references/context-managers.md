# Context Managers

Always use `with` for any resource that needs deterministic cleanup: files, sockets, locks, transactions, temp dirs, timers.

## Built-in Use

```python
def read_file(path: str) -> str:
    with open(path) as f:
        return f.read()
```

## `@contextmanager` — Generator-Based

```python
import time
from contextlib import contextmanager
from collections.abc import Iterator

@contextmanager
def timer(label: str) -> Iterator[None]:
    start = time.perf_counter()
    try:
        yield
    finally:
        elapsed = time.perf_counter() - start
        print(f"{label} took {elapsed:.4f}s")

with timer("data processing"):
    process_dataset()
```

The `try/finally` around `yield` ensures cleanup runs even on exceptions.

## Class-Based Context Managers

```python
class DatabaseTransaction:
    def __init__(self, connection):
        self.connection = connection

    def __enter__(self):
        self.connection.begin_transaction()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            self.connection.commit()
        else:
            self.connection.rollback()
        return False  # do not suppress exceptions
```

Return `False` (or `None`) from `__exit__` so exceptions propagate.

## `ExitStack` for Dynamic Cleanup

```python
from contextlib import ExitStack

def open_many(paths: list[str]) -> list:
    with ExitStack() as stack:
        files = [stack.enter_context(open(p)) for p in paths]
        return [f.read() for f in files]
```

Use when the number of resources is dynamic, or to combine several context managers cleanly.

## `suppress` for Targeted Silencing

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    os.remove("temp.cache")
```

Cleaner than `try/except: pass` for genuinely-ignorable exceptions.
