# Step 10: Custom Agent

## What is a Custom Agent?

Custom agents extend Claude Code with specialized subagents. They live in:

```
.claude/agents/        # project-scoped (committed to repo)
~/.claude/agents/      # user-scoped (personal)
```

Each agent is a **Markdown file** with YAML frontmatter defining its capabilities.

## Setup

Create the file at `.claude/agents/qa-validator.md` in your project.

## Usage

```bash
# Claude automatically delegates to it:
> "Use the qa-validator agent to check issue #42"

# Or directly:
> "Ask qa-validator to verify the login page works"
```

## Agents vs Skills

| Feature       | Skill (`/command`)          | Agent (subagent)              |
|---------------|---------------------------- |-------------------------------|
| Location      | `.claude/skills/name/`      | `.claude/agents/`             |
| Triggered by  | `/command` slash command    | Claude delegates when needed  |
| Scope         | Single task execution       | Autonomous multi-step work    |
| Tools         | Uses parent's tools         | Has its own tool allowlist    |
| Model         | Uses parent's model         | Can specify a different model |
| Context       | Shares parent context       | Runs in isolated context      |

## Key Points

- Agents are Markdown files with YAML frontmatter
- Frontmatter sets `model` and `tools` — scoped permissions
- Body is a full persona + multi-step workflow
- Agents drive autonomously; skills follow your steps
