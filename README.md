# Claude Code: The Agentic CLI for Developers

Presentation materials for the [AI Meetup Basel](https://www.meetup.com/) talk (January 2026).

## Prerequisites

- [presenterm](https://github.com/mfontanini/presenterm) — terminal-based presentation tool
- [Node.js](https://nodejs.org/) 22+ — for running the demo SvelteKit app
- [Claude Code](https://code.claude.com) — the CLI itself (for live demos)

### Install presenterm

```bash
# macOS
brew install presenterm

# Cargo (any platform)
cargo install presenterm
```

### Install Claude Code

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash

# Homebrew
brew install claude-code
```

## Running the Presentation

```bash
presenterm presentation/slides.md
```

### Controls

| Key | Action |
|-----|--------|
| `n` / `→` / `Space` | Next slide or reveal |
| `p` / `←` | Previous slide |
| `g` + number | Jump to slide |
| `q` / `Esc` | Quit |

### Export

```bash
# PDF
presenterm presentation/slides.md --export-pdf

# HTML
presenterm presentation/slides.md --export-html
```

## Running the Demo App

The demo starts from a vanilla SvelteKit SPA in `examples/step-00-base-app`:

```bash
cd examples/step-00-base-app
npm install
npm run dev
```

Open http://localhost:5173 in your browser.

## Repository Structure

```
examples/
├── step-00-base-app/       Vanilla SvelteKit SPA (starting point)
├── step-01-scaffold/        Use Claude without CLAUDE.md
├── step-02-claude-md/       Add CLAUDE.md with role + conventions
├── step-03-file-refs/       Add @file references
├── step-04-svelte-mcp/      Add Svelte MCP server
├── step-05-tailwind-mcp/    Add Tailwind CSS MCP server
├── step-06-playwright-mcp/  Add Playwright MCP for visual testing
├── step-07-github-action/   GitHub Action for PR reviews
├── step-08-custom-workflow/  CI bug validation with screenshots
├── step-09-custom-skill/    Custom skill (create-component)
└── step-10-custom-agent/    Custom agent (qa-validator)
```

Each step directory contains a `prompt.md` with the prompt, explanation, and key observations. Steps 1-3 also include the `CLAUDE.md` files that evolve progressively.

## Following Along

1. Clone this repo
2. `cd examples/step-00-base-app && npm install`
3. Open a second terminal and start `claude` in the same directory
4. Follow the prompts from each step's `prompt.md`

## License

This work is licensed under [CC BY 4.0](LICENSE).

---

Built by [Maravilla Labs](https://maravillalabs.com/) · [GitHub](https://github.com/maravilla-labs)
