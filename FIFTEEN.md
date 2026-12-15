# 15-Minute 1¢ Study

*Updated Mon Dec 14, 11:37 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5674 finished bets | 1% | $185.40 | +30% | +3.27¢ | $70.85 / $114.55 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5405 | $87.10 | +15% |
| Volatility model ≥ 2%, hold to the close | 10672 | -$60.20 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5674 | -$73.85 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79799 | 79729 | 286 (0%) | 1.07% | -$5,619.70 (-58%) | Hold to the close: -$5,619.70 (-58%) |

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
| Volatility model | 46960 | 4.5% | 0.4% (182) | -665% | ❌ Worse |
| Momentum model | 46960 | 4.4% | 0.4% (182) | -688% | ❌ Worse |
| Mean-reversion model | 46960 | 7.9% | 0.4% (182) | -813% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46960 | 182 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10672 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5674 | 57 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3277 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8876 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5405 | 47 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3518 | 31 | +29% | -66% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19297 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13436 | 100 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8863 | 73 | -6% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47172 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18877 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13680 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79729 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 286 | 0% | -$5,619.70 | -58% | — |
| Sell at 2¢ | 3343 | 4% | -$8,418.52 | -87% | 47 sec |
| Sell at 3¢ | 2233 | 3% | -$8,416.83 | -87% | 49 sec |
| Sell at 5¢ | 1503 | 2% | -$8,282.75 | -86% | 63 sec |
| Sell at 10¢ | 903 | 1% | -$7,992.77 | -83% | 65 sec |
| Sell at 25¢ | 484 | 1% | -$7,391.66 | -77% | 80 sec |
| Sell at 50¢ | 304 | 0% | -$6,731.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4354 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26031 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19661 | 66 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 29670 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5273 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5268 | 17 | 5% | 2% | -58% | -89% | -88% |
| SOL | 5257 | 21 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 5250 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5247 | 21 | 7% | 3% | -49% | -82% | -82% |
| BNB | 5245 | 23 | 5% | 2% | -43% | -86% | -86% |
| XRP | 5213 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5211 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5208 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2759 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2747 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2697 | 11 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2451 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2402 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2363 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2311 | 7 | 2% | 1% | -72% | -80% | -80% |
| USDJPY | 2296 | 6 | 2% | 1% | -76% | -96% | -96% |
| NATGAS | 2283 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2222 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1896 | 8 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1782 | 2 | 3% | 1% | -90% | -95% | -95% |
| BRENT | 1407 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 644 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 637 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 617 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 585 | 4 | 3% | 2% | -36% | -62% | -61% |
| USDMXN | 236 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40480 | 152 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39249 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6516 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7231 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11389 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15099 | 62 | 7% | 3% | -53% | -85% | -85% |
| Over 0.5% | 6922 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20035 | 61 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21970 | 57 | 4% | 2% | -70% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,307 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/14 11:29:58 PM | USDJPY | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:29:58 PM | AUDUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:29:58 PM | GOLD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:29:28 PM | COPPER | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:29:28 PM | NATGAS | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:29:10 PM | SILVER | UP | 50 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:28:54 PM | PLATINUM | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:28:54 PM | PALLADIUM | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:28:23 PM | WTI | UP | 1.6 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/14 11:27:18 PM | XRP | UP | 2.7 min | -0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:27:18 PM | ZEC | UP | 2.7 min | -0.462% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:26:30 PM | DOGE | UP | 3.5 min | -0.367% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:26:30 PM | SOL | UP | 3.5 min | -0.309% | 3¢ | ❌ Lost | -$0.15 |
| 12/14 11:26:14 PM | HYPE | UP | 3.8 min | -0.532% | 1¢ | ❌ Lost | $0.00 |
| 12/14 11:26:14 PM | BRENT | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:26:14 PM | BNB | UP | 3.8 min | -0.432% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:25:41 PM | BTC | UP | 4.3 min | -0.545% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:25:25 PM | ETH | UP | 4.6 min | -0.363% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:14:30 PM | SOL | DOWN | 29 sec | +0.118% | 0¢ | ❌ Lost | $0.00 |
| 12/14 11:14:30 PM | PALLADIUM | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:14:30 PM | GOLD | UP | 29 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:14:14 PM | ZEC | DOWN | 46 sec | +0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:13:41 PM | NATGAS | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/14 11:13:09 PM | HYPE | DOWN | 1.9 min | +0.353% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:12:36 PM | BTC | UP | 2.4 min | -0.283% | 2¢ | ❌ Lost | -$0.15 |
| 12/14 11:11:45 PM | ETH | UP | 3.2 min | -0.242% | 30¢ | ❌ Lost | -$0.15 |
| 12/14 11:11:45 PM | WTI | UP | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:11:29 PM | XRP | UP | 3.5 min | -0.325% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:11:13 PM | BNB | UP | 3.8 min | -0.557% | 1¢ | ❌ Lost | -$0.15 |
| 12/14 11:10:58 PM | DOGE | UP | 4.0 min | -0.484% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
