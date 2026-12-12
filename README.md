# Meme Momentum Terminal

A risk-first trading desk for Solana meme coins: live momentum scoring,
paper trading at real prices, strategy backtests, and a scam-safety
shield — prove the strategy before risking real money.

> **Simulation and education tool. Not financial advice.** Meme coins are
> extremely volatile and most new ones go to zero. No real trades are
> executed by this app, and no profits are promised. Never invest money
> you cannot afford to lose.

**Live demo:** https://tufeeq.github.io/meme-momentum-terminal/
**Data by [CoinGecko](https://www.coingecko.com)** — attribution is shown
in the app header, footer, and beside every data display.

## What it does

- **Momentum Leaderboard** — every tracked meme coin scored 0–100 from
  24h/7d change, volume/market-cap heat and RSI(14), with Breakout /
  Heating Up / Watching / Cooling / Overheated signals. Scores are
  computed by this app from CoinGecko data and labeled as such.
- **Paper Portfolio** — $10,000 simulated cash, seeded with a model
  allocation (PEPE 20%, DOGE 15%, SHIB 10%, BONK 7.5%, WIF 7.5%,
  FLOKI 5%, PENGU 5%, cash reserve). Buy/sell at live prices with a
  0.1% simulated fee, full trade log with entry reasons, P/L and
  holdings views. State persists in `localStorage`.
- **Meme Bot (paper)** — rule-based simulated trader: buys
  coins scoring ≥70 (scouts ≥80) with RSI ≤70, take-profit ladder
  (sell ⅓ at +50%, ⅓ at +100% — banking ≈117% of the initial stake —
  then a 25% trailing stop on the rest),
  hard stops (−10% core / −30% scout), 48h time stop on scouts. Every
  trade is logged with its reason.
- **Backtester** — DCA, RSI-momentum and moving-average-crossover
  (9/21) strategies on 90 days of CoinGecko history vs buy-and-hold,
  with return, win rate, max drawdown and equity curves. Fees included;
  past performance does not predict future results.
- **Scam Shield** — per-coin safety checklist (liquidity depth, LP
  lock/burn, mint & freeze authority, holder concentration, honeypot
  flags, verification, exchange listing, real community) rolled into a
  Safety Score. The bot refuses scout coins scoring under 50%.
- **Risk guardrails** — max 1.5% portfolio loss per core trade, 0.5%
  per scout, position-size calculator, 5% daily-loss halt, −20%
  drawdown pause, max 5 open positions.
- **Solana wallet & USDC tracker** — read-only verification of a public
  Solana address (SOL + USDC balances via public RPC), plus an earnings
  log with a 50/30/20 allocation split (investing fund / savings / fun).
  The app never asks for seed phrases or private keys.
- **30-Day Paper Challenge** — beat holding DOGE, keep drawdown under
  25%, log 15+ trades, bank the ladder's stake-recovery legs twice.

## How CoinGecko API is used

CoinGecko API is the data core of the product:

- **Market data** — `GET /coins/markets` (price, 24h/7d change, market
  cap, volume, 7d sparkline) for the tracked meme universe
  (DOGE, SHIB, PEPE, BONK, WIF, FLOKI, PENGU, POPCAT, BOME, MEW) plus
  BTC/ETH/SOL benchmarks, refreshed every 60 seconds.
- **Historical data** — `GET /coins/{id}/market_chart` (90 days) powers
  the price charts and all three backtest engines.
- **Derived analytics** — RSI(14), momentum scores, signals, equity
  curves and position sizing are computed in-app from the CoinGecko
  series above. These are **not** CoinGecko fields and are labeled
  "computed by Meme Momentum Terminal" in the UI.
- **Resilience** — if the public API rate-limits, the app falls back to
  a clearly labeled stale snapshot so the demo never breaks.

All displayed market data is attributed to CoinGecko in the header,
footer, leaderboard, coin detail and chart captions.

## How Solana is used

- The core universe is Solana meme markets: BONK, WIF, POPCAT, BOME and
  MEW are Solana-native tokens tracked alongside the majors.
- A **Solana wallet card** verifies a public address read-only through
  Solana JSON-RPC (`getBalance`, `getTokenAccountsByOwner` for the
  official Circle USDC mint
  `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`) and links to Solscan.
- The **USDC earnings tracker** is denominated in USDC on Solana —
  bounty and freelance payouts land in the wallet, get verified
  on-chain, and are allocated into the paper portfolio for practice.
- The **Scam Shield** includes Solana-specific checks (mint/freeze
  authority status, LP lock, holder concentration) that gate the bot.

## Setup

No build step, no dependencies. The whole app is one `index.html`.

**Option A — just open it:**

```bash
open index.html        # macOS
# or double-click index.html in your file manager
```

**Option B — serve it (recommended for the live demo):**

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

**Optional CoinGecko API key** (higher rate limits): copy
`.env.example` to `.env` for reference, then set the key in the marked
`COINGECKO_API_KEY` constant at the top of the script in `index.html`
**locally only**. The app works without a key on public endpoints.
Never commit a real key — see `.env.example`.

**Try it:** open the app → watch the leaderboard → click PEPE → run
**Run Meme Bot (paper)** → run a backtest → check the Scam Shield.

## Screenshots

Captured Dec 12, 2026 with live CoinGecko data (LIVE badge in frame):

**Momentum Leaderboard** — scores, signals, and CoinGecko attribution:

![Momentum Leaderboard](screenshots/01-leaderboard.png)

**Coin detail** — PEPE 90-day chart, stats, paper-trade panel, and
position-size calculator:

![Coin detail](screenshots/02-coin-detail.png)

**Meme Bot** — bot run with guardrail status and portfolio KPIs (the
bot correctly waited: no coin met entry rules within guardrails):

![Meme Bot](screenshots/03-meme-bot.png)

**Scam Shield** — POPCAT safety checklist at 63% (passes the bot's
50% gate), with the enforced risk guardrails:

![Scam Shield](screenshots/04-scam-shield.png)

_Screenshots captured Dec 12, 2026. The live demo reflects the Dec 12 strategy-tournament retune (entry thresholds ≥70/≥80, −10% core stop, ⅓/⅓ ladder) described above._

## Project structure

```
.
├── index.html          # the entire app (inline CSS/JS, no build step)
├── README.md           # this file
├── SUBMISSION.md       # hackathon form answers + demo script + checklist
├── .env.example        # optional API-key placeholder (no real keys)
├── LICENSE             # MIT
└── screenshots/        # screenshot capture guide
```

## Strategy Tournament (Dec 12, 2026)

The bot's parameters were chosen by a 24-variant backtest tournament on
365 days of CoinGecko history (13 coins, fees + slippage), with
walk-forward validation: variants were ranked on the first half of the
year and the top 5 re-tested on the unseen second half. The test year
was a severe bear market (BTC −47%, DOGE −65%), so results rank loss
avoidance: 23/24 variants beat BTC buy-and-hold and all 24 beat DOGE.

- **Strict Tight (default):** entry score ≥70 (scouts ≥80), RSI ≤70,
  core stop −10%, ladder ⅓ at +50% / ⅓ at +100%, scout stop −30%,
  20% cash, weekly rebalance. Out-of-sample +0.5% vs −14.6% for the
  previous baseline; max drawdown 36% vs 49%.
- **Conservative (defensive):** score ≥70, RSI ≤60, core stop −10%,
  25/25 ladder, 0% scouts, 20% cash. Best worst-half return
  out-of-sample (+2.3%) but trades rarely.

All 24 variants now paper-trade in a live daily league; the 30-day
live results — not the backtest — decide any real-money step.
Simulation only; past performance does not predict future results.

## The Playbook behind this terminal

**[The Meme Momentum Playbook](https://tagmomentum.gumroad.com/l/meme-momentum-playbook)**
by TAG — the 25-page guide this terminal implements: the Momentum Score
formula, four entry signals, the take-profit ladder with honest math,
position sizing, the Scam Shield checklist, and a 30-day paper-trading
challenge.

## Built during Long Tail (Dec 1–15, 2026)

New project built Dec 12–15, 2026 for the CoinGecko × Superteam
**Long Tail** hackathon, Trading & Financial Markets track. Built with
AI coding assistance, per the hackathon's AI-tooling approach.

## Disclaimer

Simulation and education only. Not financial advice. Meme coins are
extremely volatile and most new ones go to zero. Backtests use
historical data with simplified fees and no slippage modeling beyond
the stated 0.1% fee; past performance does not predict future results.
Never share your seed phrase or private keys with any app, website,
or person.
