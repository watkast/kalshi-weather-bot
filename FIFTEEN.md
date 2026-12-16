# 15-Minute 1¢ Study

*Updated Wed Dec 16, 12:03 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5721 finished bets | 1% | $181.05 | +29% | +3.16¢ | $68.90 / $112.15 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5452 | $82.60 | +14% |
| Volatility model ≥ 2%, hold to the close | 10765 | -$70.85 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5721 | -$78.20 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80871 | 80791 | 289 (0%) | 1.07% | -$5,707.75 (-59%) | Hold to the close: -$5,707.75 (-59%) |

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
| Volatility model | 47412 | 4.5% | 0.4% (183) | -668% | ❌ Worse |
| Momentum model | 47412 | 4.4% | 0.4% (183) | -691% | ❌ Worse |
| Mean-reversion model | 47412 | 7.9% | 0.4% (183) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47412 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10765 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5721 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3304 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8960 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5452 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3549 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19500 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13580 | 100 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 8960 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47624 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19190 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13977 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80791 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,707.75 | -59% | — |
| Sell at 2¢ | 3393 | 4% | -$8,535.57 | -88% | 47 sec |
| Sell at 3¢ | 2269 | 3% | -$8,532.84 | -87% | 49 sec |
| Sell at 5¢ | 1528 | 2% | -$8,396.55 | -86% | 63 sec |
| Sell at 10¢ | 916 | 1% | -$8,105.79 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,495.23 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,827.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4453 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26389 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19872 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30064 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5323 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5318 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5307 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5302 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5298 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5295 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5264 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5260 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5257 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2795 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2790 | 9 | 6% | 2% | -60% | -82% | -84% |
| SILVER | 2740 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2492 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2436 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2401 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2350 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2332 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2319 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2260 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1936 | 9 | 2% | 1% | -57% | -91% | -90% |
| USDCAD | 1821 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1444 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 661 | 2 | 3% | 1% | -72% | -80% | -80% |
| 30YRRATE | 655 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 634 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 600 | 4 | 3% | 2% | -38% | -63% | -62% |
| USDMXN | 267 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 234 | 1 | 3% | 1% | -60% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40991 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39800 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6551 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7272 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11473 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15288 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7025 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,279 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 11:59:42 AM | EURUSD | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:51 AM | USDMXN | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:36 AM | 10YRRATE | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:36 AM | GBPUSD | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:18 AM | 5YRRATE | DOWN | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:18 AM | USDJPY | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:18 AM | WTI | DOWN | 1.7 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 11:58:02 AM | BRENT | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:57:46 AM | 2YRRATE | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:56:39 AM | USDCAD | UP | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:56:23 AM | PLATINUM | DOWN | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:56:23 AM | HYPE | DOWN | 3.6 min | +0.848% | 0¢ | ❌ Lost | $0.00 |
| 12/16 11:54:11 AM | GOLD | DOWN | 5.8 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/16 11:53:56 AM | BTC | DOWN | 6.0 min | +1.261% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:53:40 AM | NEAR | DOWN | 6.3 min | +1.523% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:52:42 AM | XRP | DOWN | 7.3 min | +0.846% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:52:42 AM | SOL | DOWN | 7.3 min | +0.883% | 2¢ | ❌ Lost | -$0.15 |
| 12/16 11:52:26 AM | ZEC | DOWN | 7.5 min | +1.926% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:52:26 AM | DOGE | DOWN | 7.5 min | +1.088% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:51:34 AM | SILVER | DOWN | 8.4 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/16 11:51:34 AM | COPPER | DOWN | 8.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:51:34 AM | AUDUSD | DOWN | 8.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:51:18 AM | BNB | DOWN | 8.7 min | +0.877% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:51:02 AM | PALLADIUM | DOWN | 9.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:51:02 AM | ETH | DOWN | 9.0 min | +1.015% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:50:29 AM | INX | DOWN | 9.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:44:54 AM | 30YRRATE | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:44:02 AM | USDMXN | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:43:16 AM | USDJPY | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:43:00 AM | NATGAS | UP | 2.0 min | — | 2¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
