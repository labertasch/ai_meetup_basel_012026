# AI Meetup Basel - January 2026

Presentation repo for "Claude Code: The Agentic CLI for Developers" talk at AI Meetup Basel.

## Project Structure

```
.
├── CLAUDE.md                          # This file
├── presentation/
│   ├── slides.md                      # Main slide deck (presenterm)
│   ├── assets/
│   │   ├── maravilla-logo.png         # Maravilla Labs logo
│   │   └── screenshots/              # Demo step screenshots
│   └── themes/
│       └── maravilla-dark.yaml        # Custom dark theme
└── examples/                          # Live demo step-by-step cheat sheets
    ├── step-00-base-app/              # Vanilla SvelteKit SPA (starting point)
    │   ├── src/                       # SvelteKit source code
    │   ├── package.json               # Dependencies & scripts
    │   ├── svelte.config.js           # adapter-static SPA config
    │   └── prompt.md                  # Setup instructions
    ├── step-01-scaffold/              # Use Claude without CLAUDE.md
    │   ├── CLAUDE.md                  # Minimal CLAUDE.md (no role, no refs)
    │   └── prompt.md                  # Prompt + explanation
    ├── step-02-claude-md/             # Create CLAUDE.md with role + conventions
    │   ├── CLAUDE.md                  # Basic role + build commands + code style
    │   └── prompt.md                  # Explains the role pattern
    ├── step-03-file-refs/             # Add @file references
    │   ├── CLAUDE.md                  # CLAUDE.md with @imports
    │   ├── design-system.md           # Color tokens, component patterns
    │   ├── test-patterns.md           # Vitest + Playwright conventions
    │   └── prompt.md                  # Explains @path import syntax
    ├── step-04-svelte-mcp/            # Add Svelte MCP server
    │   ├── mcp-config.json            # MCP config snippet
    │   └── prompt.md                  # Prompt + explanation
    ├── step-05-tailwind-mcp/          # Add Tailwind CSS MCP server
    │   ├── mcp-config.json            # MCP config snippet
    │   └── prompt.md                  # Prompt + explanation
    ├── step-06-playwright-mcp/        # Add Playwright MCP for testing
    │   ├── mcp-config.json            # MCP config snippet
    │   └── prompt.md                  # Prompt + explanation
    ├── step-07-github-action/         # GitHub Action for Claude review
    │   ├── claude-review.yml          # Workflow file
    │   └── prompt.md                  # Setup + explanation
    ├── step-08-custom-workflow/        # CI bug validation with screenshots
    │   ├── claude-issue-triage.yml    # Workflow file
    │   └── prompt.md                  # Flow + explanation
    ├── step-09-custom-skill/          # Custom skill (create-component)
    │   ├── SKILL.md                   # Skill definition with frontmatter
    │   ├── design-system.md           # Supporting file for the skill
    │   └── prompt.md                  # Usage + explanation
    └── step-10-custom-agent/          # Custom subagent
        ├── agent-definition.md        # Agent markdown file
        └── prompt.md                  # Usage + explanation
```

## Presenterm Quick Reference

### Running the presentation

```bash
# Preview
presenterm presentation/slides.md

# Export to PDF
presenterm presentation/slides.md --export-pdf

# Export to HTML
presenterm presentation/slides.md --export-html
```

### Key controls during presentation

- `n` / `→` / `Space` — next slide or next pause
- `p` / `←` — previous slide
- `g` — go to slide (type number)
- `q` / `Esc` — quit

### Slide syntax (Markdown)

- `<!-- end_slide -->` — slide separator
- `<!-- pause -->` — pause within a slide (reveal on keypress)
- `<!-- incremental_lists: true -->` — reveal list items one by one
- `<!-- jump_to_middle -->` — vertically center content
- `<!-- column_layout: [1, 1] -->` — two-column layout
- `![](path/to/image.png)` — embed image

### Theme

The custom theme is at `presentation/themes/maravilla-dark.yaml` and is referenced in the slides.md frontmatter. It uses colors from the maravillalabs.com dark mode:

| Role        | Hex       | Token     |
|-------------|-----------|-----------|
| Background  | `#0f172a` | slate-900 |
| Foreground  | `#f1f5f9` | slate-100 |
| Accent      | `#60a5fa` | blue-400  |
| Muted       | `#94a3b8` | slate-400 |
| Code BG     | `#1e293b` | slate-800 |
| Border      | `#334155` | slate-700 |
| Highlight   | `#fb7185` | rose-400  |

## Editing Guidelines

- Keep slides concise — bullet points, not paragraphs
- Use `<!-- pause -->` to reveal content progressively
- Code blocks should be short (10-15 lines max)
- Test any slide changes with `presenterm presentation/slides.md`
