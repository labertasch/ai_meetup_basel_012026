# Test Patterns

## Unit Tests (Vitest)

- Co-locate test files: `Component.test.ts` next to `Component.svelte`
- Use `@testing-library/svelte` for component tests
- Mock stores with `vi.mock()`, not manual stubs
- Test behavior, not implementation details

## E2E Tests (Playwright)

- Place in `tests/` directory at project root
- Name files: `feature-name.spec.ts`
- Use `data-testid` attributes for selectors
- Wait for network idle before assertions

## After UI Changes

Run E2E tests to verify visually:

```
npx playwright test
```
