# Step 3: Add @file References

## What Changed

CLAUDE.md now uses `@path` imports to link to detail documents:

```markdown
## Architecture
- **Styling**: @design-system.md
- **Testing**: @test-patterns.md
```

## How @path Works

### In CLAUDE.md (import syntax)
```markdown
- **Styling**: @design-system.md
```
`@path` in CLAUDE.md means **import**. Claude loads the referenced file on demand, keeping CLAUDE.md concise while giving access to detailed context.

### In Interactive Mode (context pull)
```bash
> @src/lib/TaskList.svelte refactor this
> @design-system.md check color tokens
```
`@file` in interactive mode pulls the file into the current prompt context. Use it for ad-hoc tasks where you want Claude to see specific files.

## Progressive Disclosure

The key principle: **CLAUDE.md stays short, details live in linked files.**

```
CLAUDE.md (concise)
  └── @design-system.md (color tokens, component patterns)
  └── @test-patterns.md (Vitest + Playwright conventions)
```

Claude reads the linked files when it needs them — not upfront. This keeps context efficient.

## Files in This Step

- `CLAUDE.md` — now with `@` imports in the Architecture section
- `design-system.md` — color tokens, component patterns, spacing
- `test-patterns.md` — Vitest + Playwright conventions

## Key Observations

- `@path` in CLAUDE.md = import, loaded on demand
- `@file` in interactive mode = pull file into context
- Progressive disclosure: CLAUDE.md stays concise, details live in linked files
- This pattern scales — add more `@` refs as your project grows
