# 15-Minute 1¢ Study

*Updated Tue Dec 15, 7:38 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5692 finished bets | 1% | $183.45 | +30% | +3.22¢ | $69.95 / $113.50 |

*Expect about **72 buys a day** (~$10.83/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5424 | $84.85 | +15% |
| Volatility model ≥ 2%, hold to the close | 10710 | -$65.15 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5692 | -$75.80 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80131 | 80051 | 286 (0%) | 1.07% | -$5,660.35 (-59%) | Hold to the close: -$5,660.35 (-59%) |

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
| Volatility model | 47100 | 4.5% | 0.4% (182) | -667% | ❌ Worse |
| Momentum model | 47100 | 4.4% | 0.4% (182) | -691% | ❌ Worse |
| Mean-reversion model | 47100 | 7.9% | 0.4% (182) | -815% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47100 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10710 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5692 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3286 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8910 | 65 | -9% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5424 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3531 | 31 | +28% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19363 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13490 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8898 | 73 | -6% | -76% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47312 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18971 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13768 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80051 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,660.35 | -59% | — |
| Sell at 2¢ | 3355 | 4% | -$8,456.05 | -87% | 47 sec |
| Sell at 3¢ | 2240 | 3% | -$8,454.75 | -87% | 49 sec |
| Sell at 5¢ | 1507 | 2% | -$8,320.80 | -86% | 63 sec |
| Sell at 10¢ | 904 | 1% | -$8,032.11 | -83% | 66 sec |
| Sell at 25¢ | 485 | 1% | -$7,429.00 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,772.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4386 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26141 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19724 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29787 | 72 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5289 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5282 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5272 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5266 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5263 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5261 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5228 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5227 | 25 | 5% | 2% | -34% | -86% | -87% |
| NEAR | 5224 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2771 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2758 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2711 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2464 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2412 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2374 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2321 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2306 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2294 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2233 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1908 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1795 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1419 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 649 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 643 | 1 | 2% | 1% | -85% | -96% | -94% |
| 5YRRATE | 623 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 590 | 4 | 3% | 2% | -37% | -62% | -62% |
| USDMXN | 246 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40646 | 152 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39405 | 134 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6526 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7243 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11409 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15158 | 62 | 7% | 3% | -53% | -86% | -86% |
| Over 0.5% | 6961 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20306 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22021 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,299 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/15 7:29:54 PM | AUDUSD | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:29:54 PM | ETH | DOWN | 6 sec | -0.032% | 0¢ | ❌ Lost | $0.00 |
| 12/15 7:29:54 PM | HYPE | UP | 6 sec | -0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/15 7:29:54 PM | DOGE | UP | 6 sec | -0.061% | 0¢ | ❌ Lost | $0.00 |
| 12/15 7:29:35 PM | SOL | DOWN | 25 sec | +0.007% | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:29:35 PM | BTC | UP | 25 sec | -0.065% | 0¢ | ❌ Lost | $0.00 |
| 12/15 7:29:19 PM | NEAR | UP | 41 sec | -0.187% | 0¢ | ❌ Lost | $0.00 |
| 12/15 7:29:19 PM | SILVER | DOWN | 41 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 7:29:03 PM | USDMXN | UP | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:29:03 PM | COPPER | DOWN | 57 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:29:03 PM | GOLD | DOWN | 57 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/15 7:28:46 PM | ZEC | UP | 73 sec | -0.415% | 0¢ | ❌ Lost | $0.00 |
| 12/15 7:28:46 PM | PLATINUM | DOWN | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:27:48 PM | XRP | DOWN | 2.2 min | +0.203% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 7:26:41 PM | BNB | DOWN | 3.3 min | +0.281% | 1¢ | ❌ Lost | -$0.15 |
| 12/15 7:26:09 PM | USDJPY | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:26:09 PM | GBPUSD | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:24:28 PM | USDCAD | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 7:24:28 PM | EURUSD | UP | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/15 3:27:03 AM | SOL | DOWN | 3.0 min | +0.339% | — | ❌ Lost | -$0.15 |
| 12/15 3:27:03 AM | ZEC | DOWN | 3.0 min | +0.585% | — | ❌ Lost | $0.00 |
| 12/15 3:27:03 AM | BNB | DOWN | 3.0 min | +0.272% | — | ❌ Lost | -$0.15 |
| 12/15 3:26:46 AM | USDCAD | DOWN | 3.2 min | — | — | ❌ Lost | -$0.15 |
| 12/15 3:25:58 AM | WTI | UP | 4.0 min | — | — | ❌ Lost | -$0.15 |
| 12/15 3:25:25 AM | ETH | DOWN | 4.6 min | +0.536% | — | ❌ Lost | -$0.15 |
| 12/15 3:25:25 AM | DOGE | DOWN | 4.6 min | +0.499% | — | ❌ Lost | $0.00 |
| 12/15 3:25:25 AM | XRP | DOWN | 4.6 min | +0.350% | — | ❌ Lost | -$0.15 |
| 12/15 3:25:25 AM | BTC | DOWN | 4.6 min | +0.626% | — | ❌ Lost | -$0.15 |
| 12/15 3:24:20 AM | BRENT | UP | 5.7 min | — | — | ❌ Lost | -$0.15 |
| 12/15 3:14:58 AM | DOGE | UP | 1 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
