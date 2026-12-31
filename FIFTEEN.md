# 15-Minute 1¢ Study

*Updated Thu Dec 31, 6:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6862 finished bets | 1% | $140.55 | +19% | +2.05¢ | $120.75 / $19.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6479 | $72.90 | +11% |
| Momentum model ≥ 2%, hold to the close | 10655 | -$110.40 | -9% |
| Volatility model ≥ 2%, hold to the close | 12951 | -$121.40 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97943 | 97852 | 375 (0%) | 1.07% | -$6,533.85 (-55%) | Hold to the close: -$6,533.85 (-55%) |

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
| Volatility model | 56989 | 4.4% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 56989 | 4.3% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 56989 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56989 | 231 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12951 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6862 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3965 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10655 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6479 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4201 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23563 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16469 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10870 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57248 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23171 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17433 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97852 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 375 | 0% | -$6,533.85 | -55% | — |
| Sell at 2¢ | 4252 | 4% | -$10,188.33 | -86% | 47 sec |
| Sell at 3¢ | 2851 | 3% | -$10,153.96 | -86% | 49 sec |
| Sell at 5¢ | 1888 | 2% | -$9,982.65 | -85% | 63 sec |
| Sell at 10¢ | 1116 | 1% | -$9,565.89 | -81% | 66 sec |
| Sell at 25¢ | 602 | 1% | -$8,811.23 | -75% | 81 sec |
| Sell at 50¢ | 383 | 0% | -$7,924.60 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5827 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 32227 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23566 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36216 | 99 | 1% | 0% | -60% | -85% | -85% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6392 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6386 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6381 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6372 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6369 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6365 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6332 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6330 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6321 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3363 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3300 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3238 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2970 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2897 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2871 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2816 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2795 | 9 | 2% | 1% | -70% | -80% | -76% |
| USDJPY | 2789 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2709 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2431 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2285 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1980 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 845 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 808 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 806 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 722 | 4 | 3% | 2% | -48% | -69% | -68% |
| USDMXN | 617 | 2 | 2% | 1% | -70% | -82% | -82% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49459 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48393 | 167 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7606 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8618 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13901 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18807 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8254 | 34 | 7% | 3% | -57% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22766 | 106 | 5% | 2% | -46% | -86% | -85% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,603 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 6:44:42 AM | AUDUSD | UP | 18 sec | — | 0¢ | ✅ Won | $13.85 |
| 12/31 6:44:42 AM | DOGE | UP | 18 sec | -0.010% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:44:42 AM | HYPE | DOWN | 18 sec | +0.045% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:44:42 AM | USDMXN | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:44:42 AM | ZEC | DOWN | 18 sec | +0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:44:26 AM | BTC | UP | 34 sec | -0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:44:10 AM | ETH | DOWN | 50 sec | +0.070% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:44:10 AM | GBPUSD | UP | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:43:55 AM | BNB | UP | 64 sec | -0.156% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:43:55 AM | BRENT | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:43:55 AM | EURUSD | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:43:55 AM | XRP | DOWN | 64 sec | +0.145% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:42:50 AM | 30YRRATE | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:42:50 AM | NEAR | UP | 2.1 min | -0.601% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:41:44 AM | SOL | DOWN | 3.2 min | +0.516% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:41:28 AM | USDJPY | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:40:39 AM | COPPER | DOWN | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:40:07 AM | GOLD | DOWN | 4.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:39:13 AM | NATGAS | UP | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:37:53 AM | PLATINUM | DOWN | 7.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:37:32 AM | SILVER | DOWN | 7.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:37:00 AM | PALLADIUM | DOWN | 8.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:56 AM | AUDUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:56 AM | EURUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:56 AM | NATGAS | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:56 AM | SOL | DOWN | 3 sec | +0.088% | 0¢ | ❌ Lost | $0.00 |
| 12/31 6:29:56 AM | USDCAD | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:40 AM | GOLD | UP | 20 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:40 AM | WTI | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 6:29:40 AM | ZEC | UP | 20 sec | -0.088% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
