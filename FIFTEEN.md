# 15-Minute 1¢ Study

*Updated Thu Dec 17, 10:54 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5808 finished bets | 1% | $185.00 | +30% | +3.19¢ | $92.70 / $92.30 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5539 | $100.55 | +17% |
| Volatility model ≥ 2%, hold to the close | 10946 | -$50.45 | -4% |
| Momentum model ≥ 2%, hold to the close | 9123 | -$77.60 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82961 | 82881 | 303 (0%) | 1.07% | -$5,770.80 (-58%) | Hold to the close: -$5,770.80 (-58%) |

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
| Volatility model | 48361 | 4.5% | 0.4% (193) | -648% | ❌ Worse |
| Momentum model | 48361 | 4.4% | 0.4% (193) | -670% | ❌ Worse |
| Mean-reversion model | 48361 | 7.9% | 0.4% (193) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48361 | 193 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10946 | 89 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5808 | 58 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3353 | 36 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9123 | 68 | -8% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5539 | 49 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3606 | 32 | +29% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19885 | 126 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13849 | 104 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9130 | 75 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48573 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19755 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14553 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82881 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 303 | 0% | -$5,770.80 | -58% | — |
| Sell at 2¢ | 3499 | 4% | -$8,753.06 | -87% | 47 sec |
| Sell at 3¢ | 2338 | 3% | -$8,750.98 | -87% | 49 sec |
| Sell at 5¢ | 1569 | 2% | -$8,614.95 | -86% | 63 sec |
| Sell at 10¢ | 941 | 1% | -$8,304.09 | -83% | 65 sec |
| Sell at 25¢ | 507 | 1% | -$7,676.63 | -77% | 80 sec |
| Sell at 50¢ | 319 | 0% | -$6,963.55 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4649 | 19 | 10% | 4% | -61% | -82% | -84% |
| 2–5 min | 27050 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20299 | 71 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30870 | 79 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5431 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5424 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5415 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5408 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5403 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5396 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5370 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5363 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5363 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2872 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2867 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2820 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2556 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2506 | 7 | 3% | 1% | -74% | -92% | -91% |
| GBPUSD | 2481 | 10 | 3% | 1% | -62% | -95% | -95% |
| COPPER | 2420 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2404 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2391 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2323 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2015 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1897 | 4 | 3% | 1% | -80% | -90% | -90% |
| BRENT | 1506 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 689 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 685 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 664 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 622 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 333 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41990 | 163 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40891 | 140 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6637 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7378 | 32 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 11696 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15658 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7189 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23049 | 61 | 4% | 2% | -69% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,255 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 10:44:54 PM | PALLADIUM | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:44:54 PM | COPPER | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:44:38 PM | USDJPY | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:42:15 PM | XRP | DOWN | 2.7 min | +0.251% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:41:10 PM | EURUSD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:40:20 PM | GBPUSD | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:40:20 PM | NEAR | DOWN | 4.7 min | +0.559% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:40:04 PM | USDCAD | UP | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:40:04 PM | WTI | DOWN | 4.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:39:45 PM | BRENT | DOWN | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:39:13 PM | AUDUSD | DOWN | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:39:13 PM | BNB | DOWN | 5.8 min | +0.368% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:38:57 PM | BTC | DOWN | 6.0 min | +0.630% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:37:49 PM | HYPE | DOWN | 7.2 min | +0.638% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:37:29 PM | SOL | DOWN | 7.5 min | +0.497% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:37:13 PM | DOGE | DOWN | 7.8 min | +0.445% | 2¢ | ❌ Lost | -$0.15 |
| 12/17 10:36:57 PM | ZEC | DOWN | 8.1 min | +0.913% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:36:42 PM | ETH | DOWN | 8.3 min | +0.775% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 10:29:59 PM | BRENT | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:29:59 PM | PLATINUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:29:59 PM | SILVER | UP | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:29:43 PM | GBPUSD | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:29:43 PM | BTC | UP | 17 sec | -0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:29:43 PM | COPPER | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:29:43 PM | NATGAS | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:29:43 PM | USDCAD | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 10:29:43 PM | DOGE | UP | 17 sec | -0.037% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:29:43 PM | ETH | UP | 17 sec | -0.098% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:29:26 PM | BNB | UP | 33 sec | -0.127% | 0¢ | ❌ Lost | $0.00 |
| 12/17 10:28:53 PM | PALLADIUM | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
