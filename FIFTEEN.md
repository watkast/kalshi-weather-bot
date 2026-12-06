# 15-Minute 1¢ Study

*Updated Sat Dec 5, 8:36 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5367 finished bets | 1% | $215.85 | +37% | +4.02¢ | $86.90 / $128.95 |

*Expect about **78 buys a day** (~$11.69/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5106 | $101.45 | +19% |
| Volatility model ≥ 2%, hold to the close | 10045 | $9.70 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5367 | -$50.15 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74311 | 74260 | 270 (0%) | 1.07% | -$5,199.90 (-58%) | Hold to the close: -$5,199.90 (-58%) |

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
| Volatility model | 43915 | 4.5% | 0.4% (174) | -659% | ❌ Worse |
| Momentum model | 43915 | 4.4% | 0.4% (174) | -683% | ❌ Worse |
| Mean-reversion model | 43915 | 7.9% | 0.4% (174) | -804% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43915 | 174 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10045 | 86 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5367 | 57 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3103 | 35 | +68% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8374 | 63 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5106 | 46 | +19% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3320 | 31 | +36% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18017 | 119 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12541 | 98 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8304 | 71 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44127 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 17615 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74260 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 270 | 0% | -$5,199.90 | -58% | — |
| Sell at 2¢ | 3081 | 4% | -$7,856.84 | -87% | 47 sec |
| Sell at 3¢ | 2064 | 3% | -$7,852.94 | -87% | 49 sec |
| Sell at 5¢ | 1390 | 2% | -$7,726.40 | -86% | 63 sec |
| Sell at 10¢ | 839 | 1% | -$7,446.81 | -83% | 65 sec |
| Sell at 25¢ | 452 | 1% | -$6,881.78 | -77% | 80 sec |
| Sell at 50¢ | 288 | 0% | -$6,237.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3976 | 19 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 24146 | 119 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18382 | 61 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 27743 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4941 | 23 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4922 | 17 | 4% | 2% | -55% | -89% | -88% |
| SOL | 4918 | 20 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 4911 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4909 | 22 | 5% | 2% | -42% | -86% | -86% |
| ETH | 4903 | 19 | 7% | 3% | -51% | -82% | -82% |
| BTC | 4876 | 25 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 4874 | 19 | 5% | 2% | -49% | -86% | -86% |
| XRP | 4873 | 17 | 4% | 2% | -55% | -88% | -88% |
| WTI | 2590 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2579 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2526 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2292 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2248 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2183 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2168 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2151 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2129 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2077 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1730 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1619 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1254 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 139 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37778 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36482 | 131 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6247 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6861 | 29 | 3% | 1% | -31% | -89% | -88% |
| 0.1–0.2% | 10744 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13899 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6361 | 26 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18584 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17317 | 82 | 4% | 2% | -46% | -86% | -85% |
| Afternoon (12–6pm) | 18076 | 76 | 4% | 2% | -50% | -87% | -86% |
| Evening (6pm–12am) | 20283 | 56 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,224 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/5 8:28:11 PM | SOL | DOWN | 1.8 min | +0.497% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 8:27:40 PM | HYPE | DOWN | 2.3 min | +0.629% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 8:27:40 PM | ZEC | DOWN | 2.3 min | +0.904% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 8:27:24 PM | DOGE | DOWN | 2.6 min | +0.757% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 8:26:36 PM | NEAR | DOWN | 3.4 min | +1.240% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 8:26:20 PM | BTC | DOWN | 3.6 min | +0.825% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 8:25:27 PM | XRP | DOWN | 4.5 min | +0.889% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 8:25:27 PM | BNB | DOWN | 4.5 min | +0.988% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 8:25:27 PM | ETH | DOWN | 4.5 min | +1.281% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 6:44:54 PM | NEAR | DOWN | 5 sec | +0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/5 6:44:54 PM | BTC | DOWN | 5 sec | -0.006% | 0¢ | ❌ Lost | $0.00 |
| 12/5 6:44:32 PM | XRP | DOWN | 27 sec | +0.040% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 6:44:16 PM | ZEC | UP | 43 sec | -0.701% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 6:44:00 PM | ETH | DOWN | 59 sec | +0.167% | 0¢ | ❌ Lost | $0.00 |
| 12/5 6:43:46 PM | DOGE | DOWN | 73 sec | +0.324% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:43:28 PM | SOL | DOWN | 1.5 min | +0.458% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:43:28 PM | HYPE | UP | 1.5 min | -0.500% | 0¢ | ❌ Lost | $0.00 |
| 12/5 6:42:40 PM | BNB | DOWN | 2.3 min | +0.460% | 0¢ | ❌ Lost | $0.00 |
| 12/5 6:29:54 PM | HYPE | UP | 5 sec | -0.173% | 0¢ | ❌ Lost | $0.00 |
| 12/5 6:29:54 PM | ZEC | UP | 5 sec | -0.079% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 6:29:04 PM | ZEC | DOWN | 55 sec | +0.092% | 99¢ | ✅ Won | $13.85 |
| 12/5 6:25:59 PM | NEAR | DOWN | 4.0 min | +0.903% | 3¢ | ❌ Lost | -$0.15 |
| 12/5 6:25:59 PM | BTC | DOWN | 4.0 min | +0.772% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:24:54 PM | DOGE | DOWN | 5.1 min | +0.850% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:24:38 PM | SOL | DOWN | 5.3 min | +1.049% | 3¢ | ❌ Lost | -$0.15 |
| 12/5 6:24:38 PM | XRP | DOWN | 5.3 min | +0.936% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:24:38 PM | ETH | DOWN | 5.3 min | +0.869% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:24:22 PM | BNB | DOWN | 5.6 min | +0.779% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:14:28 PM | NEAR | UP | 32 sec | -0.249% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 6:14:28 PM | DOGE | DOWN | 32 sec | +0.170% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
