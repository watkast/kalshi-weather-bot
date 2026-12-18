# 15-Minute 1¢ Study

*Updated Thu Dec 17, 9:19 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5807 finished bets | 1% | $185.15 | +30% | +3.19¢ | $92.70 / $92.45 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5537 | $100.85 | +17% |
| Volatility model ≥ 2%, hold to the close | 10941 | -$49.70 | -4% |
| Momentum model ≥ 2%, hold to the close | 9116 | -$76.55 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82854 | 82774 | 303 (0%) | 1.07% | -$5,757.30 (-58%) | Hold to the close: -$5,757.30 (-58%) |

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
| Volatility model | 48308 | 4.5% | 0.4% (193) | -648% | ❌ Worse |
| Momentum model | 48308 | 4.4% | 0.4% (193) | -671% | ❌ Worse |
| Mean-reversion model | 48308 | 7.9% | 0.4% (193) | -794% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48308 | 193 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10941 | 89 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5807 | 58 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3352 | 36 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9116 | 68 | -7% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5537 | 49 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3605 | 32 | +30% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19864 | 126 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13836 | 104 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9122 | 75 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48520 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19725 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14529 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82774 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 303 | 0% | -$5,757.30 | -58% | — |
| Sell at 2¢ | 3498 | 4% | -$8,739.82 | -87% | 47 sec |
| Sell at 3¢ | 2338 | 3% | -$8,737.48 | -87% | 49 sec |
| Sell at 5¢ | 1569 | 2% | -$8,601.45 | -86% | 63 sec |
| Sell at 10¢ | 941 | 1% | -$8,290.59 | -83% | 65 sec |
| Sell at 25¢ | 507 | 1% | -$7,663.13 | -77% | 80 sec |
| Sell at 50¢ | 319 | 0% | -$6,950.05 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4637 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27020 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20276 | 71 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30828 | 79 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5425 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5418 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5409 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5402 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5397 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5391 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5364 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5357 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5357 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2870 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2863 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2819 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2551 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2501 | 7 | 3% | 1% | -74% | -92% | -91% |
| GBPUSD | 2475 | 10 | 3% | 1% | -62% | -95% | -95% |
| COPPER | 2415 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2400 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2388 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2318 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2012 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1893 | 4 | 3% | 1% | -80% | -90% | -90% |
| BRENT | 1501 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 689 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 685 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 664 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 622 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 331 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41926 | 163 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40848 | 140 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6631 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7373 | 32 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 11679 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15640 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7182 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 22942 | 61 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,254 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 9:14:47 PM | HYPE | DOWN | 12 sec | +0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:14:47 PM | SILVER | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:47 PM | PLATINUM | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:47 PM | ZEC | DOWN | 12 sec | +0.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:31 PM | NATGAS | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:31 PM | BNB | DOWN | 29 sec | -0.021% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:31 PM | NEAR | DOWN | 29 sec | +0.013% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:31 PM | COPPER | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:31 PM | WTI | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:11 PM | XRP | UP | 49 sec | -0.091% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:14:11 PM | GOLD | UP | 49 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:14:11 PM | DOGE | DOWN | 49 sec | +0.105% | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:13:24 PM | BTC | DOWN | 1.6 min | +0.118% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:13:24 PM | ETH | DOWN | 1.6 min | +0.128% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:13:07 PM | SOL | DOWN | 1.9 min | +0.251% | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:13:07 PM | AUDUSD | DOWN | 1.9 min | — | 23¢ | ❌ Lost | -$0.15 |
| 12/17 9:12:51 PM | USDJPY | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:59:44 PM | HYPE | UP | 15 sec | -0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:59:44 PM | NATGAS | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:59:44 PM | SOL | DOWN | 15 sec | +0.046% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:59:44 PM | WTI | DOWN | 15 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:59:11 PM | ZEC | UP | 49 sec | -0.175% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:58:55 PM | USDMXN | UP | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:58:55 PM | USDJPY | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 8:58:55 PM | NEAR | UP | 65 sec | -0.377% | 0¢ | ❌ Lost | $0.00 |
| 12/17 8:58:22 PM | DOGE | DOWN | 1.6 min | +0.015% | 2¢ | ❌ Lost | -$0.15 |
| 12/17 8:58:05 PM | PLATINUM | DOWN | 1.9 min | — | 11¢ | ❌ Lost | -$0.15 |
| 12/17 8:57:33 PM | ETH | DOWN | 2.4 min | +0.199% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:57:17 PM | BTC | DOWN | 2.7 min | +0.231% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 8:56:11 PM | BNB | DOWN | 3.8 min | +0.236% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
