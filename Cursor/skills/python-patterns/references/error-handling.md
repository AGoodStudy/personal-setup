# Error Handling

## Catch Specific Exceptions

```python
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except FileNotFoundError as e:
        raise ConfigError(f"Config file not found: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"Invalid JSON in config: {path}") from e
```

Never use bare `except:`. Never swallow exceptions silently.

## Chain Exceptions with `raise ... from`

```python
def process_data(data: str) -> Result:
    try:
        parsed = json.loads(data)
    except json.JSONDecodeError as e:
        raise ValueError(f"Failed to parse data") from e
```

Preserves the original traceback so the root cause is visible.

## Custom Exception Hierarchy

```python
class AppError(Exception):
    """Base exception for all application errors."""

class ValidationError(AppError):
    """Raised when input validation fails."""

class NotFoundError(AppError):
    """Raised when a requested resource is not found."""

class AuthError(AppError):
    """Raised on authn/authz failure."""
```

Callers can catch the broad `AppError` at the boundary, or specific subclasses where they care.

## EAFP vs LBYL

```python
# EAFP — preferred
try:
    return dictionary[key]
except KeyError:
    return default

# LBYL — avoid (race-prone, double work)
if key in dictionary:
    return dictionary[key]
return default
```

For dicts, `dict.get(key, default)` is even better when applicable.

## Re-raising

```python
try:
    do_thing()
except SomeError:
    log.exception("do_thing failed")
    raise   # re-raise the same exception with original traceback
```

Use bare `raise` inside an `except` block to preserve traceback.

## Exception Groups (3.11+)

```python
try:
    run_parallel_tasks()
except* ValueError as eg:
    for e in eg.exceptions:
        log.error("validation: %s", e)
except* IOError as eg:
    handle_io_failures(eg.exceptions)
```

Use when handling multiple concurrent failures (e.g. `asyncio.TaskGroup`).
