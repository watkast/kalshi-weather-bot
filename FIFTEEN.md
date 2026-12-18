# 15-Minute 1¢ Study

*Updated Fri Dec 18, 2:23 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5823 finished bets | 1% | $197.95 | +32% | +3.40¢ | $91.80 / $106.15 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5554 | $113.35 | +19% |
| Volatility model ≥ 2%, hold to the close | 10971 | -$39.00 | -3% |
| Momentum model ≥ 2%, hold to the close | 9143 | -$65.55 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83225 | 83145 | 306 (0%) | 1.07% | -$5,758.65 (-57%) | Hold to the close: -$5,758.65 (-57%) |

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
| Volatility model | 48481 | 4.5% | 0.4% (194) | -647% | ❌ Worse |
| Momentum model | 48481 | 4.4% | 0.4% (194) | -670% | ❌ Worse |
| Mean-reversion model | 48481 | 7.9% | 0.4% (194) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48481 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10971 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5823 | 59 | +32% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3365 | 37 | +65% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9143 | 69 | -6% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5554 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3619 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19927 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13883 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9155 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48693 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19831 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14621 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83145 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 306 | 0% | -$5,758.65 | -57% | — |
| Sell at 2¢ | 3507 | 4% | -$8,780.83 | -87% | 47 sec |
| Sell at 3¢ | 2345 | 3% | -$8,778.10 | -87% | 49 sec |
| Sell at 5¢ | 1574 | 2% | -$8,641.55 | -86% | 63 sec |
| Sell at 10¢ | 944 | 1% | -$8,330.01 | -83% | 65 sec |
| Sell at 25¢ | 510 | 1% | -$7,696.55 | -77% | 80 sec |
| Sell at 50¢ | 321 | 0% | -$6,965.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4664 | 19 | 10% | 4% | -61% | -82% | -84% |
| 2–5 min | 27135 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20347 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 30986 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5444 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5438 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5427 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5421 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5417 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5410 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5384 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5376 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5376 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2883 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2877 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2827 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2566 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2518 | 8 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2492 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2429 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2414 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2402 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2333 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2026 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1906 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1514 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 690 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 688 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 665 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 623 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 342 | 0 | 1% | 1% | -100% | -99% | -98% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42138 | 164 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41007 | 142 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6652 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7403 | 33 | 3% | 1% | -26% | -89% | -88% |
| 0.1–0.2% | 11723 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15708 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7192 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20731 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,248 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 2:14:48 AM | USDCAD | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:14:34 AM | WTI | UP | 25 sec | — | 1¢ | ❌ Lost | $0.00 |
| 12/18 2:14:34 AM | HYPE | DOWN | 25 sec | +0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:13:59 AM | GBPUSD | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:13:59 AM | 30YRRATE | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:13:27 AM | BNB | UP | 1.6 min | -0.252% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:13:27 AM | EURUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:12:40 AM | PLATINUM | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:51 AM | SILVER | UP | 3.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:51 AM | SOL | UP | 3.1 min | -0.252% | 2¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:33 AM | BTC | UP | 3.5 min | -0.275% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:33 AM | PALLADIUM | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:17 AM | NEAR | UP | 3.7 min | -0.436% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:17 AM | DOGE | UP | 3.7 min | -0.379% | 2¢ | ❌ Lost | -$0.15 |
| 12/18 2:11:01 AM | ETH | UP | 4.0 min | -0.331% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:09:03 AM | XRP | UP | 5.9 min | -0.449% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:06:33 AM | GOLD | UP | 8.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:05:58 AM | COPPER | UP | 9.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:49 AM | NEAR | DOWN | 11 sec | +0.058% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:49 AM | EURUSD | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:33 AM | BRENT | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:59:17 AM | ZEC | UP | 43 sec | -0.214% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:02 AM | WTI | UP | 57 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:59:02 AM | HYPE | DOWN | 57 sec | +0.135% | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:58:44 AM | GOLD | UP | 76 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 1:58:44 AM | USDMXN | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:57:56 AM | GBPUSD | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:57:35 AM | AUDUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 1:57:19 AM | SOL | DOWN | 2.7 min | +0.200% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 1:57:03 AM | USDCAD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
