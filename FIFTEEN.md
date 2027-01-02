# 15-Minute 1¢ Study

*Updated Sat Jan 2, 12:32 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟡 **Unproven.** Profitable overall, but not in both the earlier and later halves of the data.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6992 finished bets | 1% | $125.40 | +17% | +1.79¢ | $127.10 / -$1.70 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6596 | $60.45 | +9% |
| Momentum model ≥ 2%, hold to the close | 10862 | -$119.95 | -10% |
| Volatility model ≥ 2%, hold to the close | 13222 | -$153.80 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 99303 | 99212 | 381 (0%) | 1.07% | -$6,596.10 (-55%) | Hold to the close: -$6,596.10 (-55%) |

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
| Volatility model | 58045 | 4.4% | 0.4% (233) | -640% | ❌ Worse |
| Momentum model | 58045 | 4.3% | 0.4% (233) | -663% | ❌ Worse |
| Mean-reversion model | 58045 | 7.9% | 0.4% (233) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 58045 | 233 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 13222 | 101 | -10% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6992 | 63 | +17% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 4034 | 39 | +45% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10862 | 79 | -10% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6596 | 54 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4270 | 35 | +20% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 24027 | 147 | -32% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16790 | 120 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 11087 | 85 | -13% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 58304 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23348 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 99212 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 381 | 0% | -$6,596.10 | -55% | — |
| Sell at 2¢ | 4337 | 4% | -$10,284.48 | -86% | 47 sec |
| Sell at 3¢ | 2905 | 3% | -$10,251.15 | -86% | 49 sec |
| Sell at 5¢ | 1924 | 2% | -$10,077.50 | -84% | 63 sec |
| Sell at 10¢ | 1138 | 1% | -$9,655.32 | -81% | 67 sec |
| Sell at 25¢ | 608 | 1% | -$8,895.62 | -75% | 81 sec |
| Sell at 50¢ | 387 | 0% | -$8,001.85 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5949 | 26 | 11% | 4% | -59% | -81% | -82% |
| 2–5 min | 32686 | 165 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23874 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36687 | 102 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6510 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6505 | 25 | 5% | 2% | -49% | -88% | -87% |
| ETH | 6499 | 28 | 7% | 3% | -45% | -82% | -82% |
| BNB | 6488 | 28 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6484 | 20 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6484 | 25 | 5% | 2% | -49% | -86% | -86% |
| XRP | 6449 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6446 | 33 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 6439 | 25 | 5% | 2% | -48% | -86% | -86% |
| WTI | 3409 | 14 | 4% | 2% | -48% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2836 | 12 | 3% | 1% | -61% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 2017 | 7 | 3% | 1% | -68% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 50167 | 208 | 5% | 2% | -52% | -86% | -86% |
| DOWN (bought NO) | 49045 | 173 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7702 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8752 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 14174 | 51 | 4% | 2% | -51% | -89% | -88% |
| 0.2–0.5% | 19195 | 89 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8419 | 35 | 8% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24561 | 74 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 23327 | 111 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23916 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 27408 | 83 | 4% | 2% | -65% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,735 |
| Time from buy to best bounce (bounced bets) | 57 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 1/2 12:29:39 AM | BTC | DOWN | 20 sec | +0.055% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:29:39 AM | HYPE | UP | 20 sec | -0.068% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:29:16 AM | DOGE | DOWN | 43 sec | +0.101% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 12:29:16 AM | XRP | DOWN | 43 sec | +0.070% | 0¢ | ❌ Lost | -$0.15 |
| 1/2 12:28:44 AM | ZEC | DOWN | 75 sec | +0.260% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 12:27:24 AM | BNB | DOWN | 2.6 min | +0.126% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 12:26:22 AM | ETH | DOWN | 3.6 min | +0.172% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 12:25:34 AM | NEAR | DOWN | 4.4 min | +0.611% | 4¢ | ❌ Lost | $0.00 |
| 1/2 12:25:02 AM | SOL | DOWN | 5.0 min | +0.290% | 2¢ | ❌ Lost | -$0.15 |
| 1/2 12:14:54 AM | ZEC | DOWN | 6 sec | +0.091% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:14:39 AM | BNB | DOWN | 21 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:14:39 AM | ETH | DOWN | 21 sec | +0.037% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:14:39 AM | XRP | DOWN | 21 sec | +0.056% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:14:14 AM | BTC | DOWN | 46 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:14:14 AM | SOL | DOWN | 46 sec | +0.081% | 0¢ | ❌ Lost | -$0.15 |
| 1/2 12:13:42 AM | DOGE | DOWN | 78 sec | +0.192% | 0¢ | ❌ Lost | $0.00 |
| 1/2 12:13:25 AM | HYPE | UP | 1.6 min | -0.168% | 1¢ | ❌ Lost | -$0.15 |
| 1/2 12:11:34 AM | NEAR | UP | 3.4 min | -0.603% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:59:41 PM | BNB | UP | 18 sec | -0.022% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:59:41 PM | NEAR | DOWN | 18 sec | +0.012% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:59:41 PM | XRP | DOWN | 18 sec | +0.014% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:59:41 PM | ZEC | DOWN | 18 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:59:20 PM | SOL | UP | 39 sec | -0.083% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:59:04 PM | HYPE | DOWN | 55 sec | +0.120% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:58:48 PM | BTC | DOWN | 71 sec | +0.113% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:57:58 PM | DOGE | UP | 2.0 min | -0.229% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:57:26 PM | ETH | DOWN | 2.6 min | +0.110% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:44:54 PM | BNB | UP | 6 sec | -0.063% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:44:39 PM | DOGE | UP | 20 sec | -0.192% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:43:26 PM | BTC | UP | 1.6 min | -0.136% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
