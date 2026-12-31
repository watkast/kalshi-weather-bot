# 15-Minute 1¢ Study

*Updated Thu Dec 31, 9:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6869 finished bets | 1% | $139.80 | +19% | +2.04¢ | $120.30 / $19.50 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6483 | $72.60 | +11% |
| Momentum model ≥ 2%, hold to the close | 10665 | -$111.60 | -9% |
| Volatility model ≥ 2%, hold to the close | 12970 | -$123.80 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98203 | 98112 | 378 (0%) | 1.07% | -$6,525.75 (-55%) | Hold to the close: -$6,525.75 (-55%) |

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
| Volatility model | 57092 | 4.4% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 57092 | 4.3% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 57092 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57092 | 231 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12970 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6869 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3968 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10665 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6483 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4205 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23618 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16510 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10892 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57351 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23246 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17515 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98112 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 378 | 0% | -$6,525.75 | -55% | — |
| Sell at 2¢ | 4265 | 4% | -$10,190.85 | -86% | 47 sec |
| Sell at 3¢ | 2858 | 3% | -$10,157.13 | -86% | 49 sec |
| Sell at 5¢ | 1893 | 2% | -$9,985.30 | -84% | 63 sec |
| Sell at 10¢ | 1118 | 1% | -$9,569.17 | -81% | 66 sec |
| Sell at 25¢ | 603 | 1% | -$8,813.82 | -75% | 81 sec |
| Sell at 50¢ | 384 | 0% | -$7,923.75 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5858 | 25 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 32324 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23627 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36287 | 101 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6403 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6398 | 24 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6392 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6383 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6379 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6377 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6344 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6342 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6333 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3371 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3307 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3249 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2981 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2905 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2880 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2827 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2805 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2797 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2717 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2439 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2293 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1989 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 851 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 814 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 812 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 730 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 625 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 369 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49601 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48511 | 170 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7610 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8622 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13914 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18849 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8294 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 23026 | 109 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,600 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 9:44:48 AM | DOGE | DOWN | 11 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/31 9:44:28 AM | BTC | UP | 31 sec | -0.096% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:44:28 AM | NATGAS | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:44:28 AM | USDJPY | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:44:12 AM | HYPE | DOWN | 47 sec | +0.313% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:44:12 AM | PLATINUM | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:44:12 AM | SOL | DOWN | 47 sec | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:43:56 AM | GOLD | DOWN | 63 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:43:56 AM | INX | DOWN | 63 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:43:56 AM | WTI | UP | 63 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:43:40 AM | PALLADIUM | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:43:40 AM | SILVER | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:43:40 AM | ZEC | DOWN | 80 sec | +0.604% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:42:59 AM | USDCAD | DOWN | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:42:43 AM | NEAR | DOWN | 2.3 min | +0.589% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:42:28 AM | EURUSD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:42:28 AM | GBPUSD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:42:28 AM | USDMXN | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:42:09 AM | AUDUSD | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:42:09 AM | XRP | UP | 2.8 min | -0.434% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 9:29:49 AM | BRENT | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:29:49 AM | USDCAD | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:29:49 AM | USDJPY | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:29:32 AM | NATGAS | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:29:32 AM | SILVER | UP | 28 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/31 9:29:16 AM | GBPUSD | UP | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:29:16 AM | HYPE | UP | 44 sec | -0.184% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:28:43 AM | 5YRRATE | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 9:28:22 AM | DOGE | UP | 1.6 min | -0.404% | 0¢ | ❌ Lost | $0.00 |
| 12/31 9:28:22 AM | EURUSD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
