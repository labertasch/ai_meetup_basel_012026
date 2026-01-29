# Step 0: Base App

## What This Is

A vanilla SvelteKit SPA scaffolded from the CLI. This is the starting point before any Claude Code configuration is added.

## How It Was Created

```bash
npx sv create step-00-base-app --template minimal --types ts --no-add-ons
```

Then switched to `adapter-static` with SPA fallback for client-side routing.

## Running It

```bash
cd examples/step-00-base-app
npm install
npm run dev
```

## What Happens Next

From this vanilla starting point, the remaining steps progressively add Claude Code configuration:

1. **Step 1** — Use Claude without CLAUDE.md (flies blind)
2. **Step 2** — Add CLAUDE.md with role + conventions
3. **Step 3** — Add `@file` references for progressive disclosure
4. **Steps 4–6** — Add MCP servers (Svelte, Tailwind, Playwright)
5. **Steps 7–8** — GitHub Actions for CI automation
6. **Step 9** — Custom skill (create-component)
7. **Step 10** — Custom agent (qa-validator)
