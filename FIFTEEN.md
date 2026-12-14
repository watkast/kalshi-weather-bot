# 15-Minute 1¢ Study

*Updated Mon Dec 14, 3:49 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5669 finished bets | 1% | $186.00 | +30% | +3.28¢ | $71.15 / $114.85 |

*Expect about **73 buys a day** (~$11.02/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5400 | $87.70 | +15% |
| Volatility model ≥ 2%, hold to the close | 10661 | -$58.85 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5669 | -$73.25 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79602 | 79532 | 285 (0%) | 1.07% | -$5,609.10 (-58%) | Hold to the close: -$5,609.10 (-58%) |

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
| Volatility model | 46870 | 4.5% | 0.4% (181) | -666% | ❌ Worse |
| Momentum model | 46870 | 4.4% | 0.4% (181) | -689% | ❌ Worse |
| Mean-reversion model | 46870 | 7.9% | 0.4% (181) | -814% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46870 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10661 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5669 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3274 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8862 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5400 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3514 | 31 | +29% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19260 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13413 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8848 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47082 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18816 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13634 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79532 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 285 | 0% | -$5,609.10 | -58% | — |
| Sell at 2¢ | 3328 | 4% | -$8,397.82 | -87% | 47 sec |
| Sell at 3¢ | 2224 | 3% | -$8,395.74 | -87% | 49 sec |
| Sell at 5¢ | 1497 | 2% | -$8,262.05 | -86% | 63 sec |
| Sell at 10¢ | 899 | 1% | -$7,973.41 | -83% | 65 sec |
| Sell at 25¢ | 481 | 1% | -$7,376.99 | -77% | 80 sec |
| Sell at 50¢ | 303 | 0% | -$6,713.85 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4341 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 25958 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19615 | 65 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29605 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5262 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5257 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5247 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5241 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5236 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5235 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5203 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5201 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5200 | 25 | 5% | 2% | -34% | -86% | -88% |
| WTI | 2751 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2739 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2690 | 11 | 5% | 2% | -51% | -83% | -84% |
| PLATINUM | 2444 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2395 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2354 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2303 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2290 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2277 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2214 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1887 | 8 | 2% | 1% | -60% | -91% | -91% |
| USDCAD | 1775 | 2 | 3% | 1% | -89% | -95% | -95% |
| BRENT | 1398 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 643 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 636 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 616 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 585 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 231 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40374 | 151 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 39158 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6513 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7220 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11367 | 39 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 15053 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6914 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19948 | 60 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21860 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,308 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/14 3:44:47 AM | DOGE | UP | 13 sec | -0.015% | 0¢ | ❌ Lost | $0.00 |
| 12/14 3:44:16 AM | USDJPY | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:44:16 AM | NEAR | UP | 43 sec | -0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 3:44:16 AM | XRP | DOWN | 43 sec | +0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/14 3:44:16 AM | ZEC | DOWN | 43 sec | +0.093% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 3:44:16 AM | SILVER | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:43:59 AM | BRENT | DOWN | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:43:59 AM | AUDUSD | DOWN | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:43:43 AM | WTI | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:43:43 AM | EURUSD | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:43:43 AM | NATGAS | UP | 77 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 3:43:27 AM | PALLADIUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:43:11 AM | 5YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:42:56 AM | GBPUSD | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:42:40 AM | BTC | DOWN | 2.3 min | +0.220% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 3:42:40 AM | COPPER | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:42:08 AM | 2YRRATE | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:42:08 AM | BNB | DOWN | 2.9 min | +0.162% | 0¢ | ❌ Lost | $0.00 |
| 12/14 3:41:21 AM | USDMXN | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:41:21 AM | 30YRRATE | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:41:05 AM | 10YRRATE | DOWN | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:40:34 AM | SOL | DOWN | 4.4 min | +0.342% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 3:40:34 AM | ETH | DOWN | 4.4 min | +0.314% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 3:40:18 AM | PLATINUM | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:39:47 AM | HYPE | DOWN | 5.2 min | +0.436% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 3:29:45 AM | GBPUSD | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:29:45 AM | PALLADIUM | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 3:29:45 AM | DOGE | UP | 14 sec | -0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/14 3:29:30 AM | HYPE | UP | 29 sec | -0.082% | 0¢ | ❌ Lost | $0.00 |
| 12/14 3:29:14 AM | USDMXN | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
