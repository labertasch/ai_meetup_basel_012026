# Step 5: Add Tailwind CSS MCP Server

## Setup Command

```bash
claude mcp add tailwindcss -- npx tailwindcss-mcp-server
```

This adds the Tailwind CSS MCP server, giving Claude access to the full Tailwind utility reference.

## Prompt

```
Install Tailwind CSS v4 and restyle the entire dashboard
with a modern dark theme using Tailwind utilities.
Use the new CSS-first configuration approach.
```

## What Changes

1. Claude installs Tailwind CSS v4 and configures it
2. Uses the MCP server to look up correct utility classes
3. Replaces hand-written CSS with Tailwind utilities
4. Applies a dark theme using Tailwind's dark mode classes
5. Ensures responsive design with Tailwind breakpoints

## Key Observations

- MCP gives Claude access to the latest Tailwind v4 API
- No hallucinated class names -- Claude verifies utilities via MCP
- The styling is consistent because Claude references the design system
