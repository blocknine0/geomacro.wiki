# GeoMacro Global Risk Gate

**Explainable, fail-closed Pre-Execution Risk Gate API & MCP across 100+ countries** covering **Geopolitics**, **Macro / FX**, and **Critical Minerals**.

Every Risk Gate call aggregates derived factual risk telemetry across official releases, private OSINT, and media signals into an **Ed25519-signed advisory verdict** (`CONTINUE`, `REDUCE_LIMIT`, `REQUIRE_APPROVAL`, or `PAUSE`) with `execution_authorized: false`, `copyright_owner: "Geomacro"`, 12 market-impact sub-gates, signal velocity, and zero raw copyrighted article text.

---

## Live Pricing (Unified Across All 3 Categories)

### Pay-Per-Call (Keyless x402 v2 USDC / USDt0)
No account or API key required. Insufficient evidence costs **$0**.

| Tier | Price (USDC) | Credits | Output Scope |
| :--- | :--- | :--- | :--- |
| **FOCUSED** (`BASIC`) | **$0.05** | 5 credits | Core risk verdict, score delta, signal velocity, and primary trigger summary |
| **STANDARD** | **$0.15** | 15 credits | Corroborated multi-source verdict, 12 market-impact sub-gates, and affected assets/corridors |
| **COMPLEX** | **$0.25** | 25 credits | Full multi-source synthesis, cross-border corridor impact, and confidence rationale |

**Supported Networks:** Base (`eip155:8453`), Polygon PoS (`eip155:137`), Arc (`eip155:5042`), and X Layer (`eip155:196`).

### Monthly Credit Packs (1 credit = $0.01 USD)
Unused credits roll over and never expire. Purchase at [https://geomacro.live/pricing](https://geomacro.live/pricing):

| Pack | Price | Credits Included | Effective Value | Call Equivalents (FOCUSED / STANDARD / COMPLEX) |
| :--- | :--- | :--- | :--- | :--- |
| **Small** | **$15** | 1,800 credits (+20%) | $18 | Up to 360 / 120 / 72 calls |
| **Standard** *(Most Popular)* | **$30** | 4,000 credits (+33%) | $40 | Up to 800 / 266 / 160 calls |
| **Best** | **$60** | 9,000 credits (+50%) | $90 | Up to 1,800 / 600 / 360 calls |

---

## Quickstart for AI Agents & Developers

### 1. Connect via Streamable HTTP MCP (Free Discovery)
```json
{
  "mcpServers": {
    "geomacro": {
      "type": "http",
      "url": "[https://geomacro.live/api/mcp](https://geomacro.live/api/mcp)"
    }
  }
}




Call the x402 v2 Risk Gate (Keyless HTTP 402)
Bash
curl -sS -X POST "[https://geomacro.live/api/v1/payments/usdc-risk-gate](https://geomacro.live/api/v1/payments/usdc-risk-gate)" \
  -H "Content-Type: application/json" \
  -d '{"country_iso3":"IND","category":"GEOPOLITICS","tier":"BASIC","network":"base"}'
For X Layer (eip155:196), use https://geomacro.live/api/v1/payments/xlayer-risk-gate.




Discovery, Registries & Endpoints
Website & Store: https://geomacro.live/pricing

Risk Gate Explorer: https://geomacro.live/risk-gate

Documentation: https://geomacro.live/docs

A2A Agent Card (AP2): https://geomacro.live/.well-known/agent.json

x402 Discovery: https://geomacro.live/.well-known/x402.json

OpenAPI (x402): https://geomacro.live/openapi-x402.json

ERC-8004 Base Mainnet (Agent #1233018): https://geomacro.live/.well-known/agent-registration.json

OKX.AI Marketplace (Agent #16453): https://www.google.com/search?q=https://www.okx.ai/agents/16453

Official MCP Registry (io.github.blocknine0/geomacro v1.1.0): https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.blocknine0/geomacro

Contact: contact@geomacro.live