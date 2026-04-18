# personal-setup

My personal coding-agent configuration: rules and skills shared across projects.

## Rules vs Skills

Two complementary pieces of context — **don't duplicate content between them**.

### Rules (`ClaudeCode/rules/`)

- **Always loaded** into the session
- Brief Do/Don't lists; no long examples
- Cover style, conventions, defaults that should apply everywhere
- Layered: `common/` → language (`python/`, `typescript/`) → stack (`web/` extends `typescript/`)
- Each layer has four files: `code-style.md`, `patterns.md`, `security.md`, `testing.md`

### Skills (`ClaudeCode/skills/`)

- **Loaded on demand** when the agent decides the topic is relevant (the `description` in frontmatter is what triggers selection)
- Concise `SKILL.md` (~150 lines) listing principles + a reference index
- Long content lives in `references/<topic>.md`, read only when the agent needs that specific topic
- Include trigger conditions in the `description` field, not just topics

### When to put something in a rule vs a skill

| Goes in rules                                       | Goes in a skill                          |
| --------------------------------------------------- | ---------------------------------------- |
| Style conventions (PEP 8, naming, file size limits) | Multi-paragraph explanations             |
| Hard "always / never" defaults                      | Code examples > 20 lines                 |
| Tooling stack (which linter, which test runner)     | Decision trees and trade-off discussions |
| Brief checklists                                    | Anti-pattern catalogues with examples    |

If you're tempted to write a 50-line rule, it probably belongs in a skill instead.

## Installation

### Claude Code

Symlink (or copy) into your Claude Code config dir.

```bash
# Skills — Claude Code reads ~/.claude/skills/
mkdir -p ~/.claude/skills
ln -sfn "$PWD/ClaudeCode/skills/python-patterns"   ~/.claude/skills/python-patterns
ln -sfn "$PWD/ClaudeCode/skills/frontend-patterns" ~/.claude/skills/frontend-patterns
ln -sfn "$PWD/ClaudeCode/skills/docker-patterns"   ~/.claude/skills/docker-patterns
```

Rules are plain markdown and are loaded via `@path` imports from `CLAUDE.md` (Claude Code reads `~/.claude/CLAUDE.md` globally and a per-project `CLAUDE.md` if present). A ready-to-copy template is at [`ClaudeCode/CLAUDE.md.example`](ClaudeCode/CLAUDE.md.example):

```bash
# Personal setup — copy the template, then edit the absolute paths
cp ClaudeCode/CLAUDE.md.example ~/.claude/CLAUDE.md

# Project setup — drop a CLAUDE.md at the project root
cp ClaudeCode/CLAUDE.md.example /path/to/your/project/CLAUDE.md
```

Then replace `/ABSOLUTE/PATH/TO/personal-setup` in the copied file with the real path on your machine and uncomment only the language blocks the project needs.

### Cursor

The `Cursor/` folder mirrors `ClaudeCode/` but in Cursor's native formats:

- **Rules** are flat `.mdc` files in `Cursor/rules/`, with `description` / `globs` / `alwaysApply` frontmatter. Cursor does not support nested rule folders, so `common`/`python`/`web` are encoded as filename prefixes.
- **Skills** live in `Cursor/skills/<name>/SKILL.md` (same layout as Claude Code), with a third-person `description` so Cursor's agent can auto-select them.

```bash
# Per-project install — copy (or symlink) rules into .cursor/rules/
mkdir -p .cursor/rules
cp "$PWD/Cursor/rules/"*.mdc .cursor/rules/

# Per-project install — symlink skills into .cursor/skills/
mkdir -p .cursor/skills
ln -sfn "$PWD/Cursor/skills/python-patterns"   .cursor/skills/python-patterns
ln -sfn "$PWD/Cursor/skills/frontend-patterns" .cursor/skills/frontend-patterns
ln -sfn "$PWD/Cursor/skills/docker-patterns"   .cursor/skills/docker-patterns

# Personal install — skills available across all projects
mkdir -p ~/.cursor/skills
ln -sfn "$PWD/Cursor/skills/python-patterns"   ~/.cursor/skills/python-patterns
ln -sfn "$PWD/Cursor/skills/frontend-patterns" ~/.cursor/skills/frontend-patterns
ln -sfn "$PWD/Cursor/skills/docker-patterns"   ~/.cursor/skills/docker-patterns
```

Rules frontmatter mapping:

| File                          | `alwaysApply` | `globs`                                   |
| ----------------------------- | ------------- | ----------------------------------------- |
| `common-code-style.mdc`       | `true`        | —                                         |
| `common-patterns.mdc`         | `true`        | —                                         |
| `common-security.mdc`         | `true`        | —                                         |
| `common-testing.mdc`          | `true`        | —                                         |
| `python-code-style.mdc`       | `false`       | `**/*.py`                                 |
| `python-patterns.mdc`         | `false`       | `**/*.py`                                 |
| `python-security.mdc`         | `false`       | `**/*.py`                                 |
| `python-testing.mdc`          | `false`       | `**/*.py`                                 |
| `typescript-code-style.mdc`   | `false`       | `**/*.{ts,tsx,js,jsx}`                    |
| `typescript-patterns.mdc`     | `false`       | `**/*.{ts,tsx,js,jsx}`                    |
| `typescript-security.mdc`     | `false`       | `**/*.{ts,tsx,js,jsx}`                    |
| `typescript-testing.mdc`      | `false`       | `**/*.{ts,tsx,js,jsx}`                    |
| `web-code-style.mdc`          | `false`       | `**/*.{ts,tsx,js,jsx,css,scss,html}`      |
| `web-patterns.mdc`            | `false`       | `**/*.{ts,tsx,js,jsx}`                    |
| `web-security.mdc`            | `false`       | `**/*.{ts,tsx,js,jsx,html}`               |
| `web-testing.mdc`             | `false`       | `**/*.{ts,tsx,js,jsx,css,scss,html}`      |

## Conventions

### Skill `description` field

Write descriptions as a **trigger condition** + **what's covered**, not a topic name:

```yaml
# Good
description: Use when writing, reviewing, or refactoring Python code, or designing Python packages. Covers PEP 8, type hints (incl. Protocol), dataclasses, error handling, ...

# Bad
description: Pythonic idioms and best practices.
```

### Cross-references

- Rules link to skills with: `> Deep dive: skill \`<skill-name>\``
- Skills link to references with: `[\`references/topic.md\`](references/topic.md)`
- Use the **skill name** (frontmatter `name` field), not the folder name, for cross-references — they happen to match in this repo but should match by convention.

### Examples

- Use **generic names** (`User`, `Item`, `Order`) — never project-specific domain terms
- Keep TypeScript/Python examples idiomatic for the **current** language version (3.11+ Python, modern React/TS)
- Show one good example, not three near-duplicates

### File size

- Rule files: ≤ 100 lines
- `SKILL.md`: ≤ 200 lines
- Reference files: ≤ 300 lines (split into more references if longer)

## Maintenance Checklist

Before adding new content, verify:

- [ ] No duplication between a rule and the matching skill
- [ ] No contradictions between a rule and the matching skill
- [ ] All cross-reference links resolve
- [ ] New skill has a trigger-style `description`
- [ ] New skill content > 20 lines lives in `references/`, not in `SKILL.md`
- [ ] Examples use generic names, not project-specific ones
