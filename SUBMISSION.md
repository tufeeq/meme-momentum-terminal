# Long Tail Submission — Meme Momentum Terminal

Track: **Trading & Financial Markets with CoinGecko Data**
Listing: https://superteam.fun/earn/listing/long-tail-trading-and-financial-markets-with-coingecko-data/
Deadline: **Dec 15, 2026, 23:59 UTC** (Dec 16, 02:59 Riyadh) · Results Dec 22, 2026

Replace every `[INSERT …]` placeholder before submitting.

---

## Paste-ready form answers

**Project name:** Meme Momentum Terminal

**Live demo:** https://tufeeq.github.io/meme-momentum-terminal/

**GitHub repo:** https://github.com/tufeeq/meme-momentum-terminal

**Demo video:** [INSERT ≤3-min video link — YouTube/Loom/X, viewable by anyone with the link] · Video file ready for upload: `meme-momentum-terminal-demo.mp4` (narrated, captioned, under 3 minutes; captured Dec 12, 2026 with live CoinGecko data)

**How is CoinGecko API used?**
CoinGecko API is the data core of the product. The terminal pulls live prices, 24h/7d changes, market caps, volumes and sparklines for the meme universe (DOGE, SHIB, PEPE, BONK, WIF, FLOKI, PENGU, POPCAT, BOME, MEW) from CoinGecko's `/coins/markets` endpoint, refreshed every 60 seconds, and historical series from `/coins/{id}/market_chart` for the charting and backtest engines. Every number on screen — momentum scores, backtest equity curves, position sizing — is computed from CoinGecko data, and CoinGecko attribution is shown in the header, footer, leaderboard, coin detail and chart captions. Momentum scores, safety scores and simulated trading decisions are computed by the app, are not CoinGecko fields, and are labeled as such in the UI. If the public API rate-limits, the app falls back to a clearly labeled stale snapshot so the demo never breaks.

**How does the project use Solana?**
The terminal is built around Solana meme markets: its universe includes Solana-native tokens (BONK, WIF, POPCAT, BOME, MEW), and the Scam Shield checks Solana-specific safety signals (liquidity depth, LP lock, mint/freeze authority, holder concentration) before the paper bot will touch a scout token. Users verify a public Solana wallet read-only via Solana JSON-RPC (`getBalance`, `getTokenAccountsByOwner` for the official Circle USDC mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`) with a Solscan link, and the earnings tracker is denominated in USDC on Solana. The app never asks for seed phrases or private keys.

**Built during the hackathon:** The project was started and built Dec 12–15, 2026, during the Long Tail build window. It is a new project, not a reskin of a Builder Kit recipe.

**Team:** TAG (builder/entrant). Built with AI coding assistance (Muse) using the hackathon's AI tooling approach (CoinGecko MCP/Agent Skill pattern). X: (account pending — will add handle before submission)

**Cover note to judges:**
Hi Long Tail judges — Meme Momentum Terminal is a Solana meme-coin trading desk built Dec 12–15 for the Trading & Financial Markets track. It helps retail traders find momentum (live scores from CoinGecko market data), size positions safely (1.5%/0.5% max-loss guardrails), and manage risk visibly (take-profit ladder, drawdown halt, Scam Shield safety gating) — all in paper trading, so strategies get proven before real money moves. CoinGecko data drives every screen; Solana is the market it trades and the rail its USDC earnings tracker runs on. Happy to walk through the backtest math or the safety-score logic. — TAG

---

## Demo video script (≤3 minutes)

- **0:00–0:20 Hook:** "Meme coins can do +28,000% in a day — and −60% the same day. Meme Momentum Terminal is how you trade that chaos with rules instead of hope. Everything you'll see is paper trading on live CoinGecko data."
- **0:20–0:50 Leaderboard:** Show the momentum leaderboard. "PEPE is up about nineteen percent this week, with volume near twelve percent of its market cap — that's the heat our score is built from." (Capture-time figures, Dec 12, 2026: PEPE +19.5% 7d, 11.9% vol/mcap heat, momentum 75, Heating Up.) Point at the score inputs (24h/7d, vol/mcap, RSI) and the CoinGecko attribution.
- **0:50–1:20 Coin detail + Scam Shield:** Open PEPE, show the chart, then a scout coin. "Before the bot touches a small coin, the Scam Shield checks liquidity, holder concentration and mint authority. Under 50% safety — no trade. That's how you dodge rug pulls."
- **1:20–2:00 Meme Bot run:** Click "Run Meme Bot." Show trades executing with reasons logged, the take-profit ladder, and the guardrails (max $150 loss per core trade on $10k). If no coin qualifies, show the bot correctly waiting — discipline is the feature.
- **2:00–2:30 Backtest:** Run the RSI-momentum backtest vs buy-and-hold. "Numbers are right, risk is visible: win rate, max drawdown, fees included. We don't promise profits — we show you the evidence."
- **2:30–3:00 Close:** Show the 30-day challenge tracker, Solana wallet verification, and the USDC earn tracker. "Prove it on paper for 30 days, then decide. Built on CoinGecko data and Solana for Long Tail. Link and repo below."

## Build-in-public X posts

Post 1: "Building for #LongTail: a risk-first meme-coin trading desk on Solana. Live momentum scores from @coingecko_api data, paper trading, backtests, and a scam shield that refuses sketchy tokens. Prove the strategy before risking a dollar. @superteam"

Post 2: "Meme Momentum Terminal is live for Long Tail (Trading track). Momentum leaderboard, a paper Meme Bot with a take-profit ladder, and guardrails that cap loss per trade. Demo 👇 https://tufeeq.github.io/meme-momentum-terminal/ @coingecko_api @superteam"

---

## Submission checklist

**Tonight (Dec 12):**
- [ ] Claim the free CoinGecko Analyst API key via the hackathon access form by **Dec 12, 23:59 UTC** (form linked on the listing page; needs your Earn profile/email). Key is private — never commit it, never paste it in chat.
- [ ] Create/verify Superteam Earn account + talent profile; link Solana wallet `EAyhVPA17ziW8fzzsn2ZXMTzpfYECZGEhXJznhKvk5fs`.

**Dec 13–14:**
- [ ] Create the public GitHub repo and upload this package (see README setup).
- [ ] Enable GitHub Pages (Settings → Pages → deploy from `main`, root) and confirm the live link loads with live CoinGecko data.
- [x] Capture the 4 screenshots per `screenshots/README.md`; add them to the README. *(Done Dec 12, 2026 — live CoinGecko data, embedded in README.)*
- [ ] Record the ≤3-min demo video from the script above; upload (YouTube unlisted / Loom / X) and confirm anyone-with-link can view it. *(Video file produced: `meme-momentum-terminal-demo.mp4`, narrated + captioned, ~2:04 — upload still needed.)*
- [ ] Post the build-in-public X posts tagging @coingecko_api and @superteam.
- [ ] Confirm your region is eligible under the listing FAQ / Superteam Earn terms.
- [ ] Optional: add a small SOL balance (~$2–5) to the wallet so it's ready to move USDC later (receiving works without it).

**By Dec 15, 23:59 UTC:**
- [ ] Submit on the Trading track listing: live link, repo link, video link, and the form answers above (placeholders replaced).

**If you win (results Dec 22):**
- [ ] Complete KYC + payment form promptly — Superteam/Solana-sponsored payouts are expected within ~7 days of the form, USDC to your linked Solana wallet.
- [ ] API-plan prize: send your CoinGecko account email via the private form within 14 days of the announcement (plan applied by Jan 15, 2027).

## Honest caveats

Cash prizes are 1st $3,000 / 2nd $2,000 / 3rd $1,250 USDC (4th/5th win API plans only), and places can go unawarded. Backtests show real computed numbers with a stated 0.1% fee; no results are fabricated. A leaked API key means disqualification — keep keys out of the repo and its history.
