# 15-Minute 1¢ Study

*Updated Thu Dec 31, 8:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6868 finished bets | 1% | $139.95 | +19% | +2.04¢ | $120.30 / $19.65 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6483 | $72.60 | +11% |
| Momentum model ≥ 2%, hold to the close | 10663 | -$111.30 | -9% |
| Volatility model ≥ 2%, hold to the close | 12961 | -$122.60 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98116 | 98025 | 378 (0%) | 1.07% | -$6,514.20 (-55%) | Hold to the close: -$6,514.20 (-55%) |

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
| Volatility model | 57058 | 4.4% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 57058 | 4.3% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 57058 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57058 | 231 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12961 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6868 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3968 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10663 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6483 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4205 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23601 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16499 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10883 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57317 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23221 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17487 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98025 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 378 | 0% | -$6,514.20 | -55% | — |
| Sell at 2¢ | 4263 | 4% | -$10,179.82 | -86% | 47 sec |
| Sell at 3¢ | 2857 | 3% | -$10,145.97 | -86% | 49 sec |
| Sell at 5¢ | 1892 | 2% | -$9,974.40 | -84% | 63 sec |
| Sell at 10¢ | 1118 | 1% | -$9,557.62 | -81% | 66 sec |
| Sell at 25¢ | 603 | 1% | -$8,802.27 | -75% | 81 sec |
| Sell at 50¢ | 384 | 0% | -$7,912.20 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5856 | 25 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 32289 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23603 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36261 | 101 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6399 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6394 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6389 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6380 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6375 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6373 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6340 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6338 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6329 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3368 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3305 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3245 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2977 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2902 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2877 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2823 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2802 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2795 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2714 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2436 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2290 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1987 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 849 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 811 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 811 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 728 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 622 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 366 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49541 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48484 | 170 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7610 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8620 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13911 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18835 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8279 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22939 | 109 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,601 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 8:44:51 AM | 5YRRATE | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:44:51 AM | EURUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:44:51 AM | GBPUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:44:30 AM | GOLD | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/31 8:44:14 AM | 2YRRATE | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:44:14 AM | 30YRRATE | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:43:58 AM | USDCAD | UP | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:43:42 AM | ZEC | UP | 78 sec | -0.401% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:43:22 AM | USDJPY | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:42:50 AM | USDMXN | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:42:32 AM | SILVER | UP | 2.5 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/31 8:42:16 AM | BRENT | DOWN | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:42:16 AM | NATGAS | DOWN | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:41:13 AM | COPPER | DOWN | 3.8 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/31 8:41:13 AM | NEAR | UP | 3.8 min | -1.233% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:40:41 AM | ETH | UP | 4.3 min | -0.634% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:40:41 AM | XRP | UP | 4.3 min | -0.586% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:40:25 AM | BNB | UP | 4.6 min | -0.456% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:40:25 AM | BTC | UP | 4.6 min | -0.611% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:40:25 AM | PLATINUM | UP | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:40:10 AM | HYPE | UP | 4.8 min | -0.741% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:40:10 AM | INX | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:38:37 AM | PALLADIUM | UP | 6.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:38:21 AM | SOL | UP | 6.7 min | -0.857% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:38:06 AM | DOGE | UP | 6.9 min | -1.022% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:50 AM | 30YRRATE | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:50 AM | COPPER | DOWN | 9 sec | — | 0¢ | ✅ Won | $13.85 |
| 12/31 8:29:50 AM | NATGAS | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:50 AM | USDCAD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 8:29:34 AM | GBPUSD | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
