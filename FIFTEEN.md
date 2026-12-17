# 15-Minute 1¢ Study

*Updated Thu Dec 17, 3:34 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5784 finished bets | 1% | $188.00 | +30% | +3.25¢ | $93.75 / $94.25 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5516 | $103.25 | +18% |
| Volatility model ≥ 2%, hold to the close | 10898 | -$44.30 | -3% |
| Momentum model ≥ 2%, hold to the close | 9074 | -$71.30 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82459 | 82379 | 302 (0%) | 1.07% | -$5,723.30 (-58%) | Hold to the close: -$5,723.30 (-58%) |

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
| Volatility model | 48106 | 4.5% | 0.4% (193) | -647% | ❌ Worse |
| Momentum model | 48106 | 4.4% | 0.4% (193) | -670% | ❌ Worse |
| Mean-reversion model | 48106 | 7.9% | 0.4% (193) | -791% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48106 | 193 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10898 | 89 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5784 | 58 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3337 | 36 | +62% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9074 | 68 | -7% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5516 | 49 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3590 | 32 | +30% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19776 | 126 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13775 | 104 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9084 | 75 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48318 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19619 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14442 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82379 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 302 | 0% | -$5,723.30 | -58% | — |
| Sell at 2¢ | 3474 | 4% | -$8,698.06 | -87% | 47 sec |
| Sell at 3¢ | 2327 | 3% | -$8,693.77 | -87% | 49 sec |
| Sell at 5¢ | 1562 | 2% | -$8,558.00 | -86% | 63 sec |
| Sell at 10¢ | 938 | 1% | -$8,246.52 | -83% | 65 sec |
| Sell at 25¢ | 506 | 1% | -$7,618.44 | -77% | 80 sec |
| Sell at 50¢ | 319 | 0% | -$6,916.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4588 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26894 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20209 | 71 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30675 | 78 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5402 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5396 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5386 | 22 | 5% | 2% | -46% | -86% | -87% |
| DOGE | 5380 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5374 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5370 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5342 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5334 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5334 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2854 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2848 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2804 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2541 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2486 | 7 | 3% | 1% | -74% | -92% | -91% |
| GBPUSD | 2465 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2402 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2381 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2371 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2307 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1996 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1877 | 4 | 3% | 1% | -80% | -90% | -90% |
| BRENT | 1492 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 689 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 685 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 664 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 622 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 320 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41711 | 163 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40668 | 139 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6609 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7353 | 32 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 11635 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15575 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7131 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20004 | 95 | 4% | 2% | -44% | -85% | -85% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,249 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 3:29:37 PM | USDCAD | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:29:18 PM | NEAR | UP | 41 sec | -0.464% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:29:18 PM | EURUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:27:05 PM | GBPUSD | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:25:28 PM | HYPE | UP | 4.5 min | -0.576% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:25:12 PM | ZEC | UP | 4.8 min | -0.877% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:25:12 PM | BTC | UP | 4.8 min | -0.462% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:23:12 PM | XRP | UP | 6.8 min | -0.733% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:23:12 PM | BNB | UP | 6.8 min | -0.531% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:22:35 PM | SOL | UP | 7.4 min | -0.789% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:22:19 PM | DOGE | UP | 7.7 min | -0.772% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:22:03 PM | ETH | UP | 8.0 min | -0.908% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:14:58 PM | USDCAD | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:14:58 PM | AUDUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:14:42 PM | NEAR | UP | 17 sec | -0.056% | 0¢ | ❌ Lost | $0.00 |
| 12/17 3:14:42 PM | ZEC | UP | 17 sec | +0.033% | 5¢ | ❌ Lost | -$0.15 |
| 12/17 3:14:42 PM | HYPE | DOWN | 17 sec | +0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/17 3:14:26 PM | DOGE | UP | 33 sec | -0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/17 3:12:18 PM | XRP | UP | 2.7 min | -0.270% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:11:46 PM | ETH | UP | 3.2 min | -0.259% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:11:30 PM | BNB | UP | 3.5 min | -0.220% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:11:11 PM | SOL | UP | 3.8 min | -0.313% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:10:55 PM | BTC | UP | 4.1 min | -0.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:10:23 PM | GBPUSD | UP | 4.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 2:59:55 PM | ZEC | DOWN | 5 sec | +0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/17 2:59:55 PM | BRENT | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 2:59:39 PM | WTI | DOWN | 21 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 2:59:39 PM | HYPE | DOWN | 21 sec | +0.006% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 2:59:39 PM | SILVER | DOWN | 21 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 2:59:24 PM | GOLD | DOWN | 35 sec | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
