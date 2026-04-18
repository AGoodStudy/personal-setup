# Coding Style

Always-on style rules. Language-specific rules extend this file.

## Immutability (CRITICAL)

ALWAYS create new objects, NEVER mutate existing ones.

```python
# WRONG — mutates input
def add_tag(item, tag):
    item.tags.append(tag)
    return item

# CORRECT — returns a new object
def add_tag(item, tag):
    return replace(item, tags=[*item.tags, tag])
```

```ts
// WRONG — mutates input
function addTag(item, tag) {
  item.tags.push(tag);
  return item;
}

// CORRECT — returns a new object
function addTag(item, tag) {
  return { ...item, tags: [...item.tags, tag] };
}
```

Rationale: immutable data prevents hidden side effects, makes debugging easier, and enables safe concurrency.

## File Organization

Many small files beats few large files.

- High cohesion, low coupling
- Typical: 200–400 lines. Hard limit: 800 lines.
- Extract utilities from large modules
- Organize by feature/domain, not by file type

## Error Handling

Handle errors comprehensively.

- Handle errors explicitly at every level
- Provide user-friendly messages in UI-facing code
- Log detailed error context on the server side
- Never silently swallow errors

## Input Validation

Validate at every system boundary.

- Validate all user input before processing
- Use schema-based validation where available
- Fail fast with clear error messages
- Never trust external data (API responses, user input, file content)

## Code Quality Checklist

Before marking work complete:

- [ ] Code is readable and well-named
- [ ] Functions are small (< 50 lines)
- [ ] Files are focused (≤ 800 lines)
- [ ] No deep nesting (≤ 4 levels)
- [ ] Proper error handling
- [ ] No hardcoded values (use constants or config)
- [ ] No mutation (immutable patterns used)
