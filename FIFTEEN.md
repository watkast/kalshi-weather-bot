# 15-Minute 1¢ Study

*Updated Thu Dec 17, 11:34 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5814 finished bets | 1% | $198.40 | +32% | +3.41¢ | $92.40 / $106.00 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5545 | $113.95 | +19% |
| Volatility model ≥ 2%, hold to the close | 10953 | -$37.20 | -3% |
| Momentum model ≥ 2%, hold to the close | 9130 | -$64.35 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 83022 | 82942 | 306 (0%) | 1.07% | -$5,734.50 (-57%) | Hold to the close: -$5,734.50 (-57%) |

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
| Volatility model | 48387 | 4.5% | 0.4% (194) | -646% | ❌ Worse |
| Momentum model | 48387 | 4.4% | 0.4% (194) | -669% | ❌ Worse |
| Mean-reversion model | 48387 | 7.9% | 0.4% (194) | -791% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48387 | 194 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10953 | 90 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5814 | 59 | +32% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3359 | 37 | +65% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9130 | 69 | -6% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5545 | 50 | +19% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3612 | 33 | +33% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19892 | 127 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13856 | 105 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9136 | 76 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48599 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19774 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14569 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82942 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 306 | 0% | -$5,734.50 | -57% | — |
| Sell at 2¢ | 3503 | 4% | -$8,757.72 | -87% | 47 sec |
| Sell at 3¢ | 2342 | 3% | -$8,755.12 | -87% | 49 sec |
| Sell at 5¢ | 1572 | 2% | -$8,618.70 | -86% | 63 sec |
| Sell at 10¢ | 944 | 1% | -$8,305.86 | -83% | 65 sec |
| Sell at 25¢ | 510 | 1% | -$7,672.40 | -77% | 80 sec |
| Sell at 50¢ | 321 | 0% | -$6,941.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4649 | 19 | 10% | 4% | -61% | -82% | -84% |
| 2–5 min | 27059 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20315 | 72 | 3% | 2% | -60% | -92% | -92% |
| Under 1 min | 30906 | 81 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5434 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5427 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5417 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5411 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5406 | 23 | 7% | 3% | -46% | -82% | -82% |
| BNB | 5399 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5373 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5366 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5366 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2875 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2870 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2822 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2558 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2508 | 8 | 3% | 1% | -70% | -92% | -91% |
| GBPUSD | 2484 | 10 | 3% | 1% | -62% | -95% | -95% |
| COPPER | 2422 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2407 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2394 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2325 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2018 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1900 | 5 | 3% | 1% | -75% | -90% | -90% |
| BRENT | 1508 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 689 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 685 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 664 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 622 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 335 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42017 | 164 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40925 | 142 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6641 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7387 | 33 | 3% | 1% | -26% | -89% | -88% |
| 0.1–0.2% | 11703 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15664 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7189 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 23110 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 11:29:56 PM | PLATINUM | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:29:56 PM | SILVER | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:29:37 PM | GOLD | UP | 22 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:29:37 PM | HYPE | DOWN | 22 sec | +0.092% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:29:37 PM | BNB | UP | 22 sec | -0.162% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:29:37 PM | NEAR | UP | 22 sec | -0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:29:21 PM | XRP | DOWN | 38 sec | +0.000% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:29:21 PM | USDCAD | UP | 38 sec | — | 43¢ | ✅ Won | $13.85 |
| 12/17 11:29:21 PM | ZEC | UP | 38 sec | -0.155% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:29:05 PM | BTC | DOWN | 54 sec | +0.132% | 1¢ | ❌ Lost | $0.00 |
| 12/17 11:29:05 PM | BRENT | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:29:05 PM | EURUSD | DOWN | 54 sec | — | 60¢ | ✅ Won | $13.85 |
| 12/17 11:28:49 PM | ETH | DOWN | 71 sec | +0.064% | 85¢ | ✅ Won | $13.85 |
| 12/17 11:28:49 PM | USDJPY | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:28:30 PM | NATGAS | DOWN | 89 sec | — | 4¢ | ❌ Lost | -$0.15 |
| 12/17 11:27:58 PM | WTI | DOWN | 2.0 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:27:23 PM | AUDUSD | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:26:51 PM | USDMXN | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:26:35 PM | GBPUSD | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:26:35 PM | SOL | DOWN | 3.4 min | +0.277% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:26:35 PM | DOGE | DOWN | 3.4 min | +0.247% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:46 PM | WTI | UP | 13 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:46 PM | SOL | UP | 13 sec | -0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:46 PM | BNB | DOWN | 13 sec | -0.028% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:46 PM | SILVER | DOWN | 13 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:26 PM | PLATINUM | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:26 PM | ETH | UP | 34 sec | -0.094% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:26 PM | DOGE | DOWN | 34 sec | +0.020% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 11:14:10 PM | XRP | UP | 50 sec | -0.144% | 0¢ | ❌ Lost | $0.00 |
| 12/17 11:14:10 PM | COPPER | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
