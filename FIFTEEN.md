# 15-Minute 1¢ Study

*Updated Wed Dec 16, 12:24 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5722 finished bets | 1% | $180.90 | +29% | +3.16¢ | $68.75 / $112.15 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5454 | $82.30 | +14% |
| Volatility model ≥ 2%, hold to the close | 10767 | -$71.15 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5722 | -$78.35 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80895 | 80815 | 289 (0%) | 1.07% | -$5,710.90 (-59%) | Hold to the close: -$5,710.90 (-59%) |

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
| Volatility model | 47421 | 4.5% | 0.4% (183) | -668% | ❌ Worse |
| Momentum model | 47421 | 4.4% | 0.4% (183) | -691% | ❌ Worse |
| Mean-reversion model | 47421 | 7.9% | 0.4% (183) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47421 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10767 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5722 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3305 | 35 | +59% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8963 | 65 | -10% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5454 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3550 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19502 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13581 | 100 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 8961 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47633 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19196 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13986 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80815 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,710.90 | -59% | — |
| Sell at 2¢ | 3394 | 4% | -$8,538.46 | -88% | 47 sec |
| Sell at 3¢ | 2270 | 3% | -$8,535.60 | -87% | 49 sec |
| Sell at 5¢ | 1529 | 2% | -$8,399.05 | -86% | 63 sec |
| Sell at 10¢ | 917 | 1% | -$8,107.63 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,498.38 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,830.65 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4455 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26398 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19877 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30072 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5324 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5319 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5308 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5303 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5299 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5296 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5265 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5261 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5258 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2796 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2791 | 9 | 6% | 2% | -60% | -82% | -84% |
| SILVER | 2741 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2493 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2437 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2402 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2351 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2333 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2319 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2261 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1937 | 9 | 2% | 1% | -57% | -91% | -90% |
| USDCAD | 1822 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1444 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 662 | 2 | 3% | 1% | -72% | -80% | -80% |
| 30YRRATE | 656 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 635 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 601 | 4 | 3% | 1% | -38% | -63% | -62% |
| USDMXN | 267 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 234 | 1 | 3% | 1% | -60% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41001 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39814 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6551 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7273 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11475 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15293 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7026 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19459 | 85 | 4% | 2% | -48% | -86% | -86% |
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
| 12/16 12:14:56 PM | 2YRRATE | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:41 PM | USDCAD | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:41 PM | 5YRRATE | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:41 PM | WTI | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:18 PM | 10YRRATE | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:14:18 PM | SOL | UP | 42 sec | -0.183% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:14:18 PM | HYPE | UP | 42 sec | -0.361% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:14:18 PM | DOGE | DOWN | 42 sec | +0.120% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:50 PM | PALLADIUM | DOWN | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:50 PM | 30YRRATE | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:50 PM | BNB | DOWN | 70 sec | +0.066% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:33 PM | ZEC | UP | 86 sec | -0.460% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:13:14 PM | NEAR | UP | 1.8 min | -0.615% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:12:58 PM | USDJPY | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:12:42 PM | BTC | DOWN | 2.3 min | +0.415% | 0¢ | ❌ Lost | $0.00 |
| 12/16 12:12:42 PM | XRP | DOWN | 2.3 min | +0.316% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:12:42 PM | EURUSD | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:12:27 PM | ETH | DOWN | 2.5 min | +0.298% | 15¢ | ❌ Lost | -$0.15 |
| 12/16 12:12:09 PM | AUDUSD | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:10:31 PM | GBPUSD | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:10:14 PM | PLATINUM | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:10:14 PM | COPPER | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 12:09:52 PM | GOLD | DOWN | 5.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 12:09:36 PM | SILVER | DOWN | 5.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:59:42 AM | EURUSD | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:51 AM | USDMXN | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:36 AM | 10YRRATE | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:36 AM | GBPUSD | DOWN | 83 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:18 AM | 5YRRATE | DOWN | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 11:58:18 AM | USDJPY | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
