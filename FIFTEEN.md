# 15-Minute 1¢ Study

*Updated Thu Dec 31, 8:39 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6867 finished bets | 1% | $140.10 | +19% | +2.04¢ | $120.45 / $19.65 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6483 | $72.60 | +11% |
| Momentum model ≥ 2%, hold to the close | 10662 | -$111.15 | -9% |
| Volatility model ≥ 2%, hold to the close | 12959 | -$122.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98094 | 98000 | 378 (0%) | 1.07% | -$6,510.60 (-55%) | Hold to the close: -$6,510.60 (-55%) |

*In play or awaiting result: 9. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 57049 | 4.4% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 57049 | 4.3% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 57049 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57049 | 231 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12959 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6867 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3968 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10662 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6483 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4205 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23594 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16493 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10881 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57308 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23214 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17478 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98000 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 378 | 0% | -$6,510.60 | -55% | — |
| Sell at 2¢ | 4261 | 4% | -$10,176.74 | -86% | 47 sec |
| Sell at 3¢ | 2856 | 3% | -$10,142.76 | -86% | 49 sec |
| Sell at 5¢ | 1892 | 2% | -$9,970.80 | -84% | 63 sec |
| Sell at 10¢ | 1118 | 1% | -$9,554.02 | -81% | 66 sec |
| Sell at 25¢ | 603 | 1% | -$8,798.67 | -75% | 81 sec |
| Sell at 50¢ | 384 | 0% | -$7,908.60 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5853 | 25 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 32276 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23600 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36255 | 101 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6398 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6393 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6388 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6379 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6374 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6372 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6339 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6337 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6328 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3368 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3304 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3244 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2976 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2901 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2876 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2822 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2801 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2794 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2713 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2436 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2289 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1986 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 848 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 811 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 810 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 727 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 621 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 365 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49523 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48477 | 170 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7610 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8620 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13911 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18833 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8272 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22914 | 109 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,601 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 8:38:37 AM | PALLADIUM | UP | 6.4 min | — | — | In play | — |
| 12/31 8:38:21 AM | SOL | UP | 6.7 min | -0.857% | — | In play | — |
| 12/31 8:38:06 AM | DOGE | UP | 6.9 min | -1.022% | — | In play | — |
| 12/31 8:29:50 AM | 30YRRATE | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:50 AM | COPPER | DOWN | 9 sec | — | 0¢ | ✅ Won | $13.85 |
| 12/31 8:29:50 AM | NATGAS | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:50 AM | USDCAD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:34 AM | GBPUSD | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:34 AM | GOLD | DOWN | 25 sec | — | 0¢ | ✅ Won | $14.00 |
| 12/31 8:29:34 AM | NEAR | UP | 25 sec | -0.247% | 0¢ | ❌ Lost | $0.00 |
| 12/31 8:29:34 AM | WTI | UP | 25 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/31 8:28:45 AM | BTC | DOWN | 74 sec | +0.202% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:45 AM | DOGE | DOWN | 74 sec | +0.184% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:29 AM | 10YRRATE | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:29 AM | BNB | DOWN | 1.5 min | +0.077% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:29 AM | ETH | DOWN | 1.5 min | +0.261% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:29 AM | ZEC | DOWN | 1.5 min | +0.549% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:13 AM | HYPE | DOWN | 1.8 min | +0.402% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:13 AM | USDJPY | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:28:13 AM | XRP | DOWN | 1.8 min | +0.347% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:27:57 AM | PLATINUM | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:27:08 AM | 2YRRATE | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:26:17 AM | 5YRRATE | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:25:46 AM | AUDUSD | UP | 4.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:25:25 AM | INX | UP | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:24:53 AM | USDMXN | DOWN | 5.1 min | — | 97¢ | ✅ Won | $13.85 |
| 12/31 8:14:52 AM | GBPUSD | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:52 AM | SILVER | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:36 AM | 5YRRATE | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:36 AM | INX | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
