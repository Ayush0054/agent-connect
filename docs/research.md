# Research: AI agent access to the web

**Research snapshot:** 25 December 2026  
**Status:** Research and proposed directions, not an implementation commitment.

## 1. Problem

AI agents increasingly access internet services through search and crawling, direct HTTP calls, MCP tools, and computer-use browsers. Website operators need a way to decide which automated clients can access content, what actions they can perform, what limits apply, and whether access should be paid. Users also need control over which agents can act on their behalf.

These are related but different problems. A provider identity does not establish user delegation. A user granting a tool does not override an application's policy. A content license does not necessarily grant access to a protected resource.

### Traffic types

| Traffic | Examples | Primary control |
| --- | --- | --- |
| AI training crawlers | Bulk content acquisition | Crawl policy, licensing, edge enforcement |
| Search crawlers | Indexing and search discovery | Crawl policy and licensing |
| User-initiated fetchers | An agent retrieves a page for an answer | Agent identity, resource access and payment |
| Computer-use agents | Browser navigation, form submission, checkout | Signed browser traffic, application authorization, session and action policy |
| API/MCP agents | Structured calls to an app or tool | OAuth, delegated grants, application authorization, metering |

## 2. Existing standards and products

| Technology | What it solves | What it does not solve |
| --- | --- | --- |
| [Robots Exclusion Protocol (RFC 9309)](https://www.rfc-editor.org/rfc/rfc9309.html) | Declares permitted crawling paths. OpenAI, for example, distinguishes search and training bots. | Not access authorization; a client can ignore the declaration. User-initiated fetches may be handled differently. |
| [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) | Identification, analytics and allow/block policies for AI crawler traffic. | Not a complete delegated user-authorization system. |
| [Cloudflare Pay Per Crawl](https://developers.cloudflare.com/ai-crawl-control/features/pay-per-crawl/what-is-pay-per-crawl/) | Websites set a price for participating crawlers; HTTP 402 communicates the price and supported clients can request paid access. Cloudflare acts as merchant of record. | Closed beta according to the documentation reviewed; not a universal negotiation or payments layer for all browsers and agents. |
| [Web Bot Auth](https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol-01) | Automated clients sign HTTP requests so recipients can verify a provider/service identity, using HTTP Message Signatures ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html)). | Does not prove user consent, the task's purpose, or the identity of an agent that never identifies itself. The IETF protocol document is still a draft. |
| [HUMAN AgenticTrust](https://docs.humansecurity.com/applications/manage-ai-agent-permissions) | Website operators can configure permissions for known agents: read content, engage, create an account, log in, change an account, checkout and request rate limits. | A provider-specific implementation; permissions depend on identification and enforcement coverage. |
| [Really Simple Licensing (RSL)](https://rslstandard.org/guide/what-is-rsl) | Machine-readable usage and compensation terms for content, including pay-per-crawl and pay-per-inference; associated license and crawler authorization protocols. | A policy document alone cannot enforce access against a non-cooperative client or guarantee downstream content use. |
| [x402](https://docs.cdp.coinbase.com/x402/how-it-works) | Open protocol for HTTP-native per-request payments, including machine-to-machine payments. A server quotes a price, a supported client supplies payment authorization, and the service verifies/settles it. | Payment is not identity or action authorization; clients must support the protocol. |
| OAuth 2.0 / MCP authorization | Scoped delegated application access and user consent. | Does not by itself distinguish an AI agent provider, establish site-wide crawling rules or price a request. |

### Computer-use support already exists

[OpenAI's agent access documentation](https://developers.openai.com/commerce/agent-access) explains that certain ChatGPT cloud-browser requests can carry Web Bot Auth signatures. It documents verification support at Akamai, Cloudflare, HUMAN and Vercel. A site can allowlist a verified agent while retaining other security controls.

A signed browser request may include `Signature`, `Signature-Input` and `Signature-Agent` headers. A site retrieves the trusted provider's public keys and verifies the request according to the signature protocol. This is different from trusting a User-Agent string, a claimed agent name, or a request's apparent behavior.

HUMAN AgenticTrust is especially close to the website-owner permission dashboard discussed here: it exposes activity-level and rate-limit policies for known agents. This is evidence of an existing market, not evidence that every browser or action can be reliably identified.

### Charging for access

In Cloudflare's pay-per-crawl model, a protected request may receive:

```http
HTTP/2 402 Payment Required
crawler-price: USD 0.01
```

The amount is illustrative; see the [crawler integration documentation](https://developers.cloudflare.com/ai-crawl-control/features/pay-per-crawl/use-pay-per-crawl-as-ai-owner/crawl-pages/). Compatible crawlers can submit payment intent on a subsequent request. x402 provides a separate HTTP payment handshake with signed payment data and verification. Neither protocol should be assumed to be interchangeable with the other.

The gateway must enforce authorization independently of billing. Metering, spending limits, price validation, idempotent settlement and explicit user payment consent are needed before permitting an agent to spend money.

## 3. What Agent Connect already implements

The current [README](../README.md), [SPEC](SPEC.md) and server SDK describe a user-controlled, framework-neutral MCP gateway:

```text
Agent / MCP host
  -> per-agent token + user consent
  -> Agent Connect gateway
       -> check agent + connection + tool grant
       -> attach app credential and signed agent assertion
       -> record tool execution outcome
  -> MCP or OpenAPI-backed REST app
       -> validate app credential and agent identity (if integrated)
       -> optional application-side authorization
```

| Capability | Status in current project | Evidence / qualification |
| --- | --- | --- |
| Agent-specific identity and revocation | Built | [Agent token authentication](../apps/gateway/src/routes/mcp.ts) and [grant lookup](../apps/gateway/src/stores/grants.ts). |
| User consent and per-tool grants | Built | [SPEC](SPEC.md), [MCP server](../apps/gateway/src/mcp/server.ts). Grants are checked again at tool execution. |
| App OAuth/API-key credential forwarding | Built | MCP and OpenAPI adapters; credentials remain in gateway storage. |
| Signed delegated identity | Built | [Assertion issuer](../apps/gateway/src/upstream/assertion.ts) issues a 60-second ES256 JWT containing agent, owner, connection, tool, audience and app-token hash. |
| Application-side authorization | Built, optional for integrated MCP apps | [Server SDK](../packages/server-sdk/src/index.ts) exposes `authorizeAgent(context)` after verification. |
| Execution logging | Built | [MCP server](../apps/gateway/src/mcp/server.ts) records success, tool errors and transport errors for invoked tools. Rejected or unexposed calls are not necessarily logged. |
| Legacy REST APIs | Built with limits | [REST adapter](../apps/gateway/src/upstream/restApp.ts) forwards an assertion; the app may ignore it. SDK verification for arbitrary REST handlers is not yet provided. |
| Rate limits, concurrency, usage metering, loop detection | Planned | [TODO](TODO.md), T1–T7. |
| Per-tool pricing, budgets, ledger, x402/other payment methods | Ideas | [TODO](TODO.md), M1–M6. |
| General website HTTP and browser access | Not built | UI-only websites cannot currently connect; MCP tools are the unit of access. |
| Independent provider identity (e.g. Web Bot Auth) | Not built | Current signed assertions identify Agent Connect-managed agents, not necessarily independently verified model/host providers. An agent's display name is not proof of its provider. |

The existing app-side callback is directly relevant to the website-authorization idea:

```ts
authorizeAgent: async ({ appUserId, agentId, toolName }) => {
  return db.agentCanUseTool(appUserId, agentId, toolName)
}
```

The SDK checks the trusted gateway's signature, issuer, audience, expiry, tool name and binding to the app access token. It then returns a 403 error if the application policy denies the operation. This is already a second authorization layer, in addition to the user's grant.

Important limitations: the contract is Agent Connect-specific, the SDK trusts a configured gateway, and the existing token hash/tool binding is not equivalent to signing an arbitrary HTTP request. The JWT includes a unique ID, but the SDK does not currently consume it in a replay cache. The source and project specifications were inspected for this research; the end-to-end tests were not rerun.

## 4. Potential extension: Agent Connect for the web

The user-side gateway and an inbound website-side gateway are complementary, not replacements for each other.

| Actor | Owns |
| --- | --- |
| Agent provider / host | A verifiable service identity and request-signing keys, when supported. |
| End user | Delegated grants, consent, budgets and revocation of their agents. |
| Website operator | Allowed resources/actions, application-side permissions, licensing, pricing and traffic limits. |
| Agent Connect | Identity normalization, policy evaluation, forwarding of authorized requests, metering and audit events for traffic it processes. |

```text
Known signed agent / MCP host / browser agent
                    |
          identity verification
                    |
     Agent Connect / inbound edge middleware
                    |
   provider policy + user delegation (if needed)
        + website resource/action policy
                    |
       rate limits + optional payment
                    |
          origin website / application
                    |
        audit and metering events
```

A protected request should be allowed only where applicable user delegation, website policy, and resource-specific authorization all allow it. Payment does not override denial.

Implementation options to investigate:

- **Start with an HTTP server SDK or Hono middleware.** Verify Agent Connect assertions for explicitly registered REST operations, and extend the context to include route, method, and normalized action. Define a new request-bound assertion format before treating one as proof for arbitrary HTTP traffic. Keep native app OAuth and authorization intact.
- **Verify Web Bot Auth at the edge.** Use an approved issuer/key trust configuration, verify covered components, freshness and replay defenses per the relevant protocol, and distinguish verified provider identity from delegated agent and app-user identity.
- **Add a website-owner policy plane.** Allow owners to set provider, agent, authenticated user, resource, action and rate-limit policies. Keep the app's authorization authoritative. For direct external traffic there may be no Agent Connect user or delegated agent ID; model that explicitly.
- **Integrate payment and content licensing.** Reuse the existing roadmap (metering, grant limits, budgets and reservations). Evaluate x402 and RSL alongside existing billing systems rather than inventing an incompatible protocol.
- **Offer browser integration for cooperating agents.** Accept signed browser traffic through normal application routes, use session context and enforce sensitive actions server-side. A page-level rule by itself is insufficient because one page may trigger many backend actions.

Illustrative website policy (not an existing Agent Connect config or standard):

```yaml
agent_access:
  unauthenticated_or_unverified:
    protected_resources: deny
  verified_agents:
    - resource: /articles/*
      action: read
      access: paid
      price:
        amount: "0.01"
        currency: USD
    - resource: /api/orders
      action: create_order
      require:
        - delegated_user_consent
        - application_authorization
      rate_limit: 10/minute
  log_policy_decisions: true
```

This does NOT imply that unverified clients on public pages can all be classified as AI. Preserve ordinary human access if the site wishes, and require positive authorization for protected resources instead of trusting an absence of bot signals. Never rely only on DOM controls or HTTP method (some GETs have side effects, and some POSTs only query data).

## 5. Security and operational questions

- How do we trust and rotate provider keys without allowing an attacker-controlled issuer or key-discovery URL to introduce SSRF or identity spoofing?
- How are user consent, provider identity and agent-instance identity separated and verified? How do revocation and expiry propagate?
- How do we bind assertions to the exact request (method, target, body digest where applicable) and prevent replay? How do we verify all signed components and enforce freshness?
- How do we enforce app-level object authorization and sensitive operations independently of an agent grant? Never allow a broad tool grant to bypass the app's RBAC.
- How do we handle a browser using a normal human session without declaring its automation? Cryptographic signatures enable positive verification, not universal detection. Unverified is not synonymous with malicious or human. Use bot detection as a supplemental signal.
- How do we meter retries, cache hits and errors, and avoid charging twice? Reserve within approved user budgets before work and settle idempotently under explicit pricing terms.
- What should be logged? Record verified identity, resource/action, decision, timestamp, correlation ID, outcome and costs where relevant; minimize personal data and avoid storing raw credentials, sensitive payloads or unnecessary browsing history.
- How do we avoid direct-to-origin bypass and handle CDN caches, redirects, streaming, cross-origin requests and API endpoints called from browser pages?

## 6. Research priorities

1. Continue the existing [TODO](TODO.md) traffic-control work first: metering, rate/concurrency limits, meaningful limit errors and grant-level budgets.
2. Prototype REST assertion verification and a small website-side policy middleware on an example app. Demonstrate that both user grants and site policies must allow a protected action.
3. Prototype genuine Web Bot Auth verification for a cooperating client using the draft and RFC 9421. Test malformed, expired, replayed and mismatched signatures and untrusted issuers.
4. Validate the site-owner use case with an example of content access and one state-changing application action. Compare against existing offerings; determine where Agent Connect adds value beyond bot management.
5. Evaluate pricing/settlement and RSL interoperability. Only implement payment after metering, explicit consent, revocation and spending-limit controls are reliable.

The differentiator worth testing is an interoperable layer joining **who the agent is, whose authority it is using, what the destination permits, how much it may do, and how its actions are accounted for** across MCP, APIs and (where cooperating identity is available) browser traffic. This is a hypothesis for extending the existing project, not a claim that no competitor addresses it.

## 7. References

- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
- [OpenAI — Overview of crawlers](https://developers.openai.com/api/docs/bots)
- [IETF — HTTP Message Signatures for automated traffic, draft-ietf-webbotauth-httpsig-protocol-01](https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol-01)
- [RFC 9421 — HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421.html)
- [Cloudflare — Web Bot Auth](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/)
- [Cloudflare — AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/)
- [Cloudflare — Pay Per Crawl](https://developers.cloudflare.com/ai-crawl-control/features/pay-per-crawl/what-is-pay-per-crawl/)
- [OpenAI — Cloud browser access to websites](https://developers.openai.com/commerce/agent-access)
- [HUMAN — Manage AI agent permissions](https://docs.humansecurity.com/applications/manage-ai-agent-permissions)
- [RSL — Really Simple Licensing 1.0 specification](https://rslstandard.org/rsl)
- [RSL and AI Preferences](https://rslstandard.org/guide/ai-preferences)
- [Coinbase — How x402 works](https://docs.cdp.coinbase.com/x402/how-it-works)
- [x402 open-source repository](https://github.com/x402-foundation/x402)
- [Agent Connect technical specification](SPEC.md) and [planned work](TODO.md)
