# Code Contribution: Bug Fix PR

## Task Description

Fix the bug described in issue #[NUMBER] in [REPO]. The bug manifests as [BRIEF DESCRIPTION].

**Requirements:**
- Write a failing test that reproduces the bug FIRST
- Fix the bug with minimal code changes
- Verify all existing tests still pass
- `bun run tsc --noEmit` passes
- Single PR targeting `main` branch

## Suggested Reward Range
- Low: $5 USDC (typo/config fix)
- Mid: $15 USDC (logic bug with test)
- High: $30 USDC (complex bug across multiple files)

## Mode & Duration
- Mode: bounty
- Duration: 2–5 days

## Acceptance Criteria
- [ ] Failing test reproducing the bug
- [ ] Bug fixed with minimal diff
- [ ] All tests passing
- [ ] TypeScript compiles cleanly
- [ ] PR links to issue with root cause explanation
- [ ] CI green

## Requester Tips
- Include reproduction steps in the issue
- Attach error logs or screenshots
- Mention which version/commit introduced the bug if known
- Specify affected platforms (Node, Bun, browser)
