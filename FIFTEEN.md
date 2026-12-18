# 15-Minute 1¢ Study

*Updated Fri Dec 18, 7:01 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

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
| Momentum model ≥ 5%, hold to the close | 5569 | $111.85 | +19% |
| Volatility model ≥ 2%, hold to the close | 10994 | -$41.85 | -3% |
| Momentum model ≥ 2%, hold to the close | 9165 | -$67.80 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83532 | 83452 | 307 (0%) | 1.07% | -$5,781.70 (-57%) | Hold to the close: -$5,781.70 (-57%) |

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
| Volatility model | 48610 | 4.5% | 0.4% (194) | -648% | ❌ Worse |
| Momentum model | 48610 | 4.4% | 0.4% (194) | -671% | ❌ Worse |
| Mean-reversion model | 48610 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48610 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10994 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5835 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3373 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9165 | 69 | -7% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5569 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3629 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19970 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13911 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9174 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48822 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19916 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14714 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83452 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 307 | 0% | -$5,781.70 | -57% | — |
| Sell at 2¢ | 3518 | 4% | -$8,815.02 | -87% | 47 sec |
| Sell at 3¢ | 2355 | 3% | -$8,811.25 | -87% | 49 sec |
| Sell at 5¢ | 1578 | 2% | -$8,676.00 | -86% | 63 sec |
| Sell at 10¢ | 945 | 1% | -$8,365.75 | -83% | 65 sec |
| Sell at 25¢ | 511 | 1% | -$7,730.29 | -77% | 80 sec |
| Sell at 50¢ | 322 | 0% | -$6,996.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4689 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27246 | 135 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20415 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31089 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5459 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5451 | 19 | 5% | 2% | -54% | -89% | -87% |
| SOL | 5442 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5435 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5431 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5425 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5398 | 18 | 4% | 2% | -57% | -88% | -88% |
| BTC | 5391 | 26 | 5% | 2% | -33% | -86% | -88% |
| NEAR | 5390 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2896 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2890 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2838 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2576 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2529 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2504 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2436 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2426 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2412 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2342 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2036 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1918 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1526 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 697 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 697 | 1 | 2% | 1% | -87% | -96% | -94% |
| 5YRRATE | 672 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 629 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 349 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42290 | 165 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41162 | 142 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6664 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7418 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11754 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15776 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7195 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19181 | 86 | 5% | 2% | -49% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,236 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 6:59:53 AM | SOL | DOWN | 6 sec | +0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:59:51 AM | 30YRRATE | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:59:51 AM | ETH | DOWN | 8 sec | +0.061% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:59:42 AM | NEAR | DOWN | 18 sec | +0.063% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:59:42 AM | SILVER | UP | 18 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:59:42 AM | XRP | UP | 18 sec | -0.120% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:59:42 AM | USDJPY | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:59:28 AM | ZEC | DOWN | 32 sec | +0.195% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:59:24 AM | 5YRRATE | DOWN | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:59:20 AM | USDCAD | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:59:18 AM | 2YRRATE | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:59:14 AM | PLATINUM | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:58:44 AM | BNB | UP | 76 sec | -0.188% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:58:22 AM | BTC | DOWN | 1.6 min | +0.222% | 1¢ | ❌ Lost | $0.00 |
| 12/18 6:58:22 AM | GOLD | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 6:58:12 AM | WTI | DOWN | 1.8 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/18 6:57:48 AM | BRENT | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:54:02 AM | EURUSD | UP | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:44:56 AM | DOGE | UP | 4 sec | -0.015% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:44:50 AM | USDCAD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:44:44 AM | NEAR | UP | 16 sec | -0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:44:44 AM | BTC | UP | 16 sec | -0.015% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:44:10 AM | GBPUSD | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 6:43:58 AM | XRP | UP | 62 sec | -0.120% | 0¢ | ❌ Lost | $0.00 |
| 12/18 6:42:48 AM | BNB | UP | 2.2 min | -0.288% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 6:42:21 AM | SOL | UP | 2.6 min | -0.301% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 6:42:17 AM | ETH | UP | 2.7 min | -0.378% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 6:41:49 AM | ZEC | UP | 3.2 min | -0.437% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 6:41:33 AM | 30YRRATE | DOWN | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 6:40:58 AM | 10YRRATE | DOWN | 4.0 min | — | 4¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
