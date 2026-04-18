---
name: python-patterns
description: Idiomatic Python patterns for robust, readable code. Use when writing, reviewing, or refactoring Python, or designing Python packages. Covers PEP 8, type hints (incl. Protocol), dataclasses, error handling, context managers, comprehensions/generators, decorators, concurrency (threading/asyncio/multiprocessing), package layout, performance (slots), and tooling (ruff/black/mypy/pytest).
---

# Python Patterns

Idiomatic Python for robust, readable, maintainable code. Pairs with the always-on rules in `.cursor/rules/python-*.mdc`.

## Core Principles

1. **Readability counts** — clarity beats cleverness; one obvious way to do it.
2. **Explicit beats implicit** — no hidden side effects, no magic on import.
3. **EAFP, not LBYL** — try the operation, handle the exception; do not pre-check.
4. **Compose with iterators** — generators and comprehensions are the default loop.
5. **Type-annotate boundaries** — every public function signature is typed.

## Reference Index

Load only what you need.

| Topic                                                | Reference                                                            |
| ---------------------------------------------------- | -------------------------------------------------------------------- |
| Type hints, generics, `Protocol`                     | [`references/typing.md`](references/typing.md)                       |
| Dataclasses, `NamedTuple`, validation                | [`references/data-modeling.md`](references/data-modeling.md)         |
| Exceptions, hierarchies, chaining                    | [`references/error-handling.md`](references/error-handling.md)       |
| Context managers (`with`, `contextlib`)              | [`references/context-managers.md`](references/context-managers.md)   |
| Comprehensions, generators, lazy iteration           | [`references/iteration.md`](references/iteration.md)                 |
| Function/class decorators (incl. parameterized)      | [`references/decorators.md`](references/decorators.md)               |
| `threading`, `multiprocessing`, `asyncio`            | [`references/concurrency.md`](references/concurrency.md)             |
| Project layout, imports, `__init__.py`               | [`references/packaging.md`](references/packaging.md)                 |
| `__slots__`, generators, `str.join` over `+=`        | [`references/performance.md`](references/performance.md)             |
| `pyproject.toml`, ruff, black, mypy, pytest, bandit  | [`references/tooling.md`](references/tooling.md)                     |
| Mutable defaults, bare except, `==` vs `is`, `import *` | [`references/anti-patterns.md`](references/anti-patterns.md)      |

## Quick Idiom Reference

| Idiom                | Use for                                            |
| -------------------- | -------------------------------------------------- |
| EAFP                 | Lookup/conversion that may fail                    |
| Context managers     | Files, locks, transactions, timing blocks          |
| List comprehensions  | Simple transform/filter of an iterable             |
| Generators           | Streaming, lazy evaluation, large data             |
| `@dataclass(frozen)` | Immutable value objects, DTOs                      |
| `Protocol`           | Structural typing for dependency boundaries        |
| `pathlib.Path`       | All filesystem path manipulation                   |
| f-strings            | All string formatting                              |
| `enumerate`          | Index + element in a loop                          |
| `__slots__`          | Memory-tight classes with many instances           |

**Remember**: prioritize clarity over cleverness; when in doubt, write the more readable version.
