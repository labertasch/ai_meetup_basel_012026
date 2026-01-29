# Step 7: GitHub Action for Claude Code Review

## Setup

1. Add `ANTHROPIC_API_KEY` to your GitHub repository secrets
2. Create the workflow file at `.github/workflows/claude-review.yml`
3. Push to the repository

## What the Workflow Does

- Triggers on **pull request** open/sync events
- Triggers when someone comments **@claude** on a PR, issue, or review comment
- Claude reviews the code changes and provides feedback
- Claude can implement requested changes and push commits

## Triggers

The workflow responds to three event types:

- `pull_request` — automatic review on open/sync
- `issue_comment` — respond to `@claude` mentions in issue threads
- `pull_request_review_comment` — respond to `@claude` mentions in PR review threads

## How to Use

```
# In a PR comment:
@claude review this PR for security issues

# In an issue:
@claude implement this feature based on the description
```

## Key Points

- Uses the official `anthropics/claude-code-action@v1`
- Claude follows your project's `CLAUDE.md` conventions
- Works with any CI provider that supports GitHub Actions
- Claude has full context of the PR diff and codebase
- Bot recursion is prevented by the `if` condition filtering on event type and comment body
