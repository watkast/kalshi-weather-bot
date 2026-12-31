# 15-Minute 1¢ Study

*Updated Thu Dec 31, 6:11 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6860 finished bets | 1% | $140.70 | +19% | +2.05¢ | $120.90 / $19.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6479 | $72.90 | +11% |
| Momentum model ≥ 2%, hold to the close | 10651 | -$109.95 | -9% |
| Volatility model ≥ 2%, hold to the close | 12946 | -$120.80 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97879 | 97783 | 373 (0%) | 1.07% | -$6,553.45 (-56%) | Hold to the close: -$6,553.45 (-56%) |

*In play or awaiting result: 11. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 56962 | 4.5% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 56962 | 4.4% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 56962 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56962 | 231 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12946 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6860 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3965 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10651 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6479 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4201 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23554 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16465 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10868 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57221 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23152 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17410 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97783 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 373 | 0% | -$6,553.45 | -56% | — |
| Sell at 2¢ | 4250 | 4% | -$10,194.45 | -87% | 47 sec |
| Sell at 3¢ | 2851 | 3% | -$10,173.56 | -86% | 49 sec |
| Sell at 5¢ | 1888 | 2% | -$10,002.25 | -85% | 63 sec |
| Sell at 10¢ | 1116 | 1% | -$9,585.49 | -81% | 66 sec |
| Sell at 25¢ | 602 | 1% | -$8,830.83 | -75% | 81 sec |
| Sell at 50¢ | 383 | 0% | -$7,944.20 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5822 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 32209 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23545 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36191 | 97 | 1% | 0% | -60% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6389 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6383 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6378 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6369 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6366 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6362 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6329 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6327 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6318 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3362 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3298 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3236 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2967 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2894 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2868 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2813 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2792 | 8 | 2% | 1% | -73% | -80% | -80% |
| USDJPY | 2786 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2706 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2428 | 12 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 2283 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1978 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 842 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 806 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 804 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 721 | 4 | 3% | 2% | -48% | -69% | -68% |
| USDMXN | 616 | 2 | 2% | 1% | -70% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49419 | 206 | 5% | 2% | -51% | -87% | -86% |
| DOWN (bought NO) | 48364 | 167 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7604 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8610 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13893 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18801 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8251 | 34 | 7% | 3% | -57% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,608 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 6:10:45 AM | GBPUSD | UP | 4.2 min | — | — | In play | — |
| 12/31 6:10:45 AM | SILVER | UP | 4.2 min | — | — | In play | — |
| 12/31 6:10:45 AM | USDCAD | DOWN | 4.2 min | — | — | In play | — |
| 12/31 6:10:29 AM | AUDUSD | UP | 4.5 min | — | — | In play | — |
| 12/31 6:09:24 AM | NATGAS | UP | 5.6 min | — | — | In play | — |
| 12/31 5:59:46 AM | USDCAD | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:59:46 AM | WTI | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:59:24 AM | DOGE | DOWN | 35 sec | +0.048% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:59:24 AM | USDJPY | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:59:24 AM | ZEC | DOWN | 35 sec | +0.258% | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:59:08 AM | AUDUSD | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:59:08 AM | XRP | UP | 51 sec | -0.079% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:58:52 AM | BTC | UP | 67 sec | -0.092% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:58:52 AM | PALLADIUM | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:58:36 AM | ETH | UP | 83 sec | -0.116% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:58:36 AM | EURUSD | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:58:16 AM | 30YRRATE | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:58:16 AM | GBPUSD | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:58:00 AM | PLATINUM | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:57:44 AM | BRENT | UP | 2.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:57:44 AM | USDMXN | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:57:28 AM | 10YRRATE | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:57:28 AM | HYPE | UP | 2.5 min | -0.339% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:57:10 AM | 2YRRATE | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:57:10 AM | BNB | UP | 2.8 min | -0.189% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:57:10 AM | SILVER | DOWN | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:56:54 AM | 5YRRATE | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:56:03 AM | NEAR | DOWN | 4.0 min | +0.607% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:54:58 AM | SOL | DOWN | 5.0 min | +0.848% | 4¢ | ❌ Lost | -$0.15 |
| 12/31 5:44:57 AM | GBPUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
