# Python Testing

> Extends [common/testing.md](../common/testing.md) with Python-specific content.

## Framework

- **pytest** — primary runner
- **pytest-cov** — coverage
- **pytest-xdist** — parallel execution (`-n auto`)
- **pytest-mock** — when `unittest.mock` patterns get noisy
- **hypothesis** — property-based tests for pure logic

## Running

```bash
pytest                                   # run everything
pytest -k test_name                      # filter by name
pytest -m unit                           # filter by marker
pytest --cov=src --cov-report=term-missing
```

## Markers

Register markers in `pyproject.toml` to avoid `PytestUnknownMarkWarning`:

```toml
[tool.pytest.ini_options]
markers = [
  "unit: fast, no I/O",
  "integration: touches DB / network / FS",
  "slow: runs > 1s",
]
```

## Fixtures

- Prefer **function-scoped** fixtures; escalate to `module` / `session` scope only when setup cost demands it
- Put shared fixtures in the nearest `conftest.py`
- Use `tmp_path` / `monkeypatch` over manual setup and teardown

## Async

Use `pytest-asyncio` for `async def` tests. Set `asyncio_mode = "auto"` in config to avoid per-test decorators.
