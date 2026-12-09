# 15-Minute 1¢ Study

*Updated Tue Dec 8, 10:54 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5491 finished bets | 1% | $205.05 | +35% | +3.73¢ | $80.30 / $124.75 |

*Expect about **76 buys a day** (~$11.45/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5243 | $103.30 | +19% |
| Volatility model ≥ 2%, hold to the close | 10334 | -$21.95 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5491 | -$54.20 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76891 | 76839 | 277 (0%) | 1.07% | -$5,404.00 (-58%) | Hold to the close: -$5,404.00 (-58%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 45332 | 4.5% | 0.4% (181) | -653% | ❌ Worse |
| Momentum model | 45332 | 4.4% | 0.4% (181) | -677% | ❌ Worse |
| Mean-reversion model | 45332 | 7.9% | 0.4% (181) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45332 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10334 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5491 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3173 | 35 | +66% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8599 | 65 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5243 | 47 | +19% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3407 | 31 | +33% | -65% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18626 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12959 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8560 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45544 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18228 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13067 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76839 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,404.00 | -58% | — |
| Sell at 2¢ | 3200 | 4% | -$8,128.00 | -88% | 47 sec |
| Sell at 3¢ | 2147 | 3% | -$8,122.67 | -88% | 49 sec |
| Sell at 5¢ | 1441 | 2% | -$7,995.35 | -86% | 63 sec |
| Sell at 10¢ | 869 | 1% | -$7,709.61 | -83% | 65 sec |
| Sell at 25¢ | 469 | 1% | -$7,127.61 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,472.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4146 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25016 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18991 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28673 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5094 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5083 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5074 | 21 | 4% | 2% | -46% | -87% | -86% |
| DOGE | 5072 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5067 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5061 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5032 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5031 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5030 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2674 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2663 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2608 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2370 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2327 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2275 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2237 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2223 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2211 | 11 | 2% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2140 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1814 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1702 | 1 | 2% | 1% | -95% | -96% | -96% |
| BRENT | 1325 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 596 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 573 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 177 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39033 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37806 | 132 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6330 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6997 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10976 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14473 | 62 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6753 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18729 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 21133 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 10:54:13 PM | NEAR | UP | 5.8 min | -0.692% | — | In play | — |
| 12/8 10:44:47 PM | BTC | DOWN | 12 sec | +0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:44:47 PM | ETH | UP | 12 sec | -0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:44:47 PM | GOLD | DOWN | 12 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:44:47 PM | HYPE | DOWN | 12 sec | -0.006% | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:44:47 PM | USDCAD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:44:47 PM | DOGE | DOWN | 12 sec | -0.012% | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:43:57 PM | ZEC | DOWN | 62 sec | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 10:43:41 PM | BNB | DOWN | 78 sec | +0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:43:41 PM | SILVER | DOWN | 78 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 10:43:25 PM | XRP | UP | 1.6 min | -0.127% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 10:43:25 PM | GBPUSD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:43:05 PM | NEAR | DOWN | 1.9 min | +0.134% | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:42:18 PM | EURUSD | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:40:22 PM | PLATINUM | DOWN | 4.6 min | — | 12¢ | ❌ Lost | -$0.15 |
| 12/8 10:39:48 PM | USDJPY | DOWN | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:39:16 PM | COPPER | DOWN | 5.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:29:47 PM | USDMXN | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:29:31 PM | NEAR | DOWN | 28 sec | +0.162% | 0¢ | ❌ Lost | $0.00 |
| 12/8 10:29:31 PM | NATGAS | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:29:31 PM | COPPER | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:29:31 PM | USDJPY | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:29:11 PM | ETH | DOWN | 48 sec | +0.060% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:28:39 PM | GBPUSD | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 10:28:24 PM | XRP | DOWN | 1.6 min | +0.140% | 2¢ | ❌ Lost | -$0.15 |
| 12/8 10:28:24 PM | ZEC | DOWN | 1.6 min | +0.257% | 31¢ | ❌ Lost | -$0.15 |
| 12/8 10:28:24 PM | BTC | DOWN | 1.6 min | +0.165% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 10:28:24 PM | BNB | DOWN | 1.6 min | +0.085% | 1¢ | ❌ Lost | $0.00 |
| 12/8 10:28:24 PM | HYPE | DOWN | 1.6 min | +0.211% | 12¢ | ❌ Lost | $0.00 |
| 12/8 10:28:24 PM | DOGE | DOWN | 1.6 min | +0.220% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
