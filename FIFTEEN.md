# 15-Minute 1¢ Study

*Updated Thu Dec 31, 8:18 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6865 finished bets | 1% | $140.40 | +19% | +2.05¢ | $120.60 / $19.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6482 | $72.75 | +11% |
| Momentum model ≥ 2%, hold to the close | 10659 | -$110.70 | -9% |
| Volatility model ≥ 2%, hold to the close | 12954 | -$121.55 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98068 | 97977 | 375 (0%) | 1.07% | -$6,549.60 (-56%) | Hold to the close: -$6,549.60 (-56%) |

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
| Volatility model | 57041 | 4.4% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 57041 | 4.3% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 57041 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57041 | 231 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12954 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6865 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3967 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10659 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6482 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4204 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23587 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16487 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10879 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57300 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23209 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17468 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97977 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 375 | 0% | -$6,549.60 | -56% | — |
| Sell at 2¢ | 4260 | 4% | -$10,202.00 | -86% | 47 sec |
| Sell at 3¢ | 2855 | 3% | -$10,168.15 | -86% | 49 sec |
| Sell at 5¢ | 1891 | 2% | -$9,996.45 | -85% | 63 sec |
| Sell at 10¢ | 1117 | 1% | -$9,580.33 | -81% | 66 sec |
| Sell at 25¢ | 602 | 1% | -$8,826.98 | -75% | 81 sec |
| Sell at 50¢ | 383 | 0% | -$7,940.35 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5852 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 32271 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23591 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36247 | 99 | 1% | 0% | -60% | -85% | -85% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6397 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6392 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6387 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6378 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6374 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6371 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6338 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6336 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6327 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3367 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3303 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3244 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2975 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2901 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2875 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2821 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2800 | 9 | 2% | 1% | -70% | -80% | -76% |
| USDJPY | 2793 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2713 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2435 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2288 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1986 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 847 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 810 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 809 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 726 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 620 | 2 | 2% | 1% | -70% | -82% | -82% |
| INX | 364 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49517 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48460 | 167 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7610 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8619 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13910 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18828 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8271 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22891 | 106 | 5% | 2% | -47% | -86% | -85% |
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
| 12/31 8:14:52 AM | GBPUSD | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:52 AM | SILVER | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:36 AM | 5YRRATE | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:36 AM | INX | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:20 AM | USDMXN | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:04 AM | DOGE | UP | 55 sec | -0.275% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:14:04 AM | ETH | UP | 55 sec | -0.188% | 0¢ | ❌ Lost | $0.00 |
| 12/31 8:14:04 AM | XRP | UP | 55 sec | -0.187% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:13:31 AM | BNB | UP | 88 sec | -0.228% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:13:31 AM | USDCAD | UP | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:13:15 AM | BTC | UP | 1.7 min | -0.378% | 0¢ | ❌ Lost | $0.00 |
| 12/31 8:13:15 AM | NEAR | UP | 1.7 min | -0.937% | 0¢ | ❌ Lost | $0.00 |
| 12/31 8:12:59 AM | 2YRRATE | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:12:10 AM | HYPE | DOWN | 2.8 min | +0.512% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:10:28 AM | COPPER | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:10:28 AM | SOL | UP | 4.5 min | -0.897% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:09:21 AM | EURUSD | DOWN | 5.7 min | — | 9¢ | ❌ Lost | -$0.15 |
| 12/31 8:09:05 AM | BRENT | DOWN | 5.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:07:15 AM | WTI | DOWN | 7.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 7:59:51 AM | BRENT | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:59:35 AM | 30YRRATE | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:59:19 AM | COPPER | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:59:04 AM | NATGAS | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:58:45 AM | USDJPY | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:58:29 AM | INX | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:58:29 AM | USDMXN | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:57:58 AM | GOLD | UP | 2.0 min | — | 1¢ | ❌ Lost | $0.00 |
| 12/31 7:57:18 AM | PALLADIUM | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:57:02 AM | AUDUSD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 7:55:35 AM | BNB | UP | 4.4 min | -0.508% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
