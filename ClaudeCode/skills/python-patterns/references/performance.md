# Performance

Profile before you optimize. `cProfile` + `snakeviz` (or `py-spy`, `scalene`) tells you where time actually goes.

## `__slots__` for Memory-Tight Classes

```python
class Point:
    __slots__ = ("x", "y")

    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y
```

- Removes per-instance `__dict__` (smaller footprint, faster attribute access)
- For dataclasses: `@dataclass(slots=True)` (3.10+)
- Trade-off: no dynamic attributes, no `__weakref__` unless added explicitly

## Generators Over Lists for Streaming

```python
# Materializes everything in memory
def read_lines(path: str) -> list[str]:
    with open(path) as f:
        return [line.rstrip() for line in f]

# Streams, constant memory
def read_lines(path: str) -> Iterator[str]:
    with open(path) as f:
        for line in f:
            yield line.rstrip()
```

## String Building

```python
# Bad — O(n^2) due to immutable str
result = ""
for chunk in chunks:
    result += chunk

# Good — O(n)
result = "".join(chunks)

# Good — for very large/streaming output
from io import StringIO
buf = StringIO()
for chunk in chunks:
    buf.write(chunk)
result = buf.getvalue()
```

## Caching Pure Functions

```python
from functools import cache, lru_cache

@cache              # unbounded
def fib(n: int) -> int:
    return n if n < 2 else fib(n - 1) + fib(n - 2)

@lru_cache(maxsize=1024)
def expensive(key: str) -> Result:
    ...
```

Cache only **pure** functions (same input → same output, no side effects).

## Other Wins

- Use `set`/`dict` for membership tests (O(1)) instead of `list` (O(n))
- Local-variable lookups are faster than global; hoist hot loop names
- Use `array.array` or `numpy` for large numeric data, not `list[int]`
- Use `bisect` for sorted insertion/search
- Use `collections.Counter`, `defaultdict`, `deque` instead of hand-rolled equivalents
- For high-throughput JSON: `orjson` or `msgspec` over stdlib `json`
