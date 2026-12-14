# 15-Minute 1¢ Study

*Updated Mon Dec 14, 4:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5671 finished bets | 1% | $185.85 | +30% | +3.28¢ | $71.00 / $114.85 |

*Expect about **73 buys a day** (~$11.02/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5401 | $87.70 | +15% |
| Volatility model ≥ 2%, hold to the close | 10664 | -$59.15 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5671 | -$73.40 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79681 | 79611 | 286 (0%) | 1.07% | -$5,604.70 (-58%) | Hold to the close: -$5,604.70 (-58%) |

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
| Volatility model | 46905 | 4.5% | 0.4% (182) | -665% | ❌ Worse |
| Momentum model | 46905 | 4.4% | 0.4% (182) | -688% | ❌ Worse |
| Mean-reversion model | 46905 | 7.9% | 0.4% (182) | -812% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46905 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10664 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5671 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3275 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8867 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5401 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3515 | 31 | +29% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19273 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13422 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8853 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47117 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18840 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13654 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79611 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,604.70 | -58% | — |
| Sell at 2¢ | 3334 | 4% | -$8,405.86 | -87% | 47 sec |
| Sell at 3¢ | 2227 | 3% | -$8,404.17 | -87% | 49 sec |
| Sell at 5¢ | 1498 | 2% | -$8,271.00 | -86% | 63 sec |
| Sell at 10¢ | 900 | 1% | -$7,981.70 | -83% | 65 sec |
| Sell at 25¢ | 482 | 1% | -$7,383.28 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,716.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4344 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 25988 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19637 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29629 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5266 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5261 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5251 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5245 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5240 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5239 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5207 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5204 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5204 | 25 | 5% | 2% | -34% | -86% | -87% |
| WTI | 2753 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2742 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2693 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2447 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2398 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2358 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2306 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2292 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2279 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2218 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1890 | 8 | 2% | 1% | -60% | -91% | -91% |
| USDCAD | 1778 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1402 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 644 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 637 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 617 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 585 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 233 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40414 | 152 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39197 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6513 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7225 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11380 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15069 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6915 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20027 | 61 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21860 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,306 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/14 4:44:42 AM | 30YRRATE | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:44:27 AM | AUDUSD | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:44:27 AM | 5YRRATE | DOWN | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:44:08 AM | PALLADIUM | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:44:08 AM | 10YRRATE | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:44:08 AM | WTI | DOWN | 51 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/14 4:43:52 AM | USDCAD | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:43:52 AM | EURUSD | UP | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:43:52 AM | GBPUSD | UP | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:43:36 AM | GOLD | DOWN | 83 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 4:43:21 AM | BNB | UP | 1.6 min | -0.258% | 0¢ | ❌ Lost | $0.00 |
| 12/14 4:43:21 AM | BRENT | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:43:21 AM | SOL | UP | 1.6 min | -0.406% | 0¢ | ❌ Lost | $0.00 |
| 12/14 4:43:21 AM | XRP | UP | 1.6 min | -0.361% | 0¢ | ❌ Lost | $0.00 |
| 12/14 4:43:21 AM | ETH | UP | 1.6 min | -0.452% | 0¢ | ❌ Lost | $0.00 |
| 12/14 4:43:21 AM | BTC | UP | 1.6 min | -0.314% | 0¢ | ❌ Lost | $0.00 |
| 12/14 4:43:21 AM | DOGE | UP | 1.6 min | -0.421% | 0¢ | ❌ Lost | $0.00 |
| 12/14 4:42:35 AM | NEAR | UP | 2.4 min | -0.551% | 0¢ | ❌ Lost | $0.00 |
| 12/14 4:42:35 AM | NATGAS | DOWN | 2.4 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/14 4:42:19 AM | USDJPY | UP | 2.7 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/14 4:42:19 AM | HYPE | UP | 2.7 min | -0.300% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 4:42:19 AM | ZEC | UP | 2.7 min | -0.417% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 4:40:39 AM | SILVER | DOWN | 4.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 4:40:23 AM | PLATINUM | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:29:32 AM | BRENT | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:29:15 AM | PLATINUM | DOWN | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:28:57 AM | COPPER | DOWN | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 4:27:53 AM | SOL | DOWN | 2.1 min | +0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 4:27:37 AM | BTC | DOWN | 2.4 min | +0.184% | 4¢ | ❌ Lost | -$0.15 |
| 12/14 4:27:21 AM | HYPE | DOWN | 2.6 min | +0.340% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
