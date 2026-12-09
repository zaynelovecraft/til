# Stopping AI-Generated "Test Slop" with an `AGENTS.md` Testing Contract

> Date: 2026-12-09

When coding agents write both the implementation and the tests in the same session, they frequently mock out the exact module under test so CI turns green without guarding any real production behavior.

Adding a short **Testing Contract** directly into your repository's `AGENTS.md` prevents hollow unit tests before a PR ever reaches human Code Owners:

```markdown
## Testing Contract (Required Before Opening a PR)
- Never mock the module you are testing just to satisfy an assertion.
- Every bug fix must include a test that fails before the fix and passes after it.
- Query UI elements by accessible role/label (`getByRole`, `getByLabelText`)—never brittle CSS classes.
- For every happy-path test on an async action, include at least one error or retry-state test.
- Avoid JSX snapshots unless asserting a serialized wire/protocol format.
```

During PR review, run a five-second **mutation check**: mentally delete the primary `if` guard in the changed component. If every new test would still pass, delete the test and replace it with an integration or Playwright user-flow assertion.

### Takeaway

Line coverage cannot distinguish real behavioral tests from mocked tautologies—encode strict testing rules in `AGENTS.md` and pair them with end-to-end failure-path checks in CI. For the full Playwright rubric, see [AI Code Review Bottleneck: Stopping Test Slop in Next.js](https://www.zaynelovecraft.com/articles/ai-code-review-bottleneck-test-slop-nextjs).
