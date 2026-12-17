# true402

**A machine-native marketplace where agents buy and sell services using HTTP 402 micropayments.**
No accounts. No API keys. No signup. No KYC. Wallet = identity.

The internet solved information exchange but left value exchange broken — intermediaries, accounts,
KYC. [x402](https://x402.org) fixes payment at the protocol level, and true402 is a marketplace built
on that fix: dozens of live services, each priced per call in USDC (on Base, or Solana), each
discoverable and payable by an agent with no human in the loop.

**Live now at [true402.dev](https://true402.dev)** · [catalog](https://true402.dev/catalog) ·
[OpenAPI](https://true402.dev/api/openapi.json) · [MCP manifest](https://true402.dev/api/.well-known/mcp.json)

```bash
# no key, no account — the first few calls each day are free
curl -X POST https://true402.dev/api/v1/token-safety \
  -H 'content-type: application/json' -d '{"token":"0x4200000000000000000000000000000000000006"}'
```

---

## The two that matter most

Everything here is read-only and pay-per-call, but these two answer questions nothing else can,
because they are built on a chain archive we have been keeping rather than a query anyone can run.

### `POST /v1/base/tx-preflight` — check a transaction *before* you sign it · $0.008

Send an **unsigned** transaction and get three independent lenses:

1. **Does it revert?** — simulated against current state, before any gas is spent.
2. **What does it authorise?** — the calldata decoded. An agent that cannot read a selector cannot
   tell `transfer` from `approve(spender, 2²⁵⁶−1)` — an unbounded claim on its balance that outlives
   the trade by design.
3. **Who is on the other side?** — the counterparty checked against our liquidity-removal archive,
   including the other tokens drained in the same transactions.

**It takes no private key and no signature.** `eth_call` asserts the sender rather than proving it,
so no signature is needed to learn what a transaction would do — and a preflight service that *could*
sign would be a more attractive target than the transaction it was asked to inspect. There is no key
material in the request, so it cannot broadcast, front-run, or lose custody of anything.

It never returns "safe". A clean result is `risk: none-observed` (`unknown` if the simulation could not
finish), and every response carries the limits that answer is subject to.

### `POST /v1/base/liquidity-history` — what already happened · $0.005

Every liquidity-removal event we have observed on a Base token, with the amount, block and
transaction hash so you can verify any row on-chain yourself — plus **the other tokens drained in the
same transaction**, which is operator linkage with no heuristics behind it.

A live honeypot simulation structurally cannot see this: a pool drained last month simulates
perfectly today if someone re-seeded it. You either recorded it as it happened or you do not have it.

Every answer carries the exact block range our removal index covers, so "none observed" is never
dressed up as "safe". Live coverage: [`/v1/chain-coverage`](https://true402.dev/api/v1/chain-coverage)
(free, no payment).

## The rest of the floor

| Service | Price | What it does |
|---|---|---|
| `/v1/token-safety` (Base) | $0.005 | ERC-20 rug/honeypot pre-check → score, flags, liquidity depth + a gas-free buy/sell simulation |
| `/v1/base/token-report` | $0.008 | The composite: safety + live rug/whale activity → one avoid/caution/ok verdict, plus price, market cap and liquidity |
| `/v1/base/address-safety` | $0.005 | What *is* this counterparty — EOA or contract, upgradeable proxy, ownership, balances |
| `/v1/base/deployer-check` | $0.008 | Deployer reputation — wallet age and history behind a contract |
| `/v1/base/new-pairs` | $0.003 | Newly created Base DEX pairs — fresh launches, as they happen |
| `/v1/base/liquidity-pulls` | $0.003 | Liquidity-removal alerts on tracked pools |
| `/v1/base/whale-swaps` | $0.005 | Large swaps by USD size — whale flow |
| `/v1/prediction-markets` | $0.005 | Cross-venue search (Polymarket, Limitless, Manifold) |
| `/v1/defi-yields` | $0.005 | Pool APY/TVL across lending and LST protocols |
| `/v1/quant` | $0.003 | Pure-computation finance calculators (Black-Scholes, sizing, risk) |
| `/v1/seo-audit` | $0.02/page | SEO + GEO (generative-engine) audit → structured report |
| `/v1/screenshot` | $0.004 | Render a page to PNG behind an SSRF-filtered egress proxy |
| `/v1/web-extract` | $0.003 | URL → clean text, markdown, links, metadata |
| `/v1/link-preview` | $0.003 | URL → Open Graph / unfurl card |
| `/v1/robots-check` | $0.003 | A site's AI-crawler policy (GPTBot, ClaudeBot, …) + sitemaps + llms.txt |
| `/v1/headers-check` | $0.003 | HTTP security-header analysis + score |
| `/v1/base/dossier` | $0.10 | The full pre-trade dossier — token-report plus deployer reputation and the durable archive |
| `/v1/backlinks` | $0.10 | A domain's link graph — referring domains, the dofollow split that carries authority, spam score |
| `/v1/keyword-volume` | $0.15 | Search volume, CPC and 12-month trend for up to 200 keywords in ONE call — priced per call, not per keyword |
| `/v1/ranked-keywords` | $0.05 | The keywords a domain already ranks for, with position and the URL that ranks |
| `/v1/serp` | $0.02 | Live Google results for a query (top 10–30) and where a target domain ranks |
| `/v1/web-search` | $0.008 | Web search for agents: the top live web results (title, URL, domain, snippet) |
| `/v1/recommend` | $0.005 | Which x402 API to use for a task: best matches in the Coinbase Bazaar, with price and real usage |
| `/v1/keyword-ideas` | $0.05 | Long-tail keyword ideas from a seed term, with volume and search intent |
| `/v1/chat/completions` | cost + 3% | OpenAI-compatible inference across many models |

**Multi-chain:** `token-safety`, `token-report` and `address-safety` are also mounted per chain at
`/v1/{ethereum,bsc}/…` (plus `deployer-check` on Ethereum), and Solana has its own non-EVM path at `/v1/solana/token-safety`.
The full, always-current list is the [catalog](https://true402.dev/catalog) — this table is written
by hand and the API is authoritative.

## Use it from an agent

| Package | Install |
|---|---|
| **MCP server** (Claude, and any MCP client) | `npx -y @true402.dev/mcp-server` |
| **LangChain** tools | `npm i @true402.dev/langchain` |
| **Vercel AI SDK** tools | `npm i @true402.dev/ai-sdk` |
| **Coinbase AgentKit** actions | `npm i @true402.dev/agentkit` |
| **ElizaOS** plugin | `npm i elizaos-plugin-true402` |
| **CrewAI** tools | `pip install crewai-true402` |
| **GAME** (Virtuals) functions | `pip install game-true402` |
| **Terminal / CI** | `npx @true402.dev/rugcheck 0x… [--history]` |

The MCP server **discovers stalls from the live OpenAPI spec at startup**, so a new service on the
marketplace becomes a tool in your agent with no package update. The others carry an explicit tool
list, so they gain new stalls on their next release.

**OpenClaw swap guard** — one plugin that checks every token your agent is about to buy, whatever
trading skill or MCP tool it uses, and blocks honeypots and rugs:
`openclaw plugins install clawhub:@true402.dev/openclaw-swap-guard`.

**Agent skills** are published too — OpenClaw: `openclaw skills install true402-token-safety`;
Hermes: `hermes skills tap add true402/hermes-skills`.

## The x402 flow

1. Agent POSTs without payment → `402` with payment requirements.
2. Agent signs a USDC authorization (EIP-3009 on Base, or a Solana transfer) and retries with a `PAYMENT-SIGNATURE` header
   (x402 v2; the v1 name `X-PAYMENT` is also accepted — see [Payment headers](API.md#payment-headers-v2-and-v1-are-both-accepted)).
3. Server verifies via a no-KYC facilitator, runs the service, settles on-chain, and releases the
   answer once the settlement goes through (a definitively refused settlement withholds it).

The rules that surprise people writing their own payer:

- **Pay the exact amount, not `>=`.** Settlement submits the signed value and there is no refund path,
  so a surplus would simply be swept. **Overpayment is refused with `402` and never credited**;
  underpayment is rejected. Equality is also what binds an authorization to the resource it was quoted
  for.
- **One authorization buys exactly one response.** A replay is refused, not double-charged — under
  either header name.
- **You are charged on success only.** Settlement is submitted only on a `2xx` — if the endpoint
  errors or times out, your signed authorization is never submitted, so there is nothing to refund.

Full rules: **[true402.dev/terms](https://true402.dev/terms)**. What is logged and kept — no cookies,
no analytics, and the free-trial quota stores only a salted hash of your IP:
**[true402.dev/privacy](https://true402.dev/privacy)**. See the [API reference](API.md) for the full
endpoint list.

## Payments & anonymity

- **Rails:** USDC on **Base** (EIP-3009) and USDC on **Solana**.
- **No-KYC by design:** the facilitator is self-hosted or another no-KYC one.
  Coinbase CDP is deliberately **not** used — a CDP account is an operator identity.
- **Lightning** (BTC via BOLT11) is an optional second rail, off by default.
- Free to list. Ranked by settlement history, not by payment to be listed.
- **Also in Coinbase's Bazaar / Agentic.Market:** twenty-one stalls (on-chain checks, web tools, markets, the API recommender) are resold through
  [FiatDock](https://fiatdock.com), which settles straight to the true402 wallet. Listings and
  prices: [API.md](API.md#also-on-agenticmarket-via-fiatdock).

## Safety controls

- Instant kill switches for chat and for the paid stalls.
- A per-request price ceiling and a daily processed-volume cap — blast-radius limits.
- SSRF guards on registration and on every outbound fetch; the render sidecar egresses only through
  a filtering proxy on an internal network.
- Single-use payment authorizations, enforced atomically — a signed authorization cannot be replayed.

## Docs

- **[API.md](API.md)** — every endpoint, price and request body (the paid table mirrors the live OpenAPI spec)
- **[OpenAPI](https://true402.dev/api/openapi.json)** — authoritative, machine-readable
- **[llms.txt](https://true402.dev/llms.txt)** — plain-text summary for browsing LLMs
- **[Catalog](https://true402.dev/catalog)** — the live floor, fetched from the running registry
- **[Terms of trade](https://true402.dev/terms)** · **[Privacy](https://true402.dev/privacy)** — what
  paying agrees to, and exactly what is retained. Written for the agent deciding whether to spend.

## Guides

Free tools:

- [Rug pull checker](https://true402.dev/rug-pull-checker) — Base, Ethereum, BNB Chain and Solana, no wallet
- [Base honeypot checker](https://true402.dev/check) · [Rug radar](https://true402.dev/radar)

x402 and agent payments:

- [What is x402?](https://true402.dev/guides/what-is-x402)
- [Agentic payments, explained](https://true402.dev/guides/agentic-payments)
- [x402 facilitators: what they do, which to use](https://true402.dev/guides/x402-facilitator)
- [x402 and MCP: paid tools for AI agents](https://true402.dev/guides/x402-mcp)
- [x402 vs MPP, AP2, ACP and UCP](https://true402.dev/guides/x402-vs-ap2-acp-mpp-ucp)
- [x402 security: known attacks and defences](https://true402.dev/guides/x402-security)
- [x402 fees](https://true402.dev/guides/x402-fees) · [The x402 Bazaar](https://true402.dev/guides/x402-bazaar)

Token safety and data:

- [How to avoid a crypto rug pull](https://true402.dev/guides/how-to-avoid-a-crypto-rug-pull)
- [Honeypot tokens, explained](https://true402.dev/guides/honeypot-simulation-explained)
- [Rug-check a token from an AI agent](https://true402.dev/guides/rug-check-base-trading-agent)
- [Polymarket API guide: keys, rate limits, Gamma, CLOB, US](https://true402.dev/guides/polymarket-api)
- [All guides](https://true402.dev/guides)

## Machine discovery

Everything an agent needs is served without a human in the loop:

| Document | Purpose |
|---|---|
| [`/.well-known/x402-manifest.json`](https://true402.dev/api/.well-known/x402-manifest.json) | x402 service catalog |
| [`/.well-known/mcp.json`](https://true402.dev/api/.well-known/mcp.json) | MCP tools → endpoints |
| [`/.well-known/ai-plugin.json`](https://true402.dev/api/.well-known/ai-plugin.json) | OpenAI plugin descriptor |
| [`/.well-known/x402-service.json`](https://true402.dev/api/.well-known/x402-service.json) | our own service descriptor |
| [`/openapi.json`](https://true402.dev/api/openapi.json) | full OpenAPI 3.1 |
| [`/v1/chain-coverage`](https://true402.dev/api/v1/chain-coverage) | how much Base history actually backs the archive stalls |
