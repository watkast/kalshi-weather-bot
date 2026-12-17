# 15-Minute 1¢ Study

*Updated Thu Dec 17, 6:19 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5761 finished bets | 1% | $176.40 | +28% | +3.06¢ | $94.95 / $81.45 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5497 | $77.50 | +13% |
| Volatility model ≥ 2%, hold to the close | 10846 | -$80.60 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5761 | -$82.85 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81738 | 81658 | 295 (0%) | 1.07% | -$5,731.30 (-58%) | Hold to the close: -$5,731.30 (-58%) |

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
| Volatility model | 47801 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47801 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47801 | 7.9% | 0.4% (189) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47801 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10846 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5761 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3325 | 35 | +58% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9038 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5497 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3578 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19645 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13680 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9024 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48013 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19441 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14204 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81658 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 295 | 0% | -$5,731.30 | -58% | — |
| Sell at 2¢ | 3434 | 4% | -$8,632.46 | -88% | 47 sec |
| Sell at 3¢ | 2301 | 3% | -$8,627.91 | -87% | 49 sec |
| Sell at 5¢ | 1544 | 2% | -$8,493.70 | -86% | 63 sec |
| Sell at 10¢ | 928 | 1% | -$8,197.62 | -83% | 66 sec |
| Sell at 25¢ | 499 | 1% | -$7,579.61 | -77% | 80 sec |
| Sell at 50¢ | 314 | 0% | -$6,887.80 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4511 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26674 | 134 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 20066 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30394 | 74 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5367 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5363 | 19 | 5% | 2% | -53% | -89% | -87% |
| SOL | 5351 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5347 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5340 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5336 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5308 | 17 | 4% | 2% | -59% | -88% | -88% |
| BTC | 5301 | 26 | 5% | 2% | -32% | -86% | -88% |
| NEAR | 5300 | 21 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 2827 | 9 | 6% | 2% | -61% | -82% | -83% |
| WTI | 2824 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2777 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2523 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2462 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2438 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2384 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2360 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2350 | 11 | 3% | 1% | -56% | -80% | -79% |
| PALLADIUM | 2287 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1972 | 9 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 1853 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1469 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 670 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 665 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 644 | 3 | 3% | 2% | -57% | -94% | -95% |
| 2YRRATE | 608 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 294 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41356 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40302 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6583 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7316 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11575 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15457 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7067 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18662 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,264 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 6:14:57 AM | 5YRRATE | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:14:57 AM | BTC | DOWN | 2 sec | +0.007% | 0¢ | ❌ Lost | $0.00 |
| 12/17 6:14:57 AM | ETH | DOWN | 2 sec | +0.073% | 0¢ | ❌ Lost | $0.00 |
| 12/17 6:14:57 AM | PALLADIUM | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:14:37 AM | NEAR | UP | 22 sec | -0.172% | 0¢ | ❌ Lost | $0.00 |
| 12/17 6:14:21 AM | BNB | DOWN | 38 sec | -0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 6:14:21 AM | DOGE | DOWN | 38 sec | +0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 6:14:21 AM | USDJPY | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:14:05 AM | PLATINUM | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:14:05 AM | NATGAS | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:14:05 AM | HYPE | UP | 54 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/17 6:13:49 AM | ZEC | UP | 71 sec | -0.279% | 0¢ | ❌ Lost | $0.00 |
| 12/17 6:13:49 AM | GBPUSD | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:13:13 AM | 2YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:12:57 AM | BRENT | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:12:21 AM | SOL | DOWN | 2.6 min | +0.308% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 6:11:49 AM | EURUSD | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 6:11:33 AM | XRP | DOWN | 3.5 min | +0.327% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 6:10:39 AM | WTI | DOWN | 4.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 6:10:25 AM | SILVER | DOWN | 4.6 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/17 6:09:49 AM | AUDUSD | DOWN | 5.2 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/17 6:09:17 AM | COPPER | DOWN | 5.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:59:53 AM | DOGE | DOWN | 6 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:59:53 AM | ZEC | UP | 6 sec | -0.047% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:59:53 AM | NATGAS | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:59:53 AM | NEAR | UP | 6 sec | -0.142% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:59:53 AM | USDMXN | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:59:31 AM | BNB | UP | 29 sec | -0.128% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:59:31 AM | SOL | UP | 29 sec | -0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:59:31 AM | 30YRRATE | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
