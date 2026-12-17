# 15-Minute 1¢ Study

*Updated Wed Dec 16, 5:09 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5731 finished bets | 1% | $179.70 | +29% | +3.14¢ | $82.30 / $97.40 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5462 | $81.55 | +14% |
| Volatility model ≥ 2%, hold to the close | 10785 | -$73.25 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5731 | -$79.55 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81083 | 81003 | 289 (0%) | 1.07% | -$5,733.10 (-59%) | Hold to the close: -$5,733.10 (-59%) |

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
| Volatility model | 47503 | 4.5% | 0.4% (183) | -667% | ❌ Worse |
| Momentum model | 47503 | 4.4% | 0.4% (183) | -691% | ❌ Worse |
| Mean-reversion model | 47503 | 7.9% | 0.4% (183) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47503 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10785 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5731 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3310 | 35 | +59% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8982 | 65 | -10% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5462 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3557 | 31 | +27% | -67% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19533 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13603 | 100 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 8976 | 73 | -7% | -76% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47715 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19247 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14041 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81003 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,733.10 | -59% | — |
| Sell at 2¢ | 3403 | 4% | -$8,558.32 | -88% | 47 sec |
| Sell at 3¢ | 2275 | 3% | -$8,555.85 | -87% | 49 sec |
| Sell at 5¢ | 1530 | 2% | -$8,420.60 | -86% | 63 sec |
| Sell at 10¢ | 918 | 1% | -$8,128.52 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,520.58 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,852.85 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4463 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26459 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19922 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30146 | 73 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5334 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5328 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5318 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5313 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5307 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5303 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5275 | 17 | 4% | 2% | -59% | -88% | -88% |
| BTC | 5269 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5268 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2802 | 10 | 4% | 1% | -56% | -82% | -83% |
| GOLD | 2799 | 9 | 6% | 2% | -60% | -82% | -83% |
| SILVER | 2749 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2498 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2440 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2410 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2357 | 7 | 2% | 1% | -72% | -81% | -81% |
| USDJPY | 2338 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2325 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2267 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1945 | 9 | 2% | 1% | -57% | -91% | -91% |
| USDCAD | 1828 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1450 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 666 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 662 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 638 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 604 | 4 | 3% | 1% | -38% | -63% | -63% |
| USDMXN | 272 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41082 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39921 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6560 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7284 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11499 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15324 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7033 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19647 | 85 | 4% | 2% | -49% | -86% | -86% |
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
| 12/16 4:59:36 PM | ZEC | DOWN | 23 sec | +0.114% | 0¢ | ❌ Lost | $0.00 |
| 12/16 4:59:36 PM | SILVER | UP | 23 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 4:59:36 PM | SOL | DOWN | 23 sec | +0.110% | 0¢ | ❌ Lost | $0.00 |
| 12/16 4:59:36 PM | NATGAS | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:58:44 PM | DOGE | DOWN | 75 sec | +0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:58:28 PM | AUDUSD | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:57:39 PM | GOLD | UP | 2.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:57:39 PM | BTC | DOWN | 2.4 min | +0.250% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:57:23 PM | XRP | DOWN | 2.6 min | +0.191% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:56:34 PM | ETH | DOWN | 3.4 min | +0.294% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:56:34 PM | BNB | DOWN | 3.4 min | +0.226% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:55:28 PM | HYPE | DOWN | 4.5 min | +0.528% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:55:12 PM | NEAR | DOWN | 4.8 min | +0.530% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:44:35 PM | GBPUSD | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:44:35 PM | EURUSD | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:44:35 PM | PLATINUM | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:44:19 PM | AUDUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:44:19 PM | DOGE | DOWN | 41 sec | +0.045% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:44:19 PM | XRP | UP | 41 sec | -0.109% | 0¢ | ❌ Lost | $0.00 |
| 12/16 4:44:19 PM | NATGAS | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:44:02 PM | NEAR | DOWN | 58 sec | +0.196% | 0¢ | ❌ Lost | $0.00 |
| 12/16 4:43:46 PM | ZEC | DOWN | 74 sec | +0.563% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:43:46 PM | BTC | UP | 74 sec | -0.112% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:43:46 PM | BRENT | DOWN | 74 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:43:30 PM | ETH | UP | 1.5 min | -0.153% | 0¢ | ❌ Lost | $0.00 |
| 12/16 4:42:08 PM | WTI | DOWN | 2.9 min | — | 1¢ | ❌ Lost | $0.00 |
| 12/16 4:41:51 PM | HYPE | DOWN | 3.1 min | +0.354% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:40:46 PM | PALLADIUM | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 4:40:14 PM | GOLD | UP | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 4:39:57 PM | SILVER | UP | 5.0 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
