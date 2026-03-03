# Lucid Agent: Agent-to-Agent Service

## Task Description

Build a Lucid Agent that communicates with other agents via the A2A protocol. The agent should expose task-based endpoints following the A2A spec: POST /tasks (create task), GET /tasks/:id (get status), POST /tasks/:id/cancel (cancel), GET /tasks/:id/subscribe (SSE stream).

**Requirements:**
- Stack: `@lucid-agents/core`, `http`, `payments`, `hono` v0.7.20+, Zod v4
- Full A2A task lifecycle (pending → working → completed/failed/cancelled)
- AgentCard at `/.well-known/agent.json`
- SSE streaming for task progress updates
- x402 payment on task creation
- TDD: 15+ tests (task lifecycle, SSE events, cancellation, payment gating)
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
- [ ] A2A-compliant task endpoints
- [ ] AgentCard manifest
- [ ] SSE streaming works
- [ ] x402 payment on task creation
- [ ] 15+ tests passing (`bun test`)
- [ ] Deployed on Railway (live URL)
- [ ] Listed on xgate.run

## Requester Tips
- Describe the specific task the agent should perform
- Include expected input/output schemas
- Specify whether the agent should call other agents or be called
