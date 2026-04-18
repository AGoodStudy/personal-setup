# Common Patterns

Always-on architectural rules. Language/stack specific rules extend this file.

## Use Battle-Tested Foundations

When implementing new functionality:

1. Search for established skeleton projects, libraries, or templates first
2. Evaluate candidates on: security posture, extensibility, relevance, license
3. Adopt the best match as foundation; iterate within proven structure
4. Roll your own only when no good foundation exists

## Repository Pattern

Encapsulate data access behind a stable interface.

- Standard operations: `findAll`, `findById`, `create`, `update`, `delete`
- Concrete implementations handle storage details (DB, API, file, in-memory)
- Business logic depends on the abstract interface, not the storage mechanism
- Enables swapping data sources and simplifies testing with fakes/mocks

## Consistent API Response Envelope

Every API response uses the same shape.

- `success` / `status` indicator
- `data` payload (nullable on error)
- `error` field with code + message (nullable on success)
- `meta` for paginated responses (total, page, limit)

## Boundaries

- Never leak storage-layer types (DB rows, ORM models) across module boundaries
- Convert to domain types / DTOs at the edge
- Keep side effects (I/O, network, time) at the outer layer; keep cores pure
