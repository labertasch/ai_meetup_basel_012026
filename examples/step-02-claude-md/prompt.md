# Step 2: Create CLAUDE.md

## What is CLAUDE.md?

`CLAUDE.md` is the first file Claude reads when it enters a project. It's the **project brain** — role, build commands, conventions, all in one place.

## The File

See [CLAUDE.md](CLAUDE.md) in this directory.

## What Each Section Does

### Role Definition
```markdown
You are a **senior frontend developer**
specializing in SvelteKit and TypeScript.
```
Sets Claude's persona. This measurably improves code quality, naming conventions, and architectural decisions. Without it, Claude generates generic code.

### Build & Run
```markdown
## Build & Run
- `npm run dev` — start dev server
- `npm run build` — production build
```
Prevents Claude from guessing build commands. It knows exactly how to run, test, and verify your project.

### Code Style
```markdown
## Code Style
- TypeScript strict mode
- Svelte 5 runes — no legacy syntax
- Components < 100 lines
```
Ensures consistent conventions across every file Claude touches.

## Before vs After

| Without CLAUDE.md | With CLAUDE.md |
|-------------------|----------------|
| Claude guesses the framework version | Claude knows it's SvelteKit with Svelte 5 |
| Generic variable names and patterns | Senior-level naming and architecture |
| May use wrong build commands | Runs exact commands from CLAUDE.md |
| No code style enforcement | Follows your conventions every time |

## Key Observations

- Claude reads `CLAUDE.md` automatically at the start of every session
- **Role** sets the quality bar for all generated code
- **Build commands** prevent Claude from guessing
- This is the foundation — Steps 3+ build on top of it
