# 15-Minute 1¢ Study

*Updated Wed Dec 2, 1:34 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5286 finished bets | 1% | $211.15 | +37% | +3.99¢ | $92.30 / $118.85 |

*Expect about **81 buys a day** (~$12.19/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5006 | $99.60 | +19% |
| Volatility model ≥ 2%, hold to the close | 9839 | $7.50 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5286 | -$47.60 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72323 | 72286 | 267 (0%) | 1.07% | -$5,002.50 (-57%) | Hold to the close: -$5,002.50 (-57%) |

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
| Volatility model | 42714 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42714 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42714 | 8.0% | 0.4% (172) | -808% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42714 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9839 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5286 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3069 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8189 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5006 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3273 | 30 | +33% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17508 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12213 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8105 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42926 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17199 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12161 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72286 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$5,002.50 | -57% | — |
| Sell at 2¢ | 2972 | 4% | -$7,645.78 | -87% | 47 sec |
| Sell at 3¢ | 2004 | 3% | -$7,636.94 | -87% | 49 sec |
| Sell at 5¢ | 1353 | 2% | -$7,511.05 | -86% | 63 sec |
| Sell at 10¢ | 829 | 1% | -$7,220.51 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,658.93 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,026.00 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3807 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23429 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17934 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27103 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4807 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4790 | 16 | 4% | 2% | -57% | -89% | -88% |
| SOL | 4784 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4776 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4776 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4769 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4746 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4741 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4737 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2531 | 9 | 5% | 2% | -56% | -83% | -84% |
| WTI | 2519 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2477 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2243 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2202 | 7 | 2% | 1% | -70% | -91% | -91% |
| GBPUSD | 2140 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2124 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2103 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2078 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2034 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1684 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1571 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1193 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 579 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 544 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 536 | 4 | 4% | 2% | -30% | -59% | -58% |
| 5YRRATE | 529 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 112 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36729 | 139 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 35557 | 128 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6205 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6817 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10651 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13541 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5697 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17570 | 54 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20009 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,154 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/2 1:29:55 AM | DOGE | UP | 4 sec | -0.025% | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:55 AM | USDJPY | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:55 AM | PLATINUM | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:55 AM | ETH | DOWN | 4 sec | +0.024% | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:29:39 AM | 30YRRATE | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:39 AM | NEAR | UP | 21 sec | -0.326% | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:29:20 AM | ZEC | DOWN | 39 sec | +0.147% | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:29:20 AM | 2YRRATE | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:20 AM | PALLADIUM | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:04 AM | NATGAS | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:04 AM | XRP | UP | 55 sec | -0.105% | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:29:04 AM | BRENT | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:28:48 AM | 10YRRATE | UP | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:28:48 AM | COPPER | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:28:48 AM | WTI | UP | 71 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:28:32 AM | 5YRRATE | UP | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:28:32 AM | USDCAD | UP | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:28:32 AM | GBPUSD | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:28:32 AM | GOLD | DOWN | 88 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:27:39 AM | HYPE | UP | 2.3 min | -0.372% | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:27:25 AM | SOL | UP | 2.6 min | -0.208% | 13¢ | ❌ Lost | -$0.15 |
| 12/2 1:27:25 AM | BNB | UP | 2.6 min | -0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:27:25 AM | BTC | UP | 2.6 min | -0.236% | 3¢ | ❌ Lost | -$0.15 |
| 12/2 1:27:25 AM | SILVER | DOWN | 2.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/2 1:26:50 AM | USDMXN | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:25:43 AM | EURUSD | DOWN | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:25:11 AM | AUDUSD | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:14:46 AM | HYPE | DOWN | 13 sec | -0.061% | 0¢ | ❌ Lost | -$0.15 |
| 12/2 1:14:46 AM | GOLD | DOWN | 13 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/2 1:14:14 AM | SILVER | DOWN | 46 sec | — | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
