# 15-Minute 1¢ Study

*Updated Mon Dec 14, 12:51 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5656 finished bets | 1% | $187.05 | +31% | +3.31¢ | $72.05 / $115.00 |

*Expect about **73 buys a day** (~$11.02/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5388 | $88.75 | +16% |
| Volatility model ≥ 2%, hold to the close | 10640 | -$56.75 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5656 | -$72.20 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79361 | 79291 | 284 (0%) | 1.07% | -$5,593.70 (-58%) | Hold to the close: -$5,593.70 (-58%) |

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
| Volatility model | 46767 | 4.5% | 0.4% (181) | -664% | ❌ Worse |
| Momentum model | 46767 | 4.4% | 0.4% (181) | -687% | ❌ Worse |
| Mean-reversion model | 46767 | 7.9% | 0.4% (181) | -812% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46767 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10640 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5656 | 57 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3264 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8846 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5388 | 47 | +16% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3504 | 31 | +29% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19214 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13381 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8824 | 73 | -5% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46979 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18749 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13563 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79291 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,593.70 | -58% | — |
| Sell at 2¢ | 3315 | 4% | -$8,371.80 | -87% | 47 sec |
| Sell at 3¢ | 2216 | 3% | -$8,369.46 | -87% | 49 sec |
| Sell at 5¢ | 1492 | 2% | -$8,235.90 | -86% | 63 sec |
| Sell at 10¢ | 896 | 1% | -$7,947.94 | -83% | 66 sec |
| Sell at 25¢ | 479 | 1% | -$7,354.21 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,691.20 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4324 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25889 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19544 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29521 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5252 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5245 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5235 | 21 | 4% | 2% | -48% | -87% | -87% |
| DOGE | 5230 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5224 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5224 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5192 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5189 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5188 | 25 | 5% | 2% | -33% | -86% | -88% |
| WTI | 2742 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2730 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2681 | 11 | 5% | 2% | -51% | -83% | -84% |
| PLATINUM | 2436 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2388 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2344 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2295 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2281 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2268 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2207 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1879 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1768 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1390 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 637 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 630 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 608 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 582 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 224 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40232 | 150 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39059 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6494 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7205 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11346 | 39 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 15011 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6908 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19707 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21860 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,322 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/14 12:44:52 AM | USDCAD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:44:52 AM | EURUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:44:52 AM | GBPUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:44:36 AM | SILVER | DOWN | 24 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/14 12:43:47 AM | BRENT | DOWN | 72 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:43:47 AM | NATGAS | DOWN | 72 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:43:47 AM | WTI | DOWN | 72 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/14 12:41:20 AM | USDJPY | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:40:08 AM | DOGE | DOWN | 4.9 min | +0.380% | 18¢ | ❌ Lost | -$0.15 |
| 12/14 12:38:28 AM | SOL | DOWN | 6.5 min | +0.407% | 31¢ | ❌ Lost | -$0.15 |
| 12/14 12:38:12 AM | ZEC | DOWN | 6.8 min | +0.678% | 8¢ | ❌ Lost | -$0.15 |
| 12/14 12:37:56 AM | XRP | DOWN | 7.1 min | +0.409% | 10¢ | ❌ Lost | -$0.15 |
| 12/14 12:37:56 AM | HYPE | DOWN | 7.1 min | +0.525% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:37:56 AM | BTC | DOWN | 7.1 min | +0.597% | 10¢ | ❌ Lost | -$0.15 |
| 12/14 12:37:41 AM | NEAR | DOWN | 7.3 min | +0.716% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:37:24 AM | ETH | DOWN | 7.6 min | +0.451% | 3¢ | ❌ Lost | -$0.15 |
| 12/14 12:36:19 AM | BNB | DOWN | 8.7 min | +0.426% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:29:14 AM | WTI | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:28:09 AM | COPPER | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:26:47 AM | PLATINUM | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:26:31 AM | USDMXN | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:25:59 AM | PALLADIUM | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:25:59 AM | GOLD | UP | 4.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:25:41 AM | EURUSD | UP | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:25:41 AM | USDCAD | DOWN | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:24:53 AM | SILVER | UP | 5.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:24:53 AM | GBPUSD | UP | 5.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 12:24:53 AM | ZEC | UP | 5.1 min | -0.695% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:24:53 AM | DOGE | UP | 5.1 min | -0.347% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 12:24:34 AM | SOL | UP | 5.4 min | -0.443% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
