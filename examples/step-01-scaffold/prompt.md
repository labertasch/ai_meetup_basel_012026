# Step 1: Scaffold WITHOUT CLAUDE.md

## Prompt

```
Create a SvelteKit SPA for a task management app with:
- A dashboard showing task statistics
- A task list with filtering and sorting
- A task detail view with editing
- Use TypeScript and SvelteKit's SPA mode (adapter-static with fallback)
```

## What Claude Does

1. Creates a SvelteKit project with `adapter-static` for SPA mode
2. Sets up routes: `/`, `/tasks`, `/tasks/[id]`
3. Adds TypeScript types, mock data, components
4. Runs `npm run build` to verify

## What's Missing

Without a proper CLAUDE.md, Claude has **zero project context**:

- No code style guidance — it picks whatever it wants
- No design tokens — colors and spacing are inconsistent
- No conventions — each file may use different patterns
- No role definition — output is generic, not senior-level
- No build commands — Claude guesses how to run the project

## The Question

> "What if we could give Claude a project brain?"

That's what CLAUDE.md is — and we build it in Step 2.

## Key Observations

- Claude creates a working project, but flies blind
- Without a role, the code quality is generic
- Without conventions, every file may look different
- This step exists to show the **contrast** with Steps 2+
