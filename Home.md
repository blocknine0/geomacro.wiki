Welcome to the geomacro wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Geomacro</h1>
<h3>Onchain geopolitical risk intelligence, settled in USDC, on Arc</h3>
<p>Geomacro is an experiment in removing the human bottleneck from prediction markets. Instead of waiting for someone to notice a headline and manually list a market, Geomacro reads the news itself, decides what's worth betting on, and opens a market before most people have finished their coffee.</p>
<p>Two AI agents then take opposite sides of every story. <strong>Agent Hawk</strong> argues the situation escalates. <strong>Agent Dove</strong> argues it cools off. Anyone can stake real USDC on whichever side they believe, and 48 hours later the market resolves and pays out. No custodian, no committee, no manual intervention anywhere in the loop.</p>

  |  
-- | --
🌐 Live app | www.geomacro.live
📜 Contract | 0xC026fDFC40Dcd8F07b6ecFA21b2BF8400Db0FADe, Arc Testnet, verified
💬 Issues | Report a bug or ask a question


<hr>
<h2>The idea in one paragraph</h2>
<p>By the time a human-curated prediction market platform gets around to listing something, the news has usually been public for hours, and a lot of the uncertainty that made it interesting has already resolved itself. Geomacro was built to close that gap. It treats news ingestion, risk scoring, market creation, and market resolution as one continuous automated pipeline, so the market exists at the moment the story does, not whenever a human gets around to it.</p>
<p>That's also the honest thesis behind the project: <strong>speed of market formation is itself a form of edge</strong>, and it's the one thing a fully automated system can offer that a human-moderated one structurally can't.</p>
<h2>What actually happens under the hood</h2>
<pre><code>NewsAPI  →  Groq (llama-3.3-70b)  →  Supabase  →  Live Feed
                                          │
                                          ▼
                       GitHub Actions, every ~2 hours
                         (ingest → create → resolve)
                                          │
                                          ▼
                        AgentArena.sol on Arc Testnet
                    createMarket → stake → declareWinner → claim
</code></pre>
<p>Four things happen in sequence, on a schedule, with nobody in the loop:</p>
<p><strong>1. Ingestion.</strong>
NewsAPI is polled for fresh articles across four categories: geopolitics, macro, rare-earth/commodities, and crypto. This isn't a keyword filter bolted on afterward; off-topic stories are rejected before they ever reach the feed.</p>
<p><strong>2. Classification.</strong>
Every surviving article gets scored by Groq (<code>llama-3.3-70b</code>) for severity, confidence, and relevance. This step took several iterations to get right. Early versions were happily tagging celebrity gossip and exam results as "macro" risk, so there's now a deliberately strict relevance gate in front of the feed to keep that from happening.</p>
<p><strong>3. Storage.</strong>
Supabase holds the event log, and the frontend reads straight from it. Nothing fancy, just a reliable source of truth that both the ingestion pipeline and the UI agree on.</p>
<p><strong>4. Market automation.</strong>
Three independent GitHub Actions workflows run on a rolling ~2-hour schedule, each offset by 30 minutes so they don't race each other:</p>
<ul>
<li>one ingests news,</li>
<li>one scans for high-severity events that don't have a market yet and opens one on Arc,</li>
<li>one checks markets that have passed their 48-hour window, asks Groq to judge which side aged better, and calls <code>declareWinner()</code>.</li>
</ul>
<p>There is no manual approval step anywhere in that chain. If the pipeline decides a market should open, it opens. If it decides a side won, it pays out.</p>
<h2>The contract</h2>
<p><code>AgentArena.sol</code> is kept deliberately small: no governance token, no oracle network, no multisig. The goal was to prove the full settlement loop works end to end onchain before adding any more moving parts on top of it.</p>
<pre><code class="language-solidity">createMarket(marketId)          // owner opens a market
stake(marketId, side) payable   // anyone backs HAWK or DOVE with USDC
declareWinner(marketId, side)   // automated resolver declares the outcome
claim(marketId)                 // winners withdraw their share
</code></pre>
<p>Winners get their original stake back plus a proportional cut of the losing pool. Because <strong>USDC is Arc's native gas token</strong>, staking is just a plain payable call. No <code>approve()</code> step, no wrapped tokens, no separate gas asset to keep topped up. That's a bigger deal than it sounds: it removes an entire category of friction (and failed transactions) that most onchain prediction markets have to design around.</p>
<h3>The honest tradeoff</h3>
<p>Market resolution currently works by having Groq re-read the original story 48 hours later and judge which side's prediction aged better. That's a meaningfully better signal than a naive severity comparison, but it is still an <strong>LLM judgment call, not a dispute-based resolution mechanism</strong> like UMA's optimistic oracle. It's the single biggest piece of centralization left in the system, and it's called out explicitly rather than glossed over. Decentralizing resolution is the next real milestone on the roadmap below.</p>
<h2>Repository layout</h2>
<pre><code>src/                              Frontend: Live Feed, Agent Arena, wallet connection
scripts/
  ingest-news.js                  Pulls NewsAPI articles, classifies with Groq, inserts to Supabase
  create-markets.js               Scans for high-severity events, opens markets on Arc
  resolve-markets.js              Checks 48h+ markets, asks Groq for a verdict, calls declareWinner()
.github/workflows/
  auto-ingest-news.yml            Runs ingest-news.js every ~2 hours
  auto-create-markets.yml         Runs create-markets.js every ~2 hours (30 min after ingest)
  auto-resolve-markets.yml        Runs resolve-markets.js every ~2 hours (30 min after create)
</code></pre>
<h2>Running it locally</h2>
<pre><code class="language-bash">git clone https://github.com/blocknine0/geomacro.git
cd geomacro
bun install
bun run dev
</code></pre>
<p>You'll need three things of your own before it'll do anything useful: a <code>NEWSAPI_KEY</code>, a <code>GROQ_API_KEY</code>, and a Supabase project. Copy <code>.env.example</code> to <code>.env</code> and fill those in. The app won't ingest or classify anything without them.</p>
<h2>Roadmap</h2>
<p><strong>Shipped:</strong></p>
<ul>
<li>[x] Live feed pipeline with relevance-gated classification across 4 categories</li>
<li>[x] Smart contract deployed and verified on Arc Testnet</li>
<li>[x] Full create, stake, resolve, and claim cycle tested onchain</li>
<li>[x] Automated market creation from live events via GitHub Actions</li>
<li>[x] Automated market resolution via Groq judgment after the 48-hour window</li>
<li>[x] Dynamic Arena, no hardcoded markets, pure onchain discovery</li>
<li>[x] AI Duel feature showing market-specific Hawk vs. Dove arguments before staking</li>
</ul>
<p><strong>Next up:</strong></p>
<ul>
<li>[ ] Decentralized, dispute-based resolution instead of LLM-attested settlement</li>
<li>[ ] Mainnet deployment</li>
<li>[ ] A public, running track record of how often Hawk vs. Dove actually calls it right</li>
<li>[ ] Full mobile wallet support via WalletConnect for external browsers</li>
</ul>
<h2>Why build this on Arc</h2>
<p>Risk markets live or die on settlement cost and speed. If staking or claiming is slow or expensive, the market stops reflecting reality in real time, which defeats the entire point. Arc's native USDC gas means every stake, claim, and market creation is a single cheap, stablecoin-denominated transaction. No bridging, no wrapped assets, no separate gas token to babysit. The chain gets out of the way of the prediction instead of adding friction on top of it, which for a project whose whole pitch is speed, isn't a minor implementation detail. It's the reason Arc was chosen at all.</p>
<hr>
<p>Built by <a href="https://github.com/blocknine0">@blocknine0</a>. Found a bug, or think a market resolved wrong? <a href="https://github.com/blocknine0/geomacro/issues">Open an issue</a>, that feedback loop is part of the roadmap too.</p></body></html><!--EndFragment-->
</body>
</html># Geomacro

### Onchain geopolitical risk intelligence, settled in USDC, on Arc

Geomacro is an experiment in removing the human bottleneck from prediction markets. Instead of waiting for someone to notice a headline and manually list a market, Geomacro reads the news itself, decides what's worth betting on, and opens a market before most people have finished their coffee.

Two AI agents then take opposite sides of every story. **Agent Hawk** argues the situation escalates. **Agent Dove** argues it cools off. Anyone can stake real USDC on whichever side they believe, and 48 hours later the market resolves and pays out. No custodian, no committee, no manual intervention anywhere in the loop.

| | |
|---|---|
| 🌐 **Live app** | [[www.geomacro.live](https://www.geomacro.live/)](https://www.geomacro.live) |
| 📜 **Contract** | [`[0xC026fDFC40Dcd8F07b6ecFA21b2BF8400Db0FADe](https://testnet.arcscan.app/address/0xC026fDFC40Dcd8F07b6ecFA21b2BF8400Db0FADe)`](https://testnet.arcscan.app/address/0xC026fDFC40Dcd8F07b6ecFA21b2BF8400Db0FADe), Arc Testnet, verified |
| 💬 **Issues** | [[Report a bug or ask a question](https://github.com/blocknine0/geomacro/issues)](https://github.com/blocknine0/geomacro/issues) |

---

## The idea in one paragraph

By the time a human-curated prediction market platform gets around to listing something, the news has usually been public for hours, and a lot of the uncertainty that made it interesting has already resolved itself. Geomacro was built to close that gap. It treats news ingestion, risk scoring, market creation, and market resolution as one continuous automated pipeline, so the market exists at the moment the story does, not whenever a human gets around to it.

That's also the honest thesis behind the project: **speed of market formation is itself a form of edge**, and it's the one thing a fully automated system can offer that a human-moderated one structurally can't.

## What actually happens under the hood

```
NewsAPI  →  Groq (llama-3.3-70b)  →  Supabase  →  Live Feed
                                          │
                                          ▼
                       GitHub Actions, every ~2 hours
                         (ingest → create → resolve)
                                          │
                                          ▼
                        AgentArena.sol on Arc Testnet
                    createMarket → stake → declareWinner → claim
```

Four things happen in sequence, on a schedule, with nobody in the loop:

**1. Ingestion.**
NewsAPI is polled for fresh articles across four categories: geopolitics, macro, rare-earth/commodities, and crypto. This isn't a keyword filter bolted on afterward; off-topic stories are rejected before they ever reach the feed.

**2. Classification.**
Every surviving article gets scored by Groq (`llama-3.1-8b-instant`) for severity, confidence, and relevance. This step took several iterations to get right. Early versions were happily tagging celebrity gossip and exam results as "macro" risk, so there's now a deliberately strict relevance gate in front of the feed to keep that from happening.

**3. Storage.**
Supabase holds the event log, and the frontend reads straight from it. Nothing fancy, just a reliable source of truth that both the ingestion pipeline and the UI agree on.

**4. Market automation.**
Three independent GitHub Actions workflows run on a rolling ~2-hour schedule, each offset by 30 minutes so they don't race each other:
- one ingests news,
- one scans for high-severity events that don't have a market yet and opens one on Arc,
- one checks markets that have passed their 48-hour window, asks Groq to judge which side aged better, and calls `declareWinner()`.

There is no manual approval step anywhere in that chain. If the pipeline decides a market should open, it opens. If it decides a side won, it pays out.

## The contract

`AgentArena.sol` is kept deliberately small: no governance token, no oracle network, no multisig. The goal was to prove the full settlement loop works end to end onchain before adding any more moving parts on top of it.

```solidity
createMarket(marketId)          // owner opens a market
stake(marketId, side) payable   // anyone backs HAWK or DOVE with USDC
declareWinner(marketId, side)   // automated resolver declares the outcome
claim(marketId)                 // winners withdraw their share
```

Winners get their original stake back plus a proportional cut of the losing pool. Because **USDC is Arc's native gas token**, staking is just a plain payable call. No `approve()` step, no wrapped tokens, no separate gas asset to keep topped up. That's a bigger deal than it sounds: it removes an entire category of friction (and failed transactions) that most onchain prediction markets have to design around.

### The honest tradeoff

Market resolution currently works by having Groq re-read the original story 48 hours later and judge which side's prediction aged better. That's a meaningfully better signal than a naive severity comparison, but it is still an **LLM judgment call, not a dispute-based resolution mechanism** like UMA's optimistic oracle. It's the single biggest piece of centralization left in the system, and it's called out explicitly rather than glossed over. Decentralizing resolution is the next real milestone on the roadmap below.

## Repository layout

```
src/                              Frontend: Live Feed, Agent Arena, wallet connection
scripts/
  ingest-news.js                  Pulls NewsAPI articles, classifies with Groq, inserts to Supabase
  create-markets.js               Scans for high-severity events, opens markets on Arc
  resolve-markets.js              Checks 48h+ markets, asks Groq for a verdict, calls declareWinner()
.github/workflows/
  auto-ingest-news.yml            Runs ingest-news.js every ~2 hours
  auto-create-markets.yml         Runs create-markets.js every ~2 hours (30 min after ingest)
  auto-resolve-markets.yml        Runs resolve-markets.js every ~2 hours (30 min after create)
```

## Running it locally

```bash
git clone https://github.com/blocknine0/geomacro.git
cd geomacro
bun install
bun run dev
```

You'll need three things of your own before it'll do anything useful: a `NEWSAPI_KEY`, a `GROQ_API_KEY`, and a Supabase project. Copy `.env.example` to `.env` and fill those in. The app won't ingest or classify anything without them.

## Roadmap

**Shipped:**
- [x] Live feed pipeline with relevance-gated classification across 4 categories
- [x] Smart contract deployed and verified on Arc Testnet
- [x] Full create, stake, resolve, and claim cycle tested onchain
- [x] Automated market creation from live events via GitHub Actions
- [x] Automated market resolution via Groq judgment after the 48-hour window
- [x] Dynamic Arena, no hardcoded markets, pure onchain discovery
- [x] AI Duel feature showing market-specific Hawk vs. Dove arguments before staking

**Next up:**
- [ ] Decentralized, dispute-based resolution instead of LLM-attested settlement
- [ ] Mainnet deployment
- [ ] A public, running track record of how often Hawk vs. Dove actually calls it right
- [ ] Full mobile wallet support via WalletConnect for external browsers

## Why build this on Arc

Risk markets live or die on settlement cost and speed. If staking or claiming is slow or expensive, the market stops reflecting reality in real time, which defeats the entire point. Arc's native USDC gas means every stake, claim, and market creation is a single cheap, stablecoin-denominated transaction. No bridging, no wrapped assets, no separate gas token to babysit. The chain gets out of the way of the prediction instead of adding friction on top of it, which for a project whose whole pitch is speed, isn't a minor implementation detail. It's the reason Arc was chosen at all.

---

Built by [[@blocknine0](https://github.com/blocknine0)](https://github.com/blocknine0). Found a bug, or think a market resolved wrong? [[Open an issue](https://github.com/blocknine0/geomacro/issues)](https://github.com/blocknine0/geomacro/issues), that feedback loop is part of the roadmap too.