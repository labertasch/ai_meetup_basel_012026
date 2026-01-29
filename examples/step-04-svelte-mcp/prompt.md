# Step 4: Add Svelte MCP Server

## Setup Command

```bash
claude mcp add -s project svelte -- npx -y @sveltejs/mcp
```

This adds the official Svelte MCP server to the project scope, giving Claude access to Svelte documentation and best practices.

## Prompt

```
Add a reusable modal component following Svelte 5 best practices
with runes and snippets. It should support:
- A title prop
- A children snippet for body content
- A footer snippet for action buttons
- Close on Escape key and backdrop click
- Animated entry/exit with Svelte transitions
```

## What Changes

- With MCP: Claude queries Svelte docs for snippet syntax, rune patterns, and transition APIs
- Produces idiomatic Svelte 5 code using `{#snippet}` blocks and `$props()` rune
- Without MCP: Claude might fall back to older Svelte 4 slot-based patterns

## Key Observations

- The MCP server provides real-time documentation access
- Claude uses the `svelte_docs` tool to look up snippet syntax
- Output follows current Svelte 5 conventions, not outdated patterns
