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
