# 15-Minute 1¢ Study

*Updated Thu Dec 17, 1:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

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
| 82337 | 82257 | 300 (0%) | 1.07% | -$5,735.85 (-58%) | Hold to the close: -$5,735.85 (-58%) |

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
| Volatility model | 48042 | 4.5% | 0.4% (192) | -649% | ❌ Worse |
| Momentum model | 48042 | 4.4% | 0.4% (192) | -672% | ❌ Worse |
| Mean-reversion model | 48042 | 7.9% | 0.4% (192) | -794% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48042 | 192 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10886 | 88 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5778 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3333 | 35 | +58% | -64% | -62% | -59% |
| Momentum model ≥ 2% | 9064 | 67 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5510 | 48 | +15% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3588 | 32 | +30% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19748 | 125 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13755 | 103 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9070 | 74 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48254 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19592 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14411 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82257 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 300 | 0% | -$5,735.85 | -58% | — |
| Sell at 2¢ | 3467 | 4% | -$8,698.43 | -88% | 47 sec |
| Sell at 3¢ | 2324 | 3% | -$8,693.49 | -87% | 49 sec |
| Sell at 5¢ | 1560 | 2% | -$8,557.85 | -86% | 63 sec |
| Sell at 10¢ | 936 | 1% | -$8,247.69 | -83% | 65 sec |
| Sell at 25¢ | 505 | 1% | -$7,620.30 | -77% | 80 sec |
| Sell at 50¢ | 318 | 0% | -$6,921.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4578 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26851 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20192 | 71 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 30623 | 76 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5395 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5389 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5379 | 22 | 5% | 2% | -46% | -86% | -87% |
| DOGE | 5373 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5367 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5363 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5334 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5327 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5327 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2850 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2845 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2800 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2537 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2483 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2460 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2399 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2379 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2368 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2304 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1993 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1871 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1489 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 687 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 683 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 662 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 620 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 317 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 256 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41632 | 162 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40625 | 138 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6602 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7345 | 31 | 3% | 1% | -30% | -89% | -89% |
| 0.1–0.2% | 11623 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15552 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7117 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19882 | 93 | 4% | 2% | -45% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,248 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 1:44:55 PM | AUDUSD | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:55 PM | NEAR | DOWN | 5 sec | +0.095% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:44:55 PM | SOL | DOWN | 5 sec | +0.037% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:44:55 PM | 5YRRATE | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:55 PM | EURUSD | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:55 PM | WTI | UP | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:44:55 PM | BRENT | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:39 PM | 2YRRATE | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:39 PM | USDCAD | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:23 PM | BNB | UP | 37 sec | -0.076% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:44:23 PM | ETH | UP | 37 sec | -0.117% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:23 PM | DOGE | UP | 37 sec | -0.055% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:44:07 PM | 30YRRATE | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:43:46 PM | HYPE | UP | 74 sec | -0.236% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:43:14 PM | ZEC | DOWN | 1.8 min | +0.391% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:43:14 PM | INX | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:43:14 PM | SILVER | DOWN | 1.8 min | — | 6¢ | ❌ Lost | -$0.15 |
| 12/17 1:43:14 PM | GOLD | DOWN | 1.8 min | — | 1¢ | ❌ Lost | $0.00 |
| 12/17 1:42:41 PM | BTC | DOWN | 2.3 min | +0.243% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:42:25 PM | USDJPY | UP | 2.6 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/17 1:40:46 PM | USDMXN | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:40:26 PM | PLATINUM | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:40:10 PM | XRP | DOWN | 4.8 min | +0.573% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:53 PM | ETH | UP | 6 sec | -0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:29:53 PM | GOLD | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:37 PM | USDMXN | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:37 PM | DOGE | UP | 22 sec | -0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:29:37 PM | HYPE | DOWN | 22 sec | +0.041% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 1:29:21 PM | ZEC | UP | 38 sec | -0.273% | 0¢ | ❌ Lost | $0.00 |
| 12/17 1:29:21 PM | USDCAD | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
