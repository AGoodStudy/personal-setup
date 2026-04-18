# Python Coding Style

> Extends [common/code-style.md](../common/code-style.md). Deep dive: skill `python-patterns`.

## Standards

- Follow **PEP 8**
- **Type-annotate** every function signature (params and return)
- Prefer **modern built-in generics** (`list[str]`, `dict[str, int]`, `X | None`) over `typing.List`, `typing.Optional`
- Use **f-strings** for string formatting
- Use `pathlib.Path` for filesystem paths

## Immutability

Default to immutable containers for value types.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class User:
    name: str
    email: str
```

For records that participate in equality/hashing, prefer `@dataclass(frozen=True)` or `typing.NamedTuple`.

## Tooling

Single source of truth: `pyproject.toml`.

- **ruff** — linting + import sorting (replaces `isort`, `flake8`, `pyupgrade`)
- **black** — formatting
- **mypy** — type checking
- **pytest** — testing

## Anti-Patterns to Avoid

- Mutable default arguments (`def f(items=[])`)
- Bare `except:` clauses
- `from module import *`
- `type(x) == SomeClass` (use `isinstance`)
- `x == None` (use `x is None`)
