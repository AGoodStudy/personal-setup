# Tooling

## The Stack

Single source of truth: `pyproject.toml`.

| Tool       | Role                                  |
| ---------- | ------------------------------------- |
| **ruff**   | Lint + import sort + many fixes       |
| **black**  | Formatting                            |
| **mypy**   | Static type checking                  |
| **pytest** | Testing (+ `pytest-cov` for coverage) |
| **bandit** | Security scanning                     |
| **pip-audit** / **safety** | Dependency CVE scanning |

## Common Commands

```bash
# format + lint + autofix
black .
ruff check . --fix

# type check
mypy .

# test with coverage
pytest --cov=mypackage --cov-report=term-missing

# security
bandit -r src/
pip-audit
```

## `pyproject.toml` Skeleton

```toml
[project]
name = "mypackage"
version = "1.0.0"
requires-python = ">=3.11"
dependencies = [
    "requests>=2.31.0",
    "pydantic>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4",
    "pytest-cov>=4.1",
    "black>=24.0",
    "ruff>=0.4",
    "mypy>=1.8",
]

[tool.black]
line-length = 88
target-version = ["py311"]

[tool.ruff]
line-length = 88

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B", "SIM"]

[tool.mypy]
python_version = "3.11"
strict = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--cov=mypackage --cov-report=term-missing"
```

## CI Hooks

Run all checks in CI on every PR:

1. `ruff check .` — lint must pass
2. `black --check .` — format must be clean
3. `mypy .` — types must pass
4. `pytest` — tests must pass with coverage threshold

Optionally wire pre-commit (`pre-commit install`) so the same checks run locally before commit.
