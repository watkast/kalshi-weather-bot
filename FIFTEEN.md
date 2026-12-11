# 15-Minute 1¢ Study

*Updated Fri Dec 11, 12:31 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5569 finished bets | 1% | $196.95 | +33% | +3.54¢ | $77.00 / $119.95 |

*Expect about **75 buys a day** (~$11.21/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5306 | $97.15 | +17% |
| Volatility model ≥ 2%, hold to the close | 10487 | -$39.20 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5569 | -$62.30 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78433 | 78363 | 283 (0%) | 1.07% | -$5,506.90 (-58%) | Hold to the close: -$5,506.90 (-58%) |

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
| Volatility model | 46001 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 46001 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 46001 | 7.9% | 0.4% (181) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46001 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10487 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5569 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3208 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8717 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5306 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3442 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18911 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13162 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8692 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46213 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18667 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13483 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78363 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 283 | 0% | -$5,506.90 | -58% | — |
| Sell at 2¢ | 3273 | 4% | -$8,295.92 | -88% | 47 sec |
| Sell at 3¢ | 2193 | 3% | -$8,291.63 | -88% | 49 sec |
| Sell at 5¢ | 1473 | 2% | -$8,161.45 | -86% | 63 sec |
| Sell at 10¢ | 889 | 1% | -$7,870.31 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,270.72 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,604.40 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4261 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25572 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19329 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29188 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5167 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5157 | 17 | 5% | 2% | -57% | -89% | -87% |
| SOL | 5151 | 21 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5145 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5140 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5137 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5106 | 25 | 5% | 2% | -32% | -86% | -88% |
| XRP | 5106 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5104 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2730 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2718 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2668 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2424 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2376 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2332 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2286 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2276 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2262 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2196 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1869 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1758 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1383 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 636 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 621 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 602 | 3 | 3% | 2% | -53% | -94% | -95% |
| 2YRRATE | 580 | 4 | 3% | 2% | -36% | -62% | -61% |
| INX | 218 | 1 | 3% | 1% | -57% | -94% | -96% |
| USDMXN | 215 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39801 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38562 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6389 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7071 | 29 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 11113 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14760 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6865 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18107 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19105 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,220 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/11 12:29:57 PM | WTI | UP | 2 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/11 12:29:57 PM | INX | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:29:41 PM | EURUSD | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:29:41 PM | NATGAS | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:29:25 PM | 10YRRATE | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:29:25 PM | USDMXN | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:29:25 PM | GBPUSD | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:27:30 PM | BRENT | UP | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:26:39 PM | USDCAD | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:26:23 PM | 2YRRATE | UP | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:26:23 PM | PLATINUM | UP | 3.6 min | — | 22¢ | ❌ Lost | -$0.15 |
| 12/11 12:26:23 PM | 5YRRATE | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:26:23 PM | 30YRRATE | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:26:07 PM | GOLD | UP | 3.9 min | — | 25¢ | ❌ Lost | -$0.15 |
| 12/11 12:26:07 PM | PALLADIUM | UP | 3.9 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/11 12:25:48 PM | COPPER | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:25:48 PM | BTC | UP | 4.2 min | -0.430% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:25:16 PM | DOGE | UP | 4.7 min | -0.394% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:24:44 PM | ZEC | UP | 5.2 min | -0.699% | 2¢ | ❌ Lost | -$0.15 |
| 12/11 12:24:44 PM | SILVER | UP | 5.2 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/11 12:24:44 PM | XRP | UP | 5.2 min | -0.455% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:23:38 PM | BNB | UP | 6.3 min | -0.409% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:23:38 PM | SOL | UP | 6.3 min | -0.706% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:23:38 PM | HYPE | UP | 6.3 min | -0.782% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:23:38 PM | NEAR | UP | 6.3 min | -1.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:23:38 PM | ETH | UP | 6.3 min | -0.438% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:31 PM | AUDUSD | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:31 PM | SOL | UP | 28 sec | -0.038% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:31 PM | NEAR | DOWN | 28 sec | -0.043% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 12:14:31 PM | NATGAS | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
