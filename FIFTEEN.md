# 15-Minute 1¢ Study

*Updated Thu Dec 17, 4:06 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5788 finished bets | 1% | $187.40 | +30% | +3.24¢ | $93.75 / $93.65 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5520 | $102.65 | +18% |
| Volatility model ≥ 2%, hold to the close | 10904 | -$45.05 | -3% |
| Momentum model ≥ 2%, hold to the close | 9081 | -$72.35 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82482 | 82402 | 302 (0%) | 1.07% | -$5,726.15 (-58%) | Hold to the close: -$5,726.15 (-58%) |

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
| Volatility model | 48124 | 4.5% | 0.4% (193) | -647% | ❌ Worse |
| Momentum model | 48124 | 4.4% | 0.4% (193) | -670% | ❌ Worse |
| Mean-reversion model | 48124 | 7.9% | 0.4% (193) | -792% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48124 | 193 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10904 | 89 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5788 | 58 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3341 | 36 | +62% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9081 | 68 | -7% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5520 | 49 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3593 | 32 | +30% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19786 | 126 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13780 | 104 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9087 | 75 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48336 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19619 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14447 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82402 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 302 | 0% | -$5,726.15 | -58% | — |
| Sell at 2¢ | 3475 | 4% | -$8,700.65 | -87% | 47 sec |
| Sell at 3¢ | 2328 | 3% | -$8,696.23 | -87% | 49 sec |
| Sell at 5¢ | 1563 | 2% | -$8,560.20 | -86% | 63 sec |
| Sell at 10¢ | 938 | 1% | -$8,249.37 | -83% | 65 sec |
| Sell at 25¢ | 506 | 1% | -$7,621.29 | -77% | 80 sec |
| Sell at 50¢ | 319 | 0% | -$6,918.90 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4588 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26899 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20216 | 71 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30686 | 78 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5404 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5398 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5388 | 22 | 5% | 2% | -46% | -86% | -87% |
| DOGE | 5382 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5376 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5372 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5344 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5336 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5336 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2854 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2848 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2804 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2541 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2487 | 7 | 3% | 1% | -74% | -92% | -91% |
| GBPUSD | 2465 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2402 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2383 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2371 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2307 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1997 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1878 | 4 | 3% | 1% | -80% | -90% | -90% |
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
| UP (bought YES) | 41720 | 163 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40682 | 139 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6612 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7357 | 32 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 11641 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15579 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7132 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20027 | 95 | 4% | 2% | -44% | -86% | -85% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 3:59:45 PM | NEAR | UP | 14 sec | -0.109% | 0¢ | ❌ Lost | $0.00 |
| 12/17 3:59:45 PM | EURUSD | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:59:45 PM | DOGE | UP | 14 sec | +0.004% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:59:45 PM | USDJPY | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:59:09 PM | ETH | UP | 51 sec | -0.158% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:59:09 PM | SOL | DOWN | 51 sec | +0.072% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:58:53 PM | HYPE | DOWN | 67 sec | +0.155% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:58:38 PM | BTC | UP | 81 sec | -0.175% | 0¢ | ❌ Lost | $0.00 |
| 12/17 3:58:20 PM | BNB | UP | 1.7 min | -0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:56:25 PM | ZEC | UP | 3.6 min | -0.648% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:56:25 PM | XRP | DOWN | 3.6 min | +0.285% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:44:38 PM | AUDUSD | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:44:38 PM | DOGE | DOWN | 22 sec | -0.013% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:44:19 PM | ZEC | DOWN | 40 sec | +0.040% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:44:19 PM | XRP | DOWN | 40 sec | +0.065% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:44:03 PM | SOL | DOWN | 56 sec | +0.130% | 0¢ | ❌ Lost | $0.00 |
| 12/17 3:43:31 PM | NEAR | DOWN | 89 sec | +0.270% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:43:31 PM | ETH | DOWN | 89 sec | +0.096% | 6¢ | ❌ Lost | -$0.15 |
| 12/17 3:43:31 PM | BNB | DOWN | 89 sec | +0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/17 3:43:12 PM | USDJPY | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:41:49 PM | USDCAD | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:41:17 PM | BTC | DOWN | 3.7 min | +0.340% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:40:57 PM | HYPE | DOWN | 4.0 min | +0.458% | 2¢ | ❌ Lost | -$0.15 |
| 12/17 3:29:37 PM | USDCAD | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:29:18 PM | NEAR | UP | 41 sec | -0.464% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:29:18 PM | EURUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:27:05 PM | GBPUSD | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 3:25:28 PM | HYPE | UP | 4.5 min | -0.576% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:25:12 PM | ZEC | UP | 4.8 min | -0.877% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 3:25:12 PM | BTC | UP | 4.8 min | -0.462% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
