# 15-Minute 1¢ Study

*Updated Thu Dec 17, 1:37 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5778 finished bets | 1% | $174.90 | +28% | +3.03¢ | $94.05 / $80.85 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5510 | $90.15 | +15% |
| Volatility model ≥ 2%, hold to the close | 10886 | -$56.65 | -4% |
| Momentum model ≥ 2%, hold to the close | 9064 | -$83.80 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82314 | 82234 | 300 (0%) | 1.07% | -$5,733.15 (-58%) | Hold to the close: -$5,733.15 (-58%) |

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
| Volatility model | 48033 | 4.5% | 0.4% (192) | -649% | ❌ Worse |
| Momentum model | 48033 | 4.4% | 0.4% (192) | -672% | ❌ Worse |
| Mean-reversion model | 48033 | 7.9% | 0.4% (192) | -794% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48033 | 192 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10886 | 88 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5778 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3333 | 35 | +58% | -64% | -62% | -59% |
| Momentum model ≥ 2% | 9064 | 67 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5510 | 48 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3588 | 32 | +30% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19747 | 125 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13754 | 103 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9069 | 74 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48245 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19587 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14402 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82234 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 300 | 0% | -$5,733.15 | -58% | — |
| Sell at 2¢ | 3465 | 4% | -$8,696.25 | -88% | 47 sec |
| Sell at 3¢ | 2323 | 3% | -$8,691.18 | -87% | 49 sec |
| Sell at 5¢ | 1559 | 2% | -$8,555.80 | -86% | 63 sec |
| Sell at 10¢ | 936 | 1% | -$8,244.99 | -83% | 65 sec |
| Sell at 25¢ | 505 | 1% | -$7,617.60 | -77% | 80 sec |
| Sell at 50¢ | 318 | 0% | -$6,918.65 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4578 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26846 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20187 | 71 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 30610 | 76 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5394 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5388 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5378 | 22 | 5% | 2% | -46% | -86% | -87% |
| DOGE | 5372 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5366 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5362 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5333 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5326 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5326 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2849 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2844 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2799 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2536 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2482 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2460 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2399 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2378 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2368 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2304 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1992 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1870 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1488 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 687 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 682 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 661 | 3 | 3% | 2% | -58% | -94% | -95% |
| 2YRRATE | 619 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 316 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 255 | 1 | 3% | 1% | -63% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41620 | 162 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40614 | 138 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6601 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7342 | 31 | 3% | 1% | -30% | -89% | -89% |
| 0.1–0.2% | 11622 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15549 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7116 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19859 | 93 | 4% | 2% | -45% | -86% | -86% |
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
| 12/17 1:29:53 PM | ETH | UP | 6 sec | -0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:29:53 PM | GOLD | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:37 PM | USDMXN | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:37 PM | DOGE | UP | 22 sec | -0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:29:37 PM | HYPE | DOWN | 22 sec | +0.041% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:21 PM | ZEC | UP | 38 sec | -0.273% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:29:21 PM | USDCAD | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:05 PM | PLATINUM | UP | 55 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:05 PM | 30YRRATE | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:05 PM | EURUSD | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:05 PM | PALLADIUM | UP | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:05 PM | DOGE | DOWN | 55 sec | +0.097% | 100¢ | ✅ Won | $13.85 |
| 12/17 1:28:44 PM | 2YRRATE | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:28:44 PM | ETH | DOWN | 76 sec | +0.091% | 100¢ | ✅ Won | $13.85 |
| 12/17 1:28:28 PM | 5YRRATE | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:28:12 PM | NEAR | DOWN | 1.8 min | +0.323% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:28:12 PM | 10YRRATE | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:27:57 PM | SILVER | UP | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:25:16 PM | SOL | DOWN | 4.7 min | +0.362% | 11¢ | ❌ Lost | -$0.15 |
| 12/17 1:24:24 PM | BTC | DOWN | 5.6 min | +0.565% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:24:09 PM | BNB | DOWN | 5.8 min | +0.290% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:23:50 PM | XRP | DOWN | 6.2 min | +0.678% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:14:59 PM | AUDUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:14:42 PM | INX | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:14:42 PM | SILVER | UP | 17 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:14:42 PM | USDCAD | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:14:24 PM | DOGE | UP | 36 sec | -0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:14:24 PM | BTC | UP | 36 sec | -0.054% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:14:08 PM | NATGAS | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:13:52 PM | ETH | DOWN | 68 sec | +0.156% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
