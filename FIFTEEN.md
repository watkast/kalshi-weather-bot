# 15-Minute 1¢ Study

*Updated Fri Dec 18, 4:09 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5828 finished bets | 1% | $197.35 | +31% | +3.39¢ | $91.35 / $106.00 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5562 | $112.45 | +19% |
| Volatility model ≥ 2%, hold to the close | 10984 | -$40.65 | -3% |
| Momentum model ≥ 2%, hold to the close | 9155 | -$66.90 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83359 | 83279 | 306 (0%) | 1.07% | -$5,773.95 (-57%) | Hold to the close: -$5,773.95 (-57%) |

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
| Volatility model | 48539 | 4.5% | 0.4% (194) | -647% | ❌ Worse |
| Momentum model | 48539 | 4.4% | 0.4% (194) | -670% | ❌ Worse |
| Mean-reversion model | 48539 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48539 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10984 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5828 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3367 | 37 | +65% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9155 | 69 | -6% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5562 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3623 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19950 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13895 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9162 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48751 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19871 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14657 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83279 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 306 | 0% | -$5,773.95 | -57% | — |
| Sell at 2¢ | 3511 | 4% | -$8,795.09 | -87% | 47 sec |
| Sell at 3¢ | 2348 | 3% | -$8,792.23 | -87% | 49 sec |
| Sell at 5¢ | 1574 | 2% | -$8,656.85 | -86% | 63 sec |
| Sell at 10¢ | 944 | 1% | -$8,345.31 | -83% | 65 sec |
| Sell at 25¢ | 510 | 1% | -$7,711.85 | -77% | 80 sec |
| Sell at 50¢ | 321 | 0% | -$6,981.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4675 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27183 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20380 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31028 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5450 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5445 | 19 | 5% | 2% | -54% | -89% | -87% |
| SOL | 5433 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5427 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5424 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5416 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5390 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5383 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5383 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2889 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2884 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2832 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2570 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2523 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2498 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2433 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2418 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2406 | 11 | 3% | 1% | -57% | -80% | -80% |
| PALLADIUM | 2338 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2032 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1911 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1519 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 691 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 689 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 667 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 625 | 4 | 3% | 1% | -40% | -65% | -64% |
| USDMXN | 346 | 0 | 1% | 1% | -100% | -99% | -98% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42195 | 164 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41084 | 142 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6655 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7409 | 33 | 3% | 1% | -26% | -89% | -88% |
| 0.1–0.2% | 11738 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15742 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7192 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20865 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,243 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 3:59:56 AM | NATGAS | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:59:56 AM | USDMXN | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:59:40 AM | WTI | UP | 19 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 3:59:24 AM | AUDUSD | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:59:08 AM | SILVER | DOWN | 52 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 3:59:08 AM | HYPE | DOWN | 52 sec | +0.096% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:59:08 AM | GOLD | DOWN | 52 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 3:57:34 AM | GBPUSD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:57:15 AM | NEAR | DOWN | 2.8 min | +0.398% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:56:59 AM | DOGE | DOWN | 3.0 min | +0.210% | 3¢ | ❌ Lost | -$0.15 |
| 12/18 3:56:43 AM | ZEC | DOWN | 3.3 min | +0.467% | 0¢ | ❌ Lost | $0.00 |
| 12/18 3:56:08 AM | BTC | DOWN | 3.9 min | +0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:56:08 AM | USDJPY | UP | 3.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:55:52 AM | XRP | DOWN | 4.1 min | +0.277% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:54:29 AM | ETH | DOWN | 5.5 min | +0.481% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:54:12 AM | BNB | DOWN | 5.8 min | +0.345% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:54:12 AM | SOL | DOWN | 5.8 min | +0.391% | 3¢ | ❌ Lost | -$0.15 |
| 12/18 3:44:45 AM | PALLADIUM | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:44:45 AM | USDCAD | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:44:25 AM | EURUSD | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:44:25 AM | HYPE | DOWN | 35 sec | +0.059% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:44:09 AM | AUDUSD | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:43:53 AM | ZEC | DOWN | 67 sec | +0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/18 3:43:38 AM | NEAR | DOWN | 81 sec | +0.246% | 0¢ | ❌ Lost | $0.00 |
| 12/18 3:43:38 AM | USDMXN | UP | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:42:46 AM | GBPUSD | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 3:41:41 AM | XRP | DOWN | 3.3 min | +0.238% | 0¢ | ❌ Lost | $0.00 |
| 12/18 3:41:24 AM | BNB | DOWN | 3.6 min | +0.218% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:41:24 AM | SOL | DOWN | 3.6 min | +0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 3:40:49 AM | DOGE | DOWN | 4.2 min | +0.280% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
