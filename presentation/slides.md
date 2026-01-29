---
theme:
  path: themes/maravilla-dark.yaml
---


<!-- new_lines: 5 -->

![](assets/meetup-image.png)
# Claude Code: The Agentic CLI for Developers

### senol@maravillalabs.com

<!-- end_slide -->

# Agenda

<!-- incremental_lists: true -->

- What is Claude Code?
- Installation & First Run
- **Live Demo**: 10 steps from zero to production workflow
- Getting Started Today
- Q&A

<!-- end_slide -->

# What is Claude Code?

<!-- incremental_lists: true -->

- **Agentic coding tool** that lives in your terminal
- Reads, edits, and runs code **autonomously**
- Understands your **full codebase** context
- Unix philosophy: composable & scriptable
- Available on: **Terminal, IDE, GitHub, Web**

<!-- pause -->

> Think of it as a senior developer pair-programming with you
> in the terminal -- one that never gets tired.

<!-- end_slide -->

# Installation & First Run

Install with one command:

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash

# Homebrew
brew install claude-code

# Windows
winget install Anthropic.ClaudeCode
```

<!-- pause -->

Start an interactive session:

```bash
claude
```

<!-- pause -->

Or pipe content directly:

```bash
cat app.py | claude "explain this code"
```

<!-- end_slide -->

<!-- jump_to_middle -->

# Live Demo: Building with Claude Code

### 10 steps from zero to production workflow

<!-- end_slide -->

# Demo Step 1: Scaffold WITHOUT CLAUDE.md

### Starting from a vanilla SvelteKit SPA (`step-00-base-app`):

```
Create a task management app with:
- A dashboard showing task statistics
- A task list with filtering and sorting
- A task detail view with editing
```

<!-- pause -->

### What happens:

<!-- incremental_lists: true -->

- Claude creates the project — but flies blind
- No code style, no design tokens, no conventions
- "What if we could give Claude a project brain?"

<!-- end_slide -->

# Demo Step 2: Create CLAUDE.md

### The project brain — first file Claude reads:

```markdown
# TaskFlow
You are a **senior frontend developer**
specializing in SvelteKit and TypeScript.

## Build & Run
- `npm run dev` — start dev server
- `npm run build` — production build
- `npm run check` — type-check

## Code Style
- TypeScript strict mode
- Svelte 5 runes — no legacy syntax
- Components < 100 lines
```

<!-- pause -->

### Three things this gives Claude:

<!-- incremental_lists: true -->

- **Role** sets the quality bar for all generated code
- Build commands prevent Claude from guessing
- Claude reads CLAUDE.md first, every session

<!-- end_slide -->

# Demo Step 3: Add @file References

### CLAUDE.md evolves — now with `@` imports:

```markdown
## Architecture
- **Styling**: @design-system.md
- **Testing**: @test-patterns.md
```

<!-- pause -->

### `@` in interactive mode — pull files into context:

```bash
> @src/lib/TaskList.svelte refactor this
> @design-system.md check color tokens
```

<!-- pause -->

### Progressive disclosure:

<!-- incremental_lists: true -->

- `@path` in CLAUDE.md = import, loaded on demand
- `@file` in interactive mode = pull into context
- CLAUDE.md stays concise, details live in linked files

<!-- end_slide -->

# Demo Step 4: Add Svelte MCP

### Add the MCP server:

```bash
claude mcp add -s project svelte -- npx -y @sveltejs/mcp
```

<!-- pause -->

### Prompt:

```
Add a reusable modal component following Svelte 5
best practices with runes and snippets
```

<!-- pause -->

### Without MCP vs With MCP:

<!-- incremental_lists: true -->

- **Without**: Claude may use outdated Svelte 4 slot syntax
- **With**: Claude queries live docs, uses `{#snippet}` blocks and `$props()` rune
- MCP = real-time documentation access, not stale training data

<!-- end_slide -->

# Demo Step 5: Add Tailwind CSS MCP

### Add the MCP server:

```bash
claude mcp add tailwindcss -- npx tailwindcss-mcp-server
```

<!-- pause -->

### Prompt:

```
Install Tailwind CSS v4 and restyle the dashboard
with a modern dark theme using Tailwind utilities
```

<!-- pause -->

### What changes:

<!-- incremental_lists: true -->

- Claude installs Tailwind v4, configures it
- Looks up correct utility classes via MCP
- No hallucinated class names -- verified against real API
- Replaces hand-written CSS with Tailwind utilities

<!-- end_slide -->

# Demo Step 6: Add Playwright MCP

### Add the MCP server:

```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```

<!-- pause -->

### Prompt:

```
Open the app, navigate to the task list, take a
screenshot to verify the layout looks correct
```

<!-- pause -->

### The paradigm shift:

<!-- incremental_lists: true -->

- Claude can now **see** your app, not just read code
- Launches a real browser, navigates, takes screenshots
- Visual validation during development
- Catches layout issues that code review would miss

<!-- end_slide -->

# Demo Step 7: GitHub Action

### `.github/workflows/claude-review.yml`:

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  pull_request:
    types: [opened, synchronize]

jobs:
  claude:
    if: github.event_name == 'pull_request' ||
      contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      issues: write
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

<!-- pause -->

### What this enables:

<!-- incremental_lists: true -->

- **@claude** in PR or issue comments triggers action
- Automated review on every push
- Claude can implement changes and push commits
- Follows your `CLAUDE.md` project standards

<!-- end_slide -->

# Demo Step 8: CI Bug Validation

### The "wow" moment -- a self-contained visual QA pipeline

<!-- pause -->

### CI sets up everything before Claude runs:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
  - run: npm ci
  - run: npx playwright install --with-deps chromium
  - run: npm run dev &
  - run: npx wait-on http://localhost:5173
  - name: Create MCP config
    run: |   # Playwright with --headless for CI
      cat > /tmp/pw-mcp.json << 'EOF'
      { "mcpServers": { "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest",
                   "--headless", "--browser", "chromium"]
      }}}
      EOF
  - uses: anthropics/claude-code-action@v1
    with:
      claude_args: --mcp-config /tmp/pw-mcp.json
```

<!-- pause -->

Claude just uses the infrastructure -- dev server, Playwright, MCP -- all ready.

<!-- end_slide -->

# Demo Step 9: Custom Skill

### `.claude/skills/create-component/SKILL.md`:

```markdown
---
name: create-component
description: Create a new Svelte component following
  the project design system and conventions
---

Create a new Svelte component based on $ARGUMENTS.

See [design-system.md](design-system.md) for tokens.

## Rules
1. Use Svelte 5 runes ($state, $derived, $props)
2. Apply design system color tokens and spacing
3. Add data-testid attributes for testing
4. Keep under 100 lines
5. Export TypeScript types for props
```

<!-- pause -->

### Directory structure and usage:

```
.claude/skills/create-component/
├── SKILL.md
└── design-system.md
```

```bash
> /create-component TaskCard with priority badge
```

<!-- pause -->

<!-- incremental_lists: true -->

- Skills live in `.claude/skills/name/SKILL.md`
- `[file.md](file.md)` links supporting files inside the skill directory
- `/command` = reusable team workflow; `@file` = ad-hoc context
- Frontmatter: `name` + `description` — tells Claude when to auto-load

<!-- end_slide -->

# Demo Step 10: Custom Agent

### `.claude/agents/qa-validator.md`:

```markdown
---
name: qa-validator
description: Validates bugs with Playwright
model: claude-sonnet-4-20250514
tools: [Bash, Read, Glob, Grep, Task]
---

You are a QA validation agent. When given a bug report:

1. Read the issue — what page, expected vs actual behavior
2. Start the dev server, install missing deps
3. Use Playwright to open the page and reproduce
4. Take screenshots at each step
5. Report: "Confirmed" or "Could not reproduce"
   — include screenshots and a suggested code fix
```

<!-- pause -->

### Agents vs Skills:

<!-- incremental_lists: true -->

- **Skills** (`/command`) — you drive, Claude follows steps
- **Agents** — Claude drives: own model, own tools, autonomous
- Frontmatter sets `model` and `tools` — scoped permissions
- Body is a full persona + multi-step workflow

<!-- pause -->

```bash
> "Use qa-validator to check issue #42"
> @src/routes/tasks/+page.svelte check this page
```

<!-- end_slide -->

# Plugins: Package & Distribute

### Turn your skills, agents, and hooks into a shareable plugin:

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # name, version, author
├── skills/
│   └── create-component/
│       └── SKILL.md
├── agents/
│   └── qa-validator.md
└── hooks/
    └── hooks.json
```

<!-- pause -->

### Install & share:

```bash
# Test locally
claude --plugin-dir ./my-plugin

# Install from a marketplace
/plugin install my-plugin
```

<!-- pause -->

<!-- incremental_lists: true -->

- Plugins = packaged skills + agents + hooks + MCP servers
- Namespaced commands: `/my-plugin:create-component`
- Create your own marketplace to distribute across teams
- **Docs**: https://code.claude.com/docs/en/plugins

<!-- end_slide -->

# What To Do Next

### The full `.claude/` directory:

```
.claude/
├── CLAUDE.md               # project brain
├── rules/                  # modular conventions
│   └── code-style.md
├── skills/                 # reusable workflows
│   └── create-component/
│       ├── SKILL.md
│       └── design-system.md
└── agents/                 # autonomous helpers
    └── qa-validator.md
```

<!-- pause -->

### Resources

- **Docs**: https://code.claude.com
- **Skills**: https://skills.sh
- **GitHub Action**: `anthropics/claude-code-action`

<!-- end_slide -->

<!-- jump_to_middle -->

# Thank You!

### Questions?

Şenol Taş (senol@maravillalabs.com)

X: @thelabertasch

GitHub: https://github.com/maravilla-labs/

---

&nbsp;

<!-- column_layout: [1, 10] -->

<!-- column: 0 -->

![](assets/maravilla-logo.png)

<!-- column: 1 -->

**Maravilla Labs**

www.maravillalabs.com

<!-- end_slide -->

<!-- jump_to_middle -->

![](assets/qr-repo.png)

**github.com/labertasch/ai_meetup_basel_012026**
