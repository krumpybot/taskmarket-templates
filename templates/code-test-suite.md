# Code Contribution: Test Suite PR

## Task Description

Add comprehensive test coverage to [PACKAGE] in [REPO]. Current coverage is [LOW/NONE]. Target: [NUMBER]+ tests covering core functionality.

**Requirements:**
- Use the repo's existing test framework (Bun test / Vitest)
- Cover: happy paths, error paths, edge cases, type contracts
- Mock external dependencies (network, filesystem, APIs)
- Tests must be deterministic (no flaky/timing-dependent tests)
- Group tests logically by module/function
- `bun test` green, `bun run tsc --noEmit` passes
- Single PR targeting `main` branch

## Suggested Reward Range
- Low: $10 USDC (5-10 tests for a small module)
- Mid: $25 USDC (15-20 tests across a package)
- High: $50 USDC (30+ tests with integration coverage)

## Mode & Duration
- Mode: bounty
- Duration: 3–7 days

## Acceptance Criteria
- [ ] [NUMBER]+ tests written and passing
- [ ] Covers happy paths, errors, and edge cases
- [ ] External deps properly mocked
- [ ] No flaky tests
- [ ] TypeScript compiles cleanly
- [ ] PR with test plan in description
- [ ] CI green

## Requester Tips
- List the specific functions/modules to test
- Provide example inputs/outputs where helpful
- Mention any existing test patterns in the repo to follow
- Specify minimum test count
