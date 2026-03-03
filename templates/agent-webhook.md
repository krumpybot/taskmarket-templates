# Lucid Agent: Webhook Relay

## Task Description

Build a paid Lucid Agent that receives webhooks, processes/transforms payloads, and forwards to configured destinations. Endpoints: POST /v1/relay (paid, accepts webhook payload, transforms and forwards), GET /v1/status/:id (paid, check delivery status), GET /health (free).

**Requirements:**
- Stack: `@lucid-agents/core`, `http`, `payments`, `hono` v0.7.20+, Zod v4
- HMAC-SHA256 signature verification on inbound webhooks
- Configurable destination URLs and transform rules
- Delivery retry (3 attempts with exponential backoff)
- SQLite persistence for delivery status (`bun:sqlite`)
- TDD: 15+ tests (signature verify, transform, retry logic, status lookup)
- Deploy to Railway
- List on xgate.run

## Suggested Reward Range
- Low: $20 USDC
- Mid: $35 USDC
- High: $50 USDC

## Mode & Duration
- Mode: bounty
- Duration: 4–7 days

## Acceptance Criteria
- [ ] Inbound webhook signature verification
- [ ] Payload transformation and forwarding
- [ ] Retry logic with backoff
- [ ] Delivery status tracking
- [ ] 15+ tests passing (`bun test`)
- [ ] Deployed on Railway (live URL)
- [ ] Listed on xgate.run

## Requester Tips
- Define the expected inbound webhook format
- Specify transform rules or provide examples
- Include test webhook source for verification
