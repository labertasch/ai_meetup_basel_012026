# Step 8: CI Bug Validation with Screenshots

## Overview

This workflow turns Claude into a **visual QA bot** on CI. When a bug issue is opened with the `bug` label, the CI pipeline sets up all infrastructure and hands it to Claude for visual investigation.

## The Key Insight

The workflow is **self-contained**. All setup happens in CI steps *before* Claude runs:

1. **Node.js & dependencies** — `actions/setup-node` + `npm ci`
2. **Playwright browsers** — `npx playwright install --with-deps chromium`
3. **Dev server** — started as a background process with `npm run dev &`
4. **Wait for server** — `npx wait-on http://localhost:5173`
5. **MCP config** — written to `/tmp/playwright-mcp.json` with `--headless` flag
6. **Claude runs** — receives `prompt` and `claude_args: --mcp-config /tmp/playwright-mcp.json`

Claude doesn't need to start servers or install anything. It just uses what's available.

## The Flow

```
Bug issue opened                  Claude comments on issue
     |                                     |
     v                                     v
  CI triggers          -->    "Confirmed: button overflows
  Sets up Node + deps         on viewport < 640px. Missing
  Installs Playwright         responsive class on .submit-btn"
  Starts dev server                  +
  Creates MCP config            [screenshot.png]
  Runs Claude
```

## Important CI Details

- Uses `prompt` (not `direct_prompt` which is deprecated)
- Playwright runs with `--headless` flag — no display available in CI
- MCP config is passed via `claude_args: --mcp-config /path/to/file.json`
- Dev server is a background process (`&`) so CI continues to the next step
- `wait-on` ensures the server is ready before Claude starts

## Key Points

- Claude validates bugs **visually**, not just by reading code
- Screenshots are uploaded directly to the GitHub issue
- All infrastructure setup is explicit CI steps, not left to Claude
- This is the "wow" moment: AI-powered visual QA in CI
- No manual reproduction needed for layout/visual bugs
