# 15-Minute 1¢ Study

*Updated Tue Dec 1, 4:40 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5272 finished bets | 1% | $212.65 | +37% | +4.03¢ | $93.35 / $119.30 |

*Expect about **82 buys a day** (~$12.32/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4986 | $101.85 | +19% |
| Volatility model ≥ 2%, hold to the close | 9809 | $11.25 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5272 | -$46.10 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72036 | 71999 | 264 (0%) | 1.07% | -$5,007.75 (-58%) | Hold to the close: -$5,007.75 (-58%) |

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
| Volatility model | 42592 | 4.6% | 0.4% (172) | -664% | ❌ Worse |
| Momentum model | 42592 | 4.5% | 0.4% (172) | -687% | ❌ Worse |
| Mean-reversion model | 42592 | 7.9% | 0.4% (172) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42592 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9809 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5272 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3057 | 34 | +66% | -61% | -60% | -57% |
| Momentum model ≥ 2% | 8157 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4986 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3258 | 30 | +34% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17467 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12180 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8080 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42804 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17110 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12085 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71999 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 264 | 0% | -$5,007.75 | -58% | — |
| Sell at 2¢ | 2961 | 4% | -$7,611.89 | -87% | 47 sec |
| Sell at 3¢ | 1996 | 3% | -$7,603.31 | -87% | 48 sec |
| Sell at 5¢ | 1346 | 2% | -$7,478.85 | -86% | 62 sec |
| Sell at 10¢ | 823 | 1% | -$7,191.62 | -83% | 65 sec |
| Sell at 25¢ | 445 | 1% | -$6,642.80 | -76% | 80 sec |
| Sell at 50¢ | 284 | 0% | -$6,016.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3784 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23334 | 117 | 7% | 3% | -51% | -86% | -86% |
| 1–2 min | 17864 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27004 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4793 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4777 | 16 | 5% | 2% | -56% | -89% | -88% |
| SOL | 4771 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4762 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4762 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4755 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4733 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4727 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4724 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2520 | 8 | 5% | 2% | -61% | -83% | -85% |
| WTI | 2508 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2464 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2231 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2192 | 7 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2134 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2115 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2090 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2068 | 10 | 3% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2021 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1671 | 7 | 2% | 1% | -61% | -90% | -90% |
| USDCAD | 1559 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1183 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 575 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 540 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 532 | 4 | 4% | 2% | -30% | -58% | -58% |
| 5YRRATE | 524 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 107 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36606 | 137 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35393 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6188 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6799 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10617 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13499 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5686 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17378 | 53 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 19914 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,162 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/1 4:29:48 AM | USDMXN | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:29:48 AM | EURUSD | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:29:48 AM | XRP | DOWN | 12 sec | -0.021% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:29:48 AM | BNB | UP | 12 sec | -0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:29:32 AM | PALLADIUM | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:29:13 AM | USDJPY | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:29:13 AM | COPPER | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:29:13 AM | SOL | DOWN | 46 sec | +0.062% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:28:41 AM | DOGE | DOWN | 78 sec | +0.091% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:28:25 AM | 10YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:28:25 AM | 30YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:28:25 AM | SILVER | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:28:05 AM | BRENT | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:28:05 AM | WTI | DOWN | 1.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/1 4:27:49 AM | NEAR | UP | 2.2 min | -0.416% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:27:18 AM | AUDUSD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:26:44 AM | GOLD | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:26:28 AM | HYPE | DOWN | 3.5 min | +0.643% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:26:28 AM | PLATINUM | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:14:47 AM | ETH | DOWN | 12 sec | -0.001% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:14:47 AM | USDJPY | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:14:31 AM | USDCAD | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:14:31 AM | BNB | UP | 29 sec | -0.092% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:14:11 AM | ZEC | UP | 49 sec | -0.172% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:14:11 AM | BRENT | UP | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:14:11 AM | PLATINUM | DOWN | 49 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:13:55 AM | EURUSD | UP | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:13:39 AM | XRP | UP | 81 sec | -0.146% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:13:24 AM | PALLADIUM | UP | 1.6 min | — | 12¢ | ❌ Lost | -$0.15 |
| 12/1 4:12:50 AM | AUDUSD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
