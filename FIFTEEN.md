# 15-Minute 1¢ Study

*Updated Fri Dec 18, 12:05 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5857 finished bets | 1% | $208.20 | +33% | +3.55¢ | $90.00 / $118.20 |

*Expect about **72 buys a day** (~$10.78/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5583 | $124.65 | +21% |
| Volatility model ≥ 2%, hold to the close | 11044 | -$5.70 | -0% |
| Momentum model ≥ 2%, hold to the close | 9198 | -$29.10 | -3% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83862 | 83782 | 311 (0%) | 1.07% | -$5,764.85 (-57%) | Hold to the close: -$5,764.85 (-57%) |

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
| Volatility model | 48757 | 4.5% | 0.4% (198) | -639% | ❌ Worse |
| Momentum model | 48757 | 4.4% | 0.4% (198) | -662% | ❌ Worse |
| Mean-reversion model | 48757 | 7.9% | 0.4% (198) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48757 | 198 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11044 | 93 | -0% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5857 | 60 | +33% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3378 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9198 | 72 | -3% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5583 | 51 | +21% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3637 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20051 | 130 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13964 | 106 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9211 | 77 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48969 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20009 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14804 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83782 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 311 | 0% | -$5,764.85 | -57% | — |
| Sell at 2¢ | 3536 | 4% | -$8,849.49 | -87% | 47 sec |
| Sell at 3¢ | 2369 | 3% | -$8,844.94 | -87% | 49 sec |
| Sell at 5¢ | 1589 | 2% | -$8,708.00 | -86% | 63 sec |
| Sell at 10¢ | 953 | 1% | -$8,394.42 | -83% | 65 sec |
| Sell at 25¢ | 517 | 1% | -$7,749.58 | -77% | 80 sec |
| Sell at 50¢ | 326 | 0% | -$7,008.35 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4717 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27377 | 139 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 20477 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31198 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5474 | 26 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5468 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5457 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5452 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5449 | 24 | 7% | 3% | -44% | -82% | -82% |
| BNB | 5441 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5415 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5409 | 27 | 5% | 2% | -31% | -86% | -88% |
| NEAR | 5404 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2906 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2903 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2848 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2588 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2540 | 8 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2516 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2445 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2435 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2426 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2354 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2045 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1926 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1539 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 703 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 702 | 2 | 3% | 1% | -73% | -81% | -80% |
| 5YRRATE | 677 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 634 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 358 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 268 | 1 | 3% | 1% | -65% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42440 | 168 | 4% | 2% | -54% | -88% | -88% |
| DOWN (bought NO) | 41342 | 143 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6671 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7424 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11770 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15836 | 71 | 7% | 3% | -48% | -85% | -85% |
| Over 0.5% | 7253 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,224 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 11:59:54 AM | SILVER | DOWN | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:59:54 AM | 2YRRATE | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:54 AM | INX | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:54 AM | COPPER | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:38 AM | SOL | UP | 22 sec | -0.019% | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:59:38 AM | GOLD | UP | 22 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:38 AM | HYPE | UP | 22 sec | -0.127% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:38 AM | WTI | DOWN | 22 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:59:38 AM | BRENT | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:22 AM | GBPUSD | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:22 AM | NATGAS | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:22 AM | NEAR | UP | 38 sec | -0.145% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 11:59:22 AM | DOGE | UP | 38 sec | -0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:57:45 AM | PALLADIUM | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:57:29 AM | USDMXN | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:57:13 AM | XRP | UP | 2.8 min | -0.285% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 11:56:41 AM | BTC | UP | 3.3 min | -0.329% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 11:56:24 AM | ZEC | UP | 3.6 min | -0.650% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:55:36 AM | ETH | UP | 4.4 min | -0.440% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 11:55:36 AM | USDJPY | DOWN | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:55:36 AM | BNB | UP | 4.4 min | -0.391% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:59:46 AM | AUDUSD | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:59:46 AM | COPPER | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:59:46 AM | PLATINUM | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:59:39 AM | BNB | UP | 20 sec | -0.158% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:59:39 AM | XRP | UP | 20 sec | -0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:59:33 AM | PALLADIUM | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:59:25 AM | ZEC | DOWN | 35 sec | +0.088% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:59:17 AM | HYPE | DOWN | 42 sec | +0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:59:17 AM | NEAR | DOWN | 42 sec | +0.288% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
