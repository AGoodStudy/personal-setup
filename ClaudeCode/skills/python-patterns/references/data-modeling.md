# Data Modeling

## Dataclasses

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class User:
    id: str
    name: str
    email: str
    created_at: datetime = field(default_factory=datetime.now)
    is_active: bool = True
```

Auto-generates `__init__`, `__repr__`, `__eq__`. Use `field(default_factory=...)` for mutable defaults.

## Frozen Dataclasses (Value Objects)

```python
@dataclass(frozen=True, slots=True)
class Money:
    amount: int   # store cents to avoid float
    currency: str
```

`frozen=True` → hashable, immutable. `slots=True` → smaller memory, faster attr access (3.10+).

## Validation in `__post_init__`

```python
@dataclass
class User:
    email: str
    age: int

    def __post_init__(self) -> None:
        if "@" not in self.email:
            raise ValueError(f"Invalid email: {self.email}")
        if not 0 <= self.age <= 150:
            raise ValueError(f"Invalid age: {self.age}")
```

For richer validation (coercion, JSON, schema export), reach for **Pydantic** instead of rolling your own.

## NamedTuple

```python
from typing import NamedTuple

class Point(NamedTuple):
    x: float
    y: float

    def distance(self, other: "Point") -> float:
        return ((self.x - other.x) ** 2 + (self.y - other.y) ** 2) ** 0.5
```

Use when:
- The object is conceptually a tuple (small, positional, immutable)
- You want tuple unpacking (`x, y = point`)
- You don't need defaults or mutation

## Choosing Between Them

| Need                                  | Use                              |
| ------------------------------------- | -------------------------------- |
| Mutable record                        | `@dataclass`                     |
| Immutable value object                | `@dataclass(frozen=True)`        |
| Tuple-like, immutable, hashable       | `NamedTuple`                     |
| External validation / serialization   | `pydantic.BaseModel`             |
| Just a type alias for a dict shape    | `TypedDict`                      |
