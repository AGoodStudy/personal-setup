# Project Layout & Imports

## Standard `src/` Layout

```text
myproject/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── main.py
│       ├── api/
│       │   ├── __init__.py
│       │   └── routes.py
│       ├── models/
│       │   ├── __init__.py
│       │   └── user.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   └── test_api.py
├── pyproject.toml
├── README.md
└── .gitignore
```

The `src/` layout prevents accidentally importing the in-tree copy instead of the installed package — catches install bugs in CI.

## Import Order

Three groups, separated by blank lines, alphabetized within each:

```python
import os
import sys
from pathlib import Path

import requests
from fastapi import FastAPI

from mypackage.models import User
from mypackage.utils import format_name
```

`ruff` (with `I` rules enabled) sorts these automatically.

## `__init__.py` for Package Exports

```python
# src/mypackage/__init__.py
"""mypackage — short description."""

__version__ = "1.0.0"

from mypackage.models import Post, User
from mypackage.utils import format_name

__all__ = ["Post", "User", "format_name"]
```

- Define the public surface explicitly via `__all__`
- Re-export only what callers should see
- Keep heavy imports lazy if they slow down `import mypackage`

## Absolute vs Relative Imports

```python
# Good — absolute (clear, refactor-safe)
from mypackage.models import User

# OK in deeply-nested intra-package code
from .models import User

# Bad — implicit relative (Python 2 only, not legal)
from models import User
```

Default to absolute imports. Use `from .` only inside the package, never across packages.

## Tests

- Mirror the source tree: `tests/api/test_routes.py` for `src/mypackage/api/routes.py`
- One `conftest.py` at `tests/` root; sub-conftests for nested fixtures
- Never import test code from production code
