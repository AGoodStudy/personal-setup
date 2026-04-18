# Concurrency

## Choosing the Right Model

| Workload                       | Use                                       |
| ------------------------------ | ----------------------------------------- |
| Many concurrent network calls  | `asyncio` (preferred), or threads         |
| Blocking I/O in sync code      | `concurrent.futures.ThreadPoolExecutor`   |
| CPU-bound parallelism          | `concurrent.futures.ProcessPoolExecutor`  |
| Cross-process shared state     | `multiprocessing.Manager`, message queues |

The GIL prevents threads from giving CPU-parallelism on standard CPython (until 3.13 free-threaded build). Always use processes for CPU work.

## Threads for Blocking I/O

```python
import concurrent.futures
import urllib.request

def fetch(url: str) -> str:
    with urllib.request.urlopen(url) as r:
        return r.read().decode()

def fetch_all(urls: list[str]) -> dict[str, str]:
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as pool:
        future_to_url = {pool.submit(fetch, u): u for u in urls}
        results: dict[str, str] = {}
        for future in concurrent.futures.as_completed(future_to_url):
            url = future_to_url[future]
            try:
                results[url] = future.result()
            except Exception as e:
                results[url] = f"Error: {e}"
        return results
```

## Processes for CPU Work

```python
def heavy(numbers: list[int]) -> int:
    return sum(x ** 2 for x in numbers)

def run_all(datasets: list[list[int]]) -> list[int]:
    with concurrent.futures.ProcessPoolExecutor() as pool:
        return list(pool.map(heavy, datasets))
```

Function and arguments must be picklable. Top-level function defs only.

## Async/Await

```python
import asyncio
import aiohttp

async def fetch(session: aiohttp.ClientSession, url: str) -> str:
    async with session.get(url) as r:
        return await r.text()

async def fetch_all(urls: list[str]) -> list[str]:
    async with aiohttp.ClientSession() as session:
        return await asyncio.gather(*(fetch(session, u) for u in urls))
```

### TaskGroup (3.11+)

```python
async def main() -> None:
    async with asyncio.TaskGroup() as tg:
        tg.create_task(work1())
        tg.create_task(work2())
    # all tasks awaited; failures raised as ExceptionGroup
```

Prefer `TaskGroup` over `asyncio.gather` for new code — automatic cancellation and structured exception aggregation.

## Rules

- **Never call blocking I/O inside `async def`** — use `asyncio.to_thread(fn, *args)` to bridge
- One event loop per thread; don't create your own loop in app code
- Cancel tasks explicitly when shutting down; await them
- Use `asyncio.timeout()` (3.11+) for deadlines
- Use a queue (`asyncio.Queue`, `multiprocessing.Queue`) for producer/consumer patterns
