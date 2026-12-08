# 15-Minute 1¢ Study

*Updated Tue Dec 8, 12:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5454 finished bets | 1% | $207.90 | +35% | +3.81¢ | $82.40 / $125.50 |

*Expect about **76 buys a day** (~$11.44/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5205 | $92.45 | +17% |
| Volatility model ≥ 2%, hold to the close | 10269 | -$16.40 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5454 | -$51.35 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76437 | 76386 | 274 (0%) | 1.07% | -$5,393.95 (-58%) | Hold to the close: -$5,393.95 (-58%) |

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
| Volatility model | 45106 | 4.5% | 0.4% (178) | -656% | ❌ Worse |
| Momentum model | 45106 | 4.4% | 0.4% (178) | -680% | ❌ Worse |
| Mean-reversion model | 45106 | 7.9% | 0.4% (178) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45106 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10269 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5454 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3147 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8553 | 63 | -9% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5205 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3376 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18500 | 121 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12861 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8496 | 72 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45318 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18113 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12955 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76386 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,393.95 | -58% | — |
| Sell at 2¢ | 3177 | 4% | -$8,081.93 | -88% | 47 sec |
| Sell at 3¢ | 2126 | 3% | -$8,078.81 | -88% | 49 sec |
| Sell at 5¢ | 1423 | 2% | -$7,955.00 | -86% | 63 sec |
| Sell at 10¢ | 859 | 1% | -$7,670.66 | -83% | 65 sec |
| Sell at 25¢ | 464 | 1% | -$7,092.11 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,440.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4130 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24861 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18883 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28499 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5070 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5057 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5050 | 20 | 4% | 2% | -48% | -87% | -86% |
| DOGE | 5046 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5041 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5034 | 20 | 7% | 3% | -50% | -82% | -82% |
| BTC | 5009 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 5007 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 5004 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2656 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2646 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2591 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2355 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2311 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2257 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2226 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2207 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2193 | 11 | 3% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2133 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1799 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1685 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1313 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 615 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 589 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 566 | 2 | 4% | 2% | -67% | -94% | -95% |
| 2YRRATE | 562 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 195 | 1 | 3% | 1% | -52% | -95% | -96% |
| USDMXN | 169 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38820 | 142 | 4% | 2% | -58% | -88% | -88% |
| DOWN (bought NO) | 37566 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6308 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6967 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10923 | 37 | 4% | 2% | -55% | -89% | -89% |
| 0.2–0.5% | 14373 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6732 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18424 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 12:14:47 PM | GOLD | UP | 13 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:14:47 PM | NEAR | UP | 13 sec | -0.198% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:14:31 PM | 5YRRATE | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:14:31 PM | 2YRRATE | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:14:15 PM | SILVER | DOWN | 45 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:14:15 PM | XRP | UP | 45 sec | -0.125% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:14:15 PM | BTC | UP | 45 sec | -0.094% | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:14:15 PM | BNB | UP | 45 sec | -0.134% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:14:00 PM | DOGE | UP | 59 sec | -0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:13:40 PM | ZEC | UP | 80 sec | -0.407% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:13:40 PM | 30YRRATE | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:13:09 PM | COPPER | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:12:53 PM | WTI | DOWN | 2.1 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 12:12:34 PM | AUDUSD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:12:34 PM | BRENT | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 12:12:18 PM | SOL | UP | 2.7 min | -0.380% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:12:02 PM | HYPE | UP | 3.0 min | -0.496% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:10:20 PM | INX | DOWN | 4.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 12:10:20 PM | USDMXN | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:59:48 AM | BTC | DOWN | 12 sec | +0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:59:32 AM | ZEC | DOWN | 28 sec | +0.174% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:59:32 AM | GBPUSD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:59:32 AM | HYPE | UP | 28 sec | -0.061% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:59:32 AM | ETH | DOWN | 28 sec | +0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:59:16 AM | BNB | UP | 44 sec | -0.112% | 0¢ | ❌ Lost | $0.00 |
| 12/8 11:58:42 AM | COPPER | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:26 AM | SILVER | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:10 AM | USDCAD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:10 AM | DOGE | UP | 1.8 min | -0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 11:58:10 AM | XRP | UP | 1.8 min | -0.287% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
