# 15-Minute 1¢ Study

*Updated Wed Dec 30, 4:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6830 finished bets | 1% | $143.85 | +19% | +2.11¢ | $108.70 / $35.15 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6443 | $62.80 | +9% |
| Momentum model ≥ 2%, hold to the close | 10591 | -$117.20 | -10% |
| Volatility model ≥ 2%, hold to the close | 12865 | -$124.15 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97169 | 97078 | 367 (0%) | 1.07% | -$6,548.05 (-56%) | Hold to the close: -$6,548.05 (-56%) |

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
| Volatility model | 56630 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56630 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56630 | 7.9% | 0.4% (230) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56630 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12865 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6830 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3956 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10591 | 77 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6443 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4187 | 35 | +22% | -70% | -70% | -66% |
| Mean-reversion model ≥ 2% | 23406 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16357 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10789 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56889 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22925 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17264 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97078 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,548.05 | -56% | — |
| Sell at 2¢ | 4206 | 4% | -$10,144.49 | -87% | 47 sec |
| Sell at 3¢ | 2823 | 3% | -$10,123.08 | -87% | 49 sec |
| Sell at 5¢ | 1870 | 2% | -$9,952.55 | -85% | 63 sec |
| Sell at 10¢ | 1104 | 1% | -$9,553.81 | -82% | 66 sec |
| Sell at 25¢ | 599 | 1% | -$8,807.36 | -75% | 81 sec |
| Sell at 50¢ | 380 | 0% | -$7,931.05 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5756 | 24 | 11% | 4% | -61% | -82% | -83% |
| 2–5 min | 31944 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23398 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35964 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6352 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6346 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6341 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6332 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6329 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6325 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6293 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6289 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6282 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3332 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3269 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3207 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2937 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2870 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2844 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2787 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2766 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2766 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2678 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2402 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2260 | 5 | 3% | 1% | -79% | -91% | -91% |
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
| UP (bought YES) | 49116 | 202 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47962 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7585 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8581 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13812 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18657 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8192 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23488 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,601 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 4:14:56 PM | USDJPY | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:14:40 PM | NEAR | DOWN | 19 sec | -0.004% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:14:24 PM | DOGE | DOWN | 36 sec | +0.084% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:14:24 PM | USDCAD | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:13:49 PM | XRP | DOWN | 71 sec | +0.093% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:13:18 PM | ZEC | DOWN | 1.7 min | +0.535% | 0¢ | ❌ Lost | $0.00 |
| 12/30 4:12:57 PM | ETH | DOWN | 2.0 min | +0.150% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:12:10 PM | AUDUSD | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:12:10 PM | GBPUSD | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 4:12:10 PM | HYPE | DOWN | 2.8 min | +0.343% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:10:48 PM | BNB | DOWN | 4.2 min | +0.228% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:10:48 PM | BTC | DOWN | 4.2 min | +0.425% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 4:10:32 PM | SOL | DOWN | 4.5 min | +0.433% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 3:59:13 PM | HYPE | UP | 46 sec | -0.053% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:59:13 PM | ZEC | DOWN | 46 sec | +0.163% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:58:57 PM | NEAR | UP | 63 sec | -0.557% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:58:41 PM | XRP | UP | 79 sec | -0.133% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:57:36 PM | DOGE | UP | 2.4 min | -0.373% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:57:20 PM | BTC | UP | 2.6 min | -0.369% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:57:20 PM | SOL | UP | 2.6 min | -0.343% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:57:04 PM | ETH | UP | 2.9 min | -0.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:56:46 PM | BNB | UP | 3.2 min | -0.307% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:49 PM | BNB | DOWN | 11 sec | -0.002% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:49 PM | NEAR | DOWN | 11 sec | -0.047% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:33 PM | XRP | DOWN | 27 sec | +0.093% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:33 PM | ZEC | UP | 27 sec | -0.167% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:17 PM | SOL | DOWN | 43 sec | +0.161% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:00 PM | DOGE | DOWN | 59 sec | +0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:42:54 PM | HYPE | UP | 2.1 min | -0.371% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 3:41:19 PM | BTC | DOWN | 3.7 min | +0.467% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
