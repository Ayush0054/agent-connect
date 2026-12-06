# Agent Connect — to do

What we plan to add next. [SPEC.md](SPEC.md) describes what is built; this file describes what is planned. When an item is built, move it into SPEC.md and record the decision in [LOG.md](LOG.md).

## Why

Agents now call APIs and MCP tools far more often than people do, in bursts, in parallel, and sometimes in loops. Today the gateway decides **who** may call **which** tool. It does not decide **how much**. A granted agent stuck in a loop can call a tool without limit, and every call reaches the app.

Agent Connect already sits on the one path every tool call takes: it knows the agent, the owner, the app and the tool, and it logs the outcome. That makes it the right place to limit traffic, and later to meter and charge for it.

## 1. Traffic control

Each item has a GitHub issue with details.

| # | Item | Issue | Status |
| --- | --- | --- | --- |
| T1 | Rate limit and cap concurrency of tool calls per agent and per tool. A Durable Object holds a token bucket and an in-flight counter. The check runs in `mcp/server.ts`, right after `hasGrant()` and before the app is called. | [#3](https://github.com/Ayush0054/agent-connect/issues/3) | Not built |
| T2 | Record `session_id`, `args_hash`, `duration_ms` and `cost_units` in `action_log`. This is the base for loop detection, usage reports and billing. | [#4](https://github.com/Ayush0054/agent-connect/issues/4) | Not built |
| T3 | Detect loops and runaway sessions. Trip a circuit breaker for one session when the same tool is called with the same arguments too often, or errors are retried instantly. Other sessions of the agent keep working. | [#5](https://github.com/Ayush0054/agent-connect/issues/5) | Not built |
| T4 | Let owners set limits on grants (calls per hour, calls at once) and a cap per connection across all agents, on the Permissions page. | [#6](https://github.com/Ayush0054/agent-connect/issues/6) | Not built |
| T5 | Tell agents when and why a call was limited: which limit, when it resets, what is left. Return 429 with `Retry-After` at the HTTP level. MCP has no standard for this, so the format is an Agent Connect contract. | [#7](https://github.com/Ayush0054/agent-connect/issues/7) | Not built |
| T6 | Rate limit client registration and the OAuth endpoints for hosts. Same as item 6 in SPEC.md section 6. | [#8](https://github.com/Ayush0054/agent-connect/issues/8) | Not built |
| T7 | Cache each connection's tool list instead of listing it from the app on every `/mcp` request. | [#9](https://github.com/Ayush0054/agent-connect/issues/9) | Not built |

## 2. Monetization

Ideas, not decided. These depend on T2 (metering) and T4 (limits on grants).

| # | Item | Status |
| --- | --- | --- |
| M1 | **Agent access for API providers.** Sell the gateway to companies getting heavy agent traffic: every call verified, limited and logged, and no code change for apps connected through an OpenAPI spec. Priced by verified agent calls, with analytics in higher tiers. | Idea |
| M2 | **Price per tool.** An app sets a price on each tool. The gateway meters each call and charges the agent's owner, and Agent Connect takes a share. | Idea |
| M3 | **Price and spending cap on the consent page.** Show the price next to each tool, and let the owner set a spending cap per agent. A cap is a limit from T4 counted in money. | Idea |
| M4 | **Ledger with reservations.** Reserve the estimated cost before a call and settle the actual cost after it. Charge only for `success` outcomes, never for `transport_error`. | Idea |
| M5 | **Payment methods.** Prepaid credits through Stripe first. Later, x402 or Stripe MPP for agents without an account. | Idea |
| M6 | **Paid plans for owners.** Free tier with a few agents and connections; paid tiers for more agents, longer activity history and teams. | Idea |

Once money moves, a stolen agent token can spend money, not only make calls. Prices and caps must be visible on the consent page and enforced on every call.

## 3. Order

1. T2 and T1, so every call is measured and limited.
2. T5, so limited agents back off instead of retrying.
3. T3 and T4.
4. T6 and T7, independent of the rest.
5. Monetization only after there is real traffic: M4 and M3 first, then M2.
