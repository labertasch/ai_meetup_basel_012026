# Step 6: Add Playwright MCP Server

## Setup Command

```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```

This adds the Playwright MCP server, enabling Claude to control a real browser -- navigate pages, click elements, and take screenshots.

## Prompt

```
Open the app at localhost:5173, navigate to the task list,
and take a screenshot to verify the layout looks correct.
Check that the dashboard stats are visible and the task
list renders all items.
```

## What Changes

- Claude now has the ability to **see** the running app, not just read code
- Uses Playwright MCP to launch a browser session
- Navigates to `localhost:5173`, interacts with the UI
- Takes screenshots for visual validation
- Reports what it sees: layout issues, missing elements, visual bugs

## Key Observations

- This is a paradigm shift: Claude validates visually, not just syntactically
- Playwright MCP enables browser automation without writing test scripts
- Claude can compare what it built against what it intended
- Useful for quick visual QA during development
