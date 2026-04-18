# Iteration: Comprehensions & Generators

## List Comprehensions

```python
# Good — simple transform + filter
active_names = [u.name for u in users if u.is_active]

# Bad — manual accumulation loop
active_names = []
for u in users:
    if u.is_active:
        active_names.append(u.name)
```

Rule of thumb: if the comprehension needs more than one `for` and one `if`, write a function.

```python
# Avoid — too dense
result = [x * 2 for x in items if x > 0 if x % 2 == 0]

# Prefer — explicit function
def positive_even_doubled(items: Iterable[int]) -> list[int]:
    return [x * 2 for x in items if x > 0 and x % 2 == 0]
```

## Generator Expressions

```python
# Lazy — no intermediate list, constant memory
total = sum(x * x for x in range(1_000_000))

# Eager — builds a 1M-item list first
total = sum([x * x for x in range(1_000_000)])
```

Drop the brackets when the consumer (e.g. `sum`, `any`, `max`, `"".join`) reads the iterable once.

## Generator Functions

```python
from collections.abc import Iterator

def read_lines(path: str) -> Iterator[str]:
    with open(path) as f:
        for line in f:
            yield line.rstrip("\n")

for line in read_lines("huge.log"):
    process(line)
```

Use generators for:
- Files larger than memory
- Streaming pipelines
- Pagination over a remote API

## Useful Iteration Built-ins

| Function                          | Use                                      |
| --------------------------------- | ---------------------------------------- |
| `enumerate(it, start=0)`          | Index + element                          |
| `zip(a, b, strict=True)`          | Pair iterables (3.10+ `strict` flag)     |
| `itertools.chain(a, b)`           | Concatenate iterables lazily             |
| `itertools.islice(it, start, end)`| Slice an iterator                        |
| `itertools.groupby(it, key=...)`  | Group adjacent equal-key items           |
| `itertools.batched(it, n)` (3.12+) | Chunk into fixed-size groups            |
| `functools.reduce(fn, it, init)`  | Fold; prefer a loop unless really needed |

## Dict / Set Comprehensions

```python
by_id = {u.id: u for u in users}
unique_emails = {u.email.lower() for u in users}
```
