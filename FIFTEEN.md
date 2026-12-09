# 15-Minute 1¢ Study

*Updated Tue Dec 8, 9:51 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5483 finished bets | 1% | $205.20 | +35% | +3.74¢ | $80.60 / $124.60 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5235 | $103.45 | +19% |
| Volatility model ≥ 2%, hold to the close | 10325 | -$21.65 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5483 | -$54.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76818 | 76767 | 277 (0%) | 1.07% | -$5,396.65 (-58%) | Hold to the close: -$5,396.65 (-58%) |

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
| Volatility model | 45300 | 4.5% | 0.4% (181) | -652% | ❌ Worse |
| Momentum model | 45300 | 4.4% | 0.4% (181) | -676% | ❌ Worse |
| Mean-reversion model | 45300 | 7.9% | 0.4% (181) | -796% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45300 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10325 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5483 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3166 | 35 | +66% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8590 | 65 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5235 | 47 | +19% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3399 | 31 | +33% | -65% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18611 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12946 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8551 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45512 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18206 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13049 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76767 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,396.65 | -58% | — |
| Sell at 2¢ | 3196 | 4% | -$8,121.69 | -88% | 47 sec |
| Sell at 3¢ | 2143 | 3% | -$8,116.88 | -88% | 49 sec |
| Sell at 5¢ | 1437 | 2% | -$7,990.60 | -86% | 63 sec |
| Sell at 10¢ | 866 | 1% | -$7,706.19 | -83% | 65 sec |
| Sell at 25¢ | 468 | 1% | -$7,123.57 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,465.15 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4140 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 24996 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18972 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28646 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5091 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5079 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5072 | 21 | 4% | 2% | -46% | -87% | -86% |
| DOGE | 5068 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5063 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5057 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5029 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5027 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5026 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2672 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2659 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2604 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2367 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2323 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2271 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2234 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2220 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2209 | 11 | 2% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2138 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1812 | 7 | 2% | 1% | -64% | -91% | -91% |
| USDCAD | 1699 | 1 | 2% | 1% | -95% | -96% | -96% |
| BRENT | 1323 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 596 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 573 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 175 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38997 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37770 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6326 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6987 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10966 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14465 | 62 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6753 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18729 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 21061 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,252 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 9:44:57 PM | AUDUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:44:57 PM | WTI | DOWN | 3 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:44:57 PM | NATGAS | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:44:57 PM | PALLADIUM | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:44:57 PM | GOLD | DOWN | 3 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:44:41 PM | EURUSD | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:44:25 PM | PLATINUM | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:44:25 PM | COPPER | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:44:09 PM | GBPUSD | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:43:53 PM | SILVER | DOWN | 67 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:43:53 PM | NEAR | UP | 67 sec | -0.352% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:43:37 PM | ZEC | UP | 83 sec | -0.334% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:43:20 PM | HYPE | DOWN | 1.6 min | +0.134% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:43:20 PM | USDJPY | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:48 PM | SOL | DOWN | 2.2 min | +0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:48 PM | XRP | DOWN | 2.2 min | +0.178% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:48 PM | BNB | DOWN | 2.2 min | +0.088% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:48 PM | BTC | DOWN | 2.2 min | +0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:16 PM | USDCAD | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:16 PM | USDMXN | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:00 PM | ETH | DOWN | 3.0 min | +0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 9:42:00 PM | DOGE | DOWN | 3.0 min | +0.210% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:29:58 PM | GBPUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:29:24 PM | NATGAS | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:29:24 PM | BRENT | DOWN | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:29:08 PM | DOGE | UP | 52 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:29:08 PM | USDCAD | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 9:28:52 PM | WTI | DOWN | 68 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:28:00 PM | BTC | UP | 2.0 min | -0.199% | 0¢ | ❌ Lost | $0.00 |
| 12/8 9:27:44 PM | NEAR | UP | 2.3 min | -0.386% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
