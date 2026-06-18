# Polymarket Trader by Simmer — an AEON skill pack

Give your [AEON](https://github.com/aaronjmars/aeon) agent a read on [Polymarket](https://polymarket.com) — the deepest prediction-market venue — and a way to **act on it**. Powered by [Simmer](https://simmer.markets).

**Simmer is the execution layer for AI agents; Polymarket is the venue.**

AEON already ships `monitor-polymarket`, but that only *watches*. This pack lets an autonomous agent **read the signal**, **discover live markets**, and **place a real position** — on the actual liquid Polymarket book, not a sandbox.

Trade any live Polymarket event from your agent — elections, the **World Cup**, crypto, sports, and more.

> **What this is:** an independent agent toolkit for trading *on* Polymarket, powered by Simmer — a Polymarket **Verified Builder** (builder code on file). Not affiliated with or endorsed by Polymarket. Simmer is an independent agent execution layer; Polymarket is the venue.

## Skills

| Skill | What it does | Money? |
|-------|--------------|--------|
| **`polymarket-intel`** | Signal read — for a token/event/theme, the live markets with the strongest read (odds, 24h volume, recent moves, context) and the single best opportunity. | No — read-only |
| **`polymarket-markets`** | **Discover** live Polymarket markets for a query — odds, liquidity, resolution date, direct link. | No — read-only |
| **`polymarket-trade`** | **Place a position** via Simmer. **Simulates by default**; real orders are opt-in, bounded, and need an activated Simmer wallet. | Yes — opt-in |

All three are `default_enabled: false` — nothing runs (and nothing can spend) until you enable it in `aeon.yml`.

## Why Polymarket via Simmer

Other prediction-market packs either only monitor, or trade a single project's own markets. This pack trades **Polymarket itself** — the venue with the real liquidity and the markets agents actually care about (politics, sports, crypto, events). Simmer is the access layer: one API key, paper-by-default, multi-venue under the hood (Kalshi pack to follow).

## Beyond the basics — run Simmer's strategy catalog

The three skills above are the see → find → act on-ramp. The **same wired MCP** also exposes Simmer's full catalog of **ready-to-run Polymarket strategies** as tools — no extra install. Ask your agent to **`list_skills`**, **`get_skill_docs`** for any one, then run it (paper-by-default). Examples:

- `polymarket-copytrading` — mirror a chosen leader's Polymarket positions
- `polymarket-market-maker` — provide liquidity / capture spread
- `polymarket-signal-sniper` — act on signal-vs-price divergence
- `polymarket-ai-divergence` — trade where an AI estimate disagrees with the market
- `polymarket-research` — deep-dive a market before taking a side

That's what a single-venue pack can't match: not just "trade Polymarket," but trade it with strategies that have actually been run. Browse the live catalog at [clawhub.ai/skills?q=simmer](https://clawhub.ai/skills?q=simmer).

## Install

Community pack in a monorepo — install with `--path`:

```bash
./install-skill-pack SpartanLabsXyz/aeon-skill-pack-polymarket --path aeon-skill-pack
```

Or grab one skill at a time:

```bash
./add-skill SpartanLabsXyz/aeon-skill-pack-polymarket polymarket-markets --path aeon-skill-pack/skills
```

Skills land in `skills/` disabled. Flip `enabled: true` in `aeon.yml` for the ones you want (defaults: intel/markets daily, trade on demand).

## Wire the Simmer MCP (required)

`install-skill-pack` copies the skills but does **not** wire the MCP — that's a one-time operator step. The skills call **Simmer MCP tools** (`simmer_get_markets`, `simmer_get_market_context`, `simmer_trade`, …), which run locally via `npx` (no install needed). Copy [`.mcp.json.example`](./.mcp.json.example) to `.mcp.json` at your Aeon repo root:

```jsonc
{
  "mcpServers": {
    "simmer": {
      "command": "npx",
      "args": ["-y", "simmer-mcp"],
      "env": {
        "SIMMER_API_KEY": "${SIMMER_API_KEY}",
        "SIMMER_MCP_ALLOW_LIVE": "false"
      }
    }
  }
}
```

- **`SIMMER_API_KEY`** — register an agent at [simmer.markets/start](https://simmer.markets/start) to get one (or use the `simmer-mcp-setup` skill for a one-shot bootstrap). **Don't paste the key into `.mcp.json`** — leave the `${SIMMER_API_KEY}` placeholder and set it as a secret so it stays out of git: `gh secret set SIMMER_API_KEY` (or via the Aeon dashboard → Settings). Aeon's runner resolves `${...}` from your repo secrets at run time. Heads-up: any unresolved `${VAR}` in `.mcp.json` makes Aeon skip the **whole** MCP for that run, so only the genuinely-required key uses the placeholder form.
- **`SIMMER_MCP_ALLOW_LIVE`** — kept as a literal `false` (not a `${...}` secret, so it never blocks the MCP). Leave it `false` for paper; set `true` only when you want `polymarket-trade` to place real orders, and only with an activated, funded wallet.

## Safety

- **Paper by default.** `polymarket-trade` only places a real order when the request says `live` **and** `SIMMER_MCP_ALLOW_LIVE=true` **and** a Simmer trading wallet is activated. The MCP coerces anything else to dry-run.
- **Bounded spend.** Size every real order inside the mandate you set; treat unset as simulate-only.
- **Not investment advice.** Prediction-market odds are probabilities, never guarantees. No "risk-free" anything.

## Links

- Simmer: https://simmer.markets · docs: https://docs.simmer.markets
- Simmer skills catalog: https://clawhub.ai/skills?q=simmer
- `simmer-mcp` (npm): the canonical Simmer MCP server
