# Anti-Patterns

## Mutable Default Arguments

```python
# Bad — list created once, shared across all calls
def append_to(item, items=[]):
    items.append(item)
    return items

# Good — sentinel + create fresh list per call
def append_to(item, items: list | None = None):
    if items is None:
        items = []
    items.append(item)
    return items
```

## `type(x) == SomeClass`

```python
# Bad — fails for subclasses, doesn't compose
if type(obj) == list:
    process(obj)

# Good
if isinstance(obj, list):
    process(obj)
```

## `value == None`

```python
# Bad — invokes __eq__, ambiguous for custom classes
if value == None:
    ...

# Good
if value is None:
    ...
```

## `from module import *`

```python
# Bad — pollutes namespace, breaks linters, unclear provenance
from os.path import *

# Good — explicit
from os.path import join, exists
```

## Bare `except`

```python
# Bad — swallows everything including KeyboardInterrupt and SystemExit
try:
    risky()
except:
    pass

# Good — specific exception, log + re-raise or return a known error
try:
    risky()
except SpecificError as e:
    log.exception("risky failed")
    raise
```

If you really need a catch-all, use `except Exception`, never bare `except:`.

## Using `assert` for Runtime Validation

```python
# Bad — asserts are stripped under `python -O`
assert user.is_admin, "must be admin"

# Good — explicit check, explicit exception
if not user.is_admin:
    raise PermissionError("must be admin")
```

`assert` is for invariants in tests and dev, not for security or business logic.

## Catching the Wrong Layer

```python
# Bad — top-level catch hides where the error actually came from
try:
    main()
except Exception:
    print("something went wrong")

# Good — let exceptions bubble; handle at the boundary that knows what to do
```

## `%` or `.format()` for New Code

```python
# Bad
msg = "Hello, %s. You have %d messages." % (name, count)
msg = "Hello, {}. You have {} messages.".format(name, count)

# Good — f-strings
msg = f"Hello, {name}. You have {count} messages."
```

## Importing Inside Functions to "Avoid Circulars"

Almost always a sign of bad module boundaries. Restructure modules instead. Lazy import is acceptable only for genuinely heavy/optional dependencies.
