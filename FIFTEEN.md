# 15-Minute 1¢ Study

*Updated Wed Dec 30, 5:04 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6831 finished bets | 1% | $143.85 | +19% | +2.11¢ | $108.70 / $35.15 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6448 | $62.50 | +9% |
| Momentum model ≥ 2%, hold to the close | 10596 | -$117.50 | -10% |
| Volatility model ≥ 2%, hold to the close | 12866 | -$124.15 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97215 | 97124 | 367 (0%) | 1.07% | -$6,552.85 (-56%) | Hold to the close: -$6,552.85 (-56%) |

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
| Volatility model | 56655 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56655 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56655 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56655 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12866 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6831 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3956 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10596 | 77 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6448 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4190 | 35 | +22% | -70% | -70% | -66% |
| Mean-reversion model ≥ 2% | 23412 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16360 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10792 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56914 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22940 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17270 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97124 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,552.85 | -56% | — |
| Sell at 2¢ | 4210 | 4% | -$10,148.25 | -87% | 47 sec |
| Sell at 3¢ | 2825 | 3% | -$10,127.10 | -87% | 49 sec |
| Sell at 5¢ | 1871 | 2% | -$9,956.70 | -85% | 63 sec |
| Sell at 10¢ | 1105 | 1% | -$9,557.30 | -82% | 66 sec |
| Sell at 25¢ | 599 | 1% | -$8,812.16 | -75% | 81 sec |
| Sell at 50¢ | 380 | 0% | -$7,935.85 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5756 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 31961 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23408 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35983 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6355 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6349 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6344 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6334 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6332 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6328 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6296 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6292 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6284 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3335 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3270 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3209 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2939 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2871 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2845 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2789 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2767 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2767 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2680 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2403 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2261 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1951 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 839 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 804 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 801 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 718 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 599 | 2 | 2% | 1% | -69% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49137 | 202 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47987 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7588 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8583 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13817 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18672 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8192 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23534 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,602 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 4:59:54 PM | PLATINUM | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:59:38 PM | COPPER | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:59:22 PM | AUDUSD | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:59:07 PM | NATGAS | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:59:07 PM | ZEC | UP | 52 sec | -0.298% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:58:51 PM | NEAR | UP | 68 sec | -0.375% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:58:35 PM | WTI | UP | 84 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:57:12 PM | XRP | DOWN | 2.8 min | +0.291% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:56:24 PM | BTC | DOWN | 3.6 min | +0.463% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:56:24 PM | DOGE | DOWN | 3.6 min | +0.474% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:56:08 PM | BNB | DOWN | 3.9 min | +0.240% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:55:21 PM | ETH | DOWN | 4.7 min | +0.421% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:55:21 PM | HYPE | DOWN | 4.7 min | +0.384% | 3¢ | ❌ Lost | -$0.15 |
| 12/30 4:55:21 PM | SOL | DOWN | 4.7 min | +0.450% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:44:44 PM | BTC | UP | 16 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:44:44 PM | NEAR | UP | 16 sec | -0.234% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:44:12 PM | SOL | DOWN | 48 sec | +0.121% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:44:12 PM | USDJPY | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:44:12 PM | XRP | DOWN | 48 sec | +0.106% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:43:55 PM | DOGE | DOWN | 64 sec | +0.298% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:43:55 PM | HYPE | UP | 64 sec | -0.282% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:43:55 PM | USDCAD | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:42:49 PM | ZEC | UP | 2.2 min | -0.492% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:42:17 PM | PALLADIUM | DOWN | 2.7 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/30 4:42:02 PM | BRENT | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:41:46 PM | WTI | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:41:14 PM | ETH | DOWN | 3.8 min | +0.347% | 4¢ | ❌ Lost | -$0.15 |
| 12/30 4:40:58 PM | SILVER | DOWN | 4.0 min | — | 11¢ | ❌ Lost | -$0.15 |
| 12/30 4:29:44 PM | BTC | UP | 15 sec | -0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:29:44 PM | ETH | UP | 15 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
