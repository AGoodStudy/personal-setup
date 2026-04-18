# Python Security

> Extends [common/security.md](../common/security.md) with Python-specific content.

## Secret Management

Load secrets via environment variables; validate required ones at startup.

```python
import os

API_KEY = os.environ["OPENAI_API_KEY"]  # KeyError at startup if missing
```

For local development, use `python-dotenv` and keep `.env` out of VCS.

## Dangerous APIs

- **Never** pass untrusted input to `eval`, `exec`, `compile`, `pickle.loads`, `yaml.load` (use `yaml.safe_load`), or `subprocess(..., shell=True)`
- Use parameterized queries for every DB call; never f-string SQL
- Prefer `secrets` over `random` for tokens, salts, and nonces
- Use `subprocess.run([...], shell=False)` and pass arguments as a list

## Dependency & Static Analysis

```bash
pip-audit            # dependency CVE scan
bandit -r src/       # static security checks
ruff check           # catches many unsafe patterns
```

Wire all three into CI.
