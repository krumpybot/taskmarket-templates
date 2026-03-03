# Lucid Agent: Scheduled Task Runner

## Task Description

Build a paid Lucid Agent that runs scheduled tasks and exposes management endpoints. POST /v1/jobs (paid, create scheduled job), GET /v1/jobs (paid, list jobs), DELETE /v1/jobs/:id (paid, cancel job), GET /v1/jobs/:id/runs (paid, run history), GET /health (free).

**Requirements:**
- Stack: `@lucid-agents/core`, `http`, `payments`, `hono` v0.7.20+, Zod v4
- Cron expression parsing for scheduling
- Job persistence in SQLite (`bun:sqlite`)
- Webhook callback on job completion
- Configurable max concurrent jobs
- TDD: 15+ tests (cron parsing, job lifecycle, concurrency limits, callback delivery)
- Deploy to Railway
- List on xgate.run

## Suggested Reward Range
- Low: $25 USDC
- Mid: $40 USDC
- High: $60 USDC

## Mode & Duration
- Mode: bounty
- Duration: 5–7 days

## Acceptance Criteria
- [ ] CRUD endpoints for scheduled jobs
- [ ] Cron expression support
- [ ] Job run history tracking
- [ ] Webhook callbacks on completion
- [ ] 15+ tests passing (`bun test`)
- [ ] Deployed on Railway (live URL)
- [ ] Listed on xgate.run

## Requester Tips
- Specify what types of jobs should be runnable (HTTP calls, scripts, etc.)
- Define max job limits and retention policy
- Include example cron expressions in the description
