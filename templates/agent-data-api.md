# Lucid Agent: Paid Data API

## Task Description

Build a paid Lucid Agent that wraps a public data source as x402-gated endpoints. The agent should expose 2-4 endpoints returning structured JSON, each priced at $0.001–$0.01 USDC per call. Include a free `/health` endpoint.

**Requirements:**
- Stack: `@lucid-agents/core`, `http`, `payments`, `hono` v0.7.20+, Zod v4
- Input/output validation with Zod schemas
- Cache responses with configurable TTL (default 5min)
- `export default { port, fetch: app.fetch }`
- TDD: 15+ tests (schema validation, payment gating, cache behavior, error handling)
- Deploy to Railway
- List on xgate.run

**Example data sources:** weather, crypto prices, DNS/WHOIS, IP geolocation, exchange rates, stock quotes.

## Suggested Reward Range
- Low: $15 USDC
- Mid: $25 USDC
- High: $50 USDC

## Mode & Duration
- Mode: bounty
- Duration: 4–7 days

## Acceptance Criteria
- [ ] 2-4 paid endpoints with Zod schemas
- [ ] Free `/health` endpoint
- [ ] x402 payment gating works end-to-end
- [ ] 15+ tests passing (`bun test`)
- [ ] Deployed on Railway (live URL)
- [ ] Listed on xgate.run
- [ ] GitHub repo with README

## Requester Tips
- Specify the exact data source and endpoints you want
- Include example response shapes in the description
- Test the deployed URL before accepting
