# 15-Minute 1¢ Study

*Updated Wed Dec 30, 3:49 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6820 finished bets | 1% | $145.35 | +20% | +2.13¢ | $109.30 / $36.05 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6436 | $63.85 | +9% |
| Momentum model ≥ 2%, hold to the close | 10579 | -$115.40 | -10% |
| Volatility model ≥ 2%, hold to the close | 12849 | -$121.90 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97147 | 97056 | 367 (0%) | 1.07% | -$6,545.05 (-56%) | Hold to the close: -$6,545.05 (-56%) |

*In play or awaiting result: 6. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 56612 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56612 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56612 | 7.9% | 0.4% (230) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56612 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12849 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6820 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3951 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10579 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6436 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4181 | 35 | +22% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23391 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16345 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10782 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56871 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22925 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17260 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97056 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,545.05 | -56% | — |
| Sell at 2¢ | 4206 | 4% | -$10,141.49 | -87% | 47 sec |
| Sell at 3¢ | 2823 | 3% | -$10,120.08 | -87% | 49 sec |
| Sell at 5¢ | 1870 | 2% | -$9,949.55 | -85% | 63 sec |
| Sell at 10¢ | 1104 | 1% | -$9,550.81 | -82% | 66 sec |
| Sell at 25¢ | 599 | 1% | -$8,804.36 | -75% | 81 sec |
| Sell at 50¢ | 380 | 0% | -$7,928.05 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5756 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 31932 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23394 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35958 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6350 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6344 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6339 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6330 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6327 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6323 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6291 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6287 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6280 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3332 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3269 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3207 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2937 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2870 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2843 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2787 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2766 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2765 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2678 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2401 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2259 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1949 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 839 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 804 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 801 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 718 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 598 | 2 | 2% | 1% | -69% | -81% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49104 | 202 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47952 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7584 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8578 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13809 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18648 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8190 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23466 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,600 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 3:44:49 PM | BNB | DOWN | 11 sec | -0.002% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:49 PM | NEAR | DOWN | 11 sec | -0.047% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:33 PM | XRP | DOWN | 27 sec | +0.093% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:33 PM | ZEC | UP | 27 sec | -0.167% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:17 PM | SOL | DOWN | 43 sec | +0.161% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:00 PM | DOGE | DOWN | 59 sec | +0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:42:54 PM | HYPE | UP | 2.1 min | -0.371% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 3:41:19 PM | BTC | DOWN | 3.7 min | +0.467% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:29:45 PM | NEAR | UP | 14 sec | -0.358% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:29:13 PM | HYPE | UP | 47 sec | -0.171% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:28:55 PM | BTC | UP | 65 sec | -0.259% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:28:55 PM | DOGE | UP | 65 sec | -0.418% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:28:55 PM | ETH | UP | 65 sec | -0.239% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:28:55 PM | SOL | UP | 65 sec | -0.194% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:28:55 PM | ZEC | UP | 65 sec | -0.391% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:28:08 PM | BNB | UP | 1.9 min | -0.220% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:26:13 PM | XRP | UP | 3.8 min | -0.436% | 4¢ | ❌ Lost | -$0.15 |
| 12/30 3:14:31 PM | GBPUSD | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:14:15 PM | EURUSD | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:12:18 PM | ZEC | DOWN | 2.7 min | +1.631% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:10:38 PM | NEAR | DOWN | 4.3 min | +1.084% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:10:22 PM | HYPE | DOWN | 4.6 min | +0.460% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:10:06 PM | XRP | DOWN | 4.9 min | +0.362% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:09:50 PM | ETH | DOWN | 5.2 min | +0.369% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:09:17 PM | BNB | DOWN | 5.7 min | +0.353% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:09:17 PM | BTC | DOWN | 5.7 min | +0.482% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:09:17 PM | DOGE | DOWN | 5.7 min | +0.573% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:08:11 PM | SOL | DOWN | 6.8 min | +0.643% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 12:40:34 PM | 10YRRATE | DOWN | 4.4 min | — | — | ❌ Lost | -$0.15 |
| 12/30 12:40:18 PM | GOLD | UP | 4.7 min | — | — | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
