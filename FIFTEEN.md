# 15-Minute 1¢ Study

*Updated Fri Dec 4, 3:05 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5331 finished bets | 1% | $205.90 | +36% | +3.86¢ | $89.30 / $116.60 |

*Expect about **79 buys a day** (~$11.83/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5051 | $94.20 | +18% |
| Volatility model ≥ 2%, hold to the close | 9960 | $6.20 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5331 | -$52.85 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73659 | 73608 | 269 (0%) | 1.07% | -$5,142.05 (-58%) | Hold to the close: -$5,142.05 (-58%) |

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
| Volatility model | 43299 | 4.6% | 0.4% (173) | -663% | ❌ Worse |
| Momentum model | 43299 | 4.5% | 0.4% (173) | -686% | ❌ Worse |
| Mean-reversion model | 43299 | 7.9% | 0.4% (173) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43299 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9960 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5331 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3085 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8289 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5051 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3293 | 30 | +32% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17765 | 118 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12386 | 97 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8216 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43511 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17579 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73608 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,142.05 | -58% | — |
| Sell at 2¢ | 3039 | 4% | -$7,795.91 | -88% | 47 sec |
| Sell at 3¢ | 2044 | 3% | -$7,788.89 | -87% | 49 sec |
| Sell at 5¢ | 1380 | 2% | -$7,661.05 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,380.20 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,819.86 | -77% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,172.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3934 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23853 | 119 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18250 | 61 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 27558 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4872 | 22 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 4854 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4849 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4842 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4841 | 22 | 5% | 2% | -42% | -86% | -86% |
| ETH | 4835 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4809 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4805 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4804 | 17 | 4% | 2% | -55% | -88% | -88% |
| GOLD | 2579 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2575 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2526 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2292 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2248 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2183 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2168 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2151 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2120 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2077 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1730 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1619 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1242 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 139 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37453 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36155 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6231 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6847 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10715 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13736 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 5967 | 26 | 7% | 3% | -54% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18494 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17211 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17875 | 76 | 4% | 2% | -50% | -86% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,111 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 2:59:46 PM | EURUSD | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:59:46 PM | HYPE | UP | 13 sec | -0.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:59:46 PM | USDCAD | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:59:30 PM | NEAR | DOWN | 29 sec | +0.132% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:59:30 PM | PALLADIUM | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:59:30 PM | ZEC | UP | 29 sec | -0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:58:56 PM | BTC | UP | 64 sec | -0.293% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:58:56 PM | USDJPY | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:58:24 PM | GOLD | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:58:24 PM | SILVER | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:57:52 PM | XRP | UP | 2.1 min | -0.545% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:57:20 PM | BNB | UP | 2.6 min | -0.559% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:57:04 PM | USDMXN | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:56:28 PM | ETH | UP | 3.5 min | -0.879% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:55:57 PM | DOGE | UP | 4.0 min | -0.935% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:55:16 PM | SOL | UP | 4.7 min | -1.060% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:55:16 PM | COPPER | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:36 PM | HYPE | DOWN | 24 sec | -0.007% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:36 PM | SOL | DOWN | 24 sec | +0.163% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:44:20 PM | PALLADIUM | DOWN | 40 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:04 PM | WTI | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:44:04 PM | ETH | DOWN | 56 sec | +0.273% | 0¢ | ❌ Lost | $0.00 |
| 12/4 2:44:04 PM | USDCAD | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:48 PM | NEAR | DOWN | 72 sec | +0.334% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:21 PM | DOGE | DOWN | 1.6 min | +0.430% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:21 PM | BNB | DOWN | 1.6 min | +0.438% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:03 PM | GBPUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:03 PM | EURUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:43:03 PM | BTC | DOWN | 1.9 min | +0.512% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 2:42:47 PM | XRP | DOWN | 2.2 min | +0.494% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
