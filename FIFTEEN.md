# 15-Minute 1¢ Study

*Updated Fri Dec 18, 9:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5852 finished bets | 1% | $194.80 | +31% | +3.33¢ | $90.15 / $104.65 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5578 | $111.10 | +19% |
| Volatility model ≥ 2%, hold to the close | 11024 | -$45.30 | -3% |
| Momentum model ≥ 2%, hold to the close | 9189 | -$70.20 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83683 | 83603 | 307 (0%) | 1.07% | -$5,800.30 (-57%) | Hold to the close: -$5,800.30 (-57%) |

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
| Volatility model | 48678 | 4.5% | 0.4% (194) | -648% | ❌ Worse |
| Momentum model | 48678 | 4.4% | 0.4% (194) | -671% | ❌ Worse |
| Mean-reversion model | 48678 | 7.9% | 0.4% (194) | -794% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48678 | 194 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11024 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5852 | 59 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3377 | 37 | +65% | -63% | -62% | -59% |
| Momentum model ≥ 2% | 9189 | 69 | -7% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5578 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3635 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20009 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13937 | 105 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9193 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48890 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19959 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14754 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 83603 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 307 | 0% | -$5,800.30 | -57% | — |
| Sell at 2¢ | 3523 | 4% | -$8,832.32 | -87% | 47 sec |
| Sell at 3¢ | 2360 | 3% | -$8,827.90 | -87% | 49 sec |
| Sell at 5¢ | 1581 | 2% | -$8,692.65 | -86% | 63 sec |
| Sell at 10¢ | 947 | 1% | -$8,381.73 | -83% | 65 sec |
| Sell at 25¢ | 512 | 1% | -$7,745.58 | -77% | 80 sec |
| Sell at 50¢ | 322 | 0% | -$7,014.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4700 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27315 | 135 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20442 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 31133 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5466 | 25 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5459 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5449 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5443 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5439 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5432 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5406 | 18 | 4% | 2% | -57% | -88% | -88% |
| BTC | 5399 | 26 | 5% | 2% | -33% | -86% | -88% |
| NEAR | 5397 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2900 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2896 | 10 | 4% | 1% | -57% | -82% | -83% |
| SILVER | 2843 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2582 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2534 | 8 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2510 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2441 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2430 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2418 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2348 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2041 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1922 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1531 | 2 | 2% | 1% | -88% | -96% | -96% |
| 30YRRATE | 700 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 699 | 2 | 3% | 1% | -73% | -81% | -80% |
| 5YRRATE | 674 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 631 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 352 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 261 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42348 | 165 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 41255 | 142 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6669 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7419 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11760 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15806 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7221 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19332 | 86 | 5% | 2% | -49% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,232 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 8:59:36 AM | PLATINUM | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:59:07 AM | COPPER | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:58:51 AM | GBPUSD | DOWN | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:58:38 AM | NEAR | DOWN | 81 sec | +0.538% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:58:22 AM | USDCAD | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:58:14 AM | ZEC | DOWN | 1.8 min | +0.571% | 0¢ | ❌ Lost | $0.00 |
| 12/18 8:58:08 AM | GOLD | DOWN | 1.9 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/18 8:58:02 AM | SILVER | DOWN | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 8:57:34 AM | AUDUSD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:57:18 AM | HYPE | DOWN | 2.7 min | +0.491% | 0¢ | ❌ Lost | $0.00 |
| 12/18 8:57:18 AM | BTC | DOWN | 2.7 min | +0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 8:57:18 AM | XRP | DOWN | 2.7 min | +0.330% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:57:16 AM | PALLADIUM | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:57:12 AM | USDMXN | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:57:10 AM | BNB | DOWN | 2.8 min | +0.249% | 0¢ | ❌ Lost | $0.00 |
| 12/18 8:57:02 AM | EURUSD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:57:00 AM | NATGAS | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:56:32 AM | DOGE | DOWN | 3.5 min | +0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 8:56:28 AM | USDJPY | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:56:14 AM | SOL | DOWN | 3.8 min | +0.351% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 8:55:48 AM | INX | DOWN | 4.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 8:55:24 AM | ETH | DOWN | 4.6 min | +0.551% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 8:55:02 AM | WTI | UP | 5.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 8:54:40 AM | BRENT | UP | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:44:57 AM | COPPER | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:44:51 AM | GBPUSD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:44:47 AM | ETH | UP | 13 sec | -0.130% | 0¢ | ❌ Lost | $0.00 |
| 12/18 8:44:45 AM | EURUSD | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:44:45 AM | NEAR | DOWN | 15 sec | +0.057% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 8:44:43 AM | HYPE | UP | 17 sec | -0.036% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
