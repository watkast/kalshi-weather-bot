# 15-Minute 1¢ Study

*Updated Wed Dec 16, 5:51 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5731 finished bets | 1% | $179.70 | +29% | +3.14¢ | $82.30 / $97.40 |

*Expect about **72 buys a day** (~$10.78/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5463 | $81.40 | +14% |
| Volatility model ≥ 2%, hold to the close | 10786 | -$73.40 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5731 | -$79.55 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81142 | 81062 | 294 (0%) | 1.07% | -$5,670.45 (-58%) | Hold to the close: -$5,670.45 (-58%) |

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
| Volatility model | 47534 | 4.5% | 0.4% (188) | -656% | ❌ Worse |
| Momentum model | 47534 | 4.4% | 0.4% (188) | -680% | ❌ Worse |
| Mean-reversion model | 47534 | 7.9% | 0.4% (188) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47534 | 188 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10786 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5731 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3310 | 35 | +59% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8984 | 65 | -10% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5463 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3558 | 31 | +27% | -67% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19540 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13607 | 102 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8978 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47746 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19261 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14055 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81062 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 294 | 0% | -$5,670.45 | -58% | — |
| Sell at 2¢ | 3409 | 4% | -$8,564.11 | -88% | 47 sec |
| Sell at 3¢ | 2281 | 3% | -$8,560.86 | -87% | 49 sec |
| Sell at 5¢ | 1536 | 2% | -$8,424.05 | -86% | 63 sec |
| Sell at 10¢ | 924 | 1% | -$8,128.01 | -83% | 66 sec |
| Sell at 25¢ | 498 | 1% | -$7,508.07 | -77% | 80 sec |
| Sell at 50¢ | 313 | 0% | -$6,819.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4465 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26480 | 134 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19934 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30170 | 73 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5337 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5332 | 18 | 5% | 2% | -56% | -89% | -87% |
| SOL | 5322 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5317 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5310 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5307 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5278 | 17 | 4% | 2% | -59% | -88% | -88% |
| BTC | 5272 | 26 | 5% | 2% | -32% | -86% | -88% |
| NEAR | 5271 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2804 | 10 | 4% | 1% | -56% | -82% | -83% |
| GOLD | 2802 | 9 | 6% | 2% | -60% | -82% | -83% |
| SILVER | 2751 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2500 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2443 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2412 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2358 | 7 | 2% | 1% | -72% | -81% | -81% |
| USDJPY | 2340 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2327 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2268 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1948 | 9 | 2% | 1% | -57% | -91% | -91% |
| USDCAD | 1830 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1451 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 666 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 662 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 638 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 604 | 4 | 3% | 1% | -38% | -63% | -63% |
| USDMXN | 274 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41114 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 39948 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6562 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7285 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11502 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15343 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7039 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19706 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,276 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 5:44:52 PM | NATGAS | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:44:52 PM | WTI | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:44:36 PM | USDMXN | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:44:36 PM | USDJPY | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:44:20 PM | USDCAD | UP | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:44:20 PM | NEAR | DOWN | 40 sec | +0.209% | 0¢ | ❌ Lost | $0.00 |
| 12/16 5:43:49 PM | SILVER | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:43:49 PM | AUDUSD | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:43:33 PM | GOLD | DOWN | 87 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:43:17 PM | ZEC | DOWN | 1.7 min | +0.645% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:42:30 PM | SOL | DOWN | 2.5 min | +0.356% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:41:58 PM | BNB | DOWN | 3.0 min | +0.256% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:41:58 PM | BTC | DOWN | 3.0 min | +0.604% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:41:42 PM | COPPER | UP | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:41:42 PM | DOGE | DOWN | 3.3 min | +0.477% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:41:01 PM | XRP | DOWN | 4.0 min | +0.438% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:40:28 PM | ETH | DOWN | 4.5 min | +0.548% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:40:28 PM | HYPE | DOWN | 4.5 min | +0.928% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:40:12 PM | EURUSD | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:29:58 PM | SILVER | UP | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 5:29:58 PM | GOLD | UP | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 5:29:58 PM | USDJPY | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:29:58 PM | PALLADIUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:29:42 PM | PLATINUM | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 5:29:42 PM | DOGE | DOWN | 17 sec | +0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/16 5:29:09 PM | BNB | DOWN | 51 sec | +0.172% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:29:09 PM | HYPE | DOWN | 51 sec | +0.202% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 5:29:09 PM | BTC | DOWN | 51 sec | +0.271% | 0¢ | ❌ Lost | $0.00 |
| 12/16 5:29:09 PM | NEAR | UP | 51 sec | -0.368% | 0¢ | ❌ Lost | $0.00 |
| 12/16 5:28:53 PM | SOL | DOWN | 67 sec | +0.263% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
