# Code Contribution: New Feature PR

## Task Description

Implement [FEATURE NAME] as described in issue #[NUMBER]. The feature should be added to [PACKAGE/LOCATION] in the [REPO] monorepo.

**Requirements:**
- Follow existing code style and conventions
- Add TypeScript types for all public APIs
- Include JSDoc comments on exported functions/types
- TDD: write tests first, then implement
- All existing tests must continue to pass
- `bun run tsc --noEmit` passes
- Single PR targeting `main` branch

## Suggested Reward Range
- Low: $10 USDC (small utility function)
- Mid: $25 USDC (new module with tests)
- High: $50 USDC (cross-package feature with integration tests)

## Mode & Duration
- Mode: bounty
- Duration: 3–7 days

## Acceptance Criteria
- [ ] Feature implemented per issue spec
- [ ] Tests added and passing
- [ ] TypeScript compiles cleanly
- [ ] No breaking changes to existing APIs
- [ ] PR with clear description and linked issue
- [ ] CI green

## Requester Tips
- Link the specific issue with detailed requirements
- Specify the target package/directory
- Mention any related code or prior art in the repo
- Set clear scope boundaries (what's in vs out)
