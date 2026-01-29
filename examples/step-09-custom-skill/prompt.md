# Step 9: Custom Skill

## What is a Skill?

Skills are reusable slash commands. They live in:

```
.claude/skills/name/       # project-scoped (committed to repo)
~/.claude/skills/name/     # user-scoped (personal)
```

Directory name becomes the command: `create-component/` → `/create-component`.

## Skill Structure

```
.claude/skills/create-component/
├── SKILL.md              # Main skill definition (with frontmatter)
└── design-system.md      # Supporting file referenced by the skill
```

## Key File: SKILL.md

See [SKILL.md](SKILL.md) in this directory.

The frontmatter has two required fields:
- `name` — lowercase, hyphens (matches the directory name)
- `description` — tells Claude *what* the skill does and *when* to auto-load it

## Supporting Files

Skills can reference supporting files using markdown links:

```markdown
See [design-system.md](design-system.md) for tokens.
```

These links resolve **within the skill directory**. Claude reads them on demand.

## Usage

```bash
# Slash command — reusable workflows:
> /create-component TaskCard with priority badge

# @ syntax — ad-hoc file targeting:
> @src/lib/TaskList.svelte refactor this component
```

**`/command`** = reusable team workflows (skills).
**`@file`** = pull any file into prompt context for one-off tasks.

## Connecting Skills to CLAUDE.md

Your CLAUDE.md can reference skills so Claude knows when to use them:

```markdown
## Workflows
- After adding a component, use `/create-component`
```

## Key Points

- Skills live in `.claude/skills/name/SKILL.md`
- `[file.md](file.md)` links supporting files **inside the skill directory**
- Frontmatter: `name` + `description` — tells Claude when to auto-load
- `$ARGUMENTS` placeholder captures input after the command
- `/command` = reusable team workflow; `@file` = ad-hoc context
