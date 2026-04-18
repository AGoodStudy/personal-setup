# Typing

## Modern Built-in Generics (3.9+)

```python
def process_items(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}
```

Use `list[str]`, `dict[str, int]`, `tuple[int, ...]` instead of `typing.List`, `typing.Dict`. Use `X | None` instead of `Optional[X]` (3.10+).

## Type Aliases & TypeVars

```python
from typing import TypeAlias, TypeVar

JSON: TypeAlias = dict[str, "JSON"] | list["JSON"] | str | int | float | bool | None

T = TypeVar("T")

def first(items: list[T]) -> T | None:
    return items[0] if items else None
```

For 3.12+, prefer the new generics syntax:

```python
def first[T](items: list[T]) -> T | None:
    return items[0] if items else None
```

## Protocol (Structural / Duck Typing)

```python
from typing import Protocol

class Renderable(Protocol):
    def render(self) -> str: ...

def render_all(items: list[Renderable]) -> str:
    return "\n".join(item.render() for item in items)
```

Use `Protocol` to define dependency boundaries without forcing inheritance.

## Annotating Callables

```python
from collections.abc import Callable, Iterable, Iterator

Handler = Callable[[Request], Response]

def stream(items: Iterable[int]) -> Iterator[int]:
    for x in items:
        yield x * 2
```

Prefer `collections.abc` over `typing` for the abstract types (3.9+).

## Practical Tips

- Annotate **all** public function signatures
- Use `Final` for module-level constants
- Use `Literal` for narrow string/int unions (`Literal["asc", "desc"]`)
- Use `cast()` only as a last resort; prefer narrowing with `isinstance`
- Run `mypy` (or `pyright`) in CI
