# 15-Minute 1¢ Study

*Updated Tue Dec 8, 12:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5455 finished bets | 1% | $207.75 | +35% | +3.81¢ | $82.40 / $125.35 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5205 | $92.45 | +17% |
| Volatility model ≥ 2%, hold to the close | 10271 | -$16.70 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5455 | -$51.50 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76478 | 76427 | 274 (0%) | 1.07% | -$5,399.20 (-58%) | Hold to the close: -$5,399.20 (-58%) |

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
| Volatility model | 45124 | 4.5% | 0.4% (178) | -656% | ❌ Worse |
| Momentum model | 45124 | 4.4% | 0.4% (178) | -680% | ❌ Worse |
| Mean-reversion model | 45124 | 7.9% | 0.4% (178) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45124 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10271 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5455 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3147 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8553 | 63 | -9% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5205 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3376 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18509 | 121 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12867 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8501 | 72 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45336 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18126 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12965 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76427 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,399.20 | -58% | — |
| Sell at 2¢ | 3179 | 4% | -$8,086.66 | -88% | 47 sec |
| Sell at 3¢ | 2128 | 3% | -$8,083.28 | -88% | 49 sec |
| Sell at 5¢ | 1425 | 2% | -$7,958.95 | -86% | 63 sec |
| Sell at 10¢ | 860 | 1% | -$7,674.60 | -83% | 65 sec |
| Sell at 25¢ | 465 | 1% | -$7,094.05 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,445.95 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4133 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24869 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18902 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28510 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5072 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5059 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5052 | 20 | 4% | 2% | -48% | -87% | -86% |
| DOGE | 5048 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5043 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5036 | 20 | 7% | 3% | -50% | -82% | -82% |
| BTC | 5011 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 5009 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 5006 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2658 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2647 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2593 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2357 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2312 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2259 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2228 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2208 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2195 | 11 | 3% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2134 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1800 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1686 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1314 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 615 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 591 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 567 | 2 | 4% | 2% | -67% | -94% | -95% |
| 2YRRATE | 562 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 196 | 1 | 3% | 1% | -52% | -95% | -96% |
| USDMXN | 169 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38838 | 142 | 4% | 2% | -58% | -88% | -88% |
| DOWN (bought NO) | 37589 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6308 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6967 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10927 | 37 | 4% | 2% | -55% | -89% | -89% |
| 0.2–0.5% | 14384 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6735 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18465 | 77 | 4% | 2% | -51% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 12:44:56 PM | PALLADIUM | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:56 PM | COPPER | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:56 PM | INX | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:41 PM | PLATINUM | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:22 PM | USDJPY | UP | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:06 PM | NATGAS | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:44:06 PM | 5YRRATE | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:43:50 PM | XRP | DOWN | 69 sec | +0.201% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:43:34 PM | GOLD | DOWN | 86 sec | — | 39¢ | ❌ Lost | -$0.15 |
| 12/8 12:43:34 PM | 30YRRATE | UP | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:43:34 PM | ZEC | DOWN | 86 sec | +0.580% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:43:34 PM | SOL | DOWN | 86 sec | +0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:43:34 PM | BRENT | UP | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:43:14 PM | SILVER | DOWN | 1.8 min | — | 7¢ | ❌ Lost | -$0.15 |
| 12/8 12:43:14 PM | ETH | DOWN | 1.8 min | +0.117% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:43:14 PM | HYPE | DOWN | 1.8 min | +0.406% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:42:58 PM | NEAR | DOWN | 2.0 min | +0.357% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:42:42 PM | WTI | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:42:07 PM | GBPUSD | UP | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:40:45 PM | BNB | DOWN | 4.2 min | +0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:40:45 PM | DOGE | DOWN | 4.2 min | +0.406% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:40:45 PM | BTC | DOWN | 4.2 min | +0.584% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:29:53 PM | NATGAS | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:29:37 PM | COPPER | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:29:21 PM | SILVER | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:29:21 PM | ZEC | DOWN | 39 sec | +0.201% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:28:59 PM | BNB | UP | 60 sec | -0.197% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:28:59 PM | ETH | UP | 60 sec | -0.166% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:28:59 PM | DOGE | UP | 60 sec | -0.121% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:28:43 PM | BTC | UP | 76 sec | -0.216% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
