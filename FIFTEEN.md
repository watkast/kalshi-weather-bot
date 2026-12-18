# 15-Minute 1¢ Study

*Updated Fri Dec 18, 6:09 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5835 finished bets | 1% | $196.60 | +31% | +3.37¢ | $91.05 / $105.55 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5568 | $111.85 | +19% |
| Volatility model ≥ 2%, hold to the close | 10993 | -$41.70 | -3% |
| Momentum model ≥ 2%, hold to the close | 9163 | -$67.80 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83453 | 83373 | 307 (0%) | 1.07% | -$5,772.55 (-57%) | Hold to the close: -$5,772.55 (-57%) |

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
| Volatility model | 48577 | 4.5% | 0.4% (194) | -648% | ❌ Worse |
| Momentum model | 48577 | 4.4% | 0.4% (194) | -671% | ❌ Worse |
| Mean-reversion model | 48577 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48577 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10993 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5835 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3373 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9163 | 69 | -7% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5568 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3629 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19968 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13909 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9172 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48789 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19898 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14686 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83373 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 307 | 0% | -$5,772.55 | -57% | — |
| Sell at 2¢ | 3516 | 4% | -$8,806.39 | -87% | 47 sec |
| Sell at 3¢ | 2353 | 3% | -$8,802.88 | -87% | 49 sec |
| Sell at 5¢ | 1577 | 2% | -$8,667.50 | -86% | 63 sec |
| Sell at 10¢ | 945 | 1% | -$8,356.60 | -83% | 65 sec |
| Sell at 25¢ | 511 | 1% | -$7,721.14 | -77% | 80 sec |
| Sell at 50¢ | 322 | 0% | -$6,987.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4680 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27223 | 135 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20399 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31058 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5455 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5448 | 19 | 5% | 2% | -54% | -89% | -87% |
| SOL | 5438 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5432 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5428 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5421 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5394 | 18 | 4% | 2% | -57% | -88% | -88% |
| BTC | 5387 | 26 | 5% | 2% | -33% | -86% | -88% |
| NEAR | 5386 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2893 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2887 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2836 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2573 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2526 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2502 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2434 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2422 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2411 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2342 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2035 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1915 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1522 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 694 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 693 | 1 | 2% | 1% | -87% | -96% | -94% |
| 5YRRATE | 669 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 625 | 4 | 3% | 1% | -40% | -65% | -64% |
| USDMXN | 348 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42245 | 165 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41128 | 142 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6661 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7415 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11749 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15757 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7192 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,240 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 5:59:58 AM | SILVER | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:59:42 AM | 30YRRATE | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:59:32 AM | ZEC | UP | 28 sec | -0.195% | 0¢ | ❌ Lost | $0.00 |
| 12/18 5:59:32 AM | GOLD | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:59:16 AM | USDMXN | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:58:37 AM | HYPE | DOWN | 82 sec | +0.281% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:56:28 AM | EURUSD | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:56:28 AM | GBPUSD | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:56:28 AM | PALLADIUM | UP | 3.5 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/18 5:56:14 AM | NEAR | UP | 3.8 min | -0.367% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:55:58 AM | BTC | UP | 4.0 min | -0.416% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:55:52 AM | NATGAS | UP | 4.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:55:50 AM | DOGE | UP | 4.2 min | -0.348% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:55:42 AM | ETH | UP | 4.3 min | -0.391% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:55:20 AM | BNB | UP | 4.7 min | -0.385% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:55:16 AM | XRP | UP | 4.7 min | -0.474% | 0¢ | ❌ Lost | $0.00 |
| 12/18 5:55:10 AM | USDCAD | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:55:04 AM | SOL | UP | 4.9 min | -0.313% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:58 AM | PLATINUM | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:30 AM | SILVER | DOWN | 30 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:20 AM | SOL | DOWN | 40 sec | +0.092% | 0¢ | ❌ Lost | $0.00 |
| 12/18 5:44:04 AM | DOGE | DOWN | 56 sec | +0.083% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:04 AM | ETH | UP | 56 sec | -0.167% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:04 AM | NATGAS | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:44:04 AM | ZEC | DOWN | 56 sec | +0.148% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:38 AM | BNB | UP | 82 sec | -0.203% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:36 AM | BTC | UP | 84 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/18 5:43:24 AM | EURUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:08 AM | GBPUSD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 5:43:08 AM | PALLADIUM | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
